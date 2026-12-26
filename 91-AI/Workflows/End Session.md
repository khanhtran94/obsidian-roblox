---
type: workflow
status: active
created: "2026-12-26"
updated: "2026-12-26"
---

# End Session

## Đầu vào

Kết quả phiên, file thay đổi và kiểm tra đã chạy.

## Các bước

1. Đối chiếu công việc thực với mục tiêu; liệt kê đã xong/chưa xong/chưa kiểm chứng.
2. Tạo Devlog thật từ template, có nguồn và kết quả kiểm tra.
3. Cập nhật Current State khi được phép: revision, dirty files, blockers, quyết định đang áp dụng, 1–3 bước kế tiếp.
4. Tìm trùng trước khi trích knowledge/lesson; thêm liên kết và index trong phạm vi được phép.
5. Kiểm tra link, YAML và secrets; không commit/push tự động.
6. Báo file đã tạo/sửa, kiểm tra và việc chưa lưu do thiếu quyền.

## Hoàn tất khi

Devlog và bàn giao đã lưu hoặc phần chưa lưu được báo rõ; không kết thúc với trạng thái thành công giả.

## Khi thiếu thông tin hoặc quyền

Không được sửa Current State thì báo đoạn cập nhật đề xuất, không ghi đè.

Nguồn quy trình: yêu cầu thiết lập workspace của người dùng ngày 2026-12-26. Đây là hướng dẫn vận hành, không phải kết quả kiểm thử Roblox.

[[91-AI/Conventions]] · [[91-AI/Workflows/Workflows Index]]
