# 15 — Plan-and-Execute

## TL;DR

Write a plan with dependencies, execute it and revise it when evidence changes.
## Mental model

A customer says “I ordered twice by mistake. Cancel the extra order and tell me when
the original arrives.” Before calling any tools, the planner records the work that
would satisfy **both** parts of the request. An executor tracks the steps as it runs them.

```
goal → planner → list of steps → execute a ready step → record result
                       ↑                                  |
                       └──── revise if assumptions fail ──┘
```

## Walk through the plan

| Step | Depends on | Done when |
|---|---|---|
| A. Look up both orders | Customer supplies both IDs | Both records are available |
| B. Identify the extra order | A | Customer confirms which ID to cancel |
| C. Request cancellation | B | The backend confirms the outcome |
| D. Check the original order's ETA | B | Status or missing ETA recorded |

C and D can run independently once B is complete. The executor can be ordinary code
or a [ReAct](01-react-and-tool-use.md) agent that figures out how to complete one step.
The plan keeps the second request visible even if the first takes several turns.

Suppose the extra order has already shipped and cancellation is unavailable. Mark C
as blocked. Ask whether the customer wants return instructions and still report D.
Save the completed steps so replanning doesn't repeat an action.

## Gotchas

- A planner can invent capabilities. Check each step against the available tools and
  approvals before dispatch.
- Give replanning a limit. After two plans fail on the same missing ID, ask for it.
- A simple status lookup rarely earns back the time spent generating a plan.

## Interview Q&A

**Q: How would you recognize Plan-and-Execute in a trace?**
Look for a list of future steps produced for this request before execution. In ReAct
you might see only the next action chosen after each observation.

**Q: When would you use a [Sequential Pipeline](22-sequential-pipeline.md)?**
When every request follows the same known stages. Here the customer's goals determine

which steps the planner creates.
