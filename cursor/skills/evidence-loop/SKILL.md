---
name: evidence-loop
description: >-
  File-based goals/criteria/evidence/checkpoint loop under .cursor/evidence/<id>/.
  Use when running durable evidence-bound delivery, manual QA, quality gates, or
  when orchestrating code-reviewer, qa-executor, and gate-reviewer. Triggers:
  evidence-loop, evidence loop, quality gate, checkpoint criteria, manual QA
  matrix, reviewer trio.
---

# Evidence Loop

Portable goals → criteria → evidence → checkpoint workflow. State lives in
project files under `.cursor/evidence/<id>/`. No external toolkit CLI.

## When to use

- Multi-step delivery that must be proven, not claimed
- Final quality gate before "done" / PR handoff
- Resume after compaction: recover from on-disk artifacts, never re-plan from memory

## Layout

Pick an `<id>` (slug from the task; caller may override the root path).

```
.cursor/evidence/<id>/
├── brief.md                 # objective, constraints, stop condition
├── goals.md                 # goals + success criteria (source of truth)
├── status.md                # derived snapshot: active goal, pending/pass/fail/blocked
├── ledger.jsonl             # append-only audit trail
├── steer.md                 # accepted/rejected steering proposals (optional mirror)
├── artifacts/               # transcripts, screenshots, dumps, diffs
│   └── ...
├── code-review.md           # code-reviewer report
├── qa-matrix.md             # qa-executor matrix + evidence pointers
├── gate-review.md           # gate-reviewer final report
└── quality-gate.json        # structured gate package (final checkpoint)
```

Create the directory before writing. Prefer project-relative paths in reports.

## Bootstrap

1. **Create** `brief.md` with objective, constraints, and one-line stop condition:
   `Stop when: <exact observable outcome>`.
2. **Create** `goals.md` with atomic goals. Each goal lists success criteria with:
   - `id`, `scenario` (inputs + binary pass/fail), `channel`, `expectedEvidence` path
   - essential vs optional
3. **Create** empty `ledger.jsonl` and a starter `status.md`.
4. Do not edit product code until bootstrap files exist.

### Criteria quality

Reject vague criteria ("verify it works"). Every criterion names a real surface:

| Channel | Typical artifact |
|---------|------------------|
| cli / terminal | `artifacts/*.txt` transcript or log |
| http | `artifacts/*-http.txt` status+headers+body |
| browser / gui | screenshot/image under `artifacts/` |
| data | before/after diff under `artifacts/` |

Tests support a claim; they alone never prove done.

## Status

Keep `status.md` current after every evidence or checkpoint write:

```markdown
# Status — <id>
- Active goal: <goal-id or none>
- Criteria: pass=N fail=N blocked=N pending=N
- Frozen tree: <git rev-parse --short "HEAD^{tree}" or n/a>
- Gate: not-started | in-progress | APPROVE | REJECT
- Blockers: <none or list>
```

After compaction, read `brief.md` + `goals.md` + `ledger.jsonl` + `status.md` first.

## Evidence

For each criterion cycle:

1. Run the named scenario on the real surface (or dispatch `qa-executor` for heavy flows).
2. Write a non-empty artifact under `artifacts/`.
3. Stamp the capture tree: `$(git rev-parse --short "HEAD^{tree}")`.
4. Update the criterion row in `goals.md` (`pass` | `fail` | `blocked`) with the artifact path.
5. **Append** one JSON line to `ledger.jsonl` (never rewrite history):

```json
{"at":"<ISO-8601>","kind":"evidence_captured","goalId":"g1","criterionId":"c1","status":"pass","evidence":"<observable> @tree:<short> | cleanup: <receipt>","artifact":"artifacts/..."}
```

Other `kind` values: `criterion_failed`, `criterion_blocked`, `checkpoint`, `steering_accepted`, `steering_rejected`, `annotate`, `gate_lane`.

Missing artifact or missing cleanup receipt → record `blocked`, not `pass`.

## Ledger / steer conventions

- **Ledger** is append-only JSONL. One event per line. Re-read the tail before resume.
- **Steer** only with evidence-backed plan mutations (add/split/revise criterion, mark blocked/superseded, annotate). Write a proposal block, then append a ledger entry:

```markdown
## Proposal <ISO-8601>
- kind: revise_criterion | add_subgoal | split_subgoal | mark_blocked_superseded | annotate
- target: <goal/criterion id>
- rationale: <why>
- evidence: <pointer>
- decision: accepted | rejected
```

Natural-language "change the plan" without evidence is not a steer. Reject and log `steering_rejected`.

## Checkpoint

When a goal's required criteria pass (or the goal is failed/blocked):

1. Verify criterion statuses in `goals.md` match artifacts on disk.
2. Append a `checkpoint` ledger line with status `complete` | `failed` | `blocked`.
3. Update `status.md`; advance to the next pending goal.
4. Caps: 3 identical same-criterion failures → checkpoint failed; 5 cycles/goal without required passes → checkpoint failed.

Final aggregate checkpoint requires the quality gate below.

## Reviewer trio

Invoke these subagents for the **final** aggregate (all plan criteria `pass`), or when the user asks for a quality gate / review of completed work.

| Order | Agent | Writes | When |
|-------|-------|--------|------|
| 1 (parallel) | `code-reviewer` | `code-review.md` | Diff/quality/slop review of the frozen change |
| 1 (parallel) | `qa-executor` | `qa-matrix.md` + `artifacts/` | Hands-on QA matrix; real-surface evidence |
| 2 (after both) | `gate-reviewer` | `gate-review.md` + validates `quality-gate.json` | Final OKAY/REJECT over review+QA+criteria |

Rules:

- **Freeze first** — no more edits/rebases before the gate. Re-run stale PASS criteria whose `@tree:` differs from current `HEAD^{tree}`.
- Spawn `code-reviewer` and `qa-executor` together; wait for both reports on disk.
- Only then spawn `gate-reviewer` with paths to brief, goals, both reports, and artifacts.
- Gate approval binds to frozen tree + full commit SHA. Append one `gate_lane` ledger line per passing lane (`code-review`, `manual-qa`, `gate-review`) with SHA + report path.
- A later amend/rebase needs fresh lane stamps even if the tree hash is identical; content changes need a delta re-review.
- Do not invent a pass from chat memory. Missing/empty report → incomplete gate.

Prompt each child with: `TASK`, `DELIVERABLE`, `SCOPE`, `VERIFY`, plus absolute/project paths to the evidence root.

## Gate checklist

Before claiming done / opening a PR:

- [ ] `brief.md` stop condition fundamentally met in observable behavior
- [ ] Every success criterion in `goals.md` is `pass` with a non-empty artifact path
- [ ] Artifacts exist under `.cursor/evidence/<id>/artifacts/` (or caller path)
- [ ] Evidence strings stamp `@tree:` matching frozen `HEAD^{tree}` (or re-captured)
- [ ] `code-review.md` exists, non-empty, recommendation `APPROVE` (or blockers listed)
- [ ] `qa-matrix.md` exists; each row points at real artifacts; adversarial N/A noted
- [ ] `gate-review.md` exists; overall `APPROVE` / `[OKAY]` with no open blockers
- [ ] `quality-gate.json` written and consistent with the three reports
- [ ] Ledger has `gate_lane` entries for all three lanes at the frozen SHA
- [ ] Baseline build/lint/test ran (necessary, not sufficient)

Minimal `quality-gate.json` shape:

```json
{
  "codeReview": {
    "by": "code-reviewer",
    "recommendation": "APPROVE",
    "reportPath": ".cursor/evidence/<id>/code-review.md",
    "evidence": "...",
    "blockers": []
  },
  "manualQa": {
    "by": "qa-executor",
    "status": "passed",
    "evidence": "...",
    "artifactRefs": [{ "id": "a1", "kind": "cli-transcript", "description": "...", "path": "artifacts/..." }]
  },
  "gateReview": {
    "by": "gate-reviewer",
    "recommendation": "APPROVE",
    "reportPath": ".cursor/evidence/<id>/gate-review.md",
    "evidence": "...",
    "blockers": []
  },
  "criteriaCoverage": {
    "totalCriteria": 0,
    "passCount": 0,
    "originalIntent": "...",
    "desiredOutcome": "...",
    "userOutcomeReview": "..."
  }
}
```

## Stop rules

- Stop when the user's problem is actually solved **and** the gate checklist is green.
- Do not regenerate evidence for polish after a clean gate.
- If blocked on the user, checkpoint `blocked` with reason and stop.
