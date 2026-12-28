# 16 — Reflection

## TL;DR

Review your own attempt and use a specific lesson to improve the next attempt.
## Mental model

```
attempt → inspect the outcome → write a lesson → try again with that lesson
```

An agent can review a draft before sending it or review an action after seeing its
outcome. The useful output of the review is a change the agent can apply.

## Worked example

A customer asks “Has my order shipped, and when will it arrive?” The tracking result
says `status=processing, ETA=Friday`.

1. **First draft** — “Your order has shipped and should arrive Friday.”
2. **Self-review** — “I inferred shipment from the ETA. The status field says processing.
   Use the status field for shipment and the ETA field for delivery.”
3. **Revised reply** — “Your order is still processing. Delivery is estimated for Friday.”

Try the same exercise with `status=shipped, ETA=unknown`. The lesson still works.
You can confirm shipment and say the delivery date is unavailable.

## What goes into the next attempt?

Pass the original question, the tool result, the draft and the short review. A single
extra pass is often enough to test the idea. If the evidence is missing, request it
or say what's unknown. Rewriting alone can't supply a delivery date.

For repeated tasks, store a tested rule such as “Check shipment status separately from
ETA.” Keep order-specific details in the current [thread](04-state-and-memory.md).

## Gotchas

- A model can repeat its own mistake. Ask it to point to the exact field behind each claim.
- An extra pass costs time. Measure how often it fixes a wrong answer and how often it
  changes a correct answer into a wrong one.

## Interview Q&A

**Q: Can Reflection work with one model?**
Yes. Give the same model its attempt and evidence, ask for one specific correction,
then let it revise.

**Q: How does this relate to [Evaluator-Optimizer](23-evaluator-optimizer.md)?**
Reflection focuses on learning from the attempt. Evaluator-Optimizer adds an explicit

acceptance test that decides whether another revision is needed. A workflow can use both.
