# Work types

Use the rows that apply. A feature may also change an API, a user journey and stored data. Combine the relevant checks into one plan and choose the [track](tracks.md) for the highest credible risk. Reuse established project tools and the [engineering guidelines](../guidelines/engineering-guidelines.md).

| Work type | Establish before acting | Evidence to seek |
|---|---|---|
| New project | Intended users, smallest useful journey, operating constraints, approved location and technology choices | A working vertical slice, reproducible setup and a meaningful failure path. Record absent Git state without creating it. |
| Feature | User outcome, acceptance criteria, exclusions and existing behavior to preserve | Positive and negative cases, integration boundaries and affected existing journeys. |
| Bug fix | Reproduction conditions, expected behavior, root cause and affected range | Failure before and recovery after where feasible, regression check and nearby cases. Explain intermittent evidence. |
| Refactoring | Observable invariants, public contracts and reason for change | Characterization checks, equivalent behavior and a focused comparison. Separate intentional behavior changes. |
| Performance improvement | Measurable target, representative workload, baseline and bottleneck | Comparable repeated observations, variation, resource cost and unchanged correctness. |
| Security improvement | Assets, actors, trust boundary, allowed and denied operations | Authorized defensive checks with synthetic data, preserved legitimate access and safe failure behavior. |
| UI/UX work | User journey, established patterns, states, target devices and accessibility needs | Relevant visual and interaction checks, keyboard and focus behavior, small screens, feedback and recovery. |
| API change | Consumers, request and response contracts, errors, permissions and compatibility | Contract checks, invalid input, authorization boundaries and older-client behavior. |
| Database migration | Data shape, volume, lock risk, sequencing, reversibility and recovery owner | Authorized rehearsal on representative non-sensitive data, integrity checks, interrupted-run recovery and compatibility. |
| Dependency upgrade | Reason to upgrade, affected packages, supported versions and known breaking changes | Inspect dependency and lockfile changes, compatibility, affected tests and fallback. Avoid unrelated upgrades. |
| Documentation | Audience, prerequisite knowledge, supported behavior and safe examples | Verify references and user steps against actual behavior. Flag examples that cannot be safely checked. |
| Technical investigation | Decision to inform, hypotheses, permitted access, evidence needed and stopping point | Separate observations, inference, uncertainty and next options. No implicit authorization for a fix. |

## Compatible techniques

Use systematic debugging, a discriminating failing test, fresh verification and independent feedback analysis when useful. Judge each plugin step by effects. Skip any that bypass scope, impose new files or approvals, discard work, delegate without explicit human authorization, disclose intent, change Git or conflict with the active role. Follow [global exclusions](../instructions/GLOBAL.md). Prefer permitted evidence or report a gap.
