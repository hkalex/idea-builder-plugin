# Solution Document

> Output of Phase 4 (SA Agent). The technical specification, design, and
> architecture. Every element traces to a business requirement. No assumptions.

- **Run title:** <title>
- **Date:** <YYYY-MM-DD>
- **Sources:** `01-interview/idea-brief.md`, `02-research/research-report.md`, `03-business/brd.md`
- **Codebase mode:** <new | existing>

## 1. Overview
The solution approach in plain language.

## 2. Current state
Summary of `codebase-scan.md` if the run is `existing`; otherwise
"Greenfield — no existing codebase."

## 3. Architecture
Components, responsibilities, and interactions. Include a diagram.

```
<ASCII or Mermaid diagram>
```

## 4. Technical specification
| ID   | Technical design | Satisfies | Notes |
|------|------------------|-----------|-------|
| TR-1 | <design element> | BR-1      | <...> |
| TR-2 | <...>            | BR-2 / NFR-1 | <...> |

> Every BR / NFR in the BRD must be covered by at least one TR.

## 5. Technology choices
| Choice | What for | Reason | Follows from |
|--------|----------|--------|--------------|
| <tech> | <...>    | <...>  | <human decision / constraint> |

## 6. Data design
Schemas, models, storage, migrations. Or "Not applicable".

## 7. Integrations & interfaces
External systems, APIs, contracts.

## 8. Non-functional design
How performance, security, scalability, observability, etc. are achieved.

## 9. Risks & trade-offs
What was chosen, what was rejected, and why.

## 10. Open items
Deferred items flagged for the IO Agent. If empty, "None".

---
*Traceability: every TR maps to a BR/NFR; every technology choice maps to a
logged human decision or a stated constraint.*
