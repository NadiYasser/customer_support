# 01 — ReAct & Tool Use

> Roadmap: **M1** · Code: [app/agents/tracking.py](../../app/agents/tracking.py), [app/tools/orders.py](../../app/tools/orders.py)

## TL;DR

An **agent** is an LLM in a loop with tools. The model doesn't just answer — it decides
whether to call a tool, you execute that tool, feed the result back, and the model loops
until it has enough to write a final answer.

## ReAct

**ReAct** means **Reason + Act**. The agent chooses its next action based on what it
has observed so far. Follow the same question through two possible outcomes.

| Customer asks “Where's order 1001?” | Next decision |
|---|---|
| `get_order_status("1001")` returns “shipped, ETA Friday” | Tell the customer the expected delivery day. |
| The same lookup returns “No order found” | Ask the customer to check the ID. |

Both runs use the same tool. The observation changes what the agent does next.

```
            ┌─────────────────────────────────────────┐
            ▼                                          │
   ┌──────────────┐   wants tool?   ┌──────────────┐   │ tool result
   │  call model  │ ───── yes ────▶ │  run tool    │ ──┘ appended to messages
   └──────────────┘                 └──────────────┘
            │ no (final answer)
            ▼
          DONE
```

The loop is just: **call model → if it requested a tool, run it and append the output →
call model again → ... → stop when the model returns plain text instead of a tool call.**

## Tool Use

**Tool Use** gives a model access to a capability through a defined interface.
You can use it once in a fixed workflow, too. For example, a model requests an order
lookup and your UI displays the returned status directly. ReAct adds a decision after
the lookup, so the agent can choose another action based on the result.

1. You describe each tool to the model (name, description, parameter schema). In LangChain
   the `@tool` decorator turns a Python function into that schema — **the docstring is what
   the model reads** to decide when/how to call it.
2. The model, instead of replying with text, emits a structured **tool call**: tool name +
   JSON arguments.
3. Your runtime parses that, runs the actual function, and appends the return value as a
   `ToolMessage`.
4. The model sees the tool result on the next turn and either calls another tool or writes
   the final answer.

The key insight: **the LLM never runs code**. It only *requests* calls; your harness
executes them. That boundary is where safety/validation lives.

## Where it lives in this codebase

`tracking.py` is the simplest agent — read-only, one tool:

```python
tracking_agent = create_agent(
    model=get_model(),
    tools=[get_order_status],
    system_prompt=SYSTEM_PROMPT,
)
```

`create_agent` from LangChain **builds the ReAct loop for you** — model +
tools + prompt becomes a runnable graph that loops call→tool→call until done. The tool
itself ([tools/orders.py](../../app/tools/orders.py)) is a thin `@tool` wrapper over the
repository; its docstring tells the model when to use it.

The tool never touches data directly — it calls a **repository**
([repositories/orders.py](../../app/repositories/orders.py)) that hides *where* the data
lives. A `get_order_repository()` factory picks the backend from config: an `orders.json`
mock by default, or a live **Google Sheet** when `GOOGLE_SHEET_ID` is set. Because every
backend exposes the same methods (`get_order`, `process_refund`, ...), swapping storage is a
new class plus a one-line factory choice — no tool or agent code changes. (Two gotchas when
the backend is a live sheet: read with `UNFORMATTED_VALUE` so locale-formatted numbers like
`"64,99"` aren't mis-parsed, and unmerge stray cells before writing or updates silently drop.)

## Interview Q&A

**Q: What is an "agent" versus a plain LLM call?**
A plain call is one prompt → one completion. An agent wraps the LLM in a control loop with
tools, so it can take actions (look something up, call an API) and incorporate the results
before answering. The agent decides the steps at runtime; you don't script them.

**Q: What's the ReAct pattern?**
Reason + Act. The model alternates between reasoning about what to do and acting (calling a
tool), using each observation to inform the next step. `create_agent` implements this.

**Q: How does the model "call" a function it can't execute?**
It emits a structured tool-call (name + JSON args) instead of text. The framework matches
the name to a registered function, runs it, and feeds the result back. The model only
*requests*; the runtime *executes*.

**Q: Why does the tool docstring matter so much?**
It describes when to use the tool alongside its name and argument schema. A vague docstring → the model calls the
wrong tool or with bad args. Treat docstrings as prompt engineering.

**Q: How does the loop know when to stop?**
When the model responds with a normal message (no tool call), the loop exits and that
message is the answer.

## Gotchas / things that bite

- **Malformed tool calls.** Some models intermittently serialize a tool call as text rather
  than JSON → the provider rejects it (here: Groq `400 tool_use_failed`). This project moved
  from `llama-3.3-70b` to `openai/gpt-oss-120b` for reliable tool serialization, and
  `/chat` catches the error to surface a friendly retry. **Model choice affects tool-call
  reliability**, not just answer quality.
- **`temperature=0`** for tool/routing decisions — you want predictable behavior, not
  creativity.
- **Infinite loops** are possible if a tool keeps failing and the model keeps retrying;
  production agents cap iterations.

## Related

- [15 — Plan-and-Execute](15-plan-and-execute.md) (decide several steps up front)
- [02 — Supervisor](02-supervisor.md) (many of these loops behind a router)
- [06 — Structured output](06-structured-output.md) (same tool/JSON mechanism, pointed at classification)
