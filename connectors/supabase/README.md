# Supabase

Syncs rows from Supabase Postgres tables via the PostgREST API into your workspace.

## Auth

- **Type**: API key + Bearer token
- **Setup**: Get your project URL and keys from the Supabase dashboard under Settings > API. Use the `anon` key in the `apikey` header for public access, or the `service_role` key as a Bearer token for full access.

## Tables

Meta-schema connector — tables are user-defined Postgres tables.

- **rows** — Rows from any table (table name is the URL path segment)
  - Fields: `id`, `created_at`, `updated_at` + user-defined columns

## Actions

- **insert** rows — POST to `/{table}`
- **update** rows — PATCH to `/{table}?id=eq.{value}` (must include filter)
- **delete** rows — DELETE to `/{table}?id=eq.{value}` (must include filter)
- **call** function — POST to `/rpc/{functionName}`

## Pagination

Range-based via `Range` header (e.g. `0-9`, `10-19`) or `offset`/`limit` query params. Use `Prefer: count=exact` header to get total count in `Content-Range` response header.

## Rate Limits

~1,000 requests per minute (varies by project plan).

## Usage

```bash
mug connector clone --slug supabase
mug secret set SUPABASE_URL=https://<project-ref>.supabase.co
mug secret set SUPABASE_SERVICE_KEY=<service-role-key>
```

**Note**: Filtering uses PostgREST operator syntax in query params (e.g. `?status=eq.active`, `?updated_at=gt.2024-01-01`).

## Docs

https://supabase.com/docs/guides/api
