# Layers and Presets

A **knowledge layer** holds the documents of one domain: a standard, a product's documentation, a team's runbooks. Each layer has its own chunk settings, its own routing patterns and a description. Searches can target one layer, several, or none. With none, the question is routed by each layer's patterns.

## Supported formats

| Format | Split along |
| --- | --- |
| PDF | Pages, then size |
| DOCX | Paragraphs; tables become text rows |
| Markdown, HTML | H1 to H3 sections |
| CSV | One chunk per row, each value labelled with its column header |
| JSON | One readable text per file, then size |
| XSD | One chunk per complex type or element group |
| OpenAPI and AsyncAPI YAML | One chunk per operation |

Every chunk is prefixed with `[layer > file > section]` before it is embedded, so a passage keeps its context.

```mermaid
flowchart LR
    f["Files"] --> p["Parse<br/>per format"] --> c["Chunk"] --> x["Prefix<br/>[layer > file > section]"] --> e["Embed"] --> v[("pgvector")]
```

Scanned PDFs have no text layer and come back empty. OCR is on the [roadmap](https://github.com/boudou/StrataKB/blob/main/docs/IMPROVEMENTS.md).

## Two ways to build a layer

**From your MCP client**, as an admin:

1. `strata_create_knowledge_layer` with a `name`, a `display_name` and a `description`.
2. `strata_ingest_documents` with the layer name and an absolute path to a file or folder.

Run `strata_ingest_documents` again after you edit the documents. It syncs the folder and re-embeds only what changed:

```mermaid
flowchart LR
    f["Each file<br/>in the folder"] --> h{"Same content<br/>as last time?"}
    h -->|"yes"| s["Skip"]
    h -->|"new"| a["Add"]
    h -->|"changed"| u["Replace its chunks"]
    g["Tracked file no longer<br/>in the folder"] --> r["Remove its chunks"]
```

- Other folders ingested into the same layer are left alone, and ingesting a single file never removes anything.
- A file that fails to parse keeps its previous chunks and is listed under `errors`.
- The response reports `files_added`, `files_updated`, `files_unchanged` and `files_removed`.
- "Same content" means the same bytes. A change of the layer's `chunk_config` or of the embedding model is not detected: pass `replace_all=True` to rebuild the whole layer.
- Sources are stored by their path relative to the folder, for example `guides/readme.md`.

**From a preset**, which you can keep under version control and rebuild at any time:

```yaml
name: runbooks
display_name: Ops Runbooks
description: Incident runbooks, on-call procedures and failover guides.
chunk_config: {chunk_size: 1200, chunk_overlap: 150}
routing_patterns:            # questions matching any of these search this layer first
  - '\brunbooks?\b'
  - '\b(failover|incident|on-?call)\b'
sources:
  - name: runbooks
    path: runbooks            # relative to the preset file
  - name: postmortems
    path: postmortems
    download: https://wiki.example.com/postmortems   # shown when the folder is missing
```

```bash
uv run python scripts/apply_preset.py presets/runbooks.yaml --dry-run    # parse only
uv run python scripts/apply_preset.py presets/runbooks.yaml              # build
uv run python scripts/apply_preset.py presets/runbooks.yaml --docs-root /srv/docs
```

The `strata_apply_preset` tool does the same from a client. **Applying a preset again rebuilds the layer from scratch.** Folders that are missing are skipped and reported with their `download` link.

```mermaid
flowchart TD
    y["preset.yaml"] --> l["Create or replace the layer"]
    l --> s{"For each source:<br/>folder exists?"}
    s -->|yes| i["Ingest"]
    s -->|no| k["Skip, report the download link"]
```

## Writing a good description

The description is used twice: it tells people what the layer holds, and it tells the query rewriter which terms the layer uses. *"SEPA rulebooks: SCT, SCT Inst, SDD Core; reason codes such as AC04 and AM05"* helps `strata_ask` far more than *"Payments docs"*.

## Routing patterns

Routing patterns are Python regular expressions, matched without regard to case. Write them for the words that only appear in questions about that layer, such as identifiers, product names and acronyms. Patterns that match common words send every question to the layer. You can check routing by asking a question without `layers` and looking at which layers the response lists.

```mermaid
flowchart LR
    q["Question<br/>(no layers given)"] --> m["A routing pattern matches:<br/>0.7"]
    a["Learned affinity<br/>x 0.3"] --> s["Score per layer"]
    m --> s
    s -->|">= 0.2"| l["Search those layers"]
    s -->|"no layer reaches 0.2"| all["Search all layers"]
```

## Examples

The repository ships two presets: `examples/sepa/` and `examples/iso20022/`. The SEPA preset includes a 12-code sample, so it works before you download anything. [examples/README.md](https://github.com/boudou/StrataKB/blob/main/examples/README.md) lists where to download the full documents.

## Changing the embedding model

Update `EMBEDDING_BACKEND`, `EMBEDDING_MODEL` and `EMBEDDING_DIMENSIONS`, then re-embed each layer. Re-embedding uses the stored chunk text, so the source files don't need to be parsed again. The dimensions must match the `vector(...)` column in `db/01_init.sql`.
