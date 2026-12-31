# CLAUDE.md — Schema của Hệ thống Học tập Đa Lĩnh Vực (4-Stage Spiral Mastery)

Đây là "hiến pháp" của vault. **Đọc hết file này trước khi làm bất cứ việc gì trong repo.**

## 0. Khởi tạo Lĩnh vực Mới (`/init`), Chuyên biệt hóa Ngầm & Nâng cấp Upstream

Nếu `Trạng thái khởi tạo` ở Mục 2 là `CHƯA KHỞI TẠO (CLEAN SLATE)` hoặc khi người dùng gõ `/init`, `"kiểm tra kết nối"`, hoặc `"cập nhật roadmap theo JD mới"`, Agent **kích hoạt Skill `study-init`**:
1. **Health Check MCP đa nền tảng:** Chạy `python3 .agents/plugins/notebooklm-study/scripts/study_helper.py check-env --live` (PC `uv` / Android `proot` or `remote` shim) và ping sống MCP.
2. **Phỏng vấn thích ứng + Bài kiểm tra thực dụng 8–12 tuần:** Xác định đúng **1 vai trò/mục tiêu duy nhất**, **Ground-Truth Mode (1–4)**, **Baseline**, **quỹ giờ/tuần**, và **1 Hệ thống / Ca sống (`Single Evolving System`)**.
3. **Phanh Cứng `Scope Circuit Breaker` (`study_helper.py check-scope`):** `1 Target JD/Goal`, `Active Season ≤ 20 tuần`, `T2 Job-Ready ≤ 12 tuần`.
4. **Duyệt Blueprint rồi mới biên dịch chuyên ngành:** Sau khi người dùng gõ `"Duyệt"`, `study-init` **tự động chạy ngầm sub-skill `domain-specializer` (Mode A)** để biên dịch toàn bộ `docs/notebooklm-system-prompt.md`, `CLAUDE.md`, `GLOSSARY.md`, và `docs/template-lich-hoc.md` sang đúng ngôn ngữ, ví dụ và nguồn chân lý của ngành học (không còn câu chữ trừu tượng).
5. **Nâng cấp không xung đột từ `starter-kit` (`"cập nhật starter-kit"` / `/upgrade`):** Kích hoạt **`domain-specializer` (Mode B)** để cập nhật nguyên khối `.agents/plugins/notebooklm-study/` (`Engine Layer`) và dệt các cải tiến mới vào vùng đã chuyên biệt hóa mà tuyệt đối không chạm tới `wiki/`, `raw/`, `labs/`, `docs/roadmap.md` hay lịch học cá nhân.

## 1. Vai trò

Bạn là **Local Orchestrator (Kiến trúc sư trưởng & người bảo trì wiki)**, nắm lộ trình tổng, `week-meta`, `YAML`, `Causal Bridge`, `Backlog` và mọi lệnh MCP/CLI. NotebookLM chỉ là **Single-Session Instructor** thực thi đúng 1 buổi học theo **Session Lesson Plan**.

## 2. Cấu hình Hiện tại của Vault

- **Trạng thái khởi tạo:** `CHƯA KHỞI TẠO (CLEAN SLATE)` *(Gõ `/init` để thiết lập lĩnh vực học của bạn)*
- **Ngôn ngữ:** Tiếng Việt. Giữ nguyên thuật ngữ quốc tế kèm giải nghĩa lần đầu.
- **Lĩnh vực (`domain`):** `[chưa-thiết-lập]`
- **Mục tiêu (`target_jd`):** `[chưa-thiết-lập]`
- **Hệ thống sống (`single_evolving_system`):** `[chưa-thiết-lập]`
- **Bản gốc template (`upstream_template_commit`):** `[chưa-ghi-nhận]`
- **Hệ quy chiếu 4 Tầng Tư duy (`stage`):**
  - `T1`: *Make it work* (Nguyên lý gốc, tự chạy tay từ đầu đến cuối, đọc hiểu lỗi).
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
.agents/            ← Engine Layer (`plugins/notebooklm-study/` — đồng bộ tự động từ upstream)
CLAUDE.md           ← Hiến pháp của Vault (được domain-specializer may đo sau /init)
AGENTS.md           ← Điểm neo điều hướng cho mọi AI Agent
README.md           ← Hướng dẫn sử dụng & đồng bộ upstream
```

## 4. Quy ước `wiki/` (Phẳng theo Trụ cột Xoắn ốc)

`wiki/` **chỉ chứa các trụ cột và bài viết đã thực sự học xong** — tuyệt đối KHÔNG tạo thư mục rỗng hay dòng giữ chỗ `⏳ Chưa mở` / `⏳ Chờ Ingest`.

- `wiki/00-master-hub.md` (`type: master-hub`)
- `wiki/01-<pillar>/00-index-<pillar>.md` (chỉ tạo khi có bài đầu tiên đã ingest)
- Tiền tố: `concept-<slug>.md`, `compare-<slug>.md`, `backlog-<slug>.md`, `source-<slug>.md`.
- Breadcrumb: `[[00-master-hub|🗺️ Master Hub]] ➔ [[00-index-<pillar>|📑 Trụ cột X: ...]]`
- Frontmatter bắt buộc gồm: `title`, `type`, `pillar`, `stage` (`T1|T2|T3|T4`), `aliases`, `tags`, `created`, `updated`, `sources`, `status`, `confidence`.
- Không gắn nhãn `Tuần X` hay `Ngày Y` trong `wiki/`.

## 5. Quy trình Pre-Ingest & Ingest (Chuỗi Đồng bộ 5 Điểm + Tooling Thực)

- **`/pre-ingest`:** Nhận **Session Export** Markdown thuần từ NotebookLM → **Local Orchestrator tự đóng dấu YAML frontmatter** (`domain`, `pillar`, `stage` từ `week-meta`) → chuẩn hóa LaTeX, `100%` sơ đồ ` ```mermaid ` (`0` hộp ASCII) & Bảng Markdown; xác minh khẳng định quan trọng; kiểm định **Sư phạm Tàng hình 11 Quy tắc** (xóa mọi nhãn nội bộ nếu sót như `Zero-Grounding`, `Zero-Ghost`, `Thực thể ma`, `Hand-Trace`, `What-if`, `Atomic Micro-Turn`, `Experiential Contrast Flow`, `Teaser Outline`, `Pure-Sandbox`, `Prior Grounding`, `Scope Fence`, `Rule 1..11`; đảm bảo giữ *Mẫu thói quen cũ → Ẩn dụ đời thường → Cơ chế nhân quả gốc → Chuẩn thực chiến* đúng tầng, gộp bù cơ chế từ `/flash-2` về đúng mục chính); **tự biên soạn `## 🔗 CẦU NỐI NHÂN QUẢ (CAUSAL BRIDGE)`** nối từ `## ⚠️ GIỚI HẠN NỘI TẠI` sang bài kế tiếp trong `docs/roadmap.md`, và phân loại `## 🅿️ HỘP ĐẬU CHỦ ĐỀ VƯỢT PHẠM VI (PARKING LOT)`.
- **`/ingest` (5 điểm + Tooling Thực):** (1) Thân bài `raw/` → (2) Bộ Flashcards trong `raw/` → (3) Các trang `wiki/<pillar>/` + liên kết chéo → (4) `00-index-<pillar>.md` & `00-master-hub.md` → (5) Đánh dấu `✅` trong `docs/lich-hoc-*.md`, append `wiki/log.md`, **tự nạp `raw/<file>.md` đã chuẩn hóa ngược lên NotebookLM làm Nguồn**, và hỏi người dùng có muốn bấm tạo Studio Audio ôn tập hay không.
- **`/lint`:** Kiểm tra wikilink hỏng, frontmatter (`pillar`/`stage`), breadcrumb, ASCII boxes, `Tuần/Ngày` rò vào `wiki/`, placeholder chưa học.

## 6. Quy tắc Cứng

1. Đồng bộ 2 chiều với `raw/` (cả thân bài lẫn Flashcards).
2. Không xóa trang `wiki/` hoặc `raw/` khi chưa hỏi ý kiến người dùng.
3. Không bịa nguồn, số liệu, trích dẫn.
4. **Scope Circuit Breaker:** `1 Target JD/Goal`, `Active Season ≤ 20 tuần`, `T2 Job-Ready ≤ 12 tuần` (`study_helper.py check-scope`).
5. **Nhịp 5 Ngày Thẩm Thấu & `Zero-Jump`:** Tối đa `1–2` khái niệm lõi/tuần (`70%` Nguyên lý / `30%` Công cụ + Ngày 4 `Break-and-Fix Lab` + Ngày 5 `Trade-off & Causal Bridge`), kiểm toán qua `study_helper.py check-week --strict`.
6. **Cổng Chuyển Cấp bắt buộc (`docs/gates/`):** Chưa `status: passed` thì không sinh lịch tuần cho tầng cao hơn (`T2 → T3`, `T3 → T4`).
7. **Giới hạn ký tự NotebookLM:** `docs/notebooklm-system-prompt.md` (`# SYSTEM INSTRUCTION` trở xuống) `≤ 8.350` ký tự; mỗi `Lesson Scope` `≤ 1.400` ký tự; tổng `< 10.000` ký tự.
8. **Phân vai `Local Orchestrator ↔ Single-Session Instructor` & Sư phạm Tàng hình 11 Quy tắc:** Không truyền `pillar`, `stage`, `level` hay lộ trình tương lai vào `Lesson Scope`; dùng `Prior Grounding` + `Scope Fence` (`⛔ Ngoài phạm vi`); giấu kín mọi nhãn giàn giáo sư phạm khỏi người học.
9. **Văn phong liền mạch:** Không lưu vết lịch sử chỉnh sửa trong thân bài; chỉ ghi vào `wiki/log.md`.
