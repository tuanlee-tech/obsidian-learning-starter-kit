# Hệ thống sống xoắn ốc 4 tầng và `wiki/` trụ cột phẳng

Thay vì liệt kê chủ đề rời rạc và đi dọc từ vỡ lòng lên chuyên gia ngay trong một buổi, starter-kit tổ chức lộ trình xoay quanh một **Single Evolving System** (hoặc case sống xuyên suốt của ngành) lớn dần qua 4 **Breaking Threshold** (`T1 → T2 → T3 → T4`). Đồng thời `wiki/` được giữ phẳng theo các **Spiral Pillar** cố định và chỉ tạo thư mục/mục lục cho phần đã thực sự học xong.

## Considered Options

- **Tách đôi `00-core-trunk/` và `01-track-*/`:** Bị loại vì khiến cùng một chủ đề bị xé lẻ khi gặp lại ở độ sâu cao hơn.
- **Tạo sẵn toàn bộ khung mục lục trống `⏳ Chưa mở` trong `wiki/`:** Bị loại vì gây nhiễu và lẫn lộn giữa kế hoạch (`docs/`) với tri thức đã tích lũy (`wiki/`).

## Consequences

- Mọi trang `wiki/` mang frontmatter `pillar` và `stage: T1 | T2 | T3 | T4`.
- Người dùng quay lại cùng một trụ cột tối đa ở 4 độ sâu đúng lúc hệ thống sống đụng ngưỡng giới hạn.
