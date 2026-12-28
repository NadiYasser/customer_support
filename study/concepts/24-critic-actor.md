# 24 — Critic-Actor

## TL;DR

Have an actor propose an action and a critic check it before execution.
## Mental model

The actor chooses what to do. The critic examines the proposal against evidence,
points out risks and recommends a correction. The actor uses that feedback to
revise the proposal or ask a question.

```
actor → proposed action → critic → issue found → return to actor
                                → accepted → permission checks → execution
```

## Worked example

A customer writes “One of the two mugs broke. Can you refund that one?”
The order has two mugs at $20 each with no discounts or extra charges.

| Role | Result |
|---|---|
| Actor | Proposes a $40 refund for the order |
| Critic | “The customer requested one unit. The proposal covers two. Check the line quantity and price.” |
| Actor | Proposes a $20 refund for one mug |
| Runtime | Checks the approved amount, order ownership and any required authorization before a write |

Give the critic the original request, line items and proposal so it can check the scope
independently. If it only sees “customer wants a refund,” the most important detail
has already been lost.

## Where to put the review

Place it before the side effect. In a hypothetical extension to
[the refund tool](../../app/tools/refund.py), the critic would review the proposal
before calling `process_refund`. The tool's [human approval](05-human-in-the-loop.md)
rule still applies. An accepted critique grants no permission to move money.

## Gotchas

- Ask the critic for the disputed field, the evidence and a suggested correction.
  “Looks risky” leaves the actor guessing.
- Use code to enforce numeric limits. The critic adds value when interpreting language
  such as “that one.”
- Limit revision rounds. When the affected item is ambiguous, ask the customer.

## Interview Q&A

**Q: How does this relate to [Evaluator-Optimizer](23-evaluator-optimizer.md)?**
The roles can overlap. Critic-Actor describes who proposes and who challenges an action.
Evaluator-Optimizer describes a revision loop with acceptance criteria. A single review
can end in escalation without another attempt.

**Q: Is this the actor-critic algorithm in reinforcement learning?**
Here the critic provides feedback during a request. In reinforcement learning, a critic

estimates value to help train a policy. This support example requires no weight updates.
