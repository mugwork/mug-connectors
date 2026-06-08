# Slack

Syncs users and conversations (channels) from a Slack workspace.

## Auth

- **Type**: Bearer token (bot token)
- **Setup**: Create a Slack app at [api.slack.com/apps](https://api.slack.com/apps). Install to your workspace and use the bot token (`xoxb-` prefix). Grant scopes: `users:read`, `users:read.email`, `channels:read`, `groups:read`.

## Tables

- **users** — Workspace members
  - Fields: `id`, `name`, `real_name`, `deleted`, `is_bot`, `profile.email`, `profile.display_name`, `profile.title`
- **conversations** — Channels (public, private, DMs)
  - Fields: `id`, `name`, `is_channel`, `is_private`, `is_archived`, `num_members`, `topic`, `purpose`

## Actions

Read-only connector — no write actions.

## Pagination

Cursor-based. Pass `cursor` from `response_metadata.next_cursor` in response.

## Rate Limits

Tier-based per method. Most list methods are Tier 2 (20 req/min). User info is Tier 4 (100 req/min).

## Usage

```bash
mug connector clone --slug slack
mug secret set SLACK_BOT_TOKEN=<xoxb-your-token>
```

## Docs

https://api.slack.com/methods
