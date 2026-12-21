# AdOps HQ
**AI Workforce for Marketing & E-commerce** · Đặc tả 0.3 · 21/12/2026 · Chờ duyệt trước khi lập trình

AdOps HQ giúp đội marketing biết **tiền quảng cáo đang đi đâu, đơn nào đã ghi nhận, ai cần làm gì tiếp theo và kết quả sau xử lý**. Chủ doanh nghiệp đặt mục tiêu và duyệt ngoại lệ. Nhân viên có một nơi để chuẩn bị chiến dịch, kiểm tra số liệu, xin hỗ trợ và bàn giao ca.

Ví dụ, một chiến dịch đã chi 1,2 triệu đồng mà chưa có đơn khớp. Nếu dữ liệu POS trễ, hệ thống báo nguồn trễ và vẫn kiểm tra trần chi nếu số chi đã được xác nhận. Khi dữ liệu đã đủ và qua thời gian chờ, nhân viên nhận danh sách cần kiểm tra, có thể yêu cầu hỗ trợ tracking, gửi đề xuất cho trưởng nhóm và hẹn đo lại. Mỗi bước có người phụ trách và bằng chứng.

> Kho này chỉ chứa tài liệu. Chưa có ứng dụng sản xuất, kết nối khách hàng hoặc quyền chi tiền. AdOps HQ là tên đề xuất, chưa kiểm tra nhãn hiệu và tên miền. PosCake là khách hàng tiềm năng, chưa xác nhận hợp đồng hay quyền dữ liệu.

## Review bản 0.3

Đọc [biên bản rà soát và kịch bản nghiệm thu](docs/21-release-review.md) trước. Bản này bổ sung cách xử lý khi một nhân viên chạy nhiều shop, hai người cùng duyệt, POS cập nhật trễ hoặc khách chưa cho phép dùng AI.

**Phạm vi đề xuất để bắt đầu** — Chốt D1–D3 và D6. Làm trọn luồng nhập tệp → đối soát → cảnh báo → giao việc → bàn giao và kiểm tra lại. Chỉ dùng dữ liệu giả lập trước khi khách duyệt quyền và hợp đồng nguồn. Các quyết định còn lại có mốc cụ thể trong tài liệu 21.

## Nên đọc gì trước?

1. **Chủ sản phẩm** đọc [mục tiêu](docs/00-product-vision.md), [một ca chạy ads](docs/16-media-buyer.md) và [các mốc phát hành](docs/14-roadmap.md).
2. **Đội marketing** diễn tập tình huống trong [bàn làm việc Ads](docs/16-media-buyer.md), [tự động hóa](docs/08-automation.md) và [sản xuất nội dung](docs/11-creative-studio.md).
3. **Kỹ thuật và QA** đọc [kiến trúc](docs/02-engineering.md), [dữ liệu](docs/10-integrations.md), [quyền AI](docs/15-ai-governance.md) và bảng nghiệm thu ở cuối từng phần.
4. **Kinh doanh** dùng [phiếu khảo sát](docs/04-poscake.md) để chốt vấn đề, mức dữ liệu và tiêu chí mà khách sẵn sàng trả tiền.
5. **Đối chiếu với demo** đọc [phân tích video](docs/17-video-analysis.md) và [cách nối dữ liệu, tính và đánh giá](docs/18-measurement.md).

## Ranh giới phát hành

| Mốc | Khách hàng nhận được | Điều kiện |
|---|---|---|
| R1 · Điều hành theo ngày | SaaS nhiều doanh nghiệp, CMS hoặc tệp chuẩn, đối soát, ca làm việc, cảnh báo, giao việc, hỏi đáp có nguồn, hạn mức và nhật ký | Người thực hiện thay đổi quảng cáo ở nền tảng gốc. Duyệt trong R1 chỉ tạo việc nội bộ |
| R2 · Theo dõi trong ngày | Kết nối quảng cáo chỉ đọc, theo dõi tiến độ chi, so sánh cùng giờ, phân tích mẫu quảng cáo, tạo bản nháp | Quyền API, dữ liệu đủ chi tiết, độ trễ và đối soát đạt yêu cầu |
| R3 · Thực thi có kiểm soát | Thử từng quyền ghi với phạm vi, hạn mức, phê duyệt và xác minh sau thực thi | Mỗi loại hành động cần nghiệm thu riêng. Mặc định tắt |
| Mở rộng | Dịch vụ sales, vận đơn, tài chính, xuất bản landing page | Khảo sát nhu cầu và lập đặc tả riêng trước khi cam kết |

R1 chỉ phân tích đến mức nguồn chứng minh được. Một báo cáo theo người/ngày không đủ để xác định chiến dịch nào kém. Các ví dụ số, giá và mức dịch vụ trong tài liệu là giả định để kiểm thử hoặc thảo luận.

## Danh mục đặc tả

| Tài liệu | Đầu ra cần duyệt |
|---|---|
| [00 · Tầm nhìn](docs/00-product-vision.md) | Khách hàng, giá trị, thước đo và giới hạn |
| [01 · Sản phẩm](docs/01-product.md) | Vai trò, chỉ số, luồng công việc, U01–U08 |
| [02 · Kiến trúc](docs/02-engineering.md) | React, Vite, Ant Design, TanStack Query và Router, Rust, PostgreSQL |
| [03 · Triển khai và vận hành](docs/03-launch.md) | Hạ tầng, trực sự cố, phục hồi, bàn giao |
| [04 · Khảo sát PosCake](docs/04-poscake.md) | Phiếu điền cùng người mua và nhân viên chạy ads |
| [05 · Thị trường](docs/05-market-research.md) | Sản phẩm tham khảo, giả thuyết và cách kiểm chứng |
| [06 · Đội ngũ AI](docs/06-ai-workforce.md) | Vai trò, quyền, trách nhiệm và bàn giao |
| [07 · Bộ điều phối](docs/07-agent-engine.md) | Hợp đồng công cụ, trạng thái, lỗi và đánh giá |
| [08 · Tự động hóa](docs/08-automation.md) | Quy tắc, ngưỡng, chống trùng, xử lý ngoại lệ |
| [09 · Kiến thức và bộ nhớ](docs/09-knowledge-memory.md) | Nguồn, phiên bản, truy xuất và xóa |
| [10 · Tích hợp](docs/10-integrations.md) | Mẫu dữ liệu, đối soát, CMS, Meta, TikTok, Google |
| [11 · Creative Studio](docs/11-creative-studio.md) | Brief, sản xuất, phê duyệt và đo thử nghiệm |
| [12 · Thương mại SaaS](docs/12-saas-business.md) | Gói, quyền sử dụng, giá thành, thanh toán |
| [13 · UI/UX](docs/13-ui-ux.md) | Màn hình, điều hướng, dữ liệu và tương tác |
| [14 · Lộ trình](docs/14-roadmap.md) | Công việc, phụ thuộc, kiểm thử, quyết định phát hành |
| [15 · Quản trị AI](docs/15-ai-governance.md) | Chính sách, hạn mức, chặn sự cố |
| [16 · Hỗ trợ nhân viên chạy ads](docs/16-media-buyer.md) | Checklist trước chạy, trong ca, xử lý và bàn giao |
| [17 · Phân tích video](docs/17-video-analysis.md) | Điều quan sát được, phép tính kiểm chứng và phần làm thêm |
| [18 · Đo lường](docs/18-measurement.md) | Liên kết click đến POS, tính hiệu quả, cân đối chi phí, đánh giá sau thay đổi |
| [19 · Tài khoản và dữ liệu](docs/19-access-lifecycle.md) | Lời mời, khôi phục, quyền theo shop, tệp và thu hồi |
| [20 · Chốt số và giao dịch](docs/20-data-decisions.md) | Phân bổ, lô thay thế, phiên bản và xử lý đồng thời |
| [21 · Biên bản review](docs/21-release-review.md) | Điểm chặn, cổng quyết định, kiểm thử xuyên suốt và ngày mở dịch vụ |

## Quyết định đang chờ chủ sản phẩm

| Mã | Đề xuất | Cần xác nhận |
|---|---|---|
| D1 | Dịch vụ chung, tách quyền từng doanh nghiệp và shop | Có khách yêu cầu cài riêng không? |
| D2 | R1 báo cáo theo ngày, quyền ghi quảng cáo đóng | Khách có cần Meta trong ngày ngay từ hợp đồng đầu? |
| D3 | React + Vite + TypeScript, Ant Design, TanStack Query, TanStack Router, Rust + Axum | Chốt TanStack Router cho điều hướng |
| D4 | Phí triển khai, thuê bao và hạn mức AI | Đơn vị tính phí, hỗ trợ, giới hạn |
| D5 | Bộ kết nối CMS tách khỏi lõi | Khách cấp được trường nào và ở mức nào? |
| D6 | Trưởng nhóm duyệt giao việc, nhân viên nhận và giải trình | Phạm vi ủy quyền và lịch trực |
| D7 | Mô hình AI chỉ nhận ngữ cảnh được phép | Nhà cung cấp, vùng xử lý, thời hạn lưu, trần chi |
| D8 | Tài khoản, phục hồi, lưu trữ, xuất và thu hồi | Người quản trị, hạn phiên, vòng đời tệp, dữ liệu và backup |
| D9 | Đối chiếu theo cùng phạm vi, thời gian và trường chi chuẩn | Báo cáo đối chứng, tiền tệ, phí, nguồn chi và mức phân bổ |
| D10 | Triển khai theo shop, có người trực và phương án quay lui | Tải, SLO, thời gian phản hồi, đầu mối, điều kiện ký |

Ghi quyết định theo mã, người duyệt, ngày, lựa chọn và lý do trong biên bản review. Khi các tài liệu xung đột, áp dụng giới hạn quyền chặt hơn và đưa điểm khác biệt ra duyệt. Việc duyệt sản phẩm không cấp quyền truy cập dữ liệu của bất kỳ doanh nghiệp nào.
