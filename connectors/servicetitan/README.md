# ServiceTitan

Syncs customers, locations, jobs, appointments, invoices, estimates, members, and calls from ServiceTitan for field service businesses.

## Auth

- **Type**: Bearer token (OAuth2 client credentials)
- **Setup**: Register an app at [developer.servicetitan.io](https://developer.servicetitan.io/). Obtain `client_id`, `client_secret`, and `ST-App-Key`. Exchange credentials for an access token. All requests require the `ST-App-Key` header. Tenant ID is part of all paths.

## Tables

- **customers** — Customer records (residential/commercial)
  - Fields: `id`, `name`, `type`, `email`, `phoneNumber`, `address`, `active`, `balance`
- **locations** — Service addresses linked to customers
  - Fields: `id`, `customerId`, `name`, `address`
- **jobs** — Service jobs
  - Fields: `id`, `jobNumber`, `customerId`, `locationId`, `jobStatus`, `summary`, `priority`, `totalAmount`
- **appointments** — Scheduled appointments for jobs
  - Fields: `id`, `jobId`, `appointmentNumber`, `start`, `end`, `status`, `assignedTechnicianIds`
- **invoices** — Invoices for completed work
  - Fields: `id`, `jobId`, `customerId`, `invoiceNumber`, `subtotal`, `tax`, `total`, `balance`, `status`
- **estimates** — Sales estimates
  - Fields: `id`, `jobId`, `name`, `status`, `subtotal`, `total`
- **members** — Technicians and staff
  - Fields: `id`, `name`, `email`, `phoneNumber`, `role`, `active`
- **calls** — Phone call records
  - Fields: `id`, `duration`, `from`, `to`, `direction`, `callType`, `customerId`

## Actions

- **create** customer — POST to `/crm/v2/tenant/{tenantId}/customers`
- **update** customer — PATCH to `/crm/v2/tenant/{tenantId}/customers/{customerId}`

## Pagination

Page-based with `continueFrom` cursor. Max 200 items per page. Check `hasMore`.

## Rate Limits

10 requests per second.

## Usage

```bash
mug connector clone --slug servicetitan
mug secret set ST_APP_KEY=<app-key>
mug secret set ST_CLIENT_ID=<client-id>
mug secret set ST_CLIENT_SECRET=<client-secret>
mug secret set ST_TENANT_ID=<tenant-id>
```

## Docs

https://developer.servicetitan.io/
