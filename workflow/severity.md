# Findings and severity

A useful finding explains a consequence the recipient can evaluate. Give it an ID, phase and revision, affected location, trigger, observed and expected outcomes, supporting evidence, user or system impact, classification, severity and confidence. Add a narrow verification step when useful. A concise sentence can cover a small issue.

## Classify the observation first

| Class | Distinction |
|---|---|
| Confirmed defect | A reachable failure is reproduced or established by a concrete evidence chain. |
| Unverified risk | A plausible failure needs evidence. Name the missing condition or check. |
| Missing requirement | An agreed outcome is absent or incomplete. Cite the criterion. |
| Unnecessary scope expansion | The change adds behavior or cost beyond agreed needs without justification. |
| Maintainability problem | Demonstrated duplication, misplaced responsibility or unnecessary complexity adds a concrete cost to changing, testing or operating the system. |
| Optional improvement | A suggestion with no established failure or unmet obligation. |
| Acceptable implementation deviation | The approach differs while meeting the approved outcomes and constraints. Record why. |
| Pre-existing unrelated problem | Evidence places the issue outside this delta. Report separately without expanding the fix. |

Separate demonstrated faults from potential security or reliability risks. For quality findings cite the affected locations, any equivalent implementation and the maintenance consequence. Where applicable suggest a narrow improvement and regression check. Similarity alone proves no shared rule. Style preferences are Informational. Report no issue when the evidence supports the design.

Unknown authorship stays uncertain. A change that worsens an older problem can introduce a regression. A serious unrelated discovery still warrants prompt human attention.

## Rate impact separately from confidence

Estimate severity from consequence, reachability, exposure, affected users and recoverability. For an uncertain risk, state the potential severity conditionally.

| Severity | Consequence | Default decision |
|---|---|---|
| Critical | Severe compromise, major irreversible loss or widespread failure | Stop affected work and escalate immediately. Blocks readiness. |
| High | Core user journey fails or significant data, security or reliability impact | Blocks readiness pending correction and verification. |
| Medium | Material bounded failure or maintainability cost with limited exposure | Correct or document explicit human acceptance with mitigation and owner. |
| Low | Minor localized issue with modest practical cost | Fix proportionately or record a justified disposition. |
| Informational | Observation, optional improvement or acceptable deviation | Advisory. No corrective work required. |

Record confidence independently as **high** for reproducible or directly demonstrated evidence, **moderate** for a strong chain with an untested assumption, or **low** for limited or ambiguous evidence. For example, an untested access-control boundary can present potential High impact with low confidence. Investigate it without presenting a breach as fact.

## Decide and document

The implementer traces the cited path or reproduces the condition independently before accepting, rejecting, merging duplicates or proposing deferral. Record the validation, decision, supporting evidence, correction if any, and recheck result. Rejection requires counterevidence. If evidence is inconclusive, leave the item open and state what would settle it.

Confirmed Critical or High issues in scope, unresolved credible serious risks, unmet mandatory criteria, missing required verification and invalid review independence prevent readiness. A low severity cannot waive an acceptance criterion. Deferral of material risk requires the human's recorded decision, rationale, owner and follow-up. Changing a requirement requires explicit scope revision and reassessment.

For a dispute, compare the evidence against the agreed outcome and use the smallest safe discriminating check. If it cannot resolve the dispute, give the human both positions, impact and remaining uncertainty under the [review limit](review-protocol.md). A reviewer, implementer or majority vote cannot manufacture evidence.
