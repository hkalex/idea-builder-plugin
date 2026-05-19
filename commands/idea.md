---
description: Register a new idea and run its Interview phase. Supports multiple ideas per project.
argument-hint: "<a description of your idea>"
---

# /idea — Register a new idea and start it

The human's idea is passed as the argument:

> **Idea:** $ARGUMENTS

This command is the **entry point** of the pipeline. It:

1. Registers a new idea (a project can hold many).
2. Makes it the **active idea**.
3. Runs the **Interview phase** to clarify it.

It does **not** run the later phases — those have their own commands and act on
the active idea.

First, read `${CLAUDE_PLUGIN_ROOT}/plugin-resources/orchestration-rules.md` and follow it, especially the
"Ideas and the active idea" section. The rules below are specific to this
command.

## Step 1 — Validate the idea argument

The argument `$ARGUMENTS` must contain the human's idea description.

- If it is empty or missing, do not guess. Ask the human to describe their
  idea, then continue once they answer.
- The idea may be rough, vague, or high-level — that is expected. The Interview
  phase exists to clarify it. Do not pre-judge it.

## Step 2 — Ensure the ideas registry exists

Check `.idea-builder/ideas-index.json` in the user's project.

- If `.idea-builder/` does not exist or has no `ideas-index.json`, create the
  registry from
  `${CLAUDE_PLUGIN_ROOT}/plugin-resources/templates/ideas-index.template.json`,
  and create the `.idea-builder/ideas/` folder. The `.idea-builder/` folder holds
  only this project's runtime state — the templates and orchestration rules
  ship inside the plugin and are read from `${CLAUDE_PLUGIN_ROOT}`.
- If it exists, read it — you will append a new idea to it.

## Step 3 — Register the new idea

1. Take `next_id` from `ideas-index.json` as this idea's numeric id, formatted
   to 4 digits (e.g. `1` -> `0001`).
2. Derive a short **slug** from the idea (lowercase, hyphenated, e.g.
   `payment-retry`). Confirm the slug and a human-readable **title** with the
   human in Step 4 rather than assuming them.
3. Create the idea folder `.idea-builder/ideas/NNNN-slug/` with subfolders
   `01-interview/` through `06-assurance/`.
4. Create that idea's `master-log.md` from
   `${CLAUDE_PLUGIN_ROOT}/plugin-resources/templates/master-log.template.md`.
5. Create that idea's `run-state.json` from
   `${CLAUDE_PLUGIN_ROOT}/plugin-resources/templates/run-state.template.json`, filling in:
   - `created_at` / `updated_at` — current timestamp.
   - `raw_idea` — the full `$ARGUMENTS` text.
   - `run_title` — the confirmed title (see Step 4).
   - `current_phase: "interview"`, `current_status: "in_progress"`.
6. In `ideas-index.json`: append the idea entry (id, slug, folder, title,
   `created_at`, `current_phase: "interview"`, `current_status: "in_progress"`),
   set `active_idea` to this idea's id, and increment `next_id`.

## Step 4 — Confirm details with the human

Ask the human, as one batched set of questions:
- Confirm or correct the short title and the slug.
- Codebase mode: `new` or `existing`.
- If `existing`: the path(s) to the relevant code, and any constraints they
  already know (language, framework, deployment target).

Record the answers into the idea's `run-state.json` (`run_title`,
`codebase_mode`, `codebase_paths`) and update the title in `ideas-index.json`.
If the slug changed, rename the idea folder to match. Append a "RUN STARTED"
entry to the idea's `master-log.md`.

## Step 5 — Run the Interview phase

1. Append "PHASE STARTED — interview" to the idea's `master-log.md`.
2. Load `.claude/agents/interview-agent.md` and follow it exactly. The
   Interview Agent batches its questions, logs all Q&A to the idea's
   `01-interview/qa-log.md`, and produces `01-interview/idea-brief.md`.
3. If the Interview Agent raises a blocker, follow the loop-back / escalation
   handling in `orchestration-rules.md` — for this first phase that means
   reporting back to the human, since there is no earlier phase.

## Step 6 — Stop and report

When the Interview phase completes:
1. In the idea's `run-state.json`: `current_phase: "interview"`,
   `current_status: "complete"`, `phases.interview.status: "complete"`,
   `phases.interview.completed_at` set, `updated_at` refreshed.
2. Mirror `current_phase` / `current_status` into the idea's entry in
   `ideas-index.json`.
3. Append "PHASE COMPLETED — interview" to the idea's `master-log.md`.
4. Tell the human:
   - The idea is registered as `NNNN-slug` and is now the active idea.
   - The Idea Brief is ready at
     `.idea-builder/ideas/NNNN-slug/01-interview/idea-brief.md`.
   - The next phase (internet research) is run with `/idea-research`, which
     searches for existing solutions, competitive landscape, and technical
     approaches, and asks research-informed follow-up questions before business
     analysis begins.

Do not start the business phase. This command ends here.
