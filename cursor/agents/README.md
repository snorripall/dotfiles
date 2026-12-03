# Custom subagents — overlap cheat-sheet

User-global agents in `~/.cursor/agents/`. Use this sheet to pick the right lane versus built-in Explore / Browser / bugbot / security-review / plan / general-purpose.

## Personas (7)

| Agent | Prefer this when… | Prefer built-in / other when… |
|-------|-------------------|-------------------------------|
| `codebase-search` | Thorough structured search: intent analysis, absolute paths, answer, next steps | **Explore** for quick parallel fan-out / “find X fast” |
| `librarian` | Remote OSS/docs research with permalinks (`gh` / HTTPS, read-only) | **Explore** / local Grep for in-repo code; **general-purpose** for mixed implement+research |
| `plan-consultant` | Pre-plan intent, ambiguity, and AI-slop analysis before writing a plan | **plan** when you already know the ask and need an implementation plan authored |
| `plan-reviewer` | One-shot plan OKAY/REJECT for `.cursor/plans/*.md` (or an explicit path) | **plan** to author/revise the plan; consultant for pre-plan clarity |
| `code-reviewer` | Diff/quality/slop review artifact under `.cursor/evidence/<id>/` | **bugbot** for automated PR bug finding; **security-review** for security-focused change review |
| `qa-executor` | Manual QA matrix + real-surface evidence (cli/http/browser/gui/data) | **Browser** alone for ad-hoc page clicks; this agent owns the matrix + artifacts |
| `gate-reviewer` | Final gate over code-review + QA + criteria (`quality-gate.json`) | Not a substitute for bugbot/security-review; runs last in the evidence-loop trio |

Reviewer trio order: freeze → `code-reviewer` ∥ `qa-executor` → `gate-reviewer`. See skill `evidence-loop`.

## Category workers (10)

| Agent | Prefer this when… | Prefer built-in / other when… |
|-------|-------------------|-------------------------------|
| `ultrabrain` | Hardest reasoning / novel synthesis where raw horsepower matters | **general-purpose** for ordinary multi-step work |
| `deep-high` | Large, cross-module, concurrency/security/migration-class implementation | Escalation target from `deep-low`; not for tiny edits |
| `deep-low` | Substantial but bounded deep work; may emit `ESCALATE: deep-high` | Trivial one-liners → `quick`; unclear sizing → `unspecified-*` |
| `quick` | Tiny mechanical edits, renames, obvious one-file fixes | Anything needing design judgment → architect / deep-* |
| `unspecified-low` | Default light implementation when difficulty is unclear but likely small | Clear tiny → `quick`; clearly hard → `deep-high` / `ultrabrain` |
| `unspecified-high` | Default high-rigor worker when difficulty is unclear but stakes are high | Known-small → `quick` / `unspecified-low` |
| `architect` | Implement-and-verify / advisory system design and debug structure | **plan** to author the implementation plan; architect executes/advises design |
| `visual-engineering` | UI/visual implementation with observe-each-change screenshots | **Browser** for pure navigation/QA driving; pair Browser under this agent for shots |
| `artistry` | Taste-led creative/visual direction beyond layout engineering | `visual-engineering` for production UI implementation rigor |
| `writing` | Prose, docs, narrative, copy | Code/docs-as-code with tests → an implementation lane + review |

## Built-ins quick map

| Built-in | Role vs custom agents |
|----------|----------------------|
| **Explore** | Fast codebase fan-out; complement with `codebase-search` for structured deep answers |
| **Browser** | Page interaction / screenshots; used by `visual-engineering` and `qa-executor`, does not own the QA matrix |
| **bugbot** | Automated bug review of changes; complements `code-reviewer` (quality/slop artifact) |
| **security-review** | Security-focused change review; use instead of/in addition to `code-reviewer` when security is the ask |
| **plan** | Implementation plan author (TUI/`plan.md`); not `plan-consultant` (pre-plan) or `plan-reviewer` (OKAY/REJECT) |
| **general-purpose** | Default catch-all; pick a named lane when effort, specialty, or review role is clear |

## Evidence paths

Reviewer writers use `.cursor/evidence/<id>/` (or a caller-provided root). Orchestration skill: `evidence-loop`.

## Planning skill

Skill `ulw-plan` (under `~/.cursor/skills/ulw-plan/`) is sticky plan-only: drafts at `.cursor/plans/drafts/<slug>.md`, plans at `.cursor/plans/<slug>.md`. Uses `plan-consultant` for gap analysis and `plan-reviewer` for dual high-accuracy review. Execution handoff is a separate **Agent** session with `evidence-loop` — not a fifth product mode next to Plan / Debug / Multitask / Ask.
