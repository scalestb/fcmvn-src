# FCMVN.COM — Đặc tả CMS Admin (Vue 3 + Vite)
**Phiên bản:** 1.0 · **Ngày:** 2026-11-10 · **Vai trò:** Đầu vào thực thi cho Codex Agent CMS

> **Mục tiêu:** Tạo một CMS độc lập tại `cms.fcmvn.com` cho ban quản trị FCMVN, quản lý Hot Cards, Hot Posts, BID, Razz Facebook, Spot Box, nguồn dữ liệu, nhập/crawl hợp lệ, media S3, Razz Thread nội bộ, bài phản ánh, giao diện trang chủ và quyền truy cập. **CMS không có backend riêng**: gọi **Laravel API `/api/v1/admin`**. Đọc `FCMVN_02_BE_LARAVEL_SPEC.md` để dùng chính xác endpoint/role/state; FE công khai xem `FCMVN_01_FE_NUXT_SPEC.md`.

## 0. Chỉ dẫn cho Codex
1. Khởi tạo **Vue 3 + Vite 8 + TypeScript strict** (hoặc Vite stable tương thích lockfile), Vue Router, Pinia UI state, **TanStack Vue Query** server state, Tailwind CSS 4, **shadcn-vue + Reka UI**.
2. Phải có màn CRUD **thực sự nối API** cho nội dung, nguồn, jobs và upload; không dừng ở mock static dashboard. Mocks dùng MSW/fixtures và tách qua env.
3. OpenAPI types sinh từ artifact của Laravel; tạo một `apiClient` thống nhất, không viết DTO song song hoặc tự đoán shape.
4. **Đăng nhập bằng Sanctum SPA cookie auth**, không lưu admin access token trong localStorage. CSRF + credentials + role guards bắt buộc.
5. Cấm tự động hóa lấy token/cookie Facebook từ F12 hoặc private Group scraping; UI chỉ điều khiển adapters nhập tay/CSV/partner/Meta API được cấp quyền.
6. `Bốc phốt` phải có moderation trước công khai, ẩn dữ liệu cá nhân, quyền phản hồi/sửa/gỡ. `Razz Thread` kết quả đã draw chỉ xem/điều tiết nội dung, không sửa kết quả.
7. Viết tiếng Việt cho UI, lỗi & thông báo; giờ hiển thị `Asia/Ho_Chi_Minh`; giá VND integer, không làm tròn số tiền.

## 1. Công nghệ và tổ chức runtime
| Thành phần | Công nghệ | Công dụng |
|---|---|---|
| Build | Vite 8 + Vue 3 + TypeScript strict | SPA CMS không cần SSR/SEO |
| Routing | Vue Router | Nested routes, auth guards, lazy-loaded chunks |
| UI | Tailwind CSS 4, CSS variables, shadcn-vue + Reka UI | Hệ component có thể chỉnh sửa, accessible, góc gọn |
| Icons | `lucide-vue-next` | Icon thống nhất toàn hệ thống |
| Server state | `@tanstack/vue-query` | Cache/query invalidation/mutation/retry |
| Client state | Pinia | Sidebar, theme, bulk selection, filter preferences |
| API | Axios instance + generated OpenAPI types | Cookie credentials, CSRF, error normalization |
| Forms | VeeValidate + Zod | Forms CRUD, validation, nested inputs |
| Tables | `@tanstack/vue-table` | Server-side pagination/sort/filter, selection |
| Rich text | Tiptap (Vue 3) | Editor hạn chế toolbar; BE sanitize bắt buộc |
| Image upload | Direct upload S3 presign + progress (Axios/XHR) | Backend giữ key/auth; không giữ access key S3 ở client |
| Charts | Apache ECharts + `vue-echarts` | Dashboard; lazy mount |
| Date | `date-fns` locale `vi` | ISO date UTC → giờ Việt Nam, lịch editor |
| Toast | `vue-sonner` hoặc UI Toast cùng design system | Async success/error |
| Testing | Vitest + Vue Test Utils + Playwright + MSW | Auth, CRUD, table, upload, workflow |
| Quality | ESLint + Prettier + `vue-tsc` | CI lint/type/build |

**Tránh:** hai state managers cho cùng server data; in-memory fixtures trá hình dữ liệu production; gọi API thẳng trong component; CORS wildcard với cookie auth; client-side check role như tuyến phòng thủ duy nhất.

## 2. Admin design system — “Command Center”
### 2.1 Visual direction
- CMS là công cụ thao tác nhanh, **light-theme mặc định** để đọc dữ liệu dày đặc, dark mode P1; đồng bộ brand FCMVN với public web.
- Token gợi ý: `--bg:#F5F7FA`, `--surface:#FFFFFF`, `--sidebar:#0E1A2B`, `--text:#19263B`, `--muted:#69798F`, `--border:#DCE3EC`, `--primary:#087C61`, `--warn:#D99017`, `--danger:#C74651`.
- Bố cục sắc nét, radius `4–6px`, đường kẻ mảnh, table row height 44–52px, density toggle Compact/Comfortable.
- Font ưu tiên `Be Vietnam Pro` với tabular numerals cho giá/spot; fallback hệ thống; người dùng có thể zoom 200% không vỡ layout.
- Màu trạng thái nhất quán: `draft` xám, `in_review` vàng, `published` xanh, `rejected/removed` đỏ, `needs_review` cam, `failed` đỏ.

### 2.2 Desktop layout
```text
┌─────────────────────────── CMS TOPBAR ─────────────────────────────┐
│ ☰  FCMVN Control Center    Search...   + Thêm mới    🔔   Profile │
├───────────────┬───────────────────────────────────────────────────┤
│ Sidebar       │  Breadcrumbs / Title / Primary action             │
│ Overview      │  KPI / Toolbar / Filters                          │
│ Nội dung nóng │  ┌─────────────────────────────────────────────┐  │
│ Chợ BID       │  │ DataTable / Kanban / Editor                  │  │
│ Razz & Spot   │  │ Pagination / Bulk actions                    │  │
│ Dữ liệu FB    │  └─────────────────────────────────────────────┘  │
│ Razz Thread   │                                                   │
│ Phản ánh      │                                                   │
│ Media         │                                                   │
│ Cài đặt       │                                                   │
└───────────────┴───────────────────────────────────────────────────┘
```
- Sidebar 248px, collapse 72px; nhóm menu theo domain; active row rõ ràng; topbar sticky, quick-create contextual.
- Page header chứa title, description, breadcrumb, CTA; Toolbar search/filter/export; data table scroll vùng table, không scroll cả page ngang.
- Form dài dùng tabs `Tổng quan | Nội dung | Media | SEO | Nguồn & Lịch sử`; sticky bottom action bar `Lưu nháp`, `Gửi duyệt`, `Xuất bản` tùy permission.
- Modal confirm destructive actions có lý do và context; toast có `trace_id` copy được khi lỗi.

### 2.3 Responsive CMS
| Width | Layout |
|---|---|
| `<640px` | Sidebar thành drawer; table chuyển sang card rows hoặc horizontal scroll vùng có `aria-label`; nút primary cố định cuối form |
| `640–1023px` | Sidebar đóng mặc định, forms 1 cột, filters drawer |
| `≥1024px` | Full sidebar; table; form 2 cột (main 8 + aside 4) |
| `≥1440px` | Giữ content max-width ~1600px; ưu tiên không trải quá dài |
- Touch targets ≥44px; supports keyboard, `aria-live` loading, focus trap modal, ESC close; hỗ trợ reduced motion.
- CMS có thể desktop-first về density nhưng **mọi thao tác phê duyệt/đình chỉ/tạo tin** phải làm được trên điện thoại.

## 3. Sitemap / Navigation
| Route | Màn | Permission |
|---|---|---|
| `/login` | Đăng nhập CMS | guest |
| `/` | Dashboard & KPI | `dashboard.view` |
| `/content/hot-cards` | List Hot Cards | `hot_card.view` |
| `/content/hot-cards/new`, `/content/hot-cards/:id/edit` | Form thẻ | `hot_card.create/edit` |
| `/content/hot-posts` + `/new` + `/:id/edit` | Bài viết hot | `hot_post.*` |
| `/market/bids` | BID listings | `market.view` |
| `/market/razz` | Razz trên FB | `market.view` |
| `/market/spot-box` | Spot Box | `market.view` |
| `/market/:id/edit` | Form listing theo `type` | `market.edit` |
| `/sources` + `/:id` | Group/Page/website/partner registry | `source.*` |
| `/ingestion/jobs` + `/:id` | Import/crawl jobs, trạng thái, timeline | `ingestion.view` |
| `/ingestion/new` | Form import/manual URL/CSV/feed | `ingestion.create` |
| `/ingestion/review` | Candidate queue, dedupe, approve/reject | `ingestion.review` |
| `/media` | S3 asset library | `media.view` |
| `/razz-threads` + `/:id` | Đọc/điều tiết Razz Thread public | `razz.moderate` |
| `/community-cases` + `/new` + `/:id/edit` | Bài phản ánh (Bốc phốt) | `case.view/edit` |
| `/community-cases/:id/review` | Kiểm duyệt/chứng cứ/đối hồi | `case.moderate` |
| `/content-requests` + `/:id` | Khiếu nại/yêu cầu gỡ/sửa | `request.moderate` |
| `/homepage` | Hero/section positions | `homepage.edit` |
| `/taxonomy` | Tags, player, team, set | `taxonomy.edit` |
| `/users`, `/roles` | Người dùng và phân quyền | `user.manage` |
| `/audit-logs` | Audit journal | `audit.view` |
| `/settings` | Cấu hình site, nguồn, flags | `setting.manage` |
| `/403`, `/404` | Lỗi quyền/routing | all |

**Sidebar ẩn các menu không đủ quyền**, nhưng **backend Policy** mới là nơi quyết định 403. Router guard chỉ phục vụ UX.

## 4. Mô tả chi tiết từng phân hệ

### 4.1 Dashboard tổng quan
- 6 KPI cards: Hot cards published, Hot posts published, BID đang hiệu lực, Razz FB/Spot Box hôm nay, cases chờ duyệt, ingestion jobs lỗi/đang chạy.
- Biểu đồ: số tin xuất bản/ngày 7/30 ngày; ingestion success/failure; nguồn tạo nhiều bài nhất (nếu có dữ liệu).
- `Inbox`: 10 candidate chờ duyệt, 10 case chờ review, 10 content requests, 5 job lỗi gần nhất.
- Quick actions: `+ Bài hot`, `+ BID`, `+ Nguồn`, `Nhập CSV`, `Xem hàng đợi`, mỗi CTA đúng quyền.
- Mọi metric lấy `GET /api/v1/admin/dashboard`; không tự tổng hợp từ pagination hiện tại; refresh 60 giây hoặc manual.

### 4.2 Quản lý Hot Cards
**List:** ảnh nhỏ, title, player, team, set, rarity, score, status, publish time, modified by; filters: status, team/player, brand/set, date; sort server-side.
**Form:** title/slug, player/team/set selectors (async), rarity/parallel, description (markdown/controlled rich text), cover + gallery S3, tags, featured_until, hot_score editor, SEO title/description, nguồn tham khảo.
**Workflow:** `draft → in_review → published`; schedule/unpublish, revisions/audit, duplicate slug validation, inline preview public URL chỉ khi publish.
**QA:** ảnh thiếu hiện placeholder, không crash; tự động save draft chỉ khi có kiểm soát version/unsaved-change warning.

### 4.3 Quản lý Hot Posts
**List:** title, category meme/news/card-pull/drama, source, cover, hot_score, status, published_at.
**Editor:** title, summary, body Tiptap (toolbar headings, bold, link, lists, quote, image từ Media Library), source URL, source group, canonical, publish controls.
- Nút `Kiểm tra link nguồn` chỉ validate HTTP metadata khi nguồn cho phép; không được fetch nhóm private bằng cookie F12.
- Cảnh báo nếu nội dung trích dẫn có quyền truy cập/bản quyền chưa rõ; preview render sanitized output như public FE.
- Status + lịch sử chỉnh sửa (at minimum audit; version history P1), table bulk-select publish **chỉ role editor/admin**.

### 4.4 Quản lý Chợ: BID / Razz FB / Spot Box
Màn danh sách có **3 tab độc lập** và một form động (`MarketListingEditor`) với `type` không đổi sau tạo nếu đã published.

**BID form:**
- `title`, `cover_media`, `source_id` (Group), `source_url`, `current_price_vnd?`, `start_at?`, `end_at?`, `last_verified_at?`, `status`, tags/player/team.
- Giá nhập ở VND, tự format tiền nhưng submit integer; `NULL` = chưa có giá. Nếu cập nhật giá, ghi `market_price_history` theo API.
- Trạng thái nguồn đáng ngờ/stale; UI cảnh báo nếu giá chưa cập nhật > ngưỡng cấu hình (ví dụ 2 giờ, **không tự sửa giá**).

**Razz FB form:**
- `title`, `cover`, `source_id`, `source_url`, `spot_total?`, `spot_filled?`, `spot_price_vnd?`, `end_at?`, `last_verified_at?`, `status`.
- Progress spot `filled/total` chỉ khi có số liệu; validate `filled <= total`.

**Spot Box form:**
- `title`, `product_name`, `cover`, `source_id`, `source_url`, `spot_total?`, `spot_price_vnd?`, `description/terms`, `end_at?`, `status`.
- Không cho add payment link/thu hộ bên trong FCMVN MVP; button ra link nguồn kèm cảnh báo giao dịch ngoài site.

**List UX:** bulk edit status chỉ với quyền, row-click detail, row actions dropdown (Edit, Duplicate, Verify, Unpublish, View Source), price history modal, expired/source unavailable warnings.

### 4.5 Source Registry — Group FB / Page / Website / Partner
**Mục đích:** Quản lý nơi tham chiếu bài đăng; **không có nghĩa tự động có quyền đọc Group Facebook**.
- Columns: source name, platform, URL, `access_mode`, `rights_status`, status, last_success, last_error, jobs count.
- Form: name, canonical URL, platform, external ID optional, access mode `manual|csv|authorized_api|partner_feed|authorized_web`, rights notes/document reference, operator, active/paused.
- Tab `Quyền truy cập`: phê duyệt nguồn, ngày xét duyệt, người xét duyệt; chỉ admin được bật adapter automation khi có giấy phép/permission hợp lệ.
- Action `Tạo tin từ link` để operator điền metadata theo link; không cố đăng nhập FB hay copy cookie.
- Action `Tạm dừng nguồn`, `Xem các tin đã tạo`, `Xem lỗi 30 ngày`.
- Secret credentials (nếu Meta OAuth approved): **không bao giờ hiển thị plaintext** trong CMS; UI chỉ trạng thái đã cấu hình, nút rotate/revoke qua secured backend.

### 4.6 Ingestion Center (quản lý import/crawl hợp lệ)
**Tabs:** `Jobs`, `Đang cần kiểm duyệt`, `Lỗi`, `Lịch sử nhập`.
- Job list: id, source, method, type, status, tiến độ, total/success/error, started/finished, retry count, operator; filter status, source, date; detail show timeline và lỗi đã redact.
- Tạo job wizard:
  1. Chọn nguồn và phương thức (manual link / CSV / partner feed / Meta API approved).
  2. Nhập URLs hoặc upload CSV, map columns `type,title,source_url,source_name,current_price_vnd,spot_price_vnd,spot_total,spot_filled,end_at,cover_media_id`.
  3. Validate preview: số hợp lệ, URL HTTPS, trùng link, thiếu nguồn, tác quyền; hiển thị từng row error.
  4. Submit -> job `queued`, theo dõi status bằng polling 3–5s cho đến terminal; không giả hiển thị progress 100% khi chưa có.
- Review queue: 2-pane split view (left candidate list, right details), so sánh bản hiện có, diff fields, nguồn/timestamp, quyền sử dụng media. Actions `Approve & Create Draft`, `Merge into Existing Draft`, `Reject with reason`.
- Bảo vệ khi lỗi/không có quyền: `access_denied` phải hiện rõ và nút hướng dẫn nhập tay; **không** có giao diện “bypass block”, rotate proxies hoặc nhập Facebook session cookie.
- Ràng buộc upload CSV chống formula injection, size cap, Unicode; retry chỉ với state hỗ trợ và permission `ingestion.retry`.

### 4.7 Media Library / S3 Uploader
**List:** ảnh dạng grid (có toggle table), filter owner/type/source/status, search filename/tag, date; detail preview, dimensions, size, MIME, rights, used-by references.
**Upload interaction:**
1. User chọn file ảnh JPEG/PNG/WebP (MVP ≤10MB), PDF chứng cứ (≤15MB, private).
2. FE validate size/extension → `POST /api/v1/admin/media/presign`.
3. Backend trả `media_id`, `upload_url`, headers, expiry; FE **PUT direct** tới S3/MinIO (do BE ký), progress %, retry upload theo presign mới nếu hết hạn.
4. `POST /api/v1/admin/media/{id}/finalize`; polling status pending→processing→ready/failed.
5. Gắn `media_id` vào hot cards/posts/listings/cases; hiển thị thumbnail từ `public_url` hoặc private signed URL.
- **Không** gửi AWS keys vào browser, không tự build S3 path từ filename, không lưu presigned URL lâu dài.
- CORS bucket cần allow `https://cms.fcmvn.com`, PUT/GET/HEAD headers theo signed request; dev cần presign hostname truy cập được từ browser (tránh `SignatureDoesNotMatch`).
- Media case evidence mặc định private, phải redaction trước khi công khai; hình upload tự strip EXIF ở worker.

### 4.8 Razz Thread — điều tiết cộng đồng
- List: thread title, creator nickname, status, spot count, prize count, rounds drawn, created_at, reports count.
- Detail **read-only draw transcript**: prizes, spot list công khai, dice history, winner, algorithm version/hash, state, time.
- Moderator actions: `Ẩn thread`, `Khôi phục` (nếu hợp lệ), `Khóa vì vi phạm`, `Ghi chú xử lý`; không có edit winner/random seed/spot sau khi khóa & draw.
- Không hiển thị host password/hash; không có nút lấy token host của người khác.

### 4.9 Phản ánh cộng đồng / Bốc phốt — moderation first
**Case list:** title, source, `verification_label`, `moderation_status`, assigned moderator, received_at, published_at; filters Status / Evidence / Response / Privacy flag.
**Edit:** title trung tính, summary, body Tiptap, link nguồn, media, timeline events, SEO, tags; cảnh báo không dùng lời khẳng định khi chưa chứng minh.
**Review workspace (quan trọng):**
- Cột trái: nguyên văn/ghi chú operator **chỉ CMS**, checklist nguồn và bằng chứng, private media, duplicate cases.
- Cột giữa: bản biên tập trước xuất bản, cụm PII được đánh dấu, ảnh đã che, danh sách nội dung cần xác minh.
- Cột phải: lịch sử moderation, reviewer checklist, phản hồi bên liên quan, `Approve / Request Changes / Reject / Remove`, ghi reason bắt buộc.
- `case_evidence` có 2 visibility: `admin_only` / `public_redacted`; tuyệt đối không dùng private asset URL trong frontend public.
- `content_requests`: yêu cầu gỡ, quyền phản hồi, yêu cầu sửa thông tin; SLA nội bộ gợi ý hiển thị hàng đợi theo deadline cấu hình, ưu tiên privacy report; thao tác giải quyết có audit.
- Label public phải theo trạng thái chứng cứ: `Chưa xác minh`, `Đã xác minh nguồn`, `Có phản hồi`, `Đã cập nhật`. “Bảng vàng” trong CMS là quản lý **các vụ việc được quan tâm**, không bảng xếp hạng người bị cáo buộc.
- Không tự động publish case nhập từ Facebook chỉ vì source có nhiều tương tác.

### 4.10 Homepage Builder
- Drag-and-drop **thứ tự section** (home_sections) và select placements; không làm page builder tùy ý ở MVP.
- Sections: Hero, HotCards, HotPosts, BidEndingSoon, CommunityMarket, NewReports, RazzCTA.
- Bật/tắt, tên hiển thị, số item, sort strategy, manual pin, start/end schedule; live preview panel giống homepage desktop/mobile.
- `Save draft` / `Publish homepage config`, audit. Không để CMS nhập arbitrary HTML/JS trực tiếp vào trang công khai.

### 4.11 Taxonomy, User & Settings
- Taxonomy: tags, teams, players, card sets; autocomplete/select async; unique slug; cấm xóa tag đang tham chiếu nếu chưa xử lý.
- Users: invite/create, role assignment, lock, last login; profile password change; `super_admin` role safeguard không cho self-demote người cuối.
- Settings: logo & social links, SEO defaults, homepage text, stale price warning threshold, upload size, feature flags, permitted source adapters; **không hiển thị keys/secrets**.
- Audit logs filter actor/action/entity/date; CSV export only authorized, redacted fields, rate limit export.

## 5. Phân quyền (permissions — BE có quyền cuối cùng)
| Feature | super_admin | admin | editor | moderator | data_operator | viewer |
|---|---:|---:|---:|---:|---:|---:|
| Dashboard | ✔ | ✔ | ✔ | ✔ | ✔ | ✔ |
| Hot cards/posts CRUD | ✔ | ✔ | ✔ | Xem | Nhập nháp | Xem |
| Publish hot/market | ✔ | ✔ | ✔ | — | — | — |
| Source + ingestion job | ✔ | ✔ | Xem | Xem | ✔ | Xem |
| Approve imported candidates | ✔ | ✔ | ✔ | Xem | ✔ (chỉ tạo nháp) | — |
| Cases review/publish | ✔ | ✔ | — | ✔ | Nhập nháp | Xem không PII |
| Private evidence + takedown | ✔ | ✔ | — | ✔ | — | — |
| Razz thread moderate | ✔ | ✔ | — | ✔ | — | Xem |
| User, permission, settings | ✔ | ✔ (giới hạn quyền) | — | — | — | — |
| Audit logs | ✔ | ✔ | — | Xem phần liên quan | — | — |

- Tên permission ở UI map sang BE `*.view/create/edit/publish/moderate` rõ ràng, ví dụ `market.publish`; BE seed quyền từ policy và có test.
- CMS đọc `GET /admin/me` trả `permissions[]` và `roles[]`; `useCan(permission)` chỉ để ẩn nút/route, không là bảo vệ chính.

## 6. API client, auth, error handling
### 6.1 Environment
```env
VITE_API_BASE_URL=https://api.fcmvn.com/api/v1
VITE_API_ORIGIN=https://api.fcmvn.com
VITE_PUBLIC_WEB_URL=https://fcmvn.com
VITE_USE_MOCKS=false
```
- Đặt API origin riêng để gọi `/sanctum/csrf-cookie` (không nằm dưới `/api/v1`).
- CMS và API đều cùng registrable domain `fcmvn.com` trong production; local nên dùng dev subdomains hoặc Vite reverse-proxy có cookie strategy rõ.

### 6.2 Axios client
```ts
import axios from 'axios';

export const api = axios.create({
  baseURL: import.meta.env.VITE_API_BASE_URL,
  withCredentials: true,
  withXSRFToken: true,
  headers: { Accept: 'application/json' },
});

// Login trước hết gọi GET `${VITE_API_ORIGIN}/sanctum/csrf-cookie` với credentials.
// Interceptor: 401 -> reset me & redirect login;
// 419 -> refresh CSRF cookie + retry tối đa một lần cho safe/idempotent request;
// 403 -> permissions toast; 422 -> map field errors;
// 429 -> show rate limit; 500 -> generic error + trace_id.
```
- **Không** tự động retry non-idempotent POST nếu không có Idempotency-Key; không retry upload finalize bừa bãi.
- Vue Query staleTime gợi ý: dashboard 30–60s; list 15–30s; taxonomy 5 phút; mutation invalidate keys chính xác; pagination cache `placeholderData`.
- Query keys dạng `['admin','market',type,filters]`, `['admin','cases',id]` tránh collisions; AbortController với navigation.

### 6.3 Generated OpenAPI types
- OpenAPI artifact nằm ở BE CI `openapi.json` (OpenAPI 3.1). Generate bằng `openapi-typescript` hoặc Orval; chọn một thống nhất và commit script `pnpm api:generate`.
- Tạo typed DTO wrappers `getMarketListings(params)`, `createHotPost(input)`, `presignMedia(input)` ở module services, không `axios.get<any>` tràn lan.
- Contract tests kiểm `ApiError`, `PaginationMeta`, `MarketListing`, `MediaAsset`, `RazzThread`, `CommunityCase` và quyền fields.

## 7. Cấu trúc code (feature-first)
```text
cms/
├── src/
│   ├── main.ts
│   ├── App.vue
│   ├── router/{index,guards,routes}.ts
│   ├── app/{layouts,providers,styles}/
│   ├── modules/
│   │   ├── dashboard/{pages,components,queries}/
│   │   ├── auth/{pages,services,stores}/
│   │   ├── hot-cards/{pages,components,schemas,api}/
│   │   ├── hot-posts/{pages,components,schemas,api}/
│   │   ├── market/{pages,components,schemas,api}/
│   │   ├── sources/{pages,components,schemas,api}/
│   │   ├── ingestion/{pages,components,schemas,api}/
│   │   ├── media/{pages,components,composables,api}/
│   │   ├── razz-threads/{pages,components,api}/
│   │   ├── community-cases/{pages,components,schemas,api}/
│   │   ├── content-requests/{pages,components,api}/
│   │   ├── homepage/{pages,components,api}/
│   │   ├── taxonomy/{pages,api}/
│   │   ├── users/{pages,api}/
│   │   └── settings/{pages,api}/
│   ├── shared/
│   │   ├── api/{client,errors,generated}/
│   │   ├── components/{ui,DataTable,StatusBadge,MediaPicker,ConfirmDialog}/
│   │   ├── composables/{useCan,useDebounce,useUnsavedChanges}/
│   │   ├── utils/{date,money,slug,files}.ts
│   │   ├── stores/{ui,session}.ts
│   │   └── types/
│   └── assets/styles.css
├── tests/{unit,integration,e2e,fixtures}/
├── public/
├── Dockerfile
├── vite.config.ts
├── package.json
└── README.md
```
- UI shared components không chứa logic feature; feature services gọi typed client. Không import feature module sang feature khác tùy tiện; shared utility không phụ thuộc nghiệp vụ.

## 8. UX chi tiết của component tái sử dụng
### `AppDataTable<T>`
- Server pagination/sort, search debounce 300ms; URL query chứa `page,per_page,sort,filters` giúp share/reload.
- Columns toggle, sticky table header, skeleton, empty illustrated state, bulk-action bar, row action menu.
- Có export CSV server-side theo filter (authorization) nếu cần; tránh export toàn bộ dữ liệu riêng tư ở browser.

### `RichTextEditor`
- Tiptap minimal toolbar, paste plain/sanitized content, undo/redo; block embed scripts/iframe; preview đã sanitize từ backend.
- Word count, SEO preview, unsaved changes warning, image chọn từ Media Library.

### `MediaPicker`
- Drag-drop/select file, preview/replace, progress, upload fail retry, attach by `media_id`; chỉ nhận assets đủ `rights_status` cho public.
- Private evidence phân loại riêng, không thể chọn làm hero/public thumbnail khi chưa qua redaction.

### `SourceSelector`
- Autocomplete tên group/page; hiển thị badge platform, rights_status, active/paused, external URL; không cho publish tin liên kết nguồn bị revoked.

### `ModerationTimeline`
- Timeline ai duyệt, lúc nào, thay đổi gì, lý do, sửa/gỡ; immutable audit; link `trace_id` cho lỗi hỗ trợ.

### `DateTimePicker`
- Date/time user chọn Asia/Ho_Chi_Minh nhưng request ISO UTC; warning nếu end time < start time; định dạng không mơ hồ.

### `CurrencyInput`
- Nhập số tiền nguyên VND với ngăn cách nghìn, giữ `null` nếu trống; không chuyển `1.200.000` thành `1.2` hoặc `0`.

## 9. Workflow quan trọng & error states
### 9.1 Đăng nhập
```text
GET /sanctum/csrf-cookie
  -> POST /api/v1/admin/auth/login
  -> GET /api/v1/admin/me
  -> persist minimal session UI state (not access token)
  -> route by permissions
```
- 401 logout redirect; 419 thử làm mới CSRF tối đa một lần; 403 trang không quyền; session expire giữ form draft client tạm thời nếu không có dữ liệu nhạy cảm.

### 9.2 Tạo BID
```text
Open /market/bids -> New
  -> Enter metadata/price/source
  -> Upload image (presign -> PUT -> finalize)
  -> Save draft
  -> Submit review
  -> Editor Publish
  -> Public FE available via /market/listings?type=bid
```
- Không yêu cầu source FB token. Nếu link đã trùng, backend trả 409 và CMS hiển thị tin đã có + nút open existing.

### 9.3 Import CSV & publish
```text
Upload CSV -> preview rows + column mapping
  -> validate -> Create ingestion job (202)
  -> jobs table status queued/running
  -> candidate review queue
  -> approve candidate to draft
  -> editor verifies provenance + prices
  -> publish -> public listing
```
- Error types `INVALID_CSV`, `DUPLICATE`, `SOURCE_NOT_APPROVED`, `ACCESS_DENIED`, `RATE_LIMITED`; UI hiển thị cách sửa, không tạo job retry vô hạn.

### 9.4 Phản ánh
```text
New Case draft -> editor adds factual timeline/source/evidence
  -> moderator verifies/redacts
  -> approve and publish
  -> user raises correction/takedown
  -> moderator responds, edits/unpublishes with audit
```
- Case công khai không có bằng chứng PII raw. Frontend phải phản ánh `verification_label` chuẩn, không tự dịch trạng thái sang khẳng định có tội.

## 10. Test plan của CMS
1. Login cookie Sanctum CSRF/permissions; không có access token trong localStorage/JS logs.
2. User `viewer` không thấy action Publish; gọi API trực tiếp vẫn 403.
3. Table filter + search + pagination không mất khi refresh/back; URL query roundtrip.
4. Currency input null/0/1250000, date picker GMT+7 ↔ UTC roundtrip.
5. Tạo Hot Card + upload Media + publish → public API hiển thị đúng fields.
6. BID edit current price tạo history, stale marker và source URL chính xác.
7. CSV import có duplicate/error row → review queue; approve chỉ tạo draft, không tự publish.
8. S3 presign upload PUT `Content-Type` đúng, finalize, progress, xử lý lỗi SignatureDoesNotMatch/expired URL dễ hiểu.
9. Public evidence vs private evidence không nhầm lẫn; quyền moderation + takedown hoạt động.
10. Razz Thread CMS không có khả năng sửa winner/dice; audit displayed correctly.
11. Responsive 375/768/1280px, keyboard navigation, focus trapping, no uncaught console error.
12. Contract mock server MSW đảm bảo envelope/error codes khớp BE OpenAPI.

## 11. Delivery & milestones
- **M0 Foundation:** Vite/Vue/TS + routing/auth/guards + layouts/design system + typed OpenAPI + MSW + CI.
- **M1 Content CMS:** dashboard, hot cards/posts, taxonomy, market BID/Razz/Spot Box, S3 uploader.
- **M2 Sources & Ingestion:** registry, manual/CSV wizard, jobs, review queue, retry/cancel, source provenance.
- **M3 Community:** case moderation, response/takedown, Razz Thread moderation/audit, homepage builder.
- **M4 Hardening:** users/roles, audit/settings, responsive, keyboard accessibility, test suites, performance, Docker deployment.

### Definition of Done
- `pnpm install && pnpm lint && pnpm typecheck && pnpm test && pnpm build` pass; Playwright E2E pass mock & staging.
- CMS có 100% trang chính nói trên, data loading/empty/error, CRUD API thật hoặc mock có cờ rõ ràng; zero broken routes.
- App tương thích API schema generated từ BE; các cột status và quyền đúng policy; private case data không vào request không có quyền.
- Container build ra static assets và serve bằng Nginx/Caddy; cấu hình CSP/HTTPS/cache asset, không cache `index.html` quá dài.
- README: env, start, generation OpenAPI types, auth/CORS/cookie troubleshooting, S3 flow, tests, deploy.

## 12. Tham khảo chính thức
- Vite: https://vite.dev/guide/ ; Vue 3: https://vuejs.org/guide/introduction.html
- TanStack Query Vue: https://tanstack.com/query/latest/docs/framework/vue/overview
- TanStack Table Vue: https://tanstack.com/table/latest/docs/framework/vue/vue-table
- shadcn-vue: https://shadcn-vue.com/docs ; Reka UI: https://www.reka-ui.com/docs/overview/installation
- Laravel Sanctum: https://laravel.com/framework/docs/13.x/sanctum
- Laravel S3 uploads: https://laravel.com/framework/docs/13.x/filesystem
