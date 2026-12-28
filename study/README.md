# Study Notes — AI Engineering Concepts

Quick-reference notes distilled from this project. Built for **interview prep**: each
concept is a self-contained page you can read in 5 minutes, ending with likely interview
questions and answers.

## How to use this folder

- **Cramming before an interview?** Start with [flashcards.md](flashcards.md) — one-line
  Q&A across every concept. Then drill into any concept page you fumble.
- **Learning design patterns?** Start with [ReAct](concepts/01-react-and-tool-use.md#react)
  and [Tool Use](concepts/01-react-and-tool-use.md#tool-use), then read
  [Supervisor](concepts/02-supervisor.md) and the [pattern lessons](#design-patterns).
- **Reviewing the support app?** Pages 01–14 follow the project roadmap. Follow the
  code links to trace each mechanism in the app.

## Concept index

| # | Concept | One-liner | Roadmap |
|---|---------|-----------|---------|
| 01 | [ReAct & Tool Use](concepts/01-react-and-tool-use.md) | LLM decides → tool runs → result fed back → repeat until answer | M1 |
| 02 | [Supervisor](concepts/02-supervisor.md) | A supervisor routes each message to one specialized agent | M3 |
| 03 | [RAG (retrieval-augmented generation)](concepts/03-rag.md) | Embed docs → store vectors → retrieve top-k → ground the answer | M2 |
| 04 | [State & memory](concepts/04-state-and-memory.md) | Graph state + checkpointer keyed by thread_id = multi-turn memory | M4 |
| 05 | [Human-in-the-loop (HITL)](concepts/05-human-in-the-loop.md) | Pause the graph at a risky action, resume after human approval | M5 |
| 06 | [Structured output](concepts/06-structured-output.md) | Force the model to return a schema, not free text | M3 (routing) |
| 07 | [Evaluation](concepts/07-evaluation.md) | Measure routing accuracy, retrieval hit-rate, faithfulness (LLM-judge) | M6 |
| 08 | [Retrieval precision & out-of-scope rejection](concepts/08-retrieval-precision.md) | Score-threshold retrieval → decline when nothing is relevant | M8 |
| 09 | [Streaming responses (SSE)](concepts/09-streaming.md) | Stream answer tokens over Server-Sent Events; render incrementally | M9 |
| 10 | [Guardrails (input safety & PII redaction)](concepts/10-guardrails.md) | Regex injection guard before the LLM + PII scrub on traces | M10 |
| 11 | [Semantic caching](concepts/11-semantic-caching.md) | Embed the question → reuse a cached answer when a near-duplicate is asked | M11 |
| 12 | _MCP (Model Context Protocol)_ — **upcoming** | Decouple tools from the agent: a server exposes tools, the agent is a client that discovers/calls them over a transport | M12 |
| 13 | [Channel adapters & async HITL](concepts/13-channel-adapters-async-hitl.md) | WhatsApp as a swappable transport; async approval via a pending store the dashboard polls | M13 |
| 14 | [Human-agent handoff (takeover)](concepts/14-human-agent-handoff.md) | Admin console monitors live threads and mutes the agent to reply by hand, then releases it | M14 |

## Design patterns

Pages 15–25 use support scenarios for practice. Page 22 follows the project's ingestion
code. The other examples illustrate designs you could try with the app.

| # | Pattern | How it works |
|---|---------|----------------|
| 15 | [Plan-and-Execute](concepts/15-plan-and-execute.md) | Write a plan with dependencies, execute it and revise it when evidence changes. |
| 16 | [Reflection](concepts/16-reflection.md) | Review your own attempt and use a specific lesson to improve the next attempt. |
| 17 | [Orchestrator-Subagent](concepts/17-orchestrator-subagent.md) | Delegate parts of a request to specialists and combine their findings into one answer. |
| 18 | [Parallel Fan-Out / Fan-In](concepts/18-parallel-fan-out-fan-in.md) | Run independent branches concurrently and join their results under an explicit rule. |
| 19 | [MapReduce](concepts/19-mapreduce.md) | Apply one operation to each record and aggregate the intermediate results by key. |
| 20 | [Debate](concepts/20-debate.md) | Have agents challenge competing answers with evidence before a judge decides. |
| 21 | [Hierarchical Agents](concepts/21-hierarchical-agents.md) | Delegate through team leads so each level handles decisions within its scope. |
| 22 | [Sequential Pipeline](concepts/22-sequential-pipeline.md) | Pass each stage's output to the next stage in a predefined order. |
| 23 | [Evaluator-Optimizer](concepts/23-evaluator-optimizer.md) | Check a draft against explicit criteria and revise until it passes or reaches a limit. |
| 24 | [Critic-Actor](concepts/24-critic-actor.md) | Have an actor propose an action and a critic check it before execution. |
| 25 | [Self-Healing](concepts/25-self-healing.md) | Detect a failure, recover safely and verify the outcome before resuming. |

## The system in one paragraph

A customer message hits `POST /chat`. An **input guard** runs first — a deterministic
regex check that blocks prompt-injection attempts before any LLM sees the message. A
**supervisor** then classifies it (structured output) and routes to one of five
**specialized agents**. Each agent runs an **agent loop** — calls
its tools, feeds results back, writes a grounded answer. The FAQ agent's tool does **RAG**
(retrieve KB chunks from Chroma, answer only from them). The refund agent's tool has a
**human-in-the-loop** gate: large refunds `interrupt()` the graph and wait for `/resume`.
All of this is **stateful** — a SQLite checkpointer keyed by `thread_id` gives multi-turn
memory and is also what makes resume-after-interrupt work. The FAQ agent gates retrieval on a
**relevance threshold**, so out-of-scope questions get a polite decline instead of an answer
grounded on irrelevant chunks. A **semantic cache** sits in front of the FAQ agent — a
near-duplicate question is served a stored answer by embedding similarity, skipping retrieval
and the LLM. **Evaluation** measures each layer independently, and **observability traces**
record every run — with **PII redacted** before they're logged.
