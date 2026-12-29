---
title: "Promotion Gate TX — [Tên Cổng Chuyển Cấp]"
stage: T2
target_transition: "T2 -> T3"
system: "[Tên Single Evolving System]"
status: pending
updated: YYYY-MM-DD
---

# 🚪 Promotion Gate `TX`: [Tên Cổng Chuyển Cấp]

> **Điều kiện mở khóa tầng tiếp theo:** Hoàn thành đủ các bài sát hạch bên dưới kèm bằng chứng thật, đổi `status: passed` và kiểm tra bằng:
> `python3 .agents/plugins/notebooklm-study/scripts/study_helper.py check-gate docs/gates/<ten-file>.md`

## 1. Hand-Trace từ gốc
- [ ] Tự tính toán / vẽ lại luồng cơ chế cốt lõi trên giấy từ nguyên lý gốc.

## 2. Break-and-Fix Lab (`labs/`)
- [ ] **Tái hiện lỗi:** [Mô tả lỗi thật của tầng đang học]
- [ ] **Đo Trước khi sửa:** [Số liệu / triệu chứng / test đỏ]
- [ ] **Sửa & Đo Sau khi sửa:** [Kết quả đối chiếu chứng minh đã sửa tận gốc]

## 3. Trade-off / Incident Lab *(Bắt buộc cho `T3 → T4`)*
- [ ] Chọn giữa 2 phương án kiến trúc / giải pháp dưới một ràng buộc cụ thể, chỉ rõ **điểm chết** của từng phương án và lý do đánh đổi.
