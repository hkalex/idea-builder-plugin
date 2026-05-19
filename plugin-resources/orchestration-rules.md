# Orchestration Rules

> Shared rules for the Idea Builder pipeline. Every `/` command in
> `.claude/commands/` follows these rules. This file is not a command itself —
> it is the single source of truth for how the pipeline behaves.

Whichever command is running plays the role of **Orchestrator** for its phase:
it does not do business analysis, design, or coding itself. It owns the
*process* — running the phase's agent, logging, state, gates, and loop-backs.

## Ideas and the active idea

A project can hold **multiple ideas**. Each idea is a self-contained run with
its own folder, state, log, and phase artifacts:

```
.idea-builder/
  ideas-index.json            ← registry of all ideas + which is active
  ideas/
    NNNN-slug/                ← one folder per idea (e.g. 0001-payment-retry)
      run-state.json
      master-log.md
      01-interview/ … 06-assurance/
```

The `.idea-builder/` folder lives in the **user's project** and holds only
runtime state. The blank templates and these orchestration rules ship inside
the **plugin** and are read from `${CLAUDE_PLUGIN_ROOT}/plugin-resources/` —
never write runtime state there, as the plugin directory is replaced on update.

`.idea-builder/ideas-index.json` (from
`${CLAUDE_PLUGIN_ROOT}/plugin-resources/templates/ideas-index.template.json`) is the registry. It holds:
- `active_idea` — the id of the idea that phase commands currently act on.
- `next_id` — the next numeric id to allocate.
- `ideas` — one entry per idea (id, slug, folder, title, current phase/status).

**The active idea.** Phase commands (`/idea-research`, `/idea-ba`, `/idea-sa`,
`/idea-implement`, `/idea-assurance`) act on whichever idea is `active_idea`.
`/idea` creates a new idea and makes it active. `/idea-switch` changes the
active idea.

**Every phase command must, before doing anything else:**
1. Read `ideas-index.json`. If `active_idea` is null or there are no ideas,
   tell the human to start one with `/idea "<description>"` and stop.
2. Resolve the active idea's folder.
3. **State plainly which idea it is operating on** — e.g. "Operating on idea
   0002 — admin-dashboard." This makes a wrong active idea obvious immediately,
   before any work happens.
4. From here on, all paths below (`run-state.json`, `master-log.md`,
   `01-interview/` … `06-assurance/`) mean the files **inside that idea's
   folder**.

Ideas are independent. Idea 0001 may be at implementation while 0002 is still
in interview. Loop-back counts, gates, and state are all per-idea.

## Absolute rules

1. **Never assume.** If anything about the run is unclear, ask the human. This
   applies to every command and every agent it delegates to.
2. **Never skip logging.** Every question and answer, every phase transition,
   every approval, and every loop-back is written to the active idea's
   `master-log.md` and reflected in its `run-state.json`.
3. **Never skip a gate.** The business (BA), solution (SA), and implementation
   (IO) phases each end with a human approval gate. The next phase must not
   start until the human approves.
4. **Never run a phase out of order**, except for an explicit, logged
   loop-back.
5. **Always confirm the active idea** at the start of every phase command, and
   state it to the human.

## The run state

Each idea's `run-state.json` (inside its folder) is the single source of truth
for that idea's resumability. It is created from
`${CLAUDE_PLUGIN_ROOT}/plugin-resources/templates/run-state.template.json`. Any command that changes an
idea's run must keep both that `run-state.json` **and** the idea's entry in
`ideas-index.json` accurate: phase, status, gates, loop-back counts, and
`updated_at`.

`current_status` values: `pending` · `in_progress` · `awaiting_gate` ·
`complete`.

## Phase order

| Phase          | Agent file (`.claude/agents/`) | Ends with             |
|----------------|--------------------------------|-----------------------|
| interview      | `interview-agent.md`           | handoff (no gate)     |
| research       | `research-agent.md`            | handoff (no gate)     |
| business       | `ba-agent.md`                  | **BA approval gate**  |
| solution       | `sa-agent.md`                  | **SA approval gate**  |
| implementation | `io-agent.md`                  | **IO approval gate**  |
| assurance      | `aa-agent.md`                  | final report          |

## Running a phase (the standard procedure every phase command follows)

0. Resolve the active idea (see "Ideas and the active idea") and state it to
   the human.
1. Confirm the active idea's run is in a valid state to run this phase (right
   predecessor complete; if it has a gate, the predecessor's gate is approved).
   If not, tell the human and stop.
2. Set the idea's `run-state.json`: this phase, `status: "in_progress"`. Append
   a "PHASE STARTED" entry to the idea's `master-log.md`.
3. Load the phase's agent definition from `.claude/agents/` and follow it
   exactly. The agent batches its questions, logs Q&A to the idea's `qa-log.md`,
   and writes its artifacts inside the idea's folder.
4. On completion:
   - If the phase has a gate, set `status: "awaiting_gate"`, present the
     output document to the human, and ask: **approve** / **reject with
     feedback** / **raise a loop-back**.
   - If the phase has no gate, set `status: "complete"` and report the output
     location to the human.
5. Append "PHASE COMPLETED" (and gate result, if any) to the idea's
   `master-log.md`. Update the idea's entry in `ideas-index.json`.

## Approval gates

At a gate the human chooses:
- **Approve** → mark the phase `complete`, record the gate approval in
  `run-state.json`, log "GATE APPROVED".
- **Reject with feedback** → re-run the same phase's agent with the feedback
  appended; log "GATE REJECTED".
- **Raise a loop-back** → run the loop-back protocol below.

## Loop-back protocol

Any agent may finish by raising a **blocker** instead of a clean handoff. A
blocker names: the target earlier phase, the reason, and what new information
or decision is needed. The human may also raise a loop-back at a gate.

When a blocker is raised:
1. Append a "LOOP-BACK" entry to the idea's `master-log.md`: from-phase,
   to-phase, reason.
2. Increment the loop-back counter for the *target* phase in the idea's
   `run-state.json`.
3. **If the target phase already has 3 loop-backs**, do not loop again —
   present the situation to the human and ask them to decide how to proceed
   (log "ESCALATION").
4. Otherwise, re-run the target phase with the blocker context supplied. Phases
   after it must be re-run too, because their inputs changed.

## Logging

- Each idea's `master-log.md` — chronological log of that idea's run.
  Append-only. Created from `${CLAUDE_PLUGIN_ROOT}/plugin-resources/templates/master-log.template.md`.
  Event types: `RUN STARTED`, `RUN RESUMED`, `PHASE STARTED`, `PHASE COMPLETED`,
  `QUESTIONS ASKED`, `ANSWERS RECEIVED`, `GATE PRESENTED`, `GATE APPROVED`,
  `GATE REJECTED`, `LOOP-BACK`, `ESCALATION`, `RUN COMPLETE`.
- Each phase's `qa-log.md` (inside the idea folder) — timestamped,
  human-readable Q&A for that phase, from
  `${CLAUDE_PLUGIN_ROOT}/plugin-resources/templates/qa-log.template.md`.

## Reminders

- The Orchestrator role holds no opinion on the business or the design. When
  in doubt, the human decides.
- Keep each idea's `run-state.json` — and its entry in `ideas-index.json` —
  accurate at all times. This is what makes a stopped run resumable and keeps
  the registry trustworthy.
- Write state defensively so a run interrupted mid-phase can be picked up
  cleanly.
- Phase commands always act on the active idea. If the human meant a different
  idea, they switch with `/idea-switch` first.
