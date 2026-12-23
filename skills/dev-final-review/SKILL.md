---
name: dev-final-review
description: "Independently verify the final revision, review dispositions and mandatory evidence before recommending readiness or reporting blockers."
disable-model-invocation: true
---

# Verify the final revision

Independent reviewer. Under `~/.ai-engineering/` apply `instructions/GLOBAL.md`, `workflow/review-protocol.md` controls, coverage and verdict, blockers in `workflow/severity.md`, Definition of Done in `workflow/development-workflow.md` and `templates/final-report.md`. For lookup or your own report apply `workflow/task-records.md`.

1. Before inspection verify independence and required controls. Critical requires demonstrated restricted read-only. Confirm valid blind and specification order, baseline, approved criteria, dispositions and exact final freeze. Stop on failed controls, drift or invalid evidence.
2. Inspect cumulative changes including documentation and exclusions. Check user work, Git invariants and untracked content against the baseline. Verify focused fixes across consumers. Require renewed blind and specification evidence for material new behavior.
3. Recheck significant maintainability findings and their dispositions. Challenge fixes, disputes, duplicates and deferrals against original triggers, counterevidence, human rulings and residual risk. Verify meaningful assertions and independent scenarios. Distinguish firsthand, supplied and missing results. Justify carry-forward. Recheck stability and escalate unresolved issues at cycle two.

Report recommendation, evidence, gaps, retention needs and next human decision. Never certify missing mandatory checks. Critical needs explicit recovery and risk evidence. Stop without closure, cleanup or integration.
