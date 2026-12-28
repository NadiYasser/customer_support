# 17 — Orchestrator-Subagent

## TL;DR

Delegate parts of a request to specialists and combine their findings into one answer.
## Mental model

A customer asks “Where's order 1001, and if it arrives late, can I return it?”
One agent owns the entire reply. It decides which smaller questions to assign and
what information each specialist needs.

```
                   orchestrator
                  /            \
       tracking subagent     policy subagent
             status              rules
                  \            /
                  orchestrator → reply
```

## Follow the information

1. Send the tracking specialist the order ID and a request for current status and ETA.
   It returns `{status: "shipped", eta: "Friday"}`.
2. Ask the policy specialist to find the return window and any late-delivery exception.
   Suppose it finds “30 days after delivery” and no mention of exceptions.
3. The orchestrator checks both questions against the findings and replies
   “Order 1001 has shipped and is expected Friday. The standard return window is
   30 days after delivery. I couldn't verify a special rule for late deliveries.”

These are sample results. The policy specialist needs the policy question alone.
Keeping the order record out of that call saves context and limits data sharing.

## Choosing the boundary

Use a subagent when the assignment needs its own decisions, such as choosing search
terms, reading several policy sections and checking exceptions. A single order lookup
can be a [tool](01-react-and-tool-use.md). The orchestrator can call both through
similar interfaces.

## Gotchas

- Track open questions. If the policy lookup times out, answer the tracking part and
  mark the policy question unresolved.
- Put a limit on delegated calls. Give each subagent a clear deliverable and a way
  to return “unknown” with the reason.

## Interview Q&A

**Q: How does this overlap with [Supervisor](02-supervisor.md)?**
A Supervisor can act as an orchestrator. The project's Supervisor picks one destination
and ends the turn. Here the orchestrator receives the findings and writes one reply.

**Q: Must subagents run in parallel?**
Only independent tasks can safely overlap. If the policy depends on the product type,

look up the product before asking for the applicable rule.
