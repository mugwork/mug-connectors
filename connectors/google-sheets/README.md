# Google Sheets

Syncs spreadsheet metadata and cell values from Google Sheets into your workspace.

## Auth

- **Type**: OAuth2
- **Setup**: Create a Google Cloud project, enable the Sheets API, and configure OAuth consent screen. Create OAuth 2.0 credentials (client ID + secret). Scopes: `spreadsheets.readonly` for read, `spreadsheets` for read/write.

## Tables

Meta-schema connector — sheet names and column headers are user-defined.

- **spreadsheet** — Spreadsheet metadata (sheets, properties, named ranges)
  - Fields: `spreadsheetId`, `properties.title`, `sheets`, `namedRanges`
- **values** — Cell values from any range in A1 notation
  - Fields: `range`, `majorDimension`, `values` (2D array)

## Actions

- **update** values — PUT to `/spreadsheets/{id}/values/{range}`
- **append** rows — POST to `/spreadsheets/{id}/values/{range}:append`
- **batchUpdate** structure — POST to `/spreadsheets/{id}:batchUpdate` (add/delete sheets, format cells)

## Pagination

No pagination on values — reads return the full range. Use `batchGet` to read multiple ranges in one request.

## Rate Limits

60 read requests and 60 write requests per minute per user.

## Usage

```bash
mug connector clone --slug google-sheets
mug secret set GOOGLE_CLIENT_ID=<client-id>
mug secret set GOOGLE_CLIENT_SECRET=<client-secret>
```

## Docs

https://developers.google.com/sheets/api/reference/rest
