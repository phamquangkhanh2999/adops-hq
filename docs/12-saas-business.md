# 12 · Gói dịch vụ, chi phí và thanh toán
[Hồ sơ sản phẩm](../README.md) · [Quy trình bán và vận hành](03-launch.md)

## 1. Gói bán theo nhu cầu

Đề xuất để thảo luận với khách. Chỉ niêm yết tính năng đã nghiệm thu. Tên gói là cấu hình thương mại, không dùng làm điều kiện phân quyền trong mã.

| Gói | Khách phù hợp | Phạm vi và cách giới hạn |
|---|---|---|
| Team | Một nhóm, báo cáo theo ngày | R1, số shop, thành viên, kỳ lịch sử, lượt xuất, ngân sách AI và lịch chạy theo hợp đồng |
| Growth | Nhiều shop, cần phân tích trong ca | Team cộng tài khoản quảng cáo, nguồn theo giờ và studio nháp khi R2 sẵn sàng |
| Enterprise | Phân quyền phức tạp hoặc yêu cầu vận hành riêng | Hạn mức thỏa thuận, hỗ trợ và tích hợp theo phụ lục. SSO, cài riêng và quyền ghi cần khảo sát riêng |

Mỗi đơn dịch vụ phải điền mã khách, đơn vị thanh toán, tiền tệ, ngày bắt đầu, múi giờ tính kỳ, gói và version, hạn mức, đơn giá, người duyệt, chính sách đổi gói, ngày thanh toán, thời gian gia hạn, quyền xuất và ngày xóa. Báo giá ghi phần phí quảng cáo do khách trả cho kênh tách riêng.

## 2. Đơn vị tính và chống tính hai lần

- Một doanh nghiệp là ranh giới hợp đồng mặc định. Shop tính theo mã nguồn đã kích hoạt duy nhất trong doanh nghiệp. Kết nối lại cùng shop không tạo thêm đơn vị tính phí.
- Thành viên tính theo membership đang hoạt động. Không tính lời mời đang chờ hoặc tài khoản hỗ trợ tạm. Tài khoản quảng cáo theo cặp kênh và ID, không tính theo số chiến dịch.
- Tác vụ AI ghi model, phiên bản bảng giá, token vào/ra, đơn vị ảnh hoặc video, chi phí gốc, tỷ giá đã chốt, runId và providerRequestId. Mỗi khoản phát sinh có ID duy nhất. Lần gọi lỗi do hệ thống ghi vào chi phí nội bộ để đối soát, không tự động thu thêm của khách.
- Trước lượt chạy, tính trần chi và giữ trong giao dịch. Chỉ cho phép nếu đã dùng + đang giữ + dự toán mới ≤ hạn mức. Khi hoàn tất ghi chi thực tế và giải phóng phần dư. Nếu không rõ kết quả, chuyển trạng thái chờ đối soát và không trừ hai lần.
- Sổ hạn mức AI khác sổ ngân sách chạy quảng cáo. Đơn vị tiền và người có quyền nâng trần được hiển thị trên cả hai màn hình. Không tự chuyển hạn mức giữa doanh nghiệp, shop hoặc hai loại ngân sách.

**Ví dụ tính quota** — Hạn mức AI 1 triệu, đã dùng 760.000, đang giữ 150.000. Còn khả dụng 90.000. Yêu cầu giữ thêm 100.000 bị chặn. Khi việc trước chỉ dùng 120.000, tổng đã dùng 880.000, không còn giữ, khả dụng 120.000. Gửi một cảnh báo vượt 80% trong kỳ. Nếu sau đó hết quota, duy trì báo cáo và phân công thủ công.

## 3. Giá thành và mẫu báo giá nội bộ

Ví dụ giả định mỗi tháng gồm hạ tầng phân bổ 600.000, AI 700.000, hỗ trợ 500.000, giám sát và sao lưu 200.000. Tổng 2 triệu. Với mục tiêu lãi gộp 50%, giá cần đạt là 2 triệu / (1 − 0,5) = 4 triệu đồng/tháng trước khoản thuế và điều chỉnh theo hợp đồng. Nếu chi phí AI gấp đôi mà giá giữ nguyên, lãi gộp còn 32,5%. Đây là bài toán độ nhạy, không phải giá chào.

| Dòng báo giá | Số lượng và cơ sở | Đơn giá cần chốt |
|---|---|---|
| Thiết lập một lần | Số ngày công kết nối, đối soát, đào tạo | ____ |
| Thuê bao tháng | Số shop, ghế, lịch sử, tác vụ và phạm vi hỗ trợ kèm theo | ____ |
| Bổ sung | Số shop hoặc quota tăng thêm đã được duyệt | ____ |
| Theo yêu cầu | Nhập lịch sử sâu, kết nối mới, cài riêng, trực ngoài giờ | ____ |

## 4. Vòng đời dịch vụ và đối soát kế toán

Chờ hợp đồng → chờ thiết lập → hoạt động → gia hạn hoặc quá hạn → giới hạn dịch vụ → bàn giao → đóng. Chỉ người quản trị dịch vụ có quyền thay gói dựa trên phê duyệt được ghi nhận. Tách vai trò lập hóa đơn và xác nhận thu. R1 dùng kế toán thủ công, không lưu số thẻ.

1. Tạo phiên bản gói theo ngày hiệu lực. Nâng giữa kỳ chỉ sau khi có phụ lục giá và cách tính theo ngày. Hạ gói áp dụng kỳ kế tiếp theo mặc định. Nếu vượt số lượng mới, yêu cầu khách chọn tài nguyên tạm ngừng trước khi đổi.
2. Chốt usage theo kỳ nửa mở, khóa bảng giá áp dụng cho từng lượt. Lập bản đối soát có các khoản giữ chưa hoàn thành, điều chỉnh và số đã thu. Sửa sai bằng dòng bù có lý do và liên kết chứng từ.
3. Quá hạn theo hợp đồng, thông báo chủ tài khoản và dừng tác vụ phát sinh chi phí theo lịch. Giữ quyền xuất trong thời hạn bàn giao. Gia hạn khôi phục đúng quyền, không chạy dồn các tác vụ AI mất phí.
4. Khi chấm dứt, thực hiện checklist ở [03](03-launch.md), xác nhận ngừng tính phí và lưu biên nhận. Tách chứng từ cần lưu khỏi dữ liệu phân tích hết hạn.

**Nghiệm thu** — Hai yêu cầu giữ cùng lúc không vượt trần. Gửi lại cùng sự kiện không ghi chi lần hai. Đổi gói không sửa kỳ đã chốt. Người chỉ quản lý quảng cáo không sửa gói. Doanh nghiệp hết quota vẫn đọc báo cáo và xuất theo hợp đồng.

## 5. Chốt kỳ có khoản đang giữ

Tiền đang giữ làm giảm khả năng nhận thêm việc nhưng chưa phải chi phí thực tế hoặc khoản phải thu. Hạn mức trong gói cũng không phải chi phí cộng thêm vào hóa đơn thuê bao. Phiếu sử dụng hiển thị riêng đã dùng, đang giữ, còn có thể dùng và chi ngoài gói đã được phê duyệt. Cảnh báo mức dùng dựa trên chi đã xác nhận. Nếu bị chặn do khoản giữ thì nêu lý do riêng.

Một lượt bắt đầu trước nửa đêm và kết thúc sau khi đổi kỳ vẫn gắn với kỳ và bảng giá khi tạo khoản giữ. Giữ số dư chưa đối soát ở kỳ cũ. Nếu quá hạn đối soát, tạo việc cho kế toán, không tự đặt chi phí bằng 0 hoặc ghi thành phí đủ trần. Kỳ đã khóa nhận chứng từ điều chỉnh có tham chiếu khi có số xác nhận. Một request gửi lại không phát sinh dòng phí mới. Khi khách không đồng ý vượt gói, hệ thống ngừng nhận lượt phát sinh chi thay vì tự tính phí.
