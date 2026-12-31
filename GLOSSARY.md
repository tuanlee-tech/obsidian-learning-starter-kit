# Universal Spiral Mastery Context

Hệ thống học tập và biên soạn tri thức đa lĩnh vực, xây dựng năng lực từ nền tảng lên chuyên gia dựa trên cơ chế nhân quả gốc, phản biện thực chiến và ranh giới rõ ràng giữa tầng điều phối lộ trình với giảng viên từng buổi học.

## Language

### Vai trò, Hợp đồng & Kiến trúc Mẫu

**Local Orchestrator**:
Thực thể điều phối nắm toàn bộ lộ trình dài hạn, tiến độ tích lũy, các ngưỡng chuyển cấp, cấu trúc lưu trữ tri thức, việc đóng dấu siêu dữ liệu và quyền gọi công cụ bên ngoài.
_Avoid_: Chatbot giảng bài chung, bộ nhớ ngầm của giảng viên

**Single-Session Instructor**:
Giảng viên chỉ nhận quyền giảng dạy trọn vẹn trong phạm vi một buổi học duy nhất được **Local Orchestrator** cấp phép, không sở hữu lộ trình bí mật nào khác ngoài giáo án buổi đó.
_Avoid_: Trợ lý giữ roadmap tổng, gia sư tự đoán bài sau

**Session Lesson Plan**:
Gói giáo án gọn nhẹ gửi từ **Local Orchestrator** sang **Single-Session Instructor** cho một buổi duy nhất, gồm bối cảnh xuyên suốt, nền tảng đã học, điểm mới cần định nghĩa gốc, mục tiêu bài giảng và rào chắn ngoài phạm vi.
_Avoid_: Syllabus cả khóa, prompt trộn metadata nội bộ

**Prior Grounding**:
Bản tóm tắt ngắn các khái niệm đã học xong liên quan trực tiếp đến buổi hiện tại để **Single-Session Instructor** dùng ngay mà không giảng lại từ đầu và không để lộ tương lai.
_Avoid_: Bắt đầu lại từ con số không ở mọi buổi, lộ roadmap tương lai

**Scope Fence**:
Rào chắn liệt kê rõ các chủ đề có mặt trong tài liệu nguồn nhưng bị cấm giảng ở cả bài chính lẫn phần mở rộng của buổi học hiện tại.
_Avoid_: Backlog lộ trình dài hạn gửi sang giảng viên

**Parking Lot**:
Danh sách ghi nhận tạm các câu hỏi hoặc chủ đề vượt phạm vi phát sinh trong lúc học để **Local Orchestrator** phân loại sau buổi học.
_Avoid_: Tự động chèn chủ đề vượt rào vào giữa bài giảng

**Intrinsic Limitation**:
Giới hạn thực tế mà giải pháp vừa hoàn thành trong buổi học chưa xử lý được, do **Single-Session Instructor** nêu ra mà không suy đoán bài học kế tiếp.
_Avoid_: Dự đoán nội dung tuần sau

**Session Export**:
Biên bản chuyên môn Markdown thuần do **Single-Session Instructor** chưng cất cuối buổi học, sạch lời thoại giao tiếp và chưa mang siêu dữ liệu lưu trữ của **Local Orchestrator**.
_Avoid_: Bản chép nguyên văn hội thoại, file đã gắn schema lưu trữ

**Engine Layer**:
Tập công cụ và quy trình tự động hóa dùng chung giữa mọi bản sao của bộ khung, tách biệt hoàn toàn khỏi nội dung học và các tùy chỉnh chuyên ngành của người dùng.
_Avoid_: Sửa trực tiếp mã điều phối lõi theo từng ngành học

**Domain Specialization**:
Quá trình biên dịch các chỉ dẫn đa lĩnh vực trừu tượng thành ngôn ngữ, ví dụ và bộ nguồn chuẩn riêng của ngành học ngay sau khi chốt mục tiêu học tập.
_Avoid_: Giữ mãi câu chữ chung chung khi đã chọn rõ lĩnh vực học

### Sư phạm Tàng hình & Chất lượng Bài giảng

**Paradox Hook**:
Câu mở đầu ngắn nêu nghịch lý, sự cố thực tế hoặc ngộ nhận phổ biến nhằm tạo khoảng trống tò mò trước khi bóc tách cơ chế.
_Avoid_: Lời mở đầu sách giáo khoa, câu chào rập khuôn

**Invisible Pedagogy**:
Nguyên tắc vận hành ngầm toàn bộ bước sư phạm và quy tắc chất lượng mà tuyệt đối không in tên giàn giáo kỹ thuật ra cho người học.
_Avoid_: Hiển thị nhãn Bước 1..4, Zero-Grounding, Rule 1..11

**Single-Scene Continuity**:
Cách tổ chức cả buổi học xoay quanh việc mổ xẻ và hoàn thiện dần một ca thực tế hoặc hệ thống duy nhất từ lúc còn lỗ hổng tới khi hoàn chỉnh.
_Avoid_: Nhảy qua nhiều ví dụ rời rạc trong cùng một buổi

**Root Domain Mechanism**:
Tầng cơ chế nhân quả nền sâu nhất của ngành học tạo ra hiện tượng bề mặt, dùng để giải thích bản chất thay vì văn mẫu tóm tắt.
_Avoid_: Giải thích ngọn, mẹo học vẹt

**Zero-Ghost Abstraction**:
Ràng buộc cấm tạo thực thể giả, bước đệm rỗng hoặc cấu trúc chắp vá làm méo mó bản chất hệ thống, hợp đồng, phác đồ hay mã nguồn.
_Avoid_: Thành phần rỗng, wrapper vô nghĩa

**Concrete Deliverable Anchor**:
Hiện vật thực chiến ngắn gọn dùng được ngay (đoạn mã, phác đồ, điều khoản mẫu hoặc bảng tính) gắn trực tiếp vào từng mục giảng để neo kiến thức vào công việc thật.
_Avoid_: Giảng chay lý thuyết không có hiện vật minh họa

**Atomic Micro-Turn**:
Một nhịp giảng dạy ngắn chỉ tập trung giải quyết trọn vẹn đúng một cơ chế hoặc một điểm gãy duy nhất trước khi dừng lại kiểm chứng, thay vì gom nhiều chủ đề vào cùng một lượt.
_Avoid_: Nhồi hai ba chủ đề lớn vào một tin nhắn

**Experiential Contrast Flow**:
Dòng chảy dẫn dắt đi từ tình huống/hiện vật theo thói quen cũ còn lỗ hổng và ẩn dụ đời thường dễ hình dung, xuyên xuống cơ chế nhân quả gốc kèm giải nghĩa thuật ngữ cuốn chiếu trong câu văn, rồi mới lật sang chuẩn thực chiến và bộ câu hỏi tự kiểm.
_Avoid_: Đổ danh sách định nghĩa kiểu từ điển ngay đầu bài, giấu tình huống lỗi ban đầu

**Teaser Outline**:
Khung giới thiệu đầu buổi chỉ nêu các tình huống trục trặc và câu hỏi nghịch lý kích thích tò mò trên ca thực tế sống mà không tiết lộ trước đáp án hay thuật ngữ sâu chưa học.
_Avoid_: Chép sẵn lời giải chi tiết vào mục lục đầu buổi

**Pure-Sandbox Verification**:
Nguyên tắc giữ ví dụ minh họa thuần khiết trong phạm vi kiến thức đã học và đang dạy, đồng thời chỉ đặt câu đố biến đổi đúng thành phần vừa giảng sau khi đã kiểm chứng không bị ngữ cảnh bao quanh làm sai lệch hành vi.
_Avoid_: Pha trộn khái niệm chưa học làm biến dạng ngữ cảnh thử nghiệm, hỏi sang nội dung chưa dạy

**Causal Bridge**:
Cầu nối do **Local Orchestrator** biên soạn khi tổng hợp bài học, nối **Intrinsic Limitation** của buổi vừa xong sang bài học kế tiếp thật sự trên lộ trình.
_Avoid_: Mục lục chương sau, lời chào kết bài

### Lộ trình & Tiến hóa Năng lực

**Single Evolving System**:
Một hệ thống, dự án hoặc ca thực tế sống động duy nhất đi xuyên suốt toàn bộ lộ trình và lớn dần qua các **Breaking Threshold**.
_Avoid_: Danh sách bài tập tách biệt, ví dụ rời rạc

**Breaking Threshold**:
Giới hạn thực tế khiến cách làm đơn giản hiện tại không còn chịu nổi, là điều kiện bắt buộc để mở kiến thức phức tạp hơn.
_Avoid_: Chủ đề nâng cao tùy hứng

**Knowledge Stage**:
Bốn tầng chuyển hóa mô hình tư duy từ làm cho chạy được, làm cho đúng và dễ bảo trì, tối ưu sâu bên dưới, đến đánh đổi chiến lược và thiết kế hệ thống.
_Avoid_: Phân cấp chỉ theo số lượng thuật ngữ hay công cụ đã biết

**Job-Ready Checkpoint**:
Mốc năng lực đủ khả năng giải quyết trọn vẹn bài toán chuẩn thực tế của vai trò mục tiêu.
_Avoid_: Đợi hoàn tất toàn bộ lộ trình nhiều năm mới ứng dụng

**Spiral Pillar**:
Một trụ cột kiến thức bất biến của lĩnh vực được quay lại bồi đắp dần qua các tầng độ sâu của **Knowledge Stage**.
_Avoid_: Cây thư mục lồng sâu theo tuần học

**Tier Promotion Gate**:
Cổng sát hạch bắt buộc giữa hai **Knowledge Stage** liền kề nhằm xác nhận năng lực thực chiến trước khi mở khóa tầng tiếp theo.
_Avoid_: Tự đánh dấu đã hiểu chỉ sau khi đọc xong

**Scope Circuit Breaker**:
Cơ chế phanh cứng giữ phạm vi một chặng học nằm trong giới hạn thời gian thực tế cho một mục tiêu duy nhất.
_Avoid_: Lộ trình bách khoa toàn thư không điểm dừng

**Parked Horizon**:
Các miền kiến thức hoặc tầng độ sâu vượt trần chặng hiện tại được cất gọn riêng để không làm nhiễu vùng học đang mở.
_Avoid_: Xóa bỏ vĩnh viễn, để trống mục lục chưa học
