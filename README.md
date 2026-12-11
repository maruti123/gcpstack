# gcpstack

Curated Google Cloud & Gemini agent skills built to match the [`github.com/google/skills`](https://github.com/google/skills) directory layout (`skills/cloud/<skill-name>/SKILL.md`), so validated skills can be upstreamed cleanly via PR.

## Available Skills

| Skill | Path | Purpose |
| --- | --- | --- |
| **gemini-agent-governance** | [`skills/cloud/gemini-agent-governance`](skills/cloud/gemini-agent-governance/SKILL.md) | Interactive T1–T10 governance diagnostic, Pattern 1/2/3 control stack selection, Gate 1 Design Sign-Off Sheet, DVT-01 to DVT-15 negative test checklist, and Day-1 partner-owned ADK `BasePlugin` / Terraform / IAM v3 UAP scaffolds for Gemini agents on Google Cloud. |

## Quick Install

Clone and point your coding agent (Gemini CLI, Claude Code, Antigravity, Cursor) at `skills/cloud/gemini-agent-governance`:

```bash
git clone https://github.com/maruti123/gcpstack.git
```

Or copy a single skill into your project's `.agents/skills/` (or `~/.gemini/skills/`) directory:

```bash
mkdir -p .agents/skills
cp -r gcpstack/skills/cloud/gemini-agent-governance .agents/skills/
```

## Scope

- All skills here use public Google Cloud documentation and GA/Public Preview capabilities only.
- Partner-owned app-layer governance checks are built with [ADK Plugins](https://adk.dev/plugins/) (`BasePlugin`) and [ADK Callbacks](https://adk.dev/callbacks/).
- Infrastructure config generation delegates to official skills in [`github.com/google/skills`](https://github.com/google/skills/tree/main/skills/cloud).
