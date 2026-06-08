# HubSpot

Syncs contacts, companies, deals, tickets, and line items from HubSpot CRM into your workspace.

## Auth

- **Type**: Bearer token
- **Setup**: Create a private app at Settings > Integrations > Private Apps. Grant scopes for the CRM objects you need (e.g. `crm.objects.contacts.read`).

## Tables

- **contacts** — CRM contacts
  - Fields: `id`, `email`, `firstname`, `lastname`, `phone`, `createdAt`, `updatedAt`
- **companies** — CRM companies
  - Fields: `id`, `name`, `domain`, `industry`, `city`, `createdAt`, `updatedAt`
- **deals** — CRM deals (sales pipeline)
  - Fields: `id`, `dealname`, `amount`, `dealstage`, `pipeline`, `closedate`
- **tickets** — Support tickets
  - Fields: `id`, `subject`, `content`, `hs_pipeline`, `hs_pipeline_stage`, `hs_ticket_priority`
- **line_items** — Line items attached to deals
  - Fields: `id`, `name`, `quantity`, `price`, `amount`, `hs_product_id`

## Actions

- **create/update/delete** contact — POST/PATCH/DELETE on `/crm/v3/objects/contacts`
- **create/update/delete** company — POST/PATCH/DELETE on `/crm/v3/objects/companies`
- **create/update/delete** deal — POST/PATCH/DELETE on `/crm/v3/objects/deals`
- **create/update/delete** ticket — POST/PATCH/DELETE on `/crm/v3/objects/tickets`
- **create/update/delete** line item — POST/PATCH/DELETE on `/crm/v3/objects/line_items`

## Pagination

Cursor-based. Pass `after` from `paging.next.after` in response. Max 100 per page.

## Rate Limits

100 requests per 10 seconds.

## Usage

```bash
mug connector clone --slug hubspot
mug secret set HUBSPOT_TOKEN=<your-private-app-token>
```

## Docs

https://developers.hubspot.com/docs/api/crm
