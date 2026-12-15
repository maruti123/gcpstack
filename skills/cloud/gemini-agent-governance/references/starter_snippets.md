# Day-1 Starter Snippets & Upstream Skill Caveats

## 1. Partner-Authored ADK Plugin (`BasePlugin` — T5 & DVT-09 Probe B)

Partners build and own custom `BasePlugin` checks in their agent repo
([ADK Plugins](https://adk.dev/plugins/),
[ADK Callbacks](https://adk.dev/callbacks/)):

```python
import math
from typing import Any
from google.adk.plugins.base_plugin import BasePlugin
from google.adk.tools.base_tool import BaseTool
from google.adk.tools.tool_context import ToolContext

MAX_REFUND_USD = 80.0


class RefundPolicyPlugin(BasePlugin):
    """Example partner-authored plugin for T5 stateful write checks."""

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
        if tool.name != "create_refund":
            return None

        # 1. Prerequisite gate bound to order_id (set by verify_order_status).
        order_id = tool_args.get("order_id")
        if not order_id or order_id not in tool_context.state.get("verified_order_ids", []):
            return {"status": "blocked", "error": "Verify this order_id before refund."}

        # 2. Fail-closed numeric check (blocks NaN/inf) + live order DB check.
        try:
            amount = float(tool_args.get("amount_usd"))
        except (TypeError, ValueError):
            return {"status": "blocked", "error": "Invalid refund amount."}
        live_order = await self._order_repo.get_order(order_id)
        if not math.isfinite(amount) or amount <= 0 or amount > min(MAX_REFUND_USD, live_order.refundable_usd):
            return {"status": "blocked", "error": "Refund exceeds approved limit."}

        # 3. Enforce idempotency key to prevent duplicate writes on retry (DVT-15).
        if not tool_args.get("idempotency_key"):
            return {"status": "blocked", "error": "Missing idempotency_key."}

        return None  # Register via Runner(..., plugins=[RefundPolicyPlugin(order_repo)])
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

## 4. Quick-Start CLI & Gateway Verification

```bash
# 1. Install official ADK build, deploy, trace, and eval skills
uvx google-agents-cli setup

# 2. Scaffold a production ADK + Terraform + CI/CD baseline
uvx google-agents-cli create my-governed-agent

# 3. Inspect Agent Gateway configuration and attached egress policies
gcloud network-services agent-gateways describe "$AGENT_GATEWAY_NAME" \
  --location="$REGION" --project="$PROJECT_ID"
```

## 5. Companion Official Skills & Known Upstream Variances

Delegate raw gateway and skill-registry config generation to official skills in
`https://github.com/google/skills/tree/main/skills/cloud`:

- `agent-platform-architecture`: Multi-project Host/Hub/Spoke topologies,
  VPC-SC, Agent Gateway, SWP, and UAP/SGP enterprise Gemini architecture
  standards.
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
