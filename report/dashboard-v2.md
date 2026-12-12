# Dashboard Hành Động v2 · Trợ lý code AI trong nhóm dự án phần mềm

## 1. Phạm vi

### 1.1 Công cụ, người dùng và mục tiêu công việc

| Mục | Nội dung |
|---|---|
| Công cụ AI | Claude Code, chỉ xét chức năng sinh, sửa và giải thích code |
| Nhóm người dùng chính | Học viên viết code trong một nhóm dự án phần mềm 4 người |
| Bối cảnh quan sát | Nhóm NhatTam (2 người, lab K5-L3-Track 1) phân tích lịch sử pull request (PR) của dự án. Kỳ quan sát: PR được merge từ 20/11/2026 đến 09/12/2026 |
| Quan hệ với dự án | Một thành viên NhatTam (người A) cũng viết code trong dự án. Người A và người B được phân công trong [TEAM.md](../TEAM.md). Dữ liệu được phép dùng ở dạng ẩn danh |
| Người review | Quy định của dự án yêu cầu một người khác người viết duyệt PR. Trong kỳ quan sát, chưa có review của người được ghi lại ở ca nào; chỉ có bot nhận xét tự động |
| Người thực hiện merge | Chính người mở PR hoặc một thành viên khác |
| Người quyết định quy trình merge | Trưởng dự án: người giữ vai trò trưởng nhóm kỹ thuật trong tài liệu phân công, phụ trách repo, CI và đôn đốc PR |
| Người chịu trách nhiệm dữ liệu | Tài liệu dự án chưa ghi rõ. Quyền quản trị repo thuộc tổ chức chủ quản, cả 4 thành viên viết code chỉ có quyền ghi. Đề xuất trưởng dự án làm đầu mối về quyền truy cập và khóa API |
| Người nhận ca chuyển cấp | Tài liệu dự án chưa ghi rõ. Đề xuất trưởng dự án |
| Mục tiêu công việc | Code đáp ứng yêu cầu của phần việc, chạy được trên nhánh chung và có người ngoài người viết hiểu, kiểm tra được |

### 1.2 Workflow trong phạm vi

| Trường | W1 · Viết code cho phần việc mới | W2 · Sửa lỗi đã phát hiện | W3 · Review và merge |
|---|---|---|---|
| Điểm bắt đầu | Một phần việc được giao cho một học viên | Có test hỏng, lỗi khi chạy hoặc lỗi được thành viên báo | Người viết mở PR |
| Người nhận đầu tiên | Học viên được giao | Người phụ trách đoạn code có lỗi | Chỉ 3/19 PR có code được chỉ định người review trên GitHub |
| Đầu vào | Yêu cầu phần việc, code hiện có | Thông báo lỗi, cách tái hiện, code liên quan | Thay đổi code, mô tả PR, kết quả test do người viết ghi |
| Các bước hiện tại | 1. Đọc yêu cầu<br>2. Nhờ AI sinh code<br>3. Chỉnh sửa, chạy thử<br>4. Mở PR | 1. Tái hiện lỗi<br>2. Đưa lỗi cho AI<br>3. Áp dụng đề xuất<br>4. Chạy lại, mở PR | 1. Bot nhận xét tự động<br>2. **Merge khi chưa có review của người được ghi lại ← bước bị vướng**<br>3. Code vào nhánh chung |
| AI tham gia ở đâu | Bước 2, có thể cả bước 3 | Bước 2 | Bước 1, bằng bot review riêng, không phải Claude Code |
| Đầu ra, người nhận | PR, giao cho W3 | PR sửa lỗi, giao cho W3 | Code trên nhánh chung, cả nhóm dùng |
| Điểm kết thúc | PR được mở | Không còn tái hiện được lỗi và PR sửa đã mở | PR được merge, hoặc bị trả lại kèm lý do |

Ba workflow được tách vì có sự kiện bắt đầu và đầu ra riêng: W1 bắt đầu từ việc mới, W2 từ một lỗi và có thể xảy ra nhiều lần, W3 là điểm kiểm soát chung trước khi code vào nhánh chung.

**Ngoài phạm vi:**

- Viết báo cáo, làm slide, tìm tài liệu bằng AI.
- Chất lượng của bot review và của tính năng AI bên trong sản phẩm.
- Lỗi do hạ tầng hoặc dịch vụ bên ngoài, như mất mạng hay API ngừng hoạt động.
- Thay đổi liên quan đến khóa API hoặc dữ liệu nhạy cảm: chuyển trưởng dự án ngay, không đưa nội dung đó cho AI.

### 1.3 Triệu chứng

> Ở bước merge của W3, học viên đưa code có Claude Code hỗ trợ vào nhánh chung khi PR chưa có review nào của người được ghi lại. Nhiều PR do chính người mở tự merge.

**Kết quả đếm từ lịch sử PR (dữ liệu nhóm tự đo, ngày 12/12/2026):**

| Phép đo | PR có ghi nhận Claude Code | Mọi PR có code |
|---|---:|---:|
| Số PR đã merge trong kỳ (mẫu số) | 9 | 19 |
| Không có review của người được ghi lại | 9/9 | 19/19 |
| Người mở PR tự merge | 6/9 | 13/19 |
| Tự merge trong vòng 5 phút sau khi mở | 3/9 | 9/19 |

**Ca minh họa:** một PR thêm giao diện cho một vai trò người dùng, có Claude Code hỗ trợ viết giao diện, API và test. Người viết tự merge khoảng 92 phút sau khi mở PR, chỉ có bot nhận xét. Một PR tiếp theo nâng cấp màn lịch để dễ quản lý hơn, thêm 547 và xóa 244 dòng, được chính người viết merge sau khoảng 1 phút. PR thứ hai là **nâng cấp, không phải sửa lỗi**, nên không được dùng làm bằng chứng rằng code AI gây lỗi.

**Giới hạn:**

- "Không có review được ghi lại" không đồng nghĩa với "không ai xem". Nhóm có thể đã trao đổi qua chat hoặc trực tiếp; cần phỏng vấn để kiểm tra.
- PR không có dấu ghi nhận Claude Code vẫn có thể đã dùng AI. Vì vậy không so sánh hai cột để kết luận về tác động của AI.
- Việc thiếu review xảy ra ở mọi PR có code, không riêng PR có AI. Đây là điểm yếu của quy trình merge, chưa phải bằng chứng AI gây ra nó.
- Chưa đo số lỗi lọt qua do thiếu review. Kết quả chỉ áp dụng cho dự án này.

### 1.4 Đơn vị quan sát

**Một ca = một PR có thay đổi code, đã được merge trong kỳ quan sát.** Ca bắt đầu khi PR được mở và kết thúc khi PR được merge.

| Quy tắc | Áp dụng |
|---|---|
| Tính là ca có Claude Code | Mô tả PR hoặc ít nhất một commit trong PR ghi nhận Claude là công cụ tạo hoặc đồng tác giả |
| Tính là có review của người | Có ít nhất một review do người khác người viết gửi trên PR; nhận xét của bot không tính |
| Tính là tự merge | Tài khoản merge trùng với tài khoản mở PR |
| Loại khỏi mẫu | 5 trên 24 PR đã merge: 3 PR chỉ đồng bộ giữa hai nhánh chung, 2 PR không có code (1 dữ liệu, 1 tài liệu) |
| Không đưa vào mẫu | PR chưa merge hoặc đã đóng |
| Theo dõi riêng | PR tự merge trong vòng 5 phút, vì gần như không có thời gian để người khác xem |

## 2. Chẩn đoán

### 2.1 Quét năm vùng

| Vùng | Tín hiệu đã thấy (kỳ 20/11–09/12/2026, 19 PR có code) | Điều chưa biết | Trạng thái |
|---|---|---|---|
| **Sẵn sàng** | Dự án đã có quy định từ 19/11 (không đẩy thẳng lên nhánh chính, cần CI đạt và 1 người khác duyệt); mục tiêu công việc và phạm vi rõ. Tuy nhiên gói GitHub hiện tại không bật được bảo vệ nhánh cho repo riêng tư, và CI chỉ chạy trên nhánh phát hành (7/19 PR vào nhánh tích hợp không có CI). | Tài liệu dự án chưa ghi ai chịu trách nhiệm về khóa API và nhận ca chuyển cấp (mục 1.1); chưa rõ liệu nhóm có thống nhất khung giờ trực review được hay không. | **Có tín hiệu** |
| **Workflow** | 13/19 PR (6/9 PR có Claude Code) do chính người mở tự merge; 9/19 PR (3/9 PR có Claude Code) tự merge trong vòng 5 phút sau khi mở; chỉ 3/19 PR được chỉ định người review trên GitHub; bảng phân công reviewer ban đầu chỉ lập cho 16 PR đến 22/11. | Chưa rõ người viết có gửi nhờ xem qua chat/trực tiếp trước khi tự merge hay không; chưa đo được thời gian chờ review (`M4`). | **Có tín hiệu** |
| **Con người** | Dù đã có quy định duyệt PR và bảng phân công giai đoạn đầu, 0/19 PR có review của người được ghi lại. | Chưa phỏng vấn thành viên nên chưa biết bỏ qua review là do thiếu thời gian/áp lực hạn nộp, ngại làm chậm người khác, hay không quen đọc code do AI sinh. | **Chưa đủ dữ liệu** |
| **Tin cậy** | 0/19 PR có người duyệt trên GitHub (9/9 PR có Claude Code chỉ có bot nhận xét tự động); chỉ 3/19 PR (2/9 PR có Claude Code) merge khi CI đã đạt (8 PR merge trước khi CI chạy xong, 1 PR merge khi CI đã báo lỗi). | Chưa đo được số lỗi thật lọt vào nhánh chung do thiếu review và chưa đo tỷ lệ PR có Claude Code đạt ngay vòng review đầu (`M1`). | **Có tín hiệu** |
| **Đo lường** | Có sẵn lịch sử PR/CI trên GitHub để đếm `M2` (0/19) và `M3` (3/19). Tuy nhiên dự án chưa theo dõi định kỳ tỷ lệ PR thiếu duyệt/thiếu CI, chưa gắn nhãn PR gây lỗi sau merge và chưa ghi nhận chuẩn PR nào có dùng AI. | Chưa có baseline cho `M1` và `M4` (vì chưa có review của người); chưa có nhóm đối chứng sạch vì PR không ghi Claude Code vẫn có thể đã dùng AI. | **Có tín hiệu** |

### 2.2 Nguyên nhân gốc

*Hai nguyên nhân dựa trên dữ liệu PR và tài liệu dự án, chưa được kiểm tra qua phỏng vấn. Phỏng vấn là việc phải làm ở chặng 0–30 ngày.*

Dự án đã có quy định: không đẩy thẳng lên nhánh chính, mỗi PR cần kiểm tra tự động (CI) đạt và một người khác duyệt. Vì vậy vấn đề không phải là thiếu quy định, mà là quy định không được giữ ở thời điểm merge.

| Mã | Nguyên nhân gốc | Bằng chứng (19 PR có code, merge từ 20/11 đến 09/12/2026) | Chỗ chưa chắc |
|---|---|---|---|
| **A1** | Không có cơ chế giữ quy định duyệt: người viết tự merge được, và phần lớn PR không có người review được chỉ định | Quy định có từ 19/11, trước kỳ quan sát, nhưng 0/19 PR có review của người. Chỉ 3/19 PR được chỉ định người review trên GitHub. Bảng phân công reviewer chỉ lập cho 16 PR dự kiến ban đầu, hạn đến 22/11, và cả các PR trong giai đoạn đó cũng không có review. Hai nhánh chung không bật bảo vệ nhánh | Cả 3 PR có chỉ định người review đều do chính người đó merge, nên có thể họ đã xem mà không ghi lại. Tài liệu dự án cũng khuyến khích merge ngay khi làm xong và đặt mục tiêu số PR được merge, nên áp lực tốc độ có thể góp phần. Cần phỏng vấn |
| **A2** | Kết quả kiểm tra tự động không có mặt lúc quyết định merge | CI chỉ chạy cho PR vào nhánh phát hành: 7/19 PR vào nhánh tích hợp không có CI trên PR. Trong 12 PR còn lại, 8 PR merge trước khi CI chạy xong và 1 PR merge khi CI đã báo lỗi. Chỉ 3/19 PR merge khi CI đã đạt | Người viết có thể đã tự chạy test ở máy mình; kết quả đó do người viết tự khai |

A1 và A2 giải thích triệu chứng: khi không có ai được giao duyệt và cũng không có kết quả kiểm tra để chờ, người viết có thể merge ngay. Riêng 9 PR có ghi nhận Claude Code: 2/9 được chỉ định người review, 2/9 merge khi CI đã đạt.

## 3. Framework và can thiệp

### 3.1 Vì sao chọn hai công cụ này

| Công cụ | Câu hỏi cần giải | Kết quả làm thay đổi thiết kế |
|---|---|---|
| **Chuỗi kiểm soát tin cậy** | Lỗi có thể lọt qua ở lớp nào? | Lớp "trước" chỉ có người viết tự kiểm, lớp "khi có đầu ra" có quy định nhưng không được giữ, lớp "sau" chưa có người đóng lỗi. Vì vậy can thiệp đặt ở bước merge, không phải đào tạo thêm cách dùng AI |
| **Mollick** | Việc nào AI làm, việc nào người phải giữ? | Tách **tạo nháp** khỏi **phê duyệt**: quyền merge chuyển từ người viết sang người review |

Chưa dùng ADKAR vì chưa phỏng vấn, chưa có căn cứ để nói thành viên không muốn hay không biết review. Nếu sau 30 ngày đã có cơ chế mà vẫn bỏ qua review, nhóm sẽ dùng ADKAR để tìm lý do.

### 3.2 Ranh giới người và AI

| Việc | Mức theo Mollick | Ai chịu trách nhiệm |
|---|---|---|
| Chốt yêu cầu và tiêu chí hoàn thành của phần việc | `Just Me` | Người viết, hỏi trưởng dự án khi chưa rõ |
| Sinh và sửa code, viết nháp test | `Delegated` | Người viết kiểm tra, chạy thử và giải thích được |
| Chạy lint và test trên PR | `Automated` | Người phụ trách CI. Rủi ro thấp vì chỉ báo đạt hoặc không đạt; khi CI hỏng thì chạy tay và dán kết quả vào PR |
| Nhận xét PR bằng bot | `Delegated` | Người review đọc như gợi ý; nhận xét của bot không thay cho duyệt |
| Duyệt và merge | `Just Me` | Người review, không phải người viết |
| Duyệt thay đổi rủi ro cao: phân quyền, dữ liệu nhạy cảm, cấu trúc dữ liệu, quy tắc an toàn | `Just Me` | Trưởng dự án |

**Ranh giới quan trọng nhất:** AI được viết code nhưng không được là căn cứ duy nhất để duyệt code. Người review có thể nhờ AI giải thích, nhưng phải tự kết luận và ghi tên mình.

### 3.3 Khối A · Chẩn đoán và can thiệp

| Mã | Triệu chứng, vùng, workflow | Nguyên nhân | Can thiệp chính | Người phụ trách | Coi là hoàn thành khi | Chỉ số |
|---|---|---|---|---|---|---|
| **A1** | Merge khi chưa có review của người · Tin cậy, Workflow · W3 | Không có cơ chế giữ quy định duyệt | **Người review là người bấm merge.** Mỗi PR có code phải ghi một người review khác người viết ngay khi mở, theo lịch trực tuần. Chỉ phân công là chưa đủ: giai đoạn đầu đã có bảng phân công mà vẫn không có review, nên phải chuyển cả quyền merge | Trưởng dự án lập lịch; người review thực hiện | Mẫu PR có ô người review; lịch trực có người chính và dự phòng; mọi PR mới đều có người nhận | M1, M2, M4 |
| **A2** | Merge khi chưa có kết quả kiểm tra · Tin cậy · W3 | CI không chạy cho nhánh tích hợp, hoặc chạy xong sau khi đã merge | **Chạy CI cho PR vào cả hai nhánh chung, chỉ merge khi CI đã đạt** | Người phụ trách CI | Một PR thử vào mỗi nhánh đều hiện kết quả CI trước khi merge | M1, M3 |

**Giới hạn khi triển khai:** gói GitHub hiện tại của dự án không cho đặt quy tắc chặn merge trên repo riêng tư. Vì vậy can thiệp A1 dựa vào phân công và kiểm đếm hằng tuần, không dựa vào khóa kỹ thuật. Nếu sau này tổ chức chủ quản nâng gói và bật bảo vệ nhánh thì đó là việc hỗ trợ thêm; thành viên dự án không tự bật được vì không có quyền quản trị.

**Mã chỉ số đề xuất, người B chốt công thức và ngưỡng ở Khối B:**

| Mã | Cấp | Chỉ số | Hiện trạng |
|---|---|---|---|
| M1 | Sản phẩm | Tỷ lệ PR có Claude Code được người review chấp thuận ở vòng đầu, không yêu cầu sửa lỗi hoặc sửa sai yêu cầu | Chưa đo, vì chưa có review |
| M2 | Workflow | Tỷ lệ PR có code được người khác duyệt trước khi merge | 0/19 |
| M3 | Workflow | Tỷ lệ PR có code merge khi CI đã đạt | 3/19 |
| M4 | Workflow | Thời gian trung vị từ lúc mở PR đến review đầu tiên của người | Chưa đo, vì chưa có review |

## 4. Workflow trước và sau

### 4.1 W3 · Review và merge, nơi thay đổi chính

| Mục so sánh | AS-IS · trước can thiệp | TO-BE · sau can thiệp |
|---|---|---|
| Bắt đầu | Người viết mở PR | Giữ nguyên |
| Kết thúc | PR được merge | Giữ nguyên, hoặc PR bị trả lại kèm lý do |
| Bước 1 | Bot nhận xét tự động | Người viết điền mẫu PR: yêu cầu, phần AI viết, cách đã kiểm tra, **tên người review** |
| Bước 2 | Người viết hoặc một thành viên khác merge, không có review được ghi lại | CI chạy trên PR; bot nhận xét để tham khảo |
| Bước 3 | Code vào nhánh chung | **Người review** đối chiếu yêu cầu, đọc phần logic chính, hỏi người viết ít nhất một câu về phần do AI viết |
| Bước 4 | Không có | Người review ghi kết luận trên PR: duyệt hoặc trả lại kèm lý do |
| Bước 5 | Không có | CI đã đạt và có duyệt thì **người review bấm merge** |
| Người quyết định cuối | Thường là người viết (13/19 PR) | Người review; trưởng dự án với thay đổi rủi ro cao |
| Bàn giao | Phần lớn PR không có người nhận được chỉ định | Xem mục 4.3 |
| Đường lui | Chưa quy định | Xem mục 4.4 |

Điểm bắt đầu và kết thúc được giữ nguyên để so sánh trước và sau trên cùng đơn vị là một PR.

### 4.2 W1 và W2

| Workflow | AS-IS | TO-BE | Lý do |
|---|---|---|---|
| **W1 · Viết code mới** | Đọc yêu cầu → AI sinh code → chỉnh sửa, chạy thử → mở PR | Thêm một bước trước khi mở PR: người viết tự giải thích được phần logic chính và ghi phần nào do AI viết. Giữ PR trong một phần việc | Người review cần biết phần nào phải đọc kỹ |
| **W2 · Sửa lỗi** | Tái hiện lỗi → đưa lỗi cho AI → áp dụng đề xuất → chạy lại, mở PR | Thêm test tái hiện lỗi vào PR. PR sửa lỗi đi qua cùng bước duyệt của W3 | Bản sửa do AI đề xuất có thể làm mất thông báo lỗi mà chưa sửa nguyên nhân |

### 4.3 Bàn giao

| Khi nào | Ai chuyển → ai nhận | Thông tin tối thiểu | Thời hạn đề xuất | Nếu quá hạn |
|---|---|---|---|---|
| PR sẵn sàng | Người viết → người review trong lịch trực | Yêu cầu, phần AI viết, cách kiểm tra, phần còn lo ngại | Phản hồi trong 4 giờ, tính trong khung giờ làm việc nhóm thống nhất | Chuyển người dự phòng, thêm 2 giờ |
| Cả hai người review đều không phản hồi | Người viết → trưởng dự án | Link PR, lý do cần gấp | 2 giờ | PR chờ, không tự merge |
| Người review không đủ hiểu biết để duyệt | Người review → thành viên phụ trách phần đó hoặc trưởng dự án | Câu hỏi còn vướng | Trong ngày | PR chờ |
| Thay đổi rủi ro cao | Người review → trưởng dự án | Phần rủi ro, nhận xét của người review | Trong ngày | PR chờ, không có ngoại lệ |
| PR do trưởng dự án viết | Trưởng dự án → người review trong lịch trực | Như PR thường | 4 giờ | Người dự phòng; trưởng dự án không tự merge |

### 4.4 Ba tình huống kiểm tra thiết kế

| Tình huống | Xử lý | Ai quyết định |
|---|---|---|
| **Ca chuẩn:** PR nhỏ, đủ thông tin, CI đạt | Người review đọc, hỏi, duyệt và merge | Người review |
| **Thiếu dữ liệu:** PR không ghi phần AI viết, không ghi cách kiểm tra, hoặc CI không chạy | Trả lại, chưa bắt đầu review. Nếu CI hỏng, người viết chạy test tay và dán kết quả; người review chạy lại một lần | Người review |
| **AI sai nhưng nghe hợp lý:** code chạy, test đạt, nhưng sai yêu cầu hoặc người viết không giải thích được | Không merge. Người viết viết lại phần đó hoặc làm thủ công, thêm test cho yêu cầu bị sai | Người review; trưởng dự án nếu hai bên không thống nhất |

**Lỗi đã vào nhánh chung:** người phát hiện báo trong kênh chung; người viết hoàn tác PR trước, tìm nguyên nhân sau. Trưởng dự án xác nhận đã đóng lỗi.

**Trường hợp khẩn cấp** (nhánh chung hỏng, chặn cả nhóm): trưởng dự án có thể cho merge bản hoàn tác hoặc bản sửa tối thiểu khi chưa review xong. PR phải được gắn nhãn khẩn cấp, review bù trong 24 giờ và vẫn tính là chưa đạt ở M2.

## 5. Kiểm soát ở ba thời điểm

| Thời điểm | Kiểm soát | Người chịu trách nhiệm | Dấu hiệu theo dõi |
|---|---|---|---|
| **Trước khi AI xử lý** | Không đưa khóa API, dữ liệu cá nhân hoặc dữ liệu thật cho AI. Phần việc phải có tiêu chí hoàn thành; chưa có thì chưa giao cho AI | Người viết; trưởng dự án làm đầu mối về quyền truy cập | Số PR bị trả lại vì thiếu yêu cầu; số sự cố lộ dữ liệu, mục tiêu là 0 |
| **Khi có đầu ra AI** | CI đạt, một người khác duyệt, người viết giải thích được phần AI viết. Thiếu một điều kiện thì không merge | Người review | M1, M2, M3 |
| **Sau khi dùng đầu ra** | Mỗi tuần trưởng dự án đếm PR thiếu duyệt hoặc thiếu CI, và xem lại 2 PR đã merge có AI hỗ trợ. Lỗi được ghi kèm PR gây ra lỗi | Trưởng dự án | Số lỗi lọt vào nhánh chung, thời gian từ lúc báo đến lúc đóng |

**Khi lỗi lặp lại:** nếu cùng một loại lỗi từ code AI xuất hiện hai lần trong 30 ngày, tạm ngừng dùng AI cho loại việc đó, làm thủ công, và chỉ mở lại khi đã có test chặn lỗi này.

## 6. Lộ trình 30–60–90 ngày

Ngày 0 là ngày trưởng dự án đồng ý thử nghiệm. Các ngưỡng dưới đây là **đề xuất, chưa phải kết quả**, khớp với Khối B và luật quyết định ở mục 8.

| Chặng | Việc phải xong | Người phụ trách | Dữ liệu cần xem | Điều kiện qua mốc | Nếu không qua |
|---|---|---|---|---|---|
| **0–30 ngày** · Đặt nền và thử nhỏ | Phỏng vấn để xác nhận A1, A2. Cập nhật mẫu PR, lập lịch trực review, cho CI chạy trên cả hai nhánh. Thử trước với PR có Claude Code | Người A phỏng vấn; trưởng dự án lo mẫu PR và lịch trực; người phụ trách CI lo phần CI | M2, M3 của các PR thử; nội dung phỏng vấn | Mọi PR thử có người review được chỉ định; M2 ≥ 80%; CI hiện kết quả trên cả hai nhánh | M2 thấp: hỏi lý do từng PR bị bỏ qua, chỉnh lịch trực, thử lại 2 tuần. Phỏng vấn bác bỏ A1: quay lại chẩn đoán |
| **31–60 ngày** · Kiểm chất lượng và thói quen | Áp dụng cho mọi PR có code. Xem lại mẫu 2 PR mỗi tuần. Sửa điểm gây chậm | Trưởng dự án; người review trong lịch trực | M1, M2, M3, M4; số lỗi lọt | M2 và M3 ≥ 90%; M4 trong 4 giờ; đã có baseline cho M1 | Chậm nhưng chất lượng tốt: chia nhỏ PR, thêm người dự phòng. Review chỉ làm cho có: giảm số PR mỗi người, người review ghi rõ đã kiểm gì |
| **61–90 ngày** · Quyết định duy trì | So sánh với 19 PR ban đầu. Chốt người vận hành lịch trực và quy trình bàn giao khi đổi người | Trưởng dự án quyết định; người B trình số liệu | Toàn bộ M1–M4; số lỗi lọt; ý kiến thành viên | Giữ M2 và M3 ≥ 90% trong 4 tuần liên tiếp; M1 không giảm so với chặng trước; có người vận hành | Giữ phạm vi thử, sửa và đo lại sau 30 ngày, hoặc dừng dùng AI cho loại việc có lỗi lặp lại và làm thủ công |

## 7. Khối B · Đo lường và quyết định

### 7.1 Bảng chỉ số đo lường (`M1`–`M4`)

> **Quy tắc tái kiểm & so sánh trước–sau:** Giữ nguyên đơn vị quan sát là 1 PR có thay đổi code đã merge (Mục 1.4). Nếu mẫu số bằng 0 thì ghi `N/A`, không ghi `0%`. Khi mẫu số nhỏ hơn 5 PR trong kỳ, bắt buộc ghi kèm phân số `x/n` và không kết luận đã đạt chỉ dựa vào tỷ lệ %. Theo dõi riêng nhóm PR tự merge trong vòng 5 phút và PR gắn nhãn khẩn cấp (vẫn tính là chưa đạt ở `M2`).

| Mã | Cấp & Tên chỉ số | Nối Khối A | Công thức & Đơn vị | Baseline *(hoặc kế hoạch đo)* | Target & Ngưỡng kích hoạt | Dữ liệu đo & Tần suất | Owner | Hành động nếu xấu (`Action if bad`) |
|---|---|---|---|---|---|---|---|---|
| **M1** | **Cấp sản phẩm** · Tỷ lệ PR có Claude Code được người review chấp thuận ở vòng đầu, không yêu cầu sửa lỗi hoặc sửa sai yêu cầu | `A1`, `A2` | `(Số PR có ghi nhận Claude Code được người review duyệt ngay vòng đầu, không yêu cầu sửa lỗi logic hay sửa sai yêu cầu / Tổng số PR có ghi nhận Claude Code có review của người trong kỳ) × 100%` · Đơn vị: `%` (kèm `x/n`). *Đo chất lượng đầu ra AI sau khi người viết tự kiểm ở W1/W2, tách biệt với lỗi đã lọt sau merge.* | **Chưa đo** *(vì kỳ 20/11–09/12 có 0/9 PR có review của người)*. *Kế hoạch đo:* Người B tổng hợp trên 100% PR có Claude Code được review ở chặng 0–30 ngày (tối thiểu 5 PR) để chốt baseline trước mốc ngày 60. | **Target:** Chốt baseline ở ngày 60; giữ ổn định hoặc tăng ở ngày 90 (mục tiêu tham chiếu `≥ 70%` sau khi có baseline) · **Ngưỡng xấu:** `< 50%` (từ 5 PR trở lên) hoặc giảm `> 15` điểm % so với chặng trước (chiều tốt: càng cao càng tốt). | Lịch sử trạng thái review trên GitHub PR (`Approved` ở vòng đầu vs `Changes requested` do lỗi logic/sai yêu cầu) + gắn nhãn PR có Claude Code · Tổng hợp hằng tuần và chốt tại ngày 30, 60, 90. | Người B (tổng hợp số liệu) & Người viết code (khắc phục ở W1/W2) | Nếu `< 50%` hoặc giảm mạnh: rà lại các PR bị trả lại để phân loại nguyên nhân (thiếu tiêu chí đề hay AI sinh sai logic/ngoại lệ); bổ sung mẫu yêu cầu đầu vào cho W1/W2; nếu cùng một loại lỗi AI lặp lại 2 lần trong 30 ngày thì tạm ngừng dùng AI cho loại việc đó và làm thủ công cho đến khi có test chặn lỗi. |
| **M2** | **Cấp workflow** · Tỷ lệ PR có code được người khác duyệt trước khi merge | `A1` | `(Số PR có thay đổi code đã merge có ít nhất 1 review duyệt của người khác người viết trên GitHub trước khi merge / Tổng số PR có thay đổi code đã merge trong kỳ) × 100%` · Đơn vị: `%` (kèm `x/n`; nhận xét bot không tính; PR khẩn cấp tính là chưa đạt). | **0/19 (0%)** trên toàn bộ PR có code; **0/9 (0%)** trên PR có Claude Code *(đo thật từ lịch sử PR ngày 20/11–09/12/2026)*. | **Target:** `≥ 80%` ở ngày 30 (phạm vi PR có Claude Code); `≥ 90%` ở ngày 60 và giữ `≥ 90%` trong 4 tuần liên tiếp đến ngày 90 · **Ngưỡng xấu:** `< 80%` (ngày 30) hoặc `< 90%` (ngày 60/90) (chiều tốt: càng cao càng tốt). | Lịch sử GitHub PR (trường `Reviews`, `Author`, `Merged by`) · Trưởng dự án kiểm đếm hằng tuần và chốt tại ngày 30, 60, 90. | Trưởng dự án | Nếu dưới ngưỡng: rà từng PR thiếu duyệt để hỏi nguyên nhân (quên chỉ định, người trực bận, hay tự merge sát hạn); điều chỉnh lịch trực review/người dự phòng và thử lại 2 tuần; nếu đã có lịch trực mà vẫn bỏ qua review thì dùng ADKAR để xử lý rào cản hành vi. |
| **M3** | **Cấp workflow** · Tỷ lệ PR có code merge khi CI đã đạt | `A2` | `(Số PR có thay đổi code có trạng thái CI đạt trước thời điểm merge / Tổng số PR có thay đổi code đã merge trong kỳ) × 100%` · Đơn vị: `%` (kèm `x/n`; PR merge trước khi CI chạy xong, không có CI hoặc CI báo lỗi đều tính là chưa đạt). | **3/19 (15,8%)** trên toàn bộ PR có code *(7/19 không có CI, 8/19 merge trước khi CI xong, 1/19 CI báo lỗi)*; riêng PR có Claude Code: **2/9 (22,2%)** *(đo thật 20/11–09/12/2026)*. | **Target:** CI hiện kết quả trên cả 2 nhánh chung ở ngày 30; `≥ 90%` ở ngày 60 và giữ `≥ 90%` trong 4 tuần liên tiếp đến ngày 90 · **Ngưỡng xấu:** còn PR không kích hoạt CI sau ngày 30, hoặc `< 90%` ở ngày 60/90 (chiều tốt: càng cao càng tốt). | Nhật ký GitHub Actions / trạng thái check trên PR đối chiếu mốc thời gian `merged_at` · Kiểm đếm hằng tuần và chốt tại ngày 30, 60, 90. | Người phụ trách CI | Nếu dưới ngưỡng: kiểm tra lỗi cấu hình workflow CI trên nhánh tích hợp; nếu CI chạy quá chậm khiến thành viên merge sớm thì tách kiểm tra nhanh (lint + unit test lõi) chạy trước; khi CI hỏng tạm thời thì bắt buộc chạy test tay, dán kết quả vào PR và người review chạy lại 1 lần trước khi merge. |
| **M4** | **Cấp workflow** · Thời gian trung vị từ lúc mở PR đến review đầu tiên của người | `A1` | `Trung vị (median)` của `(Thời điểm review đầu tiên của người khác người viết − Thời điểm mở PR)`, chỉ tính trong khung giờ làm việc nhóm thống nhất · Đơn vị: `giờ` *(dùng trung vị để không bị kéo lệch bởi PR mở ban đêm; PR chưa có review trong kỳ không tính vào trung vị mà báo cáo riêng số lượng tồn đọng)*. | **Chưa đo** *(vì kỳ 20/11–09/12 có 0/19 PR có review của người)*. *Kế hoạch đo:* Người B ghi nhận timestamp mở PR và review đầu tiên trên mọi PR có review trong 30 ngày đầu để chốt baseline. | **Target:** `≤ 4 giờ` (trong khung giờ làm việc nhóm) từ ngày 60 · **Ngưỡng xấu:** `> 4 giờ` ở ngày 60 hoặc có `> 20%` PR phải chuyển sang người dự phòng (chiều tốt: càng thấp càng tốt). | Timestamp `created_at` của PR và timestamp review đầu tiên của người trên GitHub · Tổng hợp hằng tuần và chốt tại ngày 30, 60, 90. | Người review trong lịch trực (Trưởng dự án điều phối) | Nếu `> 4 giờ`: giới hạn kích thước PR (mỗi PR đúng 1 phần việc nhỏ để đọc nhanh), bổ sung người dự phòng khi quá 4 giờ; nếu review chậm nhưng chất lượng tốt thì chia nhỏ PR thay vì bỏ qua bước duyệt; nếu review nhanh nhưng chỉ duyệt cho có thì yêu cầu người review ghi rõ mục đã kiểm. |

### 7.2 Kiểm tra nối mạch Khối A → Khối B

| Dòng Khối A | Nguyên nhân gốc | Mã chỉ số Khối B | Cấp đo đã phủ |
|---|---|---|---|
| **A1** | Không có cơ chế giữ quy định duyệt (tự merge, thiếu chỉ định reviewer) | `M1`, `M2`, `M4` | Sản phẩm (`M1`) + Workflow (`M2`, `M4`) |
| **A2** | CI không chạy cho nhánh tích hợp hoặc chạy xong sau khi đã merge | `M1`, `M3` | Sản phẩm (`M1`) + Workflow (`M3`) |

## 8. Luật quyết định Tiếp tục / Sửa / Dừng

> **Quy tắc ưu tiên khi chỉ số trái chiều:** **An toàn dữ liệu & Kiểm soát chất lượng (`M2`, `M3`, số lỗi lọt vào nhánh chung) luôn ưu tiên cao hơn tốc độ review (`M4`) và mức độ sử dụng Claude Code.**
> - Nếu `M4` rất nhanh (`≤ 4 giờ`) nhưng `M1` giảm mạnh hoặc lỗi lọt vào nhánh chung tăng (dấu hiệu duyệt cho có) → **không chọn Tiếp tục**, chuyển sang **Sửa**.
> - Nếu `M4` chậm (`> 4 giờ`) nhưng `M2`, `M3 ≥ 90%` và chất lượng tốt → **Sửa** quy trình chia nhỏ PR/lịch trực, **không** bỏ bước duyệt để đổi lấy tốc độ.

| Quyết định | Điều kiện kích hoạt (xét theo thứ tự ưu tiên từ trên xuống) | Kỳ đo / Thời điểm kích hoạt | Hành động & Đường lui | Người quyết định | Mốc kiểm tra lại |
|---|---|---|---|---|---|
| **DỪNG** *(Tạm ngừng dùng Claude Code cho loại việc có rủi ro, quay về làm thủ công)* | **1. Sự cố bảo mật/dữ liệu:** Xảy ra `≥ 1` sự cố đưa khóa API, dữ liệu cá nhân hoặc dữ liệu thật chưa ẩn danh vào Claude Code hoặc commit lên repo.<br>**2. Lỗi AI lặp lại chưa chặn được:** Cùng một loại lỗi từ code AI lọt vào nhánh chung `≥ 2 lần` trong 30 ngày.<br>**3. Quy trình kiểm soát thất bại kéo dài:** Sau 2 chu kỳ sửa (đến ngày 90), `M2 < 70%` hoặc `M3 < 70%` khiến code AI tiếp tục vào nhánh chung không kiểm soát. | **Ngay lập tức** khi xảy ra sự cố bảo mật hoặc lỗi lặp lần 2; hoặc tại **Gate 3 (ngày 90)**. | Thu hồi khóa/dữ liệu ngay nếu là sự cố bảo mật; tạm ngừng dùng Claude Code sinh/sửa code cho loại việc gây lỗi (chỉ giữ chức năng giải thích code hoặc viết thủ công 100%); hoàn tác PR lỗi trên nhánh chung trước khi tìm nguyên nhân. Chỉ mở lại khi đã có test tự động chặn đúng lỗi đó và trưởng dự án duyệt. | Trưởng dự án | Sau 14 ngày khắc phục (trước khi cân nhắc mở lại) |
| **SỬA** *(Giữ phạm vi thử nghiệm nhỏ, chỉnh cơ chế kiểm soát và đo lại)* | **1. Hiện trạng chưa đạt / chưa đủ baseline:** `M2 = 0/19`, `M3 = 3/19`, `M1` & `M4` chưa đo *(trạng thái hiện tại của dự án)*, hoặc số mẫu trong kỳ `< 5` PR.<br>**2. Chưa qua mốc đang xét:** Không vi phạm điều kiện Dừng nhưng thiếu **bất kỳ** điều kiện Tiếp tục nào của mốc đó. Cụ thể: ngày 30 có `M2 < 80%` hoặc còn nhánh chung không có CI; ngày 60 có `M2` hoặc `M3 < 90%`, `M4 > 4 giờ` hoặc `M1 < 50%`; ngày 90 có `M2` hoặc `M3` từ `70%` đến dưới `90%`, hoặc `M1` giảm.<br>**3. Phỏng vấn bác bỏ A1/A2:** Phỏng vấn ở 0–30 ngày cho thấy nguyên nhân chính khác với A1/A2. | **Hiện tại (12/12/2026)**, tại **Gate 1 (ngày 30)**, **Gate 2 (ngày 60)** và **Gate 3 (ngày 90)**. | Giữ phạm vi thử ở PR có Claude Code (chưa mở rộng toàn dự án nếu chưa qua Gate 1); thực hiện ngay `Action if bad` tương ứng ở Mục 7.1 (chỉnh lịch trực, chia nhỏ PR, bật CI cho cả 2 nhánh, cập nhật mẫu PR); nếu phỏng vấn bác bỏ A1 thì quay lại bước chẩn đoán. | Trưởng dự án (cùng Người B đối chiếu số liệu) | Sau 14 ngày (nếu chỉnh lịch trực) hoặc tại Gate kế tiếp (ngày 30 / ngày 60); nếu Sửa ở ngày 90 thì đo lại sau 30 ngày |
| **TIẾP TỤC** *(Chuyển sang chặng tiếp theo ở Gate 1–2; chỉ chuẩn hóa/duy trì toàn dự án sau Gate 3)* | **Điều kiện chung ở mọi mốc:** mẫu hợp lệ (`≥ 5` PR/kỳ), **0 sự cố bảo mật**, không có lỗi AI lặp lại chưa có test chặn. Đạt **đồng thời** điều kiện chung và điều kiện của mốc:<br>**Ngày 30:** `M2 ≥ 80%` trên PR có Claude Code, CI có kết quả trên cả hai nhánh chung, phỏng vấn không bác bỏ A1/A2.<br>**Ngày 60:** `M2 ≥ 90%`, `M3 ≥ 90%`, `M4 ≤ 4 giờ`, đã chốt baseline `M1` và `M1 ≥ 50%`.<br>**Ngày 90:** `M2 ≥ 90%` và `M3 ≥ 90%` trong 4 tuần liên tiếp, `M4 ≤ 4 giờ`, `M1` không giảm so với ngày 60, có người vận hành lịch trực rõ ràng. | Tại **Gate 1 (ngày 30)** và **Gate 2 (ngày 60)** để tiếp tục pilot; chỉ chốt **duy trì chuẩn hóa** tại **Gate 3 (ngày 90)**. | **Ngày 30:** mở thử nghiệm sang mọi PR có code. **Ngày 60:** tiếp tục thử nghiệm. **Ngày 90:** áp dụng quy trình TO-BE làm chuẩn cho mọi PR có code của dự án. Ở mọi mốc: duy trì kiểm đếm `M2`, `M3` và xem lại mẫu 2 PR/tuần để chống quay lại thói quen tự merge. | Trưởng dự án | Gate kế tiếp; sau mốc 90 ngày thì định kỳ hằng tuần |

**Kết luận tại thời điểm lập dashboard (12/12/2026):** **SỬA (đề xuất có điều kiện — chưa khẳng định đạt).** Dữ liệu thật trên 19 PR ban đầu cho thấy `M2 = 0/19` và `M3 = 3/19` (riêng PR có Claude Code: `0/9` có review người, `2/9` merge khi CI đạt), đồng thời `M1` và `M4` chưa đo được vì chưa có review. Nhóm đề xuất giữ phạm vi thử trên các PR có Claude Code ở chặng 0–30 ngày để áp dụng can thiệp A1, A2, phỏng vấn xác nhận nguyên nhân và đo baseline trước khi quyết định mở rộng sang mọi PR ở Gate 1.
