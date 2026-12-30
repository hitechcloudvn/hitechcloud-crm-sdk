<p align="center"><img src="images/banner-vi.png" alt="SDK HiTechCloud CRM"></p>

# Showcase: SDK HiTechCloud CRM

[English](SHOWCASE.md) · **Tiếng Việt** · [Về README](../../README.vi.md)

Liên hệ, cơ hội bán hàng, báo giá và webhook của HiTechCloud CRM từ năm ngôn ngữ.

Tải về: [PowerPoint](hitechcloud-crm-sdk-vi.pptx) · [PDF](hitechcloud-crm-sdk-vi.pdf)

## Bớt phần nối giữa ứng dụng và CRM

| Trước đây | Với dự án này |
| --- | --- |
| Mã của bạn phải tự xin, lưu và làm mới token | Client tự lấy, giữ và làm mới token |
| Mỗi tài nguyên một bộ hàm riêng | Cùng list, get, create, update, delete cho 20 tài nguyên |
| Ai cũng gửi được vào địa chỉ webhook | Hàm có sẵn kiểm X-CRM-Signature trên thân thô |

## SDK gồm những gì

<img src="images/features-vi.png" alt="Liên hệ và công ty; Cơ hội và pipeline; Hoạt động; Hàng loạt và CSV; Webhook; Giới hạn tần suất">

## Từ client ID đến cơ hội đầu tiên

<img src="images/flow-vi.png" alt="Tạo client → Lấy token → Gọi tài nguyên → Nhận sự kiện">

## Mỗi ngôn ngữ một thư mục

| Thành phần | Nhiệm vụ |
| --- | --- |
| Node.js / TypeScript | sdk/nodejs, Node.js 18 trở lên |
| Python | sdk/python, Python 3.8 trở lên |
| PHP | sdk/php, PHP 8.0 trở lên |
| Go | sdk/go, Go 1.21 trở lên |
| Java | sdk/java, Java 11 trở lên |
| mcp, openapi.json | Máy chủ MCP cho trợ lý AI và đặc tả API |

## Trước khi bắt đầu

1. Lấy client ID và secret cho sandbox
2. Cài SDK theo ngôn ngữ của bạn từ kho này
3. Tạo thử một liên hệ rồi chuyển sang production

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

## Điều cần biết

- **Chưa có trên registry công khai.** Cài từ git tag hoặc build từ mã nguồn; README ghi lệnh cho từng ngôn ngữ
- **Giới hạn tần suất.** 120 yêu cầu mỗi phút (tiêu chuẩn), 600 (doanh nghiệp), 240 (sandbox)
- **Chỉ xin scope cần dùng.** Chỉ yêu cầu quyền ứng dụng thật sự cần, ví dụ contacts:read

## Xem trước bài giới thiệu

[<img src="images/deck-vi.png" alt="Xem trước bài giới thiệu">](hitechcloud-crm-sdk-vi.pdf)
