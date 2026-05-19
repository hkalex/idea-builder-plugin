---
description: Run the Solution Architect phase — scans the codebase (if existing) and produces the Solution Document.
---

# /idea-sa — Solution Architect phase

Activates the **SA Agent** to produce the technical solution, design, and
architecture.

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

- If `phases.business.status` is not `complete`, the BA phase is not done.
  Tell the human to run `/idea-ba` first and stop.
- If `gates.business.approved` is not `true`, the BRD has not been approved.
  Tell the human the BA gate must be approved before solution work and stop.
- If `phases.solution.status` is already `complete`, the Solution Document
  already exists. Tell the human, point them to
  `<idea>/03-solution/solution.md`, and ask whether they want to re-run
  the phase before proceeding. Only continue if they confirm.

This command is also the re-entry point for a **loop-back to the solution
phase**. If the idea's `run-state.json` shows a pending loop-back targeting
`solution`, run the phase with that blocker context supplied to the SA Agent.

## Step 2 — Run the Solution phase

1. Set `<idea>/run-state.json`: `current_phase: "solution"`,
   `current_status: "in_progress"`. Append "PHASE STARTED — solution" to
   `<idea>/master-log.md`.
2. Load `.claude/agents/sa-agent.md` and follow it exactly. The SA Agent will:
   - If `codebase_mode` is `existing`, scan the codebase at `codebase_paths`
     and write `<idea>/03-solution/codebase-scan.md` (read-only — no code
     changes in this phase).
   - Batch its technical questions to the human, log all Q&A to
     `<idea>/03-solution/qa-log.md`.
   - Produce `<idea>/03-solution/solution.md`.
3. If the SA Agent raises a blocker (e.g. a requirement is infeasible, or the
   codebase contradicts the BRD), follow the loop-back protocol in
   `orchestration-rules.md` — the target may be the business or interview
   phase.

## Step 3 — SA approval gate

When the Solution Document is ready:
1. Set `current_status: "awaiting_gate"`. Append "GATE PRESENTED — solution".
2. Present the Solution Document to the human and ask: **approve** / **reject
   with feedback** / **raise a loop-back**.
   - **Approve** → set `phases.solution.status: "complete"`,
     `phases.solution.completed_at`, `gates.solution.approved: true` and its
     timestamp. Append "GATE APPROVED — solution".
   - **Reject with feedback** → re-run the SA Agent with the feedback appended.
     Append "GATE REJECTED — solution".
   - **Loop-back** → run the loop-back protocol in `orchestration-rules.md`.

## Step 4 — Stop and report

When the solution phase is complete and the gate approved:
1. Refresh `updated_at` in `<idea>/run-state.json`, and mirror
   `current_phase` / `current_status` into the idea's entry in
   `.idea-builder/ideas-index.json`.
2. Append "PHASE COMPLETED — solution" to `<idea>/master-log.md`.
3. Tell the human the Solution Document is approved at
   `<idea>/03-solution/solution.md`, and that implementation is run with
   `/idea-implement`.

Do not start the implementation phase. This command ends here.
