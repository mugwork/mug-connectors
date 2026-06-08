# Monday

Syncs boards, items, columns, groups, and updates from Monday.com into your workspace.

## Auth

- **Type**: Bearer token
- **Setup**: Generate an API token at your avatar > Developers > My Access Tokens.

## Tables

- **boards** — All accessible boards
  - Fields: `id`, `name`, `state`, `board_kind`, `updated_at`
- **items** — Items (rows) in a board
  - Fields: `id`, `name`, `state`, `group`, `column_values`, `updated_at`
- **columns** — Column definitions for a board
  - Fields: `id`, `title`, `type`, `settings_str`
- **groups** — Groups within a board
  - Fields: `id`, `title`, `color`, `position`
- **updates** — Comments/updates on board items
  - Fields: `id`, `body`, `created_at`, `creator`, `item_id`

## Actions

- **create** item — POST to `/boards/{boardId}/items`
- **update** item — PATCH to `/items/{itemId}`
- **move** item to group — POST to `/items/{itemId}/move`

## Pagination

Cursor-based. Max 500 items per page.

## Rate Limits

10,000,000 complexity points per minute. Simple queries cost 1-10 points; complex nested queries can cost 1,000+.

## Usage

```bash
mug connector clone --slug monday
mug secret set MONDAY_TOKEN=<your-api-token>
```

**Note**: Monday uses a GraphQL API. The generated connector code will need manual conversion from REST-like scaffolds to GraphQL queries.

## Docs

https://developer.monday.com/api-reference
