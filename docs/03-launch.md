# AdOps HQ | 03 · Kinh doanh, triển khai và vận hành

[Hồ sơ sản phẩm](../README.md) · Nội bộ nhà cung cấp

## 1. Điều kiện nhận khách

Chọn doanh nghiệp có người chịu trách nhiệm ngân sách, báo cáo đối chứng và đầu mối dữ liệu. Xác minh tên pháp nhân và hệ thống đang sử dụng. Không đồng nhất tên khách hàng với tên nền tảng POS. Việc đã làm CMS cho khách không tự cấp quyền đưa mã nguồn hay dữ liệu của họ vào SaaS mới.

| Cổng quyết định | Đầu ra | Người xác nhận |
|---|---|---|
| Khảo sát | Phiếu nhu cầu, quy trình hiện tại, chi phí thời gian, quyền quyết định và ngân sách | Người mua và trưởng marketing |
| Khả thi dữ liệu | Mẫu đã ẩn danh được phép dùng, bản đồ trường, đối chứng theo ngày, mức phân tích thực sự bán được | Chủ dữ liệu và phụ trách tích hợp |
| Chốt thương mại | Báo giá, phạm vi loại trừ, phí vượt mức, thời gian hỗ trợ, trách nhiệm bảo mật, tiêu chí nghiệm thu và phương án ngừng | Hai bên có thẩm quyền |
| Triển khai | Cấu hình tách doanh nghiệp, quyền, kết nối chỉ đọc, đào tạo, nhật ký đối soát, diễn tập sự cố | Kỹ thuật và quản trị khách |
| Bàn giao | Biên bản nghiệm thu, đầu mối hỗ trợ, theo dõi sử dụng và kỳ đánh giá lại | Chủ doanh nghiệp và phụ trách dịch vụ |

### Cách báo giá

- Phí một lần gồm khảo sát, ánh xạ dữ liệu, làm bộ kết nối nếu cần, nhập lịch sử, đối soát, đào tạo. Ước tính bằng số ngày công từng hạng mục × đơn giá đã chốt + chi phí thiết lập bên thứ ba.
- Thuê bao gồm số shop, số tài khoản quảng cáo, thành viên, lịch chạy, số tháng lưu lịch sử, hạn mức AI và giờ hỗ trợ. Gói mở rộng tính theo phần phát sinh đã duyệt. Quảng cáo khách chi cho nền tảng nằm ngoài phí phần mềm.
- Chi phí phục vụ tháng gồm máy chủ, cơ sở dữ liệu, sao lưu, lưu trữ, giám sát, phí mô hình, hỗ trợ và phần hạ tầng chung phân bổ. Giá tham chiếu = chi phí phục vụ / (1 − tỷ suất lãi gộp mục tiêu). Đối chiếu với giá trị tiết kiệm cho khách trước khi chốt.
- Theo dõi AI theo doanh nghiệp, tác vụ và mô hình. Cảnh báo ở 80%, khóa lượt mới ở 100% nếu chưa duyệt bổ sung. Đối soát usage ledger với hóa đơn nhà cung cấp từng tháng. Không tự tính thêm phí.
- Tạo đơn dịch vụ và hóa đơn qua kế toán. Kích hoạt bằng mã hợp đồng, gói, kỳ hiệu lực và người xác nhận. Khi hết hạn, chuyển sang chế độ đã thỏa thuận, dừng tác vụ tính phí, giữ quyền xuất trong thời gian bàn giao. Gia hạn không tạo lại dữ liệu.

**Chỉ số giá trị cần đo** — Thời gian chuẩn bị báo cáo mỗi ngày, số lần phải đối soát thủ công, tỷ lệ việc đúng hạn, thời gian từ cảnh báo đến người nhận, tỷ lệ cảnh báo bị từ chối do sai số. Ghi mức hiện tại trước triển khai và so lại sau một chu kỳ kinh doanh cùng điều kiện. Không hứa tăng ROAS khi chưa có bằng chứng.

## 2. Kế hoạch xây dựng theo thứ tự phụ thuộc

| Mốc | Công việc phải hoàn tất | Điều kiện qua mốc |
|---|---|---|
| A · Chốt phạm vi | Duyệt tài liệu, xác nhận nguồn, quyền, quy mô, thiết kế màn hình và mô hình chi phí | Có người chịu trách nhiệm và tiêu chí ký nhận cho từng luồng |
| B · Nền tảng | Môi trường tách biệt, CI/CD, tài khoản, phân quyền, tổ chức, shop, gói, audit, backup | Kiểm thử hai doanh nghiệp đồng thời và khôi phục dữ liệu thành công |
| C · Báo cáo | API hoặc tệp, đồng bộ bù, chuẩn hóa tiền và ngày, lịch sử, đối soát, bảng điều hành | Đối chứng số liệu đúng tại từng mức chi tiết cam kết |
| D · Điều hành | Cảnh báo, duyệt, giao việc, lịch, trợ lý có bằng chứng, kiểm soát chi phí | Đạt U01–U08 và các ca R1 trong [kế hoạch phát hành](14-roadmap.md), thử lỗi mô hình, đồng bộ lại và duyệt trùng |
| E · Phát hành | Kiểm thử tải, bảo mật, vận hành song song, đào tạo, hợp đồng, quy trình hỗ trợ | Khách ký nghiệm thu và nhà cung cấp ký sẵn sàng vận hành |

Chưa chốt ngày bàn giao. Trước khi ước tính cần biết số nguồn, lịch sử, tải cao điểm, số người triển khai và sự sẵn sàng của API. Chỉ tính năng được nghiệm thu mới đưa vào phạm vi tính phí.

## 3. Tài nguyên cần có

- Phía nhà cung cấp cần người phụ trách sản phẩm, frontend, Rust và tích hợp, kiểm thử, vận hành hạ tầng, bảo mật và hỗ trợ khách. Có thể kiêm nhiệm nhưng phải có người dự phòng cho sự cố và người kiểm tra độc lập trước phát hành.
- Cần kho mã riêng, tên miền đã xác minh, DNS, TLS, thư mời và khôi phục tài khoản, CI, registry, môi trường phát triển, staging và production riêng. Dùng dữ liệu tổng hợp ở môi trường phát triển.
- Production gồm reverse proxy, web tĩnh, API và worker độc lập, PostgreSQL có phục hồi theo thời điểm, kho tệp riêng, kho bí mật, giám sát và kênh trực. Chọn vùng lưu trữ theo thỏa thuận. Không công khai cổng DB, API nội bộ hoặc Vite dev server.
- Khách cung cấp người ra quyết định, phụ trách MKT, người đối soát và đầu mối kỹ thuật. Cấp quyền đọc qua kênh an toàn sau khi thống nhất phạm vi. Không gửi mật khẩu, token hoặc khóa trong tài liệu.
- Trước ký cần chốt quyền sở hữu mã, điều khoản xử lý dữ liệu, nhà cung cấp phụ, điều kiện chuyển dữ liệu, thời gian lưu, trách nhiệm thông báo sự cố, quyền xuất và xóa. Nhờ người có chuyên môn pháp lý rà soát theo thị trường hoạt động.

## 4. Chỉ tiêu kỹ thuật đề xuất để đo trước khi cam kết

| Mục | Mục tiêu nội bộ ban đầu | Cách kiểm tra |
|---|---|---|
| Tải | 10 doanh nghiệp, 100 shop tổng cộng, 1 triệu đơn đã tổng hợp, 50 người đồng thời | Kiểm thử tải cố định 30 phút cho báo cáo 30 ngày, tách cache nóng và lạnh, chạy đồng bộ song song |
| Tốc độ | p95 API báo cáo đã tổng hợp dưới 1 giây, màn hình dùng được trong 3 giây trên thiết bị và mạng đã thống nhất | Ghi nhận độ trễ cả frontend và API, đo AI và xuất tệp riêng |
| Độ mới | Báo cáo sẵn sàng trong 15 phút sau khi nguồn xác nhận đủ dữ liệu | Ghi riêng thời điểm nguồn hoàn tất, lần nhận và công bố. Quá hạn phải hiện nhãn |
| Phục hồi | RPO 15 phút, RTO 4 giờ cho dữ liệu chính | Lưu WAL liên tục, sao lưu hằng ngày ở vùng lưu riêng, diễn tập phục hồi cách ly trước mở bán và mỗi quý |
| Sẵn sàng | Mục tiêu 99,5% theo tháng cho chức năng đọc báo cáo | Giám sát bên ngoài. Ghi riêng tình trạng nguồn khách và mô hình. Chỉ đưa vào SLA sau khi kiểm chứng chi phí và trực hỗ trợ |

## 5. Quy trình phát hành và xử lý sự cố

Mỗi thay đổi chạy kiểm tra kiểu, build web, định dạng Rust, Clippy, kiểm thử đơn vị, tích hợp DB và RLS, kiểm tra hợp đồng API, E2E, quét phụ thuộc và bí mật. Kiểm thử rò quyền qua chat, URL, xuất file, worker, cache và tái sử dụng kết nối. Thử lỗi mạng giữa giao dịch, worker chết, nguồn trễ, lệch múi giờ và khôi phục backup. Không phát hành nếu còn lỗi nghiêm trọng về dữ liệu, quyền hoặc giao dịch.

Dùng migration tương thích ngược, tạo bản sao trước thay đổi rủi ro, phát hành có cờ theo doanh nghiệp, kiểm tra sức khỏe và khả năng đọc báo cáo. Nếu lỗi, dừng worker liên quan, tắt cờ, quay lại bản ứng dụng trước. Không tự hạ schema có thể làm mất dữ liệu. Đối soát lại trước khi mở ghi.

| Sự cố | Xử lý ngay | Điều kiện mở lại |
|---|---|---|
| Nghi lộ dữ liệu chéo khách | Cô lập chức năng, thu hồi phiên liên quan, giữ bằng chứng, báo đầu mối theo thỏa thuận | Xác định phạm vi, khắc phục, kiểm thử độc lập, thông báo và ghi biên bản |
| Báo cáo sai hoặc nguồn trễ | Ngừng đề xuất bị ảnh hưởng, hiển thị mốc tốt cuối, kiểm tra lô và đồng bộ bù | Đối chứng lại, tạo phiên bản mới và thông báo người đã nhận số cũ |
| Khóa kết nối hết hạn | Dừng thử lại lỗi xác thực, báo quản trị khách kết nối lại | Kiểm tra quyền, chạy bù từ mốc thành công |
| AI lỗi hoặc vượt phí | Dừng gọi AI, giữ báo cáo quy tắc và giao việc | Kiểm tra hạn mức và chạy kiểm tra sức khỏe có giới hạn |
| Worker tồn đọng | Kiểm tra tuổi việc, giới hạn đồng thời theo khách, thử lại có giãn cách và đưa việc lỗi lặp vào hàng chờ riêng | Xử lý lại có chống trùng và kiểm tra số thông báo |

Theo dõi lỗi API, độ trễ, tuổi hàng đợi, số dòng sai, độ đầy đủ nguồn, tỷ lệ khớp, chi phí AI và tuổi bản sao lưu. Nhật ký kỹ thuật chỉ chứa ID truy vết và thông tin đã lọc. Chốt người trực, giờ làm việc và thời gian phản hồi theo mức độ trong hợp đồng.

## 6. Nghiệm thu và kết thúc dịch vụ

Đề xuất đối chiếu 30 ngày lịch sử và tối thiểu 7 ngày vận hành song song, gồm ngày không có đơn, ngày hoàn và một lần sửa chi phí. Nếu thiếu trường hợp thực, dùng dữ liệu kiểm thử cách ly. Ghi báo cáo nguồn, mốc chốt, chênh lệch, người giải quyết và chữ ký. Không bật cho khách khác chỉ dựa vào kết quả của một doanh nghiệp.

Khi khách rời dịch vụ, xác minh người yêu cầu, dừng lịch và tính phí, xuất dữ liệu đúng phạm vi, xác nhận khách nhận được, thu hồi bí mật, phiên và quyền hỗ trợ. Xóa dữ liệu hoạt động và tệp theo thời hạn đã ký, ghi thời hạn hết hiệu lực của bản sao lưu và áp dụng lại danh sách xóa nếu phải khôi phục. Bàn giao biên bản hoàn tất.

## 7. Điều kiện trực dịch vụ D10

Điền mức phục vụ theo từng hợp đồng. Đồng hồ tính từ lúc hệ thống giám sát phát hiện hoặc khách báo, lấy mốc sớm hơn. Tách thời gian xác nhận tiếp nhận, khoanh vùng, cập nhật tiếp theo và khôi phục. Không hứa thời gian phục hồi của nguồn ngoài do khách kiểm soát.

| Mức | Ví dụ | Việc cần làm và đầu mối |
|---|---|---|
| S1 | Sai quyền giữa hai doanh nghiệp, phát lệnh trái phép, mất dữ liệu | Người trực cô lập ngay, báo phụ trách sự cố và chủ dữ liệu theo kênh thỏa thuận. Giữ bằng chứng, chặn mở rộng |
| S2 | Báo cáo sai trong một shop, nhiều người không đăng nhập được, lô kẹt quá hạn | Phụ trách tích hợp khóa phần sai, hướng dẫn dùng nguồn gốc, xác định mốc cập nhật kế tiếp |
| S3 | Một bản xuất lỗi, hướng dẫn vận hành hoặc sai trình bày | Hỗ trợ ghi phiếu, tái hiện với dữ liệu đã lọc và xác nhận lại sau sửa |

D10 phải ghi khung giờ và múi giờ trực, người chính, dự phòng, số phút tối đa để phản hồi từng mức, chu kỳ cập nhật, quyền tạm dừng và người mở lại. Nếu khách yêu cầu trực ngoài giờ mà chưa bố trí người, ghi rõ giới hạn trước khi ký.

**Đo mục tiêu** — Độ sẵn sàng tháng = số phút phục vụ thành công / số phút thuộc cửa sổ cam kết × 100. Thống nhất điểm đo, cách xử lý bảo trì và trường hợp đọc được dữ liệu cũ. Báo cáo sẵn sàng và độ mới nguồn là hai chỉ số riêng. RPO đo khoảng thời gian giữa giao dịch cuối trước sự cố và giao dịch cuối phục hồi được. RTO đo từ mốc sự cố đến lúc luồng đọc, quyền và số đối chứng được kiểm tra đạt. Lưu bằng chứng chạy theo [21](21-release-review.md).
