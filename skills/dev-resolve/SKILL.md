---
name: dev-resolve
description: "Validate and resolve findings as sole writer, record integration decisions or verify explicit task closure and eligible cleanup."
disable-model-invocation: true
---

# Resolve findings or record disposition

Designated implementer after explicit return of control. Under `~/.ai-engineering/` apply `instructions/GLOBAL.md` and `workflow/task-records.md` for lookup, persistence and housekeeping. Verify ownership and identity. Stop on drift or missing authority.

## Decision or closure

Check disposition before requiring old reports. Apply closure in `workflow/development-workflow.md`. For persistent work preserve decisions pending closure in verified progress. For explicit closure verify the exact human disposition, Git outcome and completion evidence. For persistent tasks create and verify `summary.md` before eligible cleanup. Chat suffices without persistent records. No removal on persistence gaps. Honor matching prior closure. Report outcome, removals and retention reasons. Stop without reopening work.

## Findings

Apply `workflow/severity.md`, ownership and freeze in `workflow/roles-and-handoff.md`, relevant `guidelines/engineering-guidelines.md` and `templates/resolution.md`.

1. Verify approved scope, original criteria, baseline, released reports and current freeze. Preserve IDs and wording. Independently reproduce or trace each trigger through guards and consumers. Check whether duplicated code really shares a rule. Failed reproduction alone cannot refute intermittent defects.
2. Reassess impact and confidence. Require counterevidence for rejection and human acceptance for material deferral. Leave uncertainty open with a decisive check. Escalate disputes at the two-cycle limit.
3. Correct only validated issues in scope. Reuse existing behavior, maintain checkpoints, reconcile documentation, self-review the full delta and retest triggers and affected paths. Refreeze changes and record dispositions against exact revisions. Prepare subsequent report destinations. Material new behavior needs fresh blind evidence using `templates/blind-handoff.md`.

Return evidence, limitations and pending reassessment to the human. Stop.
