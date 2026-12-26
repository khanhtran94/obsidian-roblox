---
type: workflow
status: active
created: "2026-12-26"
updated: "2026-12-26"
---

# Development Session

## Đầu vào

Ngữ cảnh đã nạp và nhiệm vụ được ủy quyền.

## Các bước

1. Làm Project Context Loading; xác định tiêu chí nghiệm thu và phạm vi quyền.
2. Kiểm tra trạng thái Git và đồng bộ trước thao tác có thể ghi. Không thay đổi source trong phạm vi thiết lập Vault này.
3. Thực hiện công việc được cho phép; ghi nguồn và những điều đã quan sát.
4. Kiểm tra phù hợp với thay đổi; ghi lệnh/bước, môi trường, kết quả thực tế; không đồng nhất lint với playtest.
5. Ghi decision/bug/playtest khi có dữ liệu thật; tách đề xuất AI khỏi quyết định.
6. Chạy End Session, bàn giao việc còn lại.

## Hoàn tất khi

Kết quả có thể kiểm tra, bằng chứng và bước tiếp theo.

## Khi thiếu thông tin hoặc quyền

Phạm vi mới hoặc sync có thể ghi đè: dừng phần phụ thuộc và hỏi người dùng.

Nguồn quy trình: yêu cầu thiết lập workspace của người dùng ngày 2026-12-26. Đây là hướng dẫn vận hành, không phải kết quả kiểm thử Roblox.

[[91-AI/Conventions]] · [[91-AI/Workflows/Workflows Index]]
