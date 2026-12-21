# 14 · Kế hoạch triển khai và điều kiện phát hành
[Hồ sơ sản phẩm](../README.md) · [Vận hành](03-launch.md)

Đây là backlog để ước lượng sau khi duyệt. Mỗi dòng cần người thực hiện, người nghiệm thu, dữ liệu kiểm thử và bằng chứng. Không ấn định ngày bàn giao khi chưa biết năng lực nhóm, quyền nguồn và tải khách.

## 1. Thứ tự triển khai R1

| ID | Việc bàn giao | Phụ thuộc | Người chịu trách nhiệm và bằng chứng đạt |
|---|---|---|---|
| P01 | Chốt D1–D3 và D6, ghi chủ sở hữu và hạn của D4–D5, D7–D10 | Phiếu 04 và tài liệu 21 | Chủ sản phẩm có biên bản, xác nhận phần chưa bán |
| P02 | Hợp đồng nguồn, định nghĩa công thức, quyền sử dụng dữ liệu | P01 | Dữ liệu chốt D9 với khách trước khi nhận dữ liệu thật. Nhóm kỹ thuật và đại diện khách đối chiếu ví dụ ở tài liệu 10 và 18, chốt báo cáo đối chứng |
| P03 | Kho ứng dụng, CI, môi trường riêng, OpenAPI, migration và log | P01 | Kỹ thuật chứng minh có thể tạo mới môi trường, khôi phục và quay lại phiên bản trước |
| P04 | Tổ chức, shop, thành viên, gói, phiên, audit, chính sách RLS | P03 | Backend và QA dùng hai doanh nghiệp, một thành viên kiêm nhiệm, kiểm tra cả API và worker |
| P05 | Giao diện khung, điều hướng, trạng thái và phân quyền | P03–P04 | Frontend kiểm tra đổi doanh nghiệp không giữ số liệu cũ, dùng được trên điện thoại |
| P06 | Nhập tệp và bộ kết nối đã chốt, chuẩn hóa, đối soát, snapshot | P02, P04 | Dữ liệu chạy lô lặp, lô sai và sửa đơn muộn, đối chiếu báo cáo gốc |
| P07 | Bảng điều hành, báo cáo và truy vết | P05–P06 | QA xác nhận U01, U02, M01–M05, C01–C04, C07 và báo cáo thiếu nguồn |
| P08 | Kế hoạch, checklist, ca, giao việc, phê duyệt và lịch | P07 | Marketing diễn tập MB01–MB06 theo khả năng R1, U03–U05, U08, A01–A05, A08, C05–C06, C08 |
| P09 | Kho kiến thức, công cụ AI, SSE, ngân sách và giới hạn | P04, P07, P08 | QA chạy bộ 07, G01–G03, G07, V01–V06, U06–U07, kiểm tra tắt AI vẫn dùng được |
| P10 | Kích hoạt gói, đối soát sử dụng, hỗ trợ, xuất và xóa | P04, P09 | Vận hành diễn tập một kỳ hóa đơn và kết thúc dịch vụ |
| P11 | Kiểm thử tải, khôi phục, kiểm tra quyền, chạy song song | P08–P10 | Chốt D10, chạy I01–I06 và kịch bản 21. Kỹ thuật và khách ký biên bản theo 03, danh sách sai lệch đã đóng |

P02 có thể dùng mẫu giả lập để chuẩn bị P06. D8 phải chốt trước khi kích hoạt tài khoản khách. P09 kiểm tra chế độ tắt bằng dữ liệu giả lập nếu chưa duyệt D7. Trạng thái đó không đủ nghiệm thu tính năng AI. Nếu khách chưa bật AI, nghiệm thu riêng luồng quy tắc theo hợp đồng và đánh dấu phần AI chưa đạt nghiệm thu thực tế. MB04 là bài tính R2. R1 chỉ cần chứng minh không hiện theo giờ khi thiếu nguồn. V01–V02 có thể chạy với dữ liệu hợp đồng tổng hợp, không dùng kết quả này để khẳng định đã kết nối Meta.

## 2. Lát cắt đầu tiên sau khi duyệt

Sau P01–P05, chọn một doanh nghiệp kiểm thử và một doanh nghiệp đối chứng. Nhập CSV từ [10](10-integrations.md), xác minh số tổng, trạng thái chưa khớp, sửa đơn và kiểm tra phiên bản mới. Mở từ tổng quan đến một cảnh báo, giao cho người có quyền, xác nhận hoàn thành và xem audit. Người thuộc doanh nghiệp kia không được thấy cả tên, số đếm và tệp. Hoàn thành luồng bằng quy tắc trước khi gắn trợ lý.

### Bàn giao kỹ thuật cho từng hạng mục

- Frontend ghi route, trạng thái loading/empty/error/partial/forbidden, Query key, invalidation, keyboard và giao diện di động.
- Backend ghi schema request/response, kiểm tra quyền, mã lỗi, tác động, khóa idempotency, event, log đã lọc và cách rollback.
- Dữ liệu ghi grain, khóa nguồn, tiền tệ, mốc chốt, quy tắc trùng và phép cộng đối chứng. Chuyển đổi schema có migration và cách đọc bản cũ.
- QA đính kèm dữ liệu giả lập hoặc đã được phép, kết quả kỳ vọng và thực tế, người kiểm, ngày, phiên bản và lỗi còn mở.
- Vận hành ghi báo động, người trực, cách tắt tính năng và quy trình xử lý khi phụ thuộc ngoài lỗi.

## 3. Mốc sau R1

| Mốc | Thử nhỏ nhất | Điều kiện mở rộng |
|---|---|---|
| R2.1 | Một tài khoản quảng cáo được phép, chỉ đọc, đo độ trễ và đối chiếu theo ngày | Đủ mã, thời gian, số liệu, kiểm thử mất quyền và đổi token |
| R2.2 | So cùng giờ, pacing, A06–A07, MB04 và brief creative | Đã kiểm tra lịch ngân sách, mẫu tối thiểu và tỷ lệ cảnh báo sai với người trực |
| R2.3 | Tạo bản nháp từ tài liệu đã duyệt cho một thị trường | Kiểm soát quyền tài sản, bản địa hóa, hạn mức và quy trình thu hồi |
| R3 | Một loại thay đổi được khách ký riêng, từ mô phỏng đến một phạm vi nhỏ | Thử thay đổi đồng thời, cấp quyền hết hạn, mất phản hồi, đối soát trạng thái và dừng khẩn theo 15 |

## 4. Khi nào phải hoãn?

Hoãn phạm vi bị ảnh hưởng khi chưa được phép truy cập, chưa thống nhất cách tính, lệch số chưa giải thích hoặc không thể xác minh mức chi tiết. Hoãn toàn hệ thống khi lộ dữ liệu chéo, vượt quyền, lỗi phục hồi hoặc không thể chặn chi phí. Tính năng sau cờ phải tắt ở cả giao diện, API và worker. Không coi kiểm thử giao diện là bằng chứng tích hợp thật.

**Mẫu quyết định phát hành** — Phiên bản ____ · Mốc ____ · Tập khách ____ · Nguồn và thời gian đối chứng ____ · Các test đạt/chưa đạt ____ · Chi phí đo được ____ · Phương án quay lui ____ · Người trực ____ · Đại diện khách ____ · Quyết định mở/hoãn ____.
