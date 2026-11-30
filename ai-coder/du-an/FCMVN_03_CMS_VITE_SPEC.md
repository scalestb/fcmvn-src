# FCMVN.COM — SPEC CMS quản trị (Vue/Vite)

**Phiên bản:** 3.0 · **Ngày:** 2026-12-01 · **Phụ thuộc:** schema/API/quyền của `FCMVN_02_BE_LARAVEL_SPEC.md`; chuẩn hiển thị public của `FCMVN_01_FE_NUXT_SPEC.md`.

## 1. Vai trò CMS

CMS giúp nhóm nhỏ vận hành website cộng đồng: viết tin, xử lý tin thành viên gửi, duyệt rao thẻ/Razz, duyệt phản ánh, quản lý danh mục/ảnh và chọn **một bài nổi bật** cho Home. Không xây page builder, catalog Hộ chiếu thẻ, hệ thống matching/notification, analytics phức tạp hoặc công cụ quay số. Màn hình đầu tiên của nhân sự phải trả lời: **còn bao nhiêu việc cần xử lý và việc nào cần làm trước**.

## 2. Stack và chuẩn giao diện

Vue 3 + Vite + TypeScript strict, Vue Router, Pinia chỉ cho phiên/UI, typed API từ OpenAPI, query library cho server state, Tailwind/CSS variables. Session Sanctum cookie + CSRF, `withCredentials`; không lưu token trong localStorage. App riêng `cms.fcmvn.com`.

CMS dùng cùng `Be Vietnam Pro` và token màu FE; nền `#F7F8F6`, surface trắng, text `#1C2922`, viền `#DCE4DE`, xanh CTA `#176B49`. Không dùng dashboard gradient, nhiều màu KPI, shadow dày hoặc icon trang trí. Trạng thái dùng text + chấm màu: chờ vàng trầm, đã public xanh, từ chối/gỡ đỏ, nháp xám. Bảng và form có nhiều khoảng trắng vừa đủ để đọc, không ép mật độ kiểu spreadsheet.

| Khung | Desktop ≥1024px | Mobile ≤639px |
|---|---|---|
| Điều hướng | Sidebar 232px; topbar 64px; content rộng tối đa 1280px, padding 32px. | Topbar 56px + safe area; bottom nav 4 mục `Tổng quan · Tin · Rao/Razz · Phản ánh`; menu Thêm trong topbar cho Danh mục/Ảnh/Người dùng/Cấu hình. |
| Danh sách | Bảng với row cao tối thiểu 64px, 5–7 cột; filter trên một hàng, gap 12px. | Card một cột, gap 12px; filter mở sheet, không thu nhỏ bảng. |
| Form | Một cột rộng tối đa 720px; field gap 20px, nhóm gap 32px. | Full-screen một cột, padding 16px; footer Save/Publish cố định trên safe area. |
| Review | Nội dung 7/12 + panel quyết định 5/12, gap 24px. | Tabs `Nội dung · Kiểm tra · Lịch sử`, action bar dưới; không cần vuốt ngang để duyệt. |

Topbar/title 24px desktop, 20px mobile; body 15–16px, metadata 13px, button 14–15px. Nút chạm tối thiểu 44px, primary 48px. Bản xem trước Home dùng đúng component/DTO public ở 390px và 1200px. Dialog giữ focus; lỗi 422 ở cạnh field, không xóa dữ liệu. Chuyển route với form chưa lưu hỏi `Lưu nháp · Bỏ thay đổi · Tiếp tục chỉnh sửa`.

## 3. Menu và quyền

| Route | Nội dung | Quyền |
|---|---|---|
| `/` | Tổng quan hàng đợi | Staff |
| `/noi-dung`, `/noi-dung/:id` | Tin/sự kiện/hóng hớt | `editorial.view`, action theo create/edit/publish |
| `/tin-gui` | Tin cộng đồng thành viên gửi | `submissions.view/moderate` |
| `/rao-the`, `/rao-the/:id` | Duyệt rao/Razz | `listings.view/moderate` |
| `/phan-anh`, `/phan-anh/:id`, `/bao-cao` | Case/report | `cases.view/moderate/publish`, `reports.moderate` |
| `/danh-muc`, `/thu-vien-anh` | Taxonomy/media | `taxonomy.manage`, `media.manage` |
| `/trang-chu` | Chọn bài nổi bật | `settings.manage` |
| `/nguoi-dung`, `/nhat-ky` | Nhân sự/member/audit | `users.manage`, `audit.view` |

Login nhân sự: `/sanctum/csrf-cookie` → `POST /api/v1/admin/auth/login` → `GET /api/v1/admin/me` trả roles/permissions. Router ẩn phần không có quyền; BE Policy chặn cả API gọi trực tiếp. 401 về login, 403 trang `Không có quyền`; 409 hiện bản đã đổi và nút tải lại. Không hiển thị chứng cứ riêng tư cho vai trò thiếu quyền.

## 4. Màn hình và quy trình

### 4.1 Tổng quan

Trên desktop: tiêu đề `Cần xử lý`, dưới là 4 số liệu **có đường dẫn**: `Rao/Razz chờ duyệt`, `Tin gửi chờ xem`, `Phản ánh chờ xử lý`, `Báo cáo mới`. Mỗi số có thời điểm cập nhật, không có % tăng trưởng vô nghĩa. Dưới là `Việc cần làm trước`: report về dữ liệu cá nhân, case cần sửa/gỡ, rồi bài chờ lâu nhất. Mobile bốn số liệu xếp 2×2, sau đó queue card một cột. Empty: `Đã xử lý hết việc đang chờ` thay vì màn trống.

### 4.2 Tin và tin thành viên gửi

List tin có filter `Sự kiện · Hóng hớt · Tin`, trạng thái và search. Editor: title, summary, body, cover, ảnh/alt, nguồn, SEO, preview 390/1200. Không tự nhúng bài nhóm Facebook kín. Bài thiếu nguồn có cảnh báo; ảnh không có quyền công khai không được chọn. Action `Lưu nháp → Gửi duyệt/Xuất bản`, reject/remove có reason và audit.

`/tin-gui` là queue riêng: card có title, đoạn đầu, link nguồn, số ảnh, người gửi, thời điểm. Detail chia `Nội dung gốc` và `Bản biên tập`; nút `Tiếp nhận` đánh dấu accepted rồi mở editor với dữ liệu đã copy, **chưa public**. Editor sửa câu chữ/nguồn/ảnh và publish như bài thường; link nội bộ về submission được giữ. `Từ chối` yêu cầu lý do ngắn có thể gửi thành viên. Trùng link nguồn hiện cảnh báo và bài liên quan; không tự gộp.

### 4.3 Rao thẻ và Razz

List có tab `Chờ duyệt · Đã đăng · Đã đóng · Đã gỡ`, filter loại/mùa/đội/quốc tịch/ngày; mặc định bài chờ cũ nhất trước. Card mobile: thumbnail 72×96, loại, title 2 dòng, người đăng, giá/spot nếu có, thời điểm gửi. Detail: ảnh, mô tả, taxonomy, giá, contact, link nguồn; bên cạnh checklist `Ảnh rõ/quyền ảnh · Thông tin thẻ · Giá/spot · Liên hệ · Link ngoài`. Bản sửa của bài public có diff giữa public revision và pending revision.

Footer `Từ chối` và `Duyệt` chỉ hiện khi có quyền; reject/gỡ cần reason và confirmation. Duyệt Razz không xác nhận spot còn chỗ hoặc giá đúng; UI ghi `Do người đăng khai báo`. 409 nếu hai nhân sự xử lý cùng bài, không ghi đè. Sau duyệt, card rời queue và có thông báo kết quả nhỏ, không dùng confetti.

### 4.4 Phốt & phản ánh

Queue ưu tiên yêu cầu che PII/sửa/gỡ. Review workspace có 3 nhóm: **Nguồn & chứng cứ nội bộ**, **Bản công khai đã biên tập**, **Quyết định & lịch sử**. Mobile là 3 tab cùng thứ tự. Nhãn xác minh bắt buộc, title trung tính; ảnh/chứng cứ admin_only không thể được chọn làm ảnh public. Phản hồi bên liên quan phải duyệt riêng. Publish/reject/remove yêu cầu reason và audit; không có bảng vàng xếp hạng người bị nêu tên.

### 4.5 Danh mục, ảnh, người dùng

Taxonomy gồm mùa thẻ, đội, quốc tịch, hãng, set, cầu thủ, loại thẻ, tag. Mỗi hàng có tên/slug/số bài tham chiếu/active. Add/edit dùng form đơn giản; không xóa danh mục đang được dùng, chỉ deactivate. Media Library phân biệt public image và private evidence; upload có progress, lỗi MIME/quá dung lượng từng file, alt/rights. Users cho khóa/mở account và phân quyền staff theo BE; không hiện OAuth token. Audit filter actor/action/date, before/after đã che dữ liệu nhạy cảm.

### 4.6 Trang chủ — chỉ chọn lead, không kéo thả module

`/trang-chu` hiển thị sơ đồ **cố định** 5 khối: Bài nổi bật, Bảng tin 3, Rao thẻ 4, Razz 2, Phốt 2. CMS chỉ chọn `lead_article_id`; các phần còn lại lấy bài public mới nhất theo BE. Bài lead phải published, có cover 16:9 và summary. Preview hai viewport 390px/1200px cho thấy đúng thứ tự, khoảng trắng và trạng thái khi một khối rỗng. Nút `Lưu lựa chọn` dùng version/optimistic lock, audit người đổi. Nếu lead bị gỡ, backend tự fallback; CMS thấy banner `Bài nổi bật đã không còn khả dụng`. Không có nhập HTML/JS, đổi thứ tự, pin hàng loạt hoặc lịch hẹn module.

## 5. Component và trạng thái chuẩn

| Component | Quy tắc |
|---|---|
| `QueueCard` | Một loại, title, metadata, thời điểm, status; toàn card mở detail; không có 5 nút action trên card. |
| `DataTable` | Server pagination/sort; filter trong URL, refresh/back không mất; mobile đổi thành card. |
| `MediaPicker` | Chỉ chọn asset ready, đúng quyền; alt bắt buộc với ảnh nội dung; private evidence không có trong picker public. |
| `DecisionSheet` | Tóm tắt action, reason khi cần, nút xác nhận ghi đúng hành động; không tự đóng trước response server. |
| `VersionDiff` | Field cũ/mới rõ, giá/ảnh/liên hệ có nhãn; không chỉ tô đỏ/xanh. |

Loading giữ khung row/card; rỗng do filter hiện `Xóa bộ lọc`; save lỗi hiện `Chưa lưu` và giữ form; 401 khóa dữ liệu nhạy cảm và login lại; 409 tải bản mới; 422 focus field lỗi đầu; 5xx có request_id. Mọi mutation không tự retry khi chưa có Idempotency-Key. Ngày giờ hiện `dd/MM/yyyy HH:mm` giờ Việt, tiền VND định dạng có dấu phân cách nhưng gửi số nguyên.

## 6. Kiểm thử nghiệm thu

1. Chọn một bài lead → Home 390/1200 hiển thị đúng; gỡ lead → fallback, không để lỗ hổng. Home chỉ có 5 khối đúng số item; khối rỗng tự ẩn.
2. Thành viên gửi tin → queue → accepted → editor biên tập → publish; submission chưa accepted/không tạo article không xuất hiện public.
3. Member đăng rao/Razz kèm ảnh/liên hệ → duyệt → FE lọc đúng mùa/đội/quốc tịch; sửa giá/ảnh cần duyệt lại.
4. Case private evidence không có trong preview public; request sửa/gỡ có reason/audit; moderator thiếu quyền không tải chứng cứ.
5. Mobile 320/390/768, desktop 1200: bảng chuyển card, action bar không bị bàn phím/safe area che, keyboard/focus hoạt động. Filter URL và tiền/giờ roundtrip đúng.

**Definition of Done:** `lint`, `typecheck`, build, API contract tests và E2E luồng chính pass; loading/empty/error đầy đủ; README env/auth/CSRF/OpenAPI/mock. Không publish dữ liệu minh họa.
