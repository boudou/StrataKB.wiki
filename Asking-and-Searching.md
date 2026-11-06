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
| Default results | Passages up to about 1,500 tokens (`ANSWER_TOKEN_BUDGET`), from the best 10 results (`top_k`) across all searches | 5 |
| Filters | `layers` | `layers`, `metadata_filter` |

Both run the same hybrid search. It combines vector similarity, which finds passages with the same meaning, with PostgreSQL full-text search, which finds the exact words. The two rankings are merged with Reciprocal Rank Fusion. A passage found only by its words would rank below every passage found by meaning, so the best full-text matches keep `HYBRID_KEYWORD_SLOTS` places (1 by default, `0` turns it off): an exact term such as a reason code or a message name still comes back when the embedding misses it.

Results quote the document's own text. Each `strata_search` result, and each chunk of a `detailed` `strata_ask` response, carries its `similarity`, how close the question and the passage are in meaning (cosine, up to 1), next to the fused rank `score`.

## When routing finds too little

When you give no `layers`, routing picks them. If the routed search returns fewer results than `top_k`, or only low-confidence ones, it runs again across all layers. The `strata_search` response, and a `detailed` `strata_ask` response, say so:

```json
"routing_fallback": {"reason": "insufficient_results", "searched_layers": "all"}
```

The reason is `insufficient_results` or `low_confidence`. Layers you name yourself are never broadened.

```mermaid
flowchart LR
    q["Question, no layers"] --> r["Search the routed layers"]
    r --> c{"Fewer than top_k results,<br/>or confidence low?"}
    c -->|no| out["Results"]
    c -->|yes| all["Search all layers"] --> out2["Results +<br/>routing_fallback"]
```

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
    rrf --> dd["Merge the searches by rank (RRF)"]
    cache -->|yes| dd
    dd --> rr["Cross-encoder rerank<br/>(unless RERANKING_ENABLED=false)"]
    rr --> pk["Pack passages best first<br/>to ANSWER_TOKEN_BUDGET"]
    pk --> out["status + passages S1, S2, …<br/>each with its citation"]
```

## What strata_ask returns

By default the answer is short: a status, the mode and the passages, each with its own citation, so the client can quote and cite without matching ids to a list of sources.

```json
{
  "status": "found",
  "mode": "grounded",
  "passages": [
    {
      "id": "S1",
      "ref": "d42:1830-1905",
      "text": "7.2 Either party may end this agreement\nwith ninety days' written notice.",
      "citation": {
        "file": "contracts/acme-msa.md",
        "page": null,
        "lines": "30-31",
        "clause_path": "7 Termination > 7.2 Notice",
        "layer": "contracts"
      }
    }
  ],
  "interaction_id": "…"
}
```

- `status` is `found` when the best passage scores high, `partly_found` when it scores medium, and `not_found` when it scores low or nothing came back. The last two add a `next_step`, such as adding a folder with `stratakb add` when no layer covers the question.
- `mode` is `grounded`: the client writes the answer from the passages and cites them by id.
- Passages come best first and fill a budget of about 1,500 tokens (`ANSWER_TOKEN_BUDGET`), each passage's id, ref and citation counted with its text; the first always comes back, and at most 50 do.
- A question that names a clause or section (`clause 7.2`, `Article 12`, `§ 4`, `Annex II`, or a bare `4.3.2` or `7(2)(b)`) is looked up exactly in the structure map of the layers searched: that section comes back first, verbatim, with its citation and `status` `found`. When the same number exists in several documents, each one comes back, cited by its file. A reference that matches no section (a bare `7.2` that is a version or an amount) changes nothing. `strata_search` puts the same sections first, marked `"match": "exact"`.
- `text` is the document's own text, and `ref` names its span in the stored document. The citation gives the file's path relative to the ingested folder, the page (PDFs), the line range and the clause path: the heading or numbered clause the passage sits in (see [Layers and Presets](Layers-and-Presets#structure-and-clauses)).
- `response_format: "detailed"` returns everything as well: `confidence`, the query variants, `retrieved_chunks` with their ids and scores, and `sources`; there `status` is `ok` and the found, partly found or not found is in `answer_status`.

## Checking a drafted answer

After your client writes an answer from the passages, it can pass the draft and the passages' `ref`s, in order (the first is `S1`), to `strata_verify` before showing it:

```mermaid
flowchart LR
    D["Draft + refs"] --> T["Read each span<br/>from the store"]
    T --> C{"Quotes and facts<br/>in the passages?"}
    C -->|yes| V["verified + receipt"]
    C -->|no| F["flags: the text,<br/>and the passages searched"]
```

- The passages' text is read from the stored documents, never taken from the request. A `ref` must lie inside its document and span at most twice the layer's `chunk_size`.
- **Quotes:** every quoted span (`"…" [S2]`) must appear in the passage it cites, as whole words; `...` marks an omission, and each part around it needs at least two words.
- **Facts:** every number, date, amount, percentage, code (`AC01`, `pacs.008`, an IBAN) and clause reference outside the quotes must appear in a passage, after normalising: `30 days` matches `thirty (30) days`, `EUR 1.000,00` matches `1000 EUR`, `2026-11-04` matches `4 November 2026`.
- **Citations:** an `[S5]` when four passages were given is flagged.
- The result is `verified` with a `receipt_id` (open it with `strata_get_receipt`, or from a terminal with `stratakb receipt <id>`, which marks each quote `>>> <<<` in its context; `--json` prints the tool's response), or `flagged` with up to 50 flags such as `"13 days" not found in S1–S4`. Drafts are capped at 50,000 characters.
- The checks run in Python, without a model, so nothing leaves the machine. They catch a changed quote or fact, not a paraphrase that changes the meaning without changing a fact.

## Parameters

`strata_ask(question, layers=None, include_sources=True, top_k=10, response_format="concise")`

`strata_search(query, layers=None, top_k=5, metadata_filter=None)`

`strata_verify(draft, passages)`

- `layers`: a list of layer names. Leave it out to let routing choose.
- `top_k`: 1 to 50. Keep it low; large results fill the client's context. For `strata_ask` it bounds each search and the merged list; the token budget then decides how many of those passages come back.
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

Each `strata_search` response, and each `strata_ask` response with `response_format: "detailed"`, carries a confidence level and the scale it was judged on, `basis`; the concise `strata_ask` answer gives `status` instead:

- `rerank` (reranking on, the default): the reranker's relevance probability for each passage, from 0 to 1.
- `similarity` (reranking off): the cosine similarity between the question and each passage.

```mermaid
flowchart TD
    t{"Best score >= high and<br/>3+ results >= medium?"} -->|yes| high["high"]
    t -->|no| m{"Best score >= medium?"}
    m -->|yes| med["medium"]
    m -->|no| low["low + warning"]
```

| Basis | high | medium |
| --- | --- | --- |
| `rerank` | 0.8 | 0.5 |
| `similarity` | 0.6 | 0.45 |

| Level | Means |
| --- | --- |
| `high` | The best match reaches the high mark, and at least three results reach the medium mark |
| `medium` | The best match reaches the medium mark |
| `low` | Nothing reaches the medium mark. The response includes a warning; try other terms or another layer |

`strata_search` judges its results on the `similarity` basis, since it does not rerank, and the learning loop stores the level it returned with the interaction. A passage without an embedding counts as similarity 0.

When `strata_ask` rewrites a question into several searches, it merges their results by rank (Reciprocal Rank Fusion), so a passage that several searches rank high comes first. Each chunk's `score` is that merged rank, with the best at 1.0, and `rerank_score` is the reranker's probability. Each source's `relevance_score` is the score confidence was judged on: `rerank_score` with reranking, the similarity without.

These thresholds are provisional until the evaluation suite measures them. Confidence stored for questions asked before this scale was introduced is on the old one.

Treat `low` as "the knowledge base probably doesn't cover this".

## Feedback

With learning on (`LEARNING_ENABLED`, the default), every response has an `interaction_id`. Pass it to `strata_feedback` to say how the results did:

```
strata_feedback(interaction_id, helpful=True)
strata_feedback(interaction_id, helpful=False, correct_layer="sepa", better_query="SCT Inst reject codes")
strata_feedback(interaction_id, helpful=True, chunk_feedback={"<chunk_id>": "outdated"})
```

`chunk_feedback` takes the passage ids of the answer (`{"S1": "useful", "S2": "wrong"}`) or chunk ids; values are `useful`, `wrong` or `outdated`.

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
