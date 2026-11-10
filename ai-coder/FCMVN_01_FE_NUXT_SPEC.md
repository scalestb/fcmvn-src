# FCMVN.COM — Đặc tả Website công khai (Nuxt)
**Phiên bản:** 1.0 · **Ngày:** 2026-11-10 · **Vai trò:** Đầu vào thực thi cho Codex Agent FE

> **Mục tiêu:** Xây dựng FCMVN — Football Community Meme VN, một cổng thông tin cộng đồng sưu tầm thẻ bóng đá, theo dõi bài viết nóng, tổng hợp tin BID/Razz/Spot Box dẫn về nguồn, tổ chức Razz Thread nội bộ mang tính giải trí không thanh toán, và quản lý chuyên mục phản ánh cộng đồng có kiểm duyệt. **Chỉ có 3 tài liệu đặc tả của dự án:** tài liệu này (Public FE), `FCMVN_02_BE_LARAVEL_SPEC.md` (BE) và `FCMVN_03_CMS_VITE_SPEC.md` (CMS). Backend là nơi sở hữu schema và contract; FE không định nghĩa endpoint tùy ý.

## 0. Chỉ dẫn bắt buộc cho Codex
1. Đọc cả ba tài liệu, đặc biệt phần **API Contract** trong đặc tả BE. Không đoán response hoặc tự phát minh endpoint.
2. Tạo ứng dụng chạy được ngay với **mock adapter được đánh dấu rõ** nếu BE chưa sẵn sàng; mock phải cùng kiểu với OpenAPI và có thể tắt hoàn toàn bằng env.
3. Ưu tiên dọc từng feature hoàn chỉnh (UI → data loading → trạng thái → lỗi → kiểm thử); tránh chỉ dựng giao diện demo tĩnh.
4. Giữ giao diện bằng **tiếng Việt**, dùng Unicode đúng dấu; timezone hiển thị `Asia/Ho_Chi_Minh`, dữ liệu truyền tải ISO 8601/UTC.
5. Không thu thập hay lưu Facebook cookie/session/access token của khách truy cập; không tự động fetch các nguồn Facebook không được cấp quyền từ FE.
6. Các mục BID và Razz có thể chứa giá **tham khảo từ bài đăng gốc**, nhưng website **không xử lý đặt cọc, thanh toán, cược hay tự động chuyển tiền** ở MVP. Cơ chế Razz nội bộ chỉ là bốc thăm phi thương mại; các chức năng có tiền thật phải được đánh giá pháp lý trước khi phát hành.
7. Chuyên mục “Bốc phốt” phải thể hiện đây là **phản ánh/chưa xác minh** cho đến khi biên tập viên kiểm chứng; ẩn dữ liệu cá nhân, có phản hồi, yêu cầu gỡ/sửa, không mặc định kết luận ai vi phạm.

## 1. Công nghệ và tiêu chuẩn
| Layer | Lựa chọn | Vai trò / ghi chú |
|---|---|---|
| Framework | **Nuxt 4.x stable** + Vue 3 + TypeScript strict | SSR/Hybrid Routing, SEO, composables; không dùng preview Nuxt 5 ở production |
| Runtime | Node.js LTS phù hợp Nuxt 4, ưu tiên **Node 22.12+ hoặc LTS mới hơn được kiểm chứng** | pin trong `.nvmrc`, Docker và CI |
| Styling | Tailwind CSS 4 + CSS variables | Design tokens; hạn chế CSS tùy tiện |
| UI primitives | Reka UI + shadcn-vue (các component cần thiết) | Accessible, chỉnh sửa được source, phong cách góc vuông |
| Icon | `lucide-vue-next` hoặc `@nuxt/icon` (chọn một chuẩn) | SVG, tree-shake |
| API | `useAsyncData`/`useFetch` + typed `$fetch` client | SSR hydrate đúng, tránh duplicate request |
| OpenAPI | `openapi-typescript` (types) hoặc Orval tương thích Vue | BE xuất OpenAPI 3.1; sinh types trong CI |
| State | Pinia cho UI state / dữ liệu phiên client | **Không** lưu toàn bộ server response trùng cache |
| Forms | VeeValidate + Zod | Input Razz Thread, host unlock, báo cáo nội dung |
| Date | `date-fns` + locale `vi` | Định dạng VND, ngày/giờ; countdown đồng hồ client |
| Images | `@nuxt/image` hoặc provider image CDN | responsive srcset; fallback ảnh lỗi; không rehost FB trái phép |
| SEO | `useSeoMeta`, `useHead`, sitemap + robots | Article, breadcrumbs, canonical, OpenGraph |
| Testing | Vitest + Vue Test Utils + Playwright | unit, integration, e2e desktop/mobile |
| Observability | Sentry (tùy môi trường), Web Vitals | PII redaction, request correlation ID |
| Quality | ESLint + Prettier + `vue-tsc` | CI fail nếu type/lint lỗi |

**Nguyên tắc chọn thư viện:** Kiểm tra package có tương thích Nuxt 4/Vite hiện tại trước khi cài. Pin major/minor bằng lockfile và đảm bảo không có module nuxt-deprecated. Nếu shadcn-vue preset có xung đột SSR, dùng Reka UI trực tiếp cho component đó.

## 2. Định vị sản phẩm, người dùng và phạm vi
### 2.1 Đối tượng
- **Khách không đăng nhập:** xem thẻ/bài hot, BID hôm nay, Razz ngoài FB, Spot Box, chuyên mục phản ánh, đọc Razz Thread, chia sẻ đường dẫn.
- **Thành viên cộng đồng (MVP có thể chưa cần đăng nhập):** tạo Razz Thread giải trí với mật khẩu host; gửi đề xuất liên kết hoặc báo cáo nội dung qua form có chống spam.
- **Host Thread:** nhập mật khẩu để unlock, thêm giải, thêm danh sách spot/tên, tung 1/2/3 viên xúc xắc để xác định số lượt quay, chạy bốc thăm và chia sẻ biên bản.
- **Biên tập/CMS:** thực hiện trong ứng dụng Vite riêng, không truy cập UI quản trị từ FE công khai.

### 2.2 Mốc tính năng
- **MVP / P0:** home, hot cards/posts, danh sách BID/Razz/Spot Box, link FB nguồn, filter/search, chi tiết, Razz Thread create/join/host/dice/draw/share, trang phản ánh đã duyệt và gửi phản hồi/gỡ, SEO, responsive.
- **P1:** saved filters, thông báo in-app, yêu thích, bảng giá thẻ thủ công, realtime SSE, đăng ký tài khoản, analytics nâng cao.
- **Ngoài MVP:** ví điện tử, thu tiền spot, escrow, tài khoản Facebook session crawler, nội dung group riêng tư, cơ chế đặt cược hoặc lô đề.

## 3. Sitemap và URL canonical
| URL | Render | Nội dung / dữ liệu |
|---|---|---|
| `/` | SSR + SWR 60s | Hero, hot cards, hot posts, BID ending soon, Razz hôm nay, Spot Box, phản ánh mới |
| `/hot` | SSR + SWR 60s | Trang sự kiện nóng, tab Thẻ hot / Bài hot |
| `/hot/cards` | SSR + SWR 120s | Bộ sưu tập thẻ hot theo ngày/tuần, filter |
| `/hot/cards/[slug]` | SSR + SWR 300s | Chi tiết thẻ, hình, metadata, bài liên quan |
| `/hot/posts` | SSR + SWR 60s | Feed bài viết hot; nguồn FB ngoài site |
| `/hot/posts/[slug]` | SSR + SWR 120s | Chi tiết tóm tắt nội dung được phép, link nguồn |
| `/market/bids` | SSR (cache ngắn ≤15s cho public list) | BID còn hiệu lực / đã kết thúc |
| `/market/razz` | SSR (cache ngắn ≤30s) | Razz từ các group/nguồn cộng đồng |
| `/market/spot-box` | SSR (cache ngắn ≤30s) | Spot Box, giá/slot nếu có |
| `/market/[slug]` | SSR (không cache trạng thái cập nhật) | Chi tiết listing nguồn + history + cảnh báo độ trễ |
| `/razz` | SSR cho list | Danh sách Razz Thread tự tạo |
| `/razz/create` | SSR shell + client form | Form tạo thread |
| `/razz/[slug]` | SSR public + client interactions; **no shared cache** | Thông tin thread, spots, giải thưởng, kết quả |
| `/reports` | SSR + SWR 90s | Các phản ánh cộng đồng đã duyệt, lọc trạng thái |
| `/reports/[slug]` | SSR có kiểm duyệt + SWR 90s | Timeline sự việc, chứng cứ được phép, phản hồi, cải chính |
| `/about`, `/guidelines`, `/privacy`, `/terms`, `/contact` | prerender/static | Giới thiệu, quy tắc, quyền riêng tư, điều khoản, liên hệ |
| `/search` | SSR query-aware hoặc client debounce | Tìm thẻ, bài, listing (không index các query riêng) |
| `/404`, `/500` | framework | Trang lỗi hữu ích, nút quay lại |

**Không phân biệt page `razz` nội bộ với listing FB:** `/market/razz` là **tin Razz tham khảo từ FB**; `/razz` là **công cụ tạo Razz Thread trên FCMVN**. Hai domain model tách biệt.

## 4. Phong cách UI/UX: “Stadium Editorial + Collector Market”
### 4.1 Visual direction
- Sắc thái **thể thao, hiện đại, nhanh, giàu hình ảnh thẻ**, kết hợp bố cục editorial + bảng tin thị trường; không giống mẫu dashboard SaaS chung chung.
- **Logo text:** `FCMVN` đậm, subline `FOOTBALL COMMUNITY MEME VN`; ưu tiên logo wordmark, không sử dụng logo CLB/bản quyền như thương hiệu FCMVN.
- Bề mặt chủ đạo dark navy, tương phản tốt; light mode tùy chọn P1.
- **Design tokens:**
  - `--bg: #0B1220` (navy đen), `--surface: #121D30`, `--surface-raised: #19273D`
  - `--text: #F3F6FA`, `--muted: #99A9BE`, `--border: #2B3B53`
  - `--primary: #19C58A` (xanh sân cỏ), `--accent: #FFBB55` (vàng highlight), `--danger: #F46B6B`
  - `--radius-sm: 4px`, `--radius-md: 6px`, `--radius-lg: 8px` — ưu tiên các góc sắc, rõ nét.
  - Font gợi ý `Be Vietnam Pro` cho UI + `Barlow Condensed` cho tiêu đề số liệu (có fallback, tự host font hợp lệ).
- Spacing 4/8/12/16/24/32/48px; container max-width 1320px, padding 16 mobile, 24 tablet, 32 desktop.
- Card thẻ bóng đá tỉ lệ ảnh **3:4**; card bài viết 16:9; market image 4:5 hoặc 1:1 với `object-fit: cover`.
- Chủ động sử dụng ảnh mẫu **có quyền sử dụng**; không lấy hình ngẫu nhiên có bản quyền và không “hotlink” ảnh FB riêng tư.

### 4.2 Responsive & interaction
| Breakpoint | Bố cục |
|---|---|
| `<640px` | 1 cột feed; 2 cột thẻ nhỏ; header gọn; **bottom nav 4 tab**: Home, Chợ, Razz, Cộng đồng; filter mở drawer |
| `640–1023px` | 2 cột bài, 3 cột thẻ; sidebar thu gọn |
| `≥1024px` | Layout 12 cột: nội dung 8–9, sidebar 3–4; 4–5 cột thẻ |
| `≥1440px` | container giữa màn hình, không để dòng text quá dài |
- Header sticky cao ~64px; thanh tìm kiếm toàn cục desktop, icon tìm kiếm mobile.
- Hero đầu trang: “Sự kiện nóng hôm nay”, 1 banner lớn + 2 tile nhỏ; nguồn CMS cấu hình.
- “BID sắp chốt”: countdown **hiển thị giờ VN, thời gian cập nhật cuối và tình trạng stale**; timer chỉ hiển thị, không suy diễn giá thời gian thực.
- CTA `Xem bài gốc trên Facebook` mở `target="_blank" rel="noopener noreferrer nofollow"`, hiển thị logo nguồn chỉ ở ngữ cảnh tham chiếu.
- Empty / loading skeleton / error retry cho mọi danh sách; pagination hoặc “Xem thêm”, không endless-scroll bắt buộc.
- Focus visible, keyboard navigation, aria-label cho xúc xắc, alt text; target cảm ứng ≥44×44px; hỗ trợ `prefers-reduced-motion`.

## 5. Đặc tả từng màn hình / component
### 5.1 Trang chủ (`/`)
**Sections theo thứ tự:** Header → hot ticker → hero 3 ô → `TrendingCards` → `HotPosts` → `BidEndingSoon` → `CommunityMarket` (Razz FB / Spot Box) → `NewReports` → CTA tạo Razz Thread → footer.
- TrendingCards: thẻ ảnh 3:4, player, team, set/year, badge HOT, thời gian cập nhật; click chi tiết.
- HotPosts: ảnh, tiêu đề được biên tập, trích đoạn, nhãn `Nguồn: Facebook`, nhóm/nguồn, `published_at`, số tương tác *nếu có dữ liệu thực*, không bịa metric.
- BID widget: ảnh bid, giá hiện tại dạng `1.250.000 ₫` nếu nhập; thiếu giá ghi “Chưa cập nhật”; số giờ countdown; Badge `Đã kết thúc`.
- Home sections sắp xếp qua API `GET /api/v1/home`; không tự tạo các request waterfall không cần thiết.

### 5.2 Hot cards (`/hot/cards`, `/hot/cards/[slug]`)
- List filter: cầu thủ, CLB, hãng (Topps/Panini/... từ CMS), set, mùa, nổi bật; sort `hot_score|newest`.
- Card component: tên thẻ, player, rarity/parallel nếu có, set, ảnh, nhãn “Đang được quan tâm”.
- Chi tiết: gallery tối đa 6 ảnh, metadata, liên kết tham khảo, bài liên quan, disclaimer nếu có tham khảo giá.
- Không hiển thị giá trị thị trường chính xác nếu không có nguồn/độ mới; nếu có ghi `Nguồn`, `thời điểm ghi nhận`.

### 5.3 Hot posts (`/hot/posts`, `/hot/posts/[slug]`)
- Tabs: tất cả / meme / tin tức / card pull / drama; date range, search; các loại phụ thuộc taxonomy từ CMS.
- Card nguồn: headline, editorial summary, ảnh, nhóm Facebook, post URL; badge `Biên tập lại` / `Nguồn bên ngoài`.
- Nội dung nguồn Facebook chỉ hiển thị phần được phép, không nhúng iframe để vượt quyền xem của Group riêng tư.

### 5.4 Chợ BID (`/market/bids`)
- Header ngày hiện tại, số tin **đang mở** từ dữ liệu có thật, nút filter `Đang BID | Kết thúc | Tất cả`.
- Item: thumbnail, card/item title, `current_price_vnd`, `ends_at`, `last_verified_at`, `source_group.name`, `source_url`, trạng thái: `active|ended|unknown`.
- Các giá được dán nhãn “Giá cập nhật lúc … — kiểm tra bài gốc trước khi giao dịch”; lịch sử giá chỉ khi operator cập nhật.
- Filter date, source group, club/player, price min/max; sort chốt sớm/giá mới cập nhật.

### 5.5 Razz Facebook (`/market/razz`) và Spot Box (`/market/spot-box`)
- Razz ngoài FB: ảnh, tên, `spot_total`, `spot_filled` nếu có, `spot_price_vnd` nếu có, nguồn, link post, giờ cập nhật.
- Spot Box: box/set/product, `spots_total`, `spot_price_vnd`, điều kiện tham gia tóm tắt, nguồn/nhóm, link gốc.
- Trạng thái `unknown` khi source chưa xác minh, không tự đoán còn slot.
- `MarketListingCard` chung nhận `type: bid | razz | spot_box` và field hiển thị theo type.

### 5.6 Razz Thread nội bộ (`/razz`)
- Danh sách thread: tên, host nickname (tùy chọn), số spot, số giải, ngày tạo, trạng thái `draft/open/locked/drawing/completed/cancelled`.
- `Tạo Razz` CTA; giao diện nhấn mạnh tính minh bạch và hoạt động phi thương mại.
- Search title, filter status, pagination.

### 5.7 Tạo Razz Thread (`/razz/create`)
**Wizard 3 bước** (có progress):
1. **Thông tin chung:** tiêu đề (5–120 ký tự), mô tả, tên host hiển thị, ảnh bìa tùy chọn, `host_password` (tối thiểu 10 ký tự; nhập lại), điều khoản; loại cuộc chơi miễn phí/không giao dịch tiền trên nền tảng.
2. **Phần thưởng:** thêm 1–10 giải thưởng (tên, ảnh tùy chọn, mô tả, thứ tự); không yêu cầu trị giá tiền.
3. **Danh sách spot:** nhập dạng mỗi dòng `01 | Nickname` hoặc nhiều dòng nickname; import từ textarea/CSV; preview chuẩn hóa; từ chối số spot trùng và nickname rỗng; một người có thể có nhiều spot nếu host nhập (mỗi spot là một entry).
- `Lưu bản nháp`/`Tạo & mở`, validation client + server; xác nhận copy link dạng `https://fcmvn.com/razz/{slug}` sau tạo.
- Host credential **không bao giờ** xuất trong URL, log, analytics; form password không lưu localStorage.

### 5.8 Chi tiết Razz Thread (`/razz/[slug]`)
**Desktop:** main left 8 cột (prize + spot board + audit), panel right 4 cột (host tools + trạng thái). **Mobile:** prize → progress → spot board → history → host bottom action.
- Public: mã thread, URL Copy, list giải thưởng, spot board có số và nickname, màu trạng thái, số người/spot, lịch sử roll/draw đã hoàn tất, xác nhận `Không thu tiền trên FCMVN`.
- Host: `Nhập mật khẩu để mở quyền Host` (modal) → API cấp token host scope đúng thread trong bộ nhớ tab (không localStorage). Reload yêu cầu unlock lại nếu token mất.
- Host actions: thêm/xóa/sửa spot khi trạng thái cho phép, thêm/sửa giải, `Khóa danh sách`, `Mở lại` trước khi draw nếu chưa có kết quả, `Quăng xúc xắc` với **1 / 2 / 3 viên**.
- Dice UI: nút chọn số viên, mô phỏng animation, kết quả từng viên 1–6 nhận từ server, `total_spins = sum(dice_values)`; **server là nguồn sự thật**, animation không quyết định kết quả.
- `Quay Razz`: host xác nhận; backend sinh lịch sử lượt quay và người trúng giải **một lần**, không cho random lại cùng một draw; client chỉ dựng animation theo transcript server. Theo mặc định, người trúng giải không trùng nhau giữa các giải trong một phiên; slot trùng nickname vẫn là entry riêng.
- `Copy link`, `Sao chép biên bản`, `Xem bằng chứng ngẫu nhiên` (hash commitment + reveal sau draw), `Tải JSON biên bản` P1.
- UI hỗ trợ `loading`, `409 state conflict`, `423 locked`, `422 invalid entries`; khi hết hạn host token cho unlock lại.
- Không có Pay Now, Payment Gateway, Thu tiền, Chuyển khoản, Mua spot trong MVP.

### 5.9 Phản ánh cộng đồng (`/reports`)
- Label UI: **“Phản ánh cộng đồng”** (có thể giữ tagline “Bốc phốt” về marketing nhưng không khẳng định hành vi phạm pháp).
- List: thumbnail đã duyệt, tiêu đề trung tính, thời điểm đăng, trạng thái `Chưa xác minh / Đã xác minh nguồn / Có phản hồi / Đã cập nhật / Đã gỡ`, nguồn gốc và link gốc nếu được phép.
- Mục “Bảng vàng” đổi thành **“Vụ việc được quan tâm”**, xếp theo số lượt xem/tương tác hợp lệ; KHÔNG lập danh sách bêu danh cá nhân hoặc quy kết gian lận chưa kiểm chứng.
- Detail: timeline theo thời gian, bài biên tập, các chứng cứ redacted, phản hồi từ bên liên quan, lịch sử chỉnh sửa/cải chính, report-takedown action.
- Không hiển thị số điện thoại, địa chỉ nhà, ID, giấy tờ, tài khoản ngân hàng của cá nhân; placeholder `[Đã ẩn vì quyền riêng tư]`.
- Form `Yêu cầu chỉnh sửa/gỡ`: danh mục lý do, link, nội dung, email liên hệ (chỉ CMS xem), captcha; trạng thái ticket theo mã tham chiếu không rò PII.

### 5.10 Tìm kiếm toàn cục
- `GET /api/v1/search?q=&type=&page=` trả `cards`, `posts`, `market`, `reports` (chỉ published); debounce 300ms, limit 40 ký tự nếu chưa submit.
- Search page noindex; lưu query trong URL để back/forward hoạt động.

## 6. OpenAPI và gọi API an toàn
### 6.1 Contract định danh
- Base URL env `NUXT_PUBLIC_API_BASE=https://api.fcmvn.com/api/v1`; **không cứng domain** trong components.
- JSON response thành công: `{ "data": ..., "meta": { ... } }` (pagination nếu là list), lỗi `{ "error": { "code": "...", "message": "...", "details": {} }, "trace_id": "..." }`.
- `id` dạng **ULID string 26 ký tự**, public URL dùng slug; tiền VND là `integer >= 0` hoặc `null`, `null` = chưa có dữ liệu; không suy diễn 0.
- Ngày giờ wire ISO 8601 UTC (`2026-11-10T08:00:00Z`), hiển thị `Asia/Ho_Chi_Minh`, label `Dữ liệu cập nhật lúc ...`.
- `POST` idempotent actions (draw) yêu cầu `Idempotency-Key: <uuid>`; list cursor/page theo định nghĩa BE; HTTP 404,409,422,429 có UI riêng.
- Source external link validate scheme `https`/domain allowlist ở server; client luôn `noopener noreferrer`.

### 6.2 Các endpoint FE tiêu thụ (chi tiết trong BE)
```text
GET /home
GET /hot/cards; GET /hot/cards/{slug}
GET /hot/posts; GET /hot/posts/{slug}
GET /market/listings?type=bid|razz|spot_box; GET /market/listings/{slug}
GET /razz/threads; POST /razz/threads; GET /razz/threads/{slug}
POST /razz/threads/{id}/host/unlock
PUT /razz/threads/{id}/spots; PUT /razz/threads/{id}/prizes
POST /razz/threads/{id}/lock
POST /razz/threads/{id}/dice-rolls
POST /razz/threads/{id}/draws
GET /razz/threads/{id}/audit
GET /reports; GET /reports/{slug}; POST /reports/{id}/flags
POST /content-requests; GET /search
```
`/api/v1` là prefix nằm trong runtime config, không lặp trong từng request.

### 6.3 Tạo HTTP Client typed
```ts
// app/composables/usePublicApi.ts — pseudocode triển khai
export function usePublicApi() {
  const config = useRuntimeConfig();
  return $fetch.create({
    baseURL: config.public.apiBase,
    headers: { Accept: 'application/json' },
    onResponseError({ response }) { /* map error code; không log PII */ },
  });
}
```
- Dùng `useAsyncData` với stable key ở `setup` cho SSR; không gọi `$fetch` thẳng trong component SSR rồi hydrate làm phát sinh request kép.
- Không gửi cookie CMS vào public API; host token truyền qua composable trong-memory theo riêng thread; SSR render chỉ dữ liệu công khai.
- OpenAPI contract check: CI download/validate schema từ BE build artifact -> sinh types -> fail nếu code mismatch; có cơ chế fixture độc lập để CI không cần kết nối BE live.

## 7. SSR / Hybrid rendering / cache
```ts
// nuxt.config.ts — định hướng, điều chỉnh sau khi test behavior thực tế
export default defineNuxtConfig({
  ssr: true,
  routeRules: {
    '/about': { prerender: true },
    '/guidelines': { prerender: true },
    '/privacy': { prerender: true },
    '/terms': { prerender: true },
    '/': { swr: 60 },
    '/hot/**': { swr: 120 },
    '/reports/**': { swr: 90 },
    '/market/**': { swr: 15 },
    '/razz/**': { ssr: true }, // không cache shared nếu có trạng thái tương tác
  },
  runtimeConfig: { public: { apiBase: process.env.NUXT_PUBLIC_API_BASE } },
});
```
- **Không CDN cache** nội dung theo host token, form cá nhân, màn unlock hoặc response auth. RouteRules không thay thế header `Cache-Control` của API. Market có thể phải bỏ SWR nếu trạng thái BID nhạy thời gian; cho phép cấu hình riêng.
- Cache invalidation: backend gửi event publish/update, có thể sử dụng `cache tags`/purge webhook qua internal endpoint đã xác thực; MVP cho SWR TTL hết hạn.
- Meta tags/title/description server-rendered cho mỗi trang; canonical unique. Trang `draft`, `unpublished`, `report takedown` -> 404/410/noindex phù hợp.
- Dữ liệu người dùng không chứa trong payload cached SSR; kiểm tra cross-user leak.

## 8. Cấu trúc thư mục Nuxt 4 (feature-first)
```text
public-web/
├── app/
│   ├── app.vue
│   ├── assets/css/main.css
│   ├── layouts/{default,reader,razz}.vue
│   ├── pages/
│   │   ├── index.vue
│   │   ├── hot/{index,cards/index,cards/[slug],posts/index,posts/[slug]}.vue
│   │   ├── market/{bids,razz,spot-box,[slug]}.vue
│   │   ├── razz/{index,create,[slug]}.vue
│   │   ├── reports/{index,[slug]}.vue
│   │   └── {about,guidelines,privacy,terms,contact,search}.vue
│   ├── components/
│   │   ├── ui/                  # shadcn-vue / Reka wrappers
│   │   ├── layout/              # SiteHeader, BottomNav, SiteFooter
│   │   ├── hot/                 # TrendingCard, PostCard
│   │   ├── market/              # MarketListingCard, Countdown
│   │   ├── razz/                # Dice, SpotGrid, PrizeList, DrawTimeline
│   │   └── reports/             # CaseBadge, CaseTimeline, TakedownForm
│   ├── composables/            # usePublicApi, useRazzHost, useCountdown
│   ├── stores/                 # ui-only state
│   ├── middleware/
│   └── utils/{money,date,externalUrl}.ts
├── shared/{types,schemas}/      # generated OpenAPI types + Zod client forms
├── server/api/                 # only optional public SSR proxy, no business logic
├── tests/{unit,e2e,fixtures}/
├── nuxt.config.ts
├── package.json
├── Dockerfile
└── README.md
```
**Quy tắc import:** Pages → feature components/composables → shared; `shared` không import từ `pages`. Không để code business chạy ở `server/api` nếu nguồn sự thật là Laravel.

## 9. Trải nghiệm nội dung & dữ liệu
- `hot_score` do BE/CMS cung cấp: FE chỉ trình bày; badges không tự suy từ lượt view giả.
- `source_url`, `source_name`, `last_verified_at` luôn có chỗ hiển thị; `is_verified=false` = cảnh báo.
- Hình ảnh chưa có quyền lưu: dùng placeholder/link thay vì tự động sao chép từ Facebook.
- Error UI: `Nguồn tạm thời không cập nhật`, `Dữ liệu chưa xác minh`, `Liên kết gốc có thể yêu cầu đăng nhập Facebook`.
- User-submitted content được render dạng text an toàn hoặc HTML đã sanitize **ở backend**; client không dùng `v-html` với dữ liệu chưa kiểm duyệt.

## 10. SEO / performance / accessibility
- Web Vitals P75 mục tiêu: **LCP ≤2.5s, INP ≤200ms, CLS ≤0.1** trên mobile thực tế; là mục tiêu chất lượng, không cam kết mặc định.
- First viewport ảnh LCP ưu tiên preload, các ảnh dưới fold lazy-load, AVIF/WebP khi hợp lệ, CDN cache-control.
- JSON-LD `Article` cho bài đã duyệt, `BreadcrumbList` cho trang chi tiết; không đánh dấu nội dung bốc phốt là kết luận pháp lý.
- OpenGraph chính xác có ảnh fallback; `og:image` dùng asset công khai CDN.
- Sitemap chỉ index published/public, `robots.txt` chặn CMS và trang có query cá nhân; canonical không chứa tracking params.
- WCAG 2.2 AA: contrast, keyboard, screen reader, text-size, reduced motion; tránh carousel tự chạy không thể tạm dừng.

## 11. Bộ kiểm thử bắt buộc
1. Trang chủ SSR trả HTML có title/text và metadata trước hydration.
2. Filter BID/market đồng bộ URL, pagination không trộn `type`.
3. Countdown hết giờ chuyển `Hết hạn dự kiến` (không tự sửa `status` từ backend), xử lý time drift.
4. Razz Thread tạo với 3 giải + spot trùng nickname nhưng ID spot khác nhau; validation không cho trùng spot number.
5. Password sai/expired host token không xem/sửa dữ liệu private; unlock đúng chỉ quản lý đúng 1 thread.
6. Chọn 1/2/3 viên dice, giá trị mỗi viên 1–6; `total_spins` bằng tổng; animation có chế độ reduced-motion.
7. Double click Draw hoặc retry mạng chỉ phát sinh **1 kết quả** (test idempotency).
8. Mục phản ánh không chứa PII demo; link sửa/gỡ hoạt động; 404 khi bị gỡ.
9. E2E viewport 375, 768, 1280, 1920px; không horizontal overflow, bottom nav dùng được bằng keyboard.
10. Smoke test SEO sitemap, canonical, OG, external link safe; Lighthouse CI trên các trang chính.

## 12. Kế hoạch triển khai theo milestones
- **M0 — Foundation:** Nuxt 4 + TS + Tailwind + shell UI + tokens + OpenAPI generated types + mock fixtures + CI.
- **M1 — Content:** `/`, hot cards/posts, BID, Razz FB, Spot Box, filter/search/SEO; API thật.
- **M2 — Razz Thread:** wizard create, host password, spot/prize editor, dice animation, draw audit; E2E.
- **M3 — Reports & hardening:** case pages, moderation-aware presentation, takedown form, observability, accessibility/performance checks.

## 13. Definition of Done (được phép nghiệm thu)
- `pnpm install && pnpm lint && pnpm typecheck && pnpm test && pnpm build` thành công; Playwright pass ở môi trường mock và staging.
- Không có TypeScript `any` tùy tiện; các payload request/response khớp OpenAPI.
- Không còn text placeholder, dead-link hoặc UI fake metrics trong release.
- Mọi trang hỗ trợ loading/empty/error, responsive, OG/SEO khi công khai, alt/focus/keyboard.
- README gồm setup env, local run, Docker build, kiểm thử, dependency API và cách chuyển mock ↔ real.

## 14. Tài liệu chính thức tham khảo
- Nuxt releases: https://github.com/nuxt/nuxt/releases ; Nuxt docs: https://nuxt.com/docs
- Vite: https://vite.dev/ ; Reka UI: https://www.reka-ui.com/docs/overview/installation
- OpenAPI: https://spec.openapis.org/oas/latest.html
- Web Vitals: https://web.dev/articles/vitals
