# Template Lịch học Tuần — Nhịp 5 Ngày Thẩm Thấu (4-Stage Spiral, Đa Lĩnh Vực)

> **Cách dùng:** Skill `weekly-study-plan` tạo `docs/lich-hoc-<pillar>-tuan-X.md` từ [`roadmap.md`](./roadmap.md).
> **Luật cứng:**
> - **Tối đa `1–2` khái niệm lõi / tuần** (khai báo trong khối ```` ```week-meta ````).
> - **Tỉ lệ `70%` Nguyên lý bất biến / `30%` Công cụ** trên hệ thống/ca sống duy nhất.
> - Mỗi ngày `notebooklm` có khối `Lesson Scope ≤ 1.400 ký tự` (ghép cùng `docs/notebooklm-system-prompt.md ≤ 8.350 ký tự` luôn `< 10.000`).
> - Kiểm tra bắt buộc: `python3 .agents/plugins/notebooklm-study/scripts/study_helper.py check-week docs/<file>.md --strict`.

---

## Khuôn mẫu Chuẩn (`week-meta` + 5 Ngày)

````markdown
# 📅 Lịch học [Trụ cột] — Tuần X: [1–2 Khái niệm lõi]

```week-meta
Stage: T2
Pillar: 01-tru-cot-1
Core Concepts:
  1. [Khái niệm lõi 1]
  2. [Khái niệm lõi 2]
Prerequisites: [[slug-bai-da-hoc]]
Gate Required: none
```

> **Ngưỡng vỡ trên hệ thống sống:** [Cách làm cũ đang vỡ ở đâu?]

---

## Ngày 1 — [Nguyên lý bất biến #1 (~70%)]

### Lesson Scope (≤ 1.400 ký tự)
```text
Buổi học: Tuần X — Ngày 1 — [Chủ đề]
Pillar: [01-tru-cot-1] | Stage: [T2] | Mode: 70% Invariant Principle
Nền tảng học viên: [Trạng thái hiện tại]

✅ CHECKLIST HÔM NAY:
1. [Nỗi đau → Ẩn dụ → Hand-Trace cơ chế gốc]
2. [Biến thể cần suy diễn qua What-if Mutation]

🎒 DEEP-DIVE BACKLOG MẶC ĐỊNH:
- [Chủ đề vượt trần tầng hiện tại] → Đích: [T3 / T4 — Trụ cột]
```

### Nguồn tài liệu (nạp vào NotebookLM — hỗ trợ URL, file trong `sources/`, Drive, Text)
- [Nguồn chính thống 1](https://example.com)

### Tiến độ
- [ ] Gọi `"Tạo bài ..."` → `/teach` → trả lời `What-if Mutation` → `"kết bài"`.

---

## Ngày 2 — [Nguyên lý bất biến #2 & Trường hợp biên (~70%)]
*(Tương tự Ngày 1)*

---

## Ngày 3 — [Ánh xạ Công cụ / Thực hành (~30%)]
*(Tương tự Ngày 1, `Mode: 30% Tooling Mapping`)*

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
