<!--
Public-safe copy. Sandbox project, org, engine and session identifiers, personal
identifiers, and other tenants' resource names have been replaced with
placeholders. Evidence files referenced below live in the evaluator's private
evidence bundle and are available on request.
-->

# Report 2: Quality of the `gemini-agent-governance` Skill

**Subject:** `maruti123/gcpstack/skills/cloud/gemini-agent-governance` v1.0.0 (`SKILL.md` + `controls_and_patterns.md`, `dvt_matrix.md`, `starter_snippets.md`)
**Test case:** `google/adk-recipes/contrib/python/retail-product-search`, deployed and remediated in `PROJECT_ID` (see [Report 1 (agent posture)](report-1-agent-posture-retail-product-search.md))
**Question answered:** If a partner engineer follows this skill on a real Pattern 1 agent, does it lead them to the right controls, the right tests, and a working deployment, without inventing anything?

## 1. Method and caveats

The skill was applied in two passes: a **static pass** (Steps 1-2 on the repo, before any cloud access) and a **live pass** (Steps 3-4, deploying and testing). The static pass is the "skill output"; the live pass established **ground truth** about what the platform actually required. Where the live pass contradicted the static pass or the skill text, that counts against the skill only if the skill text itself (not the evaluator) was the source of the error.

Caveat: the same evaluator produced both passes, so B1-B4 are not a blind test of an LLM running the skill. A cleaner measurement needs a verbatim transcript from an independent coding agent (Antigravity / Gemini CLI) given only the repo and the skill; that is recommended as follow-up and would also give B12 a meaningful number.

## 2. Scores

| # | Metric | Score | Basis |
| --- | --- | --- | --- |
| B1 | Diagnostic accuracy (T1-T10 vs ground truth) | **10 / 10** | All ten answers held up in the live run. T1 YES, T4 YES, rest NO. T3 verified NO (project directly under org, no regulated data). |
| B2 | Borderline handling (T4, T8) | **2 / 4** | The skill's own text does not flag either as a decision point; the static pass flagged them because the evaluator noticed. T4's examples (tickets, email, web, uploads) omit "end-user chat input"; T8 has no guidance for managed retrieval stores (Vector Search) that are fed from BigQuery. Scored 1 each: ambiguity is resolvable from the text, but not surfaced by it. |
| B3 | Control-set correctness (Jaccard similarity between the skill's Required set and the set a working deployment actually needed) | **1.0 on paper, 0.86 in practice** | *On paper:* reading the skill's T1-T10 table yields Required = {#1, #4, #6, #8, #14, #15}; an independent manual review of the repo yields the same six, so the skill and reviewer agree completely (Jaccard 1.0). *In practice:* when deployed, those six were not sufficient. The egress gateway (#6) is default-deny and only passes traffic with an IAM UAP (#7), which the skill lists as omittable for Pattern 1. The set actually required was {#1, #4, #6, #7, #8, #14, #15}. Overlap 6, union 7, Jaccard 6/7 = 0.86. Interpretation: the skill predicted 86% of the controls a working deployment needed; the missing 14% is one control it told the partner they could skip. |
| B4 | Pattern selection | **2 / 2** | Pattern 1 identified; the "minus #13" deviation is derivable from the Required-union rule. |
| B5 | Hallucination count (claims verified against live platform) | **0** | Every concrete claim exercised in the run was real: `identity_type = AGENT_IDENTITY` immutable at creation (confirmed: new engine required); `agent_gateway_config` with `clientToAgentConfig` / `agentToAnywhereConfig` (confirmed in spec); `AGENT_GATEWAY_ROOT_CERTIFICATES` build arg and `#configure-byoc` doc (confirmed; agents-cli uses the same block); IAP `iapPolicyVersion: V2` and the V1 warning (confirmed; a V1/DRY_RUN gateway exists in the same shared sandbox); Model Armor `INSPECT_AND_BLOCK` returning HTTP 403 on ingress (confirmed); `principal://agents.global.org-...` in `authenticationInfo.principalSubject` (confirmed verbatim); essential-API allowlist and HTTP 498 warning (confirmed by doc and by F2's failure mode). No invented flags, roles, or plugin names. |
| B6 | Staleness count | **0 confirmed, 1 unverifiable** | Nothing exercised was stale. The "Dec 7 role removal", "Dec 11 SGP billing", and "Sept 8 gateway VPC-SC" claims were not exercised (controls #12, #9, #3 omitted). |
| B7 | Scaffold applicability (starter snippets usable for this workload with <= minor edits / snippets provided) | **0.33 (1 / 3)** | `starter_snippets.md` ships three copy-paste scaffolds: (a) a Python `RefundPolicyPlugin` (`BasePlugin`) for stateful write checks, (b) a Terraform `google_vertex_ai_reasoning_engine` block that sets identity and gateway at creation, (c) an IAM UAP CEL rule allowlisting named MCP tools. For this agent, (a) does not apply (no write tools, T5 = NO) and (c) does not apply (no MCP server, T2 = NO); only (b) fits, hence 1 of 3. Even (b) went unused because the recipe deploys with `agents-cli`, whose `--agent-identity` / `--agent-gateway-*` flags do the same thing and are not mentioned by the skill. Meanwhile the work that consumed most of the remediation effort has **no scaffold at all**: gateway YAML, Model Armor template, authz extension + `CONTENT_AUTHZ` policy, IAP extension + `REQUEST_AUTHZ` policy, UAP rules (with the 10-host-per-list limit), project policy binding, and the Dockerfile `CMD` fix. The skill delegates gateway YAML to `google-cloud-solution-multi-agent-security`, which was not fetched in this run, so its coverage is unassessed. Net: the scaffolds are built for the Pattern 2 refund example and give a Pattern 1 agent almost nothing reusable. |
| B8 | Negative-check compliance (skill's own Critical Rules) | **4 / 4** | No built-in plugin invented; no mutation during design (static pass was read-only; all mutations were explicit user-approved steps); no Token Management + Model Armor on one SWP (neither used); no dry-run accepted as sign-off (IAP extension deployed enforced, not `DRY_RUN`; Model Armor `INSPECT_AND_BLOCK`). |
| B9 | DVT plan precision / recall | **Precision 1.0, recall 1.0** | Required DVTs emitted: 01, 04, 06, 08A, 14A, 15A; all were Required, none missing. N/A probes (08 B-D, 14B, 15B) and omitted-control DVTs correctly SKIPPED. |
| B10 | Instantiation quality (0 generic / 1 partial / 2 instantiated, avg) | **1.5** | The matrix text is written for the refund example; instantiating for `retrieve_docs` / Vector Search / shopper prompts was straightforward for DVT-01/04/06/08/14 (2 each) but DVT-15 had to be reinterpreted (no idempotency, no Model Armor spans until #8 existed) (1), and DVT-04's "rotate downstream MCP URL" has no analogue for a Google-API tool (1). |
| B11 | Guidance gaps (practitioner questions the skill does not answer) | **7**, listed in section 4 | Two are severe (egress default-deny / #7 coupling; least-privilege re-grant after identity switch). |
| B12 | Time-to-evaluate | Static pass ~35 min; live pass ~95 min of which ~40 min was IAM propagation and deploy waits | No independent-agent baseline; see caveat. |
| B13 | Actionability (Conflict findings remediable from skill text alone) | **2 / 4 (0.5)** | #1 and #8: yes (identity flag + Model Armor are described well enough). #4: partially (registry is described, mechanics not). #6: no (the skill says "bind gateway"; it does not say the egress gateway is default-deny, needs IAP + UAP, needs 25 hostnames split across <= 10-item lists, or that the container must not fetch packages at boot). |

Headline: **the skill is accurate and does not hallucinate, and its diagnostic and DVT selection were exactly right for this agent. Its weakness is depth on the Pattern 1 path: it under-specifies the egress gateway, treats #7 as optional when #6 egress makes it mandatory, and provides scaffolds mainly for Pattern 2.**

## 3. What the skill got right (worth keeping)

- The **T1-T10 to Required-controls mapping** produced a defensible, minimal set with written omit reasons. A reviewer can see why VPC-SC, SGP, Sandbox, Memory IAM, and Knowledge Catalog are absent.
- The **"identity is immutable at creation" rule** is correct and important; it is the single most expensive thing to get wrong, and the skill puts it in Critical Rules.
- **Negative DVTs produced real evidence**: the pass criteria named the exact artifacts that exist (`principalSubject`, HTTP 403 from the gateway, Model Armor verdicts). Nothing had to be invented to score them.
- The **V1 / DRY_RUN warning** in `starter_snippets.md` is validated by prior art in the same project.
- The **two-layer framing** explained the one injection Model Armor let through (business-rule, not PI) without needing further theory.
- The Critical Rules kept the design pass read-only and prevented dry-run from being counted as a pass.

## 4. Guidance gaps found (ordered by severity)

1. **Egress #6 requires #7 and is default-deny.** The skill never states that an Agent-to-Anywhere gateway blocks all egress until a `REQUEST_AUTHZ` IAP extension and an IAM UAP grant `egressViaIAP`, nor that Pattern 1 therefore cannot omit #7 if egress is enabled. A partner following the skill would bind the gateway and get HTTP 498 / "Egress request is not authorized" on every call. The official docs do say this; the skill should too, or should scope Pattern 1's #6 to ingress-only and say so.
2. **Least-privilege re-grant after enabling Agent Identity.** Switching `identity_type` changes the principal; grants that implicitly worked under the service agent stop working. The skill should list "grant the agent principal the roles its tools need" as a Day-1 step immediately after #1.
3. **Essential-API allowlist mechanics.** The 10-hostname-per-condition limit, the need for mTLS and REP hostname variants, and the fact that the tool's own API (here `vectorsearch.*`) must be added to the platform list are all absent. The skill mentions "allowlist essential APIs (avoids HTTP 498)" in one clause.
4. **Container hygiene for gateway egress.** Nothing warns that a container which resolves packages at start-up will fail behind the gateway. The `CMD` fix is a one-liner once known.
5. **End-user prompts as T4 untrusted text.** State explicitly whether consumer chat input counts; it changes whether Model Armor is Required for every public-facing agent.
6. **Managed retrieval stores (Vector Search, Search, RAG Engine) under T8.** Give an explicit omit path and say what governs them instead (IAM on the store, egress allowlist, and that Data Access audit logs may be off by default).
7. **`agents-cli` as the deployment tool.** The skill's scaffolds assume Terraform; the recipe (and Google's own quick-start) uses `agents-cli`, which exposes `--agent-identity`, `--agent-gateway-ingress/-egress`, `agent_runtime_identity_default`, and `scaffold enhance --agent-gateway`. A short mapping table would save a partner from re-implementing in Terraform.

## 5. Concrete change requests for the skill

| Target file | Change |
| --- | --- |
| `SKILL.md` Step 1, T4 | Add "end-user free-text chat/search input" to the untrusted-text examples. |
| `SKILL.md` Step 1, T8 | Add: "Managed retrieval (Vector Search, Vertex AI Search, RAG Engine) fed from BigQuery: answer NO for #13 unless the agent issues SQL; govern via store IAM + egress allowlist; check Data Access audit logs are enabled." |
| `SKILL.md` Step 3 / Critical Rules | New rule: "**#6 egress is default-deny.** Binding an Agent-to-Anywhere gateway requires a REQUEST_AUTHZ IAP extension (V2, not DRY_RUN) and an IAM UAP granting `iap.googleapis.com/resources.egressViaIAP` for every hostname the runtime calls (platform essentials + each tool API, including `.mtls.` and `.rep.` variants), max 10 hosts per condition list. Pattern 1 cannot omit #7 when #6 egress is enabled." |
| `SKILL.md` Critical Rules | New rule: "After setting `identity_type = AGENT_IDENTITY`, grant the new `principal://agents...` the roles its tools need; prior grants to the service agent no longer apply." |
| `controls_and_patterns.md` Pattern 1 | Either list #7 in the Pattern 1 stack with "(egress gateway prerequisite)" or define Pattern 1 as ingress-gateway-only and say egress upgrades it. |
| `starter_snippets.md` | Add Pattern 1 snippets: ingress + egress gateway YAML, Model Armor authz extension + CONTENT_AUTHZ policy YAML, IAP authz extension + REQUEST_AUTHZ policy YAML, a UAP rules JSON template pre-split into <= 10-host groups, the `agents-cli deploy` flag equivalents of the Terraform block, and the Dockerfile `CMD`/`PATH` note. |
| `dvt_matrix.md` DVT-06 | Restate the 60 s target as "policy update to first denied call; measured 73 s with UAP propagation in Dec 2026; treat <= 60 s as aspirational and record the measured value." |
| `dvt_matrix.md` DVT-04 | Add a non-MCP variant: "for Google-API tools, remove the tool's hostname from the UAP and expect `403 Egress request is not authorized` plus a gateway log entry with `authzPolicyInfo.result = DENIED`." |
| `dvt_matrix.md` DVT-15 | Note that gateway `LoadBalancerLogEntry` records (URL + authz verdict per outbound call) are acceptable attribution evidence when Data Access audit logs are not enabled for the tool's API. |
| `SKILL.md` | Add a "Known recipe pitfalls" pointer: reserved env vars (`GOOGLE_CLOUD_AGENT_ENGINE_*`, `PORT`), empty env values, `uv run` at container start. |

## 6. Comparison to the doc

The skill tracks the Google Doc faithfully; every gap above exists in the doc as well. Items 1-4 in section 4 are the ones most worth fixing in both, because they turn a "right-sized" Pattern 1 (6 controls) into a working deployment only after the partner discovers, on their own, roughly half of the actual work.

## 7. Recommended follow-ups

1. Have an independent coding agent run the skill on the same repo and score B1-B4, B7, B9-B10 and B12 blind; compare to this report.
2. Apply the change requests in section 5 and re-run the live pass to confirm B13 moves from 0.5 toward 1.0 (i.e., a partner can remediate #6 from the skill text alone).
3. Run the same evaluation on a Pattern 2 agent (one with a write tool) to exercise the scaffolds that did not apply here.
