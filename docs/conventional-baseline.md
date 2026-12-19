# Conventional baseline

**Status · 19 December 2026.** Proposed comparator based on the v0.3 design reviews. Runtime conformance and comparative benefit remain untested.

Two separate AI-assisted reviews of the consolidated v0.3 text constructed plausible Core designs from conventional application services. The baseline uses shared services with preview and commit, a rule-based coordinator and adapters for the interfaces. A conventional implementation can satisfy Core if it demonstrates all applicable requirements. [Architecture v0.3.1, §4.7](../specs/architecture/v0.3.1.md#47-adversarial-review-and-assessment-guidance)

## How it would work

| Responsibility | Conventional design |
| --- | --- |
| Shared operations | Expose eligible, independently invocable operations through typed application service contracts. The web app, assistant and scheduled job use adapters with explicit grants. Direct calls can run when the coordinator is unavailable. |
| Operation choice | Use ordinary rules to choose the next operation from the user's goal, current facts and earlier results. For example, an existing reminder can cause the coordinator to skip creation while still showing gaps in the renewal checklist. |
| Preview and commit | Compute the proposed effect from current facts and capture the scope and origin of any required approval. Recheck authority, conditions and approval when the application can still prevent the effect. Apply domain invariants and verify the recorded outcome. |
| Interface adaptation | Present the same material facts, consequences and choices in a form, card or text response. Provide a trusted handoff or stop if the interface cannot convey a required choice or capture a trustworthy response. |
| External uncertainty | When a provider reply is lost, use available evidence to establish whether the effect occurred. While the effect remains uncertain, report that state and withhold retries that could duplicate it. |

## How to compare it

1. Give both designs the same [renewal fixture](../examples/renewal.md), operations, policy, approvals, host scope and implementation budget. Allow the conventional implementation to use an equivalent application-owned decision contract.
2. Replay the same proposals and starting facts through the supported interfaces before comparing live resolvers. Check actual stored effects independently. Record stale approvals, missed disclosures, incorrect or duplicate effects, safe refusals and verified completions.
3. Add a host and change an approval rule. Measure implementation and change effort through equivalent coverage. If both designs converge on the same responsibilities and outcomes, record the convergence.

The planned design-method study uses the same runtime and a matched set of policy changes. It asks whether maintaining explicit trace links helps teams find the affected decisions, presentations and tests, including the effort of maintaining those links.
