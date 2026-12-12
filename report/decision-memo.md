# Memo quyết định · Claude Code trong nhóm dự án phần mềm

**Ngày:** 12/12/2026 · **Người viết:** nhóm NhatTam · **Gửi:** trưởng dự án · **Chi tiết:** [Dashboard Hành Động v2](dashboard-v2.md)

## Quyết định: SỬA

**Giữ Claude Code ở phạm vi thử nghiệm, sửa bước merge, rồi đo lại sau 30 ngày. Chưa mở rộng.** Đây là đề xuất có điều kiện: hiện trạng đã được đo, còn hiệu quả của can thiệp thì chưa.

## 1. Triệu chứng và nguyên nhân

Trong một dự án 4 người, code có Claude Code hỗ trợ được đưa vào nhánh chung khi chưa có review nào của người được ghi lại. Điểm vướng nằm ở bước review và merge (W3). Nhóm đang xử lý hai nguyên nhân:

- **A1:** không có cơ chế giữ quy định duyệt, người viết tự merge được.
- **A2:** kết quả kiểm tra tự động (CI) không có mặt lúc quyết định merge.

## 2. Bằng chứng và framework

Nhóm đếm 19 pull request (PR) có code, được merge từ 20/11 đến 09/12/2026, trong đó 9 PR có ghi nhận Claude Code.

| Phép đo | Mọi PR có code | PR có Claude Code |
|---|---:|---:|
| Được người khác duyệt trước khi merge (M2) | 0/19 | 0/9 |
| Merge khi CI đã đạt (M3) | 3/19 | 2/9 |
| Người mở PR tự merge | 13/19 | 6/9 |

Dự án đã yêu cầu "CI đạt và một người khác duyệt" từ 19/11. Vì vậy vấn đề không phải là thiếu quy định, và đào tạo thêm về AI không phải là giải pháp chính.

**Chuỗi kiểm soát tin cậy** cho thấy lớp kiểm soát bị hở là bước merge. **Mollick** giúp tách việc tạo nháp, giao cho AI, khỏi việc phê duyệt, phải do người khác người viết giữ.

**Giới hạn:** không có review được ghi lại không có nghĩa là không ai xem code. Tình trạng này xảy ra ở mọi PR, nên không chứng minh AI gây ra lỗi. Nhóm chưa phỏng vấn thành viên và chưa đo số lỗi lọt qua.

## 3. Can thiệp chính

| Nguyên nhân | Thay đổi | Người phụ trách | Hoàn thành khi |
|---|---|---|---|
| A1 | **Người review là người bấm merge** và phải ghi kết luận trên PR. Người viết không tự merge | Trưởng dự án lập lịch trực; người review thực hiện | Mọi PR mới có người review được chỉ định, có người dự phòng |
| A2 | Chạy CI cho PR vào cả hai nhánh chung, đạt rồi mới merge | Người phụ trách CI | PR thử vào mỗi nhánh đều hiện kết quả CI trước khi merge |

Nếu AI sai, hoặc người viết không giải thích được code, PR bị trả lại để sửa hoặc viết thủ công. Lỗi đã vào nhánh chung thì hoàn tác trước, tìm nguyên nhân sau.

## 4. Căn cứ và ngưỡng đổi quyết định

Lý do chính để chọn Sửa là **M2 = 0/19**, so với ngưỡng 80% ở ngày 30. M3 = 3/19 cũng còn xa ngưỡng 90% ở ngày 60. Việc merge nhanh không phủ định kết luận này, vì chất lượng và rủi ro được ưu tiên hơn tốc độ. M1 (tỷ lệ PR có Claude Code đạt ở vòng review đầu) và M4 (thời gian chờ review) **chưa đo**.

| Quyết định ở mốc sau | Khi nào |
|---|---|
| **Tiếp tục thử nghiệm** | Ngày 30: M2 ≥ 80% trên PR có Claude Code, CI có kết quả trên cả hai nhánh, phỏng vấn không bác bỏ A1, A2. Ngày 60: M2 và M3 ≥ 90%, M4 ≤ 4 giờ, M1 đã có baseline và ≥ 50% |
| **Tiếp tục và chuẩn hóa** cho toàn dự án | Ngày 90: M2 và M3 ≥ 90% trong 4 tuần liên tiếp, M4 ≤ 4 giờ, M1 không giảm so với ngày 60, có người vận hành lịch trực |
| **Vẫn là Sửa** | Không chạm điều kiện Dừng nhưng thiếu bất kỳ điều kiện nào của mốc đang xét, hoặc kỳ đo có dưới 5 PR |
| **Dừng** cho loại việc có rủi ro | Ngay khi lộ khóa API hoặc dữ liệu thật, hoặc cùng một loại lỗi AI lọt vào nhánh chung 2 lần trong 30 ngày; hoặc đến ngày 90 mà M2 hay M3 < 70%. Khi dừng, làm thủ công, và chỉ mở lại khi đã có test chặn lỗi và trưởng dự án duyệt |

## 5. Việc tiếp theo

Các mốc giả định trưởng dự án đồng ý bắt đầu ngày 15/12/2026 (ngày 0). Nếu bắt đầu muộn hơn, các mốc lùi theo.

| Việc | Ai làm | Hạn | Kiểm lại bằng |
|---|---|---|---|
| Hỏi thành viên dự án vì sao quy định duyệt không được giữ | Người A, nhóm NhatTam | 14/12/2026 | Ghi chú ẩn danh. Nếu bác bỏ A1 hoặc A2 thì chẩn đoán lại |
| Trình memo, xin quyết định chạy thử | Người A trình; trưởng dự án quyết định | 15/12/2026 | Đồng ý hoặc từ chối được ghi lại |
| Cập nhật mẫu PR, lập lịch trực review | Trưởng dự án | 18/12/2026 | PR mới có tên người review |
| Bật CI cho cả hai nhánh chung | Người phụ trách CI | 18/12/2026 | Một PR thử ở mỗi nhánh |
| Đếm M2, M3 hằng tuần; bắt đầu ghi M1, M4 | Trưởng dự án đếm M2; người phụ trách CI đếm M3; người B tổng hợp M1, M4 | Hằng tuần, từ 22/12/2026 | Bảng số dạng x/n trong dashboard |
| Họp mốc ngày 30: Tiếp tục thử, Sửa hay Dừng | Trưởng dự án; người B trình số liệu | 14/01/2027 | M2 ≥ 80% và CI có kết quả trên cả hai nhánh |

## Sử dụng AI

- **Dùng vào việc gì:** Claude Code đếm số liệu từ lịch sử PR, đối chiếu tài liệu dự án, soạn nháp phần Phạm vi, phần A của dashboard và memo này. Antigravity (Gemini) hỗ trợ rà đề bài/rubric, soạn nháp phần B của dashboard (mục 2.1, 7 và 8) và hỗ trợ soát chéo memo với dashboard.
- **Đã giữ hoặc sửa gì:** bỏ triệu chứng ban đầu "phải sửa lại code AI", vì thành viên xác nhận ca minh họa là nâng cấp, không phải sửa lỗi. Sửa số người của dự án từ 5 thành 4 sau khi đối chiếu tài liệu. Đồng bộ lại phần B theo đúng dữ liệu 19 PR và 4 mã chỉ số M1–M4 đã chốt thay vì bản nháp ban đầu. Các ngưỡng và thời hạn là đề xuất, chưa được thử.
- **Đã kiểm lại thế nào:** Claude Code đếm lại sau khi siết quy tắc nhận diện PR có Claude Code, loại PR đồng bộ nhánh và PR không có code; vai trò và quy định được đối chiếu với tài liệu trong repo dự án. Nhật đối chiếu chéo toàn bộ mã A1–A2, M1–M4, số liệu (0/19, 3/19, 13/19, 2/9), trạng thái chưa đo (M1, M4) và ngưỡng Tiếp tục/Sửa/Dừng giữa memo và dashboard theo `RUBRIC.md`. Nhóm chưa đối chiếu thủ công từng PR trên GitHub.
