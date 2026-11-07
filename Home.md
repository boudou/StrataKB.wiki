# StrataKB

StrataKB turns folders of your documents into a knowledge base that your AI tools can ask through the Model Context Protocol (MCP). Each folder becomes a **layer**: a searchable collection named after the folder. One PostgreSQL database holds every layer, so a whole team can share one server, with roles and an audit log.

StrataKB finds the passages that answer a question and names the files they come from. Your MCP client writes the answer from them and checks it with `strata_verify`. When a passage comes from a layer in extractive mode, StrataKB answers itself, with the document's own sentences and a receipt.

## Quick start

You need [Docker](https://docs.docker.com/get-docker/), [uv](https://docs.astral.sh/uv/) and [Git](https://git-scm.com/). uv installs Python 3.12 if you don't have it.

```mermaid
flowchart LR
    i["Install"] --> a["Add a folder"] --> c["Connect your client"] --> q["Ask"]
```

**1. Install**

```bash
git clone https://github.com/boudou/StrataKB.git
cd StrataKB
uv sync
uv run stratakb db up        # the database, in Docker on 127.0.0.1:5433
```

**2. Add a folder**

```bash
uv run stratakb add path/to/docs
```

It creates a layer named after the folder and reads the documents in it: PDF, Word, Markdown, HTML, plain text and more. It skips files that look like secrets, code or build output, and names the files it skipped (up to five per reason; `--json` lists them all). Run it again after you edit the documents: it reads only what changed.

The first run downloads a model of about 420 MB, and the first question downloads one of about 90 MB. To keep everything on this machine, see [Where your data goes](Installation#where-your-data-goes).

**3. Connect your client**

Add the server to your client's MCP configuration (for example a project `.mcp.json`):

```json
{
  "mcpServers": {
    "stratakb": {
      "command": "uv",
      "args": ["run", "--directory", "/path/to/StrataKB", "python", "-m", "stratakb"],
      "env": {
        "DATABASE_URL": "postgresql://strata:strata_dev_password@127.0.0.1:5433/strata",
        "STRATA_USER": "developer",
        "STRATA_ROLE": "admin"
      }
    }
  }
}
```

Replace `/path/to/StrataKB` with the folder you cloned into, then restart the client. It starts StrataKB itself.

**4. Ask**

Ask your client a question about the documents, for example *"How do we fail over the database?"*. The client calls StrataKB's `strata_ask` tool and gets back the passages that match and the files they come from. It writes the answer and checks it with `strata_verify`. On an extractive layer, `strata_ask` returns the answer itself: the document's own sentences and a receipt.

No documents at hand? Try the [Python PEPs example](Layers-and-Presets#examples).

## The guide

- **[Installation](Installation)**: the database, settings, and where your data goes
- **[Connecting a Client](Connecting-a-Client)**: add StrataKB to your MCP client and choose a role
- **[Layers and Presets](Layers-and-Presets)**: add a folder, what gets skipped, and build layers from a YAML file
- **[Asking and Searching](Asking-and-Searching)**: when to use `strata_ask` or `strata_search`, filters, confidence and feedback
- **[Roles and Audit](Roles-and-Audit)**: who can do what, what gets logged, and how personal data is handled
- **[Troubleshooting](Troubleshooting)**: common problems and how to fix them
- **[Glossary](Glossary)**: the terms the other pages use

## How it fits together

```mermaid
flowchart LR
    client["MCP client"] <-->|"stdio (JSON-RPC)"| server["StrataKB server"]
    cli["stratakb add"] --> pg
    server --> model["Local models<br/>embedding + reranker"]
    cli --> model
    server <--> pg[("PostgreSQL + pgvector")]
    subgraph pg_schemas ["Schemas"]
        core["strata_core<br/>layers, files, users, audit log, receipts"]
        vec["strata_vectors<br/>documents, sections, chunks"]
        learn["strata_learning<br/>interactions, rewrites, synonyms"]
    end
    pg --- pg_schemas
```

Source code and issues: https://github.com/boudou/StrataKB. Already in: `strata_verify` checks every quote and fact of a drafted answer against the cited passages and issues a receipt for a verified draft, which you can open outside the chat. Next up, in the [roadmap](https://github.com/boudou/StrataKB#roadmap): the rest of answers you can prove.
