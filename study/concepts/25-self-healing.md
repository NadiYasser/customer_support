# 25 — Self-Healing

## TL;DR

Detect a failure, recover safely and verify the outcome before resuming.
## Mental model

```
run → detect failure → classify → choose recovery → verify → resume
                                      ↑               |
                                      └─ retry if safe and within budget
```

A Self-Healing workflow needs a signal that something broke, an allowed recovery
action and a way to check that recovery worked. Start with the failed step and the
last confirmed state.

## Three failures that look similar in the chat window

| Signal | Recovery | Verify |
|---|---|---|
| Status lookup times out | Wait briefly, then retry the read once | Returned order ID matches the request |
| Proposed tool arguments fail validation | Return the field error to the model for one correction | Validate the new arguments before dispatch |
| Refund request times out after submission | Check the payment service for the original operation | Confirm whether money moved before deciding what to do next |

A well-formed “order missing” result is a successful lookup. Ask the customer to
check the ID. Repeating that same lookup would waste the retry budget.

## Trace the refund timeout

Suppose the payment service accepts a refund but the connection drops before returning
the receipt. The local system knows only that it sent a request.

1. Before submission, save a unique operation ID, the approved amount and the order ID.
2. On timeout, look up the operation using that ID. If the service confirms success,
   save the receipt and resume at the customer reply.
3. If the provider supports idempotency, retry within its guarantees using the **same**
   key and payload. That lets the provider recognize a repeat of the same operation.
4. If the outcome remains uncertain, pause and [hand off](14-human-agent-handoff.md)
   with the operation ID and checks already attempted.

This example assumes a payment service with those capabilities. The project's
[refund tool](../../app/tools/refund.py) illustrates a related concern. Resuming a
paused node can replay earlier code, so the approval gate comes before the write.

## Gotchas

- Set limits on both elapsed time and attempts. Record which recovery action ran.
- Keep the original permissions when switching tools or resuming from a checkpoint.
- Track duplicate effects as well as recovery rate. A successful second response can
  hide an earlier successful write.

## Interview Q&A

**Q: When is a retry enough?**
A bounded retry can fix a transient failure on a safe read. A missing required field
needs corrected input. An uncertain write needs an outcome check.

**Q: How does this differ from [Reflection](16-reflection.md)?**
Reflection extracts a lesson from an attempt. Self-Healing restores a working state

and verifies it. A program can handle a timeout entirely through fixed rules.
