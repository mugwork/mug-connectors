# Smartsheet

Syncs sheets, rows, columns, workspaces, and reports from Smartsheet into your workspace.

## Auth

- **Type**: Bearer token
- **Setup**: Generate an API access token at Account > Personal Settings > API Access.

## Tables

- **sheets** — All sheets accessible to the token
  - Fields: `id`, `name`, `accessLevel`, `modifiedAt`, `permalink`
- **rows** — Rows in a sheet, supports `rowsModifiedSince` for incremental sync
  - Fields: `id`, `sheetId`, `rowNumber`, `cells`, `modifiedAt`
- **columns** — Column definitions for a sheet
  - Fields: `id`, `title`, `type`, `primary`, `index`
- **workspaces** — Workspaces
  - Fields: `id`, `name`, `accessLevel`, `permalink`
- **reports** — Reports
  - Fields: `id`, `name`, `accessLevel`, `modifiedAt`

## Actions

- **add** rows — POST to `/sheets/{sheetId}/rows`
- **update** rows — PUT to `/sheets/{sheetId}/rows`
- **delete** rows — DELETE to `/sheets/{sheetId}/rows?ids=...`

## Pagination

Page-based. Use `page` and `pageSize` params. Check `totalPages` in response.

## Rate Limits

300 requests per minute.

## Usage

```bash
mug connector clone --slug smartsheet
mug secret set SMARTSHEET_TOKEN=<your-api-token>
```

## Docs

https://smartsheet.redoc.ly/
