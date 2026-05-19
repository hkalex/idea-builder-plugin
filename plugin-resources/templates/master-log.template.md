# Master Log

Chronological log of the entire engineering run. The Orchestrator appends to
this at every significant event. Append-only — never edit past entries.

Event types: `RUN STARTED`, `RUN RESUMED`, `PHASE STARTED`, `PHASE COMPLETED`,
`QUESTIONS ASKED`, `ANSWERS RECEIVED`, `GATE PRESENTED`, `GATE APPROVED`,
`GATE REJECTED`, `LOOP-BACK`, `ESCALATION`, `RUN COMPLETE`.

---

- **<YYYY-MM-DD HH:MM> — RUN STARTED** — Title: "<run title>". Codebase mode:
  <new|existing>. Idea: <one-line summary>.

- **<YYYY-MM-DD HH:MM> — PHASE STARTED** — interview.

- **<YYYY-MM-DD HH:MM> — QUESTIONS ASKED** — interview, round 1, <n> questions.

- **<YYYY-MM-DD HH:MM> — ANSWERS RECEIVED** — interview, round 1.

- **<YYYY-MM-DD HH:MM> — PHASE COMPLETED** — interview. Output:
  `01-interview/idea-brief.md`.

- **<YYYY-MM-DD HH:MM> — PHASE STARTED** — research.

- **<YYYY-MM-DD HH:MM> — QUESTIONS ASKED** — research, round 1, <n> questions.

- **<YYYY-MM-DD HH:MM> — ANSWERS RECEIVED** — research, round 1.

- **<YYYY-MM-DD HH:MM> — PHASE COMPLETED** — research. Output:
  `02-research/research-report.md`.

- **<YYYY-MM-DD HH:MM> — GATE PRESENTED** — business. BRD presented to human.

- **<YYYY-MM-DD HH:MM> — GATE APPROVED** — business.

- **<YYYY-MM-DD HH:MM> — LOOP-BACK** — from solution to business. Reason:
  <specific reason>. Loop-back count for business is now <n>/3.

- **<YYYY-MM-DD HH:MM> — RUN COMPLETE** — <one-paragraph summary>.
