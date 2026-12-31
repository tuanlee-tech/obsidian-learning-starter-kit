# 🧠 Universal Obsidian + NotebookLM Learning Starter-Kit (4-Stage Spiral)

> **Hệ thống Quản trị Tri thức & Học tập Chủ động Đa Lĩnh Vực (Kinh tế, Y Dược, Luật, Thiết kế, Ngoại ngữ, Kỹ thuật/IT...)**
> Thiết kế theo **5 Cơ chế Cốt lõi** để người học đi từ nền tảng lên chuyên gia thật sự — không bị ngợp ở đầu, không học vẹt ở cuối, và càng học càng cuốn:
> 1. **Phân vai `Local Orchestrator ↔ Single-Session Instructor`:** AI Agent trên máy nắm lộ trình tổng, `week-meta`, `YAML`, `Causal Bridge` và mọi lệnh API (tự nạp Nguồn & tạo Audio); NotebookLM chỉ thực thi **đúng 1 buổi học** theo **Session Lesson Plan** (`Prior Grounding` + `Scope Fence ⛔ Ngoài phạm vi`).
> 2. **Sư phạm Tàng hình (`Atomic Micro-Turn` × `Experiential Contrast Flow`):** Mỗi buổi gồm `5–7` nhịp ngắn (`1` lượt = `1` cơ chế duy nhất); mở bằng **mẫu thói quen cũ còn lỗi + Hook nghịch lý → ẩn dụ đời thường → cơ chế nhân quả gốc (giải nghĩa cuốn chiếu, 0 danh sách từ điển) → chuẩn thực chiến đúng tầng + câu đố thế giới đóng**, với `/outline` gợi mở không spoil đáp án và toàn bộ nhãn giàn giáo sư phạm bị ẩn 100%.
> 3. **Hệ thống sống duy nhất (`Single Evolving System`):** Lớn dần qua 4 ngưỡng vỡ — *chưa vỡ thì chưa dạy kiến trúc phức tạp*.
> 4. **Chương trình xoắn ốc (`Spiral Pillars`):** `wiki/` phẳng theo trụ cột, **chỉ hiển thị kiến thức đã thực sự học xong**.
> 5. **Tự Chuyên biệt hóa sau `/init` (`domain-specializer`):** Sau khi bạn chốt lộ trình ở `/init`, Agent tự biên dịch toàn bộ prompt, nguồn xác minh và thuật ngữ sang **đúng ngành của bạn** — không còn giữ câu chữ chung chung!

---

## 🔄 Cách Lấy Template Về Dùng Riêng & Nhận Bản Cập Nhật Mới

### Cách 1 (Khuyên dùng số 1): `Clone + Repo Private/Public riêng + Upstream Remote`
Giúp bạn vừa giữ **repo ghi chú hoàn toàn `Private`** (an toàn cho mục tiêu cá nhân, CV, tài liệu nội bộ), vừa giữ nguyên lịch sử Git chung để kéo bản nâng cấp mới bất kỳ lúc nào:

```bash
# 1. Clone starter-kit về máy
git clone https://github.com/tuanlee-tech/obsidian-learning-starter-kit.git my-learning-vault
cd my-learning-vault

# 2. Đổi tên remote gốc thành `upstream` để nhận bản nâng cấp về sau
git remote rename origin upstream

# 3. Trỏ `origin` về repo riêng (Private hoặc Public) bạn vừa tạo trên GitHub
git remote add origin https://github.com/<ten-github-cua-ban>/<ten-repo-rieng>.git
git push -u origin main
```

### Cách 2 (Nhanh 1-click trên Web): `Fork`
Phù hợp nếu bạn chấp nhận để kho học tập ở chế độ **Public** (GitHub bắt buộc mọi Fork của repo Public phải là Public). Sau khi Fork, chỉ cần thêm `git remote add upstream https://github.com/tuanlee-tech/obsidian-learning-starter-kit.git`.

> [!WARNING]
> **Không bấm nút `"Use this template"` trên GitHub** nếu bạn muốn nhận các bản nâng cấp về sau — nút này tạo một lịch sử Git mới hoàn toàn đứt gãy với `starter-kit`, khiến lệnh đồng bộ tự động không hoạt động.

### Nhận bản cập nhật mới không bao giờ dính Merge Conflict
Mỗi khi `obsidian-learning-starter-kit` có tính năng hoặc quy tắc sư phạm mới, bạn chỉ cần mở repo của mình trong Antigravity và nhắn:
> **`"cập nhật starter-kit"`** *(hoặc **`/upgrade`**)*

Agent sẽ chạy `study_helper.py sync-upstream --apply-engine` để cập nhật sạch **Vùng Lõi (`Engine Layer`: `.agents/plugins/notebooklm-study/`)**, sau đó dùng **`domain-specializer`** dệt khéo các quy tắc mới vào `CLAUDE.md` / `GLOSSARY.md` / `docs/notebooklm-system-prompt.md` đang may đo riêng cho ngành của bạn — **tuyệt đối không đụng vào `wiki/`, `raw/`, `labs/`, `docs/roadmap.md` hay lịch học cá nhân**.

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
3. **Mở thư mục trong Obsidian & Antigravity**, sau đó gõ **`/init`** để bắt đầu (sau khi `"Duyệt"` Blueprint, `domain-specializer` sẽ tự chạy ngầm chuyên biệt hóa toàn bộ repo theo ngành của bạn)!

---

## ⚡ Nhịp 5 Ngày Thẩm Thấu Hàng Tuần

| Ngày | Chế độ (`day_mode`) | Mục tiêu |
|---|---|---|
| **Ngày 1–2** | `notebooklm` (`~70%` Nguyên lý) | Mổ xẻ tối đa `1–2` khái niệm lõi trên 1 bối cảnh xuyên suốt theo **Sư phạm Tàng hình 4 bước × 11 quy tắc** (mở bằng Hook nghịch lý, kết bằng câu đố dự đoán ngắn). |
| **Ngày 3** | `notebooklm` (`~30%` Công cụ) | Ánh xạ đúng nguyên lý Ngày 1–2 vào hiện vật/công cụ thực tế trên hệ thống sống. |
| **Ngày 4** | `lab` (`Break-and-Fix Lab`) | Tự tái hiện lỗi thật trong `labs/`, đo trước/sau, sửa tận gốc (không nạp lý thuyết mới). |
| **Ngày 5** | `synthesis` (`Trade-off & Bridge`) | Chốt `wiki/`, trả lời bài toán đổi ràng buộc và mở `Causal Bridge` sang tuần sau. |

---

## 📂 Cấu trúc Thư mục

```text
├── GLOSSARY.md                      ← Từ vựng miền thuần khiết (chuyên biệt hóa sau /init)
├── docs/
│   ├── adr/                         ← 4 quyết định kiến trúc cốt lõi
│   ├── gates/                       ← Cổng sát hạch chuyển cấp (template-gate.md)
│   ├── roadmap.md                   ← Bản đồ Mùa 1 (tạo tự động sau /init)
│   ├── notebooklm-system-prompt.md  ← System Prompt Sư phạm Tàng hình 11 quy tắc (≤ 8.350 ký tự)
│   └── template-lich-hoc.md         ← Khuôn mẫu Session Lesson Plan & Nhịp 5 Ngày
├── labs/                            ← Thực hành Break-and-Fix Lab
├── sources/                         ← Tài liệu PDF/DOCX/Audio nội bộ (gitignored)
├── raw/                             ← File xuất /export (đã đóng dấu YAML, đồng bộ 2 chiều)
├── wiki/                            ← Tri thức ĐÃ HỌC, phẳng theo Spiral Pillars
└── .agents/plugins/notebooklm-study/ ← Engine Layer (MCP config, scripts & 6 Skills gồm domain-specializer)
```

## 🧩 Lệnh Kiểm toán Nhanh (`study_helper.py`)

```bash
python3 .agents/plugins/notebooklm-study/scripts/study_helper.py check-env --live
python3 .agents/plugins/notebooklm-study/scripts/study_helper.py check-prompt
python3 .agents/plugins/notebooklm-study/scripts/study_helper.py check-scope --hours 180 --weekly-hours 12 --employable-weeks 10 --is-fullstack-entry --max-stage T2
python3 .agents/plugins/notebooklm-study/scripts/study_helper.py check-week docs/lich-hoc-tuan-1.md --strict
python3 .agents/plugins/notebooklm-study/scripts/study_helper.py sync-upstream --apply-engine
python3 .agents/plugins/notebooklm-study/scripts/study_helper.py check-gate T2
```
