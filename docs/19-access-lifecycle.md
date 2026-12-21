# 19 · Từ mở doanh nghiệp đến thu hồi quyền
[Hồ sơ](../README.md) · [Kiến trúc](02-engineering.md) · [Vận hành](03-launch.md)

**Phạm vi** — Hợp đồng hành vi R1 cho P03–P05, P10 và P11. Thời hạn ví dụ cần chốt ở D8. Chưa có cấu hình trên hệ thống thật.

## 1. Mở tài khoản và khôi phục

1. Nhà cung cấp tạo tổ chức ở trạng thái chờ kích hoạt dựa trên đơn dịch vụ. Gắn người đại diện đã xác minh, gói và giới hạn. Tạo tổ chức không tự cấp cho nhân viên nhà cung cấp quyền đọc báo cáo.
2. Gửi lời mời đến địa chỉ người đại diện đã được xác nhận. Mã mời dùng một lần, có hạn, gắn email, tổ chức, vai trò và người mời. Lưu giá trị kiểm tra của mã, không ghi mã gốc vào log. Gửi lại hủy mã cũ. Tài khoản có sẵn phải xác thực đúng email. Không tự ghép tài khoản chỉ theo tên hiển thị.
3. Người nhận đăng nhập, hoàn thành xác minh và MFA nếu là quản trị dịch vụ, chủ doanh nghiệp hoặc người duyệt. Kiểm tra lại người mời, phạm vi quyền và số ghế trong giao dịch nhận lời mời. Nếu hết ghế, trả lý do cho quản trị và không tạo thành viên nửa chừng.
4. Trước khi bật báo cáo, chủ doanh nghiệp chọn múi giờ, đồng tiền báo cáo, shop, nguồn, nhóm, người trực và người dự phòng. Khi chưa có dữ liệu, hiển thị hướng dẫn thiết lập. Chặn kích hoạt quy trình cần duyệt độc lập nếu chưa có người phù hợp.
5. Quên mật khẩu trả cùng thông báo cho địa chỉ có hoặc không có tài khoản, giới hạn yêu cầu theo tài khoản và nguồn gửi. Mã khôi phục có hạn, một lần, đúng mục đích. Khi hoàn tất, thu hồi phiên cũ, yêu cầu đăng nhập lại và thông báo chủ tài khoản. Khôi phục mật khẩu không bỏ qua MFA.
6. Mất MFA dùng phương thức khôi phục đã đăng ký. Nếu mất toàn bộ phương thức, chuyển quy trình xác minh thủ công riêng có hai người kiểm tra, ghi căn cứ và thông báo qua kênh đã xác minh. Không cho nhân viên hỗ trợ tự nhận quyền chủ sở hữu.

Đề xuất thử nghiệm thời hạn mời 48 giờ, mã đặt lại 15 phút, phiên nhàn rỗi 30 phút, thời gian tối đa 12 giờ. Yêu cầu xác thực lại trước đổi chủ, quyền cao, xuất toàn bộ hoặc thu hồi kết nối. Đổi định danh phiên khi mức quyền thay đổi. Thư mời và khôi phục là thư phục vụ đăng nhập, tách khỏi thông báo báo cáo gửi ra ngoài.

Tham khảo kỹ thuật về [vòng đời phiên](https://cheatsheetseries.owasp.org/cheatsheets/Session_Management_Cheat_Sheet.html) và [đặt lại mật khẩu](https://cheatsheetseries.owasp.org/cheatsheets/Forgot_Password_Cheat_Sheet.html) của OWASP. Các thời hạn nêu trên là đề xuất của sản phẩm.

## 2. Ma trận quyền khởi điểm

Mọi ô “Có” vẫn bị giới hạn theo doanh nghiệp, shop, nhóm, quyền dữ liệu, gói và trạng thái tài nguyên. “Riêng” yêu cầu cấp capability cụ thể. Không có quyền ngầm khi thiếu cấu hình.

| Hành động | Chủ | Trưởng nhóm | Nhân viên Ads | Người xem |
|---|---|---|---|---|
| Xem số và chứng cứ | Có | Trong nhóm | Phần được giao | Phần được cấp |
| Hỏi trợ lý về dữ liệu đã xem được | Có | Có | Có | Riêng |
| Tạo kế hoạch và yêu cầu hỗ trợ | Có | Có | Trong ca | Không |
| Duyệt giao việc, trả lại hoặc đóng | Có | Trong nhóm | Không | Không |
| Nhận việc và nộp bằng chứng | Có | Có | Việc được gán | Không |
| Nhập lô chờ kiểm tra | Có | Riêng | Riêng | Không |
| Công bố lô và sửa ánh xạ nguồn | Có | Riêng cho công bố | Không | Không |
| Xuất số liệu | Có | Riêng | Riêng | Riêng |
| Đổi quyền, trần chi, nhà cung cấp AI, ngắt nguồn | Có | Không | Không | Không |

Người đề xuất không duyệt chính đề xuất của mình. Người thực hiện không tự xác nhận kết quả cuối. Người tạo và người duyệt lịch/ngưỡng phải khác nhau khi chính sách yêu cầu kiểm tra độc lập. Nếu không đủ người, giữ nháp và chỉ xem báo cáo. Thành viên sales, creative hoặc kế toán trong R1 dùng quyền được cấp rõ ràng. Không tự nâng thành trưởng nhóm để nhận yêu cầu nội bộ.

**Kiểm tra trên từng lượt** — Xác thực phiên, tra membership còn hiệu lực, đặt ngữ cảnh giao dịch, áp dụng quyền shop và quyền đối tượng. Chính sách PostgreSQL áp dụng cả đọc lẫn ghi, vai trò runtime không được có quyền bỏ qua RLS. Tách vai trò đọc membership của chính người dùng khỏi vai trò có quyền xem dữ liệu kinh doanh. Tham khảo [phân quyền theo yêu cầu](https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html) và [Row Security Policies](https://www.postgresql.org/docs/current/ddl-rowsecurity.html).

- Nếu yêu cầu chỉ định shop ngoài quyền, từ chối toàn yêu cầu. Khi chọn “tất cả”, chỉ tính trên tập được phép và hiện nhãn tương ứng. Không dùng tổng toàn công ty rồi ẩn một số dòng.
- Nhóm nhân viên có thể chỉ thấy chi theo người cho toàn bộ phạm vi được phân công. Khi chi là tổng nhiều shop, chỉ cho xem nếu có quyền đọc toàn bộ phạm vi cấu thành và mức tổng hợp tương ứng. Nếu không chứng minh được phạm vi, giữ ở khu đối soát của chủ doanh nghiệp.
- Mỗi tab xác định org từ URL và phiên. Không dùng một biến “shop đang chọn” dùng chung trên máy chủ cho mọi tab. Khi thu hồi, tăng phiên bản quyền, hủy cache, đóng stream và đánh giá lại tác vụ chờ.
- Tác vụ cá nhân dừng nếu người gọi mất quyền. Lịch thuộc tổ chức chạy bằng danh tính dịch vụ giới hạn, có người quản lý hiện hành. Nếu người quản lý rời tổ chức, tạm dừng lịch chờ chuyển chủ và duyệt lại.
- Truy cập hỗ trợ cần mã vụ việc, phạm vi, người bên khách cấp, hạn tự hết, lý do và quyền tối thiểu. Mặc định chỉ đọc và không xuất. Ghi lại thời điểm bắt đầu, thao tác, kết thúc và người đã thu hồi.

## 3. Nhập, xuất và vòng đời dữ liệu

| Đối tượng | Kiểm soát trước khi dùng | Khi mất quyền hoặc hết thời hạn |
|---|---|---|
| Tệp nhập | Chỉ CSV chuẩn R1. Kiểm tra nội dung, encoding, danh sách cột, giới hạn dung lượng và số dòng trước xử lý. Tên lưu do server tạo ngoài web root | Xóa tệp gốc và bản tạm theo kỳ lưu. Giữ checksum, mã lô và số đếm theo thỏa thuận |
| Báo cáo xuất | Ghim snapshot, bộ lọc, người yêu cầu. Kiểm quyền khi tạo, khi worker đọc và khi tải. Với tệp nhạy cảm dùng đường tải qua API xác thực thay cho URL công khai | Từ chối lượt tải mới sau thu hồi, hủy job đang chờ, xóa tệp hết hạn. Tệp đã tải về không thể thu hồi từ xa |
| Hội thoại và kiến thức | Tách nội dung khỏi audit. Phân quyền đến từng nguồn và tài liệu được trích | Thu hồi đoạn, cache, bản tổng hợp liên quan và quyền đọc lịch sử |
| Bản sao lưu | Giới hạn người phục hồi và ghi nhật ký. Phục hồi vào môi trường cô lập | Áp dụng lại danh sách xóa, thay đổi quyền và trạng thái kết nối trước khi mở truy cập |
| Sổ chi và nhật ký | Tách ID kỹ thuật khỏi nội dung nhạy cảm. Chỉ cho người có nhiệm vụ xem | Xử lý riêng phần cần giữ theo thỏa thuận. Không lưu vô hạn theo mặc định |

Theo [OWASP về xử lý tệp](https://cheatsheetseries.owasp.org/cheatsheets/File_Upload_Cheat_Sheet.html), giới hạn loại, kích thước và vị trí lưu là các lớp kiểm soát riêng. R1 đề xuất thử 10 MiB và 50.000 dòng mỗi tệp, tính trước khi nhận lô thật. Vượt ngưỡng trả lỗi có hướng dẫn chia kỳ, không tự cắt tệp. Các phần cùng kỳ phải khai báo đủ trước khi công bố.

**Biên bản D8 phải điền** — Đơn vị cung cấp danh tính, kênh nhận thư, cách khôi phục MFA, hạn phiên, thời gian lưu từng nhóm dữ liệu, nơi lưu, người nhận yêu cầu xóa, thời hạn hoàn tất và thời điểm hết vòng đời backup. Chưa có phê duyệt thì chỉ dùng dữ liệu tổng hợp tự tạo.

## 4. Ca nghiệm thu

- I01 — Hai người nhận ghế cuối cùng đồng thời. Chỉ một membership mới được kích hoạt. Lời mời cũ đã thay không dùng lại được.
- I02 — Thu hồi quyền khi người dùng còn hai tab, một stream và tệp chờ tải. Tất cả yêu cầu tiếp theo bị chặn đúng phạm vi, không lộ số tổng qua menu.
- I03 — Người cũ chuyển ca khi bị vô hiệu hóa. Chuyển việc về hàng đợi hợp lệ, không đặt lại hạn. Không xóa được chủ cuối cùng.
- I04 — Tải tệp có cột số điện thoại ngoài danh sách, file quá giới hạn và tệp sai encoding. Không công bố hoặc in giá trị nhạy cảm trong thông báo lỗi.
- I05 — Khôi phục bản sao cũ sau khi khách đã ngắt kết nối và yêu cầu xóa. Không phát lại lịch hoặc truy cập dữ liệu đã xóa.
- I06 — Tài khoản hỗ trợ hết hạn khi đang xem báo cáo. Lần đọc tiếp bị từ chối, có vết kiểm tra trong audit.
