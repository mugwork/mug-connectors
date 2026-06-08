# Asana

Syncs projects, tasks, sections, tags, users, and teams from Asana into your workspace.

## Auth

- **Type**: Bearer token
- **Setup**: Create a personal access token at My Settings > Apps > Developer apps > Personal access tokens.

## Tables

- **projects** — Projects in a workspace
  - Fields: `gid`, `name`, `notes`, `color`, `archived`, `created_at`, `modified_at`
- **tasks** — Tasks across projects, supports `modified_since` for incremental sync
  - Fields: `gid`, `name`, `notes`, `completed`, `assignee`, `due_on`, `created_at`, `modified_at`
- **sections** — Sections within a project
  - Fields: `gid`, `name`, `created_at`
- **tags** — Tags in a workspace
  - Fields: `gid`, `name`, `color`, `created_at`
- **users** — Users in a workspace
  - Fields: `gid`, `name`, `email`, `workspaces`
- **teams** — Teams in an organization
  - Fields: `gid`, `name`, `description`

## Actions

- **create** project — POST to `/projects`
- **update** project — PUT to `/projects/{project_gid}`
- **delete** project — DELETE to `/projects/{project_gid}`
- **create** task — POST to `/tasks`
- **update** task — PUT to `/tasks/{task_gid}`
- **delete** task — DELETE to `/tasks/{task_gid}`
- **create** section — POST to `/projects/{project_gid}/sections`
- **update** section — PUT to `/sections/{section_gid}`
- **delete** section — DELETE to `/sections/{section_gid}`

## Pagination

Cursor-based. Pass `offset` from `next_page.offset` in response. Max 100 items per page.

## Rate Limits

1,500 requests per minute.

## Usage

```bash
mug connector clone --slug asana
mug secret set ASANA_TOKEN=<your-token>
```

## Docs

https://developers.asana.com/docs
