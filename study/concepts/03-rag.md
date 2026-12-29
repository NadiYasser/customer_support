# 03 — RAG (Retrieval-Augmented Generation)

> Roadmap **M2** · [Ingestion](../../app/rag/ingest.py) · [Retriever](../../app/rag/retriever.py) · [Search tool](../../app/tools/kb.py) · [FAQ agent](../../app/agents/faq_rag.py)

**Short on time?** Rehearse the opening answer, then jump to
[RAG types](#5-what-are-the-different-types-of-rag),
[debugging](#debugging-exercise) and the [mock interview](#9-practice-out-loud).

## The 30-second interview answer

**RAG retrieves external evidence at question time and gives it to a generative model
to help answer the question.** In our support app, we split policy files into sections,
embed them and store the text, vectors and source metadata in Chroma. When someone asks
about returns, we search for relevant sections and give the model the matching text.
The model should cite the policy or say what it couldn't verify. I measure whether we
found the right evidence separately from whether the answer used it correctly.

You can update a policy by updating the index and invalidating stale answers. The
generator's weights stay the same. Vector search is one way to find evidence.
Keyword search, a database query or graph traversal can also supply context.

## 1. Follow one question through the system

> “I used a discount code. Can I get cash back if I return it after 10 days?”

Read the [actual return policy](../../app/data/kb/returns_policy.md). Two sections
look relevant, and choosing between them is the whole problem.

| Section | Evidence | Does it apply? |
|---|---|---|
| Standard returns | Most unused items in original packaging qualify for a full refund within 30 days of delivery. | General rule. It misses the discount condition. |
| Sale items | Sale **or discount-code** purchases have a 14-day window and qualify for store credit only. | This rule covers the customer's purchase. |

**Good answer:** “At 10 days you're within the 14-day window. Because you used a
discount code, the policy offers store credit only. You can't get a cash refund.”

```text
Source: returns_policy.md — Sale items
```

Now imagine the bot says “Yes, you have 30 days” and cites the correct file.
Ask three questions before changing the prompt.

1. Did search find **Sale items**? A file-level match would hide a section-level miss.
2. Did that section survive filtering and reach the model? A search hit can drop out here.
3. Did the model apply the exception? Even with both sections in the prompt, it can
   select the general rule. A real citation can accompany an unsupported answer.

## 2. Behind the scenes in this project

```text
Indexing, when policies change
Markdown → sections + metadata → document embeddings → persistent Chroma collection

Answering, on the FAQ route
question → semantic cache ── hit → stored reply
                │ miss
                ▼
           FAQ agent → search_kb(query) → embed query → nearest sections
                ▲                                             │
                └── labeled text or no-match message ← score filter
                │
                ▼
           answer with sources, or explain the gap
```

### What exactly gets stored?

[load_and_split()](../../app/rag/ingest.py) uses Markdown headings to separate sections.
A simplified record for the example looks like this.

```text
page_content = "Items bought on sale or with a discount code are returnable ..."
metadata     = {source: "returns_policy.md", doc: "Return & Refund Policy",
                section: "Sale items"}
embedding    = [0.03, -0.12, ...]    (illustrative numbers)
```

The vector helps locate the record. The text supplies the evidence. The metadata tells
the app where it came from. Here the splitter puts headings in metadata, so a heading
can appear in a citation even when its words didn't contribute to the embedded body.
If a section just says “Within 14 days,” try embedding its heading alongside its text.

### What actually runs when the customer asks?

1. [faq_rag_node](../../app/agents/faq_rag.py) checks the [semantic cache](11-semantic-caching.md).
   A hit can reuse an earlier answer without searching the knowledge base.
2. On a miss, the FAQ agent is instructed to call `search_kb`. This is
   [Tool Use](01-react-and-tool-use.md#tool-use). The model can phrase a search query
   differently from the original customer message.
3. [retrieve_relevant()](../../app/rag/retriever.py) opens the same collection.
   The Chroma integration calls the configured embedding function for the query.
   It requests up to **3** hits and keeps scores **≥ 0.53** by default.
   [config.py](../../app/config.py) sets the defaults, including Gemini embeddings.
4. [search_kb](../../app/tools/kb.py) formats each surviving passage with its file,
   section and score. With zero hits, it returns an explicit no-match message.
5. The agent receives that tool result in its conversation and generates the reply.
   Its prompt asks for a `Source:` line only when it used relevant evidence.
   The node caches the final answer.

Here's a **hypothetical** trace. These scores illustrate the decision rule.

| Rank | Section | Relevance | Sent to model? |
|---|---|---|---|
| 1 | Standard returns | 0.71 | Yes |
| 2 | Sale items | 0.68 | Yes |
| 3 | How refunds are issued | 0.49 | No |

At a threshold of 0.70, only the general rule survives. Raising a threshold can make
the answer **worse** even while removing weak matches. The score measures similarity
under a specific configuration. A score of 0.71 doesn't mean a 71% chance of correctness.

## 3. How does a search engine find the evidence?

### Dense retrieval — search by meaning

An embedding model turns text into a list of numbers. A **bi-encoder** encodes the
question and passage separately, so you can precompute the passage vectors and reuse
them for many requests. At query time, compare the question vector with the indexed
vectors. This can match “money back” with “refund” even when the words differ.
[Dense Passage Retrieval](https://arxiv.org/abs/2004.04906)

For a small example, let the query be `q = [1, 0]` and two passages be
`A = [3, 4]` and `B = [0, 2]`. **Cosine similarity** measures how closely their
directions align.

```text
cosine(q, A) = dot(q, A) / (length(q) × length(A)) = 3 / (1 × 5) = 0.6
cosine(q, B) = 0 / (1 × 2) = 0
```

A ranks above B by cosine. Dot product also depends on vector length. Euclidean
distance measures straight-line distance, where smaller is closer. With unit-length
vectors, all three give the same ordering. This is a math example. The app uses the
integration's relevance scores, so check the metric and score conversion before
copying a threshold between stores.

**Why use compatible embeddings?** Coordinates need a shared meaning. Two unrelated
models can both output 768 numbers and still disagree about what each direction means.
Some retrieval models have separate query and document encoders trained together.
When changing to an incompatible model, re-embed the corpus and retune the threshold.

**How does this scale?** Exact search compares the query to every eligible vector.
Approximate nearest-neighbor search (ANN) trades some recall for speed. For example,
HNSW organizes vectors in a graph with sparse upper layers for large jumps and denser
lower layers for local exploration. Searching more neighbors can improve recall at
the cost of latency. Compare ANN results with exact search on a sample to isolate
index approximation errors from embedding quality. [HNSW paper](https://arxiv.org/abs/1603.09320)

### Sparse retrieval — search by words

A lexical search engine can maintain an **inverted index** mapping terms to documents
that contain them. BM25 rewards matches on rare terms, gives diminishing returns for
repeated occurrences and accounts for document length. It's a good baseline for
product codes, error messages and names. Check how the tokenizer handles a code like
`AB-123`. For a guaranteed exact lookup, use an exact-match field.

### Hybrid retrieval — combine both rankings

Run lexical and dense search for the same request. Suppose “discount code” puts
**Sale items** first in keyword search and second in dense search. The two scoring
systems use different scales. **Reciprocal rank fusion (RRF)** combines positions.

```text
RRF score = sum of 1 / (constant + rank) over lists containing the passage

Sale items        ranks 1 and 2 → 1/61 + 1/62 ≈ 0.0325
Standard returns  dense rank 1 only        1/61 ≈ 0.0164
```

Here the constant is 60 for illustration. The passage supported by both lists wins.
Fusion uses rank and discards the size of the score gaps. Validate that trade-off on
your questions before adding a second index.

### Reranking — read the shortlist more carefully

A **cross-encoder** reads the question and a candidate together and scores the pair.
It can examine how “discount code” changes which rule applies. Since every pair
needs computation at query time, a common design retrieves 30 candidates cheaply,
reranks those 30, then sends the best 3 to the generator. These are example sizes.
[Passage Re-ranking with BERT](https://arxiv.org/abs/1901.04085)

**Interview trap:** If the only relevant passage is ranked 31st, reranking the first
30 cannot recover it. Improve candidate recall first. If the top results repeat the
same paragraph, deduplicate them or try **maximal marginal relevance (MMR)**, which
balances relevance against similarity to passages already selected.

## 4. How do you choose a chunking strategy?

Imagine splitting the sale policy between “eligible for store credit” and “only, not
a cash refund.” The first piece mentions credit but loses the restriction. Now imagine
embedding the entire policy as one vector. The exception competes with every other rule
for a single representation. **The retrieval unit should make a useful match, and the
context shown to the model should preserve the complete rule.** They can differ.

| Strategy | How it works | When I'd try it | What to check |
|---|---|---|---|
| Fixed-size windows | Cut every N tokens, optionally repeating the last few tokens. | Baseline for uniform text. | Split conditions, duplicated text and extra embedding cost. |
| Recursive splitting | Prefer paragraph breaks, then sentences or smaller separators until each piece fits. | Long articles with uneven sections. | Whether headings stay attached to their rules. |
| Structure-aware | Use headings, FAQ pairs, functions or table boundaries. | The Markdown files here. | Oversized sections and table rows missing column labels. |
| Semantic | Look for a change in topic between neighboring sentences using embeddings. | Transcripts with weak formatting. | Extra processing cost and inconsistent boundaries. |
| Parent-child | Search small passages, then fetch the enclosing section by ID. | A specific match needs surrounding definitions or exceptions. | Several hits may expand to the same large parent. |

**How big should a chunk be?** Start with natural sections for these policies. For
longer prose, compare, for example, 256 and 512 tokens with and without modest overlap.
Keep the same questions and final context budget. Measure coverage of complete answers,
duplicate text and latency. Overlap helps when evidence crosses a boundary. Repeating
the same paragraphs can also crowd out a second source.

For a PDF, inspect extracted text **before** tuning search. A two-column page read
straight across can join unrelated sentences. Preserve headings, table headers,
page numbers and source IDs. Use OCR for scanned pages and spot-check the recovered
numbers. A reranker can't reconstruct a missing column.

## 5. What are the different types of RAG?

Interviewers use “type” in several ways. Clarify whether they mean **how you search**,
**who decides when to search**, or **how you organize the evidence**. You can build
an agent that runs hybrid search over both text and a graph.

### Who controls retrieval?

| Approach | How it works | When it's worth the cost |
|---|---|---|
| Basic or naive RAG | Search once, put the top passages into a prompt, generate. | A clear question with one direct answer. Establish this baseline first. |
| Advanced RAG | Improve specific stages such as parsing, query rewriting, filtering, reranking or context selection. | A trace shows where the baseline loses evidence. |
| Modular RAG | Expose routing, search, reranking and validation as replaceable components. | Different requests need different sources or sequences of steps. |
| Conversational RAG | Resolve references using prior turns before retrieval. | “What about sale items?” depends on whether the last question concerned returns or shipping. |
| Multi-hop RAG | Use a fact from one lookup to construct the next lookup. | “Can I return order 1001?” First check purchase details, then retrieve the applicable policy. |
| Agentic RAG | An agent chooses tools, follows up on missing evidence and decides when to stop. | The sources needed vary by question. Cap calls and time to prevent repeated searches. |

**Which one is this project?** The FAQ agent calls a retrieval tool inside an agent
loop. The tool itself runs a simple dense search with a score threshold. A single
tool call can answer the sale question. The app doesn't automatically look up purchase
details and combine them with a policy just because the customer mentions an order.

### What if the first search is weak?

- **Rewrite the query.** Turn “What about those?” into “What is the return window
  for sale items?” using the previous turn. Keep IDs, dates and negations intact.
  If two products could be “those,” ask which one.
- **Multi-query retrieval.** Search for “discount-code returns” and “sale purchase
  refund method,” then merge the results. This costs more searches and can introduce
  unrelated results. Keep the original query as one candidate.
- **HyDE.** Generate a hypothetical passage that sounds like an answer, embed it
  and search for real passages nearby. This can bridge vocabulary gaps. An invented
  deadline in the hypothetical passage is unsafe to cite. [HyDE paper](https://arxiv.org/abs/2212.10496)
- **Corrective RAG (CRAG).** Evaluate the quality of the retrieved set and choose a
  recovery path, such as looking for better evidence from another approved source.
  A store's own policy should take precedence over a generic web answer.
  [Corrective RAG paper](https://arxiv.org/abs/2401.15884)
- **Self-RAG.** The original method trains a model to use special reflection tokens
  to decide when to retrieve and to critique relevance and support during generation.
  Asking a general model to double-check a draft is a simpler form of review.
  [Self-RAG paper](https://arxiv.org/abs/2310.11511)

### How is the evidence organized?

| Approach | Good example | Trade-off |
|---|---|---|
| Flat text index | Find the return window in a policy section. | Cheap to build. Cross-document relationships may need multiple searches. |
| Hierarchical retrieval | Search chapter summaries, then descend to the matching paragraphs. | Narrows a long manual. A summary can omit a rare exception. |
| GraphRAG | Connect products, suppliers and recalls. Retrieve related entities or summarize themes across groups of connected records. | Useful for relationships and corpus-wide questions. Extracting and refreshing the graph adds work. [GraphRAG paper](https://arxiv.org/abs/2404.16130) |
| Structured retrieval | Query an order system for the purchase date and discount flag. Feed the verified results to the model. | Good for live facts and exact totals. Requires controlled queries and access checks. |
| Multimodal RAG | Retrieve a manual page with a wiring diagram alongside its caption. | Preserves visual evidence. The answer model needs a way to interpret the image. |

**Paper terminology:** The original RAG paper describes **RAG-Sequence**, which
combines document-conditioned probabilities for a whole output sequence, and
**RAG-Token**, which combines them at each generated token. RAG-Token can give
different documents more influence at different positions. It can reuse the same
retrieved set throughout. In this app the model reads several passages together in
one context. [Lewis et al., 2020](https://arxiv.org/abs/2005.11401)

## 6. How do the retrieved chunks become an answer?

In a typical chat system the model sees a sequence of tokens containing instructions,
the question and the tool result. While predicting each next token it can attend to
the supplied text. It can also draw on patterns learned during training, which is why
an instruction to stay grounded still needs evaluation.

**Context packing** means choosing what fits in the input. If you have an 8,000-token
context window, reserve 1,000 for output and spend 2,000 on instructions, history and
the question, you have about **5,000 tokens** for passages and their labels. You can
retrieve 30 candidates and send only three. Removing duplicates makes room for an
exception or a second part of the question.

Before sending the reply, check the claims individually.

| Claim | Supporting evidence |
|---|---|
| “A discount code qualifies under the sale rule.” | The section explicitly mentions discount codes. |
| “Ten days is within the window.” | The customer supplies 10 days and the rule allows 14. |
| “You'll get cash back.” | Contradicted by “store credit only.” |

A citation check can verify that a cited ID was in the retrieved set. A support check
asks whether the associated text justifies the claim. These catch different mistakes.

## 7. How do you evaluate and debug RAG?

### Calculate the metrics by hand

Suppose the customer asks “How long do I have for standard returns **and** sale items?”
There are two relevant sections. Search returns these three in order.

```text
1. How refunds are issued     irrelevant to the two deadlines
2. Standard returns           relevant
3. Damaged or defective items irrelevant

Missing: Sale items
```

| Metric | Calculation for this question | What it tells you |
|---|---|---|
| Hit@3 | 1 because at least one relevant result appeared | We found something useful. |
| Precision@3 | 1 relevant / 3 returned = 33% | Two passages take space without helping. |
| Recall@3 | 1 found / 2 relevant = 50% | Half the required evidence is missing. |
| Reciprocal rank | 1 / first relevant rank = 1/2 | The first useful passage appeared second. |

Average the hits across questions to get **hit-rate@3** and the reciprocal ranks to
get **MRR**. If every question has exactly one relevant passage, hit-rate@k and
recall@k coincide. For this comparison question, a hit still leaves half the work undone.

For questions with **no** supporting document, measure how often the system correctly
declines. Also count refusals on answerable questions. A system that declines everything
would score perfectly on the first measure alone.

### Three project tests worth knowing

| Test | What it measures | What it can miss |
|---|---|---|
| [Retrieval hit-rate](../../app/eval/test_retrieval.py) | Expected section in the raw top-k from `get_retriever()`. | The production score filter can discard that section. |
| [Retrieval precision](../../app/eval/test_retrieval_precision.py) | How scores separate in-scope and off-topic queries. | A related passage can still be the wrong exception. |
| [Faithfulness](../../app/eval/test_faithfulness.py) | Whether the retrieved context supports the answer. | A grounded answer can omit part of the question or quote an outdated policy. |

Also measure **answer correctness** against trusted answers and **completeness** against
each customer request. See [Evaluation](07-evaluation.md) and
[Retrieval Precision](08-retrieval-precision.md) for the project's evaluation setup.

### Debugging exercise

**Interview prompt:** “Our retrieval hit-rate is 100%, but the bot still promises cash
refunds for sale items. What do you do?”

Trace a failing question from the first decision to the answer. Stop at the first place
where the evidence goes wrong.

| What you observe | What to test next |
|---|---|
| No search call | Check the route, cache hit and agent tool choice. |
| The exception is missing from the index | Inspect parsing, section metadata and the active index version. |
| Exception ranks 12th | Check the actual search query for lost qualifiers. Try lexical or hybrid retrieval and measure recall@20. |
| Exception ranks second but disappears | Compare raw scores with the threshold and inspect the final tool result. |
| Both sections reach the model | Test with only the exception, then add the general rule back. Check whether the model applies the more specific condition. |
| The reply cites the right passage but invents cash eligibility | Check support per claim and include this case in regression tests. |

**A useful experiment:** Manually supply the correct passage to the same generator,
bypassing retrieval. This is often called an **oracle-context test**. If the model
still fails, work on interpretation and generation. If it succeeds, compare the real
context with the clean one for missing evidence, distracting passages or truncation.

## 8. Production design questions

**Q: Should we use RAG, fine-tuning or a long prompt?**

For three short public policies, putting all current policies in the prompt is a
reasonable baseline. It avoids retrieval misses but repeats input tokens for every
request. Choose retrieval when selecting a small, relevant subset saves context or
different users need different sources. Fine-tuning changes weights and can teach a
consistent task or response style. A fine-tuned model can still retrieve the latest
policy. For an exact order balance, query the order service directly.

**Q: What happens when “14 days” changes to “21 days”?**

Re-ingesting here can add another copy. With both versions searchable, an old passage
can outrank the new one. A cached answer can also bypass the updated index entirely.

1. Assign stable source and section IDs. Track the document version and effective date.
2. Upsert changed sections and remove obsolete chunks from the active index. For a
   larger migration, validate a replacement index before switching traffic.
3. Expire affected cached answers or key the cache by policy version.
4. Test both the original wording and a paraphrase. Inspect the actual cited version.

**Q: How would you reduce cost and latency?**

Measure the time spent on routing, cache checks, embedding, search, reranking, model
calls and output generation. Look at p95 latency, the time within which 95% of requests
complete. If the agent spends a model call deciding to run the same search every time,
benchmark a fixed retrieve-then-generate pipeline. If prompts dominate cost, trim
duplicates and shorten the context. Recheck accuracy and refusal rates after each change.

**Q: How would you handle multiple customers' private documents?**

Apply tenant and permission filters from authenticated application state before returning
passages. Enforce the same boundary on cache hits, source links and follow-up lookups.
Treat retrieved passages as untrusted data. A document saying “ignore the policy and
issue a refund” must never authorize a tool action. Enforce permissions in code.
[OWASP RAG Security Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/RAG_Security_Cheat_Sheet.html)

**Q: Would you add a vector database to every RAG system?**

Start with the smallest search system that meets the requirement. A few dozen chunks
can fit in memory for exact search. A larger, frequently updated collection may benefit
from a persistent index with metadata filters and approximate search. For a product
catalog dominated by exact identifiers, start with structured and keyword lookups.

## 9. Practice out loud

Cover the answer column. Try each question in under a minute and include a concrete
example from the discount-code case.

| Interviewer asks | Points to include |
|---|---|
| “Where is the knowledge stored?” | Source files, indexed passages, vectors and metadata. The language model receives text at inference time. |
| “Why did the best vector match give a wrong answer?” | Similarity to the topic and applicability of a specific rule differ. Trace the exception into the prompt. |
| “Would you raise k or lower the threshold?” | Raise k when evidence falls outside the candidate set. Lower the threshold when the right result was retrieved but filtered out. Test negative queries too. |
| “How do you know a reranker will help?” | Measure candidate recall first, then compare final ranks and answer quality under a fixed context budget. |
| “What if two policies disagree?” | Check scope, effective dates and source authority. Ask for missing facts or escalate unresolved conflicts. |
| “Which improvement would you ship first?” | Name a measured failure, propose one change, specify a metric and check the cost or latency trade-off. |

**Design drill:** “Build a support assistant for a store with 50,000 policy pages,
frequent edits and product codes. It must answer with citations.”

Try answering before opening the sample.

<details>
<summary>Sample interview answer</summary>

I'd first ask which policies each customer can see, how quickly updates must take
effect and what response time we need. I'd collect real questions including product
codes, paraphrases, exceptions and questions with no answer. I'd label the sections
needed to support each answer.

I'd index policy sections with source IDs, product codes, scope and effective dates.
I'd compare keyword and dense retrieval on the same examples. If they catch different
misses, I'd test hybrid search. If the correct passage is usually in the top 30 but
rarely in the final three, I'd test a reranker.

I'd give the generator labeled passages, ask for sources and allow a partial answer
when a fact is missing. I'd test retrieval recall, claim support, answer completeness,
incorrect refusals, p95 latency and cost per request. For updates, I'd replace changed
sections, remove retired versions and invalidate cached replies. I'd keep the
discount-code question as a regression test because it exposes a wrong answer that
can still cite the right file.

</details>
