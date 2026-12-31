# Tách vai Orchestrator ↔ Giảng viên, Sư phạm Tàng hình 11 Quy tắc & Sub-skill `domain-specializer`

Ở bản trước, `starter-kit` vẫn gửi siêu dữ liệu nội bộ (`pillar`, `stage`, `Deep-Dive Backlog`) sang NotebookLM, yêu cầu khung chat tự tạo YAML/tự đoán `Causal Bridge`/tự hứa gọi API, và phơi nhãn giàn giáo sư phạm ra màn hình. Ngoài ra, nếu người dùng cá nhân hóa thẳng các file mẫu sau `/init`, việc kéo bản nâng cấp mới từ `starter-kit` bằng `git pull` sẽ gây Merge Conflict. Ta quyết định: (1) tách cứng **Local Orchestrator** ↔ **Single-Session Instructor** kèm **Invisible Pedagogy (4 Bước × 11 Quy tắc, Paradox Hook, Scope Fence, Session Export thuần Markdown)**; và (2) tách **Engine Layer** khỏi **Specialized Layer**, bổ sung sub-skill **`domain-specializer`** (tự biên dịch chuyên ngành ngay sau `/init`, và dệt các cải tiến mới từ `upstream` khi chạy `"cập nhật starter-kit"` / `/upgrade` thông qua lệnh `sync-upstream`).

## Considered Options

- **Giữ nguyên file mẫu trừu tượng sau `/init` để dễ `git pull`:** Bị loại vì làm loãng chất lượng prompt và giảm độ sát thực tế với ngành học riêng của người dùng.
- **Khuyên người dùng bấm `"Use this template"` trên GitHub:** Bị loại vì tạo lịch sử Git đứt gãy, không thể đồng bộ bản nâng cấp tự động về sau.
- **Khuyên `Clone + Repo riêng (Private/Public) + Upstream Remote` kết hợp `sync-upstream` & `domain-specializer`:** Được chọn vì vừa bảo vệ quyền riêng tư của kho ghi chú cá nhân, vừa cho phép nâng cấp 1 lệnh không bao giờ dính Merge Conflict trên vùng lõi lẫn vùng đã chuyên biệt hóa.

## Consequences

- `Engine Layer` luôn được cập nhật sạch từ `upstream/main` mà tuyệt đối không chạm vào `wiki/`, `raw/`, `labs/`, `docs/roadmap.md` hay lịch học cá nhân.
- `Specialized Layer` (`CLAUDE.md`, `GLOSSARY.md`, `docs/notebooklm-system-prompt.md`, `docs/template-lich-hoc.md`) được may đo 100% cho ngành học của người dùng ngay sau `/init` và được dệt tự động các cải tiến mới mỗi lần nâng cấp.

### Hiệu chỉnh thực nghiệm từ phiên đối chứng A/B

Thực nghiệm cho thấy nếu chỉ nhồi checklist và định nghĩa vào ít lượt lớn, giảng viên AI sẽ khô cứng (mất ẩn dụ, đổ từ điển đầu mục), spoil đáp án ở `/outline`, lọt từ khóa quản trị (`Zero-Ghost`/`Thực thể ma`), và dễ pha trộn kiến thức chưa học làm hỏng câu đố. Do đó khóa thêm 4 chuẩn vận hành mặc định:
- **`Atomic Micro-Turn`:** Mỗi lượt `/teach` chỉ dạy đúng 1 cơ chế/điểm vỡ vi mô (`5–7` nhịp/buổi, tối đa `<= 6` mục/ngày khi lập lịch).
- **`Experiential Contrast Flow`:** Mở bằng tình huống/mẫu thói quen cũ còn lỗi + Hook nghịch lý ➔ ẩn dụ đời thường bắt buộc ➔ mổ xẻ cơ chế nhân quả gốc (giải nghĩa cuốn chiếu trong câu, **0 danh sách từ điển đầu bài**) ➔ chuẩn hành nghề thực chiến + tối đa 1 bảng Markdown + 1 quy tắc bỏ túi & 2 câu hỏi tự kiểm.
- **`Teaser Outline`:** `/outline` chỉ nêu triệu chứng/câu hỏi gợi tò mò trên ca thực tế, cấm spoil trước lời giải hay thuật ngữ sâu chưa học.
- **`Pure-Sandbox Verification`:** Ví dụ minh họa chỉ dùng kiến thức đã học và đang dạy; câu đố chỉ đổi đúng thành phần vừa giảng trong nhịp đó và tự kiểm chứng logic trên ngữ cảnh thật. Mở rộng Blacklist ẩn thêm `Zero-Ghost`/`Thực thể ma`, và cấm xuất LaTeX thô (`\( ... \)`, `$...$`) trên khung chat NotebookLM.
