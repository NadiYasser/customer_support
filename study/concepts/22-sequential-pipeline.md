# 22 — Sequential Pipeline

## TL;DR

Pass each stage's output to the next stage in a predefined order.
## Mental model

Use a Sequential Pipeline when you know the transformations before a request arrives.
Each stage has a defined input and output. A stage can be a Python function, a model
call or an external service.

```
load policy files → split into sections → embed sections → store vectors
```

## Where it lives in this codebase

Follow `load_and_split()` and `ingest()` in [ingest.py](../../app/rag/ingest.py).
The [RAG](03-rag.md) knowledge base needs a way to turn a Markdown file into
searchable records. Trace a sample `returns.md` with two sections.

| Stage | What the next stage receives |
|---|---|
| Load | Markdown text from `returns.md` |
| Split | Two chunks with heading metadata and source filename |
| Embed | One vector per chunk |
| Store | Searchable records with text, metadata and vectors |

The code hands the chunks to `Chroma.from_documents` with an embedding function.
That call handles embedding and storage together. You can still test the boundary
before it by checking the number of chunks and their source fields.

## Diagnose a failure

Suppose a search finds the right paragraph but the reply can't name its source.
Inspect the split documents first. If `source` is missing there, fix the metadata
before indexing. If it's present, follow the record through storage and retrieval
to see where it disappeared.

## Gotchas

- Later stages depend on earlier ones. Check for empty chunks before paying to embed them.
- Stage times add up along a single path. You can still process independent files
  concurrently within a stage.
- Re-running ingestion can add duplicates. Stable chunk IDs and an upsert operation
  help when you need repeatable imports.

## Interview Q&A

**Q: What distinguishes a pipeline from [Plan-and-Execute](15-plan-and-execute.md)?**
The developer defines the pipeline stages in advance. A planner generates steps for
the particular request at runtime.

**Q: Does a pipeline need an agent?**

No. This ingestion example follows a fixed sequence without a model choosing the next step.
