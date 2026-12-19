# 4 · Architectural principles

These are design requirements. The [index](../evidence/EVIDENCE-INDEX.md) identifies the narrower observations available for comparison.

| Requirement | Reason and examination question |
| --- | --- |
| Machine-checkable Lexicon boundaries | Shared terms must have defined meanings and permitted uses. Can an unfamiliar or ambiguous declaration silently expand permission? Public LILP mapping counts alone cannot establish enforcement. |
| Present authority | Bind permission to actor, action, target, scope and time. If the recipient changes after approval, what supports the new target? |
| Withdrawal and expiry | Reassess at the point of action. Missing, stale, withdrawn or unverifiable standing must stop the consequence. Can a withdrawal arrive between the last check and the effect? |
| Single use where required | A mandate for one effect must not authorise a second through retry, concurrency or restart. Can a second effect occur after an uncertain first attempt? |
| Blast radius | Identify affected people, assets, dependent services, downstream propagation and reversibility before action. Hold if potential harm exceeds the authorised envelope or cannot be bounded. |
| Containment | Limit scope and stop further propagation on uncertainty. Establish which effects can actually be reversed before promising recovery. |
| Provenance and receipts | Preserve source, version, decision, observer, time basis and outcome. Can the examiner distinguish the issuer's account from an independent observation? |
| Separation of duties | Monitoring detects a signal. Investigation evaluates it. Execution requires separate standing. Can an alert or investigation note cause an action by itself? |
| Override | Define triggering conditions, accountable role, permitted scope, expiry and review before an incident. Record who invoked the exception and why. An unmet condition leaves the hold in place. |

Automotive replay observations address a local case. Agent host-path findings expose the risk of observing only the governed route. Neither establishes end-to-end containment.
