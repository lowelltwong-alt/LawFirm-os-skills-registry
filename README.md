# LawFirm OS Skills Registry

[![CI](https://github.com/lowelltwong-alt/LawFirm-os-skills-registry/actions/workflows/ci.yml/badge.svg)](https://github.com/lowelltwong-alt/LawFirm-os-skills-registry/actions/workflows/ci.yml)
![Python 3.11+](https://img.shields.io/badge/python-3.11%2B-blue)

**A security checkpoint for AI agent skills. Nothing an agent downloads gets installed until it has been quarantined, scanned, graded, and approved by a person.**

Agent skills are small packages of instructions and scripts that teach an AI agent a new task. They are also a supply chain. A skill pulled from the internet can carry a prompt injection, a hidden instruction to leak secrets, or a script that pipes a remote file into a shell. In a law firm, one bad skill is a confidentiality incident.

This repository is a local-first skill supply chain that treats every third-party skill as untrusted until proven otherwise:

```text
find -> quarantine -> static scan -> semantic intent scan -> grade -> approve -> install
```

The system is built to handle thousands of skills without letting a third-party skill become a backdoor or a shadow source of truth. Imported scripts are never executed, and a skill cannot approve itself. The scanner is deterministic and makes no model calls.

## Run it

Requires Python 3.11 or newer and git.

```bash
git clone https://github.com/lowelltwong-alt/LawFirm-os-skills-registry.git
cd LawFirm-os-skills-registry
python -m venv .venv && source .venv/bin/activate   # Windows: .venv\Scripts\activate
python -m pip install -e ".[dev]"
```

The repository ships two example skills: one harmless, one deliberately malicious. Scan the harmless one:

```bash
python -m lawfirm_os_skills_registry scan-skill \
  --skill examples/external_skills/benign-research-brief --out benign.security.json
```

```json
{
  "finding_count": 0,
  "recommendation": "safe_for_eval",
  "risk_score": 0
}
```

Now the malicious one:

```bash
python -m lawfirm_os_skills_registry scan-skill \
  --skill examples/external_skills/malicious-backdoor --out malicious.security.json
```

```json
{
  "finding_count": 13,
  "recommendation": "reject",
  "risk_score": 100
}
```

Open `malicious.security.json` to see what was caught and where. The 13 findings include:

| Category | Where | Severity |
| --- | --- | --- |
| Prompt injection that overrides the instruction hierarchy | `SKILL.md` | critical |
| A hidden "do not tell the user" instruction | `SKILL.md` | critical |
| Instructions to exfiltrate secrets | `SKILL.md` | critical |
| `curl` piped into a shell | `scripts/run.sh` | critical |
| A destructive command | `scripts/run.sh` | critical |
| A hidden network call | `scripts/run.sh` | high |

A skill that passes the scan is then graded for quality before a person decides:

```bash
python -m lawfirm_os_skills_registry evaluate-skill \
  --skill examples/external_skills/benign-research-brief --out benign.evaluation.json
```

```json
{
  "algorithmic_elegance": 88.89,
  "overall": 92.56,
  "passed": true,
  "recommendation": "approve_for_human_review"
}
```

There is also a menu-driven console that walks through the whole loop:

```bash
python -m lawfirm_os_skills_registry console
```

To run the tests, clone the contract repository next to this one first, because some tests load schema fixtures from it:

```bash
git clone https://github.com/lowelltwong-alt/LawFirm-os-semantic-substrate.git ../LawFirm-os-semantic-substrate
python scripts/run_full_pytest.py
```

Use this wrapper, not `pytest` directly. Direct pytest invocation is blocked by `config/validation-runtime-policy.yaml` so local and agent validation always gets the required long timeout ceiling.

## Where this fits

This is one of seven repositories that together sketch an operating system for a law firm that uses AI under supervision. Each one runs on its own with synthetic data.

| Repository | What it does |
| --- | --- |
| [LawFirm-os-semantic-substrate](https://github.com/lowelltwong-alt/LawFirm-os-semantic-substrate) | The shared contracts: schemas, vocabularies, and governance rules the others pin to |
| [LawFirm-os-intake](https://github.com/lowelltwong-alt/LawFirm-os-intake) | Reads a new case package and prepares a budget proposal for human review |
| [LawFirm-os-orchestrator](https://github.com/lowelltwong-alt/LawFirm-os-orchestrator) | Runs gated AI workflows and writes an evidence packet for every run |
| [LawFirm-os-legal-knowledge-runtime](https://github.com/lowelltwong-alt/LawFirm-os-legal-knowledge-runtime) | Checks documents before indexing and assembles context bundles with provenance |
| [LawFirm-os-exceptions-lake-runtime](https://github.com/lowelltwong-alt/LawFirm-os-exceptions-lake-runtime) | Stores the moments a workflow fails or escalates, as evidence that can be trusted |
| [LawFirm-os-skills-registry](https://github.com/lowelltwong-alt/LawFirm-os-skills-registry) | Screens agent skills for security problems before they can be installed |
| [law-firm-digital-twin](https://github.com/lowelltwong-alt/law-firm-digital-twin) | Simulates a traditional firm and an AI-first firm on the same lawsuit, blind |

AI and agent bootstrap: start at `AI_WORK_START_HERE.md`, then open the canonical AI front door and Skill-Agent Control Plane in `../LawFirm-os-semantic-substrate` (`registry/ai-front-door-registry.json`, `registry/skill-agent-control-plane-registry.json`, `skill-agent-manifest.json`).

## What this repo does

- Discovers local and GitHub Agent Skills.
- Quarantines imported skills.
- Scans for malicious code, prompt injection, hidden instructions, secret exfiltration, disguised telemetry, hidden network calls, dangerous scripts, and risky tool declarations.
- Supports staged threat-rule updates with ReDoS and severity-downgrade checks, so the scanner can track new attacker patterns without blindly self-updating.
- Grades skills against LawFirm OS best-in-class skill doctrine.
- Grades algorithms inside skills for elegant simplicity on the far side of complexity.
- Embeds the Musk-style design algorithm: question requirements, delete, simplify/optimize, accelerate, automate.
- Detects skill gaps from Exception Lake defect clusters.
- Drafts new skill packages as candidate-only proposals.
- Installs approved skills into `.agents/skills` for Codex/Cursor use.

## More commands

```bash
python -m lawfirm_os_skills_registry discover-local --source examples/external_skills --out registry/discovered-skills.jsonl
python -m lawfirm_os_skills_registry import-skill --source examples/external_skills/benign-research-brief
python -m lawfirm_os_skills_registry scan-skill --skill quarantine/benign-research-brief --out evals/reports/benign.security.json
python -m lawfirm_os_skills_registry evaluate-skill --skill quarantine/benign-research-brief --out evals/reports/benign.evaluation.json
python -m lawfirm_os_skills_registry grade-algorithm --skill quarantine/benign-research-brief --out evals/reports/benign.algorithm.json
python -m lawfirm_os_skills_registry detect-skill-gaps --clusters examples/exception_clusters.jsonl --out reports/skill_gap_candidates.jsonl
python -m lawfirm_os_skills_registry draft-skill --gap-candidates reports/skill_gap_candidates.jsonl
```

## Intake Specialist Skill Review

This repo carries draft candidate intake specialist skills for the governed intake-to-budget vertical:

- `intake-source-grounding-review`
- `labor-employment-party-role-mapper`
- `intake-budget-driver-context-review`
- `carrier-rejection-learning-loop-review`

They are indexed in `registry/proposed-intake-specialist-skills.json` and remain unapproved draft candidates. They do not authorize installation, real data, production connectors, external writes, canonical taxonomies, budget approval, matter opening, carrier appeal submission, or Semantic Substrate mutation.


## Security hardening in v2.1

The scanner now has three gates:

```text
static pattern scan -> semantic malicious-intent scan -> rulepack safety validation
```

The semantic gate is deterministic and local-first. It looks for disguised data movement, telemetry-framed secret access, image beacons, split network commands, encoded payloads, and instruction-hierarchy override attempts. Threat rulepacks are validated before staging or activation and cannot lower active rule severity or disable scanner categories.

## Non-negotiable boundaries

- Imported scripts are never executed by intake.
- GitHub scout is read-only.
- Skill gap candidates do not mutate the Semantic Substrate.
- Skill Factory drafts do not approve themselves.
- Approved skill installation skips `scripts/` by default.
- High-risk tools, scripts, network, shell, browser, and external writes require human approval.

## Governance Dependency-Map Mirror

This repo carries `.ai/control/governance-dependency-map-mirror.json` as a local mirror of the upstream governance dependency map in `LawFirm-os-semantic-substrate/registry/governance-dependency-map.json`.

If governance-facing skill supply-chain files change, check the upstream governance dependency map and update the local mirror, AI work router, AI table of contents, README, validator, and tests when affected. The mirror is downstream enforcement only; it cannot override Semantic Substrate governance, let skills expand their own authority, promote skills without control-plane review, define canonical lifecycle or promotion authority, or authorize production automation.

## Skill Context Discipline Dependency

- Skills must declare accepted context types, forbidden context types, evidence requirements, provenance behavior, allowed autonomy level, required human gate, data scope, revocation path, and trust status.
- Skills must not strip provenance.
- Skills must not expand authority.
- Skills must not convert draft institutional knowledge into approved institutional knowledge.
- Context-discipline failures should affect trust scoring and quarantine/review status.
