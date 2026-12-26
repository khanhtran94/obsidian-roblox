---
type: workflow
status: active
created: "2026-12-26"
updated: "2026-12-26"
---

# Project Initialization

## Đầu vào

Người dùng đã chọn ý tưởng/project và xác nhận source root.

## Các bước

1. Tìm project hiện hữu theo ID, tên và repository; tránh tạo hai hồ sơ cùng project.
2. Chọn ID duy nhất; tạo 05-Projects/<project-id>/ với Project.md và Current State.md từ template.
3. Ghi đường dẫn source bên ngoài Vault, template gốc, revision và trạng thái dirty thực tế; không sao chép source.
4. Thống nhất vòng lặp gameplay, MVP, ngoài phạm vi, tiêu chí hoàn tất và câu hỏi còn mở. Phần AI đề xuất phải được đánh dấu.
5. Chỉ tạo Devlogs, Decisions, Playtests, Bugs, Postmortems khi có note thật; không tạo dữ liệu demo.
6. Thêm Wikilinks vào Project và Projects Index khi có quyền sửa; ghi Current State về việc thực sự đã làm.

## Hoàn tất khi

Hai note project thật, phạm vi rõ, nguồn truy cập được và liên kết đã kiểm tra.

## Khi thiếu thông tin hoặc quyền

Không tự clone, git init, tạo game, bật sync hoặc sửa source. Thiếu quyền/đường dẫn thì hỏi.

Nguồn quy trình: yêu cầu thiết lập workspace của người dùng ngày 2026-12-26. Đây là hướng dẫn vận hành, không phải kết quả kiểm thử Roblox.

[[91-AI/Conventions]] · [[91-AI/Workflows/Workflows Index]]
