# Basecamp

Syncs projects, todolists, todos, messages, people, campfire chats, comments, schedule entries, and documents from Basecamp.

## Auth

- **Type**: OAuth2
- **Setup**: Register an app at [launchpad.37signals.com](https://launchpad.37signals.com/authorization/new). Use authorization code flow. Account ID is part of the base URL.

## Tables

- **projects** — Basecamps (projects)
  - Fields: `id`, `name`, `description`, `status`, `created_at`, `updated_at`
- **people** — All people visible to the current user
  - Fields: `id`, `name`, `email_address`, `admin`, `company`

## Actions

- **create** todo — POST to `/buckets/{projectId}/todolists/{todolistId}/todos.json`
- **update** todo — PUT to `/buckets/{projectId}/todos/{todoId}.json`
- **create** message — POST to `/buckets/{projectId}/message_board/messages.json`
- **create** comment — POST to `/buckets/{projectId}/recordings/{recordingId}/comments.json`

## Pagination

Link header with `rel="next"`. Follow the URL in the Link header for the next page.

## Rate Limits

50 requests per 10 seconds per token. Returns 429 with `Retry-After` header.

## Usage

```bash
mug connector clone --slug basecamp
mug secret set BASECAMP_CLIENT_ID=<client-id>
mug secret set BASECAMP_CLIENT_SECRET=<client-secret>
```

## Docs

https://github.com/basecamp/bc3-api
