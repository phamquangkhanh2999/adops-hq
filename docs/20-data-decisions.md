# 20 · Hợp đồng chốt số và xử lý quyết định đồng thời
[Hồ sơ](../README.md) · [Công thức](18-measurement.md) · [Quy tắc](08-automation.md)

Phần này xác định hành vi bắt buộc cho P02, P06–P09. Số ví dụ là dữ liệu tổng hợp. Các trường hợp phải chốt với khách được đánh dấu D9.

## 1. Chọn đúng mức báo cáo

Mức dữ liệu là tập khóa nhỏ nhất mà nguồn xác nhận được. Ví dụ chi phí theo người/ngày không xác nhận được chi theo shop/ngày nếu người đó chạy nhiều shop. Quyết định khả năng hiển thị từng chỉ số độc lập.

| Nguồn chi | Nguồn đơn | Được hiển thị | Cần chặn |
|---|---|---|---|
| Nhân viên U1, cả ngày, không có shop | Đơn của U1 theo S1 và S2 | Tổng chi và CPQC U1 nếu cùng phạm vi, đủ quyền, đủ cả hai nguồn | CPQC riêng từng shop, từng campaign và so trong ngày |
| Shop S1, cả ngày | Đơn S1 có mã nhân viên | Chi và CPQC shop, doanh thu theo nhân viên | Tự chia chi cho người theo doanh thu |
| M1/C42 có chi theo ngày | Có đơn chưa gắn có thể thuộc C42 | Chi, doanh thu đã gắn và doanh thu chưa phân bổ theo đúng quyền | Dùng số tạm để đề nghị cắt hoặc tăng chi |
| Kênh đã có chi, POS trễ | Chưa đủ đơn | Số chi có mốc nguồn. Cảnh báo trần độc lập khi chi được xác minh | CPQC, ROAS và nhận định về chuyển đổi trong kỳ thiếu |
| POS đã đủ, sổ chi chưa chốt | Đủ đơn | Doanh thu và số đơn | Gán chi = 0, ROAS vô hạn hoặc kết luận chạy tốt |
| Nguồn đã xác nhận không có chi và có đơn | Cùng phạm vi | Chi 0, CPQC 0% khi doanh thu dương, ROAS chưa xác định | Gắn toàn bộ đơn hữu cơ cho quảng cáo |

**Ví dụ bắt buộc** — U1 khai 900.000 VND cho S1 và S2, doanh thu hợp lệ lần lượt là 2 và 1 triệu. Người xem đủ hai shop và có quyền tổng được thấy 30% theo người. Người chỉ xem S1 thấy doanh thu 2 triệu, không được thấy 900.000 hay 30%. Nếu có phân bổ được xác nhận 700.000 và 200.000, tỷ lệ hai shop là 35% và 20%. Tổng chi vẫn là 900.000. Ghi phiên bản phân bổ, không cộng thêm dòng tổng.

## 2. Phiếu D9 cho mỗi nguồn

| Cần xác nhận | Giá trị phải ghi được trong cấu hình |
|---|---|
| Báo cáo đối chứng | Tên báo cáo, nguồn POS hay CMS, phiên bản công thức, bộ lọc, trạng thái đơn, tag, đơn xóa, kỳ tạo hay kỳ ghi nhận |
| Chi phí | Chọn trường chính, người chịu trách nhiệm và thời điểm chốt. Phân biệt chi do nhân viên khai, số công ty xác nhận và chi phí khác. Không tự cộng các trường |
| Khóa | Mã nguồn logic ổn định, shop, tài khoản, dòng, mức dữ liệu. Giữ ID có số 0 đầu. Đổi thông tin đăng nhập không tạo namespace dữ liệu mới |
| Tiền | Mã tiền, hướng tỷ giá, nguồn tỷ giá, số chữ số, cách và bước làm tròn. Không tự ép mỗi dòng về số nguyên VND |
| Thời gian | Múi giờ IANA, thời điểm bắt đầu ngày nghiệp vụ, lịch chốt, dung sai trễ, số ngày quét bù và độ trễ ghi nhận đơn |
| Độ đầy đủ | Tập shop, người và tài khoản dự kiến theo thời gian, ngày không hoạt động, người xác nhận số 0 và trường hợp rút khỏi kỳ |
| Chuyển nguồn | Ngày hiệu lực cho từng chỉ số và phạm vi, kỳ chạy song song, người duyệt, cách quay về phiên bản trước |

R1 mặc định ngày lịch bắt đầu lúc 00:00 tại múi giờ nguồn. Nếu nguồn dùng ca qua đêm thì lưu ca riêng và báo cáo ngày vẫn theo quy tắc đã chốt. Không tách dòng tổng ngày sang múi giờ khác khi thiếu dữ liệu chi tiết. Dữ liệu gốc giữ chính xác đến độ phân giải nguồn. Tổng hợp bằng decimal, kiểm tra ngưỡng trước khi rút gọn trình bày. Nếu nguồn đối chứng làm tròn theo bước khác, tái hiện và ghi rõ bước đó trong formulaVersion.

## 3. Lô dữ liệu và snapshot

- **Chế độ upsert** nhận thay đổi theo ID và phiên bản. Bản mới nhất có hiệu lực. Thiếu dòng không xóa bản cũ. Đơn bị xóa cần cờ hoặc sự kiện chính thức. Đơn đổi ngày hoặc shop phải tính lại cả phạm vi cũ và mới sau khi xác minh khóa liên kết.
- **Chế độ replace_scope** chỉ thay trọn tập ngày, nguồn, mức và phạm vi đã khai báo. Yêu cầu xác nhận hoàn tất, số phần, checksum từng phần, tổng dòng và tổng tiền. Thiếu phần hoặc số lượng giảm bất thường thì tạm giữ để rà soát. Không thay toàn kỳ bằng tệp rỗng chỉ vì lỗi API.
- Định danh lô theo org, nguồn logic, schema, loại dữ liệu, chế độ, phạm vi và mã lô. Cùng mã lô khác checksum trả xung đột. Cùng dữ liệu khác mã lô không nhân số nhờ khóa nghiệp vụ. Khi nguồn tạo lại ID dòng mỗi lần xuất, chỉ cho thay trọn phạm vi đã xác nhận.
- Tại bước xem trước, lưu dấu dữ liệu, phiên bản ánh xạ và phiên bản phạm vi đích. Khi commit, khóa phạm vi, kiểm tra lại ba giá trị, quyền và kỳ hiệu lực. Nếu đã có người công bố lô khác, trả 409 và yêu cầu xem trước lại.
- Tổng hợp riêng từng nguồn trước khi ghép. Xây bản mới ở vùng tạm. Chỉ chuyển con trỏ bản hiện hành và ghi outbox trong giao dịch khi các bất biến đạt. Lô lỗi không thay thế bản tốt. Mốc đọc kỹ thuật của nguồn khác mốc công bố báo cáo.
- Mỗi snapshot lưu sourceRunIds, phiên bản quy tắc, tỷ giá, mapping, phạm vi, asOf và trạng thái theo chỉ số. Sửa đơn muộn phát sinh bản mới theo kỳ gốc. Nếu hóa đơn đã chốt, xử lý điều chỉnh theo [12](12-saas-business.md), không sửa lịch sử.
- Hoàn tác lô sai bằng bản hiệu chỉnh mới tham chiếu lô gốc. Tính lại các kỳ chịu ảnh hưởng theo nguồn hợp lệ và những cập nhật đến sau. Không lùi thẳng toàn bộ cơ sở dữ liệu.

### Ví dụ phản hồi bị thiếu một nguồn

```json
{
  "snapshotId": "S20-v3",
  "businessDate": "2026-12-20",
  "timeZone": "Asia/Bangkok",
  "asOf": "2026-12-21T00:15:00Z",
  "grain": "owner_day",
  "metrics": {
    "spend": {"value": "900000", "currency": "VND", "status": "complete"},
    "validRevenue": {"value": null, "status": "incomplete", "reason": "POS_LATE"},
    "cpqc": {"value": null, "status": "incomplete", "reason": "POS_LATE"}
  },
  "capabilities": {"canCompareHourly": false, "canReviewConversion": false}
}
```

Không nhét doanh thu ngày trước vào số ngày mới. Nếu cần hiển thị bản gần nhất thì trả trường tham chiếu riêng và ghi ngày ngay trên thẻ. Đổi từ bản tạm sang bản đủ chỉ khi các nguồn của chỉ số đó cùng đáp ứng cấu hình. Một số liệu không được cấp quyền bị loại khỏi phản hồi, không gợi ý giá trị qua lý do lỗi.

## 4. Hợp đồng API và xung đột

| Tình huống | Hành vi máy chủ | Hành vi giao diện |
|---|---|---|
| Xem trang sau trong khi số liệu đang đổi | Cursor gắn org, phạm vi quyền, snapshot, bộ lọc, sort và khóa phân xử cuối. Không tự nhảy sang snapshot mới | Thông báo có bản mới, cho làm mới từ trang 1 |
| Cursor hết hạn hoặc khác bộ lọc | Trả 409 CURSOR_STALE nếu vẫn có quyền | Tải lại từ đầu, giữ bộ lọc hợp lệ |
| Gửi lại cùng yêu cầu do mất phản hồi | Kiểm tra quyền lại, sau đó tra khóa và dấu nội dung. Nếu đã hoàn tất, trả kết quả đã cam kết trước khi xét version cũ | Hiển thị mã việc cũ, không báo tạo việc mới |
| Cùng khóa nhưng khác dữ liệu | 409 IDEMPOTENCY_CONFLICT | Cho xem lại. Chỉ tạo khóa mới cho ý định mới |
| Hai người duyệt với khóa khác nhau | Khóa cùng đề xuất, một quyết định cuối, một việc gốc. Người đến sau nhận 409 ALREADY_DECIDED | Hiện người vừa xử lý trong quyền được phép |
| Snapshot làm căn cứ đã bị thay, chính sách đã thay hoặc hết hạn | 409 REVIEW_STALE, không tạo việc | So sánh hai phiên bản và yêu cầu duyệt đề xuất mới |
| Người nhận mất quyền trước khi ghi | 422 ASSIGNEE_UNAVAILABLE nếu người gọi còn quyền | Yêu cầu chọn người khác. Không tự chuyển dữ liệu sang nhóm khác |
| Người gọi đã mất quyền | 403 hoặc 404 theo phạm vi, kể cả với khóa đã dùng | Bỏ dữ liệu đang xem và dừng gửi lại |

**Ví dụ yêu cầu** — POST /api/v1/orgs/T1/reviews/R7/decisions với Idempotency-Key riêng cho thao tác. Trường action nhận assign hoặc reject. Với assign cần assigneeId và dueAt trong tương lai. Với reject cần reason, không nhận người và hạn. Các URL nghiệp vụ có cùng quy tắc kiểm tra phiên.

```json
{
  "action": "assign",
  "version": 3,
  "snapshotId": "S20-v4",
  "assigneeId": "U1",
  "dueAt": "2026-12-21T05:00:00Z",
  "reason": "Kiểm tra mã nguồn C42 và gửi bằng chứng"
}
```

Thành công trả 201 với decisionId, taskId, reviewVersion và requestId. Từ chối thành công cũng tạo decision nhưng taskId là null. Dấu nội dung gồm route và ID đối tượng, body đã chuẩn hóa và phương thức. Ràng buộc duy nhất theo nghiệp vụ vẫn tồn tại khi bản ghi chống trùng đã hết hạn. Kiểm tra lại snapshot, quyền và phiên bản trong cùng giao dịch theo thứ tự khóa thống nhất. Không gọi nhà cung cấp ngoài trong giao dịch.

## 5. Bộ kiểm thử phối hợp

| Mã | Thực hiện | Kết quả bắt buộc |
|---|---|---|
| C01 | Dùng ví dụ người U1 và tài khoản chỉ xem S1 | Không lộ chi hay tổng ngoài quyền qua biểu đồ, export hoặc AI |
| C02 | Đổi mật khẩu kết nối rồi nhập cùng kỳ với mã lô khác | Không nhân đôi đơn và chi |
| C03 | Nhập thay thế 2 trong 3 phần, sau đó đủ 3 phần | Bản cũ không đổi cho đến khi đủ, công bố một lần |
| C04 | Đổi đơn từ hợp lệ sang hủy giữa lúc đang xem báo cáo | Trang sau và tệp xuất giữ cùng snapshot, phiếu chờ duyệt dựa trên snapshot cũ bị chặn |
| C05 | Mất phản hồi sau commit rồi gửi lại, tiếp theo dùng khóa khác | Trả một taskId cũ cho yêu cầu trùng, 409 cho quyết định khác |
| C06 | Chi đã vượt trần và POS trễ | Vẫn báo trần theo khoản chi hợp lệ, không nhận xét hiệu quả chuyển đổi |
| C07 | Tệp chi ngày ở múi giờ khác, không có chi tiết giờ | Hiện riêng theo nguồn, không tự chia cho hai ngày địa phương |
| C08 | Người duyệt mất quyền sau lần thành công rồi gửi lại khóa cũ | Không trả nội dung quyết định hoặc tên người nhận |
