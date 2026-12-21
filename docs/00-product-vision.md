# 00 · Mục đích và cách đo giá trị
[Hồ sơ sản phẩm](../README.md) · [Khảo sát](04-poscake.md)

## Bài toán cần giải quyết

Một đội chạy quảng cáo có thể biết số tiền đã chi trên nền tảng nhưng phải chờ số đơn ở POS, điều chỉnh đơn hủy, xác minh UTM và hỏi từng người đã làm gì. Khi người phụ trách đổi ca, lý do tăng giảm ngân sách thường nằm trong tin nhắn. Chủ doanh nghiệp khó phân biệt quảng cáo có vấn đề với dữ liệu cập nhật trễ. Đây là giả thuyết cần kiểm chứng tại từng khách.

**Sản phẩm bán cho người chịu trách nhiệm ngân sách, được dùng hàng ngày bởi đội chạy ads.** Giá trị của AI nằm ở việc đọc số liệu đúng phạm vi, giải thích phần còn thiếu, soạn đề xuất và giữ ngữ cảnh khi chuyển người. Rust chịu trách nhiệm số học, quy tắc và quyền. Người phụ trách quyết định hành động.

| Người dùng | Khi nào họ mở sản phẩm | Kết quả có thể kiểm tra |
|---|---|---|
| Nhân viên chạy ads | Nhận ca, chuẩn bị chiến dịch, có cảnh báo, xin nội dung | Biết mục tiêu, nguồn số, thứ tự việc, ai hỗ trợ và thời điểm kiểm tra lại |
| Trưởng nhóm | Giao chỉ tiêu, duyệt ngoại lệ, chuyển ca | Có người nhận việc và bằng chứng trước khi đóng |
| Chủ doanh nghiệp | Xem kết quả theo shop, duyệt thay đổi vượt quyền | Biết khoản nào đã đối soát, khoản nào chưa giải thích và người xử lý |
| Kế toán hoặc vận hành | Chốt chi theo kỳ, xử lý đơn hoàn | Có bảng chênh lệch theo nguồn và phiên bản tính lại |

## Đâu là khách hàng phù hợp?

Ưu tiên đội có từ hai người cần bàn giao, một nguồn chi lặp lại, báo cáo POS đối chứng và người có thẩm quyền nghiệm thu. Nếu chỉ cần nhập số một tháng một lần, đề xuất bộ báo cáo đơn giản. Nếu khách cần tự tắt ads ngay nhưng không cấp API, không chào bán chức năng đó. Nếu khách đã có hệ thống tự động tương đương, yêu cầu họ chỉ ra khoảng trống trước khi tích hợp.

## Thước đo thành công

Chọn một nhóm, cố định shop, nguồn, múi giờ và cách đếm. Đo ít nhất một chu kỳ làm việc trước và sau thay đổi. Loại ngày thiếu nguồn khỏi so sánh hiệu suất nhưng phải báo riêng số ngày bị loại.

| Chỉ số | Công thức hoặc cách ghi | Mốc đề xuất để thương lượng |
|---|---|---|
| Thời gian tổng hợp | Trung vị số phút từ lúc đủ nguồn đến khi trưởng nhóm nhận báo cáo, ghi riêng phút thao tác tay | Giảm 30% so với kỳ gốc |
| Tỷ lệ ngoại lệ xử lý đúng hạn | Việc hoàn tất có xác nhận trước hạn / toàn bộ việc đến hạn, gồm cả việc chưa đóng | Ít nhất 90% |
| Chất lượng cảnh báo | Số bị bác vì sai dữ liệu / số đã phân loại. Ghi riêng chưa duyệt và lý do nghiệp vụ | Không quá 5% sau kỳ hiệu chỉnh |
| Khả năng truy vết | Nhận định định lượng có số nguồn khớp / toàn bộ nhận định định lượng | 100% trong bộ nghiệm thu |
| An toàn | Số lộ dữ liệu, thao tác ngoài quyền, lần chi vượt trần AI | 0, bất kỳ vi phạm nào cũng chặn mở rộng |

Mẫu số bằng 0 thì ghi chưa đánh giá. Phải công bố cả số đếm lẫn tỷ lệ. Không quy doanh thu tăng cho AI nếu chưa kiểm soát mùa vụ, ngân sách, thay đổi sản phẩm và phương pháp đo.

## Từ nhu cầu đến quyết định đầu tư

Ví dụ giả lập, 4 nhân viên tiết kiệm 20 phút mỗi ngày trong 24 ngày tạo ra 32 giờ làm việc khả dụng. Ở mức chi phí giả định 100.000 đồng/giờ, giá trị thời gian là 3,2 triệu đồng/tháng. Đây chưa phải tiền mặt tiết kiệm được. So với tổng phí phần mềm, thời gian học và chi phí tích hợp phân bổ để đánh giá khả năng gia hạn.

Sau kỳ đầu, tiếp tục nếu số liệu đối chứng đạt, người trực có dùng và có giá trị đo được. Nếu sai số chủ yếu ở UTM, sửa khâu thu thập. Nếu cảnh báo đúng nhưng không ai nhận, sửa phân công và lịch trực. Chỉ đầu tư thêm tự động hóa sau khi xác định được bước còn tốn công.
