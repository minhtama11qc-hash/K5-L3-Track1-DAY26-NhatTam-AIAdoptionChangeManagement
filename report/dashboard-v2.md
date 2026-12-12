# Dashboard Hành Động v2 · Trợ lý code AI trong nhóm làm lab

> **Trạng thái: bản nháp.** Mô tả quy trình và triệu chứng do nhóm xác nhận ngày 12/12/2026. Chỗ ghi `[ĐIỀN]` là thông tin còn thiếu. Xóa dòng ghi chú này trước khi nộp.

## 1. Phạm vi

### 1.1 Công cụ, người dùng và mục tiêu công việc

| Mục | Nội dung |
|---|---|
| Công cụ AI | Claude Code, chỉ xét chức năng sinh, sửa và giải thích code |
| Nhóm người dùng chính | Học viên được giao viết code trong nhóm làm lab |
| Bối cảnh quan sát | Lab K5-L3-Track 1; 1 nhóm (NhatTam), 2 người; từ 11/12/2026 đến 12/12/2026 |
| Người review | Thành viên khác trong nhóm, không phải người viết phần code đó |
| Người quyết định | Nhóm trưởng: quyết định merge và chốt bản nộp |
| Người chịu trách nhiệm dữ liệu | Nhóm trưởng: quản lý quyền truy cập repo và khóa API |
| Người nhận ca chuyển cấp | Nhóm trưởng, sau đó là trợ giảng |
| Mục tiêu công việc | Code đáp ứng yêu cầu đề, chạy được trên nhánh chung và dùng được trong bản nộp của nhóm |

### 1.2 Workflow trong phạm vi

| Trường | W1 · Viết code cho phần việc mới | W2 · Sửa lỗi đã phát hiện | W3 · Review và merge |
|---|---|---|---|
| Điểm bắt đầu | Một phần việc được giao cho một học viên | Có test hỏng, lỗi khi chạy hoặc lỗi được thành viên báo | Người viết báo code sẵn sàng để review |
| Người nhận đầu tiên | Học viên được giao | Người phụ trách đoạn code có lỗi | Người review |
| Đầu vào | Đề bài, code hiện có, tiêu chí chấm | Thông báo lỗi, cách tái hiện, code liên quan | Thay đổi code, yêu cầu đề, kết quả chạy thử |
| Các bước hiện tại | 1. Đọc yêu cầu<br>2. Nhờ AI sinh code<br>3. Chỉnh sửa, chạy thử<br>4. Báo nhóm | 1. Tái hiện lỗi<br>2. Đưa lỗi cho AI<br>3. Áp dụng đề xuất<br>4. Chạy lại | 1. Xem lướt thay đổi<br>2. **Merge khi code chạy được ← bước bị vướng**<br>3. Báo đã merge |
| AI tham gia ở đâu | Bước 2, có thể cả bước 3 | Bước 2 | Chưa dùng |
| Đầu ra, người nhận | Code sẵn sàng review, giao cho người review | Bản sửa, giao lại cho W3 | Code trên nhánh chung, cả nhóm dùng |
| Điểm kết thúc | Code được đưa vào W3 | Không còn tái hiện được lỗi và bản sửa đã vào W3 | Code được merge, hoặc bị trả lại kèm lý do |

Ba workflow được tách vì có sự kiện bắt đầu và đầu ra riêng: W1 bắt đầu từ việc mới, W2 từ một lỗi và có thể xảy ra nhiều lần, W3 do người khác thực hiện và có quyền trả lại code.

**Ngoài phạm vi:**

- Viết báo cáo, làm slide, tìm tài liệu bằng AI.
- Bài cá nhân không merge vào repo chung.
- Lỗi do hạ tầng hoặc dịch vụ bên ngoài, như mất mạng hay API ngừng hoạt động.
- Thay đổi liên quan đến khóa API hoặc dữ liệu nhạy cảm: chuyển nhóm trưởng ngay, không đưa nội dung đó cho AI.

### 1.3 Triệu chứng

> Ở bước merge của W3, các phần việc có code do AI hỗ trợ được đưa vào nhánh chung, nhưng sau đó học viên phải quay lại sửa lỗi hoặc sửa chỗ sai yêu cầu trước hạn nộp.

| Mục | Nội dung |
|---|---|
| Dấu hiệu nhận biết | Sau lần merge đầu, có ít nhất một thay đổi để sửa lỗi hoặc sửa sai yêu cầu trong chính phần việc đó |
| Ca thật minh họa | `[ĐIỀN: phần việc gì, AI làm gì, merge lúc nào, phải sửa gì; không ghi tên người]` |
| Mức độ | **Chưa đo** |
| Cách kiểm tra dự kiến | Liệt kê mọi phần việc đã merge trong kỳ, đối chiếu lịch sử commit/PR và hỏi người phụ trách có dùng AI không |
| Giới hạn | Nếu không có phần việc không dùng AI để so sánh, chưa thể kết luận AI làm tăng việc sửa lại |

Triệu chứng này chưa nói lên nguyên nhân. Các khả năng như thiếu tiêu chí review, người viết chưa hiểu code AI hoặc yêu cầu đưa cho AI chưa rõ sẽ được kiểm tra ở phần chẩn đoán.

### 1.4 Đơn vị quan sát

**Một ca = một phần việc code được giao cho một học viên và đã merge vào nhánh chung.** Ca bắt đầu khi phần việc được giao. Quan sát kết thúc ở hạn nộp lab, để tính cả các lần sửa sau merge.

| Quy tắc | Áp dụng |
|---|---|
| Tính là ca có AI hỗ trợ | Người phụ trách xác nhận AI đã sinh hoặc sửa ít nhất một phần logic được merge |
| Tính là phải làm lại | Có thay đổi sau merge để sửa lỗi hoặc sửa sai yêu cầu của phần việc đó |
| Không tính là làm lại | Đổi định dạng, sửa chính tả, thêm tính năng mới, thay đổi do đề bài đổi |
| Tránh đếm trùng | Một phần việc có nhiều commit hoặc nhiều lần sửa vẫn là một ca; số lần sửa ghi riêng |
| Loại khỏi mẫu | Phần việc không merge, chỉ sửa tài liệu, hoặc không xác định được có dùng AI hay không; ghi lại số ca bị loại |
| Theo dõi riêng | Phần việc merge sát hạn nộp, vì có ít thời gian để lỗi lộ ra |
