---
name: gemini-agent-governance
metadata:
  version: "1.0.0"
  category: MultiProductSolutions
description: >-
  Guides partners and engineers through selecting, designing, scaffolding, and
  validating production governance controls (Controls #1-#15) for Gemini agents
  on Google Cloud. Runs the T1-T10 workload diagnostic, maps workloads to
  Reference Patterns 1-3, separates Partner Repo from Client CISO Org
  responsibilities, generates a Gate 1 Architecture Sign-Off Sheet, plans
  negative Design Validation Tests (DVT-01 to DVT-15), and scaffolds
  partner-owned ADK BasePlugin checks, Day-1 Terraform, and IAM v3 UAP CEL
  rules. Use when scoping, designing, reviewing, or hardening Gemini agent
  governance on Google Cloud. Don't use for general enterprise cybersecurity
  (KMS/CMEK key rotation, cloud posture patching, SOC defense) or raw
  infrastructure deployment without a governance design.
---

# Gemini Agent Governance Diagnostic & Validation

Use this skill to select, wire, and validate production governance controls for
Gemini agents on Google Cloud without over-engineering read-only agents or
shipping hardcoded prototypes that fail CISO review.

> **Governance-Only Scope:** Covers **agent behavior** on Govern in Gemini:
> approved tools, business caps, certified data reads, and turn-level audit
> trails. Controls `#1`, `#3`, `#5`, `#6`, and `#8` touch runtime security
> because prompt injections break business rules. General enterprise
> cybersecurity (encryption keys, cloud posture, patching, threat intel, SOC
> defense) stays in a separate security track.

## Reference Files (Load Just-In-Time)

- [Controls, Patterns & Gateway Limits](references/controls_and_patterns.md):
  Full `#1`–`#15` control table, Patterns 1–3, Partner Repo vs. Client CISO Org
  split, gateway policy order, and operational limits.
- [Control Validation Matrix (DVT-01 to DVT-15)](references/dvt_matrix.md):
  Negative test probes, unprotected gaps, and enforced pass criteria.
- [Day-1 Starter Snippets & Caveats](references/starter_snippets.md):
  Partner-authored ADK `BasePlugin` (step gates, caps, idempotency, tenant
  binding, and recorded human approval), Day-1 Terraform, IAM v3 UAP CEL rules,
  `#9` SGP deployment & anti-bypass verification, CLI commands, and known
  `github.com/google/skills` variances.

## 4-Step Delivery Workflow

Follow four steps across the delivery lifecycle: **design and scaffold for
production on Day 1 (Steps 1–3); define negative DVTs during design and pass
them in enforced modes before production release (Step 4 / Gate 2).**

### Step 1: Run the T1–T10 Workload Diagnostic

Score T1–T10 against the user's target production workload (from their repo,
design doc, or answers). Any **YES** marks its mapped controls **Required** (if
multiple rows map a control, any YES keeps it Required).

| Trait & Owner | Question | If YES: Required | If NO: Omit / Add Trigger |
| --- | --- | --- | --- |
| **T1 · Cloud & Data** *(Dev)* | Runs on GCP, serves external/enterprise users, or reads private data? | `#1` (`identity_type = "AGENT_IDENTITY"` at creation), `#4`, `#6`, `#14` (default), `#15` | Omit for local synthetic/public tests; add on cloud deploy or private data. |
| **T2 · Creds & Multi-Role MCP** *(Dev)* | Uses stored secrets (3LO/2LO/API keys) or mixed-role MCP servers? | `#2`, `#7` | Omit for keyless GCP single read-only MCP; add `#2` for creds, `#7` for mixed-role tools. |
| **T3 · Folder IAM & Regulated** *(SecOps)* | Inherits folder IAM (`gcloud projects get-ancestors-iam-policy`), regulated boundary, or PII/PHI/PCI? | `#3` (PAB & VPC-SC) | Omit for isolated non-regulated projects without folder IAM; add `#3` on enterprise folder/perimeter entry. |
| **T4 · Untrusted Text, PII, Brand** *(Dev + Data)* | Reads untrusted text (tickets/email/web/uploads), PII/PHI/PCI, or publishes external replies/media? | Untrusted: `#8` Model Armor · PII/PHI/PCI: `#8` SDP · Brand/media: `#14` Filter & C2PA | Omit for internal trusted metadata; add `#8`/`#14` for untrusted inputs, PII, or external replies. |
| **T5 · State-Changing Writes** *(Dev)* | Executes writes (refund, payment, ticket update, email, delete)? | All writes: Backend caps + `#7` UAP + partner-owned ADK `BasePlugin` (`before_tool_callback` on live DB). Autonomous writes: `#9` SGP (Probes A & B; omit `#9` if backend verifies signed approval tokens). | Omit for read-only toolsets; add `#7`, app-layer checks, and `#9` for any write tool. |
| **T6 · Code, Browser, Skills** *(Dev)* | Runs generated code, Computer Use, shell strings, or runtime `SKILL.md` zips? | `#11` (Sandbox & Skill Registry), `#9` (Probe C) | Omit for pre-compiled typed tools; add `#11` and `#9` for code exec, browser, or runtime skills. |
| **T7 · Multi-User State** *(Dev)* | Stores sessions or Memory Bank across users/tenants? | `#12` (IAM Conditions + `roles/aiplatform.memory*` / `session*`) | Omit for stateless single-turn agents; add `#12` for multi-user sessions/Memory Bank. |
| **T8 · BigQuery & Analytics** *(Data + Dev)* | Queries BigQuery/data lakes, computes business metrics, or reads restricted columns? | `#13` (Knowledge Catalog, Glossary, Lineage MCP, BQ Masking) | Omit for non-BQ stores (use `#7` + DB IAM for Cloud SQL/AlloyDB/Spanner); add `#13` for BQ/masked columns. |
| **T9 · External PDP** *(SecOps)* | Security mandates external PDP (OPA, Axiomatics, Security ISV)? | `#10` (`ext_proc` & 15 ISVs) | Omit when UAP + Model Armor + SGP suffice; add `#10` if external PDP is mandated. |
| **T10 · Multi-Team Fleet** *(SecOps + Dev)* | Multi-team/cross-project fleet or frequent prompt/model updates? | `#5` (Topology, SCC, Anomaly Detection), `#15` (Agent Eval) | Omit for single-project static agents; add `#5` and `#15` when scaling or updating frequently. |

### Step 2: Gate 1 Design-Time Architecture Sign-Off

Before writing code, separate **Gate 1 (Design-Time Sign-Off)** from **Gate 2
(Runtime Validation via DVT-01 to DVT-15)**:

1. Match the T1–T10 profile to **Pattern 1 (Grounded Read-Only)**, **Pattern 2
   (Transactional Action)**, or **Pattern 3 (Regulated / Multi-Vendor)** in
   [controls_and_patterns.md](references/controls_and_patterns.md).
2. Reconcile the narrative spec, architecture diagram, and T1–T10 answers to
   catch cross-artifact contradictions (for example, single-project prose paired
   with a multi-project diagram).
3. Score every Required control as **Aligned** (with doc/diagram reference),
   **Conflict** (P0–P3 fix), **Missing Detail** (open question, not a defect),
   or **N/A**, and output a completed **Architecture Sign-Off Sheet**:

| Target Workload | Diagnostic Answers | Selected Control Stack | Required DVT Evidence & Owners | Release Gate |
| --- | --- | --- | --- | --- |
| `<Agent Name>` | **YES:** `[T_]` **NO:** `[T_]` | **Required:** `[#...]` **Omitted:** `[#...]` | **DVTs:** `[DVT-...]` **Owners:** `[Dev/SecOps/Data]` | Verify enforced modes in Audit Logs & Cloud Trace on isolated non-prod backends. |

### Step 3: Scaffold Day-1 Code & Terraform (Partner Repo vs. Client CISO Org)

Load [starter_snippets.md](references/starter_snippets.md) and generate only the
scaffolds needed for the Required controls:

- **Partner Repo (Project Scope):** Partner-owned ADK `BasePlugin`
  (`https://adk.dev/plugins/` & `https://adk.dev/callbacks/`) for T5 stateful
  write checks, DVT test suite, and project-scope Terraform (`#1`
  `identity_type = "AGENT_IDENTITY"` set at creation, `#4`, `#6`, `#7`–`#9`).
- **Client CISO Org (Org Scope):** Reference Terraform modules for `#3` PAB &
  VPC-SC, `#5` SCC, `#10` PDPs, `#13` Data Gov, and disabling
  `constraints/iam.managed.disableAccessPolicyBindings` in new GCP orgs before
  `#7` UAP bindings apply.
- **Delegate infra generation cleanly:** For raw Agent Gateway / Model Armor /
  SGP YAML generation, point to `google-cloud-solution-multi-agent-security` in
  `github.com/google/skills`, applying the critical caveats in
  [starter_snippets.md](references/starter_snippets.md).

### Step 4: Plan & Verify Negative DVTs (Gate 2)

Load [dvt_matrix.md](references/dvt_matrix.md) and emit the exact negative
**Design Validation Tests** corresponding to every Required control. All DVTs
must pass in `ENFORCED` and `INSPECT_AND_BLOCK` modes before production release
(`INSPECT_ONLY`, `DRY_RUN`, and `validateOnly: true` are restricted to synthetic
tuning runs).

## Critical Rules (Never Violate)

1. **Partner-owned app-layer checks:** Never invent a built-in Google plugin
   name. Partners build and own their custom `BasePlugin` via
   `https://adk.dev/plugins/` for stateful cross-turn rules (step gates, live-DB
   caps, idempotency).
2. **`#1` Identity is immutable at creation:** Always set
   `identity_type = "AGENT_IDENTITY"` at creation time (you cannot patch
   `identity_type` onto an existing engine). Pair
   `deployment_spec.agent_gateway_config` with `container_spec` (or
   `source_code_spec` / `package_spec`), or omit `deployment_spec` until code
   deploy to avoid `FAILED_PRECONDITION`.
3. **`#12` Dedicated IAM roles required:** Custom service accounts on agent
   runtime, Cloud Run, GKE, or local tests require dedicated
   `roles/aiplatform.memoryUser`/`memoryEditor`/`memoryViewer` and
   `roles/aiplatform.sessionUser`/`sessionEditor`/`sessionViewer` roles (not
   just `roles/aiplatform.user`/`editor`).
4. **`#6` Token Management vs. `#8` Model Armor SWP split:** Never combine Token
   Management and Model Armor on the same Secure Web Proxy resource; deploy them
   on separate SWP resources.
5. **No execution during design:** Generate plans, Sign-Off Sheets, Terraform,
   plugin code, and DVT scripts without mutating live GCP projects unless the
   user explicitly runs them.
6. **`#9` SGP Day-1 VPC connectivity & non-streaming REST:** Only one active
   egress Agent Gateway can bind to Agent Runtimes per project/region, and its
   `agentConnectivityTemplate` is immutable after creation — when `#9` SGP (or
   VPC-SC) is Required, provision the Day-1 egress gateway **with** VPC/PSC +
   DNS peering from the start so you do not have to detach every Agent Runtime
   and recreate the gateway later. Exclude gRPC in the SGP `AuthzPolicy` CEL
   `when` clause (otherwise gRPC calls fail at startup), keep ADK model calls on
   non-streaming REST (`StreamingMode.NONE`, ADK's default), and verify
   `logs/semantic-governance-policy` verdict entries exist during DVT-09 (a
   refusal with zero SGP log entries is a bypass, not a pass).
