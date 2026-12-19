# Controls (#1–#15), Reference Patterns & Gateway Limits

## The 15 Governance Controls

Controls span three layers on Govern in Gemini: **Prepare** (`#13`), **Control**
(`#1`–`#4`, `#6`–`#12`), and **Assess** (`#5`, `#14`, `#15`).

**GA & Preview Scope (Dec 2026; Pre-GA Service Terms apply to Preview features):**
- *GA:* `#9` Core Semantic Governance Policies (SGP) reached GA on Dec 11, 2026
  (only `#9` SGP Skill Governance and SGP Adversarial Benchmarking remain
  Public Preview).
- *Public Preview:* Cloud Run `#1` Agent Identity, GKE Agent Gateway
  (`us-central1`, `europe-west1`), Regional External/Internal ALB Agent Gateway
  (`us-central1`, `europe-west1`), `#6` Token Management, `#7` Cloud Run MCP
  IAP, `#9` SGP Skill Governance, `#9` SGP Adversarial Benchmarking, `#11` Skill
  Registry, `#15` Model Armor Spans.
- *Limited/Early Preview:* `#5` Agent Anomaly Detection, Cloud Run Agent
  Gateway, `#10` IAP Extension Bindings.

**Cost Drivers:** `#1`, `#2`, `#4` registry storage, `#7`, and `#12` add no
separate charge. `#6` Gateway, `#8` Model Armor (past 2M-token free tier), `#9`
Core SGP (active engine usage billed as of Dec 11, 2026: `1 Agent Compute
vCPU-h per 15,000 evaluations` plus evaluation-model Gemini tokens), `#10`
`ext_proc`, and `#14` secondary classifier bill per governed call and add
latency. `#3`, `#4` skill scanning (from Jan 1, 2027), `#5`, `#8` SDP, `#11`,
`#13`, and `#15` are tiered or usage-based, typically client-org owned.

| # | Control & Layer | Function & Risk Blocked | Owner |
| --- | --- | --- | --- |
| **#1** | **Agent Identity** *(Govern)* | Assigns each agent runtime, Cloud Run, or GKE agent a SPIFFE ID (`spiffe://...`). mTLS + DPoP stop spoofing and replay. | Dev + SecOps |
| **#2** | **Agent Identity Auth Manager** *(Govern + IAM)* | Brokers 3LO, 2LO, OIDC, and API keys at call time; keeps raw secrets out of code, prompts, and logs. | Dev + SecOps |
| **#3** | **PAB & VPC-SC** *(GCP Security)* | PAB caps reachable GCP resources (overriding inherited IAM); VPC-SC + PSC block cross-perimeter data copies. | SecOps |
| **#4** | **Agent Registry** *(Govern)* | Catalogs approved agents, MCP servers, endpoints, and skills. Gateway denies unregistered URLs unless UAP grants `destination.unregistered.host`. | Dev + SecOps |
| **#5** | **App Topology, SCC & Agent Anomaly Detection** *(Govern + SCC)* | Maps cross-project agent/MCP call graphs. SCC + Anomaly Detection (`ADK >= 2.1.0`) flag shadow MCPs and OWASP Agentic Top 10 risks. | SecOps |
| **#6** | **Agent Gateway** *(Govern)* | Mediates agent runtime ingress/egress over mTLS with 15 Security ISVs. Preview GKE/Cloud Run SWP gateways add token budgets; Preview Regional ALB adds governed ingress with 3P `ext_proc`. | SecOps + Dev |
| **#7** | **IAM UAPs & IAP** *(Govern + IAM/IAP)* | Deny-by-default egress via IAP + CEL binding Agent Identity to named MCP tools (`mcp_server.tool.name`), blocking privilege escalation. | SecOps |
| **#8** | **Model Armor & SDP** *(Govern + SDP)* | Inline-scans ADK `streamQuery` ingress (non-ADK skips ingress) and MCP `tools/call`, `prompts/get`, and tool errors. Use `sanitizeUserPrompt` for files, chunk unary >65,536-token or >4 MB text, and apply SDP redaction. | SecOps + Dev |
| **#9** | **Semantic Governance Policies (SGP)** *(Govern)* | Probabilistic LLM verifier on Gateway blocking hijacked intent (Probe A), rule breaches (Probe B), and rogue skills (Probe C). Pair with backend + app-layer hard caps. | Dev + SecOps |
| **#10** | **Custom Authz (`ext_proc`)** *(Govern)* | Service Extensions stream gateway authz over gRPC to OPA, Axiomatics, or 15 Security ISVs. | SecOps |
| **#11** | **Agent Sandbox & Skill Registry** *(Scale & Build)* | Ephemeral containers isolate generated code and Computer Use. Skill Registry validates versioned `SKILL.md` zips before attachment. | Dev + SecOps |
| **#12** | **Memory Bank & Sessions IAM Conditions** *(Scale)* | Verifies caller/tenant attributes on sessions and Memory Bank reads/writes (up to 1,500 GCP IAM principals/project). Custom SAs require dedicated `roles/aiplatform.memoryUser`/`memoryEditor`/`memoryViewer` and `roles/aiplatform.sessionUser`/`sessionEditor`/`sessionViewer` roles. | Dev + SecOps |
| **#13** | **Data Cloud Catalog & Masking** *(Prepare + Data)* | Knowledge Catalog Aspects, Business Glossary, and Lineage MCP steer SQL to certified tables; BigQuery IAM + Column Masking enforce access. | Data Gov + Dev |
| **#14** | **Layered Model Safety & C2PA** *(Govern)* | Gemini safety filters + C2PA Content Credentials protect outputs/media; secondary **Gemini 3.5 Flash-Lite** classifiers enforce custom brand rules. | Dev |
| **#15** | **Observability & Agent Evaluation** *(Optimize + Govern)* | Cloud Trace logs OTel, Model Armor spans, and SGP verdicts. Agent Eval runs User/Environment Simulation and Online Monitors. | Dev |

## Three Reference Architecture Patterns

| Pattern & Workload | Control Stack | Architecture | Partner Repo vs. Client CISO Org |
| --- | --- | --- | --- |
| **1. Grounded Read-Only** *(RAG, Search, BI Q&A · YES: T1, T4, T8)* | `#1`, `#4`, `#6`, `#8`, `#13`, `#14`, `#15` *(7)* | Route via `#6` Gateway + `#8` Model Armor; restrict BQ SQL via `#13` Aspects & Column Masking. | **Partner:** `#1` (`identity_type = "AGENT_IDENTITY"`), `#4`, `#6`, `#8`, `#14`, `#15` Terraform. **Client:** `#13` aspects & BQ masking. |
| **2. Transactional Action** *(Support, $80 Refunds, CRM/ERP · YES: T1–T5, T7)* | Pattern 1 minus `#13` + `#2`, `#3`, `#7`, `#9`, `#12` + app-layer checks *(11 + plugin)* | **Two-Layer:** `#7` IAM v3 UAP (`mcp_server.tool.name`) + `#9` SGP on Gateway; partner-owned ADK `BasePlugin` (step gates, idempotency) in app. | **Partner:** `#1`, `#2`, `#4`, `#6`–`#9`, `#12`, `#14`, `#15` + ADK plugin. **Client:** `#3` PAB & VPC-SC rules. |
| **3. Regulated / Multi-Vendor** *(FinServ/Health, Code Exec, 3P PDPs · YES: T1–T10)* | `#1`–`#15` + app-layer checks *(omit `#10`/`#11` if T9/T6=NO)* | Adds `#11` Sandboxes, `#10` gRPC `ext_proc` (15 ISVs), `#6` SWP Token Budgets (on a separate SWP resource from `#8` Model Armor), `#5` Anomaly Detection. | **Partner:** ADK + plugin, gateway routes, UAP/SGP templates, DVTs. **Client:** `#3` VPC-SC, `#5` SCC, `#10` PDP, `#13` Data Gov. |

## Gateway Policy Order & Operational Limits

1. **Ingress vs. Egress:** Managed Ingress fronts agent runtime ADK `streamQuery` and accepts one `CONTENT_AUTHZ` policy (Model Armor or SGP). Regional External/Internal ALB Agent Gateway (Preview in `us-central1`, `europe-west1`) adds governed client ingress to agent runtime (regional PSC NEG targeting `REGION-aiplatform.googleapis.com`) and Cloud Run (serverless NEG) with Service Extensions / 3P `ext_proc`. Place Registry, UAPs, Model Armor, and SGP on Egress.
2. **Two Egress Phases:** Phase 1 (`REQUEST_AUTHZ`) always runs `#1`/`#4`/`#7` first at zero LLM cost. Phase 2 (`CONTENT_AUTHZ`, including `action: CUSTOM` `ext_proc`) has no fixed internal order — partition `#10`, `#8`, and `#9` via `httpRules.when`. Pair custom `ext_proc` FQDNs with VPC peering because external FQDNs skip server TLS validation.
3. **Capacity, Telemetry, SWP & Streaming Limits:**
   - Max **5,000 Registry resources** and **4 Egress policies** per gateway.
   - Agent runtimes in one project/region share one active gateway pair, and an
     existing gateway's `agentConnectivityTemplate` is immutable after creation
     (adding VPC/PSC connectivity later requires detaching all bound Agent
     Runtimes and switching to a new egress gateway); updates archive prior
     revisions.
   - `#6` disables SCC AETD on agent runtime — pair `#5` Agent Anomaly Detection (`ADK >= 2.1.0`) or `#10` ISVs.
   - `#6` Token Management and `#8` Model Armor cannot share one SWP resource; deploy on separate SWP resources.
   - `#9` SGP requires VPC/PSC + Private Cloud DNS + an `AgentConnectivityTemplate`
     on the egress gateway (flag as a Gate 1 prerequisite). SGP engine
     provisioning takes 2–3 min normally and up to ~20–25 min when the warmup
     pool refills; `semantic-governance-policies create` fails with
     `SEMANTIC_GOVERNANCE_POLICY_ENGINE_NOT_ENABLED_IN_REGION` until
     `state == ACTIVE`. Route `#9` SGP over non-streaming REST (gRPC,
     `:streamGenerateContent`, `:streamRawPredict`, and `"stream": true` bypass
     SGP) and exclude `application/grpc` in the `AuthzPolicy` CEL `when` clause
     so gRPC startup calls are not intercepted.
4. **Enforcement Modes:** Use `ENFORCED` and `INSPECT_AND_BLOCK` for regulated data and release sign-off. Pair live auth tokens (`#2`, `#12`) with isolated non-prod backends (T5). Restrict `DRY_RUN`, `INSPECT_ONLY` (forwards raw PII), and `validateOnly: true` to synthetic tuning runs.
