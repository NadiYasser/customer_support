# 19 — MapReduce

## TL;DR

Apply one operation to each record and aggregate the intermediate results by key.
## Mental model

“Which problems caused the most support tickets last week?” A week of tickets may
exceed the model's context window. You can still classify one ticket at a time.

```
tickets → map each ticket to (category, 1) → group by category → sum each group
```

## Work it by hand

Give the mapper a fixed set of categories and ask for one primary issue per ticket.
An LLM can interpret the wording. Code can do the counting.

| Ticket | Text | Map output |
|---|---|---|
| A | “My parcel is late” | `(tracking, 1)` |
| B | “I want my money back” | `(refund, 1)` |
| C | “Where's my package?” | `(tracking, 1)` |

After grouping, the reducer receives `tracking → [1, 1]` and `refund → [1]`.
It returns `tracking → 2` and `refund → 1`. Tracking accounts for two of three tickets.
You could run all three mappers sequentially and get the same counts.

## Why the intermediate result matters

Suppose you want the average time to first reply. Monday has one ticket answered in
10 minutes. Tuesday has nine tickets answered in 2 minutes each. Averaging daily means
gives 6 minutes. Instead, carry `(total_minutes, count)` through each partial reduction.
Combine `(10, 1)` and `(18, 9)` to get `28 / 10 = 2.8` minutes.

## Gotchas

- Deduplicate by ticket ID before counting. A retried map task can otherwise inflate totals.
- Keep an `unknown` bucket and report failed classifications so the denominator is visible.
- For summaries, carry source IDs through each reduction so you can check a disputed claim.

## Interview Q&A

**Q: How does MapReduce differ from [Parallel Fan-Out / Fan-In](18-parallel-fan-out-fan-in.md)?**
MapReduce defines the repeated transformation and aggregation. Fan-out and fan-in
describe when branches run and where they meet.

**Q: Do you need an LLM in the reducer?**

For exact sums and counts, use code. A model can help synthesize free-text findings.
