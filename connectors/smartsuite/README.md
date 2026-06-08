# SmartSuite

Syncs solutions, apps (tables), and records from SmartSuite into your workspace.

## Auth

- **Type**: API key + Account ID header
- **Setup**: Generate an API key at your SmartSuite account settings. All requests require both an `Authorization: Token <key>` header and an `Account-Id` header.

## Tables

Meta-schema connector — apps contain user-defined fields discovered at build time.

- **solutions** — Solutions (workspaces)
  - Fields: `id`, `name`, `description`, `slug`, `applications`
- **applications** — Apps (tables) within a solution, includes field definitions
  - Fields: `id`, `name`, `slug`, `solution_id`, `structure` (field definitions)
- **records** — Records in an app, supports incremental sync via `sys_updated_at` filter
  - Fields: `id`, `application_id`, `sys_created_at`, `sys_updated_at` + dynamic fields

## Actions

- **create** record — POST to `/applications/{appId}/records`
- **update** record — PATCH to `/applications/{appId}/records/{recordId}`
- **delete** record — DELETE to `/applications/{appId}/records/{recordId}`

## Pagination

Offset-based (in POST body). Use `offset` and `limit` params. Max 100 per page.

## Rate Limits

60 requests per minute.

## Usage

```bash
mug connector clone --slug smartsuite
mug secret set SMARTSUITE_API_KEY=<your-api-key>
mug secret set SMARTSUITE_ACCOUNT_ID=<your-account-id>
```

**Note**: Record listing uses POST (not GET) with filter/sort criteria in the request body.

## Docs

https://developers.smartsuite.com
