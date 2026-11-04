# Troubleshooting

Start with `strata_admin_health`. It checks the database connection, pgvector and the schemas in one call.

```mermaid
flowchart TD
    s{"Does the server start?"} -->|no| st["Server failed to start"]
    s -->|yes| h{"strata_admin_health OK?"}
    h -->|"database unreachable"| cr["Connection refused"]
    h -->|"schema missing"| sm["A schema is missing"]
    h -->|yes| r{"What is wrong with results?"}
    r -->|"nothing from a PDF"| pdf["PDF returns nothing"]
    r -->|"always one layer"| rt["Same layer every time"]
    r -->|"old content"| ca["Results out of date"]
```

## The client says the server failed to start

- **Timeout.** The first start downloads the embedding model. Raise your client's MCP startup timeout, or run a search once from the command line so the model is cached.
- **Something printed to stdout.** The MCP protocol uses stdout, and logs go to stderr. If you added a `print()` while debugging, remove it.
- **Wrong path.** The `--directory` in your MCP configuration must point at the cloned folder.

## Connection refused on port 5433

- Check that the container is up: `docker compose ps`.
- On Windows, use `127.0.0.1` rather than `localhost` in the database URLs. `localhost` can resolve to the IPv6 address `::1`, which some Docker setups don't forward.

## A schema is missing

The `db/*.sql` scripts run only when the data volume is created. If you started the container before a schema was added, apply it by hand:

```bash
docker compose exec -T postgres psql -U strata -d strata -f /docker-entrypoint-initdb.d/02_learning.sql
```

## An older layer lost a folder after upgrading

A layer ingested by a version before file tracking is rebuilt on its next ingestion, and that run keeps only the folder it ingests. Ingest each of the layer's other folders once more. Applying a preset rebuilds every folder, so preset layers are not affected. The server adds the tracking table to an existing database by itself at startup; if its database user may not change the schema, the error names the SQL file to run as the database owner.

## A PDF ingested but returns nothing

The PDF is probably scanned, so it has no text layer. Run it through an OCR tool such as `ocrmypdf` and ingest the result.

## Every question goes to the same layer

One of that layer's routing patterns matches common words. Make the patterns more specific; see [Layers and Presets](Layers-and-Presets#routing-patterns).

## Results look out of date

Results are cached for `CACHE_TTL_SECONDS` (600 by default). Ingesting into a layer clears that layer's cache. To rule the cache out, set `CACHE_ENABLED=false`.

## Still stuck

Set `LOG_LEVEL=DEBUG` and [open a bug report](https://github.com/boudou/StrataKB/issues/new?template=bug_report.md). Include the versions and the log lines around the error, after removing anything private.
