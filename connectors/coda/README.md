# Coda

Syncs documents, tables, columns, rows, and formulas from Coda into your workspace.

## Auth

- **Type**: Bearer token
- **Setup**: Generate an API token at [coda.io/account](https://coda.io/account) under "API Settings".

## Tables

Meta-schema connector — table and column names are user-defined and discovered at build time.

- **docs** — Documents accessible to the token
  - Fields: `id`, `name`, `owner`, `createdAt`, `updatedAt`, `workspace`, `folder`
- **tables** — Tables and views within a document
  - Fields: `id`, `name`, `tableType`, `createdAt`, `updatedAt`
- **columns** — Column definitions within a table
  - Fields: `id`, `name`, `display`, `calculated`, `formula`, `format`
- **rows** — Rows in a table, supports incremental sync via `sortBy=updatedAt`
  - Fields: `id`, `name`, `index`, `createdAt`, `updatedAt`, `values` (dynamic)
- **formulas** — Named formulas in a document
  - Fields: `id`, `name`, `value`

## Actions

- **upsert** rows — POST to `/docs/{docId}/tables/{tableIdOrName}/rows`
- **update** row — PUT to `/docs/{docId}/tables/{tableIdOrName}/rows/{rowIdOrName}`
- **delete** row — DELETE to `/docs/{docId}/tables/{tableIdOrName}/rows/{rowIdOrName}`

## Pagination

Cursor-based. Pass `pageToken` from `nextPageToken` in response. Max 500 rows per page.

## Rate Limits

10 requests per 6 seconds per token. Returns 429 with `Retry-After` header.

## Usage

```bash
mug connector clone --slug coda
mug secret set CODA_TOKEN=<your-token>
```

## Docs

https://coda.io/developers/apis/v1
