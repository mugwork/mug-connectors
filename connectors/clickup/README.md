# ClickUp

Syncs teams (workspaces), spaces, folders, lists, and tasks from ClickUp into your workspace.

## Auth

- **Type**: Bearer token
- **Setup**: Create a personal API token at Settings > Apps. Or use OAuth for team-level access.

## Tables

- **teams** — Authorized workspaces
  - Fields: `id`, `name`, `color`, `members`
- **tasks** — Tasks in a list, supports `date_updated_gt` for incremental sync
  - Fields: `id`, `name`, `description`, `status`, `priority`, `date_created`, `date_updated`, `due_date`, `assignees`, `tags`

## Actions

- **create** space — POST to `/team/{team_id}/space`
- **create** folder — POST to `/space/{space_id}/folder`
- **create** list — POST to `/folder/{folder_id}/list`
- **create** task — POST to `/list/{list_id}/task`
- **update** task — PUT to `/task/{task_id}`
- **delete** task — DELETE to `/task/{task_id}`

## Pagination

Page-based (0-indexed). Up to 100 tasks per page. Check `last_page: true` to stop.

## Rate Limits

100 requests per minute.

## Usage

```bash
mug connector clone --slug clickup
mug secret set CLICKUP_TOKEN=<your-token>
```

## Docs

https://clickup.com/api
