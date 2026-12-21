# 18 · Từ lượt click đến đơn hàng, công thức và quyết định
[Hồ sơ sản phẩm](../README.md) · [Dữ liệu mẫu CSV](10-integrations.md) · [Luồng trong video](17-video-analysis.md)

## 1. Liên kết dữ liệu theo một đơn hàng

**Luồng kế hoạch** — Chủ shop duyệt mục tiêu → trưởng nhóm phân ngân sách → nhân viên tạo kế hoạch → gắn mã chiến dịch, phiên bản nội dung và landing → kiểm tra link → chạy tại kênh gốc.

**Luồng ghi nhận** — Quảng cáo → URL có mã nguồn → trang đích giữ tham số qua chuyển hướng → form gửi thông tin nguồn cùng đơn → POS/CMS lưu khóa đơn và UTM → adapter đọc trường được phép → AdOps HQ đối chiếu với dòng chi → chốt snapshot → tính chỉ số → tạo việc khi cần → đo lại.

| Nút nối | Mã ví dụ | Cách xác minh |
|---|---|---|
| Doanh nghiệp → shop → tài khoản | T1, S1, M1 | Tài khoản được phép và ánh xạ đúng thời gian. Một tài khoản chạy nhiều shop cần quy tắc phân bổ rõ |
| Kế hoạch → đối tượng kênh | P12 → M1/C42/G7/A9 | Lưu ID tài khoản, chiến dịch, nhóm, quảng cáo dưới dạng chuỗi. Tên chỉ để hiển thị |
| Quảng cáo → trang đích | A9 → LP5, biến thể B03 | Lưu creative version và mã tracking hợp lệ. Một creative có thể dùng ở nhiều quảng cáo |
| Landing → đơn | LP5 → S1/001 | Tạo đơn thử được phép, kiểm tra UTM qua chuyển hướng, form, CMS và dữ liệu xuất. Không gửi dữ liệu khách thật để thử |
| Đơn → chiến dịch | S1/001 → M1/C42 | So khớp đúng nguồn, shop, tài khoản, ID và khoảng hiệu lực. Chỉ xác nhận cấp nhóm hoặc ads khi có mã tương ứng |
| Chi phí → chiến dịch | R001 → M1/C42/ngày | Tổng hợp chi và đơn riêng theo cùng khóa trước khi nối. Không lặp toàn bộ chi cho mỗi đơn |
| Báo cáo → việc | s-21 → cảnh báo E17 → việc W8 | Bằng chứng theo phiên bản, quy tắc, người nhận, hạn và kết quả sau xử lý |

Trường UTM là dữ liệu đầu vào cần kiểm chứng. Không coi mọi đơn có UTM là chuyển đổi do quảng cáo tạo ra. Nếu nhiều điểm chạm, R1 dùng đúng mã nguồn đơn do CMS đã chốt. Nếu thiếu hoặc mâu thuẫn thì giữ chưa phân bổ, không tự chọn điểm chạm cuối. Pixel hoặc sự kiện phía máy chủ là nguồn đối chiếu riêng. Nếu triển khai cả hai, phải xác minh cơ chế chống trùng của kênh bằng dữ liệu thử trước khi sử dụng số sự kiện.

### Kiểm tra nối bảng để không nhân đôi chi

Có một dòng chi 350.000 và hai đơn của C42 trị giá 600.000 và 400.000. Nếu nối dòng chi với từng đơn rồi cộng, chi bị nhân đôi thành 700.000. Phải tổng hợp chi theo ngày/tài khoản/campaign và cộng đơn hợp lệ riêng ở cùng mức, sau đó nối cả hai phía để giữ dòng chỉ có chi hoặc chỉ có đơn. Kết quả đúng là 350.000 chi, 1 triệu thu, 2 đơn, CPQC 35%. Nếu chỉ có chi cấp tài khoản thì dừng ở cấp tài khoản.

## 2. Từ điển chỉ số

Dùng chi phí đã chuẩn hóa cùng tiền, thời gian và phạm vi. Tỷ lệ phần trăm bằng phân số nhân 100. Làm tròn sau tổng hợp, lưu số gốc. Mẫu số bằng 0 trả null với lý do ZERO_DENOMINATOR. Thiếu nguồn trả INCOMPLETE. Không có quyền trả lỗi phạm vi, không trả số 0.

| Mã | Công thức | Ý nghĩa và giới hạn |
|---|---|---|
| spend | Tổng chi nguồn được chọn qua khóa duy nhất | Phân biệt số thực chi, hạn mức kênh và kế hoạch |
| CPM | 1.000 × spend / impressions | Giá một nghìn lượt hiển thị |
| link_CTR | 100 × link_clicks / impressions | Tỷ lệ nhấp liên kết theo lượt hiển thị |
| link_CPC | spend / link_clicks | Chi phí một lượt nhấp liên kết |
| LPV_rate | 100 × landing_page_views / link_clicks | Dấu hiệu về tải trang và đo lường. Khác quy tắc đếm có thể làm số bất thường |
| CPR | spend / số kết quả theo loại sự kiện kênh | Tách theo mục tiêu và cửa sổ ghi nhận, ví dụ tin nhắn hoặc mua hàng |
| valid_orders | Số khóa đơn duy nhất đủ điều kiện của nguồn tại snapshot | Giữ rõ ngày tạo và ngày cập nhật |
| POS_CVR | 100 × đơn hợp lệ đã gắn / lượt xem trang tương ứng | Theo lượt, không phải theo người. Cần cùng phạm vi và liên kết |
| CPO | spend / số đơn hợp lệ | Không gọi là chi phí khách hàng mới nếu không có dữ liệu khách mới |
| AOV | doanh thu hợp lệ / đơn hợp lệ | Giá trị trung bình đơn trong kỳ |
| CPQC | 100 × spend / doanh thu hợp lệ | Đơn vị phần trăm, khác CPR tính bằng tiền |
| POS_ROAS | doanh thu hợp lệ được phân bổ / spend | Đơn vị lần. Khi tử và mẫu cùng phạm vi và đều dương, POS_ROAS × CPQC = 100 với CPQC biểu diễn bằng số phần trăm |
| Tỷ lệ hoàn | 100 × đơn hoàn / đơn đã gửi của cùng nhóm ngày tạo đã đủ tuổi đánh giá | Ghi rõ trạng thái hoàn, cửa sổ và số đơn đang chờ. Không trộn đơn hoàn hôm nay với đơn đặt hôm nay |
| Sai lệch chi | chi nguồn so sánh − chi nguồn đối chứng | Ghi dấu và tiền. Tỷ lệ tương đối chia cho nguồn đối chứng dương |
| Thay đổi | 100 × (mới − cũ) / cũ, khi cũ dương | Với tỷ lệ, báo thêm chênh điểm phần trăm. Khi cũ bằng 0 chỉ nêu mức tuyệt đối |

## 3. Bài tính xuyên suốt để QA kiểm tra

Một chiến dịch đã đủ dữ liệu, 100.000 lượt hiển thị, 2.000 click liên kết, 1.600 lượt xem trang, 120 cuộc hội thoại kênh, 80 đơn POS hợp lệ đã khớp, 24 triệu doanh thu và 6 triệu chi. Tất cả tiền ở ví dụ là VND.

| Nhóm | Kết quả đúng |
|---|---|
| Tiếp cận | CPM 60.000, CTR liên kết 2%, CPC liên kết 3.000 |
| Trang và kênh | LPV rate 80%, CPR hội thoại 50.000 |
| Đơn | POS CVR 5%, CPO 75.000, AOV 300.000 |
| Hiệu quả | CPQC 25%, POS ROAS 4 lần |

Nếu hai đơn mỗi đơn 300.000 mất hiệu lực, snapshot mới còn 78 đơn, 23,4 triệu doanh thu, CPQC khoảng 25,64%, CPO khoảng 76.923 và ROAS 3,9. Bản cũ giữ nguyên. Chi không đổi. Không sửa số cuộc hội thoại của kênh theo đơn POS.

### Ngưỡng hòa vốn dự kiến, chỉ mở khi có dữ liệu chi phí

Trên cùng nhóm đơn đã đủ thời gian, lấy doanh thu thuần sau giảm trừ trừ giá vốn, đóng gói, phí thanh toán, vận chuyển, hoàn và chi phí biến đổi khác chưa khấu trừ. Phần còn lại là mức tối đa cho quảng cáo trước chi phí cố định. Trừ thêm mức đóng góp mong muốn để ra trần chi theo mục tiêu. Không trừ hai lần chi phí đã nằm trong doanh thu thuần.

Ví dụ riêng, doanh thu thuần 24 triệu, tổng chi phí biến đổi ngoài quảng cáo 15 triệu. Biên trước ads là 9 triệu, tương ứng 37,5%. Muốn còn 3 triệu đóng góp sau ads thì trần chi là 6 triệu, tức 25%, ROAS tối thiểu 4 và CPO mục tiêu 75.000 nếu có 80 đơn cùng cơ sở. Nếu trần chi không dương, báo cần xem lại giá và chi phí thay vì tính ROAS mục tiêu. Đây là phân tích đóng góp, chưa phải lợi nhuận ròng và chưa mặc định có trong R1.

## 4. Đánh giá có nên tiếp tục chạy

Luôn xét [A08](08-automation.md) độc lập theo nguồn chi. Với nhận định về hiệu quả chuyển đổi, xét theo thứ tự và dừng ở điều kiện đầu tiên chặn kết luận. Ngưỡng phải được chủ shop duyệt cho từng sản phẩm, thị trường và mục tiêu. Không dùng một ngưỡng chung để đánh giá nhân viên.

| Ưu tiên | Dấu hiệu | Kết luận được phép | Hành động |
|---|---|---|---|
| 1 | Nguồn sai kỳ, thiếu, trễ, lệch tiền hoặc còn mã mơ hồ | Chưa đủ dữ liệu | Giao đối soát, khóa đề xuất chi |
| 2 | Trong thời gian chờ hoặc dưới mẫu tối thiểu | Chờ quan sát | Hẹn kiểm tra tại mốc đủ dữ liệu, vẫn cảnh báo giới hạn chi nếu nguồn chi đủ |
| 3 | Chi xác nhận vượt trần hoặc hết kế hoạch | Rủi ro ngân sách | Báo người có quyền ngay, không tự ghi kênh |
| 4 | Đã đủ dữ liệu, chi đạt sàn, doanh thu 0 hoặc tỷ lệ vượt ngưỡng | Cần rà soát | Xem phễu, đơn chưa gắn, hình thức chi và lịch sử thay đổi |
| 5 | Đạt mục tiêu nhưng đơn hoàn còn đang chờ hoặc tồn kho thấp | Giữ và theo dõi | Làm rõ giới hạn vận hành |
| 6 | Nhiều kỳ tương đương đạt mục tiêu, đủ tồn, đủ ngân sách, có người phụ trách | Có thể đề nghị thử tăng trong hạn mức | Ghi giả thuyết, so với ngân sách còn lại và hẹn đo lại. Không tự tăng |

Nếu chỉ POS bị trễ, vẫn chạy kiểm tra trần chi độc lập với dữ liệu chi đã xác thực. Phần kết luận chuyển đổi tiếp tục bị khóa. Nếu chi phí thấp do kênh không phân phối, không gắn nhãn hiệu quả tốt.

## 5. Kiểm tra sau khi thay đổi

Ghi thời điểm, đối tượng, chỉ số nền, hành động, ID người thực hiện, bằng chứng, cửa sổ quan sát và điều kiện dừng. So cùng số giờ hoàn tất và cùng định nghĩa trước/sau. Tách thay đổi nội dung, ngân sách, đối tượng và ưu đãi. Nếu nhiều yếu tố cùng thay đổi, kết quả phải ghi “chưa xác định nguyên nhân”. Với đơn hoàn, đặt lịch xem lại khi nhóm đơn đủ tuổi. Không dùng so sánh trước/sau để khẳng định nhân quả.

**Bộ test M01–M05** — Nhân đôi số đơn không nhân đôi chi. Số 0 không sinh vô cực. Không cộng nhiều loại kết quả. Sửa hai đơn trả đúng bảng tính trên. Thay đổi khoảng thời gian hoặc múi giờ làm mất hiệu lực so sánh cho đến khi quy về cùng kỳ.
