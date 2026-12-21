# 13 · Thiết kế tương tác và hợp đồng màn hình
[Hồ sơ sản phẩm](../README.md) · [Kiến trúc](02-engineering.md) · [Ca của tôi](16-media-buyer.md)

## 1. Điều hướng theo công việc

Sau đăng nhập, nếu có nhiều doanh nghiệp thì chọn doanh nghiệp. Chủ doanh nghiệp vào Tổng quan, nhân viên vào Ca của tôi, trưởng nhóm vào Cần xử lý. Đường dẫn được chia sẻ hợp lệ mở đúng mục tiêu sau xác thực. Không tự chuyển sang doanh nghiệp khác để tìm đối tượng khi gặp lỗi quyền.

Mọi đường dẫn dưới đây nằm trong /w/$orgId. Header cố định gồm doanh nghiệp, shop, khoảng ngày, múi giờ, trạng thái nguồn, việc chờ và tài khoản. Bộ lọc không hỗ trợ ở trang hiện tại phải ẩn hoặc giải thích. Sidebar dùng nhóm Điều hành, Quảng cáo, Dữ liệu và Cài đặt.

| Đường dẫn | Khu vực chính và hành động | Dữ liệu cần tải |
|---|---|---|
| /overview | Doanh thu hợp lệ, chi, CPQC, số ngoại lệ, xu hướng, danh sách cần quyết định | Snapshot tổng, trạng thái nguồn, việc chờ theo quyền |
| /my-shift | Nhận ca, kiểm tra kế hoạch, việc ưu tiên, yêu cầu hỗ trợ, bàn giao | Ca, kế hoạch, checklist và việc thuộc người trực |
| /plans/$planId | Mã nhận diện, ngân sách, lịch, phiên bản creative, UTM và kiểm tra trước chạy | Kế hoạch, mapping, phạm vi cấp quyền, lịch sử |
| /reports | Bảng phân tích và chọn nhóm, xuất dữ liệu, mở chứng cứ | Tổng riêng toàn phạm vi, trang dữ liệu và danh sách mức chi tiết có thể dùng |
| /reviews và /reviews/$reviewId | So sánh, bằng chứng, hạn, người nhận, duyệt giao việc hoặc từ chối | Đề xuất, quyền hiện tại, phiên bản nguồn và người có thể nhận |
| /tasks | Lọc theo người, hạn, trạng thái, phản hồi và yêu cầu xác nhận | Việc, lịch sử và bằng chứng trong phạm vi |
| /assistant | Hội thoại theo phạm vi, câu hỏi gợi ý, thẻ báo cáo và liên kết | Hội thoại, run, SSE và nguồn có quyền xem |
| /connections | Thêm nguồn, xem trước tệp, chênh lệch, chạy lại lô và thu hồi | Capabilities, tình trạng kết nối, thời gian, mã lỗi |
| /schedules và /rules | Xem lịch kế tiếp, cấu hình, dự kiến số cảnh báo, tạm dừng | Phiên bản chính sách và người nhận |
| /knowledge | Nhập SOP, so bản sửa, duyệt, ngày hết hạn | Tài liệu, phiên bản và shop được chia sẻ |
| /settings | Thành viên, quyền, gói, mức dùng, khóa AI, nhật ký | Từng tab tải riêng, ẩn trường bí mật |
| /creative · R2 | Brief, thư viện, so sánh biến thể, duyệt, kết quả | Asset có quyền, chi phí và mốc đo |

## 2. Bố cục ưu tiên

**Ca của tôi trên desktop**

| Trái · khoảng 2/3 | Phải · khoảng 1/3 |
|---|---|
| Trạng thái nguồn, ngày, mức chi đã biết và phần còn lại | Người giao ca, giờ nhận, hạn gần nhất |
| Danh sách việc theo ưu tiên, phạm vi, số tiền và chủ sở hữu | Bằng chứng việc được chọn, công thức, điều cần xác minh |
| Lịch sử thay đổi và mốc đo lại | Nút nhận việc, xin hỗ trợ hoặc gửi duyệt |

**Trên điện thoại** — Hiện trạng thái nguồn và việc đến hạn trước. Thẻ chiến dịch có tên, mã ngắn, chi, chỉ số mục tiêu và tình trạng bằng chữ. Bấm mở Drawer toàn màn hình, nút xác nhận đặt cuối nội dung. Không hiển thị nút duyệt hàng loạt trên danh sách thu gọn. Cảnh báo khi rời biểu mẫu có thay đổi chưa lưu.

**Chi tiết quyết định** — Đầu trang có đối tượng, thời gian, nguồn và phiên bản. Tiếp đến là số nền, lý do, dữ liệu thiếu, dự thảo, người nhận và thời hạn. Nút R1 ghi “Duyệt và giao việc nội bộ”. Hiện câu “Bước này không thay đổi quảng cáo”. Nút xác nhận bị khóa trong khi gửi. Khi nhận 409, giữ ghi chú người dùng và hiển thị dữ liệu đã đổi để họ quyết định lại.

## 3. Ánh xạ Ant Design và TanStack

- ConfigProvider đặt tiếng Việt, token màu và cỡ chữ. Form + DatePicker cho kỳ, Select có tìm kiếm cho shop trong quyền, Table dùng ID ổn định, Tooltip mở giải thích và Drawer xem nguồn. Dùng Alert có chữ cho dữ liệu trễ. Modal cần đưa focus về nút ban đầu sau khi đóng.
- Router xác thực search params từ đường dẫn trước khi truy vấn. Ví dụ /w/T1/reports?from=2026-12-01&to=2026-12-20&groupBy=owner. Quy ước ngày cuối bao gồm cả ngày trên giao diện. Backend đổi thành khoảng nửa mở kết thúc đầu ngày kế tiếp theo múi giờ nghiệp vụ.
- Query dùng khóa ở [02](02-engineering.md). Chuyển bộ lọc đặt lại con trỏ và hủy yêu cầu cũ. Khi thêm quyết định tải lại review, số đếm và việc liên quan. Không gửi trùng từ loader và component. Báo cáo cũ chỉ được giữ trong khi làm mới nếu đúng phạm vi.
- Tác vụ dài như export hoặc import hiện trạng thái công việc. Khi người dùng trở lại, đọc trạng thái từ server. Không giữ tệp nhạy cảm trong localStorage. Khi xuất, hiển thị bộ lọc và số dòng trước khi xác nhận.

## 4. Trạng thái và thông báo

| Tình trạng | Câu chữ đề xuất | Hành động |
|---|---|---|
| Chưa thiết lập | Chưa có nguồn đơn cho shop này | Kết nối hoặc liên hệ quản trị |
| Có dữ liệu nhưng chưa đủ | Đã nhận chi phí của 3/4 người. Chưa tính CPQC toàn nhóm | Xem phần thiếu |
| Đã đủ và không có dòng | Không phát sinh đơn hợp lệ trong kỳ | Đổi kỳ hoặc xem tiêu chí |
| Nguồn trễ | Đang xem bản chốt lúc 08:15 ngày đã chọn | Xem trạng thái hoặc yêu cầu đồng bộ |
| Không đủ quyền | Bạn không có quyền xem nội dung này | Trở lại phạm vi được phép |
| AI không sẵn sàng | Chưa thể tạo nhận xét. Số liệu gốc vẫn có sẵn | Mở báo cáo |
| Phiên bản đã đổi | Số liệu đã thay đổi sau khi bạn mở đề xuất | Xem thay đổi và duyệt lại |

Kiểm thử ở chiều rộng 360, 768 và 1440 px. Kiểm tra bàn phím, phóng to 200%, nhãn trình đọc màn hình, tên tiếng Việt và tiếng Thái dài, tiền từ 0 đến hàng tỷ, phiên hết hạn giữa lúc duyệt, bấm quay lại, mạng chậm và hai tab mở khác doanh nghiệp. Kiểm tra số đếm theo đúng quyền ở cả menu, thẻ và danh sách.
