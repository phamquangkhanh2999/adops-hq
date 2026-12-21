# 07 · Bộ điều phối và hợp đồng công cụ
[Hồ sơ sản phẩm](../README.md) · [Kiến trúc](02-engineering.md) · [Đánh giá rủi ro](15-ai-governance.md)

## 1. Luồng xử lý một câu hỏi

1. API nhận nội dung, bộ lọc, mã hội thoại và khóa chống trùng. Kiểm tra membership, quyền shop, trạng thái gói, quota và kích thước. Gắn org, người gọi, phạm vi và request ID từ phiên đã xác thực.
2. Chuẩn hóa kỳ tương đối thành khoảng ngày cụ thể theo múi giờ đã chọn. Nếu nhiều múi giờ và chưa có quy ước, yêu cầu chọn. Câu hỏi về lợi nhuận khi chỉ có doanh thu được trả lời bằng giới hạn hiện tại.
3. Tạo run và giữ chi phí tối đa trong cùng giao dịch. Worker lấy lease. Dùng luật cho báo cáo chuẩn. Chỉ gọi mô hình khi cần hiểu ngôn ngữ hoặc tóm tắt.
4. Kiểm tra đầu vào từng công cụ theo schema chặt, giới hạn số dòng, tái kiểm tra quyền và phiên bản nguồn. Không cho mô hình đặt org, tự mở rộng phạm vi hoặc truyền truy vấn DB. Chốt một snapshot cho nhóm phép tính.
5. Xác minh đầu ra gồm mã sự kiện, tham chiếu chỉ số, giả thuyết, dữ liệu thiếu và hành động nội bộ. Mọi giá trị định lượng trong thẻ do backend dựng. Loại nhận định có số tự do không được đối chứng.
6. Ghi kết quả, usage, sự kiện và trả phần giữ còn thừa. Client mất kết nối có thể đọc run theo ID sau khi kiểm tra quyền, không tự tạo run mới.

## 2. Giao diện công cụ R1

| Tên | Đầu vào hợp lệ | Đầu ra | Lỗi cần xử lý |
|---|---|---|---|
| resolve_period | Kỳ tương đối hoặc ngày bắt đầu và kết thúc | Khoảng ngày, múi giờ, ngày chốt cuối | AMBIGUOUS_ZONE, INVALID_PERIOD |
| get_report | Kỳ, shop trong quyền, chiều phân tích, giới hạn | snapshotId, rows, completeness, asOf, metricRefs | MISSING_SOURCE, UNSUPPORTED_GRAIN |
| compare_periods | Hai snapshot tương thích, danh sách mã chỉ số | Giá trị hai kỳ và chênh lệch, phần không thể so | INCOMPARABLE_PERIODS |
| get_exceptions | Snapshot, loại quy tắc, trang | Danh sách cảnh báo, lý do, chứng cứ | STALE_SNAPSHOT |
| read_playbook | Chủ đề, sản phẩm và thị trường | Đoạn được phép, mã tài liệu, ngày hiệu lực | NO_APPROVED_SOURCE |
| draft_review | Cảnh báo, lý do, hành động từ danh sách cho phép | Bản nháp chưa gửi, hạn, người duyệt hợp lệ | REVIEW_BLOCKED |
| summarize_shift | Ca hiện hành và mốc chốt | Việc mở, người phụ trách, thay đổi có nguồn | SHIFT_NOT_FOUND |

Không cung cấp công cụ duyệt, thay đổi vai trò, gửi tin ra ngoài hoặc điều chỉnh quảng cáo cho mô hình trong R1. Hành động người dùng bấm trên giao diện vào API nghiệp vụ độc lập.

### Mẫu kết quả nội bộ để viết kiểm thử hợp đồng

```json
{
  "runId": "run-17",
  "status": "succeeded",
  "snapshotId": "s-21",
  "facts": [
    {"ref":"f1","rowId":"C42","metric":"spend_vnd","value":"6300000"},
    {"ref":"f2","rowId":"C42","metric":"valid_revenue_vnd","value":"15400000"}
  ],
  "findings": [
    {"code":"CPQC_OVER_POLICY","refs":["f1","f2"],"policyVersion":"p3"}
  ],
  "suggestion":{"kind":"draft_review","requiresHuman":true},
  "limitations":["NO_COST_OF_GOODS"]
}
```

Các mã kết thúc thành công dạng succeeded có thể kèm đề nghị cần người duyệt. Đây là trạng thái trả lời, không phải trạng thái phê duyệt. Các giá trị facts được server lấy lại từ s-21. Nếu mô hình trả ref không tồn tại, UI chỉ hiển thị bảng gốc và mã cảnh báo đã xác thực. Chi tiết truy cập lại phải kiểm tra quyền trên chính snapshot.

## 3. Trạng thái, giới hạn và khôi phục

| Trạng thái | Điều kiện chuyển | Hành vi |
|---|---|---|
| queued → running | Nhận lease còn hiệu lực | Một worker sở hữu tại một thời điểm, lưu heartbeat và số lần thử |
| running → needs_input | Thiếu kỳ, ID hoặc phạm vi | Giải phóng lease và phần dự toán chưa dùng. Khi trả lời tạo lượt tiếp theo có liên kết |
| running → succeeded / partial | Đủ kết quả hoặc chỉ có báo cáo gốc | Ghi rõ công cụ lỗi. Partial không mở thao tác phụ thuộc dữ liệu thiếu |
| running → failed / cancelled | Quá hạn, bị thu hồi quyền hoặc hủy | Dừng bước mới, đối soát chi phí đã phát sinh. Kết quả đến muộn không ghi đè trạng thái cuối |

Ngưỡng ban đầu để đo gồm 30 giây cho lượt hỏi thông thường, tối đa 3 lượt gọi mô hình và 6 công cụ, 20 dòng top mỗi lần. Retry đọc tối đa hai lần trong ngân sách thời gian với độ trễ tăng dần. Tôn trọng thời điểm cho phép thử lại của nguồn. Nếu không rõ nhà cung cấp đã tính tiền chưa, đánh dấu cần đối soát trước khi phát lại. Không lặp yêu cầu lỗi phân quyền hoặc schema.

SSE gửi eventId tăng dần trong run, các loại queued, step, facts_ready, needs_input, completed và failed. Kết nối lại đọc từ eventId cuối hoặc GET chi tiết nếu lịch sử sự kiện hết hạn. Không phát nội dung mô hình chưa kiểm chứng. Ngắt mạng giao diện không đồng nghĩa hủy công việc.

## 4. Bộ đánh giá trước đổi model hoặc prompt

Duy trì tối thiểu 30 tình huống tổng hợp có đáp án, gồm 10 câu báo cáo, 5 so sánh, 5 thiếu dữ liệu, 5 quyền và 5 lỗi nhà cung cấp. Mỗi mẫu ghi phạm vi, ảnh chụp số liệu, công cụ cho phép, mã kết quả và điều cấm. Chạy ba lượt mỗi mẫu để đo độ biến động. Chặn phát hành khi có sai số hiển thị, lộ quyền hoặc tác dụng phụ. Đề xuất tối thiểu 90% đúng ý định và đúng công cụ, so p95 độ trễ và chi phí với bản đang dùng. Giữ phiên bản trước để quay lại khi suy giảm.

## 5. Khi khách chưa bật AI hoặc tạm ngừng dịch vụ mô hình

Trước mọi yêu cầu, kiểm tra cờ doanh nghiệp, quyền người dùng, nhà cung cấp được duyệt, trạng thái dịch vụ và quota. Khi không được phép, không tạo khoản giữ, không gửi prompt hoặc tài liệu ra ngoài, không tự chuyển model. Giao diện thay ô hỏi tự do bằng lựa chọn báo cáo có sẵn theo ngày, cảnh báo, công việc và mẫu bàn giao điền tay. Không gắn tên AI cho văn bản do quy tắc sinh ra.

Phân biệt FEATURE_DISABLED, PROVIDER_UNAVAILABLE và BUDGET_EXHAUSTED với lỗi mất quyền. Lỗi quyền không được hiển thị dữ liệu thay thế. Khi đã gửi yêu cầu rồi mới thu hồi, chặn bước tiếp theo, đánh dấu cần đối soát chi đã phát sinh, không dùng câu trả lời đến muộn. QA ghi riêng kết quả luồng cơ bản và luồng có mô hình.
