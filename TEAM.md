# TEAM — Danh sách thành viên nhóm

- **Tên nhóm:** NhatTam
- **Nhóm trưởng:** Phạm Minh Tâm

## Thành viên

| STT | Họ và tên | MSSV | Vai trò | Phân công |
|---:|---|---|---|---|
| 1 | Phạm Minh Tâm | 2A202604097 | Nhóm trưởng · Workflow và giải pháp (người A) | Khóa phạm vi; framework, can thiệp, AS-IS/TO-BE, kiểm soát và bàn giao, lộ trình 30–60–90; viết memo; nộp link fork |
| 2 | Chu Văn Nhật | 2A202603848 | Thành viên · Bằng chứng và đo lường (người B) | Quét năm vùng, rà nguyên nhân và bằng chứng; Khối B (chỉ số M1–M4); luật Tiếp tục/Sửa/Dừng; soát memo với dashboard |

## INDIVIDUAL — Đóng góp của từng thành viên

### PhamMinhTam-2A202604097

- **Công việc đã làm:** Chọn tình huống và cung cấp ca thật từ dự án đang tham gia; xác nhận quyền dùng dữ liệu ẩn danh và lý do của lần làm lại giao diện. Dùng Claude Code để đếm số liệu từ lịch sử pull request và soạn nháp phần Phạm vi, nguyên nhân đề xuất, can thiệp, workflow trước/sau, kiểm soát, lộ trình và memo quyết định.
- **Minh chứng:** `report/dashboard-v2.md` mục 1, 2.2 và 3–6; `report/decision-memo.md`; commit `88ff299`, `10485bc`, `16316ae`
- **Điều đã học:** Có quy định chưa có nghĩa là cách làm việc đã thay đổi: dự án yêu cầu một người khác duyệt PR từ đầu, nhưng 0/19 PR có review được ghi lại, trong đó có cả PR mình tự merge. Mình cũng học được cách để bằng chứng dẫn dắt kết luận: ban đầu nhóm cho rằng vấn đề là phải sửa lại code AI, nhưng ca thật chỉ là nâng cấp, nên nhóm phải đổi triệu chứng. Khi làm tiếp dự án, mình sẽ ghi tên người review ngay lúc mở PR và không tự merge code do Claude Code hỗ trợ viết.

### ChuVanNhat-2A202603848

- **Công việc đã làm:** Quét năm vùng chẩn đoán dựa trên dữ liệu 19 PR của dự án; rà soát mạch nguyên nhân A1–A2 với bằng chứng; xây dựng Khối B (định nghĩa công thức, baseline/kế hoạch đo, target, ngưỡng kích hoạt, nguồn dữ liệu, owner và hành động khi xấu cho M1–M4); viết luật quyết định Tiếp tục/Sửa/Dừng với quy tắc ưu tiên an toàn dữ liệu và chất lượng khi chỉ số trái chiều; nối mạch A1–A2 sang M1–M4; soát chéo `report/decision-memo.md` với `report/dashboard-v2.md` và cập nhật mục Sử dụng AI cho phần B.
- **Minh chứng:** `report/dashboard-v2.md` mục 2.1, 7 và 8; `report/decision-memo.md` mục Sử dụng AI; commit `21ae0e3`
- **Điều đã học:** Không thể đánh giá adoption chỉ bằng số lượt dùng AI hay tốc độ merge; khi thiếu dữ liệu cho chỉ số mới (M1, M4) cần ghi rõ trạng thái chưa đo kèm kế hoạch đo và đặt rõ luật ưu tiên chất lượng/rủi ro trước tốc độ để tránh duyệt cho có.
