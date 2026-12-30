<p align="center"><img src="docs/presentation/images/banner-en.png" alt="HiTechCloud CRM SDK: Contacts, deals, quotes and webhooks of HiTechCloud CRM from five languages"></p>

# HiTechCloud CRM SDK

**English** · [Tiếng Việt](README.vi.md)

Client libraries for the HiTechCloud CRM API in Node.js, Python, PHP, Go and Java. Use them to copy leads from a website form, keep deals in step with your own system or react when a record changes. You need an OAuth2 client ID and secret with the scopes your application uses; a sandbox is available.

**Showcase**: [features, flow, components](docs/presentation/SHOWCASE.md) · **Overview deck**: [PowerPoint](docs/presentation/hitechcloud-crm-sdk-en.pptx), [PDF](docs/presentation/hitechcloud-crm-sdk-en.pdf)

<p align="center"><img src="docs/presentation/images/features-en.png" alt="What the SDK covers: Contacts and companies; Deals and pipelines; Activities; Bulk work and CSV; Webhooks; Rate limits"></p>

## How it works

<p align="center"><img src="docs/presentation/images/flow-en.png" alt="Create the client → Get a token → Call a resource → Receive events"></p>

## Resources

[![CI](https://github.com/hitechcloudvn/hitechcloud-crm-sdk/actions/workflows/ci.yml/badge.svg)](https://github.com/hitechcloudvn/hitechcloud-crm-sdk/actions/workflows/ci.yml)
[![License](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

Contacts, companies, deals, pipelines, stages, activities, tasks, calls, emails, meetings, notes, tags, segments, custom fields, lead sources, products, quotes, files, users and teams. Each one has `list`, `get`, `create`, `update` and `delete`.

In addition: bulk operations for contacts and deals, CSV import and export, file upload and download, webhook registration and `X-CRM-Signature` verification.

## Environments

| Environment | Base URL |
|-------------|----------|
| Production | `https://crm-gateways.hitechcloud.vn` |
| Sandbox | `https://crm-gateways-sandbox.hitechcloud.vn` |

Base path: `/v1`. Portal documentation: [developers.hitechcloud.vn](https://developers.hitechcloud.vn).

## Install

The packages are not on npm, PyPI, Packagist or Maven Central yet, so the short commands you may find in older pages do not work. Install from this repository:

| Language | How |
|---|---|
| Python 3.8+ | `pip install "hitechcloud-crm @ git+https://github.com/hitechcloudvn/hitechcloud-crm-sdk@v1.0.1#subdirectory=sdk/python"` |
| Go 1.21+ | `go get github.com/hitechcloudvn/hitechcloud-crm-sdk/sdk/go@v1.0.1` |
| Node.js 18+ | clone, then `cd sdk/nodejs && npm install && npm run build`, and `npm install /path/to/sdk/nodejs` in your project (`@hitechcloudvn/crm-sdk`) |
| PHP 8.0+ | `composer config repositories.hitechcloud path /path/to/sdk/php && composer require "hitechcloudvn/crm-sdk:*@dev"` |
| Java 11+ | `mvn install` in `sdk/java`, then use `vn.hitechcloud:crm-sdk:1.0.0` |

## Authentication

Every request uses an OAuth2 `client_credentials` access token. The SDKs fetch,
cache and refresh the token automatically; you only supply `client_id`,
`client_secret` and the scopes you need.

```bash
curl -X POST "https://crm-gateways.hitechcloud.vn/v1/oauth/token" \
  -H "Content-Type: application/json" \
  -d '{
    "grant_type": "client_credentials",
    "client_id": "YOUR_CLIENT_ID",
    "client_secret": "YOUR_CLIENT_SECRET",
    "scope": "contacts:read contacts:write deals:read deals:write"
  }'
```

Available scopes: `contacts:read`, `contacts:write`, `deals:read`,
`deals:write`, `activities:write`, `webhooks:manage`.

## Quick start

### Node.js / TypeScript

```typescript
import { CRMClient } from "@hitechcloudvn/crm-sdk";

const crm = new CRMClient({
  clientId: process.env.CRM_CLIENT_ID!,
  clientSecret: process.env.CRM_CLIENT_SECRET!,
  scope: "contacts:read contacts:write deals:read deals:write",
});

const contacts = await crm.contacts.list({ lifecycle_stage: "customer" });
const deal = await crm.deals.create({
  title: "Cloud Server package",
  pipeline_id: "pl_sales",
  stage_id: "stg_qualified",
  amount: 24000000,
});
```

### Python

```python
from hitechcloud_crm import CRMClient

crm = CRMClient(
    client_id="YOUR_CLIENT_ID",
    client_secret="YOUR_CLIENT_SECRET",
    scope="contacts:read contacts:write",
)

contacts = crm.contacts.list(lifecycle_stage="customer")
contact = crm.contacts.create(first_name="Nguyen", email="vana@example.com")
```

### PHP

```php
use HiTechCloud\CRM\Client;

$crm = new Client([
    'client_id' => 'YOUR_CLIENT_ID',
    'client_secret' => 'YOUR_CLIENT_SECRET',
    'scope' => 'contacts:read contacts:write',
]);

$contacts = $crm->contacts()->list(['lifecycle_stage' => 'customer']);
```

### Go

```go
import crm "github.com/hitechcloudvn/hitechcloud-crm-sdk/sdk/go"

client, _ := crm.NewClient(
    crm.WithClientCredentials("YOUR_CLIENT_ID", "YOUR_CLIENT_SECRET", "contacts:read contacts:write"),
)
contacts, _ := client.Contacts.List(map[string]string{"lifecycle_stage": "customer"})
```

### Java

```xml
<dependency>
  <groupId>vn.hitechcloud</groupId>
  <artifactId>crm-sdk</artifactId>
  <version>1.0.0</version>
</dependency>
```

```java
import vn.hitechcloud.crm.CRMClient;

CRMClient crm = new CRMClient("YOUR_CLIENT_ID", "YOUR_CLIENT_SECRET",
        "contacts:read contacts:write");
Map<String, Object> contacts = crm.contacts().list(Map.of("lifecycle_stage", "customer"));
```

## Webhooks

The CRM signs every webhook body with HMAC-SHA256 and sends it in the
`X-CRM-Signature` header. Each SDK ships a verification helper:

```typescript
import { verifyWebhookSignature } from "@hitechcloudvn/crm-sdk";

if (!verifyWebhookSignature(rawBody, req.headers["x-crm-signature"], secret)) {
  return res.status(400).end();
}
```

## Rate limits

`120 req/min` (standard), `600 req/min` (enterprise), `240 req/min` (sandbox).
On `429` the API returns a `Retry-After` header; the SDKs retry automatically.

## Documentation

- [Getting started](docs/getting-started.md)
- [Authentication](docs/authentication.md)
- [API reference](docs/api-reference.md)
- [Error handling](docs/error-handling.md)
- [Pagination and rate limits](docs/rate-limiting.md)
- [OpenAPI specification](openapi.json)

## MCP server

[`mcp/`](mcp/README.md) holds a Node.js server that gives an AI assistant a small set of tools for this API. It runs on your machine with your own credentials.

## Development

```bash
(cd sdk/python && pip install -e ".[dev]" && pytest -q)
(cd sdk/nodejs && npm install && npm run build)
(cd sdk/go && go vet ./... && go test ./...)
```

CI also validates `openapi.json` and checks the PHP and Java SDKs.

## Support

- Email: support@hitechcloud.vn
- Docs: https://developers.hitechcloud.vn
- Issues: https://github.com/hitechcloudvn/hitechcloud-crm-sdk/issues

## License

MIT, see [LICENSE](LICENSE). © HiTechCloud Vietnam

## Project documents

[License](LICENSE) · [Security policy](SECURITY.md) · [Contributing](CONTRIBUTING.md) · [Code of conduct](CODE_OF_CONDUCT.md) · [Support](SUPPORT.md) · [Changelog](CHANGELOG.md)
