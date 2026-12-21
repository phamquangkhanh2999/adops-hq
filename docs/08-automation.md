# 08 · Lịch, quy tắc và xử lý cảnh báo
[Hồ sơ sản phẩm](../README.md) · [Ca làm việc](16-media-buyer.md)

## Hợp đồng một quy tắc

Mỗi phiên bản có chủ sở hữu, org, shop, đối tượng, loại nguồn, kỳ, điều kiện đủ dữ liệu, công thức, ngưỡng, độ trễ cho phép, thời gian chờ ghi nhận, số kỳ liên tiếp, độ ưu tiên, khoảng im lặng, người nhận, giờ trực, hạn, hành động và ngày hiệu lực. Khi thiếu người nhận hợp lệ, chuyển hàng đợi quản lý. Phiên bản mới áp dụng từ thời điểm đã duyệt.

Các số dưới đây là dữ liệu giả định để viết test. Khách phải duyệt cấu hình trước khi phát thông báo thực.

| Luật | Điều kiện | Kết quả và trường hợp chặn |
|---|---|---|
| A01 · Thiếu nguồn R1 | Đến giờ chốt + dung sai mà chi hoặc POS chưa đủ | Báo người nhập, đánh dấu quá hạn. Khóa A02–A03 trong phạm vi ảnh hưởng |
| A02 · Chi chưa có doanh thu R1 | Chi ≥ 500.000 VND, doanh thu bằng 0, đủ dữ liệu và hết chờ | Kiểm tra đơn chưa gắn mã trước. Có mơ hồ thì tạo việc đối soát, không quy lỗi camp |
| A03 · Tỷ lệ cao R1 | Doanh thu dương, chi đạt sàn đã cấu hình, chi × 100 > ngưỡng × doanh thu | Nêu mức vượt theo điểm phần trăm và số nền. Đúng ngưỡng thì không cảnh báo |
| A04 · Việc trễ R1 | Chưa đóng và qua hạn | Báo người nhận một lần, sau thời gian leo thang báo trưởng ca. Không lặp sau mỗi lần quét |
| A05 · Đổi số R1 | Snapshot làm căn cứ đã bị thay thế | Hết hiệu lực phiếu chưa duyệt, giữ lịch sử phiếu đã duyệt, báo người đang làm |
| A06 · Chi nhanh R2 | Mức kỳ vọng > 0, chi vượt 15% so với tiến độ hai khoảng hoàn tất liên tiếp | Cần kế hoạch theo giờ, loại ngân sách đúng, đủ nguồn. Chỉ đề xuất kiểm tra |
| A07 · Giảm hiệu quả nội dung R2 | CTR liên kết giảm ít nhất 20% tương đối, tần suất tăng, hai kỳ đủ mẫu cùng phân đoạn | Soạn brief thử nghiệm, ghi rõ giả thuyết và khả năng nhiễu |
| A08 · Trần chi R1/R2 | Nguồn chi và hạn mức đã xác minh cùng kỳ, phạm vi và loại tiền. Chi bằng trần thì báo đã chạm, lớn hơn thì báo vượt | Độc lập với POS và thời gian chờ đơn. R1 xét ngày đã chốt, R2 chỉ xét trong ngày khi nguồn chi đủ mới. Không tự thay ngân sách |

Nếu trần chưa thiết lập, bỏ qua A08 và báo thiếu cấu hình trong thiết lập. Không hiểu giá trị thiếu là trần 0. Trần 0 đã được duyệt có nghĩa cấm chi, chỉ báo khi có chi dương. Khi từ chạm chuyển sang vượt, cập nhật mức nghiêm trọng trong cùng chuỗi. Không dùng số chi tổng cấp người để so một shop.

## Chu kỳ mẫu theo giờ địa phương

1. 07:00 kiểm tra ngày D−1. Nếu có lỗi dữ liệu, hiển thị trạng thái từng nguồn và việc cần bổ sung. Chỉ phát chỉ số cho phạm vi đã đủ.
2. Khi có phiên bản hợp lệ, đánh giá quy tắc một lần theo đối tượng. Thông báo trong ứng dụng kèm liên kết về snapshot. Nếu đã phát bản tạm, gắn bản thay thế cùng chuỗi.
3. 09:00 nhắc người chịu trách nhiệm các việc sắp đến hạn. Nhắc theo lịch trực, có người dự phòng khi nghỉ. Không gửi theo thông tin liên hệ cũ sau khi thay thành viên.
4. Cuối ca tạo bản nháp bàn giao. Chỉ người giao xác nhận gửi và người nhận xác nhận nhận. Lưu lần chạy thực tế, thời điểm dự kiến tiếp theo và lý do nếu bỏ qua.

Lịch lưu múi giờ IANA và giờ tường, chuyển từng lần chạy sang UTC. Giờ không tồn tại khi đổi giờ mùa hè thì chạy tại phút hợp lệ kế tiếp. Giờ lặp chỉ chạy lần đầu. Khi dịch vụ hoạt động lại, xử lý bù các kỳ thiếu theo thứ tự và gom thông báo cũ. Không thực thi bù lệnh chi tiền.

## Chống trùng và quản lý vòng đời

- Khóa lần chạy gồm doanh nghiệp, lịch và mốc dự kiến. Khóa đánh giá gồm phiên bản quy tắc, đối tượng, kỳ và snapshot. Khóa cảnh báo logic gồm doanh nghiệp, mã quy tắc, đối tượng và kỳ. Bản sửa số làm tăng phiên bản trong cùng chuỗi.
- Cảnh báo mở → đã nhận → đang xử lý → đã xác minh hoặc bị bác có lý do. Hết điều kiện khi đang làm thì gắn “số liệu đã thay đổi”, giữ trách nhiệm xác minh. Tạm ẩn cần thời điểm hiện lại và lý do. Không tạm ẩn lỗi quyền hoặc rò dữ liệu.
- Ghi cảnh báo và outbox cùng giao dịch. Kiểm tra quyền người nhận lúc phát. Khi retry, đối chiếu mã giao hàng. Quá số lần cho phép chuyển hàng đợi lỗi, quản trị có thể phát lại có kiểm soát.
- Trước khi bật, chạy quy tắc trên lịch sử được phép, đếm số thông báo/ngày, gộp theo người và so với quyết định chuyên viên. Chế độ xem trước không gửi, không tính vào KPI. Người duyệt thấy chênh lệch giữa hai phiên bản trước khi bật.

## Kiểm thử biên

| Dữ liệu | Kỳ vọng |
|---|---|
| Chi 499.999 và 500.000, doanh thu 0, đủ nguồn | Chỉ dòng thứ hai kích hoạt A02 |
| Doanh thu 10 triệu, chi 3 triệu và 3.000.001, ngưỡng 30%, đã đạt sàn | Chỉ dòng thứ hai kích hoạt A03, dù cùng làm tròn 30,0% |
| Cùng lô được chạy lại ba lần, hai worker cùng nhận | Một cảnh báo logic và tối đa một thông báo cho mỗi sự kiện và người nhận |
| Thiếu nguồn rồi bổ sung sau giờ chốt | A01 được cập nhật, chỉ khi đủ mới xét A02–A03 |
| Chi cao một khoảng rồi bình thường | A06 không kích hoạt. Khoảng thiếu làm gián đoạn chuỗi |
| Người duyệt rời nhóm trước giờ gửi | Gán lại theo quyền hiện tại, không tiết lộ số liệu qua thông báo cũ |
