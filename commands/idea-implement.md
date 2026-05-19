---
description: Run the Implementation phase — the IO Agent plans, spawns subagents, writes real code, and runs tests.
---

# /idea-implement — Implementation phase

Activates the **Implementation Owner (IO) Agent** to build the idea: plan the
work, spawn Developer / Tester / Reviewer / Infrastructure subagents, write
real code, and run tests.

First, read `${CLAUDE_PLUGIN_ROOT}/plugin-resources/orchestration-rules.md` and follow it, especially the
"Ideas and the active idea" section. The rules below are specific to this
command.

## Step 0 — Resolve the active idea

Read `.idea-builder/ideas-index.json`.

- If it does not exist or `active_idea` is null, tell the human to start an
  idea with `/idea "<description>"` and stop.
- Resolve the active idea's folder, `.idea-builder/ideas/NNNN-slug/`.
- **State plainly which idea you are operating on** — e.g. "Operating on idea
  0002 — admin-dashboard." If this is not the intended idea, the human can
  switch with `/idea-switch` and re-run this command.

Below, `<idea>/…` means files inside the active idea's folder.

## Step 1 — Validate run state

Read `<idea>/run-state.json`.

- If `phases.solution.status` is not `complete`, the SA phase is not done.
  Tell the human to run `/idea-sa` first and stop.
- If `gates.solution.approved` is not `true`, the Solution Document has not
  been approved. Tell the human the SA gate must be approved before
  implementation and stop.
- If `phases.implementation.status` is already `complete`, implementation has
  already run. Tell the human, point them to
  `<idea>/05-implementation/implementation-summary.md`, and ask whether
  they want to re-run the phase before proceeding. Only continue if they
  confirm.

This command is also the re-entry point for a **loop-back to the
implementation phase**. If the idea's `run-state.json` shows a pending
loop-back targeting `implementation`, run the phase with that blocker context
supplied to the IO Agent.

## Step 2 — Run the Implementation phase

1. Set `<idea>/run-state.json`: `current_phase: "implementation"`,
   `current_status: "in_progress"`. Append "PHASE STARTED — implementation" to
   `<idea>/master-log.md`.
2. Load `.claude/agents/io-agent.md` and follow it exactly. The IO Agent will:
   - Write `<idea>/05-implementation/implementation-plan.md` (work breakdown,
     milestones, test strategy).
   - Write `<idea>/05-implementation/subagent-structure.md` documenting each
     subagent's role, responsibilities, and verbatim input prompt.
   - Execute the build — spawn Developer / Tester / Reviewer / Infrastructure
     subagents, write real code, run tests — recording progress in
     `<idea>/05-implementation/build-log.md`.
   - Produce `<idea>/05-implementation/implementation-summary.md`.
   - Batch any genuinely undecided implementation questions to the human and
     log them to `<idea>/05-implementation/qa-log.md`.
3. If the IO Agent raises a blocker (e.g. the Solution Document proves
   infeasible during the build), follow the loop-back protocol in
   `orchestration-rules.md` — the target would be the solution phase.

## Step 3 — IO approval gate

When the build is complete and tests pass (or remaining failures are
documented and accepted):
1. Set `current_status: "awaiting_gate"`. Append
   "GATE PRESENTED — implementation".
2. Present the implementation summary and test results to the human and ask:
   **approve** / **reject with feedback** / **raise a loop-back**.
   - **Approve** → set `phases.implementation.status: "complete"`,
     `phases.implementation.completed_at`,
     `gates.implementation.approved: true` and its timestamp. Append
     "GATE APPROVED — implementation".
   - **Reject with feedback** → re-run the IO Agent with the feedback appended.
     Append "GATE REJECTED — implementation".
   - **Loop-back** → run the loop-back protocol in `orchestration-rules.md`.

## Step 4 — Stop and report

When the implementation phase is complete and the gate approved:
1. Refresh `updated_at` in `<idea>/run-state.json`, and mirror
   `current_phase` / `current_status` into the idea's entry in
   `.idea-builder/ideas-index.json`.
2. Append "PHASE COMPLETED — implementation" to `<idea>/master-log.md`.
3. Tell the human what was built, where the summary is
   (`<idea>/05-implementation/implementation-summary.md`), and that
   assurance is run with `/idea-assurance`.

Do not start the assurance phase. This command ends here.
