---
name: dev-plan
description: "Turn clear requirements into a proportionate technical plan with regression checks, recovery steps and human approval gates."
disable-model-invocation: true
---

# Propose the approach

Assigned planner. Leave deliverables and configuration unchanged. Under `~/.ai-engineering/` apply `instructions/GLOBAL.md`, `workflow/tracks.md`, readiness in `workflow/development-workflow.md` and `templates/implementation-plan.md`.

1. Start directly for clear Standard requirements. Preserve the request, verify criteria and inspect current conventions, capabilities and checks. Ask about material gaps before endorsing a plan.
2. Prefer the smallest viable approach. Use relevant `guidelines/engineering-guidelines.md` sections on reuse and contracts. Trace direct and indirect consumers. Justify dependencies, abstractions or alternatives by concrete gaps. Bound documentation and recovery work.
3. Apply relevant `workflow/work-types.md` checks. Map criteria and preserved behavior to steps, failure cases and decisive regression checks. For large work define verifiable increments and cumulative checks within one approved scope. Mark proposed checks unexecuted.

For lookup or persistence apply `workflow/task-records.md`. Save a private revision and prepare any design destination before transfer. Keep actual approval provenance. Return a concise plan with risks, review needs and next human decision. Stop. A proposal grants no authority to implement.
