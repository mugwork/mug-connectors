![Mug Connectors](https://pub-b8207fa7ce394b47b9fc818bd5c45470.r2.dev/images/mug-connectors-github-banner.png)

# Mug Connectors

Ready-to-use API connectors for [Mug](https://mug.work) workspaces. Sync data from external platforms into your workspace's local SQLite database, and push changes back via workflow actions.

## Usage

Search and clone connectors from the catalog with the [Mug CLI Agent Kit](https://github.com/mugwork/mug):

```bash
# Search for a connector
mug connector search "hubspot"

# Clone it into your workspace (downloads spec + scaffolds connector file)
mug connector clone --slug hubspot

# Set your API credentials
mug secret set HUBSPOT_BEARER_TOKEN=your-token-here

# Sync data
mug dev
curl -X POST http://localhost:8787/sync/hubspot
```

Or run the [Mug CLI Agent Kit](https://github.com/mugwork/mug)'s bundled  `/connect` skill to have Claude Code, Codex, or Cursor search the catalog automatically before building from scratch.

## Connectors

| Connector | Platform | Auth | Tables | Actions | Quality |
|-----------|----------|------|--------|---------|---------|
| [airtable](connectors/airtable/) | Airtable | bearer | 1 | 3 | deploy-only |
| [asana](connectors/asana/) | Asana | bearer | 6 | 9 | deploy-only |
| [basecamp](connectors/basecamp/) | Basecamp | oauth2 | 2 | 4 | deploy-only |
| [clickup](connectors/clickup/) | ClickUp | bearer | 1 | 6 | deploy-only |
| [coda](connectors/coda/) | Coda | bearer | 1 | 3 | deploy-only |
| [google-sheets](connectors/google-sheets/) | Google Sheets | oauth2 | 0 | 3 | deploy-only |
| [hubspot](connectors/hubspot/) | HubSpot | bearer | 5 | 15 | deploy-only |
| [monday](connectors/monday/) | Monday | bearer | 1 | 3 | deploy-only |
| [notion](connectors/notion/) | Notion | bearer | 4 | 7 | deploy-only |
| [salesforce](connectors/salesforce/) | Salesforce | oauth2 | 6 | 15 | deploy-only |
| [servicetitan](connectors/servicetitan/) | ServiceTitan | bearer | 0 | 2 | deploy-only |
| [slack](connectors/slack/) | Slack | bearer | 5 | — | deploy-only |
| [smartsheet](connectors/smartsheet/) | Smartsheet | bearer | 3 | 3 | deploy-only |
| [smartsuite](connectors/smartsuite/) | SmartSuite | bearer | 2 | 4 | deploy-only |
| [softr](connectors/softr/) | Softr | bearer | 1 | 3 | deploy-only |
| [supabase](connectors/supabase/) | Supabase | bearer | 0 | 4 | deploy-only |
| [trello](connectors/trello/) | Trello | api-key | 2 | 3 | deploy-only |
| [zite](connectors/zite/) | Zite | bearer | 1 | 3 | deploy-only |

## How it works

Each connector contains:

- **`meta.yaml`** — API metadata: auth type, rate limits, docs URL
- **`openapi.yaml`** — OpenAPI 3.0 spec with `x-mug-*` annotations for pagination, rate limits, and incremental sync

When you run `mug connector clone`, the CLI downloads these specs and scaffolds a TypeScript connector file (`connectors/<slug>.ts`) tailored to your workspace. The spec is the recipe — your AI coding agent customizes the output for your specific tables and fields.

## Quality tiers

- **verified-sync** — tested against a live API with real credentials
- **deploy-only** — spec written from API documentation, not yet verified against a live API

## Contributing

This connector catalog is automatically crowdsourced from all deployed Mug workspaces. When a workspace deploys, its connector specs are programatically compared to the catalog and auto merged/published with richer specs winning out. Keep in mind this is connector spec information only — not sensitive connector configuration metadata.
