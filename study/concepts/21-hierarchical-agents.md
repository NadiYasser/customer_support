# 21 — Hierarchical Agents

## TL;DR

Delegate through team leads so each level handles decisions within its scope.
## Mental model

Imagine a support service with two departments. The top agent decides which departments
a case needs. Each lead chooses specialists, checks their findings and reports back.

```
                 support coordinator
                   /             \
           orders lead         billing lead
           /        \           /        \
       tracking   returns    payments   refunds
```

A practical test for hierarchy is to trace **who can delegate again**. Here the
orders lead can decide to involve returns after reading a tracking result.

## Trace one case

A customer says “I returned the parcel last week and still see the charge.”

1. The coordinator asks the orders lead to confirm receipt of the return.
2. The lead asks tracking for proof of delivery and returns for the warehouse scan.
   The carrier says delivered. The warehouse has no scan.
3. The lead reports both facts and the missing scan. The coordinator asks billing to
   check whether a refund already exists.
4. Billing finds no refund. The coordinator requests a warehouse investigation and
   tells the customer which confirmation is pending.

If the orders lead had summarized both results as “returned,” the coordinator might
promise a refund prematurely. A good handoff carries the finding, its source and
anything still unresolved.

## When to add a level

Start with a [Supervisor](02-supervisor.md). Add team leads when each department
needs its own routing decisions, tools or access rules. A single coordinator with
several direct [subagents](17-orchestrator-subagent.md) can handle smaller teams.

## Gotchas

- Pass the deadline and remaining call budget down the tree. Three leads each starting
  four workers can consume twelve worker calls.
- Give each case one owner and a route back up for unresolved questions. Limit depth
  so two teams can't keep sending the same case to each other.

## Interview Q&A

**Q: Does adding more specialists automatically create a deeper hierarchy?**
Adding peers increases width. Giving a team lead its own delegation choices adds depth.

**Q: What should you log to debug a wrong answer?**
Record the parent task ID, assignment and returned findings at each level. Check where

the missing warehouse scan first disappeared from the summary.
