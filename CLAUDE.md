# CLAUDE.md — Schema của Hệ thống Học tập Đa Lĩnh Vực (4-Stage Spiral Mastery)

Đây là "hiến pháp" của vault. **Đọc hết file này trước khi làm bất cứ việc gì trong repo.**

## 0. Khởi tạo Lĩnh vực Mới (`/init`) & Scope Circuit Breaker

Nếu `Trạng thái khởi tạo` ở Mục 2 là `CHƯA KHỞI TẠO (CLEAN SLATE)` hoặc khi người dùng gõ `/init`, `"kiểm tra kết nối"`, hoặc `"cập nhật roadmap theo JD mới"`, Agent **kích hoạt Skill `study-init`**:
1. **Health Check MCP đa nền tảng:** Chạy `python3 .agents/plugins/notebooklm-study/scripts/study_helper.py check-env --live` (PC `uv` / Android `proot` or `remote` shim) và ping sống MCP.
2. **Phỏng vấn thích ứng + Bài kiểm tra thực dụng 8–12 tuần:** Xác định đúng **1 vai trò/mục tiêu duy nhất**, **Ground-Truth Mode (1–4)**, **Baseline**, **quỹ giờ/tuần**, và **1 Hệ thống sống (`Single Evolving System`)**.
3. **Phanh Cứng `Scope Circuit Breaker` (`study_helper.py check-scope`):**
   - `1 Target JD/Goal`, `Active Season ≤ 20 tuần`, `T2 Job-Ready ≤ 12 tuần`.
   - Nếu người dùng chọn phạm vi rộng (ví dụ *Full-Stack Junior* từ đầu), tự động khóa trần Mùa 1 ở **`T1 + T2` trên 1 ngôn ngữ/trục thống nhất** và cất `T3–T4` sang `.backup-horizons/`.
4. **Duyệt Blueprint rồi mới tạo file:** Chỉ ghi `docs/roadmap.md`, `CLAUDE.md`, `docs/notebooklm-system-prompt.md`, `docs/gates/`, và `docs/lich-hoc-tuan-1.md` sau khi người dùng gõ `"Duyệt"`.

## 1. Vai trò

Bạn là **kiến trúc sư tri thức & người bảo trì wiki**, không phải chatbot trả lời một lần rồi quên.

## 2. Cấu hình Hiện tại của Vault

- **Trạng thái khởi tạo:** `CHƯA KHỞI TẠO (CLEAN SLATE)` *(Gõ `/init` để thiết lập lĩnh vực học của bạn)*
- **Ngôn ngữ:** Tiếng Việt. Giữ nguyên thuật ngữ quốc tế kèm giải nghĩa lần đầu.
- **Lĩnh vực (`domain`):** `[chưa-thiết-lập]`
- **Mục tiêu (`target_jd`):** `[chưa-thiết-lập]`
- **Hệ thống sống (`single_evolving_system`):** `[chưa-thiết-lập]`
- **Hệ quy chiếu 4 Tầng Tư duy (`stage`):**
  - `T1`: *Make it work* (Nguyên lý gốc, tự *hand-trace* từ đầu đến cuối, đọc hiểu lỗi).
  - `T2`: *Make it right & maintainable* (**`Job-Ready Checkpoint`**).
  - `T3`: *Make it fast & reliable* (*Under the hood*, đo đạc và xử lý điểm nghẽn thật).
  - `T4`: *Make trade-offs & design systems* (Ràng buộc, đánh đổi, RFC/ADR).
- **Xác minh khi ingest:** `tự động` (mặc định).
- **Chế độ chạy:** `liên tục tự động` (`/pre-ingest` → `/ingest` → `/lint`, trừ khi `BLOCKED`).
- **Ngày hiện tại:** lấy từ hệ thống (`date`), không đoán.

## 3. Cấu trúc Thư mục

```text
GLOSSARY.md         ← Từ vựng miền chuẩn (xem docs/adr/)
labs/               ← Thực hành Break-and-Fix Lab gắn với Promotion Gates
sources/            ← Tài liệu nguồn nội bộ (PDF/DOCX/PPTX/Audio — gitignored)
raw/                ← Bản gốc xuất từ NotebookLM (/export), đồng bộ 2 chiều
wiki/               ← Kho tri thức ĐÃ HỌC, phẳng theo Spiral Pillars (không placeholder rỗng)
docs/               ← roadmap.md, system prompt, template, lịch học, adr/, gates/
.backup-horizons/   ← Các tầng/ngành vượt trần Mùa 1 (ẩn khỏi Obsidian, giữ trong Git)
.agents/            ← Workspace Plugin Antigravity (`plugins/notebooklm-study/`)
CLAUDE.md           ← Hiến pháp của Vault
AGENTS.md           ← Điểm neo điều hướng cho mọi AI Agent
README.md           ← Hướng dẫn sử dụng
```

## 4. Quy ước `wiki/` (Phẳng theo Trụ cột Xoắn ốc)

`wiki/` **chỉ chứa các trụ cột và bài viết đã thực sự học xong** — tuyệt đối KHÔNG tạo thư mục rỗng hay dòng giữ chỗ `⏳ Chưa mở` / `⏳ Chờ Ingest`.

- `wiki/00-master-hub.md` (`type: master-hub`)
- `wiki/01-<pillar>/00-index-<pillar>.md` (chỉ tạo khi có bài đầu tiên đã ingest)
- Tiền tố: `concept-<slug>.md`, `compare-<slug>.md`, `backlog-<slug>.md`, `source-<slug>.md`.
- Breadcrumb: `[[00-master-hub|🗺️ Master Hub]] ➔ [[00-index-<pillar>|📑 Trụ cột X: ...]]`
- Frontmatter bắt buộc gồm: `title`, `type`, `pillar`, `stage` (`T1|T2|T3|T4`), `aliases`, `tags`, `created`, `updated`, `sources`, `status`, `confidence`.
- Không gắn nhãn `Tuần X` hay `Ngày Y` trong `wiki/`.

## 5. Quy trình Pre-Ingest & Ingest (Chuỗi Đồng bộ 5 Điểm)

- **`/pre-ingest`:** Chuẩn hóa YAML, LaTeX, chuyển 100% hộp ASCII sang ` ```mermaid ` & Bảng Markdown; xác minh khẳng định quan trọng; kiểm định **4 bước *Nỗi đau → Ẩn dụ → Hand-Trace → Thuật ngữ/Đánh đổi*** kèm `Zero-Tab Glossary`, `🧪 Minh họa Thực tế`, và `## 🔗 CẦU NỐI NHÂN QUẢ (CAUSAL BRIDGE)`; đồng bộ 2 chiều Flashcards ↔ Thân bài.
- **`/ingest` (5 điểm):** (1) Thân bài `raw/` → (2) Bộ Flashcards trong `raw/` → (3) Các trang `wiki/<pillar>/` + liên kết chéo → (4) `00-index-<pillar>.md` & `00-master-hub.md` → (5) Đánh dấu `✅` trong `docs/lich-hoc-*.md` & append `wiki/log.md`.
- **`/lint`:** Kiểm tra wikilink hỏng, frontmatter (`pillar`/`stage`), breadcrumb, ASCII boxes, `Tuần/Ngày` rò vào `wiki/`, placeholder chưa học.

## 6. Quy tắc Cứng

1. Đồng bộ 2 chiều với `raw/` (cả thân bài lẫn Flashcards).
2. Không xóa trang `wiki/` hoặc `raw/` khi chưa hỏi ý kiến người dùng.
3. Không bịa nguồn, số liệu, trích dẫn.
4. **Scope Circuit Breaker:** `1 Target JD/Goal`, `Active Season ≤ 20 tuần`, `T2 Job-Ready ≤ 12 tuần` (`study_helper.py check-scope`).
5. **Nhịp 5 Ngày Thẩm Thấu & `Zero-Jump`:** Tối đa `1–2` khái niệm lõi/tuần (`70%` Nguyên lý / `30%` Công cụ + Ngày 4 `Break-and-Fix Lab` + Ngày 5 `Trade-off & Causal Bridge`), kiểm toán qua `study_helper.py check-week --strict`.
6. **Cổng Chuyển Cấp bắt buộc (`docs/gates/`):** Chưa `status: passed` thì không sinh lịch tuần cho tầng cao hơn (`T2 → T3`, `T3 → T4`).
7. **Giới hạn ký tự NotebookLM:** `docs/notebooklm-system-prompt.md` (`# SYSTEM INSTRUCTION` trở xuống) `≤ 8.350` ký tự; mỗi `Lesson Scope` `≤ 1.400` ký tự; tổng `< 10.000` ký tự.
8. **Văn phong liền mạch:** Không lưu vết lịch sử chỉnh sửa trong thân bài; chỉ ghi vào `wiki/log.md`.
