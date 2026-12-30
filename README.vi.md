<p align="center"><img src="docs/presentation/images/banner-vi.png" alt="SDK HiTechCloud CRM: Liên hệ, cơ hội bán hàng, báo giá và webhook của HiTechCloud CRM từ năm ngôn ngữ"></p>

# SDK HiTechCloud CRM

[English](README.md) · **Tiếng Việt**

Thư viện gọi HiTechCloud CRM API cho Node.js, Python, PHP, Go và Java. Dùng để chuyển khách tiềm năng từ biểu mẫu website, đồng bộ cơ hội bán hàng với hệ thống của bạn hoặc xử lý khi dữ liệu thay đổi. Bạn cần client ID và secret OAuth2 với đúng scope ứng dụng dùng; có sẵn môi trường sandbox.

**Showcase**: [tính năng, luồng xử lý, thành phần](docs/presentation/SHOWCASE.vi.md) · **Bài giới thiệu**: [PowerPoint](docs/presentation/hitechcloud-crm-sdk-vi.pptx), [PDF](docs/presentation/hitechcloud-crm-sdk-vi.pdf)

<p align="center"><img src="docs/presentation/images/features-vi.png" alt="SDK gồm những gì: Liên hệ và công ty; Cơ hội và pipeline; Hoạt động; Hàng loạt và CSV; Webhook; Giới hạn tần suất"></p>

## Cách hoạt động

<p align="center"><img src="docs/presentation/images/flow-vi.png" alt="Tạo client → Lấy token → Gọi tài nguyên → Nhận sự kiện"></p>

## Tài nguyên

[![CI](https://github.com/hitechcloudvn/hitechcloud-crm-sdk/actions/workflows/ci.yml/badge.svg)](https://github.com/hitechcloudvn/hitechcloud-crm-sdk/actions/workflows/ci.yml)
[![License](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

Liên hệ, công ty, cơ hội, pipeline, giai đoạn, hoạt động, công việc, cuộc gọi, email, cuộc hẹn, ghi chú, nhãn, phân khúc, trường tuỳ chỉnh, nguồn khách hàng, sản phẩm, báo giá, tệp, người dùng và nhóm. Mỗi loại đều có `list`, `get`, `create`, `update` và `delete`.

Ngoài ra còn có: thao tác hàng loạt với liên hệ và cơ hội, nhập và xuất CSV, tải tệp lên và xuống, đăng ký webhook và kiểm `X-CRM-Signature`.

## Môi trường

| Môi trường | Base URL |
|------------|----------|
| Production | `https://crm-gateways.hitechcloud.vn` |
| Sandbox | `https://crm-gateways-sandbox.hitechcloud.vn` |

Tiền tố đường dẫn: `/v1`. Tài liệu chung: [developers.hitechcloud.vn](https://developers.hitechcloud.vn).

## Cài đặt

Các gói chưa có trên npm, PyPI, Packagist hay Maven Central nên các lệnh cài ngắn trong tài liệu cũ chưa chạy được. Hãy cài từ kho mã này:

| Ngôn ngữ | Cách cài |
|---|---|
| Python 3.8+ | `pip install "hitechcloud-crm @ git+https://github.com/hitechcloudvn/hitechcloud-crm-sdk@v1.0.1#subdirectory=sdk/python"` |
| Go 1.21+ | `go get github.com/hitechcloudvn/hitechcloud-crm-sdk/sdk/go@v1.0.1` |
| Node.js 18+ | clone kho mã, chạy `cd sdk/nodejs && npm install && npm run build`, rồi `npm install /đường/dẫn/sdk/nodejs` trong dự án của bạn (`@hitechcloudvn/crm-sdk`) |
| PHP 8.0+ | `composer config repositories.hitechcloud path /path/to/sdk/php && composer require "hitechcloudvn/crm-sdk:*@dev"` |
| Java 11+ | `mvn install` trong `sdk/java`, rồi dùng `vn.hitechcloud:crm-sdk:1.0.0` |

## Xác thực

Mọi yêu cầu đều dùng access token OAuth2 `client_credentials`. Các SDK tự lấy,
cache và làm mới token; bạn chỉ cần cung cấp `client_id`, `client_secret` và
các scope cần thiết.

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

Các scope khả dụng: `contacts:read`, `contacts:write`, `deals:read`,
`deals:write`, `activities:write`, `webhooks:manage`.

## Bắt đầu nhanh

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
  title: "Gói Cloud Server",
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

## Webhook

CRM ký mọi body webhook bằng HMAC-SHA256 và gửi trong header
`X-CRM-Signature`. Mỗi SDK đều có hàm kiểm chứng chữ ký:

```typescript
import { verifyWebhookSignature } from "@hitechcloudvn/crm-sdk";

if (!verifyWebhookSignature(rawBody, req.headers["x-crm-signature"], secret)) {
  return res.status(400).end();
}
```

## Giới hạn tần suất

`120 req/phút` (tiêu chuẩn), `600 req/phút` (doanh nghiệp), `240 req/phút`
(sandbox). Khi nhận `429`, API trả header `Retry-After`; các SDK tự thử lại.

## Tài liệu

- [Bắt đầu nhanh](docs/getting-started.vi.md)
- [Xác thực](docs/authentication.vi.md)
- [Tham chiếu API](docs/api-reference.vi.md)
- [Xử lý lỗi](docs/error-handling.vi.md)
- [Phân trang và giới hạn tần suất](docs/rate-limiting.vi.md)
- [Đặc tả OpenAPI](openapi.json)

## Máy chủ MCP

[`mcp/`](mcp/README.vi.md) là máy chủ Node.js cung cấp cho trợ lý AI một số công cụ gọi API này. Máy chủ chạy trên máy bạn, bằng thông tin xác thực của bạn.

## Phát triển

```bash
(cd sdk/python && pip install -e ".[dev]" && pytest -q)
(cd sdk/nodejs && npm install && npm run build)
(cd sdk/go && go vet ./... && go test ./...)
```

CI còn kiểm tra `openapi.json` và các SDK PHP, Java.

## Hỗ trợ

- Email: support@hitechcloud.vn
- Tài liệu: https://developers.hitechcloud.vn
- Issues: https://github.com/hitechcloudvn/hitechcloud-crm-sdk/issues

## Giấy phép

MIT, xem [LICENSE](LICENSE). © HiTechCloud Vietnam

## Tài liệu dự án

[Giấy phép](LICENSE) · [Chính sách bảo mật](SECURITY.md) · [Đóng góp](CONTRIBUTING.vi.md) · [Quy tắc ứng xử](CODE_OF_CONDUCT.md) · [Hỗ trợ](SUPPORT.md) · [Nhật ký thay đổi](CHANGELOG.vi.md)
