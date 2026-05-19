---
description: Run the Business Analyst phase — turns the Idea Brief into a Business Requirements Document.
---

# /idea-ba — Business Analyst phase

Activates the **BA Agent** to detail the clarified idea into a Business
Requirements Document (BRD).

First, read `${CLAUDE_PLUGIN_ROOT}/plugin-resources/orchestration-rules.md` and follow it, especially the
"Ideas and the active idea" section. The rules below are specific to this
command.

## Step 0 — Resolve the active idea

Read `.idea-builder/ideas-index.json`.

- If it does not exist or `active_idea` is null, there is no idea to work on.
  Tell the human to start one with `/idea "<description>"` and stop.
- Resolve the active idea's folder, `.idea-builder/ideas/NNNN-slug/`.
- **State plainly which idea you are operating on** — e.g. "Operating on idea
  0002 — admin-dashboard." If this is not the idea the human intended, they can
  switch with `/idea-switch` and re-run this command.

Below, all paths under the idea folder are written as `<idea>/…` and mean files
inside the active idea's folder.

## Step 1 — Validate run state

Read `<idea>/run-state.json`.

- If `phases.interview.status` is not `complete`, the Interview phase is not
  done. Tell the human to run `/idea` first (or finish the interview) and stop.
- If `phases.research.status` is not `complete`, the Research phase is not
  done. Tell the human to run `/idea-research` first and stop.
- If `phases.business.status` is already `complete`, the BRD already exists.
  Tell the human, point them to `<idea>/03-business/brd.md`, and ask
  whether they want to re-run the phase (e.g. to revise it) before proceeding.
  Only continue if they confirm.

This command is also the re-entry point for a **loop-back to the business
phase**. If the idea's `run-state.json` shows a pending loop-back targeting
`business`, run the phase with that blocker context supplied to the BA Agent.

## Step 2 — Run the Business phase

1. Set `<idea>/run-state.json`: `current_phase: "business"`,
   `current_status: "in_progress"`. Append "PHASE STARTED — business" to
   `<idea>/master-log.md`.
2. Load `.claude/agents/ba-agent.md` and follow it exactly. The BA Agent reads
   the Idea Brief and the Research Report, batches its business questions to the
   human, logs all Q&A to `<idea>/03-business/qa-log.md`, and produces
   `<idea>/03-business/brd.md`.
3. If the BA Agent raises a blocker (e.g. the Idea Brief is too thin to
   analyze), follow the loop-back protocol in `orchestration-rules.md` — the
   target would be the interview phase.

## Step 3 — BA approval gate

When the BRD is ready:
1. Set `current_status: "awaiting_gate"`. Append "GATE PRESENTED — business".
2. Present the BRD to the human and ask: **approve** / **reject with feedback**
   / **raise a loop-back**.
   - **Approve** → set `phases.business.status: "complete"`,
     `phases.business.completed_at`, `gates.business.approved: true` and its
     timestamp. Append "GATE APPROVED — business".
   - **Reject with feedback** → re-run the BA Agent with the feedback appended.
     Append "GATE REJECTED — business".
   - **Loop-back** → run the loop-back protocol in `orchestration-rules.md`.

## Step 4 — Stop and report

When the business phase is complete and the gate approved:
1. Refresh `updated_at` in `<idea>/run-state.json`, and mirror
   `current_phase` / `current_status` into the idea's entry in
   `.idea-builder/ideas-index.json`.
2. Append "PHASE COMPLETED — business" to `<idea>/master-log.md`.
3. Tell the human the BRD is approved at `<idea>/03-business/brd.md`, and
   that the next phase (solution architecture) is run with `/idea-sa`.

Do not start the solution phase. This command ends here.
