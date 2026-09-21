![Mug Connectors](https://pub-b8207fa7ce394b47b9fc818bd5c45470.r2.dev/images/mug-connectors-github-banner.png)

# Mug Connectors (Archived)

> **This project has been sunsetted and is no longer active.** Follow what the developer is working on now at [tylerberggren.com](https://tylerberggren.com).

---

Ready-to-use API connectors for [Mug](https://mug.work) workspaces. Synced data from external platforms into a workspace's local SQLite database, and pushed changes back via workflow actions.

## Connectors

| Connector | Platform | Auth | Tables | Actions |
|-----------|----------|------|--------|---------|
| [airtable](connectors/airtable/) | Airtable | bearer | 1 | 3 |
| [asana](connectors/asana/) | Asana | bearer | 6 | 9 |
| [basecamp](connectors/basecamp/) | Basecamp | oauth2 | 2 | 4 |
| [clickup](connectors/clickup/) | ClickUp | bearer | 1 | 6 |
| [coda](connectors/coda/) | Coda | bearer | 1 | 3 |
| [google-sheets](connectors/google-sheets/) | Google Sheets | oauth2 | 0 | 3 |
| [hubspot](connectors/hubspot/) | HubSpot | bearer | 5 | 15 |
| [monday](connectors/monday/) | Monday | bearer | 1 | 3 |
| [notion](connectors/notion/) | Notion | bearer | 4 | 7 |
| [salesforce](connectors/salesforce/) | Salesforce | oauth2 | 6 | 15 |
| [servicetitan](connectors/servicetitan/) | ServiceTitan | bearer | 0 | 2 |
| [slack](connectors/slack/) | Slack | bearer | 5 | — |
| [smartsheet](connectors/smartsheet/) | Smartsheet | bearer | 3 | 3 |
| [smartsuite](connectors/smartsuite/) | SmartSuite | bearer | 2 | 4 |
| [softr](connectors/softr/) | Softr | bearer | 1 | 3 |
| [supabase](connectors/supabase/) | Supabase | bearer | 0 | 4 |
| [trello](connectors/trello/) | Trello | api-key | 2 | 3 |
| [zite](connectors/zite/) | Zite | bearer | 1 | 3 |

## How it worked

Each connector contained a `meta.yaml` (API metadata) and `openapi.yaml` (OpenAPI 3.0 spec with `x-mug-*` annotations). The Mug CLI scaffolded TypeScript connector files from these specs.

## Contact

Tyler Berggren | [tyler@mug.work](mailto:tyler@mug.work) | [LinkedIn](https://www.linkedin.com/in/tyler-berggren)
