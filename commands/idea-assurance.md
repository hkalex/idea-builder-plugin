---
description: Run the Assurance phase — verifies the implementation aligns with the idea and the business and technical direction.
---

# /idea-assurance — Assurance phase

Activates the **Assurance (AA) Agent** to verify that what was built is what
the human actually wanted — that the implementation aligns with the idea, the
business direction, and the technical direction.

The AA Agent is **not a tester**. It checks alignment, not correctness.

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

- If `phases.implementation.status` is not `complete`, implementation is not
  done. Tell the human to run `/idea-implement` first and stop.
- If `gates.implementation.approved` is not `true`, the implementation has not
  been approved. Tell the human the IO gate must be approved before assurance
  and stop.
- If `phases.assurance.status` is already `complete`, assurance has already
  run. Tell the human, point them to
  `<idea>/05-assurance/assurance-report.md`, and ask whether they want to
  re-run it before proceeding. Only continue if they confirm.

## Step 2 — Run the Assurance phase

1. Set `<idea>/run-state.json`: `current_phase: "assurance"`,
   `current_status: "in_progress"`. Append "PHASE STARTED — assurance" to
   `<idea>/master-log.md`.
2. Load `.claude/agents/aa-agent.md` and follow it exactly. The AA Agent will:
   - Build `<idea>/05-assurance/alignment-checklist.md` — items for idea
     alignment, business alignment, and technical alignment.
   - Evaluate each item against the delivered code and the implementation
     summary, marking each Aligned / Partially aligned / Not aligned / Unclear.
   - For Unclear items, batch questions to the human and log them to
     `<idea>/05-assurance/qa-log.md`.
   - Produce `<idea>/05-assurance/assurance-report.md`.

## Step 3 — Handle the verdict

The assurance phase has **no approval gate** — it closes the run.

- If the AA Agent raises a blocker (significant misalignment — the
  implementation does not deliver the idea, or diverges materially from the
  approved BRD or Solution Document), follow the loop-back protocol in
  `orchestration-rules.md`. The AA Agent names which phase to revisit
  (implementation, solution, business, or interview).
- Otherwise the report stands as the closing verdict.

## Step 4 — Close out

When the assurance phase is complete:
1. Set `<idea>/run-state.json`: `phases.assurance.status: "complete"`,
   `phases.assurance.completed_at`, `current_phase: "assurance"`,
   `current_status: "complete"`, `updated_at` refreshed. Mirror
   `current_phase` / `current_status` into the idea's entry in
   `.idea-builder/ideas-index.json`.
2. Append "PHASE COMPLETED — assurance" and then "RUN COMPLETE" to
   `<idea>/master-log.md`, with a one-paragraph summary and links to all five
   phase folders.
3. Tell the human:
   - Where the Assurance Report is
     (`<idea>/05-assurance/assurance-report.md`).
   - A summary of the AA findings, especially any "Not aligned" or "Partially
     aligned" checklist items and recommendations.
   - That the run is complete.

This command ends the pipeline.
