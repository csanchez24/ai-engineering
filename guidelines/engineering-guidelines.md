# Engineering guidelines

Apply the sections relevant to the change. Explain consequential trade-offs in terms of the user outcome, existing system and evidence. Use the [work-type guide](../workflow/work-types.md) to select checks.

## Product outcomes and requirements

Identify who needs what result, what happens today and what must remain unchanged. Clarify conflicting business rules with the accountable human. Keep assumptions, exclusions and unresolved choices visible. Preserve the original request alongside approved revisions so reviewers can distinguish intent from interpretation.

Write observable acceptance criteria. Include a failure or recovery case where it matters. For example, after a failed save, the form retains the user's changes, explains the failure and allows a retry without creating a duplicate. Use stable criterion identifiers when several behaviors need separate verification.

## Search before creating

Before adding production code, including a constant, type, helper or component, check for the behavior under other names or implementations. Trace relevant callers, tests and local patterns. Check the owning domain, project utilities and shared libraries for equivalents. Search by rule, input, output or distinctive operation. Compare contracts, edge cases and effects before choosing reuse, safe extension, simplification or new code. Prefer a tested fit. New code needs a concrete gap.

Bound the search to the decision. One inspection can cover related additions. Reuse current evidence within the allowed context. A local fix may need only its nearby callers and tests. In a new project check available capabilities. Flag material access gaps. No search log or exhaustive scan is required.

Keep one authority for a shared business rule. Look for drift in validation, normalization, formatting, mapping, calculations and error handling across layers. Consolidate proven duplication within scope when it makes changes safer. Ask whether the same decision should change both sites together. For example, two services applying the same fee should use its owner. A fee and an independent discount may use identical arithmetic and evolve separately. Keep them separate.

## Architecture, scope and maintainability

- Choose the simplest readable solution for actual constraints. Follow local language, naming and design conventions unless evidence warrants a departure. Keep behavior predictable and interfaces small, with meaningful types and explicit contracts.
- Group responsibilities by owner and reason to change. Keep local logic nearby, domain rules in their domain and only genuinely cross-domain behavior in focused shared modules. Avoid catch-all utilities, cycles and dependencies across unrelated concepts. Keep business decisions independent of presentation and infrastructure where useful.
- Add an abstraction only when it simplifies real reuse, protects a boundary or serves a demonstrated need. Avoid fragmentation, forwarding layers, needless factories or interfaces, speculative options and defenses against implausible failures. A few similar lines alone do not justify extraction. Use project evidence to justify patterns or thresholds for size, complexity or coverage.
- Keep formatting churn, opportunistic rewrites and unrelated debt out of the change. Record consequential debt separately with impact and a reason to revisit.
- Before adding a dependency, establish the gap in existing capabilities. Consider maintenance, provenance, compatibility, licensing, transitive cost and removal. Obtain approval for unplanned dependency changes.
- Update affected contracts, operating guidance and user documentation within scope. Explain non-obvious invariants and decisions where maintainers will look for them. Omit comments that restate the code.

For a consequential, long-lived choice that future maintainers may need to revisit, consider a short [architecture decision](../templates/architecture-decision.md). Reuse an existing decision record where possible. Routine choices belong in the plan. Keep draft decisions private unless approved for durable documentation.

### Shared project conventions

Read applicable project instructions in scope. Prefer one authoritative location per fact. Respect existing `AGENTS.md`, `CLAUDE.md` and domain guides. Check what each client actually receives and consult missing shared guidance directly when allowed. Resolve material conflicts with the human. No mandatory new files, automatic imports or parallel copies. With authorization, point existing client instructions to the same short reference. Example — “Use the rounding rule in `docs/billing.md`. Run the existing invoice contract checks.” Keep task intent and conclusions out of shared context.

### Minimum sufficient documentation

Prefer concise, approved project documentation for meaningful features, new projects, consequential architecture and important security changes. Check existing guides, decisions and actual behavior first. Find stale, contradictory or duplicate guidance within scope. Prefer one authoritative home per domain, feature or architectural decision, for example `docs/engineering/authentication.md`. Avoid a permanent document per task. Skip trivial records unless they have lasting value.

Agree on scope with the plan. Only the designated writer may update approved durable documentation. Consolidate lasting contracts, invariants, rationale and operational guidance before final review. Flag out-of-scope conflicts. Never silently remove versioned documentation. Preserve essential criteria, risks and recovery knowledge. Reference stable sources instead of duplicating private history. Exclude sensitive details. Inventory documentation in the freeze, withhold intent from blind review and verify excluded content after disclosure. Changes after freeze require a new revision and affected rechecks.

### Writer self-review

Before handing off any change or correction, inspect the complete difference against the baseline, including new files. Check ownership, duplication, complexity, contracts and testability. Remove newly introduced dead code and simplify safely within scope. Verify affected consumers and rerun affected checks after edits. This never replaces required independent review.

Scale depth to risk. Quick can use a local comparison and targeted check. Standard traces reuse and regressions across consumers. Critical also challenges architectural boundaries, security, reliability, integrity and recovery.

## Correctness, reliability and data

Define invariants at the boundary responsible for enforcing them. Consider invalid, empty, partial, duplicated, delayed and out-of-order inputs. Make state transitions and failure behavior explicit.

Where concurrent operations can collide, identify who owns each write. Choose suitable consistency, transaction or conflict-handling behavior. Check retries, duplicate requests and interrupted operations for lost updates or repeated effects. Bound retries and resource use. Release resources on success, failure and cancellation. Verify recovery after partial success.

Follow established error conventions. Distinguish an expected rejection from a system failure. Give callers a useful next action. Preserve diagnostic context without exposing secrets or personal data. For operationally significant changes, identify the signal that reveals failure, how to interpret it and who can respond. Prefer existing logs, metrics and tracing.

## Security and privacy

Identify trust boundaries, sensitive assets and authorized actors. Enforce access at the responsible boundary, including ownership and tenant separation. Use existing trusted mechanisms for identity, validation, encoding and secret handling. Check denied paths as well as allowed ones.

Collect and retain only necessary data. Use synthetic examples and redact sensitive evidence. Keep credentials, private payloads and raw production records out of reports, snapshots, logs and prompts. Use approved environments and data for verification. Raise unsafe defaults or unclear authority before acting.

## Experience and accessibility

Walk the user's primary journey and relevant empty, loading, error and recovery states. Preserve design-system conventions and input on failure. Check meaningful labels, keyboard access, focus, feedback, contrast, responsive layouts and assistive technology where affected. Evaluate whether a person can finish the task and recover from mistakes.

## Performance and scale

State the user-visible constraint and expected workload. Establish a comparable baseline, including data shape and environment. Measure the affected path under representative conditions and report variability. Consider tail latency, memory, contention, query growth and downstream limits where material. Verify correctness and cost alongside speed. Avoid speculative scaling work.

## Compatibility and migration

Identify callers, stored data, old and new versions and deployment order. Preserve contracts unless a breaking change is explicitly accepted. For migrations, assess partial completion, retry safety, validation and recovery before irreversible steps. Explain when restoring previous code cannot restore previous data. Obtain a human decision on any irreversible trade-off.

## Implementation integrity

Verify unfamiliar or version-sensitive APIs, signatures and defaults against the installed version's declarations, implementation, tests or matching authoritative documentation. Flag unknowns before relying on them. Trace the real user or caller path through integration and failure handling. A placeholder, hard-coded sample, mock-only path or silent fallback cannot demonstrate working behavior. Label authorized prototypes and incomplete work explicitly.

## Testing and evidence

Identify existing checks and meaningful assertions before editing. Choose checks likely to detect real failures. Prefer focused tests for logic, integration tests across boundaries and a user journey for critical interactions. Where practical, demonstrate the failure first and the successful result after the change. For behavioral fixes and material invariants add or extend a focused automated regression check where feasible. Show it discriminates the defect from success. Explain missing coverage and supply the strongest permitted alternative.

Never skip, delete, loosen or replace tests, suppress failures, lower thresholds or refresh snapshots just to pass. When an approved contract changes, justify assertion changes against that decision, inspect expected output independently and preserve unaffected coverage. Verify production behavior beyond mocks.

Inspect test assertions for meaningful outcomes and negative cases. Run applicable project checks, including formatting and lint checks, against the final revision. Distinguish existing failures, new failures, skipped checks and unavailable environments. An unrelated green suite cannot establish a specific acceptance criterion. Follow the [completion rules](../workflow/development-workflow.md) for gaps.
