---
type: guide
created: "2026-12-26"
updated: "2026-12-26"
status: active
tags: []
---

# Quy ước tài liệu

## Tên và vị trí

Dùng tên có nghĩa, Wikilinks gồm đường dẫn từ gốc Vault để tránh trùng tên. Note theo thời gian dùng YYYY-MM-DD - Tên; thêm hậu tố nếu trùng. Không đổi tên hay di chuyển dữ liệu cũ trong phiên thiết lập.

Hai thư mục có sẵn là `00-inbox` và `99-assets`; giữ nguyên chữ thường. Chúng đảm nhiệm vai trò 00-Inbox và 99-Assets theo yêu cầu.

## Metadata

- `type`: loại note; `status`: trạng thái công việc, độc lập với độ tin cậy.
- `created`, `updated`: ngày ISO; ngày của người dùng, múi giờ Asia/Bangkok.
- `project`: mã project hoặc chuỗi rỗng; `sources`: danh sách nguồn, để rỗng khi chưa có.
- `verification`: chua-kiem-chung, doc-source, da-kiem-thu hoặc loi-thoi.
- `origin`: user, ai hoặc source; không đồng nghĩa với người phê duyệt.
- `decision_status`: de-xuat, cho-xac-nhan, chap-thuan hoặc bac-bo. Chỉ ghi chap-thuan với bằng chứng người dùng xác nhận.
- `last_verified`: ngày thực sự kiểm chứng; để rỗng khi chưa kiểm chứng.

## Nguồn và bằng chứng

Mỗi khẳng định kỹ thuật cần nguồn ngay cạnh đoạn hoặc mã nguồn tham chiếu: repository, đường dẫn tương đối, symbol, commit nếu có; nếu không có Git, ghi snapshot/hash và ngày. Tài liệu ngoài cần URL cụ thể, mục liên quan, ngày truy cập thực tế. Không ghi ngày truy cập khi chưa mở nguồn.

Đọc source chỉ chứng minh cách code hiện tại được viết. Kết luận runtime cần môi trường, bước tái hiện, kết quả mong đợi/thực tế và bằng chứng. Ghi riêng quan sát, suy luận, giả thuyết, đề xuất AI và quyết định người dùng. Nguồn mâu thuẫn phải được giữ và giải thích, không tự chọn kết quả thuận ý.

## Chống trùng

Tìm tiêu đề, alias, thuật ngữ Việt/Anh, tags, symbol và nguồn. So sánh phạm vi trước khi tạo. Ưu tiên đề xuất cập nhật note hiện hữu; chỉ sửa sau khi có quyền phù hợp. Không tạo bản sao để lách hạn chế sửa file. Khi chưa được phép, báo rõ nội dung đề nghị cập nhật.

## Nguồn quy ước

Các quy tắc trong bộ tài liệu này là quy trình workspace dựa trên yêu cầu thiết lập ngày 2026-12-26; không phải xác nhận tính đúng của API Roblox.
