---
type: workflow
status: active
created: "2026-12-26"
updated: "2026-12-26"
---

# Project Context Loading

## Đầu vào

Project được người dùng chỉ định.

## Các bước

1. Đọc AGENTS, Workspace Context và Integration Status; xác minh đúng Vault.
2. Tìm project trong Projects Index, đọc Project và Current State.
3. Đọc decision đã chấp thuận, devlog gần nhất và bug/playtest liên quan tới nhiệm vụ.
4. Đối chiếu source root, Git branch/commit/dirty files và Studio/place; không coi bàn giao cũ là hiện trạng.
5. Tìm knowledge/reusable systems theo nhiệm vụ; chỉ tải tài liệu liên quan.
6. Tóm tắt mục tiêu, ràng buộc, dữ kiện, điều chưa chắc và bước tiếp theo.

## Hoàn tất khi

Ngữ cảnh đủ để làm việc; các chênh lệch giữa note và thực tế được nêu rõ.

## Khi thiếu thông tin hoặc quyền

Không xác định được project thì hỏi; không tự chọn theo thời gian sửa file.

Nguồn quy trình: yêu cầu thiết lập workspace của người dùng ngày 2026-12-26. Đây là hướng dẫn vận hành, không phải kết quả kiểm thử Roblox.

[[91-AI/Conventions]] · [[91-AI/Workflows/Workflows Index]]
