---
type: policy
created: "2026-12-26"
updated: "2026-12-26"
status: active
tags: []
---

# Quy tắc cho AI trong Roblox Vault

## Phạm vi và an toàn

Áp dụng cho Vault này và tài liệu các project bên dưới. Tuân thủ yêu cầu hiện tại của người dùng. Dùng tiếng Việt và Markdown thuần. Chỉ thao tác trong Vault đã xác nhận; Obsidian MCP phải được đối chiếu với filesystem trước khi ghi. Không xem chỉ một tên note là đủ để xác minh Vault.

Không xóa, di chuyển, ghi đè file có sẵn, sửa .obsidian, cài plugin/MCP, thay quyền hoặc sửa source Roblox khi chưa được người dùng cho phép rõ ràng. Cho phép tạo thư mục và Markdown mới phục vụ yêu cầu. Không lưu secrets/API keys, giá trị môi trường nhạy cảm hoặc URL chứa token. Không tự commit, push, publish hay bật đồng bộ.

## Đầu phiên và lựa chọn project

Đọc [[91-AI/Workspace Context]], [[01-Dashboard/Home]], [[07-Resources/Integration Status]]. Xác định project bằng người dùng và [[05-Projects/Projects Index]]. Đọc Project, Current State, quyết định đã chấp thuận, devlog mới nhất, bug/playtest liên quan. Đối chiếu repository, branch, commit và trạng thái thực tế bằng thao tác đọc trước khi tin bản bàn giao. Không dùng source của project khác.

## Tìm và trích xuất kiến thức

Tìm bằng rg hoặc tìm kiếm Vault: tên, alias, từ đồng nghĩa, symbol, tags, nguồn. Đọc note khớp trước khi tạo; so sánh phạm vi và điều kiện áp dụng. Dùng [[91-AI/Workflows/Knowledge Extraction]]. Chỉ tóm tắt cơ chế và hợp đồng từ source được phép đọc; ghi đường dẫn, symbol, revision và ngày. Không sao chép toàn bộ code. Đoạn trích nếu cần phải ngắn, có nguồn và không chứa bí mật.

## Độ chính xác

Tuân thủ [[91-AI/Conventions]]. Phân biệt đọc-source với chạy thử, giả thuyết với kết quả, đề xuất AI với quyết định người dùng. Không bịa API, benchmark, kết quả test hoặc bằng chứng. Tra cứu tài liệu Roblox hiện hành khi đưa ra khẳng định API; nguồn chưa truy cập được phải đánh dấu. Không đổi verification thành da-kiem-thu nếu chưa có test thật. Ghi giới hạn và điều kiện tái hiện.

## Cập nhật và chống trùng

Ưu tiên sửa note chính khi được phép; đọc lại trước khi ghi và giữ nội dung người dùng. Khi chưa có quyền sửa, trình bày đề nghị cập nhật thay vì ghi đè hoặc tạo note trùng. Chỉ tạo note mới khi có phạm vi khác biệt; liên kết hai chiều nếu được phép. Cập nhật index trong phạm vi được ủy quyền, kiểm tra liên kết sau thay đổi. Không tự hợp nhất/xóa note.

## Ý tưởng, project và quyết định

Ý tưởng mới ở Ideas; đánh giá qua Idea Review. Chỉ chuyển thành project khi người dùng chọn. Project có ID, đường dẫn source, MVP và tiêu chí hoàn tất riêng. Không tự mở rộng scope. Chỉ coi quyết định được chấp thuận khi có phát biểu xác nhận và ngày/nguồn tương ứng; AI chỉ đề xuất. Current State phải phản ánh thực tế: đã làm, kiểm chứng, chưa làm, blockers và bước kế tiếp cụ thể.

## Kết thúc và bài học

Dùng [[91-AI/Workflows/End Session]]. Lưu devlog, kết quả kiểm tra, decision/playtest/bug khi có dữ liệu; không tạo dữ liệu mẫu giả làm thật. Trích bài học có nguồn vào Lessons Learned sau kiểm tra trùng. Nếu chưa được phép cập nhật file hiện hữu, báo phần bàn giao cần người dùng chấp thuận, không tự ghi đè. Không tuyên bố đã lưu nếu chỉ mới đề xuất.

## Kiểm tra hoàn tất

Kiểm tra cấu trúc, frontmatter, Wikilinks, placeholder còn thiếu, provenance và nội dung nhạy cảm. Báo chính xác file tạo/sửa, phép kiểm thực hiện, kết quả và phần chưa xác minh. Không coi truy cập MCP thành công là bằng chứng toàn bộ pipeline sync hoạt động.
