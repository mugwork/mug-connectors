# Notion

Syncs databases, pages, blocks, and users from Notion into your workspace.

## Auth

- **Type**: Bearer token (internal integration)
- **Setup**: Create an integration at [notion.so/my-integrations](https://www.notion.so/my-integrations). Then share each database/page with the integration to grant access.

## Tables

Meta-schema connector — database properties are user-defined and discovered at build time.

- **databases** — Notion databases with property schemas
  - Fields: `id`, `title`, `description`, `properties`, `created_time`, `last_edited_time`
- **pages** — Pages (rows in a database or standalone pages)
  - Fields: `id`, `properties`, `created_time`, `last_edited_time`, `parent`, `url`
- **users** — Workspace users and bots
  - Fields: `id`, `name`, `email`, `type`

## Actions

- **create** database — POST to `/databases`
- **create** page — POST to `/pages`
- **update** page — PATCH to `/pages/{pageId}`
- **append** blocks — PATCH to `/blocks/{blockId}/children`
- **delete** block — DELETE to `/blocks/{blockId}`

## Pagination

Cursor-based. Pass `start_cursor` from `next_cursor` in response. Check `has_more`. Max 100 per page.

## Rate Limits

3 requests per second per integration.

## Usage

```bash
mug connector clone --slug notion
mug secret set NOTION_TOKEN=<your-integration-token>
```

**Note**: Notion uses POST (not GET) for database queries and search. Requires `Notion-Version: 2022-06-28` header on all requests.

## Docs

https://developers.notion.com/reference
