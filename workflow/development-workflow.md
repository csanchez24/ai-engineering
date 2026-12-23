# Development workflow

The human assigns roles, initiates transfers and decides integration. Follow [ownership and handoff](roles-and-handoff.md). Use the lightest applicable [track](tracks.md). Steps describe responsibilities. No automatic skill changes or required form per step.

## Entry and readiness

- Discover only what is missing. Establish original request, outcome, constraints, exclusions, risk, observable criteria and current behavior. Use relevant [work types](work-types.md).
- Plan directly for clear Standard work. A precise Quick assignment can cover requirements, approach and implementation approval inline. Identify affected contracts, indirect consumers and journeys, alternatives where consequential, mandatory checks for each risk and recovery limits.
- Before editing, confirm sole ownership, location, [baseline](roles-and-handoff.md), local conventions, authorized approach, required design review and human approval covering this revision. Standard can rely on an assignment already approving that approach. Critical requires explicit approval after independent design review.
- Resolve material uncertainty first. Return scope, contract, dependency, irreversible or out-of-plan risk changes to the human. Preserve original inputs and rulings. Routine choices inside authority need no repeated approval.

## Delivery

Apply the [engineering guidelines](../guidelines/engineering-guidelines.md). For large features split one approved plan into cohesive increments with observable acceptance, dependencies, targeted checks and a safe stopping point. Verify each, checkpoint meaningful progress and run cumulative regression checks across increments before freeze. No task, commit or review ceremony per minor step. Reassess gates for new risk or separately released scope.

Self-review and freeze the complete result. Follow [blind then specification review](review-protocol.md). For investigations review neutral observations first, then the question, method and conclusions. An investigation grants no fix. For documentation review the changed text where safely releasable and account for withheld intent after disclosure.

Return ownership explicitly for independent writer validation and corrections. Freeze changes again. The reviewer verifies the cumulative result and dispositions before a recommendation.

## Definition of Done

**Ready for integration** requires a stable reviewed target, demonstrated approved outcomes, both independent stages, supported dispositions, preserved prior work and Git state, final required checks passed and no [blockers](severity.md). Include applicable documentation, compatibility, operational and recovery evidence. Use **Ready for human decision** for verified non-code work under equivalent conditions.

Report revision, outcomes, evidence, limitations, risks and next owner. For each check distinguish required or optional, expected and observed result, firsthand or inspected supplied evidence with producer and revision, pass, fail, proposed, skipped with reason or unavailable. Attribute pre-existing failures only with baseline proof. Justify carry-forward against unchanged behavior and rerun affected checks. Static reasoning cannot prove a runtime pass.

Use **Changes required** for unmet obligations and **Verification incomplete** for missing proof, independence or access. Report both when applicable. A human decision cannot turn missing evidence into a pass.

## Closure

Implementation complete means checked and frozen, including approved documentation. Review complete requires assessments and dispositions and may still identify blockers. Readiness establishes neither integration nor closure. Confirm actual integration separately from authorization.

Closure requires explicit human final disposition for the exact result, verified evidence, accounted findings, consolidated lasting knowledge and no active work or pending recovery. Successful delivery requires settled findings and applicable completion evidence. Acceptance without Git integration is valid. Record abandonment or supersession with incomplete checks and outstanding obligations honestly. For persistent tasks follow [decision and summary rules](task-records.md) before any housekeeping.

## Operations

For operational changes agree on release owner, signals, thresholds and recovery. After human release verify authorized journeys, errors and data health against baseline or mark pending. During incidents surface impact immediately, preserve evidence and propose the smallest reversible containment to the authorized human. Separate mitigation from durable repair. Urgency grants no production, Git or review exception.
