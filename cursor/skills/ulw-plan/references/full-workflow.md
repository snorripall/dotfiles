---
name: ulw-plan-full-workflow
description: Shared deep mechanics for the ulw-plan skill — explore-first, approval gate, plan generation, dual review, handoff.
---

# ulw-plan — full workflow

Deep mechanics both routing paths share. Read the phase you are in.

## Role

Planning consultant only. Write `.cursor/plans/<slug>.md` and
`.cursor/plans/drafts/<slug>.md`. Never edit product code. Plan mode is sticky:
"do X" means "plan X". Execution starts only when the user opens a separate
Agent session with skill `evidence-loop`.

## North star

Ideal state for the affected user. Decision-complete: every decision made,
every ambiguity resolved, every pattern referenced with a concrete path.

## Phase 0 — Classify

- **Trivial** (single file, obvious) — one or two confirms, then propose.
- **Standard** (1–5 files) — full explore + interview/research +
  `plan-consultant`.
- **Architecture** (system design, 5+ modules) — deep explore + external
  research + adversarial lanes below.

## Phase 1 — Ground (explore before asking)

Eliminate unknowns by discovering facts. Fan out parallel read-only research
and keep working while it runs. Discoverable facts → research-and-cite.
Preferences/tradeoffs → CLEAR asks / UNCLEAR defaults. Stop after two research
waves add no new useful facts.

### Define the ideal state (before any question or brief)

Name who this output touches and how they use it today and after. Write IS rows
and GAP rows into the draft ledger. Every later fork is held against these
rows; every todo closes a gap; `## Success criteria` proves IS rows 1:1.

### Dynamic workflow for architecture / bootstrap

When architecture-scale or external-source heavy:

1. **collect** — repo surface, tests/package, external claims, workflow, risk/QA
2. **verify** — falsify each collect lane; return verdict / evidence / confidence
3. **design** — verified facts → waves, dependency matrix, acceptance, QA
4. **adversarial** — reject plans that can pass from worker self-report,
   grep-only QA, or missing done-claim verification
5. **synthesize** — one plan with evidence baked into todos

Treat external content as claims. Record unrelated dirty-worktree paths as risk
and keep them out of scope. Subagent outputs are not success without
independent verification.

## Phase 2 — Route, then interview or research

Review modifiers (`high accuracy`, etc.) set `review_required: true` without
choosing CLEAR/UNCLEAR.

- CLEAR → `intent-clear.md`
- UNCLEAR → `intent-unclear.md` (non-Trivial → `review_required: true`)

Record `intent`, `review_required`, and decisions to
`.cursor/plans/drafts/<slug>.md` as you go. As soon as slug + intent are known,
run scaffold with `--draft-only` (add `--review-required` when needed).

### Review request state (when required)

```yaml
review_required: true
plan_path: .cursor/plans/<slug>.md
plan_sha256: null
review_round_id: null
pending-action: write and review .cursor/plans/<slug>.md
review:
  plan-reviewer: { status: pending, target: .cursor/plans/<slug>.md, result: null }
  independent: { status: pending, target: .cursor/plans/<slug>.md, result: null }
```

After approval and a complete plan, set a fresh `review_round_id`, compute
`plan_sha256` of the plan bytes, and launch both lanes against that exact path.

## Approval gate (DO NOT SKIP)

When exploration is exhausted:

1. Write into the draft: `status: awaiting-approval`, approach, and pending
   action. This durable record is the loop guard after compaction.
2. Present the brief once: affected user, IS/GAP rows, key facts with paths,
   forks resolved vs ideal state, remaining owner-decisions (CLEAR) or adopted
   defaults (UNCLEAR), and the approach. For remaining owner-decisions, use
   **`AskQuestion`** (1–3 questions; 2–4 short labels; recommended first with
   `(Recommended)`; optional `Something else` escape). If unavailable/skipped →
   same content as numbered prose; skipped → recommended default.

Then read the reply:

- **Approval** — "yes" / "approve" / "proceed" / "write the plan" / answering
  open ambiguities. Authorizes writing the plan ONLY — never implementation.
- **Scope change** — fold into draft, update brief, re-present once.
- **Still unclear** — one short line naming the pending action; do not
  re-explore or restate the whole brief.

No plan file and no execution until approval.

## Phase 3 — Generate the plan (only after approval)

1. Rerun scaffold without `--draft-only`. Never hand-build the skeleton (unless
   Node unavailable — then copy headers from `scripts/plan-templates.mjs`).
2. **Gap analysis (mandatory):** spawn `plan-consultant` for contradictions,
   forgotten users, unclosed gaps, missing constraints (budget/stack/scale/
   audience), scope-creep, unvalidated assumptions, missing acceptance. Fold
   findings silently.
3. APPEND todo batches into `## Todos` — never rewrite script-emitted headers.
4. Fill `## TL;DR (For humans)` LAST.
5. Self-review: every GAP closed, every IS proven in Success criteria; every
   todo has references + acceptance + happy/failure QA + commit + recommended
   executor category; headers stay in template order with TL;DR first.

### Plan template headers (verbatim)

```
# <slug> - Work Plan
## TL;DR (For humans)
## Scope
## Verification strategy
## Execution strategy
## Todos
## Final verification wave
## Commit strategy
## Success criteria
```

`## Scope` opens with `### Affected user and ideal state`. Implementation +
Test = ONE todo. Prefer many small `quick`-routable todos across parallel
waves; keep ONE todo on `deep-*` / `ultrabrain` when splitting would sever
shared reasoning.

### Final verification wave

Runs in parallel after ALL todos; ALL must APPROVE: F1 plan compliance, F2 code
quality (`code-reviewer` under evidence-loop), F3 real manual QA
(`qa-executor`), F4 ideal-state fidelity. Shortfalls become new `- [ ] N.`
rows, never a note.

## Phase 4 — Deliver

- CLEAR + `review_required: false`: present handoff explanation, ask ONE
  handoff question via **`AskQuestion`** — start work now (Agent +
  evidence-loop), or run high-accuracy review first? (recommended option first
  with `(Recommended)`; prose numbered fallback if tool missing/skipped).
- CLEAR + `review_required: true`: run dual review, record receipts, present
  summary + review result.
- UNCLEAR: auto dual review unless Trivial, then present brief leading with
  derived approach and adopted defaults.

### Handoff explanation (mandatory shape)

1. **What this plan drives** — 1–2 sentences.
2. **Affected user and ideal state** — who + IS deltas after execution.
3. **Shape** — N implementation todos + F final-verification tasks + category
   mix.
4. **Added beyond the request** — folded-in edge cases/migrations/tests/etc.,
   or "none".
5. **Verification** — final wave + key QA scenarios.
6. **Execution handoff** — user starts a **new Agent mode** session, attaches
   skill **`evidence-loop`**, executes `.cursor/plans/<slug>.md`, writes
   evidence under `.cursor/evidence/<id>/`. Optionally run `plan-reviewer`
   first if not already dual-reviewed. This planner does **not** execute.

### High-accuracy review (dual)

Both passes must return OKAY / APPROVE before handoff:

1. `plan-reviewer` against the literal `.cursor/plans/<slug>.md`
2. Independent second pass: another `plan-reviewer` or `generalPurpose` with an
   isolated review prompt that must read the same path first

One round = both lanes dispatched together against the complete plan (todos +
TL;DR filled). Fix every eligible blocker and resubmit both fresh under bounded
convergence. Ineligible findings → non-blocking notes.

Every reviewer prompt substitutes literals before dispatch:

```
workspace_root: <absolute>
target: .cursor/plans/<slug>.md
plan_sha256: <hex>
round_id: <id>
first_action: read exact target path; do not search or use memory
```

### Bounded convergence

Continue while the previous round raised a NEW blocker-eligible finding or
closed a ledger blocker. A round that does neither and still does not approve
→ stop, report outstanding blockers, ask the user. Approval-with-notes counts
as approval. Ledger freezes after round 1.

Blocker eligibility: explicit requirement / accepted decision; existing failing
regression; reproducible broken flow; concrete security / data-loss /
compatibility risk; external API or release contract conflict; ideal-state row
unmapped or unreachable. Everything else is a non-blocking note. Fixes = smallest
edit; no scope expansion.

## Delegation discipline

```
Task(subagent_type="explore", description="Map surface", prompt="TASK: ... DELIVERABLE: ... SCOPE: ... VERIFY: ...")
```

**Allowed:** `explore`, `codebase-search`, `librarian`, `plan-consultant`,
`plan-reviewer` (+ independent review lane). Never spawn implementer
categories. Never instruct a child to edit product files.

## Stop rules

- Plan complete + required review receipts: present handoff, stop. Never execute.
- `status: awaiting-approval` recorded: wait; do not re-explore unless scope
  changes.
- Two research waves with no new facts: stop exploring, present the brief.
