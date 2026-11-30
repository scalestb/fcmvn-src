# FCMVN.COM — SPEC Web App công khai (Nuxt)

**Phiên bản:** 3.0 · **Ngày:** 2026-12-01 · **Mục đích:** đặc tả giao diện và trải nghiệm để triển khai. API/trạng thái chuẩn nằm ở `FCMVN_02_BE_LARAVEL_SPEC.md`; quy trình biên tập ở `FCMVN_03_CMS_VITE_SPEC.md`.

## 1. Sản phẩm và phạm vi

FCMVN là nơi cộng đồng thẻ bóng đá Việt Nam **đọc tin, tìm/rao thẻ, xem Razz và gửi phản ánh**. Người mới phải hiểu website làm gì trong vài giây; người quay lại phải tìm được mục cần xem mà không qua nhiều lớp điều hướng. Giao diện mobile giống một app: thanh điều hướng dưới, trang con có nút quay lại, hành động chính dễ chạm. Nội dung công khai vẫn có URL riêng và SSR để chia sẻ/tìm kiếm được.

| Nhóm | Chức năng cần xây |
|---|---|
| Bảng tin | Sự kiện, tin/hóng hớt cộng đồng do biên tập duyệt; thành viên có form gửi tin/link để đề xuất. |
| Rao thẻ | Bán, đổi, tìm mua; ảnh, mô tả, mùa thẻ/đội/quốc tịch, giá nếu có, liên hệ. |
| Razz | Bài đăng Razz có ảnh, số spot/giá nếu được khai báo, quy tắc, link gốc/liên hệ; không giữ spot hoặc thanh toán trong app. |
| Phốt & phản ánh | Case đã được duyệt, nhãn xác minh, nguồn và phản hồi; thành viên gửi phản ánh/yêu cầu sửa/gỡ. |
| Tài khoản | Login Google/Facebook, hồ sơ tối thiểu, bài của tôi, tin đã gửi, đăng xuất. |

**Không xây trong phiên bản này:** Tủ thẻ, Hộ chiếu thẻ, ghép thẻ tự động, thông báo/push/email digest, lịch sự kiện riêng, quay số Razz, điểm thưởng/streak, bình luận/nhắn tin nội bộ, thanh toán. Không dựng màn hình hoặc API giả cho các mục này. Khi có nhu cầu thực, tạo SPEC bổ sung riêng.

## 2. Công nghệ và cấu trúc

- Nuxt + Vue 3 + TypeScript strict, Tailwind, Pinia chỉ cho session/UI state, typed API sinh từ BE OpenAPI. SSR cho home/list/detail công khai; member form là client interaction với dữ liệu phiên không cache public.
- Feature modules: `editorial`, `listings`, `razz`, `cases`, `auth`, `profile`, `search`, `taxonomy`; `app/pages` chỉ map route; component nền tảng trong `shared/ui`. Không tạo store chứa toàn bộ API response.
- PWA mức cơ bản: manifest, icon, `display=standalone`, safe area, cache static shell. Không cache listing/Razz/case hoặc dữ liệu tài khoản; offline hiển thị trang thử lại. Trình duyệt không hỗ trợ cài đặt vẫn hoạt động đầy đủ.
- Mock chỉ bật qua env local với banner `Dữ liệu minh họa`; cùng DTO/error với OpenAPI. Production không có nội dung giả.

## 3. Bản đồ trang và điều hướng

| Route | Màn hình |
|---|---|
| `/` | Trang chủ theo bố cục cố định ở mục 5. |
| `/cong-dong`, `/cong-dong/[slug]` | Bảng tin; tab `Tất cả`, `Sự kiện`, `Hóng hớt`; chi tiết bài. |
| `/rao-the`, `/rao-the/[slug]` | Rao thẻ; list/filter/chi tiết/liên hệ. |
| `/razz`, `/razz/[slug]` | Bài Razz; list/chi tiết/link gốc. |
| `/phot`, `/phot/[slug]` | Phốt & phản ánh đã duyệt; nhãn xác minh. |
| `/tim-kiem` | Tìm trong tin, rao, Razz và phản ánh công khai. |
| `/login`, `/tai-khoan` | Login và tài khoản. |
| `/dang-bai`, `/bai-cua-toi`, `/bai-cua-toi/[id]/sua` | Tạo/quản lý bài rao và Razz; yêu cầu login. |
| `/gui-tin`, `/tin-da-gui`, `/gui-phan-anh`, `/phan-anh-cua-toi` | Gửi tin cộng đồng/phản ánh và xem trạng thái của mình. |
| `/gioi-thieu`, `/quy-dinh`, `/bao-mat`, `/dieu-khoan`, `/lien-he` | Thông tin tĩnh. |

Mobile bottom nav **5 mục**: `Trang chủ · Rao thẻ · Đăng (+) · Razz · Cộng đồng`. `Đăng` mở chọn `Rao thẻ / Razz / Gửi tin`, chưa login thì sang login và quay lại đúng thao tác. Avatar góc phải mở Tài khoản. Phốt có link rõ trong Bảng tin và một module trên Home; không cần tab thứ sáu. Trang detail/form ẩn bottom nav, dùng top bar Back. Desktop dùng header menu ngang với cùng tên mục; không có sidebar app trên trang công khai.

## 4. Chuẩn UI bắt buộc

### 4.1 Tính cách thị giác

Gợi cảm giác một tạp chí sưu tầm thẻ: sạch, điềm tĩnh, ảnh thẻ và tiêu đề giữ vai trò chính. Một font, một màu nhấn, nhiều khoảng trắng. **Không dùng** gradient, đổ bóng đậm, nền đen toàn trang, hero khẩu hiệu khổng lồ, logo bóng đá giả, card lồng card, emoji làm icon, ticker chạy chữ, carousel tự chạy, số liệu tương tác giả, ảnh stock sân bóng không liên quan. Không viết copy chung chung như “Khám phá thế giới đam mê bất tận”; tên section nói thẳng nội dung.

| Token | Giá trị | Dùng ở đâu |
|---|---|---|
| Font | `Be Vietnam Pro`, fallback system sans; self-host WOFF2 | Toàn bộ UI, tối đa 4 weight 400/500/600/700. |
| `--page` | `#F7F8F6` | Nền toàn trang. |
| `--surface` | `#FFFFFF` | Card, form, sheet. |
| `--text` | `#1C2922` | Tiêu đề/nội dung. |
| `--muted` | `#5F6F65` | Metadata. |
| `--line` | `#DCE4DE` | Viền/divider 1px. |
| `--green` | `#176B49` | Link, CTA chính, trạng thái active. |
| `--green-soft` | `#E8F3EC` | Chip được chọn. |
| `--warning` | `#8A5B13` | Chờ duyệt/chưa xác minh. |
| `--danger` | `#A83D3D` | Lỗi/gỡ bài. |

| Cấp chữ | Mobile | Desktop | Line-height / weight |
|---|---:|---:|---|
| H1 trang chủ/chi tiết | 26px | 34px | 1.25 / 700 |
| H2 section | 20px | 24px | 1.3 / 600 |
| H3 card/row | 16px | 18px | 1.4 / 600 |
| Body | 16px | 16px | 1.55 / 400 |
| Metadata/label | 12–13px | 13px | 1.45 / 500 |
| Giá | 17px | 19px | 1.35 / 700 |
| Button | 14px | 15px | 1.3 / 600 |

Không dùng chữ dưới 12px. Bài dài có cột đọc tối đa **68ch**. Text được zoom 200% mà không mất CTA; màu chữ/viền phải đạt WCAG AA. Tiêu đề tối đa 2 dòng ở card, metadata 1 dòng; detail không cắt nội dung. Ảnh bài tin 16:9; ảnh thẻ 3:4 `object-fit: contain`, không cắt mép. Placeholder là nền xám xanh và nét viền thẻ tối giản, không giả ảnh thật.

Với token trên, tương phản xấp xỉ: chữ chính/trắng 15.1:1, chữ phụ/trắng 5.3:1, chữ trắng/nút xanh 6.5:1. Khi đổi token phải đo lại, không chỉ đánh giá bằng mắt.

### 4.2 Lưới, khoảng cách và `div`

| Viewport | Container | Lưới | Padding/gap |
|---|---|---|---|
| 320–639px | full width, tối đa 480px | 4 cột nội bộ | mép 16px; cột 12px; section cách 36px. |
| 640–1023px | tối đa 920px | 8 cột | mép 24px; cột 16px; section cách 40px. |
| ≥1024px | tối đa 1200px | 12 cột | mép 32px; cột 24px; section cách 48px. |

Mỗi section gồm `section-header` (title trái, `Xem tất cả` phải) → 16px khoảng cách → content. Không bọc cả section trong một hộp trắng lớn; nền trang tạo khoảng nghỉ. Card dùng nền trắng, viền 1px `--line`, radius 12px, **không shadow mặc định**; hover desktop chỉ đổi viền, không nhấc card. Giữa các dòng tin dùng divider thay card lồng nhau. Spacing token 4/8/12/16/24/32/48px; không dùng giá trị ngẫu hứng. Form field cách nhau 20px; nhóm field cách nhau 32px. Tối đa một CTA primary trong một vùng nhìn.

### 4.3 Điều hướng và điều khiển mobile

- Top app bar cao 56px cộng safe area: logo chữ `FCMVN` trái; search và avatar phải. Trang con dùng Back + title rút gọn; share/report trong menu ba chấm nếu thiếu chỗ.
- Bottom nav cao tối thiểu 64px cộng `env(safe-area-inset-bottom)`, icon 22px + label 11–12px, active có text xanh và dấu gạch 2px. Nội dung có padding-bottom tương ứng; không che hàng cuối. Khi text lớn, nav tăng chiều cao, label được xuống dòng.
- Nút chính cao 48px, nút phụ/tap target ≥44px. Sheet filter cao tối đa 85dvh, header/footer cố định, nội dung cuộn; focus trap/restore. Action bar chi tiết rao gồm giá bên trái và `Liên hệ` bên phải, nằm trên safe area; ẩn khi bàn phím che form.
- Motion 150–200ms chỉ cho sheet, tab, trạng thái bấm. Hỗ trợ reduced motion. Không dùng vuốt làm cách duy nhất để xem ảnh, lọc hoặc đóng sheet. Không khóa back/pinch zoom.

### 4.4 Kích thước component để dựng đồng nhất

| Thành phần | Quy cách |
|---|---|
| `SectionHeader` | H2 + link chữ `Xem tất cả`, cùng baseline; gap xuống content 16px; link có vùng chạm 44px. |
| `LeadCard` | Ảnh 16:9; dưới ảnh padding 16px, nhãn/ngày → title → summary → nguồn, mỗi tầng cách 8px; viền 1px, radius 12px. |
| `NewsRow` | Min-height 88px; padding dọc 12px; title tối đa 2 dòng; divider 1px dưới, không viền bốn cạnh. |
| `ListingCard` | Ảnh 3:4 toàn chiều rộng; phần chữ padding 12px; loại rao/giá/tên thẻ rõ; viền 1px, radius 12px. |
| `RazzRow` | Mobile ảnh 96×128px, gap 12px, text chiếm phần còn lại; desktop ảnh 112×148px; divider giữa row. |
| `CaseRow` | Không ảnh mặc định; padding 16px 0, title/nhãn/tóm tắt/ngày; divider giữa row. |
| `FilterChip` | Cao 36px, radius pill, nội dung 13px; nút xóa có tap area tối thiểu 44px. |
| `TextField` | Cao tối thiểu 48px, border 1px, radius 8px; label trên field cách 8px, error bên dưới cách 4px. |
| `PrimaryButton` | Cao 48px, radius 8px; một CTA chính cho mỗi màn hoặc sheet; loading giữ nguyên chiều rộng. |

Những kích thước này là mốc thiết kế; nếu nội dung tiếng Việt dài hoặc người dùng tăng font, chiều cao **được nở**, không đặt `height` cứng lên vùng chữ. Icon luôn đi cùng nhãn ở điều hướng; trạng thái không truyền bằng màu đơn lẻ.

## 5. Trang chủ — bố cục cố định

### 5.1 Thứ tự và nguồn dữ liệu

Home có **5 khối nội dung**, không thêm block quảng cáo/“dành cho bạn” tự động. `GET /home` trả đúng khối và số item ở BE SPEC. Nội dung đã public, có ảnh/nguồn/thời điểm thật. Thứ tự từ trên xuống:

1. **Bài nổi bật:** một bài sự kiện/tin do CMS chọn; nếu chưa chọn, bài mới nhất đủ cover và summary. Không có hero nếu kho bài trống.
2. **Bảng tin:** ba bài mới nhất khác bài nổi bật; mỗi item có nhãn `Sự kiện` hoặc `Hóng hớt/Tin`, tiêu đề, nguồn và ngày. `Xem tất cả` đến `/cong-dong`.
3. **Rao thẻ mới:** bốn listing bán/đổi/tìm mua đã duyệt, sắp theo published_at mới nhất. `Xem tất cả` đến `/rao-the`.
4. **Razz mới:** hai listing Razz đã duyệt; hiển thị spot/giá chỉ khi chủ bài khai báo, kèm thời điểm cập nhật. `Xem tất cả` đến `/razz`.
5. **Phốt & phản ánh:** hai case đã duyệt; title trung tính, nhãn xác minh, ngày cập nhật; không dùng ảnh chân dung làm mồi nhấn. `Xem tất cả` đến `/phot`.

Khối rỗng được **ẩn hẳn**, khối sau dồn lên; không hiện placeholder `Sắp ra mắt` trên Home. Bài nổi bật không lặp trong Bảng tin. Home không hiển thị giá thị trường, số thành viên online, “đang hot” tự tính, số spot còn lại suy đoán, hoặc CTA đăng nhập chiếm màn hình. CTA `Đăng bài` đã có ở nav; cuối Home có một dòng hướng dẫn ngắn cho người mới và link Quy định.

Nếu **cả năm khối đều rỗng** khi mới mở cộng đồng, thay bằng một panel duy nhất: `FCMVN đang bắt đầu cùng cộng đồng thẻ bóng đá Việt Nam` + một câu mô tả + hai link `Gửi tin` và `Rao thẻ`. Không nhân năm empty state trên cùng trang.

### 5.2 Bố cục mobile 390px

```text
Top bar 56px: FCMVN                         Search  Avatar
16px khoảng trống
Bài nổi bật: ảnh 16:9 toàn bề ngang; nhãn loại + ngày;
              tiêu đề tối đa 3 dòng; summary tối đa 2 dòng
36px khoảng trống
Bảng tin                            Xem tất cả
  3 dòng tin, mỗi dòng cao theo nội dung; divider giữa dòng
36px khoảng trống
Rao thẻ mới                         Xem tất cả
  lưới 2 cột × 2 hàng, gap 12px; ảnh 3:4
36px khoảng trống
Razz mới                            Xem tất cả
  2 row ngang: ảnh 96×128 trái, title/spot/giá phải
36px khoảng trống
Phốt & phản ánh                     Xem tất cả
  2 row chữ + nhãn xác minh, không dùng ảnh người bị nêu tên
48px khoảng trống → hướng dẫn / footer
Bottom nav + safe area
```

Ở 320px vẫn 2 cột rao thẻ nếu card còn ≥136px; dưới ngưỡng này chuyển 1 cột. Không dùng carousel ngang trên Home: bốn thẻ và hai Razz phải nhìn thấy bằng cuộn dọc tự nhiên. Bài nổi bật không overlay chữ lên ảnh; ảnh và chữ ở hai vùng riêng để luôn đọc rõ. Trong màn đầu 390×844, người dùng thấy top bar, bài nổi bật và đầu Bảng tin; không lấp màn bằng banner/intro.

### 5.3 Bố cục desktop 1200px

```text
Header 64px, menu ngang
Container 1200px / grid 12 cột / gap 24px
Row A: Bài nổi bật 7 cột  | Bảng tin 5 cột
48px khoảng trống
Row B: Rao thẻ mới 8 cột | Razz mới 4 cột
       Rao: grid 4 card, gap 12px; ảnh mỗi card giữ tỷ lệ 3:4
48px khoảng trống
Row C: Phốt & phản ánh 12 cột, 2 row chữ trong 2 cột cân nhau
Footer tối đa 1200px
```

Trên desktop, cả 4 item Rao thẻ hiện cùng hàng; nếu card hữu dụng xuống dưới 176px thì chuyển module Rao/Razz thành hai hàng full width thay vì ép chữ. Tablet dùng 8 cột: lead 5 + Bảng tin 3 nếu đủ 768px, dưới đó Rao/Razz mỗi module full width. Các module có mép căn cùng lưới, không đặt một banner rộng lệch hàng. Không cố kéo chiều cao hai cột bằng nội dung giả; khoảng trống cuối cột được chấp nhận.

### 5.4 Mẫu nội dung và giới hạn hiển thị

| Module | Bắt buộc | Nếu thiếu dữ liệu |
|---|---|---|
| Lead | Ảnh, nhãn loại, title, summary, source/author, published_at. | Không chọn bài thiếu cover; fallback bài đủ điều kiện rồi mới ẩn. |
| Bảng tin | Nhãn loại, title 2 dòng, source, ngày. | Thiếu ảnh vẫn hiển thị dạng text row. |
| Rao | Ảnh 3:4, title 2 dòng, loại rao, giá hoặc `Liên hệ`, mùa/đội nếu có. | Thiếu metadata thì bỏ dòng đó; không ghi `N/A`. |
| Razz | Ảnh, title, spot và giá nếu có, `Cập nhật lúc…`. | Không suy diễn “còn N spot”; thiếu giá ghi `Xem chi tiết`. |
| Phốt | Title trung tính, verification label, ngày cập nhật, tóm tắt 2 dòng. | Không dùng ảnh chứng cứ chưa duyệt. |

### 5.5 Khung HTML/CSS để không lệch bố cục

```html
<main class="home-page">
  <div class="home-page__top">
    <section class="home-lead" aria-labelledby="lead-title">...</section>
    <section class="home-news" aria-labelledby="news-title">...</section>
  </div>
  <div class="home-page__market">
    <section class="home-listings" aria-labelledby="listings-title">...</section>
    <section class="home-razz" aria-labelledby="razz-title">...</section>
  </div>
  <section class="home-cases" aria-labelledby="cases-title">...</section>
</main>
```

`home-page` dùng max-width 1200px và padding theo breakpoint. Hai wrapper chỉ làm grid: mobile một cột, gap giữa section 36px; desktop mỗi wrapper 12 cột, `home-lead` span 7, `home-news` span 5, `home-listings` span 8, `home-razz` span 4; `home-cases` full width. Mỗi section header/content là hai tầng duy nhất, không bọc thêm `Card`/`Panel` chung. Nếu một wrapper chỉ còn một section, section đó span 12; nếu cả hai rỗng, không render wrapper. Không để div rỗng giữ chiều cao. `<section>` có heading thật; list item là `<article>`/`<a>` đúng ngữ nghĩa.

## 6. Màn hình theo chuyên mục

### 6.1 Bảng tin

List có tab `Tất cả · Sự kiện · Hóng hớt`, search và phân trang `Xem thêm`. Item dùng ảnh nhỏ 96×72 nếu có, title + nhãn + nguồn/ngày; không hiện số like/share nếu không có nguồn đáng tin. Detail dùng cột đọc 68ch, H1, nhãn, thời gian, cover có caption, nội dung, nguồn và bài liên quan tối đa 3. Nút `Gửi tin cộng đồng` mở form title 10–120 ký tự, mô tả, URL nguồn, tối đa 3 ảnh; sau gửi là `Chờ duyệt`, không tự public.

### 6.2 Rao thẻ

List có tab `Tất cả · Bán · Đổi · Tìm mua`, filter theo mùa thẻ/đội/quốc tịch trước, `Thêm bộ lọc` mở hãng/set/cầu thủ/giá/địa điểm. Filter đang dùng hiện chip có X; sort `Mới nhất · Giá tăng · Giá giảm`. Mobile 2 cột card, desktop 4 cột; ảnh thẻ 3:4 không crop. Card: loại rao, title, giá, một dòng mùa/đội. Chi tiết: gallery tối đa 10 ảnh, thông số, tình trạng, mô tả, người đăng, ngày đăng/cập nhật, CTA liên hệ qua phone/Zalo/Facebook/email mà owner đã công khai. Bài đóng hiện nhãn `Đã đóng` và ẩn CTA liên hệ.

### 6.3 Razz

List dùng row ảnh + thông tin thay grid rao thẻ để nhìn rõ quy tắc/spot. Detail có ảnh, title, thông tin spot/giá/thời gian do chủ bài khai báo, quy tắc đầy đủ, link bài gốc, nút liên hệ. Dòng `Do người đăng cập nhật lúc…` luôn gần spot/giá. Không có nút đặt spot, giữ chỗ, thanh toán, đếm ngược gây gấp gáp hoặc trạng thái `còn chỗ` tự tính.

### 6.4 Phốt & phản ánh

List chỉ có case đã duyệt, nhãn `Chưa xác minh · Đã xác minh nguồn · Có phản hồi · Đã cập nhật`; tiêu đề trung tính. Detail: tóm tắt, diễn biến, nguồn đã phép công khai, phản hồi, lịch sử chỉnh sửa/gỡ. Form gửi phản ánh nhắc che thông tin cá nhân của người khác; bài vào hàng đợi kiểm duyệt. Có nút gửi yêu cầu sửa/gỡ và báo cáo vi phạm. Không có bảng xếp hạng người bị phản ánh.

### 6.5 Login, đăng bài và tài khoản

Login có hai nút Google/Facebook, lợi ích viết trong hai câu ngắn, Điều khoản/Bảo mật; sau OAuth quay về thao tác đang làm. Form đăng bài 3 bước trên mobile `Thông tin thẻ → Ảnh & giá → Liên hệ & xem trước`; top bar có tiến độ `1/3`, footer CTA `Tiếp tục/Gửi duyệt`. Chỉ field liên quan loại bài mới xuất hiện; Razz thêm spot/quy tắc/link gốc. Upload ảnh có preview/progress/retry. Rời form có `Lưu nháp/Bỏ thay đổi/Tiếp tục`; lỗi giữ dữ liệu. `Bài của tôi` có trạng thái `Nháp · Chờ duyệt · Đã đăng · Đã đóng · Từ chối`, lý do từ chối và nút sửa. Trang tài khoản chỉ có Hồ sơ, Bài của tôi, Tin đã gửi, Phản ánh của tôi, Quy định, Đăng xuất.

## 7. Trạng thái, microcopy và nghiệm thu

- Loading dùng skeleton đúng kích thước card/row; rỗng do filter nói `Không tìm thấy bài phù hợp` + `Xóa bộ lọc`; rỗng do chưa có dữ liệu nói `Chưa có bài trong mục này`. Lỗi có `Thử lại`, không làm mất filter/vị trí cuộn. Offline nói rõ dữ liệu không cập nhật.
- Giá null là `Liên hệ`, giá 0 chỉ hiển thị 0 khi người đăng nhập đúng 0. Thời điểm hiển thị giờ Việt Nam và có `Cập nhật lúc…` khi thông tin dễ đổi. Nút dùng động từ rõ (`Gửi duyệt`, `Đóng bài`, `Liên hệ`), không dùng `OK` chung chung.
- Kiểm 320/360/390/430/768/1280px, zoom text 200%, keyboard/focus/safe area, không cuộn ngang toàn trang. Tại 390px không có chữ đè ảnh hoặc CTA bị bottom nav che. Browser Back giữ filter/scroll; mọi sheet đóng bằng X/Escape và trả focus.
- Đọc Home lần đầu: người dùng nhận biết 4 chủ đề chính; trong tối đa 2 tap từ Home tới list Rao/Razz/Bảng tin/Phốt; từ card rao tới cách liên hệ trong 1 tap detail + 1 tap CTA. Mock chỉ dùng nội dung tiếng Việt thực tế và ghi rõ là minh họa, không dùng Lorem Ipsum hoặc số liệu giả.
- E2E: khách xem 5 module Home và trang con; member login, gửi tin/đăng thẻ/đăng Razz, theo dõi trạng thái; moderator gỡ bài thì Home/list/detail cập nhật. SEO SSR/canonical/sitemap chỉ cho nội dung public. Chạy lint/typecheck/build và các luồng E2E chính trước bàn giao.

**Tham chiếu:** [WCAG 2.2 về reflow 320px](https://www.w3.org/WAI/WCAG22/Understanding/reflow), [WCAG 2.2](https://www.w3.org/TR/WCAG22/), [Be Vietnam Pro / giấy phép](https://github.com/google/fonts/blob/main/ofl/bevietnampro/OFL.txt).
