# 21 · Biên bản rà soát trước khi lập trình
[Hồ sơ](../README.md) · Bản 0.3 · 21/12/2026

**Kết luận** — Đã rà đặc tả trên nền commit 96c610d. Có thể ước lượng và chia việc theo [14](14-roadmap.md). Trước khi bắt đầu viết ứng dụng cần chủ sản phẩm duyệt phạm vi. Việc kiểm tra tài liệu và tính lại ví dụ không chứng minh ứng dụng, kết nối, bảo mật hay hiệu năng đã đạt.

## 1. Các điểm thay đổi và cách xác nhận

| Mức ưu tiên | Khoảng trống ở bản trước | Quyết định đề xuất | Đối chứng |
|---|---|---|---|
| Chặn dùng dữ liệu thật | Chưa có vòng đời mời, khôi phục, thu hồi và quyền hỗ trợ | Chốt D8, kiểm tra quyền ở cả worker, stream và export | [19 · I01–I06](19-access-lifecycle.md) |
| Chặn công bố báo cáo | Chi theo người có thể bị hiểu thành chi từng shop | Chỉ mở mức đã chứng minh và có quyền. Không phân bổ ngầm | [20 · C01–C04](20-data-decisions.md) |
| Chặn giao việc | Chưa phân biệt retry thành công với xung đột quyết định | Trả quyết định đã lưu sau khi kiểm quyền, chống trùng cả khóa và nghiệp vụ | [20 · C05, C08](20-data-decisions.md) |
| Chặn kết luận sai | Điều kiện trễ POS dễ che khuất chi đã vượt trần | Đánh giá cảnh báo chi và chuyển đổi riêng, không tăng giảm tiền | [08 · A08](08-automation.md), [20 · C06](20-data-decisions.md) |
| Chặn phát hành | Thiếu tiêu chí kết thúc chạy song song và bằng chứng phục hồi | Chỉ mở cho phạm vi có biên bản, mốc quay lui và người trực | [03](03-launch.md) và mục 3 bên dưới |
| Cần trước thiết kế | Dùng số trang ở giao diện nhưng API trả cursor, thiếu chế độ khi khách chưa bật AI | Chốt điều hướng tiến/lùi theo snapshot và bộ tính năng thuần nghiệp vụ | [13](13-ui-ux.md), [07](07-agent-engine.md) |
| Cần trước báo giá | Dễ lẫn khoản đang giữ và phí đã phát sinh, thiếu điều kiện thu ngoài gói | Tách hạn mức, tiêu thụ, ước phí và phê duyệt bổ sung | [12](12-saas-business.md) |

## 2. Các quyết định còn mở

| Cổng | Ai quyết định | Đầu vào bắt buộc | Nếu chưa có |
|---|---|---|---|
| Bắt đầu phát triển | Chủ sản phẩm | D1–D3, D6 và danh sách màn hình R1. Chọn một người chịu trách nhiệm nghiệm thu | Giữ kho ở trạng thái tài liệu |
| Nhận khách | Chủ sản phẩm và người mua | D4–D5, D8–D10, yêu cầu kết nối, phí và dữ liệu được phép | Chỉ khảo sát và dùng ví dụ giả lập |
| Bật AI | Chủ dữ liệu và phụ trách dịch vụ | D7, kiểm tra bộ câu hỏi 07, hạn mức và tình huống mất quyền | Giữ AI tắt, báo cáo và giao việc thủ công vẫn dùng được sau khi nghiệm thu riêng |
| Mở báo cáo | Người đối soát và trưởng nhóm | Chọn D9, nghiệm thu theo chiều dữ liệu và mốc chốt | Chặn phần chưa đạt, không hứa cấp chiến dịch |
| Bàn giao | Đại diện khách và nhà cung cấp | Tất cả điều kiện bắt buộc đã ký, kiểm tra dưới đây có bằng chứng | Tiếp tục vận hành hệ thống hiện có |
| Quyền thực thi quảng cáo | Chủ ngân sách và kỹ thuật | Chỉ R3, phụ lục riêng và G04–G06 | Không đăng ký công cụ ghi vào kênh |

**Phân định điều kiện bắt đầu.** P01 có thể ghi D4, D5, D7–D10 là chưa quyết định kèm người phụ trách và mốc phải chốt. P02 thiết kế được với mẫu giả lập nhưng không được ký đạt tích hợp bằng mẫu đó. Không yêu cầu một doanh nghiệp cung cấp dữ liệu thật chỉ để xây lõi dùng chung.

## 3. Kịch bản nghiệm thu từ đầu đến cuối

| Lượt | Người thực hiện | Dữ liệu và thao tác | Bằng chứng cần lưu |
|---|---|---|---|
| 1 | Quản trị | Tạo T1 và T2 có cùng ID shop bên ngoài. Mời một nhân viên chỉ thuộc T1 và một trưởng nhóm có mặt ở cả hai | Vai trò, phạm vi, ID phiên bản quyền. Không lưu mã mời |
| 2 | Đối soát | Nhập hai tệp mẫu trong 10 cho T1, lần thứ hai giữ nguyên, sau đó gắn mã cho đơn 002 | Hai đơn, doanh thu 1 triệu, chi 350.000, CPQC 35%. Khớp từ 50% lên 100%, tổng không đổi |
| 3 | Trưởng nhóm | Bật A03 ở 30%, sàn 300.000 cho cấp chiến dịch, đủ kỳ chờ. Xem bản trước và sau khi khớp | Bản đầu chỉ yêu cầu xử lý dữ liệu ở cấp camp. Bản sau đúng một cảnh báo C42. Ngưỡng này chỉ dùng kiểm thử |
| 4 | Hai người duyệt | Cùng mở một đề xuất, thử giao hai lần và mất phản hồi | Một quyết định và một việc, có cả log lần gửi trùng |
| 5 | Nhân viên | Trả bằng chứng, giao ca, người nhận xác nhận. Sau đó đổi trạng thái đơn 002 thành không hợp lệ | Snapshot sau có 1 đơn, 600.000 doanh thu, chi 350.000, CPQC 58,33%. Không mất lịch sử xử lý |
| 6 | Quản trị | Thu quyền, đổi doanh nghiệp, tải lại báo cáo, mở tệp cũ, hỏi AI và chạy lịch | Không lộ dữ liệu, job bị chặn đúng quyền. Chỉ kiểm tra AI thật khi đã được phép |
| 7 | Người trực | Ngừng worker khi đã ghi outbox, khởi động lại, diễn tập khoanh vùng khách lỗi và phục hồi | Một thông báo cho mỗi sự kiện hợp lệ, không cấp lại quyền đã thu hồi, có thời gian và số bản ghi so khớp |

## 4. Quy trình ngày mở dịch vụ

- **Trước mở** — Lập danh sách người trực chính và dự phòng, kênh liên lạc, giờ dịch vụ và ngưỡng phải thông báo. Chốt kỳ đối chứng, phiên bản, migration và khả năng quay lui. Kiểm tra khôi phục đã chạy thực tế ở môi trường cô lập, ghi RPO/RTO đo được.
- **Chạy song song** — Giữ CMS làm nguồn đối chứng. Tắt phát thông báo diện rộng. Mỗi ngày so số đơn, doanh thu và chi theo cùng mốc. Ghi sai lệch theo ngày và người giải quyết. Đề xuất 30 ngày lịch sử và 7 ngày liên tiếp như 03. Ngoại lệ về thời lượng phải có xác nhận và nêu giới hạn.
- **Mở giới hạn** — Chỉ bật cho shop đã ký. Xác minh đăng nhập, trang tổng, nguồn, phân quyền, hàng đợi, tải tệp và giao việc. Đối chiếu lại sau lần chạy định kỳ đầu tiên. AI có cờ độc lập.
- **Quay lui** — Khi phát hiện lộ dữ liệu, ghi sai, thông báo trùng hàng loạt hoặc tổng không khớp, người trực có quyền dừng phạm vi lỗi ngay. Tắt job, đóng xuất, giữ bằng chứng và quay về báo cáo nguồn. Đối với lỗi chéo khách chưa khoanh vùng thì dừng toàn bộ chức năng bị ảnh hưởng. Chỉ mở lại sau khi có đối soát và người duyệt.
- **Sau mở** — Kiểm tra ngày đầu và cuối tuần đầu. Đo số phút tổng hợp, số lần cảnh báo sai, việc trễ, mức dùng AI và sự cố. Ghi kết quả kể cả khi không đạt mục tiêu để quyết định sửa quy trình hoặc giảm phạm vi.

## 5. Phiếu ký nhận

| Trường | Giá trị |
|---|---|
| Mã phiên bản, tổ chức, shop, mức phân tích và nguồn đối chứng | Chưa điền |
| Kỳ đối chiếu, mốc dữ liệu, quy tắc tiền tệ, số sai lệch chưa giải thích | Chưa điền |
| Bộ test, kết quả, ngày chạy và liên kết bằng chứng đã ẩn dữ liệu | Chưa chạy |
| Phục hồi, tải, chi phí, quyền, giao việc, thu hồi và xuất | Chưa chạy |
| Phần bị tắt, lý do, người chịu trách nhiệm và ngày xem lại | Chưa điền |
| Người duyệt, quyết định mở hay hoãn, thời điểm và người trực | Chưa duyệt |

Không đưa tên người mua hàng, mã truy cập, dữ liệu thật hoặc biên bản khách đã ký vào kho tài liệu dùng chung. Lưu bằng chứng chi tiết ở nơi riêng có quyền theo hợp đồng.
