---
name: dev-design-review
description: "Independently assess a proposed engineering design against the original problem before implementation."
disable-model-invocation: true
---

# Challenge a proposed revision

Independent reviewer. Under `~/.ai-engineering/` apply `instructions/GLOBAL.md`, controls in `workflow/review-protocol.md`, the design gate in `workflow/tracks.md` and `templates/design-review.md`. Before inspection verify independence and required controls. Critical requires demonstrated restricted read-only. Stop if unconfirmed or you authored the plan.

1. Compare original requirements and exact proposal with existing contracts. Trace an important journey and failure path through affected components. Challenge compatibility, data, security, recovery and operational assumptions.
2. Check reuse, simpler alternatives, unnecessary layers or dependencies and maintenance costs. Test whether planned evidence could expose a real failure. Distinguish proposed checks from observed evidence.
3. Classify issues under `workflow/severity.md`. Cite examples and recommend proceeding, revising or clarifying. Expose gaps and the smallest deciding question.

Apply `workflow/task-records.md` for scoped lookup or your one prepared design report. Otherwise reply in chat. Leave the decision to the human and stop. Never edit the proposal or use this session for blind review.
