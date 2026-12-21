# AdOps HQ | 02 · Đặc tả kỹ thuật

[Hồ sơ sản phẩm](../README.md) · Các API, bảng và chỉ tiêu bên dưới là thiết kế đề xuất. Phần 4 phân biệt rõ những gì đã tồn tại ở CMS.

## 1. Ranh giới hệ thống

Ứng dụng web và API có quy trình phát hành, tài khoản dịch vụ, kho bí mật và PostgreSQL riêng. Dự án có kho Git riêng của nhà cung cấp. Không chuyển theo mã nguồn, bản sao dữ liệu, tài liệu nội bộ hay khóa của khách. Một bộ kết nối chuyển đổi dữ liệu của từng loại CMS sang mô hình chung. Không đặt tên khách vào logic nghiệp vụ.

| Thành phần | Trách nhiệm | Quyết định khởi đầu |
|---|---|---|
| Web | React, Vite, TypeScript strict, Ant Design, TanStack Router và Query | SPA cùng tên miền với /api qua reverse proxy, tách gói theo màn hình |
| API | Rust + Axum + Tokio, SQLx, OpenAPI | Một ứng dụng chia module identity, tenants, integrations, reporting, decisions, tasks, assistant, billing, audit |
| Worker | Cùng mã Rust, tiến trình riêng | Đồng bộ, lập báo cáo, tính lại kỳ, lịch, xuất tệp và AI. Không giữ kết nối HTTP trong lúc chờ việc dài |
| PostgreSQL | Giao dịch, báo cáo phiên bản, quyền, hàng đợi và outbox | Bắt đầu với khóa hàng và thời hạn nhận việc. Chỉ thêm Redis nếu số đo tải cho thấy cần |
| Kho tệp riêng tư | Tệp nhập, báo cáo xuất và bản sao lưu | Mã hóa, kiểm tra quyền khi tải qua API, thời hạn xóa theo hợp đồng |
| Nhà cung cấp AI | Tóm tắt dữ liệu đã giới hạn | Một nhà cung cấp được duyệt ban đầu, giao diện thay thế độc lập. Chưa cần cơ sở dữ liệu vector |

**Luồng đọc** — Trình duyệt → API → xác minh phiên, thành viên và phạm vi shop → báo cáo đã chốt phiên bản → kết quả kèm nguồn và thời điểm cập nhật. Khi mở trang không gọi đồng bộ toàn bộ dữ liệu từ CMS.

**Luồng xử lý** — Worker nhận việc → lưu tạm → kiểm tra và đối soát → công bố phiên bản trong giao dịch → tạo sự kiện outbox → đánh giá cảnh báo → tạo đề xuất và thông báo. Mỗi bước chạy lại được mà không cộng trùng. API chỉ trả trạng thái thành công sau khi giao dịch đã ghi nhận.

## 2. Frontend và hiệu năng

| Công nghệ | Quy ước triển khai |
|---|---|
| Ant Design | [ConfigProvider](https://ant.design/components/config-provider/) cho tiếng Việt, theme, token màu, khoảng cách và cách hiển thị lỗi. Layout/Menu cho điều hướng, Table phân trang máy chủ, Form cho nhập liệu, Drawer xem chứng cứ, Modal xác nhận, Result/Empty/Skeleton cho trạng thái |
| TanStack Router | Route theo tệp, layout đã đăng nhập và layout theo doanh nghiệp. [Kiểm tra search params](https://tanstack.com/router/latest/docs/framework/react/guide/search-params) cho ngày, shop, nhóm, sắp xếp và số dòng. Cursor thuộc trạng thái điều hướng của bảng. Không đưa token, nội dung chat, tên cá nhân hoặc dữ liệu đơn thô vào URL |
| TanStack Query | Nguồn trạng thái máy chủ ở client. [Query key](https://tanstack.com/query/latest/docs/framework/react/guides/query-keys) chứa phạm vi quyền và toàn bộ điều kiện ảnh hưởng kết quả. Sau mutation làm mới đúng danh sách, chi tiết, số đếm và báo cáo bị ảnh hưởng |
| Phối hợp Router và Query | Truyền QueryClient qua router context. [Loader dùng chung query options với màn hình](https://tanstack.com/router/latest/docs/framework/react/guide/external-data-loading). Tải trước khi có ý định điều hướng, tránh hai lần gọi cho cùng bộ lọc. Cấu hình preload stale time của router bằng 0 để Query quyết định độ mới |

Đường dẫn dự kiến dùng tiền tố /w/$orgId. Các trang con gồm overview, reports, reviews/$reviewId, tasks, assistant, schedules, connections và settings. Khu quản trị nhà cung cấp tách khỏi khu khách hàng. Chặn điều hướng bằng beforeLoad giúp trải nghiệm, API phải kiểm tra quyền riêng ở mỗi yêu cầu.

Ví dụ khóa bộ nhớ đệm

```ts
['report', orgId, memberId, permissionVersion, {
  shopIds: sortedShopIds, from, to, timeZone, source, groupBy,
  filters, sort, cursor, pageSize, snapshotId
}]
```

- Giữ bộ lọc trong URL, trạng thái đóng mở tại component, biểu mẫu trong Form. Dùng cùng bộ lọc chuẩn hóa cho loader, bảng và xuất dữ liệu.
- Độ mới dự kiến 60 giây cho tổng quan, 15 giây cho danh sách chờ, 5 phút cho danh mục. Không dùng thời gian lưu cache để khẳng định nguồn đã cập nhật. Hiển thị mốc nguồn độc lập.
- Khi đổi doanh nghiệp, mất quyền hoặc đăng xuất, hủy fetch đang chạy, xóa cache và dữ liệu tạm, đóng SSE, khởi tạo phạm vi mới. Không hiển thị dữ liệu cũ trong lúc tải doanh nghiệp mới.
- Không cập nhật giả định cho thao tác duyệt. Khóa nút khi chờ, xử lý 409 bằng cách tải lại bản mới. Chỉ tự thử lại lỗi tạm thời với truy vấn đọc. Tác vụ ghi cần khóa chống trùng.
- Tách tải trình soạn thảo, biểu đồ, trang cấu hình. Phân trang mặc định 25, tối đa 100. Truy vấn lọc gõ chữ chờ 300 ms và hủy yêu cầu cũ. Đo bằng trình duyệt thật, mạng di động và dữ liệu mục tiêu trước khi kết luận tối ưu.

## 3. Phân tách doanh nghiệp

Dùng PostgreSQL chung với org_id bắt buộc trên mọi bảng nghiệp vụ, gồm tệp, nhật ký, hàng đợi và hội thoại. Người dùng toàn cục có membership riêng cho từng doanh nghiệp. Mọi khóa ngoại nghiệp vụ chứa org_id. Dùng chính sách Row Level Security mặc định từ chối và FORCE RLS. Vai trò ứng dụng không sở hữu bảng, không có BYPASSRLS. Vai trò migration tách riêng.

Mỗi giao dịch xác nhận thành viên trước khi đặt ngữ cảnh doanh nghiệp cục bộ trong giao dịch. Kiểm tra thêm danh sách shop và phạm vi nhóm. Worker mở lại ngữ cảnh theo công việc và kiểm tra quyền ở thời điểm chạy. Tránh rò ngữ cảnh khi tái sử dụng kết nối. Với người dùng, đề xuất phiên máy chủ, cookie HttpOnly, Secure, SameSite, kiểm tra CSRF cho thao tác ghi, MFA cho quyền cao, thu hồi phiên ngay khi khóa tài khoản. Lưu bí mật tích hợp ở kho bí mật và chỉ lưu tham chiếu trong DB.

| Nhóm bảng | Khóa và bất biến chính |
|---|---|
| organizations, memberships, shop_grants, shops | Thành viên duy nhất theo org và user. Mã shop nguồn duy nhất trong từng kết nối |
| connections, sync_runs, import_batches, mapping_versions | Lưu con trỏ, múi giờ, nguồn, checksum, số dòng nhận và loại, thời điểm thành công gần nhất |
| order_facts, ad_spend_facts, attribution_links | Khóa đơn theo org, nguồn logic ổn định, shop, mã đơn. Khóa chi theo nguồn, tài khoản, ngày, mức chi tiết và định danh dòng ổn định. Mỗi đơn có tối đa một liên kết được chọn trong một phiên bản quy tắc |
| report_snapshots, report_rows, policies | Phiên bản bất biến, kỳ, nguồn, mức chi tiết, độ đầy đủ, tiền tệ, phiên bản công thức, liên kết bản thay thế |
| recommendations, decisions, tasks, task_events | Số phiên bản, hạn duyệt, bằng chứng, người xử lý, một quyết định cuối cho mỗi đề xuất và tối đa một việc gốc |
| schedules, jobs, outbox, deliveries | Khóa duy nhất theo org, lịch và lần chạy. Khóa phát theo sự kiện, người nhận và kênh |
| conversations, messages, tool_runs, usage_ledger | Phạm vi truy cập, phiên bản prompt và model, chi phí dự toán và thực tế, tham chiếu nguồn. Không lưu chuỗi suy luận nội bộ |
| subscriptions, entitlements, audit_events | Gói và hạn mức có ngày hiệu lực. Nhật ký chỉ thêm, ghi người thực hiện, đối tượng, chênh lệch đã ẩn bí mật, thời gian và request ID |

## 4. Bộ kết nối CMS hiện tại

Đã rà soát mã nguồn trong workspace, chưa xác nhận phiên bản triển khai tại khách hoặc dữ liệu thực.

| Bằng chứng | Hệ quả |
|---|---|
| Mô hình Order có khóa shopId + pancakeOrderId, mktUserId và UTM | Lưu khóa đơn, trạng thái, số liệu và mã nguồn tối thiểu. Không cần sao chép số điện thoại, địa chỉ hay nội dung tin nhắn |
| AdCost theo người và ngày, ProductAdCost có campaignName tùy chọn | Không cộng hai bảng. Không mặc định chi một nhân viên thuộc một shop. Không ghép duy nhất theo tên camp. Khoản chưa xác định shop chỉ hiện cho người có quyền tổng hợp |
| Báo cáo CMS có nguồn POS và nhánh báo cáo khác, kiểm tra quyền với view full | Chọn đúng báo cáo dùng làm đối chứng. Chưa chứng minh có sẵn API tích hợp cấp máy đủ trường. Không dùng tài khoản admin cá nhân làm kết nối |
| Tính doanh thu dùng matchesStatusFilter với all_valid, tags và totalAmountVnd | Ưu tiên nguồn cung cấp cờ hợp lệ đã tính đúng phiên bản. Chốt quy tắc hủy, hoàn, đơn xóa, đơn muộn và làm tròn theo báo cáo đã chọn |

**Hợp đồng đầu vào cần thống nhất** — Mã shop và tài khoản, ID ngoài hệ thống dưới dạng chuỗi, thời gian tạo và sửa có múi giờ, cờ xóa, trạng thái hợp lệ, số tiền gốc và VND, tỷ giá nếu có, ID người phụ trách, UTM, ID chiến dịch, ngày chi, phiên bản công thức, dấu mốc dữ liệu hoàn tất. Nếu chỉ có số tổng hợp, dùng chế độ tổng hợp với các chiều được nguồn bảo đảm. Không suy ngược đơn từ tổng.

1. Xác nhận quyền đọc, danh sách shop và phương án API hoặc tệp. Nếu cần bổ sung API ở CMS, tách thành hạng mục được khách duyệt. Ghi rõ giới hạn tần suất và thời gian lưu dữ liệu nguồn.
2. Nhập lịch sử theo kỳ, phân trang ổn định theo thời gian sửa và ID. Chỉ tiến con trỏ khi ghi thành công. Quét bù khoảng trễ, xử lý đơn xóa và tái đối soát kỳ cũ. Nếu nguồn không hỗ trợ thay đổi tăng dần, lấy lại toàn kỳ có phiên bản.
3. Tệp chuẩn có hai loại đơn và chi phí. Cung cấp mẫu theo loại và phiên bản, kiểm tra mã, loại tiền, số âm, ngày, định dạng, khóa trùng và quyền shop. Cho xem trước số dòng thêm, thay, lỗi. Chỉ công bố lô hợp lệ. Lô trùng checksum trong cùng phạm vi không cộng lại.
4. Đối chiếu ID chiến dịch với tài khoản và cửa sổ hiệu lực đã cấu hình. UTM chỉ là ứng viên đến khi xác minh ý nghĩa từng trường. Nếu không khớp hoặc khớp nhiều, đưa vào nhóm cần rà soát. Tổng đã phân bổ cộng phần chưa gắn phải bằng tổng nguồn.
5. Đối soát từng ngày, shop, người và tiền tệ ở mức dữ liệu cho phép. Số đơn lệch 0, tiền VND lệch 0 sau cùng quy tắc làm tròn tại cùng mốc nguồn. Sai lệch chưa giải thích chặn phát hành phạm vi bị ảnh hưởng. Giữ bản tốt gần nhất kèm nhãn quá hạn.

## 5. Hợp đồng API nội bộ dự kiến

Tiền truyền dạng chuỗi thập phân và mã tiền tệ. Thời gian lưu UTC, trường ngày nghiệp vụ riêng. API nghiệp vụ dưới /api/v1/orgs/{orgId} kiểm tra phiên, thành viên, quyền và gói. API trả requestId để đối chiếu lỗi.

| API | Nội dung |
|---|---|
| GET /reports | Nhận from, to, timezone, shopIds, groupBy, source, filters, sort, pageSize, snapshotId, cursor. Trả snapshotId, asOf, completeness, totals, rows, unmatched, nextCursor |
| POST /imports và POST /imports/{id}/commit | Tải tệp vào vùng tạm, trả lỗi theo dòng. Xác nhận theo checksum và phiên bản đã xem trước |
| POST /connections/{id}/sync và GET /jobs/{id} | Yêu cầu đồng bộ trả 202 và jobId. Xem tiến độ, lỗi và thời gian thử lại |
| GET /reviews và POST /reviews/{id}/decisions | Quyết định gồm action, version, snapshotId, assigneeId, dueAt, reason. Gửi Idempotency-Key cho mọi thao tác ghi có tác động |
| PATCH /tasks/{id} | Kiểm tra phiên bản, chuyển trạng thái hợp lệ và ghi lịch sử |
| POST /assistant/runs và GET /assistant/runs/{id}/events | Tạo lần hỏi và nhận sự kiện SSE có số thứ tự, kết quả có liên kết đến snapshot, trạng thái hoặc lỗi |
| POST /schedules và GET /audit | Tạo lịch theo múi giờ, tra cứu lịch sử có phân trang và giới hạn trường nhạy cảm |

Khi duyệt giao việc, khóa bản ghi, kiểm tra quyền, hạn, phiên bản, tình trạng nguồn và người nhận. Ghi quyết định, việc, nhật ký và outbox trong một giao dịch. Khóa chống trùng gắn doanh nghiệp, người thực hiện, phương thức, đối tượng và Idempotency-Key. Lưu dấu vân tay nội dung để so sánh, không đưa dấu đó vào khóa duy nhất. Gửi lại cùng nội dung trả cùng kết quả. Đổi nội dung cùng khóa hoặc xung đột phiên bản trả 409. Quy ước khác gồm 401 phiên hết hạn, 403 thiếu quyền, 404 ngoài phạm vi, 422 dữ liệu sai, 429 quá hạn mức và 503 nguồn tạm lỗi.

Chi tiết về [kiểm tra quyền](19-access-lifecycle.md) và [chốt snapshot, chống trùng, xử lý xung đột](20-data-decisions.md) áp dụng cho cả UI và worker.

## 6. AI và kiểm soát chi phí

1. Backend xác nhận người dùng, doanh nghiệp, quyền công cụ, phạm vi dữ liệu và ngân sách. Giữ trước chi phí tối đa của lượt chạy để tránh vượt trần khi chạy đồng thời.
2. Mô hình chọn trong danh sách công cụ đọc có schema cố định như lấy báo cáo, so kỳ và giải thích cảnh báo. Dịch vụ tự gắn phạm vi shop. Không cấp SQL tùy ý, khóa dịch vụ, quyền thực thi lệnh hay gọi URL do mô hình tự chọn.
3. Chỉ đưa số tổng hợp cần thiết và ID tham chiếu vào ngữ cảnh. Tên chiến dịch, ghi chú và tệp nhập là dữ liệu không đáng tin cậy, không có quyền thay đổi chỉ dẫn. Khách phải đồng ý nhà cung cấp, phạm vi dữ liệu và chính sách lưu trước khi bật AI.
4. Kết quả gồm tóm tắt, mã chỉ số, tham chiếu nguồn, giới hạn và đề xuất. Backend dựng số hiển thị từ dữ liệu gốc. Nếu tham chiếu không đúng, bỏ nhận định và trả báo cáo có cấu trúc.
5. Ghi số token, model, công cụ, thời lượng và chi phí. Giới hạn lượt gọi, thời gian và số bước. Hết ngân sách thì dừng AI, giải phóng phần giữ dư, tiếp tục cảnh báo bằng quy tắc. Không tự chuyển sang nhà cung cấp khác khi khách chưa duyệt.

Bộ kiểm thử AI cần câu hỏi tiếng Việt có và không dấu, thiếu kỳ, yêu cầu vượt quyền, dữ liệu thiếu, nguồn mâu thuẫn, tên camp chứa chỉ dẫn sai, khách yêu cầu tắt camp và trường hợp hết hạn mức. Mọi số liệu hiển thị phải truy ngược được. Bất kỳ lộ dữ liệu chéo doanh nghiệp hoặc thao tác trái quyền nào đều chặn phát hành.

## 7. Hợp đồng bổ sung cho phòng marketing

Các tài nguyên sau cũng nằm trong /api/v1/orgs/{orgId}. Thao tác tạo, duyệt, bàn giao và kích hoạt dùng khóa chống trùng. Thao tác sửa kiểm tra version. Mã định danh do máy chủ cấp.

| Nhóm | Dữ liệu bắt buộc | API đề xuất và bất biến |
|---|---|---|
| campaign_plans, plan_versions | shopId, assigneeId, currency, budgetKind, budget, period, objective, trackingMapVersion, status | POST /plans, PATCH /plans/{id}, POST /plans/{id}/checks. Thay URL hoặc ngân sách vô hiệu kiểm tra liên quan |
| shifts, handovers | shopId, startsAt, endsAt, senderId, receiverId, openTaskIds, snapshotId | GET /shifts/current, POST /shifts/{id}/handover, POST /handovers/{id}/accept. Không bỏ trống người chịu trách nhiệm |
| support_requests, creative_briefs | planId, category, evidenceRefs, targetTeam, dueAt, status | POST /support-requests tạo yêu cầu nội bộ. Chỉ tạo việc cho người khác sau khi được duyệt theo quyền |
| rule_versions, evaluations | scope, period, expressionType, threshold, inputRefs, cooldown, ownerId | POST /rules/preview không phát sự kiện thật, POST /rules/{id}/activate ghi người duyệt và phiên bản |
| knowledge_versions, knowledge_chunks | documentId, scope, locale, validFrom, validTo, reviewerId | POST /knowledge, POST /knowledge/{id}/publish, POST /knowledge/{id}/revoke. Kiểm tra quyền đến từng đoạn |
| integration_grants, source_mappings | connectionId, externalScope, grantedCapabilities, mappingVersion, effectiveFrom | POST /connections, GET /connections/{id}/scopes, POST /connections/{id}/verify, POST /connections/{id}/revoke. Không trả bí mật cho giao diện |

Các bảng này tuân thủ org_id, khóa ngoại theo doanh nghiệp và cô lập dữ liệu như phần 3. Cần chỉ mục theo org, shop, ngày nghiệp vụ cho báo cáo, org, assignee, status, due_at cho công việc và org, state, next_run_at cho hàng đợi. Trước khi thêm chỉ mục mới, kiểm tra kế hoạch truy vấn với tải ở tài liệu 03.

Mỗi màn hình trả danh sách khả năng như canViewCampaign, canCompareHourly và canDraftReview cùng lý do chặn. API xác minh lại khi gửi yêu cầu. Kiểm tra giao diện ẩn nút chỉ là kiểm tra trải nghiệm, cần test trực tiếp API theo vai trò và phạm vi.
