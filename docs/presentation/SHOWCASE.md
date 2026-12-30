<p align="center"><img src="images/banner-en.png" alt="HiTechCloud CRM SDK"></p>

# HiTechCloud CRM SDK: showcase

**English** · [Tiếng Việt](SHOWCASE.vi.md) · [Back to README](../../README.md)

Contacts, deals, quotes and webhooks of HiTechCloud CRM from five languages.

Download: [PowerPoint](hitechcloud-crm-sdk-en.pptx) · [PDF](hitechcloud-crm-sdk-en.pdf)

## Less plumbing between your app and the CRM

| Before | With this project |
| --- | --- |
| Your code requests, stores and renews access tokens | The client fetches, caches and refreshes the token |
| Every resource has its own helper functions | The same list, get, create, update, delete on 20 resources |
| Anyone can post to your webhook address | A helper checks X-CRM-Signature on the raw body |

## What the SDK covers

<img src="images/features-en.png" alt="Contacts and companies; Deals and pipelines; Activities; Bulk work and CSV; Webhooks; Rate limits">

## From client ID to the first deal

<img src="images/flow-en.png" alt="Create the client → Get a token → Call a resource → Receive events">

## One folder per language

| Part | What it does |
| --- | --- |
| Node.js / TypeScript | sdk/nodejs, Node.js 18 or newer |
| Python | sdk/python, Python 3.8 or newer |
| PHP | sdk/php, PHP 8.0 or newer |
| Go | sdk/go, Go 1.21 or newer |
| Java | sdk/java, Java 11 or newer |
| mcp, openapi.json | MCP server for AI assistants and the API specification |

## Before you start

1. Get a client ID and secret for the sandbox
2. Install the SDK of your language from this repository
3. Create a test contact, then move to production

```bash
git clone https://github.com/hitechcloudvn/hitechcloud-crm-sdk
cd hitechcloud-crm-sdk && pip install ./sdk/python
export CRM_CLIENT_ID=... CRM_CLIENT_SECRET=...
python3 - <<'PY'
import os
from hitechcloud_crm import CRMClient
crm = CRMClient(client_id=os.environ["CRM_CLIENT_ID"],
                client_secret=os.environ["CRM_CLIENT_SECRET"],
                scope="contacts:read")
print(crm.contacts.list(lifecycle_stage="customer"))
PY
```

## Good to know

- **Not on public registries yet.** Install from the git tag or build from source; the README lists the command for each language
- **Rate limits.** 120 requests per minute (standard), 600 (enterprise), 240 (sandbox)
- **Ask for few scopes.** Request only what the application needs, for example contacts:read

## Deck preview

[<img src="images/deck-en.png" alt="Deck preview">](hitechcloud-crm-sdk-en.pdf)
