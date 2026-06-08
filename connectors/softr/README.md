# Softr

Syncs records from Softr database tables into your workspace.

## Auth

- **Type**: API key + domain header
- **Setup**: Get your API key from Softr app settings. All requests require both `Softr-Api-Key` and `Softr-Domain` headers (e.g. `yourdomain.softr.app`).

## Tables

Meta-schema connector — table schemas are user-defined.

- **records** — Records from any table (table name passed as `table_name` query param)
  - Fields: `id`, `table_name`, `data` (dynamic fields), `created_at`, `updated_at`

## Actions

- **create** record — POST to `/records`
- **update** record — PATCH to `/records/{recordId}`
- **delete** record — DELETE to `/records/{recordId}`

## Pagination

Offset-based. Use `offset` and `limit` params. Max 100 per page. Check `total` in response.

## Rate Limits

60 requests per minute.

## Usage

```bash
mug connector clone --slug softr
mug secret set SOFTR_API_KEY=<your-api-key>
mug secret set SOFTR_DOMAIN=<yourdomain.softr.app>
```

**Note**: Flat API surface — table name is a query parameter, not a URL path segment. No incremental sync support.

## Docs

https://docs.softr.io/softr-api/softr-database-api
