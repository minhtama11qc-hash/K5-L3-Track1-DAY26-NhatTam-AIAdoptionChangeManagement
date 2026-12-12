# Dashboard Hành Động v2 · Trợ lý code AI trong nhóm dự án phần mềm

> **Trạng thái: bản nháp.** Chỗ ghi `[XÁC NHẬN]` cần nhóm kiểm tra lại. Xóa nhãn và dòng ghi chú này trước khi nộp.

## 1. Phạm vi

### 1.1 Công cụ, người dùng và mục tiêu công việc

| Mục | Nội dung |
|---|---|
| Công cụ AI | Claude Code, chỉ xét chức năng sinh, sửa và giải thích code |
| Nhóm người dùng chính | Học viên viết code trong một nhóm dự án phần mềm 5 người |
| Bối cảnh quan sát | Nhóm NhatTam (2 người, lab K5-L3-Track 1) phân tích lịch sử pull request (PR) của dự án. Kỳ quan sát: PR được merge từ 20/11/2026 đến 09/12/2026 |
| Quan hệ với dự án | Một thành viên NhatTam cũng viết code trong dự án. Dữ liệu được phép dùng ở dạng ẩn danh |
| Người review | Quy định của dự án yêu cầu một người khác người viết duyệt PR. Trong kỳ quan sát, chưa có review của người được ghi lại ở ca nào; chỉ có bot nhận xét tự động |
| Người thực hiện merge | Chính người mở PR hoặc một thành viên khác |
| Người quyết định quy trình merge | Trưởng dự án `[XÁC NHẬN]` |
| Người chịu trách nhiệm dữ liệu | Trưởng dự án: quản lý quyền truy cập repo và khóa API `[XÁC NHẬN]` |
| Người nhận ca chuyển cấp | Trưởng dự án `[XÁC NHẬN]` |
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

*Người B phụ trách, chưa viết.*

### 2.2 Nguyên nhân gốc

*Bản đề xuất của người A, dùng làm căn cứ thiết kế. Hai người chốt lại sau khi quét năm vùng và phỏng vấn.*

Dự án đã có quy định: không đẩy thẳng lên nhánh chính, mỗi PR cần kiểm tra tự động (CI) đạt và một người khác duyệt. Vì vậy vấn đề không phải là thiếu quy định, mà là quy định không được giữ ở thời điểm merge.

| Mã | Nguyên nhân gốc | Bằng chứng (19 PR có code, merge từ 20/11 đến 09/12/2026) | Chỗ chưa chắc |
|---|---|---|---|
| **A1** | Không có cơ chế giữ quy định duyệt: người viết tự merge được, và phần lớn PR không có người review được chỉ định | Quy định có từ 19/11, trước kỳ quan sát, nhưng 0/19 PR có review của người. Chỉ 3/19 PR được chỉ định người review trên GitHub. Bảng phân công reviewer chỉ lập cho 16 PR dự kiến ban đầu, hạn đến 22/11, và cả các PR trong giai đoạn đó cũng không có review. Hai nhánh chung không bật bảo vệ nhánh | Có thể nhóm đã xem code qua chat. Có thể áp lực hạn nộp cũng góp phần. Cần phỏng vấn |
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

**Giới hạn khi triển khai:** gói GitHub hiện tại của dự án không cho đặt quy tắc chặn merge trên repo riêng tư. Vì vậy can thiệp A1 dựa vào phân công và kiểm đếm hằng tuần, không dựa vào khóa kỹ thuật. Nếu sau này nâng gói, bật bảo vệ nhánh là việc hỗ trợ thêm.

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
| **Trước khi AI xử lý** | Không đưa khóa API, dữ liệu cá nhân hoặc dữ liệu thật cho AI. Phần việc phải có tiêu chí hoàn thành; chưa có thì chưa giao cho AI | Người viết; trưởng dự án quản lý quyền truy cập | Số PR bị trả lại vì thiếu yêu cầu; số sự cố lộ dữ liệu, mục tiêu là 0 |
| **Khi có đầu ra AI** | CI đạt, một người khác duyệt, người viết giải thích được phần AI viết. Thiếu một điều kiện thì không merge | Người review | M1, M2, M3 |
| **Sau khi dùng đầu ra** | Mỗi tuần trưởng dự án đếm PR thiếu duyệt hoặc thiếu CI, và xem lại 2 PR đã merge có AI hỗ trợ. Lỗi được ghi kèm PR gây ra lỗi | Trưởng dự án | Số lỗi lọt vào nhánh chung, thời gian từ lúc báo đến lúc đóng |

**Khi lỗi lặp lại:** nếu cùng một loại lỗi từ code AI xuất hiện hai lần trong 30 ngày, tạm ngừng dùng AI cho loại việc đó, làm thủ công, và chỉ mở lại khi đã có test chặn lỗi này.

## 6. Lộ trình 30–60–90 ngày

Ngày 0 là ngày trưởng dự án đồng ý thử nghiệm. Các ngưỡng dưới đây là **đề xuất, chưa phải kết quả**; người B chốt lại theo Khối B.

| Chặng | Việc phải xong | Người phụ trách | Dữ liệu cần xem | Điều kiện qua mốc | Nếu không qua |
|---|---|---|---|---|---|
| **0–30 ngày** · Đặt nền và thử nhỏ | Phỏng vấn để xác nhận A1, A2. Cập nhật mẫu PR, lập lịch trực review, cho CI chạy trên cả hai nhánh. Thử trước với PR có Claude Code | Trưởng dự án; người phụ trách CI lo phần CI | M2, M3 của các PR thử; nội dung phỏng vấn | Mọi PR thử có người review được chỉ định; M2 ≥ 80%; CI hiện kết quả trên cả hai nhánh | M2 thấp: hỏi lý do từng PR bị bỏ qua, chỉnh lịch trực, thử lại 2 tuần. Phỏng vấn bác bỏ A1: quay lại chẩn đoán |
| **31–60 ngày** · Kiểm chất lượng và thói quen | Áp dụng cho mọi PR có code. Xem lại mẫu 2 PR mỗi tuần. Sửa điểm gây chậm | Trưởng dự án; người review trong lịch trực | M1, M2, M3, M4; số lỗi lọt | M2 và M3 ≥ 90%; M4 trong 4 giờ; đã có baseline cho M1 | Chậm nhưng chất lượng tốt: chia nhỏ PR, thêm người dự phòng. Review chỉ làm cho có: giảm số PR mỗi người, người review ghi rõ đã kiểm gì |
| **61–90 ngày** · Quyết định duy trì | So sánh với 19 PR ban đầu. Chốt người vận hành lịch trực và quy trình bàn giao khi đổi người | Trưởng dự án quyết định; người B trình số liệu | Toàn bộ M1–M4; số lỗi lọt; ý kiến thành viên | Giữ M2 và M3 ≥ 90% trong 4 tuần liên tiếp; M1 không giảm so với chặng trước; có người vận hành | Giữ phạm vi thử và sửa, hoặc dừng dùng AI cho loại việc có lỗi lặp lại và làm thủ công |

## 7. Khối B · Đo lường và quyết định

*Người B phụ trách, chưa viết. Dùng các mã M1–M4 ở mục 3.3.*

## 8. Luật quyết định Tiếp tục / Sửa / Dừng

*Người B phụ trách, chưa viết.*
