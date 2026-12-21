# AdOps HQ | 01 · Nghiệp vụ và trải nghiệm

[Hồ sơ sản phẩm](../README.md) · Đặc tả mục tiêu cho bản thương mại đầu tiên

## 1. Một ngày của người quản lý

Ví dụ minh họa cho một shop đã thống nhất chốt số theo ngày. Các giờ và ngưỡng sau có thể thay đổi theo doanh nghiệp.

1. 07:00 theo múi giờ shop, hệ thống kiểm tra dữ liệu hôm qua. Đơn đã cập nhật nhưng chi phí mới có 3/4 nhân viên. Báo cáo ghi “Thiếu chi phí của 1 nhân viên”, kèm người cần bổ sung. Tỷ lệ toàn shop tạm ẩn.
2. 07:20, tệp mới được đối soát. Báo cáo phiên bản 2 thay thế phiên bản 1 và giữ lịch sử. Chi 6,3 triệu trên doanh thu hợp lệ 15,4 triệu tương ứng 40,9%. Ngưỡng cấu hình là 30%.
3. Trưởng nhóm mở cảnh báo, xem nguồn và so với cùng kỳ. AI gợi ý kiểm tra đơn chưa gắn nguồn và giá quảng cáo. Chỉ nhận định về giá quảng cáo nếu có số liệu tương ứng.
4. Người duyệt chọn “Giao rà soát”, chọn nhân viên, hạn trả lời và yêu cầu bằng chứng. Nhân viên nhận việc, cập nhật kết quả. Trưởng nhóm xác nhận hoặc trả lại. Chủ doanh nghiệp chỉ nhận việc vượt quyền nhóm và bản tổng hợp.
5. Nếu chi phí được điều chỉnh khi đề xuất còn chờ, màn hình yêu cầu xem lại phiên bản mới. Khi kỳ sau có dữ liệu, hệ thống hiển thị kết quả trước và sau, tránh kết luận rằng một thay đổi đã gây ra toàn bộ chênh lệch.

Xem thêm [ca làm việc của nhân viên](16-media-buyer.md), [phân tích clip](17-video-analysis.md) và [từ điển chỉ số](18-measurement.md).

## 2. Vai trò và giới hạn

Mỗi thành viên có một vai trò theo doanh nghiệp và danh sách shop hoặc nhóm được cấp. Mọi màn hình, xuất tệp, tác vụ nền và câu trả lời AI cùng chịu một phạm vi.

| Vai trò | Phạm vi và quyền mặc định | Giới hạn |
|---|---|---|
| Quản trị dịch vụ | Tạo doanh nghiệp, kích hoạt gói, xem tình trạng tích hợp và mức sử dụng | Không đọc nội dung kinh doanh theo mặc định. Hỗ trợ đặc biệt cần khách duyệt, có thời hạn và nhật ký |
| Chủ doanh nghiệp | Quản lý thành viên, nguồn, chính sách, hạn mức, xuất dữ liệu, mọi shop thuộc doanh nghiệp | Chuyển quyền sở hữu cần xác thực lại và người nhận xác nhận |
| Trưởng nhóm | Xem số liệu, duyệt và giao việc trong nhóm được cấp | Không sửa gói, bí mật kết nối hoặc cấp quyền vượt phạm vi |
| Nhân viên marketing | Xem số liệu được giao, giải trình, cập nhật việc của mình | Không duyệt đề xuất do mình tạo hoặc xem nhóm khác |
| Người xem | Xem báo cáo trong phạm vi cho phép | Xuất dữ liệu cần quyền riêng. Không duyệt, sửa, giao việc |
| Tài khoản tích hợp | Đồng bộ đúng nguồn và shop đã cấp | Không đăng nhập giao diện hoặc nhận quyền chủ doanh nghiệp |

Khi một người thuộc hai doanh nghiệp, chuyển doanh nghiệp phải đóng luồng chat, bỏ lựa chọn cũ và kiểm tra quyền lại. Nếu người được giao nghỉ việc, đưa việc đang mở về hàng đợi của trưởng nhóm. Không cho xóa chủ sở hữu cuối cùng.

Xem [ma trận quyền và quy trình thu hồi](19-access-lifecycle.md). Trưởng nhóm có quyền duyệt không đồng nghĩa có quyền tự duyệt. Khi thiếu người thứ hai, giữ nháp và chuyển lên người có quyền độc lập.

## 3. Màn hình và tiêu chí hành vi

| Màn hình | Nội dung và thao tác chính | Tình huống cần xử lý |
|---|---|---|
| Thiết lập | Doanh nghiệp, tiền tệ, múi giờ, ngày chốt, shop, người quản lý, mời nhân sự | Chưa có kết nối thì hiện hướng dẫn, không tự chèn số mẫu |
| Tổng quan | Khoảng ngày, shop, nhóm, nguồn, số đơn hợp lệ, doanh thu, chi phí, CPQC, thời điểm đồng bộ và số việc trễ | So sánh hai kỳ đủ dữ liệu. Hôm nay ghi rõ tạm tính. Không cộng các loại tiền khác nhau |
| Phân tích | Bảng theo shop, nhân viên, sản phẩm hoặc chiến dịch. Mở chi tiết số liệu gốc, khoản chưa gắn nguồn, xuất theo bộ lọc | Chỉ mở chiều phân tích đủ dữ liệu. Bộ lọc không áp dụng được phải giải thích |
| Cần xử lý | Ưu tiên, lý do, số tiền, bằng chứng, người duyệt, hạn, giao việc, từ chối có lý do | Chặn đã duyệt, hết hạn hoặc số liệu thay đổi. Duyệt là tạo việc nội bộ |
| Công việc | Người nhận, hạn, lịch sử, ghi chú và liên kết bằng chứng nội bộ | Phân biệt quá hạn và trạng thái thực hiện. Cảnh báo trưởng nhóm nếu chưa có người nhận |
| Trợ lý | Câu hỏi tiếng Việt, phạm vi, thời gian, bảng số liệu và liên kết báo cáo có cùng bộ lọc | Hỏi lại khi thiếu shop hoặc kỳ. Nếu AI lỗi vẫn mở được báo cáo gốc |
| Lịch báo cáo | Giờ địa phương, ngày chạy, người nhận theo quyền, lần kế tiếp, lần cuối, tạm dừng | Người mất quyền bị loại trước khi phát. Nội dung gửi trong ứng dụng, không tự gửi ra ngoài |
| Nguồn dữ liệu | Kết nối, quyền, ngày cuối, nhập tệp, xem trước chênh lệch, chạy lại, thu hồi | Tách lỗi quyền, thiếu cột, đồng bộ chậm, chưa khớp và thực sự bằng 0 |
| Quản trị | Thành viên, cấu hình ngưỡng, ngân sách AI, nhật ký, gói, xuất và đóng tài khoản | Thay đổi chính sách có phiên bản và ngày hiệu lực, không viết lại lịch sử |

Trên điện thoại, ưu tiên việc cần duyệt, dấu thời gian và nút xem bằng chứng. Bảng lớn có chế độ danh sách. Phải dùng được bằng bàn phím, có chữ đi kèm màu trạng thái, hiển thị lỗi ngay cạnh trường nhập. Các thao tác mất dữ liệu phải nêu rõ đối tượng và hậu quả.

## 4. Nghiệp vụ báo cáo

| Chỉ số | Cách tính đã đề xuất | Khi nào chưa thể kết luận |
|---|---|---|
| Đơn hợp lệ | Đếm khóa đơn duy nhất thỏa điều kiện báo cáo doanh thu của nguồn đã ký | Đơn thiếu khóa hoặc thiếu trạng thái đưa vào đối soát |
| Doanh thu hợp lệ | Tổng giá trị VND của đơn hợp lệ theo kỳ tạo đơn, dùng quy tắc CMS đã chốt | Khác tiền đã thu. Không suy ra lợi nhuận khi thiếu giá vốn, hoàn, giao vận và chi phí khác |
| Chi phí quảng cáo | Tổng nguồn chi được chọn theo ngày và phạm vi, trừ phần trùng đã xác định | Thiếu người nộp, tệp trùng, đổi tiền chưa xác nhận hoặc không thể phân bổ theo shop |
| CPQC | 100 × tổng chi / tổng doanh thu hợp lệ cùng phạm vi | Mẫu số 0 hiển thị “Chưa có doanh thu”. Thiếu dữ liệu hiển thị “Chưa đủ dữ liệu” |
| Chi phí trên đơn | Tổng chi / số đơn hợp lệ cùng phạm vi | Không chia khi số đơn bằng 0 |
| Tỷ lệ khớp | Số đơn hợp lệ gắn duy nhất một chiến dịch / tổng đơn hợp lệ trong kỳ | Hiển thị cả số đơn, giá trị chưa khớp và tỷ lệ chi phí có mã chiến dịch. Chưa đủ điều kiện thì khóa đề xuất cấp chiến dịch |

Không lấy trung bình tỷ lệ của từng dòng. Làm tròn để hiển thị sau khi cộng. So ngưỡng trên số chưa làm tròn. Khi hiển thị có thể gây nhầm tại biên, cho xem thêm chữ số. Khoảng ngày tính theo múi giờ nguồn đã chốt. Khi gộp nhiều shop khác múi giờ, phải chọn quy tắc quy đổi hoặc hiển thị riêng.

**Ví dụ chính sách để review.** Cảnh báo CPQC khi vượt 30% và đạt sàn chi đã cấu hình. Nếu chi từ 500.000 đồng và doanh thu bằng 0, tạo cảnh báo riêng sau khi đủ dữ liệu và qua thời gian chờ ghi nhận đơn. Đây là cấu hình khởi điểm, khách cần xác nhận mức chi tối thiểu, độ trễ và ngoại lệ theo thị trường. Khách chưa xác nhận thì chỉ xem báo cáo. Không khuyến nghị tắt quảng cáo chỉ dựa vào một tỷ lệ.

## 5. Điều phối và trách nhiệm

- Đề xuất chuyển từ chờ duyệt sang đã giao, từ chối, hết hạn hoặc bị thay thế. Từ chối bắt buộc ghi lý do. Duyệt thành công chỉ tạo một việc.
- Công việc chuyển từ mới giao sang đang làm, chờ xác nhận và hoàn thành. Người duyệt có thể trả lại kèm lý do. Hủy việc phải có quyền và nhật ký. Trạng thái quá hạn được suy ra từ hạn và thời điểm đóng.
- Cảnh báo lặp cùng kỳ và đối tượng được cập nhật theo phiên bản. Không tạo nhiều thông báo chỉ vì chạy lại đồng bộ. Nếu số liệu đổi sau khi đã giao, giữ việc cũ và bổ sung thông báo cho người nhận.
- AI lập tóm tắt và dự thảo đề xuất. Dịch vụ Rust kiểm tra quyền, số liệu và thay đổi trạng thái. Chỉ người được phân quyền duyệt hoặc đóng việc. Bản đầu không có quyền ghi vào Facebook hay POS.

## 6. Kiểm thử nghiệm thu với chủ doanh nghiệp

| Mã | Tình huống | Kết quả yêu cầu |
|---|---|---|
| U01 | Shop A ghi nhận chi 3 triệu, doanh thu 10 triệu. Shop B chi 2 triệu, doanh thu 4 triệu | A đúng 30% không vượt ngưỡng, B 50%, tổng 35,7% nếu cùng kỳ và tiền tệ |
| U02 | Chi 500.000 đồng, 0 doanh thu, đã hết độ trễ | Cảnh báo đúng một lần. Nếu nguồn đơn chưa hoàn tất chỉ cảnh báo thiếu dữ liệu |
| U03 | Hai người cùng duyệt một đề xuất | Một việc duy nhất, người còn lại thấy quyết định hiện hành |
| U04 | Nhân viên truy cập liên kết báo cáo shop khác qua URL hoặc chat | Không trả số liệu, tên shop, file hoặc nội dung chat ngoài quyền |
| U05 | Thay đổi trạng thái đơn sau chốt ngày | Có phiên bản mới, giải thích chênh lệch, chặn đề xuất cũ |
| U06 | Trợ lý hết ngân sách hoặc nhà cung cấp gián đoạn | Báo cáo, cảnh báo theo quy tắc và giao việc vẫn hoạt động |
| U07 | Hỏi “Camp nào đang lỗ?” khi chỉ có chi phí theo nhân viên | Trợ lý nêu phần còn thiếu, chỉ trả số liệu có thể kiểm chứng và liên kết báo cáo phù hợp |
| U08 | Người nhận bị thu hồi quyền trước giờ chạy lịch | Không nhận được báo cáo. Tác vụ ghi nhận lý do bỏ qua |
