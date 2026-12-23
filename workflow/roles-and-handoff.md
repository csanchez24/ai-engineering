# Ownership and evidence

Claude Code and Codex can exchange roles. Prefer cross-agent review. A fresh same-product session can qualify if independent. Record that choice and shared blind spots. The human names the sole writer and controls handoffs and disclosure. Only the implementer edits deliverables. Planning may prepare [records](task-records.md). Stop writer activity including generators and outstanding jobs before review. Coordinate other editors.

## Baseline and freeze

Stay in the assigned directory, repository and current branch. Record absent or unborn Git state as found. Never stage, stash, reset, clean or restore user changes. Never initialize, relocate, create worktrees, change the index or discard user work. Stop on incompatible location.

1. Before editing identify location, branch, HEAD, staged vs HEAD, unstaged vs index and untracked work. Capture permitted working ranges for overlaps with user edits, distinguishing index content. Compare task changes to that working baseline and assess combined behavior separately. A digest alone cannot establish authorship. Stop ambiguous edits and disclose missing baselines.
2. At freeze label the exact revision. Inventory scoped additions including untracked files, deletions, renames, tests, configuration, durable docs and binary or generated changes. Identify omissions. Exclude only verified operational records from deliverable comparisons, checking their identity, scope and digest separately. Account for unrelated changes without exposing them. Never mask unexpected or tracked content under a task path.
3. At freeze, transfers and review close compare location, branch, HEAD, index and relevant content against the last observation. Explain authorized deltas and stop on drift. Preserve evidence, reconcile with the human, refreeze and renew affected conclusions. Unauthorized Git mutation or bypass is a Critical process incident. Stop without automatic repair. Matching observations cannot exclude transient or external effects.

Quick needs a small before/after comparison and recheck. Standard adds scoped inventory and checks of local branches, worktrees and stash state. Critical adds digests or equivalent reliable comparisons for inputs, final files and review evidence, explicit exclusions and control evidence at every transfer. Apply stronger checks on interference, overlap or sensitivity.

## Release

Build a separate [neutral packet](../templates/blind-handoff.md) from frozen evidence. Check for hidden planning paths such as `.superpowers/` by presence only. Screen paths and metadata. Where direct inspection is restricted, the human or writer supplies a sanitized comparison, inventory and necessary excerpts with integrity evidence. Flag supplied evidence and what cannot be verified independently. Withhold unsafe content. Never send private notes, raw logs, secrets or unrelated work.

## Continuity

For Critical, long, complex or interruption-sensitive work start a [checkpoint](../templates/implementation-handoff.md) with the baseline. Update on consequential decisions, coherent increments, significant check results and before risky transitions. Use private progress or the human-held implementation conversation when storage is unavailable.

Before replacement check disposition and recorded decisions. The human confirms the old writer and jobs stopped. Reconstruct scope, approval, rulings, latest checkpoint, outstanding checks, failures and next action from authorized evidence. Compare actual state with baseline and checkpoint. Resolve gaps and drift before the successor explicitly accepts sole ownership. Otherwise remain read-only. The prior writer cannot resume without transfer. Writer context disqualifies blind review.
