# Roles and Audit

## Roles

Every tool requires a role. Each role can do everything the roles below it can.

```mermaid
flowchart LR
    viewer["viewer<br/>ask, search, feedback"] --> operator["operator<br/>+ read-only SQL"] --> admin["admin<br/>+ layers, users, audit, reset"]
```

| Role | Can |
| --- | --- |
| `viewer` | Ask and search, give feedback, list layers, see learning stats, inspect the schema and sample chunks |
| `operator` | Everything above, plus run read-only SQL (`strata_db_query`) and see query plans (`strata_db_explain`) |
| `admin` | Everything above, plus create, ingest, rebuild and delete layers, reset learning, read the audit log and manage users |

A user is created the first time they connect, with the role from `STRATA_ROLE`. An admin can change it with `strata_admin_update_role` and list users with `strata_admin_list_users`.

**On the stdio transport, roles separate duties; they don't enforce security.** Whoever starts the server sets `STRATA_ROLE`. For real limits, give each person a database user with only the PostgreSQL privileges they need. [SECURITY.md](https://github.com/boudou/StrataKB/blob/main/SECURITY.md) has the details.

## Audit log

Searches and every change to data are written to `strata_core.audit_log`, with the user, the tool, the parameters and the time. Admins query it with `strata_admin_audit_log`:

```
strata_admin_audit_log(user_id="alice", from_date="2026-11-01", limit=50)
strata_admin_audit_log(tool_name="strata_delete_knowledge_layer")
```

Parameters that look like secrets, such as API keys and passwords, are redacted before they are written.

## Read-only SQL

`strata_db_query` and `strata_db_explain` run each statement in a read-only transaction that is always rolled back. Point `READONLY_DATABASE_URL` at the `strata_readonly` role from `db/03_readonly_role.sql`. That role can only `SELECT` from the StrataKB schemas. On a superuser connection, a read-only transaction can still call file-reading functions such as `pg_read_file()`.

## Personal data

- **Logs** (stderr, JSON): IBANs and card numbers are masked.
- **Stored queries** (learning): IBANs, BICs and account numbers are replaced with placeholders, unless `LEARNING_STORE_RAW_QUERIES=true`.
- **Documents**: ingested text is stored as is. Don't ingest documents that hold personal data you aren't allowed to keep.

## Untrusted content

Ingested documents are untrusted input, and their text reaches your MCP client. A document can contain instructions aimed at the model reading it. Only ingest sources you trust, and review what your client does with retrieved text.
