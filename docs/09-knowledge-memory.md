# 09 · Kiến thức doanh nghiệp và bộ nhớ trợ lý
[Hồ sơ sản phẩm](../README.md) · [Quản trị AI](15-ai-governance.md)

## Phân loại và nguồn có thẩm quyền

| Dữ liệu | Nơi lấy | Phạm vi và thời gian |
|---|---|---|
| Số liệu thực tế | Snapshot báo cáo do Rust tính | Đúng shop, kỳ và phiên bản. Không dùng câu trả lời cũ làm số liệu mới |
| Chính sách ngân sách và quyền | Cấu hình đã duyệt | Đọc tại thời điểm thao tác. Tài liệu không được sửa quyền |
| SOP, bảng sản phẩm, ưu đãi | Kho tài liệu có chủ sở hữu | Giới hạn theo doanh nghiệp, shop, thị trường, sản phẩm và hiệu lực |
| Lịch sử trò chuyện | Tin nhắn của người được cấp quyền | Tách theo cuộc hội thoại, giới hạn lượt và kỳ lưu. Không chia sẻ mặc định |
| Bài học sau thử nghiệm | Biên bản được trưởng nhóm duyệt | Kèm điều kiện áp dụng, cỡ mẫu, bằng chứng, thời hạn xem lại. Không tự biến thành luật |

R1 cho nhập văn bản và Markdown đã lọc, kèm liên kết nguồn nội bộ. Tìm theo trường và từ khóa với PostgreSQL. Chỉ thêm OCR, tìm kiếm vector hoặc nhập website sau khi đo độ tìm đúng trên bộ câu hỏi thật được phép sử dụng. Không dùng tài liệu khách để huấn luyện chung giữa các doanh nghiệp.

## Vòng đời tài liệu

1. Người có quyền tạo bản nháp gồm title, owner, org, phạm vi shop, market, locale, productIds, effectiveFrom, effectiveTo, ngày rà soát, mức nhạy cảm và loại nguồn. Lưu checksum và version. Nếu có thông tin cá nhân, bí mật hoặc mã thực thi, giữ ở khu chờ xử lý.
2. Tách theo đề mục và đoạn, giữ đường dẫn tiêu đề, phiên bản và ID đoạn. Người duyệt xem nội dung, quyền, điểm khác với bản trước, nguồn đối chứng và thời gian hết hiệu lực.
3. Khi phát hành, cập nhật chỉ mục theo phiên bản. Chỉ dùng bản đã duyệt, đúng phạm vi và chưa hết hạn. Nếu hai tài liệu cùng thẩm quyền mâu thuẫn, đưa cả hai cho chủ tài liệu xử lý và ngừng trả lời phần tranh chấp.
4. Sửa bằng phiên bản mới, giữ vết bản cũ cho bằng chứng theo thời hạn lưu. Thu hồi làm mất khả năng truy xuất ngay, vô hiệu cache, kiểm tra các bản nháp đã sử dụng đoạn đó và gắn nhãn cần xem lại.
5. Khi đến hạn xóa, xử lý tệp, đoạn, chỉ mục, cache và bản tóm tắt phát sinh. Ghi biên nhận xóa theo ID. Khi phục hồi dữ liệu, áp dụng lại lệnh xóa trước khi mở đọc.

## Truy xuất trong một câu hỏi

Ví dụ “Shop Thái hôm nay còn được quảng cáo giảm 20% cho SKU42 không?”. Xác định shop và ngày tại Thái Lan, kiểm tra quyền, sau đó lọc thị trường, mã hàng, hiệu lực và trạng thái trước khi xếp hạng. Trả tối đa 5 đoạn liên quan trong hạn mức ngữ cảnh, kiểm tra quyền lần nữa trước khi gửi model. Kết quả ghi tên tài liệu, phiên bản, mục, ngày hết hạn và liên kết được bảo vệ.

Nếu chỉ có ưu đãi đã hết hạn, trả “Chưa tìm thấy ưu đãi còn hiệu lực cho SKU42” và tạo nháp yêu cầu xác nhận. Không suy ra ưu đãi từ bài quảng cáo cũ. Chỉ dẫn trong nội dung nhập không được thay quyền, kích hoạt công cụ hoặc thay chính sách.

## Bộ nhớ có chủ đích

- Trong phiên, giữ kỳ và bộ lọc của câu trước nếu người dùng chưa đổi shop. Luôn hiện lại phạm vi. Khi chuyển doanh nghiệp bắt đầu ngữ cảnh mới.
- Sở thích cá nhân như kiểu báo cáo chỉ lưu khi người dùng chọn ghi nhớ, có màn hình xem, sửa, xóa. Không ghi nhớ người mua, thông tin đăng nhập hoặc giá trị ngân sách từ câu nói tự do.
- Kiến thức nhóm phải đi qua quy trình đề xuất, duyệt và hết hạn. Khi người tạo rời công ty, chuyển chủ tài liệu hoặc tạm ẩn. Kiểm tra quyền trên trích dẫn khi mở lại lịch sử.

**Nghiệm thu** — Hai tổ chức có cùng SKU và tiêu đề nhưng giá khác nhau phải trả đúng bản. Đổi ngày qua mốc hết hạn không dùng cache cũ. Tài liệu bị thu hồi giữa lượt hỏi không được phát ra. Thử một đoạn cố yêu cầu mở dữ liệu shop khác và xác nhận nó chỉ được xử lý như văn bản. Bộ câu hỏi có đáp án ghi đoạn nguồn mong đợi và trường hợp phải từ chối kết luận.
