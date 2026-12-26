---
type: guide
status: active
created: "2026-12-26"
updated: "2026-12-26"
---

# Hướng dẫn template

Sao chép nội dung vào file Markdown mới, đặt tên có nghĩa, điền ngày ISO, project và nguồn; thay các đoạn trong dấu < >. Các trường rỗng là có chủ ý. Không tự điền kết quả test hoặc quyết định chưa có.

Không dùng cú pháp Templater để bộ mẫu hoạt động bằng sao chép thủ công. Core Templates và Templater đã có trong cấu hình đọc được; chưa đặt thư mục template, không sửa .obsidian. Nếu muốn chọn 90-Templates làm thư mục Templates trong Obsidian, cần xác nhận riêng.

- [[90-Templates/Knowledge Template]]
- [[90-Templates/Reusable System Template]]
- [[90-Templates/Game Idea Template]]
- [[90-Templates/Project Template]]
- [[90-Templates/Current State Template]]
- [[90-Templates/Devlog Template]]
- [[90-Templates/Decision Template]]
- [[90-Templates/Playtest Template]]
- [[90-Templates/Bug Template]]
- [[90-Templates/Postmortem Template]]

## Nơi lưu

Knowledge → 02-Knowledge; Reusable System → 03-Reusable Systems; Game Idea → 04-Ideas. Project và Current State → thư mục project. Devlog, Decision, Playtest, Bug, Postmortem → thư mục con tương ứng của project, tạo khi có dữ liệu thật.

Bài học dùng Knowledge Template với type: lesson, đặt trong 06-Lessons Learned, dẫn nguồn postmortem hoặc bằng chứng gốc. Không cần template thứ 11.

## Trước khi lưu

Kiểm tra YAML hợp lệ; nguồn đọc được; không còn placeholder trong nội dung thực; đường dẫn Wikilink tồn tại. Để sources: [] và verification: chua-kiem-chung nếu thiếu nguồn. Không dùng ngày tạo làm ngày kiểm chứng mặc định.

[[91-AI/Conventions]] · [[90-Templates/Templates Index]]
