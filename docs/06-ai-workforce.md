# 06 · Nhân viên AI và trách nhiệm con người
[Hồ sơ sản phẩm](../README.md) · [Bộ điều phối](07-agent-engine.md) · [Chính sách](15-ai-governance.md)

## Mô hình tổ chức

Mỗi doanh nghiệp chọn bộ vai trò và phạm vi được dùng. R1 triển khai một bộ điều phối, các công cụ tính toán và các mẫu nhiệm vụ. Tên vai trò giúp người sử dụng biết ai đang xử lý. Không cần duy trì một tiến trình hoặc một thuê bao mô hình riêng cho từng nhân viên. Một nhiệm vụ chỉ có một người chịu trách nhiệm cuối cùng.

| Vai trò | Nhận gì | Được làm và phải bàn giao | Người chịu trách nhiệm |
|---|---|---|---|
| Điều phối · R1 | Yêu cầu người dùng hoặc lịch | Xác định kỳ và phạm vi, tách bước, trả danh sách việc và phần chưa giải quyết | Trưởng nhóm |
| Phân tích dữ liệu · R1 | Snapshot và độ đầy đủ | So kỳ, giải thích chỉ số, liệt kê dữ liệu chưa khớp, trả liên kết nguồn | Người đối soát |
| Trợ lý Ads · R1 | Kế hoạch, chính sách, chỉ số hợp lệ | Soạn checklist và phiếu rà soát, nêu giả thuyết, điều cần kiểm chứng và mốc đo lại | Người chạy ads |
| Thư ký ca · R1 | Việc mở, mốc mới nhất, ghi chú do người dùng duyệt | Tóm tắt bàn giao, không tự xác nhận thay người nhận | Trưởng ca |
| Marketing và creative · R2 | Brief, sản phẩm, tài sản đã duyệt | Đề xuất góc tiếp cận, nội dung, biến thể ảnh/video và kịch bản đo | Người duyệt thương hiệu |
| Media buyer · R2/R3 | Số liệu theo giờ, lịch, giới hạn | R2 lập đề xuất. R3 chỉ gửi yêu cầu đến dịch vụ thực thi đã kiểm soát | Chủ ngân sách |
| Website · mở rộng | Mẫu trang và thông tin sản phẩm | Tạo trang nháp, checklist form và tracking | Quản trị website |
| Sales và vận hành · mở rộng | Trạng thái xử lý đã cấp quyền | Tìm điểm nghẽn, soạn việc chăm sóc và rà soát vận đơn | Quản lý bán hàng |
| Tài chính · mở rộng | Giá vốn, phí, tỷ giá và tiền thực nhận đã đối soát | Lập bảng ước tính, liệt kê chi phí thiếu, không ghi sổ hay chuyển tiền | Kế toán |

## Thiết lập một vai trò

1. Chủ doanh nghiệp chọn mẫu đã phát hành, người quản lý, shop, mục tiêu, kỳ mặc định, ngôn ngữ, nguồn kiến thức, giờ làm việc và giới hạn sử dụng. Quyền là giao của người gọi, vai trò, gói, shop và trạng thái kết nối.
2. Hệ thống liệt kê chính xác công cụ đọc, mức dữ liệu, khả năng tạo bản nháp và người duyệt. Chạy tình huống giả lập, xem dữ liệu dự kiến chuyển cho mô hình và phí tối đa.
3. Người duyệt kích hoạt phiên bản. Ghi hiệu lực từ thời điểm nào, người sửa và lý do. Thay đổi quyền cần đánh giá lại lịch đang chờ. Vô hiệu hóa vai trò sẽ ngừng nhận việc mới và đưa việc chưa xong về quản lý.
4. Trạng thái vai trò gồm chưa thiết lập, sẵn sàng, thiếu nguồn, tạm dừng và hết hạn mức. Trạng thái công việc hiển thị riêng. Không dùng chấm xanh để ngụ ý rằng bot đang làm việc khi chưa có tác vụ.

## Kịch bản phối hợp có thể kiểm thử

Yêu cầu “Tìm camp tốn tiền hôm qua, giao cho Lan xử lý”.

- Điều phối lấy ngày theo shop và xác định Lan nào trong nhóm. Nếu có nhiều người cùng tên thì yêu cầu chọn ID. Nếu người hỏi không có quyền giao, chỉ cho soạn đề nghị.
- Phân tích kiểm tra dữ liệu. Nếu chỉ có chi theo nhân viên, trả báo cáo ở cấp đó và đề nghị bổ sung mã chiến dịch. Không gán trách nhiệm cho Lan theo suy đoán.
- Trợ lý Ads nêu khoản vượt ngưỡng, nguồn, hạn đề xuất và việc cần làm. Giao diện hiển thị bản nháp, người nhận, người duyệt và tác động.
- Trưởng nhóm duyệt qua API nghiệp vụ. Lan nhận một việc, phản hồi bằng chứng, người duyệt xác nhận hoặc trả lại. Thư ký ca chỉ đưa vào bàn giao khi việc còn mở.

Mỗi lần bàn giao gồm mã lần chạy, nhiệm vụ cha, phạm vi, bản số liệu, mục tiêu, kết quả có cấu trúc, giới hạn, thời hạn và người chịu trách nhiệm. Không chuyển toàn bộ lịch sử hội thoại giữa các vai trò. Tối đa một lần trả về để bổ sung thông tin trong cùng lượt, sau đó chờ người dùng.

## Đánh giá theo tuần

Theo dõi số việc đúng phạm vi, số đề xuất cần sửa, lý do từ chối, chi phí mỗi báo cáo được sử dụng và thời gian chờ người duyệt. Không xếp hạng nhân viên theo tỷ lệ đồng ý với AI. Trường hợp sai dữ liệu chuyển về đối soát, sai hướng dẫn chuyển chủ kiến thức, lỗi quyền chuyển quản trị.

**Nghiệm thu** — Tắt vai trò trong lúc chờ không cho gọi thêm công cụ. Hai khách dùng cùng tên vai trò vẫn nhận đúng chính sách. Trợ lý không tự làm người duyệt. Tóm tắt không có dữ liệu nguồn phải chỉ rõ hạng mục thiếu.
