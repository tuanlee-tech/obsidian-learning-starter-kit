# Áp dụng Phanh Cứng Scope Circuit Breaker theo Định luật Bảo toàn Rộng × Sâu

Người tự học rất dễ yêu cầu một lộ trình bao trùm quá nhiều chuyên môn từ cơ bản lên thẳng cấp chuyên gia (~2.000–3.000 giờ), dẫn đến quá tải và lâu không đạt năng lực thực dụng. Ta quyết định nhúng **Scope Circuit Breaker** vào `study-init` và `study_helper.py check-scope`: mỗi mùa học Active chỉ phục vụ đúng **1 mục tiêu/JD**, tổng thời lượng không vượt **20 tuần**, và mốc `T2 Job-Ready` phải đạt trong **≤ 12 tuần**. Nếu người học chọn phạm vi rộng (như *Full-Stack Junior*), Mùa 1 tự động khóa trần ở `T1 + T2` trên một ngôn ngữ/trục thống nhất và cất phần `T3–T4` sang `.backup-horizons/`.

## Considered Options

- **Chỉ cảnh báo bằng chữ và vẫn xuất Mega-Roadmap:** Bị loại vì người học mới thường không ước lượng được chi phí thời gian thực tế.
- **Cấm hoàn toàn các vai trò giao thoa như Full-Stack Junior:** Bị loại vì vai trò này có thật; giải pháp là bảo toàn tích `Rộng × Sâu` bằng cách hạ trần độ sâu Mùa 1 xuống `T2`.

## Consequences

- `study-init` luôn hỏi bài kiểm tra thực dụng 8–12 tuần và chạy `study_helper.py check-scope` trước khi trình bày Blueprint.
- Mọi nhánh hoặc tầng bị cắt đều được lưu trữ an toàn ở `.backup-horizons/` cho các mùa sau.
