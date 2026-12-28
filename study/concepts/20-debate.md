# 20 — Debate

## TL;DR

Have agents challenge competing answers with evidence before a judge decides.
## Mental model

Two agents independently propose answers to the same question. Each then sees the
other's evidence and gets one chance to challenge it. A judge resolves the disputed
claim or asks for missing information.

```
independent proposals → exchange challenges → judge checks sources → verdict
```

## Worked example

A customer reports a damaged item 35 days after delivery. Can they open a claim?
Assume these two sample policy excerpts.

- **P1** — Standard returns are accepted within 30 days of delivery.
- **P2** — Customers can report transit damage within 60 days of delivery.

| Round | Agent A | Agent B |
|---|---|---|
| Opening | Decline because 35 exceeds 30 under P1. | Accept a damage report because 35 is within 60 under P2. |
| Challenge | What establishes that the damage happened in transit? | Does P1 cover damage claims or only standard returns? |

The judge checks the customer's message. It says “damaged” and gives no cause.
The next reply asks “Was it damaged when it arrived?” That fact determines whether
P2 applies. Even if P2 applies, opening a claim and approving a refund are separate actions.

## When the extra round helps

Use Debate for competing interpretations where one side can expose an assumption in
the other. For “Is 35 greater than 30?” a direct comparison settles the question.
Cap the number of rounds and give the judge a way to return “insufficient evidence.”

## Gotchas

- Collect initial proposals independently to reduce copying.
- Give the judge the original sources. Both debaters may quote the same rule incorrectly.
- Track whether challenges improve decisions on cases with known outcomes.

## Interview Q&A

**Q: Why does voting alone miss part of Debate?**
Voting counts preferences. The challenge round can uncover a missing fact that changes
the available answers.

**Q: Who writes the first draft in [Critic-Actor](24-critic-actor.md)?**
The actor proposes an action and a critic reviews it. Here both sides can propose

and challenge answers before the verdict.
