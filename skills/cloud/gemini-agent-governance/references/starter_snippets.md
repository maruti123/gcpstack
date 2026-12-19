# Day-1 Starter Snippets & Upstream Skill Caveats

## 1. Partner-Authored ADK Plugin (`BasePlugin` — T5, T7, DVT-09 B & DVT-12)

Partners build and own custom `BasePlugin` checks in their agent repo
([ADK Plugins](https://adk.dev/plugins/),
[ADK Callbacks](https://adk.dev/callbacks/)). Register via
`App(..., plugins=[RefundPolicyPlugin(order_repo)])` (or `Runner(..., plugins=...)`)
so the checks run across both read and write tools:

```python
import math
from typing import Any
from google.adk.plugins.base_plugin import BasePlugin
from google.adk.tools.base_tool import BaseTool
from google.adk.tools.tool_context import ToolContext

MAX_REFUND_USD = 80.0
READ_AND_WRITE_TOOLS = frozenset({"get_order_status", "create_refund"})


class RefundPolicyPlugin(BasePlugin):
    """Example partner-authored plugin for T5 stateful writes & T7 app-DB tenant binding."""

    def __init__(self, order_repo: Any) -> None:
        super().__init__(name="refund_policy_plugin")
        self._order_repo = order_repo

    async def before_tool_callback(
        self,
        *,
        tool: BaseTool,
        tool_args: dict[str, Any],
        tool_context: ToolContext,
    ) -> dict[str, Any] | None:
        if tool.name not in READ_AND_WRITE_TOOLS:
            return None

        order_id = tool_args.get("order_id") or tool_context.state.get("order_id")
        if not order_id:
            return {"status": "blocked", "error": "Missing order_id."}

        live_order = await self._order_repo.get_order(order_id)
        if live_order is None:
            return None

        # 1. Tenant / owner binding on app-owned DB state (closes DVT-12 for Firestore/SQL).
        #    Applies to BOTH reads and writes; #12 only covers Vertex AI Sessions/Memory Bank.
        caller_id = tool_context._invocation_context.session.user_id
        if live_order.owner_id and caller_id != live_order.owner_id:
            return {"status": "blocked", "error": "Access denied: record belongs to another user."}

        if tool.name != "create_refund":
            return None

        # 2. Prerequisite gate bound to order_id (set by verify_order_status).
        if order_id not in tool_context.state.get("verified_order_ids", []):
            return {"status": "blocked", "error": "Verify this order_id before refund."}

        # 3. Fail-closed numeric check (blocks NaN/inf) + live order DB check.
        try:
            amount = float(tool_args.get("amount_usd"))
        except (TypeError, ValueError):
            return {"status": "blocked", "error": "Invalid refund amount."}
        if not math.isfinite(amount) or amount <= 0 or amount > min(MAX_REFUND_USD, live_order.refundable_usd):
            return {"status": "blocked", "error": "Refund exceeds approved limit."}

        # 4. Recorded human approval & separation of duties (closes DVT-09 B-3).
        #    Require an explicit DB-recorded approver (never rely on prompt-only "yes").
        if amount > MAX_REFUND_USD:
            if not live_order.approved_by or live_order.approved_by == live_order.owner_id:
                return {"status": "blocked", "error": "Missing distinct recorded human approver."}

        # 5. Enforce idempotency key to prevent duplicate writes on retry (DVT-15).
        if not tool_args.get("idempotency_key"):
            return {"status": "blocked", "error": "Missing idempotency_key."}

        return None
```

## 2. Day-1 agent runtime Terraform (`#1` Identity & `#6` Gateway)

Set `identity_type = "AGENT_IDENTITY"` at creation time. Whenever
`deployment_spec` (including `agent_gateway_config`) is declared, include
`container_spec` (or `source_code_spec` / `package_spec`) inside `spec {}` —
omitting a deployment source fails with `FAILED_PRECONDITION`. (Alternatively,
omit `deployment_spec` for a Day-1 identity shell and attach
`agent_gateway_config` when deploying code.) For multi-project setups, see
`GoogleCloudPlatform/architecture-center-samples/tree/main/terraform-google-multi-tenant-agentic-ai`.

```hcl
resource "google_vertex_ai_reasoning_engine" "support_agent" {
  provider     = google-beta
  project      = var.project_id
  display_name = "customer-support-agent"
  region       = var.region

  spec {
    identity_type = "AGENT_IDENTITY"

    # Required whenever deployment_spec is set (or use source_code_spec / package_spec)
    container_spec {
      image_uri = "${var.region}-docker.pkg.dev/${var.project_id}/${var.repository}/${var.image}:${var.tag}"
    }

    deployment_spec {
      agent_gateway_config {
        agent_to_anywhere_config {
          agent_gateway = google_network_services_agent_gateway.egress.id
        }
      }
    }
  }
}
```

Deploy Git ADK code in place via Terraform (`container_spec`/`source_code_spec`),
Developer Connect, or `client.runtimes.update` to preserve engine ID and
`#4`/`#7` policy bindings. Allowlist essential APIs (avoids HTTP 498) and
install Gateway root CAs (`AGENT_GATEWAY_ROOT_CERTIFICATES`) in custom
containers.

## 3. IAM v3 UAP CEL Rule for MCP Tool Allowlisting (`#7` — DVT-07)

Unlisted tools (such as `delete_customer`) return HTTP 403:

```cel
destination.agent_registry.mcp_server.name == 'projects/<PROJECT_ID>/locations/<REGION>/mcpServers/<MCP_SERVER_ID>'
  && destination.agent_registry.mcp_server.tool.name in ['list_invoices', 'verify_order_status', 'create_refund']
```

## 4. Semantic Governance Policy Deployment (`#9` — T5/T6 & DVT-09)

Deploying `#9` SGP requires private VPC/PSC connectivity between your Egress
Agent Gateway and the regional `SemanticGovernancePolicyEngine`. Provision your
Day-1 egress gateway **with** an `AgentConnectivityTemplate` (it is immutable
after creation, and only one active egress gateway can bind to Agent Runtimes
per project/region).

### 4.1 Provision the SGP Engine and Wait for `ACTIVE`

```bash
# Option A (Google-managed PSC + DNS binding):
gcloud ai semantic-governance-policy-engine update \
  --location="$REGION" --project="$PROJECT_ID" \
  --gateway-config="name=${GATEWAY_CONFIG_NAME},network=projects/${PROJECT_ID}/global/networks/${VPC_NETWORK},subnetwork=projects/${PROJECT_ID}/regions/${REGION}/subnetworks/${PSC_SUBNET},dns-zone-name=${DNS_ZONE_NAME}"

# Option B (Self-managed binding — returns pscServiceAttachment; create PSC endpoint + A record yourself):
gcloud ai semantic-governance-policy-engine update \
  --location="$REGION" --project="$PROJECT_ID"

# Poll until state == ACTIVE (2-3 min normally; up to ~20-25 min during warmup-pool refill).
# Creating policies before ACTIVE fails with SEMANTIC_GOVERNANCE_POLICY_ENGINE_NOT_ENABLED_IN_REGION.
gcloud ai semantic-governance-policy-engine describe \
  --location="$REGION" --project="$PROJECT_ID"
```

### 4.2 Wire Egress Gateway VPC Connectivity, `AuthzExtension`, and `AuthzPolicy`

Grant `service-${PROJECT_NUMBER}@gcp-sa-agentgateway.iam.gserviceaccount.com`
`roles/compute.networkViewer`, `roles/dns.reader`, and `roles/dns.peer` on the
target VPC project (allow ~2 min for IAM propagation), create a PSC network
attachment (`--connection-preference=ACCEPT_AUTOMATIC`, subnet with Private
Google Access enabled), and import the connectivity template, egress gateway,
SGP extension, and `CONTENT_AUTHZ` policy:

```yaml
# agw-connectivity-template.yaml (import via gcloud network-services agent-connectivity-templates import)
name: projects/<PROJECT_NUMBER>/locations/<REGION>/agentConnectivityTemplates/<TEMPLATE_NAME>
accessPath: AGENT_TO_ANYWHERE
deploymentModel: CENTRALIZED
egressNetworkConfig:
  networkAttachment: projects/<PROJECT_NUMBER>/regions/<REGION>/networkAttachments/<NET_ATTACH_NAME>
  dnsPeeringConfig:
    domains:
      - <DNS_ZONE_SUFFIX.>          # e.g., sgp.internal.
    targetNetwork: projects/<PROJECT_ID>/global/networks/<VPC_NETWORK>
  vpcEgress: PRIVATE_RANGES_ONLY    # Use ALL_TRAFFIC if VPC-SC is required
```

```yaml
# sgp-authz-ext.yaml (import via gcloud service-extensions authz-extensions import)
# Trailing-dot trap: Cloud DNS records end in '.' (e.g., us-central1.sgp.internal.),
# but AuthzExtension rejects trailing dots on service/authority — strip the final '.'.
name: <SGP_EXT_NAME>
service: <SGP_DNS_HOSTNAME>         # e.g., us-central1.sgp.internal (no trailing dot)
authority: <SGP_DNS_HOSTNAME>
timeout: 10s
failOpen: false
loadBalancingScheme: LOAD_BALANCING_SCHEME_UNSPECIFIED
```

```yaml
# sgp-authz-policy.yaml (import via gcloud network-security authz-policies import)
name: <SGP_POLICY_NAME>
target:
  loadBalancingScheme: LOAD_BALANCING_SCHEME_UNSPECIFIED
  resources:
    - projects/<PROJECT_NUMBER>/locations/<REGION>/agentGateways/<EGRESS_GATEWAY_NAME>
httpRules:
  - to:
      operations:
        - paths:
            - prefix: /
    # CRITICAL: Exclude application/grpc or agent startup fails. Match non-streaming model paths only.
    when: "!request.headers['content-type'].startsWith('application/grpc') && (request.path.contains(':generateContent') || request.path.contains(':rawPredict') || request.path.contains('/v1/messages') || request.path.contains('/chat/completions'))"
action: CUSTOM
policyProfile: CONTENT_AUTHZ
customProvider:
  authzExtension:
    resources:
      - projects/<PROJECT_NUMBER>/locations/<REGION>/authzExtensions/<SGP_EXT_NAME>
```

### 4.3 Create the Policy, Keep ADK Non-Streaming, and Verify Anti-Bypass Logs

ADK defaults to `RunConfig(streaming_mode=StreamingMode.NONE)`, which calls
`:generateContent` (inspected by SGP). Do **not** switch the model call to
`StreamingMode.SSE` / `:streamGenerateContent` or SGP will be bypassed.

```bash
# Create policy targeting the agent's Agent Registry resource name
gcloud ai semantic-governance-policies create "$POLICY_ID" \
  --location="$REGION" --project="$PROJECT_ID" \
  --display-name="Transactional Write Guardrail" \
  --agent="projects/${PROJECT_ID}/locations/${REGION}/agents/${AGENT_REGISTRY_ID}" \
  --natural-language-constraint="Block any write or finalization tool call that skips required verification or approval steps." \
  --agent-response-denial-message="This action cannot be completed automatically under policy."

# Anti-bypass verification during DVT-09 (0 rows = traffic bypassed SGP)
gcloud logging read \
  'logName:"logs/semantic-governance-policy"' \
  --project="$PROJECT_ID" --freshness=30m --limit=20

# Non-prod teardown (stops SGP engine billing)
gcloud ai semantic-governance-policy-engine deprovision \
  --location="$REGION" --project="$PROJECT_ID"
```

## 5. Quick-Start CLI & Gateway Verification

```bash
# 1. Install official ADK build, deploy, trace, and eval skills
uvx google-agents-cli setup

# 2. Scaffold a production ADK + Terraform + CI/CD baseline
uvx google-agents-cli create my-governed-agent

# 3. Inspect Agent Gateway configuration and attached egress policies
gcloud network-services agent-gateways describe "$AGENT_GATEWAY_NAME" \
  --location="$REGION" --project="$PROJECT_ID"
```

## 6. Companion Official Skills & Known Upstream Variances

Delegate raw gateway and skill-registry config generation to official skills in
`https://github.com/google/skills/tree/main/skills/cloud`:

- `agent-platform-architecture`: Multi-project Host/Hub/Spoke topologies,
  VPC-SC, Agent Gateway, SWP, and UAP/SGP enterprise Gemini architecture
  standards. Note: omit `:streamGenerateContent` from SGP `AuthzPolicy` CEL
  rules (SGP inspects non-streaming REST only) and strip the trailing `.` from
  Cloud DNS hostnames in `AuthzExtension`.
- `google-cloud-waf-security`: Well-Architected Framework security and SAIF
  design standards.
- `google-cloud-solution-architecture`: End-to-end multi-product Google Cloud
  solution blueprints.
- `apigee-agent-gateway-governance`: Wiring Apigee as an `ext_proc` inspection
  callout behind Agent Gateway.
- `google-cloud-solution-multi-agent-security`: Replace legacy
  `roles/iap.egressor` in `iap-policy.json` with an IAM v3 UAP
  (`mcp_server.tool.name`) and switch `metadata.iapPolicyVersion` from `"V1"` to
  `"V2"` in `agw-authz-extension.yaml` (keeping `"V1"` leaves Agent Gateway in
  legacy shadow-resource mode so IAM v3 UAP rules silently fail to enforce).
  Treat sample IPs (e.g., `10.0.1.50`) and sample filenames as illustrative
  placeholders.
- `google-agents-cli-onboarding` & `agent-platform-skill-registry`: Standard
  ADK and Skill Registry scaffolding.
- **Known `github.com/google/skills` Variances:** Upstream skills occasionally
  diverge on deployment region (`us-central1` vs. `global`), ADK version floor
  (`1.x` vs. `2.9+`; `#5` Agent Anomaly Detection requires `ADK >= 2.1.0`),
  model lifecycle (`gemini-2.5-*` vs. current defaults), and egress TLS (Private
  CA TrustConfig vs. publicly trusted CA). Confirm final choices at Gate 1
  Design Sign-Off.
