# Template Lịch học Tuần — Nhịp 5 Ngày Thẩm Thấu (4-Stage Spiral, Đa Lĩnh Vực)

> **Cách dùng:** Skill `weekly-study-plan` tạo `docs/lich-hoc-<pillar>-tuan-X.md` từ [`roadmap.md`](./roadmap.md).
> **Luật cứng:**
> - **Tối đa `1–2` khái niệm lõi / tuần** (khai báo trong khối ```` ```week-meta ```` — chỉ dành cho Local Orchestrator).
> - **Phân vai `Local Orchestrator ↔ Single-Session Instructor`:** Tuyệt đối không ghi `Pillar`, `Stage`, `Level` hay lộ trình tương lai vào bên trong khối `Lesson Scope (≤ 1.400 ký tự)` gửi NotebookLM. Dùng cấu trúc **Session Lesson Plan** (`Bối cảnh xuyên suốt`, `✅ Nền tảng Đã Học`, `🔍 Điểm Mới`, `✅ CHECKLIST HÔM NAY`, `⛔ Ngoài phạm vi`).
> - Kiểm tra bắt buộc: `python3 .agents/plugins/notebooklm-study/scripts/study_helper.py check-week docs/<file>.md --strict`.

---

## Khuôn mẫu Chuẩn (`week-meta` + 5 Ngày)

````markdown
# 📅 Lịch học [Trụ cột] — Tuần X: [1–2 Khái niệm lõi]

```week-meta
Stage: T2
Pillar: 01-tru-cot-1
Core Concepts: [Khái niệm lõi 1 không dấu phẩy]; [Khái niệm lõi 2 tối đa 2 mục]
Prerequisites: none
Gate Required: none
```

> **Ngưỡng vỡ trên hệ thống sống:** [Cách làm cũ đang vỡ ở đâu?]

---

## Ngày 1 — [Nguyên lý bất biến #1 (~70%)]

- **Tên NotebookLM gợi ý:** `W1D1: [Chủ đề ngắn gọn]`
- **File lưu sau khi `/export`:** `raw/w1d1-[slug].md`

### Lesson Scope (≤ 1.400 ký tự)
```text
Buổi học: Tuần X — Ngày 1 — [Chủ đề]
Bối cảnh xuyên suốt hôm nay: [1 ca thực tế / hệ thống duy nhất cho cả buổi]
✅ Nền tảng Đã Học (Dùng ngay, không giảng lại từ đầu): [khái niệm đã vững từ buổi trước]
🔍 Điểm Mới Cần Định Nghĩa Gốc: [khái niệm/công cụ nền mới]

✅ CHECKLIST HÔM NAY (Tối đa 5–6 nhịp vi mô tách riêng; mỗi mục = 1 nhịp /teach = 1 cơ chế duy nhất):
1. [1 cơ chế nhân quả gốc — đủ mọi biến thể trước khi đặt câu đố dự đoán]
2. [1 chuẩn hành nghề thực tế + tình huống biên + không thành phần/bước đệm rỗng]

⛔ Ngoài phạm vi (Cấm giảng & cấm đưa vào ví dụ mẫu/câu đố):
- [Chủ đề có trong tài liệu nguồn hoặc khái niệm lân cận thuộc buổi khác]
```

### Nguồn tài liệu (nạp vào NotebookLM — hỗ trợ URL, file trong `sources/`, Drive, Text)
- [Nguồn chính thống 1](https://example.com)

### Tiến độ
- [ ] Gọi `"Tạo bài ..."` → `/teach` → trả lời thử thách → `"kết bài"`.

---

## Ngày 2 — [Nguyên lý bất biến #2 & Trường hợp biên (~70%)]
*(Tương tự Ngày 1)*

---

## Ngày 3 — [Ánh xạ Công cụ / Thực hành (~30%)]
*(Tương tự Ngày 1)*

---

## Ngày 4 — [LAB] Break-and-Fix trên `labs/`
- **Mode:** 🛠️ BREAK-AND-FIX-LAB *(Không nạp lý thuyết mới trên NotebookLM)*
- **Kịch bản:** `labs/<slug>/`
- **Nhiệm vụ:** Tái hiện lỗi thật → đo trước khi sửa → sửa tận gốc → ghi bằng chứng sau khi sửa.

---

## Ngày 5 — [SYNTHESIS] Đánh đổi & Cầu nối nhân quả
- **Mode:** ⚖️ TRADE-OFF-SYNTHESIS *(Không nạp lý thuyết mới trên NotebookLM)*
- **Nhiệm vụ:** Rà soát `wiki/` tuần này, giải 1 bài toán đổi ràng buộc, viết `Causal Bridge` dẫn sang tuần/ngưỡng vỡ kế tiếp.
````
