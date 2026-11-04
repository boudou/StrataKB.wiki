# Asking and Searching

## Which tool

```mermaid
flowchart TD
    q{"What are you looking for?"} -->|"A question in plain language"| ask["strata_ask"]
    q -->|"An exact term, code or identifier"| search["strata_search"]
    q -->|"Only chunks with certain metadata"| search
```

| | `strata_ask` | `strata_search` |
| --- | --- | --- |
| Use it for | Questions in plain language | Exact terms and identifiers: `pacs.008`, `AC04`, an error code |
| Query rewriting | Yes, when a provider is set up (see [Query rewriting](#query-rewriting)) | No |
| Searches | Several in parallel, one per rewritten query | One |
| Reranking | Cross-encoder (`RERANKING_ENABLED`, on by default) | No |
| Default results | 10 per query | 5 |
| Filters | `layers` | `layers`, `metadata_filter` |

Both run the same hybrid search. It combines vector similarity, which finds passages with the same meaning, with PostgreSQL full-text search, which finds the exact words. The two rankings are merged with Reciprocal Rank Fusion.

`strata_ask` runs these steps:

```mermaid
flowchart TD
    q["Question"] --> r{"layers given?"}
    r -->|no| route["Route: layer patterns<br/>+ learned affinity"]
    r -->|yes| rw
    route --> rw["Rewrite: learned rewrite or synonyms,<br/>else the language model (optional)"]
    rw --> par["One search per rewritten query"]
    subgraph hs ["Hybrid search, per query"]
        cache{"In cache?"} -->|no| vec["Vector (HNSW)"] & fts["Full-text"]
        vec & fts --> rrf["Merge with RRF"]
    end
    par --> cache
    rrf --> dd["Deduplicate"]
    cache -->|yes| dd
    dd --> rr["Cross-encoder rerank<br/>(unless RERANKING_ENABLED=false)"]
    rr --> out["Chunks + sources + confidence"]
```

## Parameters

`strata_ask(question, layers=None, include_sources=True, top_k=10)`

`strata_search(query, layers=None, top_k=5, metadata_filter=None)`

- `layers`: a list of layer names. Leave it out to let routing choose.
- `top_k`: 1 to 50. Keep it low; large results fill the client's context.
- `metadata_filter`: exact matches on chunk metadata, such as `page` and `total_pages`, for example `{"page": "3"}`.

## Query rewriting

`strata_ask` can turn a question into several searches in the layer's own terms. A language model does the rewriting, and only when a provider is set up; otherwise the question is searched as written. A rewrite proven by earlier use skips the model (see [What the server learns](#what-the-server-learns)).

| Provider | Settings | What leaves this machine |
| --- | --- | --- |
| `anthropic` (the default) | `ANTHROPIC_API_KEY`; `QUERY_REWRITE_MODEL` is optional | Questions and layer descriptions, to Anthropic |
| `openai_compatible` | `QUERY_REWRITE_PROVIDER=openai_compatible`, `QUERY_REWRITE_BASE_URL` (ending in `/v1`) and `QUERY_REWRITE_MODEL`; `QUERY_REWRITE_API_KEY` only if the endpoint asks for one | Questions and layer descriptions, to that endpoint |

The `openai_compatible` provider works with any endpoint that speaks the OpenAI chat API, such as Ollama, LM Studio, vLLM, Azure OpenAI or Groq. `QUERY_REWRITE_MODEL` must name a model the endpoint serves; `OPENAI_API_KEY` is never sent there. For a local Ollama:

```bash
ollama pull llama3.2
```

```bash
QUERY_REWRITE_PROVIDER=openai_compatible
QUERY_REWRITE_BASE_URL=http://127.0.0.1:11434/v1
QUERY_REWRITE_MODEL=llama3.2
```

Small models often wrap their answer in prose or a code fence; StrataKB takes the first JSON list of strings from the reply. When a reply has none, the question is searched as written and the server logs `query_rewrite_json_error`. With `STRATA_LOCAL_ONLY=true` only an endpoint on this machine is allowed; see [Where your data goes](Installation#where-your-data-goes).

## Confidence

Each `strata_ask` response carries a confidence level, based on the reranker's scores (or the similarity scores when reranking is off):

```mermaid
flowchart TD
    t{"Best score >= 0.8 and<br/>3+ results >= 0.6?"} -->|yes| high["high"]
    t -->|no| m{"Best score >= 0.6?"}
    m -->|yes| med["medium"]
    m -->|no| low["low + warning"]
```

| Level | Means |
| --- | --- |
| `high` | The best match scores 0.8 or more, and at least three results score 0.6 or more |
| `medium` | The best match scores 0.6 or more |
| `low` | Nothing scores 0.6. The response includes a warning; try other terms or another layer |

Treat `low` as "the knowledge base probably doesn't cover this".

## Feedback

With learning on (`LEARNING_ENABLED`, the default), every response has an `interaction_id`. Pass it to `strata_feedback` to say how the results did:

```
strata_feedback(interaction_id, helpful=True)
strata_feedback(interaction_id, helpful=False, correct_layer="sepa", better_query="SCT Inst reject codes")
strata_feedback(interaction_id, helpful=True, chunk_feedback={"<chunk_id>": "outdated"})
```

`chunk_feedback` values are `useful`, `wrong` or `outdated`.

## What the server learns

With `LEARNING_ENABLED=true` (the default), StrataKB records each search and learns from it:

- **Rephrased questions.** A question asked again in other words soon after is a hint that the first wording missed.
- **Layer switches.** A question repeated in another layer teaches routing.
- **Explicit feedback.** Ratings from `strata_feedback`.

From these it learns synonyms, query rewrites that worked, and which layers a kind of question belongs to. A proven rewrite is reused without calling the language model. `strata_learning_stats` shows what has been learned, and `strata_reset_learning` (admin) clears it.

```mermaid
flowchart LR
    i["Each ask and search<br/>is recorded"] --> sig["Signals: rephrasing,<br/>layer switch, follow-up, feedback"]
    sig --> pr["Promoter<br/>every 50 interactions"]
    pr --> lr["Learned rewrites<br/>+ synonyms"]
    pr --> af["Layer affinities"]
    pr --> dc["Decay of stale rewrites"]
    lr -->|"used by"| rw["Query rewriting"]
    af -->|"used by"| ro["Routing"]
    rw & ro --> i
```

Stored queries are scrubbed of IBANs, BICs and account numbers unless `LEARNING_STORE_RAW_QUERIES=true`.
