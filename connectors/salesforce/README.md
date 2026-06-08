# Salesforce

Syncs accounts, contacts, opportunities, leads, and cases from Salesforce CRM into your workspace.

## Auth

- **Type**: OAuth2
- **Setup**: Create a Connected App in Setup > App Manager. Use authorization code flow. Token URL: `https://login.salesforce.com/services/oauth2/token`. Base URL is instance-specific (e.g. `yourorg.my.salesforce.com`).

## Tables

All objects are queried via the SOQL endpoint (`/query?q=SELECT ... FROM ...`).

- **Account** — Companies/organizations
  - Fields: `Id`, `Name`, `Industry`, `Phone`, `Website`, `LastModifiedDate`
- **Contact** — People associated with accounts
  - Fields: `Id`, `FirstName`, `LastName`, `Email`, `AccountId`, `LastModifiedDate`
- **Opportunity** — Sales pipeline deals
  - Fields: `Id`, `Name`, `StageName`, `Amount`, `CloseDate`, `LastModifiedDate`
- **Lead** — Prospective contacts
  - Fields: `Id`, `FirstName`, `LastName`, `Company`, `Email`, `Status`
- **Case** — Support cases
  - Fields: `Id`, `Subject`, `Description`, `Status`, `Priority`

## Actions

- **create/update/delete** Account — POST/PATCH/DELETE on `/sobjects/Account`
- **create/update/delete** Contact — POST/PATCH/DELETE on `/sobjects/Contact`
- **create/update/delete** Opportunity — POST/PATCH/DELETE on `/sobjects/Opportunity`
- **create/update/delete** Lead — POST/PATCH/DELETE on `/sobjects/Lead`
- **create/update/delete** Case — POST/PATCH/DELETE on `/sobjects/Case`

## Pagination

Cursor-based via `nextRecordsUrl`. When results exceed 2,000 records, follow the URL in the response.

## Rate Limits

~100,000 requests per 24-hour rolling window (varies by Salesforce edition).

## Usage

```bash
mug connector clone --slug salesforce
mug secret set SALESFORCE_CLIENT_ID=<client-id>
mug secret set SALESFORCE_CLIENT_SECRET=<client-secret>
```

## Docs

https://developer.salesforce.com/docs/atlas.en-us.api_rest.meta/api_rest
