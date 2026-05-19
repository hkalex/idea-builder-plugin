# Subagent Structure

> Part of Phase 5 (IO Agent). Documents which subagents the IO Agent uses,
> their roles, and the exact prompt each receives.
>
> If the work cannot be fully decomposed up front, fill in the "Possible
> subagents" section instead and update this document as the structure firms
> up.

- **Run title:** <title>
- **Date:** <YYYY-MM-DD>

## Subagents used

### <Subagent name, e.g. Developer — Task T-1>
- **Role:** <one line>
- **Responsibilities:** <bulleted>
- **Inputs received:** <which docs / artifacts / context>
- **Outputs produced:** <files, code, reports>
- **Verbatim input prompt:**
  ```
  <the exact prompt given to this subagent>
  ```

### <next subagent>
<same fields>

## Standard roles reference

| Subagent               | Role                                                        |
|------------------------|-------------------------------------------------------------|
| Planner                | Decomposes a milestone into concrete coding tasks; sequences them; defines per-task acceptance criteria. |
| Developer              | Implements a task; writes code following existing conventions; writes unit tests alongside. |
| Tester                 | Designs and runs tests; reports pass/fail with evidence; does not fix code. |
| Reviewer               | Reviews code against the Solution Document and conventions; raises defects; checks traceability. |
| Infrastructure Manager | Build, environment, dependencies, CI, and deployment setup. |

## Possible subagents (use only if the structure cannot be predefined)

| Possible subagent | When it would be spawned (criteria) |
|-------------------|-------------------------------------|
| <...>             | <...>                               |
