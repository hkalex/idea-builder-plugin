---
description: Switch the active idea, or list all ideas in the project.
argument-hint: "<idea id or slug>  (omit to list all ideas)"
---

# /idea-switch — Change the active idea

A project can hold many ideas. Phase commands (`/idea-ba`, `/idea-sa`,
`/idea-implement`, `/idea-assurance`) all act on the **active idea**. This
command changes which idea is active, or lists the ideas so the human can pick.

The target idea is passed as the argument:

> **Target:** $ARGUMENTS

First, read `${CLAUDE_PLUGIN_ROOT}/plugin-resources/orchestration-rules.md` and follow it, especially the
"Ideas and the active idea" section.

## Step 1 — Load the registry

Read `.idea-builder/ideas-index.json`.

- If it does not exist or has no ideas, tell the human there are no ideas yet
  and to start one with `/idea "<description>"`. Stop.

## Step 2 — If no argument was given: list ideas

If `$ARGUMENTS` is empty, list every idea so the human can choose. For each
idea show: id, slug, title, current phase, current status, and mark the one
that is currently active. Then tell the human to re-run
`/idea-switch <id-or-slug>` with their choice. Do not change anything.

## Step 3 — If an argument was given: switch

1. Match `$ARGUMENTS` against the registry — accept either the numeric id
   (e.g. `0002` or `2`) or the slug (e.g. `admin-dashboard`).
   - If nothing matches, tell the human, list the available ideas (as in
     Step 2), and stop without changing anything.
   - If the argument is ambiguous (matches more than one), show the matches
     and ask the human to be specific. Stop.
2. If the matched idea is already the active idea, tell the human that and
   stop — nothing to do.
3. Set `active_idea` in `ideas-index.json` to the matched idea's id. Refresh
   nothing else — each idea's own `run-state.json` is untouched.

## Step 4 — Report

Confirm to the human:
- Which idea is now active (id, slug, title).
- That idea's current phase and status, so they know where it stands.
- The command that resumes it from here — for example, if its
  `current_phase` is `business` and `current_status` is `complete`, the next
  step is `/idea-sa`; if a phase is `in_progress` or `awaiting_gate`, re-run
  that phase's command.

This command only changes which idea is active. It does not run any phase.
