# 17 · Phân tích video tham chiếu và phần AdOps HQ cần bổ sung
[Hồ sơ sản phẩm](../README.md) · [Công thức và đánh giá](18-measurement.md)

Nguồn do chủ sản phẩm cung cấp gồm [bài đăng trong nhóm SEA Talks](https://www.facebook.com/groups/kinhdoanhdna/permalink/1467684318681623/) và [video Facebook](https://www.facebook.com/61585672772768/videos/1697427655088129/). Căn cứ là nội dung bài đăng và các khung hình đã xem trong clip khoảng 11 giây. Không có tài khoản sản phẩm hoặc mã máy chủ. Không suy diễn lời thoại, quy tắc ẩn hoặc khả năng thực thi từ một nút trên màn hình.

## 1. Người xem làm được gì trong đoạn demo?

| Đoạn quan sát | Điều nhìn thấy | Điều chưa thể xác minh |
|---|---|---|
| Đầu clip | Giao diện AI Agency CRM, phòng chung, câu hỏi báo cáo ads hôm qua, thông báo điều phối và thẻ kết quả | Có thực sự gọi nhiều mô hình hay chỉ chạy một quy trình báo cáo |
| Khi cuộn báo cáo | Các dòng đánh dấu theo màu, nhận xét và nút thao tác dưới báo cáo | Tiêu chí xếp loại, dữ liệu thật hay mẫu, tác dụng sau khi bấm nút |
| Khung báo cáo hôm nay | Chi tiêu, số kết quả, chi phí/kết quả và số mục cần xử lý | Loại kết quả, mốc cập nhật, múi giờ, quy tắc quy đổi và nguyên nhân cảnh báo |
| Thanh điều hướng | Có mục quản lý bot, giao và duyệt việc, lịch, khách, đơn, sản phẩm | Chưa thấy thao tác tạo lịch, phân quyền, tạo đơn, thanh toán hoặc ghi dữ liệu quảng cáo |

Bài đăng giới thiệu marketing, content, web gắn pixel và lên đơn vận chuyển với mức chào 10 triệu đồng/tháng. Đây là mô tả bán hàng của bên đăng tại thời điểm xem. Chưa có bằng chứng về số khách, doanh thu, mức tiết kiệm hoặc độ chính xác. Không dùng mức chào làm căn cứ định giá AdOps HQ.

## 2. Kiểm tra lại số liệu đọc từ màn hình

Các số tiền sau được đọc gần đúng theo ký hiệu “tr” và “k”. Đơn vị tiền giả định để minh họa là VND. “Hôm nay” là thời điểm của bản ghi hình, không phải ngày mở tài liệu.

| Kỳ ghi trên clip | Chi hiển thị | Kết quả | Phép chia kiểm chứng | Số hiển thị gần đúng | Mục cần xử lý |
|---|---:|---:|---:|---:|---:|
| Hôm qua | 51,10 triệu | 437 | 51.100.000 / 437 ≈ 116.934 | 116,9 nghìn | 2 |
| Hôm nay | 28,97 triệu | 219 | 28.970.000 / 219 ≈ 132.283 | 132,3 nghìn | 6 |

Phép chia phù hợp sau làm tròn. Chi phí mỗi kết quả của hai thẻ chênh khoảng +13,1% khi lấy hôm qua làm gốc. **Chưa đủ để kết luận quảng cáo hôm nay kém hơn.** Không rõ hai kỳ có cùng số giờ, tài khoản, loại kết quả hoặc cửa sổ ghi nhận. Chưa thể suy ra 219 đơn, CPQC, ROAS, lợi nhuận hay lý do có 6 mục cần xử lý từ ba số trên.

## 3. Thực hiện lại luồng theo nghiệp vụ của mình

| Bước | Hành vi cần có | Phần bổ sung để dùng thật |
|---|---|---|
| 1. Nhập “Báo cáo ads hôm nay” | Xác định doanh nghiệp, shop, kỳ, quyền và ngày chốt | Nếu chỉ có số hôm qua, hiển thị mốc cuối, cho chọn xem kỳ đã chốt. Không đổi kỳ âm thầm |
| 2. Điều phối | Hiển thị đang kiểm tra nguồn, đang tổng hợp, hoàn tất hoặc thiếu nguồn | Mỗi bước gắn runId và công cụ thực sự được gọi. Người dùng có thể hủy |
| 3. Trả thẻ | Chi, loại kết quả cụ thể, chi phí mỗi kết quả và số ngoại lệ | Nếu chỉ có đơn POS, đổi nhãn thành đơn hợp lệ và chi phí/đơn. Cho mở công thức, nguồn và thời điểm |
| 4. Phân tích | Sắp theo mức cần xử lý, số tiền có liên quan và hạn | Tách lỗi dữ liệu, rủi ro chi và cơ hội thử nghiệm. Nhãn có chữ và biểu tượng, không chỉ dùng màu |
| 5. Xử lý | Mở chi tiết, giao việc, yêu cầu hỗ trợ, đặt nhắc đo lại | Mỗi nút có quyền, người nhận, hạn và lịch sử. R1 không có nút tắt hay tăng tiền thật |
| 6. Đóng vòng | Nhân viên trả bằng chứng, người duyệt đóng hoặc trả lại | Báo cáo kỳ sau liên kết với quyết định, nêu kết quả, mức chắc chắn và phần chưa kết luận |

Giá trị đề xuất cho chủ shop là xem đúng ngoại lệ cần mình quyết định. Giá trị cho nhân viên là nhận được dữ liệu, thứ tự kiểm tra và đầu mối hỗ trợ ngay trên thẻ. Không buộc nhân viên phải gõ câu hỏi mỗi lần vào ứng dụng.

## 4. Cách nghiệm thu theo clip

- V01 — Dùng hai bộ số ở bảng trên với cùng loại kết quả giả định. Thẻ hiển thị 116,9 nghìn và 132,3 nghìn. Không dùng số đã rút gọn để tính tiếp.
- V02 — Trộn hội thoại và đơn mua trong cùng danh sách. Tách thẻ theo loại hoặc yêu cầu chọn. Không cộng chung thành kết quả.
- V03 — Thiếu giờ chốt, ẩn phần trăm so sánh theo ngày, nêu lý do. Khi có cùng khoảng giờ và cùng định nghĩa thì mới tính lại.
- V04 — Phát sinh 6 ngoại lệ chưa xử lý cho người có quyền. Bấm số 6 mở đủ 6 mã riêng biệt của cùng phiên bản. Một nhân viên chỉ thấy 2 mã được cấp thì cả thẻ và danh sách đều là 2. Không đặt sẵn số 6 từ clip.
- V05 — Bấm giao việc hai lần chỉ phát một việc. Mở lại câu trả lời cũ sau điều chỉnh đơn phải thấy cảnh báo có bản mới.
- V06 — Thiếu kết nối kênh quảng cáo, nguồn CMS vẫn có chi theo người. Phản hồi ở cấp người và ghi rõ dữ liệu còn thiếu để xem theo chiến dịch.

Phần chưa quan sát trong clip như quản lý nhiều khách hàng, quyền AI, đối soát hoàn hàng, giới hạn ngân sách và chi phí mô hình là thiết kế bổ sung của AdOps HQ.
