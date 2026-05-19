---
description: Run the Research phase — searches the internet for existing solutions, competitive landscape, and technical approaches, then asks research-informed questions to the human.
---

# /idea-research — Research phase

Activates the **Research Agent** to investigate the internet for context
relevant to the clarified idea, surface existing solutions and gaps, and ask
the human informed follow-up questions before business analysis begins.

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
- If `phases.research.status` is already `complete`, the Research Report
  already exists. Tell the human, point them to
  `<idea>/02-research/research-report.md`, and ask whether they want to re-run
  the phase (e.g. to refresh the findings) before proceeding. Only continue if
  they confirm.

This command is also the re-entry point for a **loop-back to the research
phase**. If the idea's `run-state.json` shows a pending loop-back targeting
`research`, run the phase with that blocker context supplied to the Research
Agent.

## Step 2 — Run the Research phase

1. Set `<idea>/run-state.json`: `current_phase: "research"`,
   `current_status: "in_progress"`. Append "PHASE STARTED — research" to
   `<idea>/master-log.md`.
2. Create the `<idea>/02-research/` folder if it does not exist.
3. Load `.claude/agents/research-agent.md` and follow it exactly. The Research
   Agent reads the Idea Brief, runs internet searches, batches its
   research-informed questions to the human, logs all Q&A to
   `<idea>/02-research/qa-log.md`, and produces
   `<idea>/02-research/research-report.md`.
4. If the Research Agent raises a blocker (e.g. the Idea Brief is too thin to
   search meaningfully, or all searches fail), follow the loop-back protocol in
   `orchestration-rules.md` — the target would be the interview phase.

## Step 3 — Stop and report

When the Research phase completes:
1. Set `<idea>/run-state.json`: `current_phase: "research"`,
   `current_status: "complete"`, `phases.research.status: "complete"`,
   `phases.research.completed_at` set, `updated_at` refreshed.
2. Mirror `current_phase` / `current_status` into the idea's entry in
   `.idea-builder/ideas-index.json`.
3. Append "PHASE COMPLETED — research" to `<idea>/master-log.md`.
4. Tell the human:
   - The Research Report is ready at
     `<idea>/02-research/research-report.md`.
   - The next phase (business analysis) is run with `/idea-ba`, which will use
     the research findings to produce richer requirements.

Do not start the business phase. This command ends here.
