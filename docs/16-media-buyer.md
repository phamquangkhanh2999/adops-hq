# 16 · Bàn làm việc của nhân viên chạy quảng cáo
[Hồ sơ sản phẩm](../README.md) · [Quy tắc](08-automation.md) · [Giao diện](13-ui-ux.md)

## 1. Khi nhận ca, nhân viên cần biết gì?

Trang mặc định “Ca của tôi” chỉ hiện shop và tài khoản được phân công. Đầu trang ghi kỳ số liệu, múi giờ tài khoản, lần đồng bộ từng nguồn và độ trễ cho phép. Hiển thị việc đến hạn, ngân sách kế hoạch, chi đã ghi nhận, số dư kế hoạch và ghi chú ca trước. Nếu chỉ có dữ liệu hôm qua, ghi ngày cụ thể và bỏ tính năng dự báo hôm nay.

| Thời điểm | Công cụ nhân viên cần | Dữ liệu và mức phát hành |
|---|---|---|
| Nhận ca | Đọc thay đổi ca trước, nhận hoặc báo không thể nhận, xem hạn và mục tiêu | R1, lịch trực nội bộ |
| Trước khi chạy | Checklist, đặt tên, tạo UTM, yêu cầu nội dung, kiểm tra giới hạn chi | R1, kiểm tra thủ công có bằng chứng |
| Đang chạy | So chi theo giờ, phát hiện không phân phối, xem xu hướng click, đơn và chi phí | R2, yêu cầu nguồn theo giờ đủ độ mới |
| Khi có vấn đề | Tách lỗi số liệu và hiệu quả, gửi yêu cầu hỗ trợ có ngữ cảnh | R1 theo kỳ chốt, R2 trong ngày |
| Xin thay đổi | Mô phỏng ngân sách, giải trình, người duyệt, ghi kết quả thao tác ngoài nền tảng | R1 nội bộ, R3 mới có thể thực thi qua API |
| Cuối ca | Đối chiếu chi, việc chưa xong, người nhận tiếp theo và mốc đo lại | R1, giữ phiên bản bàn giao |

## 2. Hồ sơ chiến dịch và checklist trước chạy

Một kế hoạch chứa doanh nghiệp, shop, thị trường, tài khoản, người chính và dự phòng, mã sản phẩm, mục tiêu, tiền tệ, ngân sách ngày hoặc toàn kỳ, thời gian bắt đầu/kết thúc, trần được giao, loại chuyển đổi, chỉ số thành công, điều kiện dừng, mã landing, phiên bản nội dung và liên kết tài liệu duyệt. Phân biệt người vận hành với người sở hữu tài khoản quảng cáo.

**Ví dụ tên nội bộ** — TH_SKU42_PURCHASE_B03_20261221. Mã B03 tham chiếu bản sáng tạo. Tên có thể đổi, lưu ID thật riêng sau khi tạo trên kênh. Không lấy tên làm khóa đối soát.

| Việc kiểm tra | Bằng chứng | Nếu không đạt |
|---|---|---|
| Đúng shop, tài khoản, thị trường, đơn vị tiền, múi giờ | Bản cấu hình đã đối chiếu | Chặn đánh dấu sẵn sàng |
| Tổng kế hoạch trong hạn mức, không đếm cả ngân sách cha và con | Bảng phân bổ cùng kỳ và nguồn phê duyệt | Trả trưởng nhóm kèm phần vượt |
| Đúng sản phẩm, giá, tồn, vùng giao và thời hạn ưu đãi | Mã phiên bản thông tin sản phẩm, người xác nhận | Chuyển vận hành |
| Nội dung, quyền sử dụng tài sản và bản địa hóa | Phiên bản đã duyệt, liên kết asset | Gửi brief bổ sung |
| Landing mở trên điện thoại, form nhận đúng shop, URL giữ tham số khi chuyển hướng | Đường dẫn thử đã lọc và mã đơn kiểm thử trong môi trường được phép | Chuyển kỹ thuật |
| Sự kiện ghi nhận đúng loại, không đếm hai lần, không đưa dữ liệu cá nhân vào UTM | Kết quả kiểm tra sự kiện và mã đối soát | Chặn kết luận hiệu quả đến khi xác minh |

Trạng thái checklist gồm chưa kiểm, đạt, lỗi và không áp dụng có lý do. Kiểm tra bắt buộc không được bỏ qua. Khi sửa landing, yêu cầu kiểm tra lại URL, form và tracking. Đổi ngân sách làm mất hiệu lực duyệt ngân sách trước. Trong R1, chặn nội bộ không ngăn được thao tác thủ công bên ngoài.

**Mẫu URL minh họa** — https://example.com/p/42?utm_source=facebook&utm_medium=paid_social&utm_campaign=C42&utm_content=B03

Trình tạo link phân tích URL, giữ tham số hợp lệ và phần neo, mã hóa giá trị, hỏi trước khi thay khóa đã có. Áp dụng bản đồ UTM theo từng nguồn. Nếu CMS đang dùng utm_source cho mã nhân viên hoặc utm_campaign cho ID thật, không tự áp mẫu trên. Lưu bản đồ có ngày hiệu lực. Cấm gắn email, số điện thoại, khóa truy cập. So sánh giá trị nhận về với đường dẫn đã tạo.

## 3. Theo dõi trong ca và cách chẩn đoán

Nhân viên bấm một dòng để xem **hiện tượng → bằng chứng → điều chưa rõ → hành động → lúc đo lại**. Luôn hiện cột nguồn. Dữ liệu thiếu là “Chưa có”, số 0 chỉ dùng khi nguồn xác nhận. Kiểm tra ngày, múi giờ, tiền tệ, độ trễ và mẫu tối thiểu trước khi so.

| Hiện tượng | Kiểm tra theo thứ tự | Việc gợi ý |
|---|---|---|
| Có chi, không có đơn khớp | POS còn cập nhật? Có đơn chưa gắn mã? Form nhận đơn? Đã hết cửa sổ chờ chưa? | Mở việc dữ liệu hoặc tracking trước, chỉ chuyển đánh giá chiến dịch khi đã loại lỗi nguồn |
| Không có chi sau giờ bắt đầu | Mốc nguồn, lịch phân phối, trạng thái tài khoản và chiến dịch, quyền truy cập | Yêu cầu người có quyền xem thông báo kênh gốc. Không tự bật lại |
| CPM tăng, CTR ổn định | Cùng loại placement, đối tượng, kỳ và giờ, đủ lượt hiển thị? | Ghi giả thuyết chi phí tiếp cận tăng, thử tách một biến |
| CTR liên kết giảm, tần suất tăng | So cùng creative ID, tệp và thời gian, kiểm tra số lần hiển thị | Chuẩn bị biến thể mở đầu, giữ nguyên ưu đãi. Không khẳng định mẫu đã bão hòa |
| Click ổn, ít lượt xem trang | URL, tốc độ, chuyển hướng, định nghĩa click, thiết bị, lỗi đo lường | Chuyển kỹ thuật kèm URL và mốc phát sinh |
| Nhiều lượt xem, ít đơn | Hàng, giá, phí giao, form, tốc độ gọi lại, chênh số đơn từ kênh và POS | Chuyển sales hoặc vận hành theo bằng chứng |
| Nhiều đơn nhưng tỷ lệ hoàn cao | So cohort theo ngày đặt, thời gian giao và trạng thái đã đủ tuổi | Kiểm tra thông điệp và điều kiện giao. Không so nhóm mới giao với nhóm đã kết thúc |
| Chi vượt tiến độ | Loại ngân sách, lịch chạy, thay đổi giữa ca, loại tiền, dữ liệu có trùng không | Ước tính phần còn lại, gửi trưởng nhóm phương án và thời hạn |

### Cách tính phải hiện trong phần giải thích

- CPM = chi × 1.000 / lượt hiển thị. CTR liên kết = click liên kết / lượt hiển thị. CPC liên kết = chi / click liên kết. Không thay click liên kết bằng toàn bộ click.
- Tỷ lệ chuyển đổi trang = số đơn hợp lệ được gắn nguồn / lượt xem trang cùng phạm vi, ghi rõ đây là tỷ lệ theo lượt. Chi phí mỗi kết quả nền tảng phải có tên sự kiện, nguồn và cửa sổ ghi nhận.
- ROAS theo POS = doanh thu đơn hợp lệ đã phân bổ / chi cùng phạm vi. Hiển thị riêng ROAS do nền tảng báo. Không cộng hai nguồn. Không gọi ROAS là lợi nhuận.
- Tiến độ = chi đã ghi nhận / ngân sách kế hoạch. Chi mục tiêu đến giờ = tổng ngân sách × trọng số các khoảng thời gian đã qua. Không có lịch phân bổ thì chỉ hiển thị phần đã chi. Không dùng lịch tuyến tính cho kế hoạch dồn chi theo giờ.
- Dữ liệu cùng kỳ so sánh phải cùng ngày trong tuần hoặc kỳ do người dùng chọn, cùng giờ đã hoàn tất và cùng định nghĩa. Mẫu số 0 hoặc thiếu thì ngừng phép chia. Lưu chênh lệch tỷ lệ theo điểm phần trăm.

Ví dụ giả lập lúc 14 giờ, lịch đã phân bổ 60% của 5 triệu, dự kiến 3 triệu. Chi thực 3,6 triệu, cao hơn kế hoạch 600.000 đồng, tương ứng 20% so với mức kỳ vọng. Còn 1,4 triệu theo kế hoạch. Không gọi đây là vượt ngân sách ngày. Chi từ nguồn đang trễ thì không tạo cảnh báo tốc độ.

## 4. Xin hỗ trợ và đề xuất quyết định

Từ dòng đang xem có thể tạo việc cho kỹ thuật, creative, vận hành, sales hoặc trưởng nhóm. Tự điền mã shop, tài khoản, kỳ, snapshot, triệu chứng, kiểm tra đã làm và hạn cần phản hồi. Chỉ gán cho người có quyền, không chuyển bản ghi đơn cá nhân. Khi chưa có người đủ quyền, đưa về trưởng nhóm và báo rõ lý do.

**Phiếu ví dụ**

| Trường | Giá trị giả lập |
|---|---|
| Người gửi và đối tượng | Nhân viên A, shop S1, tài khoản M1, chiến dịch C42 |
| Sự kiện | 6,3 triệu chi / 15,4 triệu doanh thu, CPQC 40,9%, ngưỡng 30%, kỳ hôm qua đã chốt |
| Đã kiểm tra | Không có đơn chưa khớp trong phạm vi, chưa có số liệu về giá vốn |
| Đề xuất | Rà soát mẫu B03, tạo B04 giữ nguyên giá và trang đích, chưa đổi ngân sách |
| Người phụ trách và thời hạn | Trưởng nhóm duyệt trước 10 giờ, creative nhận việc trước 11 giờ |
| Đo lại | Khi đủ kỳ so sánh đã thống nhất, xem chi phí/đơn hợp lệ và tỷ lệ đơn hủy |

Khi xin điều chỉnh ngân sách phải có mức hiện tại, mức đề nghị, chênh lệch, ngày hiệu lực, ảnh hưởng tổng kế hoạch, rủi ro, phương án dừng và người có quyền. Ví dụ tăng 2 lên 2,4 triệu trong khi nhóm chỉ còn trống 300.000 đồng thì đánh dấu thiếu 100.000 đồng, yêu cầu điều chỉnh phân bổ. Không tự giảm ngân sách chiến dịch khác.

## 5. Kết ca và đánh giá

Khi kết ca, tổng hợp đã chi, đơn, phần chưa khớp, quyết định, thay đổi thủ công, việc còn mở, mốc cần kiểm tra và người nhận. Ghi rõ thay đổi do nhân viên tự khai hay đã xác minh từ nền tảng. Người sau xác nhận nhận ca. Nếu hết thời gian chờ mà chưa nhận, báo trưởng nhóm. Chuyển ca không đặt lại hạn công việc. Nội dung sau xác nhận chỉ bổ sung bằng bản mới có lịch sử.

**Nghiệm thu MB01–MB06**

1. MB01 — Đổi shop trên URL khi đang nhập phiếu không mang dữ liệu cũ sang shop mới.
2. MB02 — Link có sẵn UTM, tham số tiếng Thái và phần neo giữ đúng phần chưa sửa. Kiểm tra giá trị sau giải mã.
3. MB03 — Chi phí chỉ ở cấp người/ngày thì không hiện dự báo theo giờ hay đề xuất theo camp.
4. MB04 — Chạy lại ví dụ 14 giờ trả đúng chênh 600.000, 20% và số dư 1,4 triệu.
5. MB05 — Duyệt nội bộ tạo một việc, không phát lệnh Meta. Đổi dữ liệu trước duyệt yêu cầu xem lại.
6. MB06 — Bàn giao chưa xác nhận vẫn có người chịu trách nhiệm. Người bị thu hồi quyền không mở được chứng cứ cũ.
