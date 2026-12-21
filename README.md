# AdOps HQ | Đặc tả sản phẩm SaaS quản lý marketing và quảng cáo

**Bản 0.1 · 21/12/2026 · Chờ chủ sản phẩm duyệt**  
AdOps HQ (Advertising Operations Headquarters) là thương hiệu đề xuất của nhà cung cấp, chưa tra cứu nhãn hiệu hoặc tên miền. Cần xác minh trước khi công bố. PosCake là khách hàng tiềm năng đầu tiên. Chưa có xác nhận về hợp đồng, quyền dùng dữ liệu, nhu cầu, ngân sách hoặc cam kết dịch vụ của họ. Tài liệu này đề xuất phạm vi thương mại và điều kiện vận hành thật. Kho này chỉ chứa đặc tả để duyệt trước khi triển khai.

## Quyết định sản phẩm

Bán cho doanh nghiệp có nhiều shop, đội marketing và người chịu trách nhiệm duyệt chi. Người mua có thể là chủ doanh nghiệp hoặc giám đốc vận hành. Người dùng hàng ngày là chủ doanh nghiệp, trưởng nhóm và nhân viên phụ trách chiến dịch.

**Lời hứa của bản thương mại đầu tiên** — Mỗi sáng, người quản lý mở một báo cáo đã đối soát, thấy khoản chi cần giải thích, giao người xử lý và theo dõi đến lúc có kết quả. Mọi nhận định đều truy về được số liệu, thời điểm cập nhật và người chịu trách nhiệm.

Điểm cần kiểm chứng với PosCake là họ có sẵn sàng trả tiền để giảm thời gian tổng hợp, rà soát và đôn đốc xử lý so với CMS hiện tại hay không. Nếu vấn đề chính là dữ liệu nhập trễ, ưu tiên xử lý khâu nhập trước khi đầu tư thêm AI.

### Đọc theo vai trò

| Tài liệu | Ai cần đọc | Quyết định cần đưa ra |
|---|---|---|
| [01 · Nghiệp vụ và trải nghiệm](docs/01-product.md) | Chủ sản phẩm, vận hành, thiết kế | Công việc nào khách hàng sẽ mua, ai được làm gì, nghiệm thu ra sao |
| [02 · Kiến trúc và tích hợp](docs/02-engineering.md) | Kỹ thuật, dữ liệu, kiểm thử | Cách cô lập doanh nghiệp, tính số liệu, dùng Ant Design, TanStack Query và Router, kiểm soát AI |
| [03 · Bán hàng và vận hành](docs/03-launch.md) | Kinh doanh, quản trị, kỹ thuật | Khảo sát PosCake, báo giá, bàn giao, trực sự cố, ngừng dịch vụ |
| [04 · Phiếu trao đổi với PosCake](docs/04-poscake.md) | Khách hàng và người phụ trách triển khai | Điền nhu cầu và phạm vi trước khi ký. Có thể tách riêng để gửi sau khi duyệt |

## Phạm vi để bán

| Phần | Bao gồm trong lần phát hành thương mại đầu | Để hợp đồng hoặc phiên bản sau |
|---|---|---|
| Nền tảng | Tạo doanh nghiệp, nhiều shop, mời thành viên, tách dữ liệu, quyền, hạn mức, nhật ký, xuất và chấm dứt dịch vụ | Tên miền riêng, SSO doanh nghiệp, cài đặt máy chủ riêng |
| Dữ liệu | Một bộ kết nối CMS có cấp quyền cho mỗi triển khai đã thỏa thuận, nhập tệp chuẩn có kiểm tra, đối soát theo ngày, quản lý dữ liệu thiếu | Meta trực tiếp, TikTok, hệ ERP tùy biến, số liệu theo phút |
| Điều hành | Báo cáo, cảnh báo, hỏi đáp tiếng Việt có dẫn số liệu, lịch tự chạy, giao việc, duyệt và theo dõi kết quả, thông báo trong ứng dụng | Tự điều chỉnh ngân sách, tự lên đơn, xuất bản web, studio ảnh và video |
| Thương mại | Đơn đặt dịch vụ, kích hoạt gói và theo dõi sử dụng, hóa đơn và thu tiền qua quy trình kế toán thủ công | Thanh toán trực tuyến tự động, đại lý bán lại |

Chỉ bán phân tích theo chiến dịch khi chứng minh được liên kết giữa chi phí và đơn. Nếu khách chỉ có chi phí theo nhân viên, hợp đồng phải ghi đúng mức chi tiết đó. Với khách chưa dùng CMS tương thích, đánh giá riêng chi phí tích hợp hoặc thỏa thuận nhập tệp.

## Tham khảo thị trường

Theo mô tả của chính nhà cung cấp, chưa kiểm thử độc lập hoặc đối chiếu giá.

- [Triple Whale Moby](https://www.triplewhale.com/moby-ai) kết hợp dữ liệu kinh doanh và trợ lý thương mại điện tử. AdOps HQ cần chuẩn hóa nguồn trước khi AI trả lời.
- [Madgicx](https://madgicx.com/ai-marketer) cho phép người dùng chọn cách phê duyệt đề xuất quảng cáo. AdOps HQ ưu tiên duyệt công việc nội bộ có bằng chứng.
- [Relevance AI Workforces](https://relevanceai.com/docs/get-started/core-concepts/workforces) tổ chức nhiều trợ lý phối hợp. Bản đầu dùng một bộ điều phối và các công cụ có quyền hạn rõ để dễ kiểm tra chi phí.

## Các quyết định cần review

| Mã | Đề xuất của nhóm sản phẩm | Nếu thay đổi |
|---|---|---|
| D1 | Một dịch vụ chung, mỗi doanh nghiệp là một vùng dữ liệu độc lập, một người có thể tham gia nhiều doanh nghiệp | Cài riêng cần dự toán vận hành và nâng cấp riêng |
| D2 | Chi phí và doanh thu theo ngày, tự động đến mức giao việc nội bộ đã được cấp quyền | Thay đổi quảng cáo thật cần tích hợp, hạn mức và nghiệm thu riêng |
| D3 | React + Vite + TypeScript, Ant Design, TanStack Query và TanStack Router, API Rust | “Router quyern” được hiểu là TanStack Router. Nếu chọn React Router cần sửa phần điều hướng và tải dữ liệu |
| D4 | Phí triển khai một lần + thuê bao theo doanh nghiệp, giới hạn shop và mức dùng AI | Chưa công bố giá trước khi có khối lượng và chi phí phục vụ |
| D5 | PosCake là ứng viên đầu tiên. Bộ kết nối CMS được đóng gói riêng | Nếu chưa có quyền hoặc khách không ký, tiếp tục lõi SaaS với dữ liệu tổng hợp tự tạo |

**Trạng thái duyệt** — Chủ sản phẩm ______ · Ngày ______ · Quyết định D1–D5 ______ · Phần cần sửa ______

Việc duyệt tài liệu nội bộ và việc khách hàng cho phép kết nối dữ liệu là hai quyết định riêng.
