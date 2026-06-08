# Airtable

Syncs bases, tables, and records from Airtable into your workspace.

## Auth

- **Type**: Bearer token
- **Setup**: Create a personal access token at [airtable.com/create/tokens](https://airtable.com/create/tokens). Grant `data.records:read` and `schema.bases:read` scopes.

## Tables

Meta-schema connector — table names are user-defined and discovered at build time.

- **bases** — All bases accessible to the token
  - Fields: `id`, `name`, `permissionLevel`
- **tables** — Tables within a base (includes field definitions and views)
  - Fields: `id`, `name`, `description`, `primaryFieldId`, `fields`, `views`
- **records** — Rows in any user-defined table
  - Fields: `id`, `createdTime`, `fields` (dynamic, keyed by column name)

## Actions

- **create** records — POST to `/{baseId}/{tableIdOrName}` (batch, up to 10)
- **update** records — PATCH to `/{baseId}/{tableIdOrName}` (batch, up to 10)
- **delete** records — DELETE to `/{baseId}/{tableIdOrName}` (batch, up to 10)

## Pagination

Offset-based. Pass the `offset` string from the response as a query param to fetch the next page. Max 100 records per page.

## Rate Limits

5 requests per second per base. Batch operations count as one request.

## Usage

```bash
mug connector clone --slug airtable
mug secret set AIRTABLE_TOKEN=<your-token>
```

## Docs

https://airtable.com/developers/web/api/introduction
