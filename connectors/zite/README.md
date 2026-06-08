# Zite

Syncs databases, tables, and records from Zite into your workspace.

## Auth

- **Type**: Bearer token
- **Setup**: Generate an API key from your Zite account settings.

## Tables

Meta-schema connector — table names and fields are user-defined.

- **databases** — Zite databases
  - Fields: `id`, `name`, `tables_count`, `created_at`, `updated_at`
- **tables** — Tables within a database, includes field definitions
  - Fields: `id`, `name`, `database_id`, `fields`, `records_count`
- **records** — Records in a table, supports `modified_after` for incremental sync
  - Fields: `id`, `table_id`, `fields` (dynamic), `created_at`, `modified_at`

## Actions

- **create** record — POST to `/databases/{databaseId}/tables/{tableId}/records`
- **update** record — PATCH to `/databases/{databaseId}/tables/{tableId}/records/{recordId}`
- **delete** record — DELETE to `/databases/{databaseId}/tables/{tableId}/records/{recordId}`

## Pagination

Offset-based. Use `offset` and `limit` params. Max 100 per page. Check `total` in response.

## Rate Limits

60 requests per minute.

## Usage

```bash
mug connector clone --slug zite
mug secret set ZITE_TOKEN=<your-api-key>
```

## Docs

https://www.zite.com/help/database/api/database-api
