# FCMVN.COM — SPEC Backend API (Laravel)

**Phiên bản:** 3.0 · **Ngày:** 2026-12-01 · **Vai trò:** nguồn chuẩn schema, trạng thái, quyền và OpenAPI cho FE/CMS. Đọc cùng `FCMVN_01_FE_NUXT_SPEC.md` và `FCMVN_03_CMS_VITE_SPEC.md`.

## 1. Phạm vi đơn giản để vận hành cộng đồng

Một Laravel API phục vụ Nuxt public web app và CMS. Nghiệp vụ có 5 nhóm: bài tin/sự kiện, đề xuất tin cộng đồng, rao thẻ/Razz, phản ánh có duyệt, tài khoản. Không triển khai catalog thẻ chuẩn, matching, inbox/push, lịch sự kiện riêng, điểm thưởng, bình luận, thanh toán hoặc công cụ quay số. Giá/spot trong Razz là thông tin người đăng cung cấp; nền tảng không nhận tiền/đặt chỗ.

Backend sở hữu OpenAPI 3.1; FE/CMS sinh types từ `openapi.json`. ULID string cho ID, slug ổn định cho public URL. UTC trong DB và response ISO 8601 `Z`; client hiển thị `Asia/Ho_Chi_Minh`. VND là BIGINT nullable; `null` khác `0`. Public API chỉ trả nội dung đã duyệt, không lộ nháp/chứng cứ riêng.

## 2. Kiến trúc

- Laravel bản ổn định được kiểm chứng khi tạo project; PostgreSQL, Redis cho queue/rate limit, S3-compatible cho ảnh. Docker Compose local, worker/scheduler riêng; không cần Octane, Horizon, realtime, search engine riêng ở MVP.
- Module theo nghiệp vụ `Identity`, `Editorial`, `Market`, `Cases`, `Taxonomy`, `Media`, `Admin`. Controller mỏng, Form Request validation, Policy phân quyền, Action/Service xử lý trạng thái, Resource định dạng response.
- PostgreSQL full-text/trigram cho tìm kiếm cơ bản; paginate server. Job ảnh tạo thumbnail, strip EXIF, kiểm MIME. Không crawl Facebook group; Facebook Login chỉ để xác thực. Tin dẫn nguồn bằng link công khai/nhập tay và chỉ dùng ảnh được phép.
- CMS và public FE dùng cookie session first-party (`HttpOnly`, `Secure` production, `SameSite=Lax`); CORS allowlist, CSRF/Origin cho write. Domain dự kiến `fcmvn.com`, `cms.fcmvn.com`, `api.fcmvn.com`. Không lưu access token trong localStorage.

## 3. Đăng nhập và quyền

Member dùng Laravel Socialite Google/Facebook:

1. `GET /api/v1/auth/{provider}/redirect?return_to=<relative-path>` tạo OAuth state; provider chỉ google/facebook.
2. `GET /api/v1/auth/{provider}/callback` xác minh state, định danh `(provider, provider_user_id)`, tạo phiên, redirect về đường dẫn nội bộ đã whitelist.
3. FE gọi `GET /api/v1/me`; hủy/lỗi về `/login?error=<safe-code>`. Không đưa provider token vào URL/log. Facebook không có email vẫn được tạo tài khoản; không tự gộp account chỉ vì email giống nhau.

CMS staff login email/password riêng qua `POST /api/v1/admin/auth/login` sau `/sanctum/csrf-cookie`; bắt buộc staff role, rate limit và audit. User thường không thể vào CMS dù gọi API trực tiếp. Role: `member`, `editor`, `moderator`, `admin`. Member chỉ quản lý bài của mình; editor biên tập/duyệt tin và listing; moderator xử lý case/report; admin quản lý nhân sự/cấu hình. Quyền cụ thể: `editorial.view/create/edit/publish`, `submissions.view/moderate`, `listings.view/moderate`, `cases.view/moderate/publish`, `reports.moderate`, `taxonomy.manage`, `media.manage`, `users.manage`, `settings.manage`, `audit.view`. Policy backend là quyết định cuối.

## 4. Data model tối thiểu

| Bảng | Trường/ràng buộc chính |
|---|---|
| `users`, `social_accounts` | User `display_name`, email nullable, password hash nullable cho staff, status active/suspended; social unique provider + provider_user_id. |
| `member_profiles` | Avatar, bio ngắn, địa điểm tùy chọn, kênh liên hệ mặc định **không tự công khai**. |
| `taxonomies` | `type` thuộc season, team, nationality, brand, set, player, card_type, tag; name, slug, active, sort_order; unique type + slug. Không cần bảng catalog card P0. |
| `articles` | `type` event/news/community, title, slug, summary, body, cover_media_id?, source_label?, source_url?, source_submission_id? unique nếu có, author_id, status, published_at?, updated_at. |
| `community_submissions` | owner_id, title, body, source_url?, media_ids tối đa 3, status pending/accepted/rejected, reason?, reviewed_by?, timestamps. Khi accepted, editor có thể tạo article liên kết; submission không public trực tiếp. |
| `listings` | `type` sale/trade/wanted/razz, owner_id, title, slug, description, card_text?, season_id?, team_id?, nationality_id?, brand_id?, set_id?, player_id?, card_type_id?, price_vnd?, condition?, location?, contact_method/value, status, public_revision_id?, published_at?, closed_at?. |
| `listing_revisions` | listing_id, version, snapshot toàn bộ field/ảnh/liên hệ/razz, review_status draft/pending_review/approved/rejected, submitted_at?, reviewed_by?, reason?; bản public trỏ revision đã duyệt. |
| `razz_details` | Gắn revision listing type=razz: spot_total?, spot_filled?, spot_price_vnd?, draw_time?, rules_text?, source_url?; số spot là lời khai người đăng. |
| `media_assets`, `media_attachments` | owner, key, MIME/size/width/height/alt, status pending/ready/rejected, visibility public/private, rights_status; attachment có sort_order. |
| `community_cases`, `case_evidence`, `case_responses` | Case title trung tính, summary/body/timeline, verification_label, status; evidence visibility admin_only/public_redacted; response được duyệt riêng. |
| `content_reports`, `content_requests` | Báo vi phạm; yêu cầu sửa/gỡ/phản hồi; người gửi, target, lý do, status, resolution. |
| `home_settings` | `lead_article_id?`, version, updated_by/at. **Không có page builder hoặc module order tùy ý**; FE giữ bố cục cố định. |
| `audit_logs` | Actor, entity, action, reason, before/after đã redact, request_id, timestamp; append-only. |

Index slug, `(type,status,published_at)`, owner/status, taxonomy và queue moderation. Listing có taxonomy trực tiếp, không cần chuẩn hóa một biến thể thẻ vào catalog. Nếu thiếu taxonomy, vẫn có `card_text` và mô tả; public filter chỉ match field đã chọn thật. Bài của member có liên hệ riêng từng bài, public chỉ khi revision đã duyệt.

## 5. Trạng thái và luật nghiệp vụ

- `articles`: `draft → in_review → published → archived/removed`; editor publish. Event chỉ là loại article, không có lịch/reminder riêng.
- `community_submissions`: `pending → accepted/rejected`; accepted không tự publish. CMS tạo article biên tập từ submission, giữ link nội bộ về nguồn và lý do chỉnh sửa.
- `listings.status`: `draft|published|closed|removed`; revision `draft|pending_review|approved|rejected`. Member gửi revision chờ duyệt; editor duyệt mới public. Sửa giá/ảnh/liên hệ tạo revision mới; bản public cũ giữ đến khi duyệt bản mới hoặc bị ẩn bởi moderator. Owner được đóng bài; bài removed không tự lên lại.
- Razz chỉ là listing có trường spot/rules/link; `spot_filled <= spot_total` khi cả hai có giá trị. Không tự tính “còn spot”, không tự chuyển trạng thái theo draw_time. Không có đặt cọc/giữ spot/thanh toán/quay số.
- Case gửi vào pending; moderator biên tập trung tính, che PII, kiểm nguồn, publish với nhãn `Chưa xác minh`, `Đã xác minh nguồn`, `Có phản hồi`, `Đã cập nhật`. Có phản hồi/yêu cầu sửa/gỡ; evidence admin_only không vào public Resource, cache hay media URL.
- Ảnh listing tối đa 10, JPG/PNG/WebP, giới hạn size cấu hình; MIME kiểm theo bytes, strip EXIF, thumbnail; chỉ attach ảnh ready/đúng owner/đủ quyền. Link ngoài chỉ HTTPS, chặn localhost/private IP/open redirect. Rich text sanitize theo allowlist.

Validation cố định ở OpenAPI: listing title 10–120 ký tự, description 30–5000, giá VND số nguyên không âm hoặc null, contact method thuộc phone/Zalo/Facebook/email/other và value đúng định dạng; taxonomy phải active/đúng type. Razz `spot_total` 1–10000 nếu có, `spot_filled` từ 0 đến total, rules_text 20–3000 ký tự. Tin cộng đồng gửi lên có title 10–120, body 30–5000, tối đa 3 ảnh. Case có title 10–160, body 50–10000; ảnh chứng cứ private cho đến khi moderator chủ động chọn bản đã che. `422 details` map theo field path để FE/CMS hiển thị cạnh input.

## 6. API contract v1

Base `/api/v1`. Success `{ "data": ..., "meta": ... }`; lỗi `{ "error": { "code": "...", "message": "...", "details": {} }, "request_id": "..." }`. List: `page=1`, `per_page=20` tối đa 50, `meta={page,per_page,total,last_page}`, sort whitelist. Validation 422 trả `details` theo field path bằng tiếng Việt; 409 cho version conflict; 429 có `Retry-After`.

### 6.1 Public read và trang chủ

| Method/path | Kết quả/query |
|---|---|
| `GET /home` | `lead` 1 article có cover/summary, `news` tối đa 3 article khác lead, `listings` tối đa 4 sale/trade/wanted, `razz` tối đa 2, `cases` tối đa 2. Thứ tự và số lượng **cố định**. |
| `GET /articles`, `GET /articles/{slug}` | `type` event/news/community, `q`, page/sort newest; chi tiết có source, cover, body, related tối đa 3. |
| `GET /listings`, `GET /listings/{slug}` | `type` sale/trade/wanted/razz, `q`, `season`, `team`, `nationality`, `brand`, `set`, `player`, `card_type`, `price_min/max`, `location`, sort newest/price_asc/price_desc. |
| `GET /cases`, `GET /cases/{slug}` | Chỉ case published, nhãn xác minh, nguồn và phản hồi đã duyệt. |
| `GET /taxonomies` | `type`, `q`; id/name/slug, active only để tạo bài. |
| `GET /search` | `q`, `scope` all/articles/listings/cases; kết quả phân loại và phân trang. |

`GET /home` không nhận cookie để cá nhân hóa. Chọn lead: `home_settings.lead_article_id` nếu còn published và đủ cover/summary; nếu không, article published mới nhất đủ điều kiện. `news` loại lead, ưu tiên mới nhất; mỗi module rỗng là mảng rỗng, FE tự ẩn. `listings` chỉ bài public mở; Razz tách riêng; cases không có bằng chứng private. Mọi item có `id,slug,title,cover?,published_at,updated_at,type`; listing thêm price/season/team, Razz thêm spot/giá và razz_updated_at, case thêm verification_label. Không trả số like/view/“hot score” nếu không có dữ liệu có thể kiểm chứng.

`related` của article là tối đa 3 bài published cùng type, mới nhất và không trùng chính bài; thiếu thì trả ít hơn hoặc mảng rỗng. Không gợi ý ngẫu nhiên khác chủ đề.

### 6.2 Member write

| Method/path | Chức năng |
|---|---|
| `GET /me`, `PATCH /me`, `POST /auth/logout` | Phiên/hồ sơ/đăng xuất. |
| `GET /me/listings`, `POST /me/listings`, `GET /me/listings/{id}`, `PATCH /me/listings/{id}` | Nháp và bài của mình; owner only. |
| `POST /me/listings/{id}/submit`, `POST /me/listings/{id}/close` | Gửi duyệt/đóng bài; submit idempotent. |
| `POST /media/presign`, `POST /media/{id}/finalize` | Upload ảnh trực tiếp object storage, finalize trước attach. |
| `POST /me/community-submissions`, `GET /me/community-submissions` | Gửi tin/link cộng đồng; xem trạng thái/lý do. |
| `POST /cases`, `GET /me/cases` | Gửi và theo dõi phản ánh riêng. |
| `POST /cases/{slug}/responses`, `POST /cases/{slug}/requests`, `POST /reports` | Phản hồi/yêu cầu sửa/gỡ/báo nội dung. |

`POST /reports` cho phép guest gửi với rate limit/chống spam; các endpoint `/me/*`, gửi case và phản hồi/yêu cầu cần member login. API không trả chi tiết xử lý report cho guest để tránh lộ người báo cáo.

### 6.3 CMS admin

Tất cả dưới `/api/v1/admin`, cần session staff + permission:

| Nhóm | Endpoints |
|---|---|
| Phiên | `POST /auth/login`, `GET /me`, `POST /logout`, `GET /dashboard`. |
| Tin | `GET /articles`, `POST /articles`, `GET /articles/{id}`, `PATCH /articles/{id}`, `POST /articles/{id}/submit`, `POST /articles/{id}/publish`, `POST /articles/{id}/reject`, `POST /articles/{id}/remove`. |
| Tin gửi | `GET /community-submissions`, `GET /community-submissions/{id}`, `POST /community-submissions/{id}/accept`, `POST /community-submissions/{id}/reject`. |
| Rao/Razz | `GET /listings`, `GET /listings/{id}`, `POST /listings/{id}/approve`, `POST /listings/{id}/reject`, `POST /listings/{id}/remove`. |
| Phản ánh | `GET /cases`, `GET /cases/{id}`, `PATCH /cases/{id}`, `POST /cases/{id}/publish`, `POST /cases/{id}/reject`, `POST /cases/{id}/remove`; evidence/response/request API theo quyền. |
| Danh mục/media | `GET/POST /taxonomies`, `PATCH /taxonomies/{id}`, `GET /media`, `POST /media/{id}/approve`, `POST /media/{id}/reject`. |
| Quản trị | `GET/PATCH /home-settings`, `GET /reports`, `POST /reports/{id}/resolve`, `GET/POST /users`, `PATCH /users/{id}`, `GET /audit-logs`. |

Admin mutation duyệt/gỡ cần `version` hoặc `If-Match`, reason bắt buộc khi reject/remove; 409 khi người khác đã xử lý. `home-settings` chỉ nhận ID bài lead; không nhận layout JSON/HTML. CMS review case có endpoint evidence private signed URL ngắn hạn; OpenAPI phải liệt kê đầy đủ route/permission/error trước khi FE/CMS build.

`GET /admin/home-settings` trả `lead_article_id`, `effective_lead_article_id?`, `fallback_reason?`, `version`; `PATCH` chỉ nhận `lead_article_id?` + `version`. Nhờ vậy CMS biết khi bài lead đã gỡ và có thể preview đúng Home hiện tại. Submission accepted chỉ liên kết tối đa một article qua unique `source_submission_id`.

Case admin API bổ sung: `GET /cases/{id}/evidence`, `GET /cases/{id}/responses`, `POST /cases/{id}/responses/{response_id}/approve`, `POST /cases/{id}/responses/{response_id}/reject`, `GET /cases/{id}/requests`, `POST /cases/{id}/requests/{request_id}/resolve`. Tất cả nằm dưới `/api/v1/admin` và cần `cases.moderate`; evidence chỉ trả signed URL ngắn hạn cho người có quyền. `POST /articles` nhận `source_submission_id?`; chỉ liên kết submission accepted, giữ nguyên dữ liệu gốc để audit.

## 7. Hiệu năng, quyền riêng tư, kiểm thử

- `/home` trả một payload nhẹ (ảnh thumbnail + field card, không body dài), cache public tối đa 60 giây và purge khi publish/remove. Listing/Razz/case list/detail `Cache-Control: no-store`; member/admin/private evidence `private, no-store`. Ảnh có width/height/thumbnail để FE tránh layout shift.
- Rate limit OAuth, search, upload, submit, report; CSRF/Origin/CORS; CSP; không log cookie, provider token, contact, evidence. Mọi action admin ghi audit. Jobs nhập ảnh/thumbnail độc lập request HTTP; `pending|ready|rejected` đúng, không giả upload xong.
- Test OAuth Google/Facebook, Facebook không email, state sai; owner A không sửa bài B; guest không vào CMS; listing sửa phải duyệt lại; null price khác 0; lọc mùa/đội/quốc tịch; home đúng số item/không lặp lead; submission accepted chưa tự public; private evidence không lộ; conflict hai moderator, idempotency double tap.

**Definition of Done:** migrations/seed tối thiểu, OpenAPI 3.1, feature tests, Docker local, README OAuth/cookie/storage, CI lint/static analysis/test pass. Không seed bài giả vào production.

**Tài liệu chính thức:** [Laravel Socialite](https://laravel.com/framework/docs/socialite), [Laravel Sanctum](https://laravel.com/framework/docs/sanctum).
