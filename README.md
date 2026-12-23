# Shared engineering framework · Phase 7

Claude Code and Codex share [global boundaries](instructions/GLOBAL.md) and eight explicit skills. The human picks the sole writer, controls disclosure and performs Git operations. Use [tracks](workflow/tracks.md) to choose the shortest safe path. Consult [workflow](workflow/development-workflow.md), [work types](workflow/work-types.md) and [engineering standards](guidelines/engineering-guidelines.md) by relevance. Use existing authoritative project instructions. Example — keep supported runtimes in the existing setup guide and refer to it from either client where needed. Keep identifiers stable across handoffs, qualify colliding findings by report and assign a new revision when content changes. Templates are prompts, never edit them in place.

## Short commands

Use `/` for Claude and `$` for Codex. Either can take either role. Each line below is a separate human message. For a trivial prose typo ask directly. For a precise Quick behavior change start with `$dev-implement` and include outcome, scope and check. Retain independent review.

For Standard work with clear requirements, start with the plan. If unclear, use `/dev-discovery` first. For consequential designs or Critical work obtain independent `$dev-design-review DEV-042 P1` before approval. That session cannot review blind.

~~~text
/dev-plan Apply the report date filter to exports. Preserve other filters. Check empty and boundary dates.
/dev-implement Approve P1.
~~~

After [freeze](workflow/roles-and-handoff.md), send only the neutral reference to a fresh reviewer. Establish controls first. Send the required profile and permitted methods separately if the reviewer cannot safely access the packet header. Wait for a preserved final blind report before the second message.

~~~text
$dev-blind-review DEV-042
$dev-spec-review DEV-042 Authorize disclosure for R1.
~~~

A clean, eligible specification report includes the verdict. For [findings](workflow/severity.md), return control to the writer, then request follow-up on the actual revision. Material new behavior needs fresh [blind review](workflow/review-protocol.md).

~~~text
/dev-resolve DEV-042
$dev-final-review DEV-042 R2
~~~

To close, return ownership and specify the actual result, e.g. `/dev-resolve DEV-042 R2 Close. I accept R2 without Git integration.` For a clean R1 use R1. An authorized owner can answer “Status of DEV-042?” without starting a skill. Never ask a blind reviewer for task status.

## Continuity

Short IDs need the same authorized project and [safe store](workflow/task-records.md). A phone can direct an existing session with that access. Ignored files do not travel via Git. Without verified storage keep separate human-held messages and release only stage-specific evidence. Persistent closure requires a verified summary.

## Installation and evidence

One canonical `~/.ai-engineering/` tree supplies individual links under `~/.agents/skills/` and `~/.claude/skills/` and personal instructions via `~/.codex/AGENTS.md` and `~/.claude/CLAUDE.md`. Link integrity alone cannot prove runtime loading or isolation.

Historical Phase 0 probes (2026-12-18, Claude Code 2.1.346, Codex CLI 0.177.3) observed blocked local and Git writes in one Codex read-only setup, shell and hook writes under Claude Plan Mode, and a failed headless external import. In the Phase 0 Claude CLI probe (T8), `--tools "Read,Grep,Glob" --strict-mcp-config` with no MCP servers removed shell and edit tools. The attempted write produced no file. That reviewer needed a supplied comparison and test evidence. This did not establish hook isolation (T9). Reassess actual controls per session. Critical technical isolation remains unverified. See [history](CHANGELOG.md).
