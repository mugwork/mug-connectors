# Trello

Syncs boards, lists, cards, members, checklists, and labels from Trello into your workspace.

## Auth

- **Type**: API key + token (query params)
- **Setup**: Get your API key at [trello.com/app-key](https://trello.com/app-key). Generate a token from the link on that page. Both `key` and `token` are passed as query params on every request.

## Tables

- **boards** — Boards the authenticated user is a member of
  - Fields: `id`, `name`, `desc`, `closed`, `url`, `dateLastActivity`
- **cards** — Cards on a board, supports `since` for incremental sync
  - Fields: `id`, `name`, `desc`, `idList`, `due`, `closed`, `dateLastActivity`, `url`
- **members** — Members of a board
  - Fields: `id`, `fullName`, `username`, `avatarUrl`
- **checklists** — Checklists on a board
  - Fields: `id`, `name`, `idCard`, `checkItems`
- **labels** — Labels on a board
  - Fields: `id`, `name`, `color`, `idBoard`

## Actions

- **create** card — POST to `/cards`
- **update** card — PUT to `/cards/{cardId}`
- **delete** card — DELETE to `/cards/{cardId}`

## Pagination

Cursor-like via `before` param with last card ID. Max 1,000 per request.

## Rate Limits

100 requests per 10 seconds per token. 300 requests per 10 seconds per API key.

## Usage

```bash
mug connector clone --slug trello
mug secret set TRELLO_KEY=<your-api-key>
mug secret set TRELLO_TOKEN=<your-token>
```

## Docs

https://developer.atlassian.com/cloud/trello/rest/
