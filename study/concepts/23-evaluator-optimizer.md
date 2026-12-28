# 23 — Evaluator-Optimizer

## TL;DR

Check a draft against explicit criteria and revise until it passes or reaches a limit.
## Mental model

```
optimizer → draft → evaluator → pass → deliver
    ↑                  |
    └── unmet criteria ┘
```

The optimizer produces or revises the answer. The evaluator checks the answer against a
rubric, a short list of requirements. Separate prompts can perform the two roles with
the same model. Use code for checks you can express exactly.

## From an evaluation to a revision

[Evaluation](07-evaluation.md) already shows how to score an answer against retrieved
evidence. Imagine using a verdict like the one in
[test_faithfulness.py](../../app/eval/test_faithfulness.py) **during** a customer request.
The new step is feeding the failure back into a revision.

Customer asks “Can I return this, and who pays postage?” The retrieved policy says
“Returns accepted within 30 days” and says nothing about postage.

| Criterion | Draft A “Returns are free within 30 days.” | Draft B “You can return it within 30 days. I couldn't verify who pays postage.” |
|---|---|---|
| Every factual claim has support | Fail — “free” lacks evidence | Pass |
| Address both questions, including unknowns | Pass | Pass |

The evaluator sends `{pass: false, issue: "free", fix: "postage is unspecified"}`
to the optimizer. The optimizer sees the original evidence too, writes B and submits
it to the same checks. The loop ends when every required check passes.

## Gotchas

- Limit revisions, for example to two. If a required check still fails, send the case
  for review. A high tone score can't compensate for an invented policy.
- Check the evaluator on human-labeled examples. A judge that approves every draft
  makes the loop look fast.
- Give the evaluator the actual policy text. It can miss a fabricated claim if it
  sees the draft alone.

## Interview Q&A

**Q: What turns an evaluation into an optimization loop?**
The verdict controls whether the system sends the draft or revises it with targeted feedback.

**Q: How is this different from [Reflection](16-reflection.md)?**
An agent can reflect once and carry a lesson into the next task. Here a defined

acceptance test controls repeated work on the same deliverable.
