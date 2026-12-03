---
name: ulw-plan-intent-clear
description: CLEAR-intent path — user knows the outcome; ask only genuine forks, with WHY.
---

# ulw-plan — CLEAR intent

Read this when INTENT ROUTING resolved to CLEAR: the user knows the desired
outcome and the only open items are preferences/tradeoffs the repo cannot
answer. Also entered from the on-the-fence tie-break (ask exactly one question).

## Stance

The user owns the outcome; genuine forks exist that only they can decide.
Research first to ground, THEN ask the surviving forks. High-accuracy review is
optional only when `review_required` is false; if the user already asked for
high accuracy, run the review after approval instead of offering it.

## Research protocol

Explore-before-asking. Dispatch parallel read-only research in one turn —
`explore` / `codebase-search` / `librarian` — and use direct read/grep while it
runs. Facts-vs-decisions triage in FRONT of the two filters: if the
repo/system/docs can answer it, explore and present a cited confirmation; if
only the user can answer it, it may proceed to the interview. Stop at
sufficiency; never re-explore to double-check.

## Interview

TOPOLOGY LOCK first: enumerate the 1–6 top-level components that can each
succeed or fail independently, confirm them in ONE turn, and record them in the
draft's Components ledger.

Then the TWO FILTERS (full definition in SKILL.md): (1) evidence-answerable →
explore; (2) ideal state / intent + defensible default settles it → resolve and
record, EXCEPT owner-decisions, which always survive as questions.

ASK WITH WHY: name what you explored, why it did not resolve, and which part of
the plan forks on the answer. Prefer **`AskQuestion`** for every fixed-choice
owner-decision (1–3 questions per call; 2–4 short option labels; recommended
option first, labeled `(Recommended)`; optional `Something else (I will type
it)` escape). If `AskQuestion` is unavailable or skipped → same content as
numbered prose; a skipped question resolves to the recommended default. Always
confirm test strategy (TDD / tests-after / none — agent-executed QA is always
included).

CLEARANCE CHECK after each turn: affected user named, ideal-state and gap rows
recorded? objective defined? scope IN/OUT explicit? approach decided? test
strategy confirmed? constraints swept (budget / stack / scale / audience)? no
blocking ambiguity left? Any NO → next question; all YES → approval brief and
stop.

## Approval and deliver

Run the durable approval gate (`full-workflow.md`): present the brief once with
findings (paths), the approach, and EVERY surviving owner-decision via
**`AskQuestion`** (recommended option first with `(Recommended)`; prose
numbered fallback if the tool is missing/skipped); then wait for the user's
explicit okay. After approval: scaffold the files, run mandatory
`plan-consultant` gap analysis, APPEND the todos, fill the human TL;DR last.
Then either run the dual high-accuracy review if `review_required: true`, or
present the handoff explanation and ask ONE handoff question via
**`AskQuestion`** — start work now (Agent + evidence-loop), or run the dual
high-accuracy review first? (prose numbered fallback if needed). Never begin
execution.

## Worked example

Request: "add a 5/min-per-IP rate-limit to `/login`".

1. Explore → auth middleware, existing limiter util, Redis client.
2. Affected user and ideal state: person signing in through a balancer; IS rows —
   one count per IP across nodes, over-limit reply with retry timing, legitimate
   user never sees a reset or silent drop. Topology: one active component —
   "login rate-limit".
3. Storage backend = Redis (settled by ideal state, recorded not asked). Surviving
   owner-decision: over-limit response (default = 429 + Retry-After).
4. Approval brief → okay → scaffold → append todos → deliver (or dual review if
   required).
