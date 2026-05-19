# Idea Builder — Claude Code Plugin

A pipeline of interactive agents that turns a high-level idea into solidified
requirements, a solution design, a tested implementation, and an assurance
review. A project can hold many ideas, each progressing independently.

## Install

This plugin is distributed as a local marketplace. From the directory that
contains this plugin folder:

```
/plugin marketplace add ./idea-builder
/plugin install idea-builder@idea-builder-marketplace
```

Or, for quick local testing without installing, launch Claude Code with:

```
claude --plugin-dir ./idea-builder
```

Once installed, the commands below are available in any project.

## The pipeline

```
  /idea ──▶ Interview ──▶ /idea-research ──▶ Research ──▶ /idea-ba ──▶ BA ──▶ /idea-sa ──▶ SA
                                                                                             │
                                                         ┌───────────────────────────────────┘
                                                         ▼
                                         /idea-implement ──▶ Implementation Owner ──▶ /idea-assurance ──▶ Assurance
                                                                      │
                                                      spawns ─────────┤
                                                                      ▼
                                        Planner · Developer · Tester · Reviewer · Infra Manager
```

## Commands

| Command | Purpose |
|---------|---------|
| `/idea "<description>"` | Registers a new idea, makes it active, runs the Interview phase. |
| `/idea-research` | Research phase — searches the internet for existing solutions, competitive landscape, and technical approaches; asks research-informed follow-up questions. |
| `/idea-ba` | Business Analyst phase on the active idea — produces the Business Requirements Document. Ends at the BA approval gate. |
| `/idea-sa` | Solution Architect phase — scans the codebase (if existing) and produces the Solution Document. Ends at the SA approval gate. |
| `/idea-implement` | Implementation phase — the IO Agent plans, spawns subagents, writes real code, runs tests. Ends at the IO approval gate. |
| `/idea-assurance` | Assurance phase — verifies the implementation aligns with the idea and the agreed direction. Closes that idea's run. |
| `/idea-switch [id-or-slug]` | Switches the active idea. With no argument, lists all ideas and where each stands. |

## Agents

Six agents ship with the plugin: Interview, Research, BA, SA, Implementation
Owner (IO), and Assurance (AA). The IO Agent spawns its own working subagents
(Planner, Developer, Tester, Reviewer, Infrastructure Manager) during the
build.

## Core principles

1. **No assumptions.** If something is unclear, the agent asks the human.
2. **Everything is logged.** Every question and answer goes to a timestamped
   Markdown Q&A log.
3. **Batched questions.** An agent gathers all its questions, asks once, waits.
4. **Explicit loop-backs.** Any agent may send work back to an earlier phase
   via a logged blocker, capped at 3 per phase, then the human decides.
5. **Resumable.** Each idea writes its own state, so a stopped run resumes.
6. **Multiple ideas.** Commands act on the *active* idea; `/idea-switch`
   changes which one.

## Where things live

The plugin ships static content; your project holds the runtime state.

```
idea-builder/                       ← the plugin (read-only once installed)
  .claude-plugin/plugin.json          plugin manifest
  .claude-plugin/marketplace.json     marketplace manifest
  commands/                           the 7 slash commands
  agents/                             the 6 agents
  plugin-resources/
    orchestration-rules.md            shared pipeline rules
    templates/                        blank document templates

<your project>/
  .idea-builder/                    ← created on first /idea run
    ideas-index.json                  registry of all ideas + active one
    ideas/
      NNNN-slug/                      one self-contained run per idea
        run-state.json                this idea's state
        master-log.md                 this idea's run log
        01-interview/ … 06-assurance/ phase artifacts
```

## How to use

1. Install the plugin (see above).
2. In your project, run `/idea "the idea you want to build"`.
3. Run, in order, as each phase finishes: `/idea-research`, `/idea-ba`,
   `/idea-sa`, `/idea-implement`, `/idea-assurance`.
4. Answer the questions each agent batches for you.
5. Approve (or reject with feedback) at the BA, SA, and IO gates.
6. For another idea, run `/idea` again, or `/idea-switch` to move between
   existing ideas. Each idea progresses independently.

## Run modes (chosen per idea, at `/idea` time)

- **Codebase**: `new` or `existing`. If `existing`, the SA Agent scans and
  documents the current architecture before designing.
- The IO Agent always performs a full build: it plans, writes real code, and
  runs tests.
