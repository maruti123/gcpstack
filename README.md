# gcpstack

Open umbrella repository for Google Cloud & Gemini partner projects, reusable coding agent skills, reference starters, and validation utilities.

## Repository Layout

```text
gcpstack/
├── skills/cloud/       # Agent skills (structured to match github.com/google/skills for easy upstream PRs)
├── projects/           # Standalone reference apps, Terraform starters, and validation harnesses
└── docs/               # Companion guides and architecture notes
```

## Current Projects & Skills

| Type | Name | Path | Summary |
| --- | --- | --- | --- |
| **Skill** | **gemini-agent-governance** | [`skills/cloud/gemini-agent-governance`](skills/cloud/gemini-agent-governance/SKILL.md) | T1–T10 governance diagnostic, Pattern 1/2/3 control stack selection, Gate 1 Design Sign-Off Sheet, DVT-01 to DVT-15 negative test checklist, and Day-1 partner-owned ADK `BasePlugin` / Terraform / IAM v3 UAP scaffolds. |

## Quick Start (Installing a Skill)

Clone the repo and copy any skill under `skills/cloud/` into your coding agent's skills directory (Gemini CLI, Claude Code, Antigravity, Cursor):

```bash
git clone https://github.com/maruti123/gcpstack.git
mkdir -p .agents/skills
cp -r gcpstack/skills/cloud/gemini-agent-governance .agents/skills/
```

## Conventions

- **Public-safe only:** Use public Google Cloud documentation and GA/Public Preview capabilities only.
- **Upstream-ready skills:** Keep skills under `skills/cloud/<skill-name>/SKILL.md` so validated skills can be PR'd directly to [`github.com/google/skills`](https://github.com/google/skills/tree/main/skills/cloud) without restructuring.
- **Self-contained projects:** Place standalone codebases, Terraform modules, or test harnesses under `projects/<project-name>/` with their own `README.md`.
