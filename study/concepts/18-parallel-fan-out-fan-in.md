# 18 — Parallel Fan-Out / Fan-In

## TL;DR

Run independent branches concurrently and join their results under an explicit rule.
## Mental model

A customer asks for the status of order 1001 and the store's general return policy.
Neither lookup needs the other one's output.

```
           ┌─ order lookup (800 ms) ─┐
request ───┤                         ├─ join → compose reply (300 ms)
           └─ policy search (500 ms) ┘
```

**Fan-out** starts the branches. **Fan-in** decides when to continue and how to
combine the results. Ignoring overhead, doing the work in sequence takes
`800 + 500 + 300 = 1,600 ms`. Waiting for both parallel branches takes
`max(800, 500) + 300 = 1,100 ms`. Both lookups still run and incur their usual cost.

## What if a branch is slow?

Pick the join rule based on what the answer requires.

| Join rule | Example | On timeout |
|---|---|---|
| Require all | Check eligibility and approval before a refund | Pause the refund |
| Accept partial results | Answer two independent support questions | Return the known part and flag the missing part |
| First valid result | Two interchangeable read replicas | Use the first response that passes freshness checks |

Give each branch a name and its own result slot. If policy finishes first, it still
belongs under `policy`. A single shared `answer` field lets the last writer erase
the other result.

## Gotchas

- If the policy depends on the customer's order date, extract that date first.
- Limit concurrent calls to fit the provider's rate limits. A slow branch can dominate
  latency when the join waits for everyone.
- Keep side effects after the join so two branches can't each issue the same refund.

## Interview Q&A

**Q: How do you decide what can run in parallel?**
Check whether either branch consumes the other's output or changes state the other relies on.

**Q: Where does [MapReduce](19-mapreduce.md) fit?**
You can fan out the same operation over many records, then reduce the results.

Fan-out also supports different operations like search and tracking.
