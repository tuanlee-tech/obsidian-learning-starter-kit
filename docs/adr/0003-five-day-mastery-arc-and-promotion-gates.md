# Nhịp 5 Ngày Thẩm Thấu, Sư phạm 4 bước Nỗi đau trước và Cổng Chuyển Cấp

Để tránh học vẹt và quá tải nhận thức, mỗi tuần học mới được giới hạn tối đa **1–2 khái niệm lõi** theo nhịp 5 ngày: Ngày 1–2 học **Invariant Principle** (~70%) trên NotebookLM, Ngày 3 ánh xạ **Tooling** (~30%) trên hệ thống sống, Ngày 4 thực hành **Break-and-Fix Lab** trong `labs/`, và Ngày 5 tổng hợp **Trade-off & Causal Bridge**. Mỗi mục `/teach` đi đúng trình tự *Nỗi đau/Triệu chứng → Ẩn dụ → Chạy tay Hand-Trace → Thuật ngữ & Đánh đổi* kèm câu hỏi **What-if Mutation**, và mọi chuyển tầng (`T2→T3`, `T3→T4`) bị khóa bởi hồ sơ `docs/gates/` đạt `status: passed`.

## Considered Options

- **Dạy 5 buổi lý thuyết mới mỗi tuần trên NotebookLM:** Bị loại vì gây bội thực khái niệm và thiếu bài tập tự sửa lỗi thực tế.
- **Hỏi kiểm tra lại định nghĩa cuối mỗi mục:** Bị loại vì chỉ rèn trí nhớ ngắn hạn thay vì khả năng tự suy diễn khi đổi điều kiện.

## Consequences

- `study_helper.py` kiểm toán tự động `day_mode`, `<= 2` khái niệm lõi, lỗi nhảy tầng `Zero-Jump`, và trạng thái `docs/gates/`.
- Các file lịch học cũ không có header `week-meta` vẫn chạy tương thích ngược nếu không bật `--strict`.
