# 🧠 Universal Obsidian + NotebookLM Learning Starter-Kit (4-Stage Spiral)

> **Hệ thống Quản trị Tri thức & Học tập Chủ động Đa Lĩnh Vực (Kinh tế, Y Dược, Luật, Thiết kế, Ngoại ngữ, Kỹ thuật/IT...)**
> Thiết kế theo **4 Cơ chế Cốt lõi** để người học đi từ nền tảng lên chuyên gia thật sự — không bị ngợp ở đầu, không học vẹt buzzword ở cuối:
> 1. **Hệ thống sống duy nhất (`Single Evolving System`):** Lớn dần qua 4 ngưỡng vỡ — *chưa vỡ thì chưa dạy kiến trúc phức tạp*.
> 2. **4 Tầng tư duy (`T1 → T4`):** *Make it work* → *Make it right (`Job-Ready`)* → *Make it fast & reliable (`Under the hood`)* → *Make trade-offs & design systems*.
> 3. **Chương trình xoắn ốc (`Spiral Pillars`):** `wiki/` phẳng theo trụ cột, **chỉ hiển thị kiến thức đã thực sự học xong**.
> 4. **4 Luật khóa cứng + Phanh Cứng `Scope Circuit Breaker`:** `70/30` Nguyên lý/Công cụ, Nhịp 5 Ngày (`≤ 1–2` khái niệm lõi/tuần, Ngày 4 `Break-and-Fix Lab`), *Nỗi đau → Ẩn dụ → Hand-Trace → Thuật ngữ/Đánh đổi* + `What-if Mutation` + `Causal Bridge`, và Cổng Chuyển Cấp bắt buộc (`docs/gates/`).

---

## 🛡️ Phanh Cứng Chống Ngợp (`Scope Circuit Breaker`)

Khi chạy `/init`, Agent bắt buộc chạy `study_helper.py check-scope` để giữ `Rộng × Sâu` luôn thực tế:
- **1 Target JD / Goal duy nhất** mỗi mùa Active.
- **Trần thời lượng `≤ 20 tuần`** theo quỹ giờ/tuần thực tế của bạn (nếu chọn vai trò rộng như *Full-Stack Junior*, Mùa 1 tự động khóa trần ở **`T1 + T2`** trên 1 ngôn ngữ xuyên suốt và cất `T3–T4` sang `.backup-horizons/` ẩn).
- **Mốc `T2 Job-Ready ≤ 12 tuần`** để sớm đạt năng lực thực chiến.

---

## 🚀 Cài đặt & Khởi chạy (Windows / macOS / Linux / Android)

1. **PC:** Cài `uv` (`curl -LsSf https://astral.sh/uv/install.sh | sh` trên macOS/Linux hoặc `irm https://astral.sh/uv/install.ps1 | iex` trên Windows), rồi đăng nhập:
   ```bash
   uvx --from "notebooklm-mcp-cli>=0.16.5" nlm login
   ```
2. **Android (Antigravity for Android):** Nhắn `/notebooklm-connect` để tự thiết lập `proot-distro` Debian hoặc `remote` MCP + nhập cookie an toàn.
3. **Mở thư mục trong Obsidian & Antigravity**, sau đó gõ **`/init`** để bắt đầu!

---

## ⚡ Nhịp 5 Ngày Thẩm Thấu Hàng Tuần

| Ngày | Chế độ (`day_mode`) | Mục tiêu |
|---|---|---|
| **Ngày 1–2** | `notebooklm` (`~70%` Nguyên lý) | Mổ xẻ tối đa `1–2` khái niệm lõi theo trình tự *Nỗi đau → Ẩn dụ → Hand-Trace → Thuật ngữ* + `What-if Mutation`. |
| **Ngày 3** | `notebooklm` (`~30%` Công cụ) | Ánh xạ đúng nguyên lý Ngày 1–2 vào công cụ/API trên hệ thống sống. |
| **Ngày 4** | `lab` (`Break-and-Fix Lab`) | Tự tái hiện lỗi thật trong `labs/`, đo trước/sau, sửa tận gốc (không nạp lý thuyết mới). |
| **Ngày 5** | `synthesis` (`Trade-off & Bridge`) | Chốt `wiki/`, trả lời bài toán đổi ràng buộc và mở `Causal Bridge` sang tuần sau. |

---

## 📂 Cấu trúc Thư mục

```text
├── GLOSSARY.md                      ← Từ vựng miền chuẩn
├── docs/
│   ├── adr/                         ← 3 quyết định kiến trúc cốt lõi
│   ├── gates/                       ← Cổng sát hạch chuyển cấp (template-gate.md)
│   ├── roadmap.md                   ← Bản đồ Mùa 1 (tạo tự động sau /init)
│   ├── notebooklm-system-prompt.md  ← System Prompt 4 bước + What-if (≤ 8.350 ký tự)
│   └── template-lich-hoc.md         ← Khuôn mẫu Nhịp 5 Ngày Thẩm Thấu
├── labs/                            ← Thực hành Break-and-Fix Lab
├── sources/                         ← Tài liệu PDF/DOCX/Audio nội bộ (gitignored)
├── raw/                             ← File xuất /export (đồng bộ 2 chiều)
├── wiki/                            ← Tri thức ĐÃ HỌC, phẳng theo Spiral Pillars
└── .agents/plugins/notebooklm-study/ ← MCP config, scripts & 5 Skills
```

## 🧩 Lệnh Kiểm toán Nhanh (`study_helper.py`)

```bash
python3 .agents/plugins/notebooklm-study/scripts/study_helper.py check-env --live
python3 .agents/plugins/notebooklm-study/scripts/study_helper.py check-prompt
python3 .agents/plugins/notebooklm-study/scripts/study_helper.py check-scope --hours 180 --weekly-hours 12 --employable-weeks 10 --is-fullstack-entry --max-stage T2
python3 .agents/plugins/notebooklm-study/scripts/study_helper.py check-week docs/lich-hoc-tuan-1.md --strict
python3 .agents/plugins/notebooklm-study/scripts/study_helper.py check-gate T2
```
