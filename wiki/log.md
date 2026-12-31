# 📜 Nhật ký Hoạt động Wiki (Activity Log)

> File này ghi lại toàn bộ lịch sử khởi tạo (`/init`), nhập bài học (`/ingest`) và kiểm tra định kỳ (`/lint`) của AI Agent.
> *(Chỉ ghi nối tiếp — mới nhất ở dưới cùng).*

---

## [2026-12-31] architecture-upgrade | starter-kit | Phân vai Orchestrator ↔ Giảng viên, Sư phạm Tàng hình 11 Quy tắc & `domain-specializer` / `sync-upstream`
- Tạo mới: `docs/adr/0004-orchestrator-instructor-split-invisible-pedagogy-and-domain-specializer.md`, `.agents/plugins/notebooklm-study/skills/domain-specializer/SKILL.md`.
- Làm sạch `GLOSSARY.md`: chuẩn Domain Modeling đa lĩnh vực thuần khiết (0 đường dẫn file/chi tiết cài đặt).
- Viết lại `docs/notebooklm-system-prompt.md` (`7.263 / 8.350` ký tự): Sư phạm Tàng hình 4 bước × 11 quy tắc ngầm đa lĩnh vực (Paradox Hook, Single-Scene, Root Domain Mechanism, Zero-Ghost Abstraction, Concrete Deliverable Anchor, `Scope Fence ⛔ Ngoài phạm vi`, gợi ý mồi 1 bước, `/export` thuần Markdown).
- Đồng bộ `Engine Layer` (`.agents/plugins/notebooklm-study/` — `study_helper.py` có `sync-upstream` & lọc `⛔ Ngoài phạm vi`, `rules/AGENTS.md`, `plugin.json`, 5 skills cũ + `domain-specializer`).
- Cập nhật `CLAUDE.md` (giữ nguyên `CHƯA KHỞI TẠO (CLEAN SLATE)`), `docs/template-lich-hoc.md`, và `README.md` (hướng dẫn `Clone + Repo Private/Public + Upstream`, cảnh báo không dùng `"Use this template"`, cơ chế `"cập nhật starter-kit"` không xung đột).
