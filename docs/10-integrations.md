# 10 · Hợp đồng dữ liệu và tích hợp kênh
[Hồ sơ sản phẩm](../README.md) · [Mô hình dữ liệu](02-engineering.md) · [Nghiệp vụ báo cáo](01-product.md)

## 1. Nguồn chuẩn theo mục đích

| Nhu cầu | Nguồn ưu tiên | Điều kiện công bố |
|---|---|---|
| Đơn, giá trị hợp lệ, đơn hủy và hoàn | CMS hoặc POS khách xác nhận | Chọn đúng báo cáo, phiên bản trạng thái, quy tắc tiền tệ và ngày nghiệp vụ |
| Chi chốt ngày | Sổ chi đã đối soát của khách hoặc nguồn quảng cáo được chọn | Một nguồn chính cho từng phạm vi và kỳ. Nguồn còn lại chỉ dùng so lệch |
| Phân phối quảng cáo, click, impression, kết quả kênh | API hoặc tệp nền tảng | Đủ ID, định nghĩa chỉ số, ngày, múi giờ và cửa sổ ghi nhận |
| Người phụ trách | Phân công có hiệu lực theo thời gian | Không gán toàn bộ lịch sử cho người đang quản lý hiện tại |
| Ngân sách kế hoạch | Kế hoạch nội bộ được duyệt | Tách khỏi số chi và ngân sách cấu hình thực tế trên kênh |

Trong R1 có thể kết hợp đơn từ API CMS và chi từ CSV. Một lần nhập tệp không chứng minh nguồn đã đầy đủ. Cần danh sách shop, người hoặc tài khoản dự kiến và xác nhận đã chốt. Thiếu trường phải ghi nhận mức chi tiết khả dụng.

Khi nguồn có nhiều trường chi, người đối soát phải duyệt trường chính và phạm vi. Áp dụng [D9 và quy trình công bố lô](20-data-decisions.md) trước khi nhập thật.

## 2. Mẫu trao đổi R1

CSV UTF-8 có hàng tiêu đề, dấu phẩy, dấu chấm thập phân, ID là chuỗi giữ số 0 đầu, ngày ISO, thời điểm có độ lệch múi giờ. Dùng số nguyên VND trong ví dụ. Hệ thống nhập dùng decimal chính xác, cấm số âm trừ loại điều chỉnh được phê duyệt riêng. Dữ liệu giả lập, không có thông tin người mua.

**Đơn theo trạng thái hiện tại**

```csv
shop_id,order_id,created_at,updated_at,valid,deleted,revenue_vnd,owner_id,account_id,campaign_id
S1,001,2026-12-20T09:00:00+07:00,2026-12-20T09:20:00+07:00,true,false,600000,U1,M1,C42
S1,002,2026-12-20T10:00:00+07:00,2026-12-20T10:00:00+07:00,true,false,400000,U1,,
S1,003,2026-12-20T11:00:00+07:00,2026-12-20T13:00:00+07:00,false,false,500000,U1,M1,C42
```

**Chi theo dòng nguồn**

```csv
row_id,business_date,shop_id,owner_id,account_id,campaign_id,grain,spend_vnd
R001,2026-12-20,S1,U1,M1,C42,campaign_day,350000
```

Kèm thông tin lô gồm schemaVersion, connectionId, batchId, timezone, from, to, exportedAt, currency, sourceReport, formulaVersion, mode và completeThrough. org lấy từ phiên, connectionId phải thuộc org. Với dữ liệu ngoài VND, bổ sung số gốc, mã tiền, tỷ giá, nguồn tỷ giá, thời điểm và chiều quy đổi. Không tự chọn tỷ giá. CSV trên chỉ áp dụng cho nguồn đã chuyển đổi được xác nhận.

- Đơn cần shop_id, order_id, created_at, updated_at, valid, deleted và revenue_vnd. Nếu không có cờ valid do nguồn tính, chỉ nhập sau khi có quy tắc trạng thái được kiểm chứng. Cột liên kết được để trống và hạ mức phân tích.
- Chi cần row_id ổn định, business_date, grain, spend_vnd. Với campaign_day cần account_id và campaign_id. Với owner_day cần owner_id, không bắt buộc shop nếu người phụ trách nhiều shop. Với shop_day bắt buộc shop_id. Không chia tỷ lệ tùy ý.
- File tổng hợp thay thế cần khóa phạm vi ngày và mức chi tiết, xác nhận kỳ đầy đủ và phiên bản. Không trộn dòng tổng và dòng con. Không thấy một đơn trong lô tăng dần không có nghĩa là đơn bị xóa.
- Khi xuất bảng tính, bảo vệ ô văn bản có thể được diễn giải là công thức. Không mở liên kết đính kèm trong quá trình nhập.

**Đáp án kiểm thử** — S1 có 2 đơn hợp lệ, 1.000.000 VND doanh thu, chi 350.000 VND, CPQC 35%. C42 có 600.000 VND doanh thu gắn trực tiếp, còn 400.000 chưa gắn. Tỷ lệ khớp theo đơn 50%, theo doanh thu 60%, theo chi phí có mã 100%. Không kết luận hiệu quả riêng C42 khi 400.000 còn có thể thuộc C42. Nếu đơn 002 được cập nhật đúng mã thì tạo snapshot mới và tổng shop giữ nguyên.

## 3. Đồng bộ và đối soát

1. Bộ kết nối khai báo hỗ trợ cấp dữ liệu nào, kỳ lịch sử, dấu mốc hoàn tất, loại phân trang và quyền. Chọn tài khoản bằng danh sách được cấp quyền. Kết nối sai phải dừng trước khi lấy dữ liệu.
2. Chạy backfill theo từng shop và ngày. Dùng khóa nguồn ổn định kèm mã kết nối. Dòng có updated_at cũ hơn không ghi đè bản mới. Cùng phiên bản khác nội dung thì cách ly, không dùng thứ tự nhận để chọn.
3. Kiểm tra checksum, schema, khóa, số dòng, tổng chi, tổng thu, phạm vi, dữ liệu thiếu và trường mã. Cho xem trước thay đổi. Lỗi trả mã lô, dòng, tên trường và hướng sửa đã che dữ liệu. Công bố nguyên tử theo kỳ đầy đủ.
4. Dùng mốc sửa và ID để lấy tiếp, có vùng quét bù theo thời gian thay đổi đơn đã khảo sát. Chỉ tăng con trỏ khi lô được ghi thành công. Hỗ trợ quét lại kỳ cũ khi nhận đơn hoàn muộn và phát phiên bản thay thế.
5. Ghép bằng ID chuẩn của nguồn và khoảng hiệu lực, tiếp theo là UTM theo bản đồ đã kiểm chứng. Cấm nối bằng tên gần giống. Mã thuộc hai tài khoản hoặc đổi quy ước giữa kỳ phải đưa vào hàng chờ. Nếu chưa xác nhận ngưỡng chấp nhận, mặc định chỉ cho đề xuất theo camp khi không còn khoản mơ hồ ảnh hưởng.
6. Khi chuyển từ file sang API, chạy song song hai nguồn trong các kỳ đối chứng, ghi chênh lệch và chọn ngày hiệu lực. Mỗi chỉ số, mức chi tiết và kỳ chỉ có một nguồn đóng góp. Thực hiện chuyển lại theo phiên bản nếu lỗi.

## 4. Kênh và quyền tích hợp

| Kênh | Phạm vi đề xuất | Kiểm tra bắt buộc trước triển khai |
|---|---|---|
| CMS/POS · R1 | Đọc báo cáo có cấp quyền hoặc nhập tệp. Bổ sung adapter theo hợp đồng | Xác nhận route, quyền, phân trang, cách tính, shop, báo cáo nguồn và giới hạn. Chưa có cam kết API riêng từ khách |
| Meta · R2 | Đọc phân phối, chi, ID tài khoản, chiến dịch, nhóm và quảng cáo. Đối chiếu [bộ ví dụ Insights của Meta](https://www.postman.com/meta/facebook-marketing-api/request/u07tack/get-ad-insights-l1) | Chốt phiên bản API, loại ứng dụng, quyền đọc cần cấp, xét duyệt, token, trường và tổ hợp breakdown qua tài khoản được phép |
| TikTok · mở rộng | Khảo sát [TikTok API for Business](https://ads.tiktok.com/platform_partner?language=en) cho báo cáo theo advertiser | Chốt quyền đối tác, trường, giới hạn, ngày tài khoản, ánh xạ nhóm quảng cáo và định nghĩa click |
| Google Ads · mở rộng | Chọn tài nguyên báo cáo theo [danh mục trường](https://developers.google.com/google-ads/api/fields/). Khi dùng cost_micros, chia 1.000.000 để ra đơn vị tiền tài khoản | Chốt customer, quyền truy cập, phiên bản, tính tương thích chỉ số với phân đoạn. Chuyển đơn vị trước khi áp tỷ giá |
| Thông báo ngoài ứng dụng · tùy chọn | Chỉ gửi sau khi khách chọn kênh, người nhận và loại nội dung | Xác minh liên kết tài khoản, không gửi nội dung nhạy cảm vào nhóm, thu hồi được, lần đầu chỉ có thông báo kiểm tra được duyệt |

Sổ đăng ký mỗi adapter phải ghi ngày xác minh, tài liệu chính thức, người duy trì, phiên bản, quyền và ngày cần nâng cấp. Không đưa token vào browser storage, tệp nhập hay log. Kết nối lại phải kiểm tra danh sách tài khoản và quyền mới. Mã khách hàng trên nền tảng là chuỗi, không ép sang số JavaScript.

## 5. Kịch bản lỗi để viết contract test

- 401/403 dừng tác vụ của kết nối, yêu cầu cấp lại quyền. 429 tôn trọng hướng dẫn retry của nguồn và chia tải từng khách. 5xx thử lại giới hạn với jitter. Không xoay thông tin xác thực để vượt giới hạn.
- Trang trùng, đảo thứ tự, con trỏ lặp, khóa trùng khác nội dung và trang cuối bị mất không được gây tăng tổng. Không công bố kỳ chưa hoàn tất.
- Tài khoản đổi múi giờ, thêm loại tiền hoặc mất trường bắt buộc phải dừng phần ảnh hưởng. Phần còn lại có thể công bố kèm phạm vi thiếu.
- Ngắt kết nối khi đang tải phải thu hồi lease, chặn công bố lô và chặn lần chạy sau. Lưu lịch sử xử lý theo chính sách hợp đồng.

## 6. Người quản trị liên kết hệ thống như thế nào?

Đây là luồng thiết kế trong AdOps HQ. Trước khi triển khai từng nhà cung cấp, xác minh lại cơ chế cấp quyền của phiên bản API đang dùng.

| Bước | Người thao tác | Kết quả trên màn hình và điều kiện qua bước |
|---|---|---|
| 1. Chọn nguồn | Chủ doanh nghiệp chọn Cài đặt → Nguồn dữ liệu → Thêm kết nối | Chọn CMS, tệp hoặc kênh đã mở trong gói. Xem trường cần đọc, kỳ sử dụng và mức quyền |
| 2. Cho phép đọc | Quản trị nguồn | Với OAuth, chuyển tới màn hình cấp quyền chính thức. Với kết nối máy, dùng thông tin dịch vụ cấp riêng qua kênh bảo mật. Nếu chưa có quyền thì chọn tệp |
| 3. Xác minh danh tính | Backend | Kiểm tra đúng phiên tạo kết nối, chống dùng lại callback, lưu tham chiếu bí mật, trình danh sách shop hoặc tài khoản có quyền, không tự chọn tất cả |
| 4. Ánh xạ | Chủ shop cùng trưởng nhóm | Ghép shop, tài khoản, tiền tệ, múi giờ, người trực, kiểu UTM và ngày bắt đầu. Cảnh báo nếu cùng nguồn đã nối ở nơi khác trong cùng tổ chức |
| 5. Đọc một kỳ | Người đối soát | Chọn ngày đã chốt, xem số dòng, tổng chi, tổng đơn, tổng thu và 5 ví dụ ẩn danh. Phải so với giao diện nguồn cùng bộ lọc |
| 6. Xác nhận | Người có quyền dữ liệu | Lưu phiên bản ánh xạ, chốt nguồn ưu tiên, lịch kéo, ngưỡng trễ và người nhận lỗi. Chỉ mở chỉ số đã đối soát |
| 7. Vận hành | Worker và quản trị | Hiển thị lần thành công cuối, kỳ đủ, lô lỗi, quyền hết hạn và nút kết nối lại hoặc ngắt. Cấp lại không cộng trùng lịch sử |

Với CMS chỉ có báo cáo tổng, bắt đầu ở cấp người/ngày và kiểm tra cách quy đổi thị trường. Xin bổ sung mã nguồn đơn và mã chiến dịch theo phụ lục riêng nếu khách muốn xem sâu. Với Meta, phân biệt quyền xem dữ liệu và quyền thay đổi. Không yêu cầu quyền ghi khi triển khai đọc. Với AI, quản trị nền tảng cấu hình dịch vụ phía server. Khách duyệt loại dữ liệu được gửi, giới hạn và nhà cung cấp trước khi bật.

**Bộ hồ sơ bàn giao kết nối** — Người chịu trách nhiệm, mã kết nối đã che, danh sách trường và quyền, nguồn số chuẩn, lịch, ID lô kiểm tra, kết quả so sánh, tài khoản có quyền ngắt, ngày kiểm tra tiếp theo. Không đính kèm token hoặc ảnh màn hình chứa thông tin khách mua hàng.
