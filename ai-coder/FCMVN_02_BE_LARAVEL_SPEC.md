# FCMVN.COM — Đặc tả Backend API, CMS Core & Data Ingestion (Laravel)
**Phiên bản:** 1.0 · **Ngày:** 2026-11-10 · **Vai trò:** Đầu vào triển khai cho Codex Agent BE

> **Trách nhiệm:** Một backend Laravel duy nhất phục vụ Public Web Nuxt và CMS Vue/Vite, quản lý nội dung, bảng tin BID/Razz/Spot Box, Razz Thread, chuyên mục phản ánh, nguồn Facebook/link ngoài, job ingest, media S3 và OpenAPI. **Không yêu cầu kết nối tự động không được phép vào Facebook Groups**; bộ xử lý collector thiết kế mở rộng, mặc định ưu tiên nhập tay/CSV/nguồn được cấp quyền. Cùng đọc `FCMVN_01_FE_NUXT_SPEC.md` và `FCMVN_03_CMS_VITE_SPEC.md` trước khi code.

## 0. Mệnh lệnh triển khai cho Codex
1. Tạo project **Laravel 13.x + PHP >=8.3** (chọn bản PHP stable được Laravel 13 và FrankenPHP hỗ trợ), **Octane + FrankenPHP**, **PostgreSQL 17+**, **Redis**, **Laravel Horizon**, **Sanctum**, **S3-compatible storage**.
2. Backend là **source of truth**: schema DB, trạng thái, quyền, tiền tệ, timestamp, ngẫu nhiên Razz và **OpenAPI 3.1**.
3. Tách module theo nghiệp vụ, **Modular Monolith**; không viết tất cả logic trong Controller hoặc Eloquent Model.
4. Bảo đảm chạy qua Docker Compose, migration/seed/feature tests đầy đủ; API công khai và API CMS được tách quyền chặt chẽ.
5. Không xây tính năng thu thập token/cookie Facebook từ F12, không gọi GraphQL/private endpoints hoặc giả mạo phiên để vượt giới hạn truy cập; không tự động lấy nội dung group riêng tư. Meta Groups API đã dừng từ 2024; chỉ dùng tích hợp được cấp phép hoặc nguồn nhập hợp pháp, cần bật theo từng source.
6. “Razz Thread” MVP dùng cho **bốc thăm phi thương mại, không thu tiền/cược**; trường giá ở listings chỉ là thông tin ghi nhận từ bài đăng bên ngoài. Feature có giao dịch thật phải bật sau khi kiểm tra pháp lý phù hợp.
7. “Bốc phốt” phải trải qua kiểm duyệt, giảm thiểu PII, cho phép phản hồi/chỉnh sửa/gỡ; không xuất bản thông tin tố cáo chưa xác minh như sự thật đã kết luận.

## 1. Tổng quan kiến trúc
```text
                           Internet
                     ┌────────┴────────┐
                     ▼                 ▼
                Nuxt Public        Vue/Vite CMS
                     │                 │
                     └────────┬────────┘
                              ▼
                    HTTPS / Nginx Proxy
                              │
                              ▼
                 Laravel 13 Octane FrankenPHP
                  /api/v1     /api/v1/admin
                       │          │
       ┌───────────────┼──────────┼───────────────┐
       ▼               ▼          ▼               ▼
   PostgreSQL        Redis      S3/MinIO      OpenAPI Docs
       ▲               │
       │               ▼
       │       Horizon Queue / Scheduler
       │               │
       └───────────────┤
                       ▼
           Ingestion adapters (permitted)
       Manual URL / CSV / Partner Feed / Meta API*
       *Chỉ endpoint và quyền đang được hỗ trợ
```
- API public stateless cho đọc; các request write tương tác Razz dùng host-scoped opaque token ngắn hạn.
- CMS xác thực bằng Sanctum **cookie session** trên cùng registrable domain, CSRF, RBAC. Không cung cấp quyền admin qua API token công khai.
- Workers/Horizon/Scheduler chạy **container riêng**, dùng cùng image code nhưng command khác, không chạy collector trong Octane HTTP request.
- Cấu hình infra ưu tiên Docker Compose cho VPS, tách DB/Redis/S3 private network, không public port dữ liệu.

## 2. Stack và packages
| Thành phần | Lựa chọn | Lưu ý |
|---|---|---|
| Framework | Laravel 13.x | Pin composer.lock; middleware bootstrap theo Laravel hiện hành |
| PHP runtime | PHP 8.3/8.4/8.5, chọn bản tương thích package/FrankenPHP | Không hardcode binary không khớp PHP extension |
| Web | `laravel/octane` + **FrankenPHP** | Long-lived worker: không giữ request/user state trong singleton |
| DB | PostgreSQL 17+ | JSONB, GIN/trigram index khi cần; transaction locking cho Draw |
| DB layer | Eloquent + query builder | Resource, Request, Policy; không N+1 |
| Redis | Redis 7+ | cache, rate limiting, queue, lock, Horizon; prefix namespace |
| Queue | `laravel/horizon` | Queues `critical`, `default`, `ingest`, `media`, `notify` |
| Auth | `laravel/sanctum` | CMS cookie SPA auth; public host token opaque tùy thread |
| Permissions | `spatie/laravel-permission` | RBAC CMS + Policy (deny by default) |
| OpenAPI | `dedoc/scramble` | Xuất schema `docs/api.json`, bảo vệ docs production |
| Object storage | `league/flysystem-aws-s3-v3` | MinIO local, S3/R2 prod; temporary upload URL |
| Media | GD/Imagick (cấu hình), image processing job | Metadata/thumbnail, scan type; không phụ thuộc vào hotlink FB |
| Validation | Laravel Form Request | Validate URL, source, status, idempotency |
| Tests | Pest/PHPUnit + Laravel HTTP tests | DB test riêng, Redis test có service |
| Static analysis | Larastan/PHPStan + Laravel Pint | CI |
| Audit | Custom append-only `audit_logs` (có thể dùng activitylog hỗ trợ) | Lưu actor, action, before/after redacted, trace ID |
| Observability | structured JSON log + Sentry/OpenTelemetry tùy hệ | Không log host password, cookie, token hoặc PII |

## 3. Domain Model & business rules
### 3.1 Phân ranh module
| Module | Trách nhiệm |
|---|---|
| `Identity` | CMS users, sessions, RBAC, host thread access |
| `Taxonomy` | Tags, players, clubs, manufacturers, sets, categories |
| `Content` | Hot cards, hot posts, homepage slots, editorial content |
| `Sources` | Nguồn group/page/website, quyền truy cập, provenance |
| `Market` | Listing `bid|razz|spot_box`, status, giá snapshot, source links |
| `Razz` | Threads, spots, prizes, dice rolls, draws, audit receipts |
| `Cases` | Phản ánh, chứng cứ, phản hồi, moderation, takedown |
| `Ingestion` | Jobs, imports, adapter, normalization, dedup, review |
| `Media` | S3 presign/finalize, thumbnails, ownership, cleanup |
| `Admin` | CMS endpoints, review queues, config, dashboard |
| `Search` | Search published data, tags, ranking |

### 3.2 Những quyết định bắt buộc thống nhất
- IDs: **ULID string 26**; slug URL public unique (case-insensitive) và ổn định; dùng `HasUlids` hoặc implementation tương đương.
- Timestamps: DB `timestamptz`/UTC, serialize ISO 8601 `Z`; FE/CMS tự hiển thị giờ VN.
- Giá: `*_vnd BIGINT NULL`, không float; `NULL` là “Chưa cập nhật”, 0 là giá 0 thực sự.
- Soft delete cho nội dung, đồng thời lịch sử audit bất biến, media retention policy.
- Trạng thái publish: `draft|in_review|scheduled|published|rejected|archived|removed`; `published_at` chỉ có khi public.
- Tất cả public SELECT có scope `published` và `visibility=public`; không để route `show` lộ draft/unpublished qua ULID.
- Tất cả external source phải lưu `source_url`, `source_type`, `last_verified_at`, `ingestion_method`, `rights_status`.
- API response chuẩn: `{"data": ..., "meta": ...}`; lỗi `{"error":{"code":"...","message":"...","details":{}},"trace_id":"..."}`.
- Pagination: `page`/`per_page` (`max=50`, mặc định 20), `meta: {current_page, per_page, total, last_page}`; sort whitelist, không truyền raw SQL.
- Query `q` max 100 ký tự, normalize Unicode, escape; rate limits phù hợp.

## 4. Database schema — migrations phải tạo đầy đủ
> Liệt kê cột chính, Codex phải bổ sung PK/FK/index, timestamps, nullable hợp lý, unique constraint và policies. UUID/ULID thống nhất, không tự pha trộn kiểu số.

### 4.1 Identity / CMS
- `users`: `id`, `name`, `email UNIQUE`, `password_hash`, `status`, `last_login_at`, timestamps.
- Bảng `roles`, `permissions`, pivot do Spatie quản lý; seed role `super_admin`, `admin`, `editor`, `moderator`, `data_operator`, `viewer`.
- `audit_logs`: `id`, `actor_id?`, `action`, `entity_type`, `entity_id`, `before_jsonb?`, `after_jsonb?`, `request_id`, `ip_hash?`, `created_at`; append-only ở application permission.
- `site_settings`: `key UNIQUE`, `value_jsonb`, `updated_by`; chỉ whitelist settings public.

### 4.2 Sources / ingestion
- `sources`: `id`, `name`, `platform` (`facebook_group|facebook_page|website|partner|manual`), `external_id?`, `canonical_url`, `status` (`active|paused|blocked`), `access_mode` (`manual|csv|authorized_api|partner_feed|authorized_web`), `rights_status` (`unverified|approved|revoked`), `rights_notes?`, `last_success_at?`, `last_error_at?`, `created_by`.
- `ingestion_jobs`: `id`, `source_id?`, `method`, `type`, `status` (`queued|running|needs_review|completed|partial|failed|access_denied|cancelled`), `attempt`, `max_attempt`, `input_jsonb`, `result_jsonb`, `error_code?`, `error_summary?`, `requested_by?`, `started_at?`, `finished_at?`, `created_at`.
- `external_posts`: `id`, `source_id`, `external_post_id?`, `canonical_url`, `title?`, `text_excerpt?`, `author_display?` **nếu có quyền và hợp lệ**, `published_at?`, `captured_at`, `fingerprint`, `raw_metadata_jsonb` (đã redacted), `review_status`, `rights_status`, timestamps; unique `(source_id, external_post_id)` where present, else `(source_id, fingerprint)` scoped.
- `ingestion_candidates`: `id`, `job_id`, `source_id`, `candidate_type` (`hot_post|market_listing|hot_card`), `external_post_id?`, `canonical_url`, `normalized_jsonb`, `dedupe_fingerprint`, `review_status` (`needs_review|approved|merged|rejected`), `existing_entity_type?`, `existing_entity_id?`, `reviewed_by?`, `reviewed_at?`, `reject_reason?`, timestamps; unique `(source_id,dedupe_fingerprint)` theo phương thức ingest nếu phù hợp.
- `ingestion_events`: `id`, `job_id`, `event_type`, `payload_summary_jsonb`, `created_at` để hiện timeline.

### 4.3 Hot content
- `tags`: `id`, `slug UNIQUE`, `name`, `type`, timestamps; `taggables` polymorphic nếu hợp lý.
- `players`: `id`, `name`, `slug UNIQUE`, `nationality?`, `team_id?`.
- `teams`: `id`, `name`, `slug UNIQUE`, `logo_media_id?`.
- `card_sets`: `id`, `brand`, `name`, `season`, `slug UNIQUE`.
- `hot_cards`: `id`, `slug UNIQUE`, `title`, `player_id?`, `team_id?`, `card_set_id?`, `rarity?`, `parallel?`, `description?`, `cover_media_id?`, `hot_score` numeric default 0, `featured_until?`, `status`, `published_at`, editorial timestamps.
- `hot_posts`: `id`, `slug UNIQUE`, `title`, `summary`, `body_html_sanitized?`, `category`, `source_id?`, `external_post_id?`, `source_url?`, `cover_media_id?`, `hot_score`, `status`, `published_at`, `last_verified_at?`, timestamps.
- `home_sections`: `id`, `section_key`, `title?`, `position`, `enabled`, `config_jsonb`, unique on key; `home_placements` optional `(section_key, entity_type, entity_id, sort_order, start_at, end_at)`.

### 4.4 Market
- `market_listings`: `id`, `slug UNIQUE`, `type` (`bid|razz|spot_box`), `title`, `description?`, `source_id`, `external_post_id?`, `source_url`, `cover_media_id?`, `status` (`active|ended|unknown`) là trạng thái tin nguồn, `publication_status` (`draft|in_review|published|rejected|archived|removed`) là trạng thái biên tập, `source_published_at?`, `start_at?`, `end_at?`, `current_price_vnd?`, `spot_price_vnd?`, `spot_total?`, `spot_filled?`, `product_name?`, `last_verified_at?`, `is_featured`, `published_at`, timestamps.
- `market_price_history`: `id`, `listing_id`, `price_vnd`, `changed_at`, `source_note?`, `updated_by?`; bảng này chỉ ghi nhận cập nhật, không tạo giá ảo.
- **Constraint:** BID `current_price_vnd` optional; Razz/Spot price optional; nếu cả `spot_total` & `spot_filled` có dữ liệu thì `0 ≤ filled ≤ total`; `source_url` valid HTTPS.
- Không tự suy status `ended` chỉ dựa vào giờ nếu operator chưa kiểm chứng; API có `is_past_deadline` derived cho UI và `status` chính thức. Public list chỉ trả records `publication_status=published` và `status != removed`; trạng thái removed thuộc publication, không thuộc lifecycle.

### 4.5 Razz Thread nội bộ (khác market Razz)
- `razz_threads`: `id`, `slug UNIQUE`, `title`, `description?`, `host_nickname?`, `host_password_hash` (**Argon2id/bcrypt**), `cover_media_id?`, `status` (`draft|open|locked|drawing|completed|cancelled`), `current_round` int default 1, `version` int default 1, `locked_at?`, `completed_at?`, `created_at`, `updated_at`; tạo công khai được rate-limit/captcha.
- `razz_prizes`: `id`, `thread_id`, `position` int, `title`, `description?`, `media_id?`, `status` (`pending|awarded|cancelled`), unique `(thread_id,position)`.
- `razz_spots`: `id`, `thread_id`, `spot_number` positive int, `participant_name`, `participant_ref?`, `status` (`active|removed`), `position?`, unique `(thread_id,spot_number)`.
- `razz_host_sessions`: `id`, `thread_id`, `token_hash` (**không lưu plaintext**), `expires_at`, `revoked_at?`, `last_used_at?`, `created_at`; token ngẫu nhiên ít nhất 256 bit, bearer chỉ scope một thread.
- `razz_rounds`: `id`, `thread_id`, `round_number`, `prize_id`, `status` (`ready|dice_rolled|drawn|cancelled`), `eligibility_snapshot_hash?`, `random_commitment_hash?`, `server_seed_encrypted?`, `server_seed_revealed?`, `created_at`, unique `(thread_id,round_number)`.
- `razz_dice_rolls`: `id`, `round_id UNIQUE`, `dice_count` (1..3), `die_values_jsonb` (1..6), `total_spins` (sum), `commit_hash`, `created_at`.
- `razz_draws`: `id`, `round_id UNIQUE`, `winner_spot_id`, `spins_jsonb`, `algorithm_version`, `random_receipt_jsonb`, `idempotency_key UNIQUE`, `created_at`.
- `razz_events`: `id`, `thread_id`, `round_id?`, `event_type`, `payload_jsonb` redacted, `created_at` immutable; dùng cho audit timeline.

**Razz state machine:**
```text
draft --publish--> open --lock spots--> locked --dice roll--> drawing
                                                   |       |
                                                   |       +-- draw --> completed (nếu hết prize)
                                                   |                \--> locked (chuẩn bị prize tiếp)
                                                   +-- cancel (chưa draw) --> cancelled
```
- Host chỉ sửa spots/prizes khi `draft/open` (không sửa sau lock đã có roll/draw). Khi lock, tạo các `razz_rounds` theo thứ tự prizes, lưu snapshot `eligible spot IDs + prize order` và commit seed cho từng round; snapshot không đổi; dùng `razz_threads.version` tăng mỗi mutation để chống lost update.
- Mỗi prize tương ứng một round. Round thứ N chỉ được dice/draw sau khi round N−1 hoàn tất. Sau draw: nếu còn prize, thread vẫn `locked` và mở round tiếp theo, nếu không còn thì `completed`.
- **Luật xúc xắc:** host chọn `dice_count ∈ {1,2,3}`; server trả mỗi viên 1..6; `total_spins = sum(die_values)`. Số lượt quay là số bước được công khai; **kết quả cuối do backend tạo, không lấy ngẫu nhiên ở client**.
- **Luật draw:** với mỗi prize, backend tạo một bản ghi draw bất biến, `spins` được tính từ nguồn CSPRNG server và snapshot eligible spots; lựa chọn người trúng tại lượt `total_spins`. Mặc định loại spot đã trúng khỏi những round/prize tiếp theo (nếu giải có cấu hình khác phải nêu công khai và version thuật toán). Số phần thưởng không được vượt số spot khả dụng nếu rule này bật.
- **Random fairness (thuật toán `fcmvn_razz_v1`):** ngay khi lock danh sách, backend tạo **một seed 32-byte bằng `random_bytes(32)` cho mỗi round**, lưu mã hóa và công bố `SHA-256(seed|round_id|snapshot_hash|algorithm_version)` **trước khi quăng xúc xắc**. Xúc xắc (1–3 giá trị 1..6) và các `spins` được **suy ra độc lập từ cùng seed** bằng HMAC-SHA256 có domain separation `dice:<index>` và `spin:<index>`; chọn số trong `[0,n)` bằng **rejection sampling** để tránh modulo bias. Draw đóng băng winner vào round/prize sau lần gọi đầu, và **reveal seed sau draw** để bên ngoài xác minh cả dice lẫn tất cả lượt quay. Tuyệt đối không cho người dùng chọn lại seed, random lại hoặc sửa transcript; công bố source-code verifier + version thuật toán và unit tests xác minh tái lập 100%.
- **Transaction:** row lock thread/round trong DB, verify status + permission + idempotency key, tạo result + state + event trong **một transaction**. Retry/double-click nhận lại bản ghi đã tạo.
- Host password nhập một lần để unlock (rate limit; Argon2id; không lộ lỗi phân biệt thread/password). Server trả opaque host token **một lần**, FE chỉ giữ RAM; token hết hạn sau 30 phút mặc định, rotate/revoke bằng host hoặc admin.

### 4.6 Cases / “Bốc phốt” (compliance by design)
- `community_cases`: `id`, `slug`, `title` trung tính, `summary`, `body_html_sanitized`, `cover_media_id?`, `source_url?`, `reporter_alias?`, `moderation_status` (`submitted|reviewing|needs_evidence|approved|rejected|removed|disputed`), `verification_label` (`unverified|source_verified|updated|response_received`), `visibility`, `published_at?`, `removed_at?`, `editor_id?`, timestamps.
- `case_evidence`: `id`, `case_id`, `media_id?`, `external_url?`, `description`, `visibility` (`admin_only|public_redacted`), `redaction_status`, `created_at`.
- `case_responses`: `id`, `case_id`, `responder_display`, `body_html_sanitized`, `review_status`, `published_at?`, timestamps; quyền phản hồi, không mặc định cho phép đăng không kiểm duyệt.
- `case_moderation_actions`: `id`, `case_id`, `actor_id`, `action`, `reason`, `metadata_jsonb` redacted, timestamps; append-only.
- `content_requests`: `id`, `case_id?`, `type` (`edit|takedown|reply|privacy|correction`), `contact_email_encrypted`, `message_encrypted`, `status` (`new|reviewing|resolved|rejected`), `resolution_note?`, `created_at`, `resolved_at?`; chỉ moderator/admin xem.
- **Không tạo bảng xếp hạng “người bị tố cáo”**; UI chỉ có “Vụ việc được quan tâm” xếp theo nội dung đã duyệt, giới hạn dữ liệu có thể nhận diện cá nhân.
- Trước publish: review quyền riêng tư, nguồn, phát biểu định tính vs cáo buộc, nội dung liên quan trẻ em, cho phép gỡ/chỉnh sửa và giải trình. Chính sách pháp lý cần duyệt trước go-live.

### 4.7 Media / observability
- `media_assets`: `id`, `owner_type`, `owner_id?`, `disk`, `object_key`, `original_filename`, `mime_type`, `size_bytes`, `sha256`, `width?`, `height?`, `visibility` (`public|private`), `status` (`pending|uploaded|processing|ready|failed|deleted`), `source_url?`, `rights_status`, `created_by`, `created_at`.
- `media_variants`: `id`, `media_id`, `variant` (`thumb|card|hero|original`), `object_key`, `width`, `height`, `mime_type`, timestamps.
- `daily_metrics` optional: aggregated views/clicks, non-identifying, for trending; event metrics phải có nguồn rõ, tránh số liệu giả.

## 5. REST API — hợp đồng thống nhất giữa FE và CMS
**Prefix:** `https://api.fcmvn.com/api/v1`. Chỉ hỗ trợ JSON UTF-8, các upload PUT trực tiếp S3 là ngoại lệ. Auth public riêng, CMS riêng.

### 5.1 Public — content & home
| Method | Path | Query/Body chính | Ghi chú |
|---|---|---|---|
| GET | `/home` | — | Hero, sections, highlights, counts có thật |
| GET | `/hot/cards` | `page,per_page,q,player,team,set,sort` | Chỉ published |
| GET | `/hot/cards/{slug}` | — | Tags, media, related |
| GET | `/hot/posts` | `page,per_page,q,category,from,to,sort` | Chỉ published |
| GET | `/hot/posts/{slug}` | — | Summary, source provenance |
| GET | `/market/listings` | `type=bid|razz|spot_box,status,source,sort,page` | Trạng thái + last_verified_at |
| GET | `/market/listings/{slug}` | — | Listing + price history nếu có |
| GET | `/market/sources` | `platform,type` | Danh sách nguồn public đã duyệt |
| GET | `/reports` | `page,q,status,sort` | Cases approved & public |
| GET | `/reports/{slug}` | — | Case approved, evidence public redacted, responses |
| POST | `/reports/{id}/flags` | `{reason,details?,email?,captcha_token}` | Gửi cờ kiểm duyệt; 202, không publish ngay |
| POST | `/content-requests` | `{case_id?,type,message,contact_email,captcha_token}` | Takedown, sửa hoặc phản hồi; 202 |
| GET | `/search` | `q,type,page,per_page` | Chỉ dữ liệu public |

### 5.2 Public — Razz Thread
| Method | Path | Body/Query | Quyền |
|---|---|---|---|
| GET | `/razz/threads` | `page,status,q,sort` | Public |
| POST | `/razz/threads` | `{title,description?,host_nickname?,host_password,prizes[],spots[],captcha_token}` | Public, rate-limit, trả thread + host token 1 lần |
| GET | `/razz/threads/{slug}` | — | Public public-only fields, không trả password hash |
| POST | `/razz/threads/{id}/host/unlock` | `{password}` | Public rate-limit, trả opaque host token 1 lần |
| POST | `/razz/threads/{id}/host/revoke` | — | Host Bearer |
| PUT | `/razz/threads/{id}/spots` | `{spots:[{spot_number,participant_name}]}` | Host, only draft/open |
| PUT | `/razz/threads/{id}/prizes` | `{prizes:[{position,title,description?,media_id?}]}` | Host, only draft/open |
| POST | `/razz/threads/{id}/lock` | `{expected_version}` | Host; snapshot spots and prizes |
| POST | `/razz/threads/{id}/dice-rolls` | `{round_number,dice_count:1|2|3}` | Host; transaction, only once per round |
| POST | `/razz/threads/{id}/draws` | `{round_number}` + `Idempotency-Key` | Host; one draw/round |
| GET | `/razz/threads/{id}/audit` | — | Public sanitized receipt/transcript |

**Auth host:** `Authorization: Bearer <thread_scoped_opaque_token>` chỉ cho endpoints host; token không phải Laravel Sanctum admin token. Nếu cần lookup token thì hash token tại DB, kiểm tra `thread_id` và `expires_at`. Admin session cookie không thay thế host token với đường public.

### 5.3 CMS — login, accounts, dashboard
| Method | Path | Chức năng / quyền |
|---|---|---|
| GET | `/admin/me` | Người dùng và effective permissions |
| POST | `/admin/auth/login` | CMS email/password; web session, CSRF |
| POST | `/admin/auth/logout` | Revoke session; CSRF |
| GET | `/admin/dashboard` | Metrics, review count, jobs status |
| GET | `/admin/users` | super_admin/admin |
| POST | `/admin/users` | super_admin/admin |
| PATCH | `/admin/users/{id}` | super_admin/admin |
| GET | `/admin/audit-logs` | admin/auditor |
| GET/PATCH | `/admin/settings` | admin |

**Sanctum cookie auth flow:** CMS `GET /sanctum/csrf-cookie` → `POST /api/v1/admin/auth/login` → authenticated cookie `HttpOnly;Secure;SameSite` + `X-XSRF-TOKEN`; `withCredentials=true`. Trên `cms.fcmvn.com` ↔ `api.fcmvn.com` đặt session domain `.fcmvn.com`, CORS **allowlist exact origin** với credentials, `SANCTUM_STATEFUL_DOMAINS=cms.fcmvn.com` và local dev host/ports; không `*`.

### 5.4 CMS — CRUD Content & moderation
Tất cả endpoints dưới `/admin`; sử dụng semantics:
- `GET /hot-cards`, `POST /hot-cards`, `GET /hot-cards/{id}`, `PATCH /hot-cards/{id}`, `DELETE /hot-cards/{id}`.
- Tương tự cho `/hot-posts`, `/market-listings`, `/sources`, `/community-cases`, `/teams`, `/players`, `/card-sets`, `/tags`.
- `POST /{resource}/{id}/submit-review`, `POST /{resource}/{id}/publish`, `POST /{resource}/{id}/unpublish`, `POST /{resource}/{id}/schedule` — chỉ tài nguyên có state editorial. Không sử dụng một generic permission bypass.
- `GET /community-cases/{id}/evidence`, `POST .../evidence`, `POST .../moderate`, `POST .../responses`, `POST .../responses/{responseId}/publish`.
- `GET /content-requests`, `GET /content-requests/{id}`, `POST /content-requests/{id}/resolve`.
- `GET/PATCH /home-sections`; `POST /home-placements/reorder`.
- `GET/POST /market-listings/{id}/price-history` (price_history POST tạo audit; giá hiện tại và bản ghi history đồng bộ trong transaction).
- `GET /admin/razz-threads`, `GET /admin/razz-threads/{id}`, `POST /admin/razz-threads/{id}/moderate` (suspend/remove; admin không được sửa kết quả draw đã phát sinh).

### 5.5 CMS — media, ingestion, jobs
| Method | Path | Mô tả |
|---|---|---|
| POST | `/admin/media/presign` | `{filename,mime_type,size_bytes,entity_type?}` → `{media_id,upload_url,headers,expires_at}` |
| POST | `/admin/media/{id}/finalize` | Verify object exists, size, MIME, checksum; dispatch processing |
| GET | `/admin/media` | Library, pagination, used-by, filters |
| DELETE | `/admin/media/{id}` | Chỉ nếu không tham chiếu hoặc soft-delete guarded |
| POST | `/admin/ingestion/jobs` | `{source_id,method,import_type,payload}`: manual/csv/approved feed |
| GET | `/admin/ingestion/jobs` | Filter status, source, recent |
| GET | `/admin/ingestion/jobs/{id}` | Status, events, error summary, records pending review |
| POST | `/admin/ingestion/jobs/{id}/retry` | Retry only eligible, idempotent |
| POST | `/admin/ingestion/jobs/{id}/cancel` | Soft cancel, worker cooperative |
| GET | `/admin/ingestion/review` | Candidate records `needs_review` |
| POST | `/admin/ingestion/review/{id}/approve` | Map candidate→entity, dedupe, audit |
| POST | `/admin/ingestion/review/{id}/reject` | With reason |
| POST | `/admin/imports/csv` | CSV upload/presign workflow, parse in job |

### 5.6 Ví dụ response và errors
```json
{
  "data": {
    "id": "01K9Q8AVBVMPZ2J8J1V2QAJ7R3",
    "slug": "bid-topps-haaland-2026",
    "type": "bid",
    "title": "Thẻ Haaland — BID cộng đồng",
    "current_price_vnd": 1250000,
    "spot_price_vnd": null,
    "end_at": "2026-11-10T15:00:00Z",
    "status": "active",
    "source_url": "https://www.facebook.com/groups/example/permalink/example/",
    "last_verified_at": "2026-11-10T08:55:00Z"
  },
  "meta": { "trace_id": "req_abc123" }
}
```
```json
{
  "error": {
    "code": "RAZZ_THREAD_LOCKED",
    "message": "Danh sách đã khóa, không thể chỉnh sửa.",
    "details": { "field": "spots" }
  },
  "trace_id": "req_abc123"
}
```
**HTTP:** 200 GET/PATCH, 201 created, 202 accepted ingest/takedown, 204 delete/logout, 400 invalid request, 401 unauthenticated, 403 forbidden, 404 private/not found, 409 state conflict, 413 large file, 419 CSRF, 422 validation, 423 locked (optional), 429 throttled, 500 internal. Không leak SQL error/stack trace.

### 5.7 DTO public bắt buộc — types không được khác giữa FE/CMS
- `HomeDto`: `{ hero: HomeTile[], sections: {key,title,items: object[],updated_at}[], updated_at }`; các items phải là DTO chuẩn tương ứng type; không trả nội dung unpublished.
- `HotCardDto`: `{id,slug,title,player?: {id,name},team?: {id,name},card_set?: {id,name,brand,season},rarity?,parallel?,cover?: MediaPublicDto,hot_score,featured_until?,published_at}`.
- `HotPostDto`: `{id,slug,title,summary,category,cover?: MediaPublicDto,source?: {id,name,platform,url},source_url?,published_at,last_verified_at?,hot_score}`; detail có `body_html` sanitized và `related`.
- `MarketListingDto`: `{id,slug,type,title,description?,status,source:{id,name,platform,canonical_url},source_url,cover?: MediaPublicDto,current_price_vnd?,spot_price_vnd?,spot_total?,spot_filled?,start_at?,end_at?,last_verified_at?,is_past_deadline,published_at}`. Mọi số VND `integer|null`, không có trạng thái tin cậy tự suy diễn từ URL.
- `RazzThreadDto` public: `{id,slug,title,description?,host_nickname?,status,version,prizes:[{id,position,title,description?,media?}],spots:[{id,spot_number,participant_name}],current_round,rounds:[{id,round_number,prize_id,status,dice_roll?,draw_receipt?}],created_at,completed_at?}`. **Không bao gồm** `host_password_hash`, secret seed trước reveal, `host_session_token` hay bất kỳ credential nội bộ.
- `DiceRollDto`: `{round_id,dice_count,die_values:number[],total_spins,commit_hash,created_at}`. `DrawReceiptDto`: `{round_id,prize_id,winner_spot_id,winner_spot_number,winner_display,total_spins,spins:[{spin_no,spot_number}],algorithm_version,snapshot_hash,commit_hash,revealed_seed,created_at}`; `revealed_seed` chỉ có sau draw hoàn tất.
- `CommunityCaseDto`: `{id,slug,title,summary,body_html?,moderation_label,verification_label,source_url?,cover?,evidence:[{id,description,public_url?}],responses:[{id,responder_display,body_html,published_at}],published_at,updated_at}`; public DTO **không có** contact email, nguyên bản bằng chứng, metadata người tố cáo hoặc người bị phản ánh.
- `MediaPublicDto`: `{id,url,alt?,width?,height?,variants?:{thumb?,card?,hero?}}` chỉ cho media approved/public/ready; private case evidence chỉ cung cấp qua admin signed endpoint phù hợp quyền.
- List response: `{data: T[], meta:{current_page,per_page,total,last_page,trace_id?}}`; detail: `{data:T,meta:{trace_id?}}`. Admin list có thêm filter counts và links nếu cần nhưng các field core không đổi.
- Nguồn dữ liệu ngoài có thể yêu cầu Facebook login để mở URL. Backend vẫn cho frontend hiển thị `source_url` và `source.name`, không tự vượt quyền để điền fields thiếu.

## 6. OpenAPI 3.1 — Contract-first implementation
- Cài `dedoc/scramble`; dùng PHP Form Requests, API Resources, typed enums, DocBlocks/attributes khi cần để đảm bảo schema **khớp thực tế**.
- Export `/docs/api.json` trong CI thành artifact `openapi.json`; **CMS và FE generate TS types từ cùng một artifact**; docs UI chỉ trong local/VPN/authorized roles.
- Tạo `docs/api-conventions.md` trong BE và `tests/Contract/` validate paths/schemas/status; nội dung tương ứng bảng ở mục 5.
- Components được chuẩn hóa: `ApiError`, `PaginationMeta`, `MediaAsset`, `HotCard`, `HotPost`, `MarketListing`, `RazzThread`, `RazzRound`, `DiceRoll`, `DrawReceipt`, `CommunityCase`, `IngestionJob`.
- Endpoint `POST /razz/threads/{id}/draws` phải khai báo header `Idempotency-Key`; response trùng idempotency key trả cùng `data`.
- Có thể tạo `openapi.json` khi chạy `composer api:export` custom script; không yêu cầu FE truy cập production để generate types.
- Versioning `/api/v1`; thay đổi breaking tạo `/api/v2` hoặc quy trình version contract rõ ràng.

## 7. Collector/Ingestion — kiến trúc chính xác và giới hạn Facebook
### 7.1 Nguồn được hỗ trợ trong MVP
| Source adapter | Mô tả | Chính sách |
|---|---|---|
| `ManualLinkAdapter` | Operator nhập URL, title, mô tả, nguồn, ảnh có quyền sử dụng, giá spot/BID | Mặc định bật |
| `CsvImportAdapter` | Nhập CSV XLSX? **MVP chỉ CSV** với map columns, preview, validate | Mặc định bật |
| `PartnerFeedAdapter` | JSON webhook hoặc API partner có chữ ký/hợp đồng | Bật theo cấu hình |
| `MetaGraphAdapter` | Các endpoint Page/asset đang được Meta hỗ trợ và được App review/cấp quyền | Chỉ bật khi có token OAuth hợp lệ và quyền cụ thể |
| `AuthorizedWebAdapter` | Web fetch **chỉ những URL được chủ site cho phép, không xác thực vượt quyền**, kiểm robots/ToS và domain allowlist | `FEATURE_AUTHORIZED_WEB_FETCH=false` mặc định |

**Không thiết kế Facebook Group auto-crawler phụ thuộc vào token F12, browser cookies, private GraphQL, CAPTCHA evasion, proxy rotation hoặc account rotation.** Các tính năng này không phải tiền đề của FCMVN. Meta Groups API đã bị dừng 22/04/2024; Group data fallback qua operator submissions/import hợp lệ. Trường `source_group` dùng để **hiển thị tên/link nguồn** được nhập, không có nghĩa backend có API truy cập toàn bộ Group.

### 7.2 Ingestion pipeline
```text
Operator submit source URL / CSV / authorized feed
  -> validate format, origin, rights, allowlist
  -> create ingestion_job (queued)
  -> Horizon queue `ingest`
  -> acquire per-source lock + rate limit
  -> adapter.fetchOrParse()
  -> normalize candidate (fields + origin + timestamps)
  -> dedupe by source_external_id/fingerprint/canonical_url
  -> media linking (only licensed/authorized)
  -> candidate -> needs_review
  -> moderator/data_operator approves
  -> upsert Content/Market record (reviewed)
  -> editor publish -> public API and home cache TTL
```
- Worker jobs: `ProcessIngestionJob`, `NormalizeCandidateJob`, `GenerateMediaVariantsJob`, `RefreshPublicIndexJob`, `PurgeExpiredMediaJob`.
- Retry network with bounded exponential backoff + jitter, max attempts, dead letter/error state, job heartbeat, manual retry with permission.
- Rate limit **theo nguồn được cấp quyền**, obey API quotas and `Retry-After` ; không né anti-bot.
- URL safety: HTTPS only, hostname exact allowlist per adapter, DNS resolve và block private IP/localhost/metadata endpoints, re-check redirects, max response size/timeouts, no open redirect SSRF.
- CSV: chống formula injection khi export, UTF-8 BOM importer optional, max rows e.g. 10k/job, preview mapping before commit; malformed row show error index.
- Candidate review: không xuất bản trực tiếp nội dung user-submitted/ingested chưa kiểm duyệt; cần phân loại rights/PII/defamation.
- Compliance events: `rights_revoked` -> source paused + suppress affected media/refresh depending right; `source_removed` -> external link marked unavailable.

## 8. S3 / MinIO Media Workflow
### 8.1 Config
```dotenv
FILESYSTEM_DISK=s3
AWS_ACCESS_KEY_ID=...
AWS_SECRET_ACCESS_KEY=...
AWS_DEFAULT_REGION=ap-southeast-1
AWS_BUCKET=fcmvn-media
AWS_ENDPOINT=http://minio:9000          # local only
AWS_USE_PATH_STYLE_ENDPOINT=true       # local MinIO; prod by provider
AWS_URL=https://cdn.fcmvn.com           # only if provider configured
```
- Bucket **private by default**; public media served through CDN/public prefix, private evidence requires signed URLs and authorization.
- `POST /admin/media/presign` chỉ CMS quyền upload: validate extension/MIME/size (initial image ≤10MB, PDF evidence ≤15MB; configurable), key random `uploads/{yyyy}/{mm}/{ulid}`; URL TTL 5–10 phút, upload client direct storage.
- `POST /finalize` xác minh object HEAD/checksum/size/MIME, scan content, kiểm quyền source/copyright, chuyển `ready` sau xử lý ảnh; job tạo variants thumb/card/hero, strip EXIF/geo by default, không rò metadata riêng tư.
- Dùng `Storage::temporaryUploadUrl()` nếu S3 driver hỗ trợ; để browser upload local MinIO, cấu hình **external presign hostname** đúng để signature không bị mismatch khi browser gọi URL (khác `minio:9000` trong Docker). Trong dev có thể dùng proxy S3/endpoint accessible để ký theo host dùng thực tế.
- No upload arbitrary SVG/HTML; sanitize/rasterize nếu cần. Đặt Content-Type, `X-Content-Type-Options: nosniff`; presigned URLs không ghi log.
- Gỡ content/takedown -> purge cache/CDN/thumbnail; giữ audit tối thiểu theo retention policy, không giữ file riêng tư quá hạn.

## 9. Security / privacy / editorial safeguards
- Auth CMS: Sanctum SPA session cookies, CSRF, HTTPS, secure session, strong password, optional TOTP P1; `SameSite=Lax` same-site subdomains, CORS strict.
- `spatie/laravel-permission` + Laravel Policies per row; `viewer` read, `data_operator` nhập/kiểm dữ liệu, `editor` publish hot/market, `moderator` duyệt cases, `admin` quản trị; phân quyền publish phản ánh giới hạn `moderator/admin`.
- Public write endpoints (thread creation, unlock, content request): rate limit per IP+fingerprint an toàn, bot challenge, honeypot; không lưu IP raw nếu không cần.
- Host password Argon2id, rate-limit lockout, token encrypted/hashed, audit failed unlock redacted; không gửi mật khẩu theo URL, analytics, logs.
- Normalize HTML: server allowlist sanitizer cho Rich Text (tags và attributes giới hạn), chống XSS, prompt injection từ nguồn bên ngoài không được quyền chỉ đạo worker.
- Media upload chống malware, path traversal, SSRF; signed URL bound mime/size/key.
- Razz outcomes không được admin sửa; moderator chỉ có thể unpublish/đánh dấu tranh chấp, giữ public audit nếu hợp pháp.
- “Bốc phốt”: pre-moderation, quyền phản hồi, sửa/gỡ, quy trình khiếu nại, không cung cấp trường nhạy cảm của người bị nêu trong public API; xem xét Nghị định 147/2024/NĐ-CP và pháp luật về dữ liệu cá nhân trước go-live.
- Marketplace: hiển thị giá như tham khảo từ bên ngoài + timestamp, không tuyên bố FCMVN bảo lãnh giao dịch; cấm link phishing và nội dung bất hợp pháp.
- Log retention, backup encryption, secrets manager/.env docker secret; không commit token Facebook, S3 key, session.

## 10. Search / hot score / cache policy
- MVP search PostgreSQL `ILIKE` + `pg_trgm` index cho title, slug, player/team, optional unaccent (kiểm tra tiếng Việt); nên ưu tiên normalized indexed search key tránh query fullscan. Không giả định Postgres FTS hỗ trợ tách từ tiếng Việt tối ưu nếu không có extension chuyên dụng.
- `hot_score` do editorial set hoặc weighted rank từ view clicks đã thu thập hợp lệ; thuật toán baseline `editorial_weight + log1p(valid_views) + time_decay`, **không bắt buộc đưa vào MVP**.
- Cache Redis: `/home` TTL 30–60s, hot listings 60–120s, market list 10–30s, case public 60–120s; event publish/update invalidates key family. User-specific/cms/host endpoints `Cache-Control: no-store`.
- API ETag/Last-Modified hỗ trợ P1; date fields `last_verified_at` không thay bằng server request time.

## 11. Source structure (modular monolith, explicit boundaries)
```text
backend/
├── app/
│   ├── Http/{Controllers,Requests,Resources,Middleware}/
│   ├── Modules/
│   │   ├── Identity/{Actions,Models,Policies}/
│   │   ├── Content/{Actions,DTOs,Models,Queries}/
│   │   ├── Sources/{Adapters,Actions,Models}/
│   │   ├── Market/{Actions,Models,Queries}/
│   │   ├── Razz/{Actions,Enums,Models,Policies,Randomness}/
│   │   ├── Cases/{Actions,Models,Policies}/
│   │   ├── Ingestion/{Adapters,Jobs,Models,Normalizers}/
│   │   ├── Media/{Actions,Jobs,Models}/
│   │   └── Search/{Queries}/
│   ├── Policies/
│   └── Providers/
├── bootstrap/app.php
├── config/{octane,horizon,filesystems,cors,sanctum}.php
├── database/{migrations,seeders,factories}/
├── routes/{api,web,console}.php
├── tests/{Feature,Unit,Contract}/
├── docs/{api-conventions,runbook,security}.md
├── Dockerfile
├── compose.yaml
├── composer.json
└── README.md
```
- Controllers thin, call Actions/Services; DTOs typed; Eloquent relations eager-load; no app-local business state in Octane singleton. Use `DB::transaction()` for multi-record writes.
- Laravel API Resource phải ánh xạ rõ nullable fields, không trả mass model properties hoặc internal flags.

## 12. Docker Compose / deployment
### 12.1 Containers
```text
fcmvn-nginx          reverse proxy + TLS routing (hoặc external proxy)
fcmvn-api            Laravel Octane + FrankenPHP, internal 8000
fcmvn-horizon        same code image, command php artisan horizon
fcmvn-scheduler      same code image, command php artisan schedule:work
fcmvn-postgres       PostgreSQL 17+
fcmvn-redis          Redis 7+
fcmvn-minio          local/dev S3-compatible (production dùng S3/R2/MinIO riêng)
```
- Local `docker compose up -d --build`; healthcheck app/db/redis; no direct public access to PG/Redis/MinIO.
- Dockerfile dùng official FrankenPHP variant phù hợp PHP, install `pcntl`, `pdo_pgsql`, `redis`/`phpredis`, `gd`/`imagick` khi cần, `zip`, `intl`, `opcache`; composer install optimized/no-dev ở prod, chạy `php artisan optimize` sau env hợp lệ.
- Start via official supported `php artisan octane:frankenphp --host=0.0.0.0 --port=8000` hoặc `octane:start --server=frankenphp`, test thật với version pin; reverse proxy trusts proxy headers đúng origin.
- `php artisan migrate --force` trong bước deploy riêng, **không chạy migrate đồng thời ở mọi replica**.
- Horizon supervised autorestart; restart worker sau deploy, tránh giữ code/state cũ. Giới hạn workers theo memory CPU VPS thực tế.
- Public FE `fcmvn.com`, CMS `cms.fcmvn.com`, API `api.fcmvn.com`, static/CDN `cdn.fcmvn.com` (sau setup DNS/TLS).

### 12.2 `.env.example` cần cung cấp
```dotenv
APP_NAME=FCMVN
APP_ENV=local
APP_KEY=
APP_DEBUG=true
APP_URL=http://localhost:8000
DB_CONNECTION=pgsql
DB_HOST=postgres
DB_PORT=5432
DB_DATABASE=fcmvn
DB_USERNAME=fcmvn
DB_PASSWORD=
REDIS_HOST=redis
QUEUE_CONNECTION=redis
CACHE_STORE=redis
SESSION_DRIVER=redis
SESSION_DOMAIN=.fcmvn.com
SANCTUM_STATEFUL_DOMAINS=cms.fcmvn.com
FRONTEND_URL=https://fcmvn.com
CMS_URL=https://cms.fcmvn.com
FILESYSTEM_DISK=s3
AWS_ACCESS_KEY_ID=
AWS_SECRET_ACCESS_KEY=
AWS_DEFAULT_REGION=ap-southeast-1
AWS_BUCKET=fcmvn-media
AWS_ENDPOINT=
FEATURE_AUTHORIZED_WEB_FETCH=false
FEATURE_META_GRAPH=false
```
Local dev phải cấu hình dev domains hợp lệ hoặc same-site proxy; **không** giữ `.fcmvn.com` khi chạy trên `localhost`.

## 13. Testing / deterministic acceptance
### 13.1 Unit & integration
1. Migration create fresh PostgreSQL; seed roles, categories, 8 cards, 10 posts, 12 market listings, 3 reviewed cases, 2 sample Razz threads (dữ liệu hư cấu, không PII thật).
2. Public API không trả unpublished/draft/removed; unauthorized role không publish.
3. Giá VND không mất precision; `null` không bị render `0`; timezone UTC roundtrip.
4. Race test: 2 concurrent requests cùng `Idempotency-Key` draw chỉ 1 draw record, 1 winner.
5. Host token scope sai thread → 403; revoke/expire → 401; sai mật khẩu throttled; password không có trong logs/response.
6. Dice 1/2/3 viên: values 1..6; total_spins sum; after committed cannot reroll; reproducible receipt on disclosed seed.
7. Draw verifier reproduces server transcript 100% từ revealed seed/snapshot/algorithm version; test rejection sampling.
8. Market/listing reject invalid external URL/SSRF; duplicate candidate maps to existing record, không tự publish.
9. S3 presign/finalize sai MIME, size, object missing -> fail, private evidence không thành public URL.
10. Cases không public before approval, published evidence only redacted, takedown unpublish, response history preserved.
11. OpenAPI schema generation CI; tests bảo đảm path/required fields đúng contract và FE fixtures.

### 13.2 API smoke tests
- Public: `GET /api/v1/home` 200; `/hot/cards`, `/market/listings?type=bid`, `/reports` 200.
- Auth: `GET /api/v1/admin/me` 401 khi không đăng nhập; login+CSRF -> 200, `viewer` PATCH listing -> 403.
- Ingestion: `POST /api/v1/admin/ingestion/jobs` -> 202 + job; worker completes and creates review candidate, no auto-publish.
- Media: presign -> upload to MinIO -> finalize -> ready variants; signed URLs correct host.
- Razz: create -> unlock -> prizes/spots -> lock -> dice -> draw -> GET audit; retry same idempotency key exactly same winner.

## 14. Milestones / deliverables cho Codex
- **M0 Foundation:** app skeleton, Docker, PG/Redis, Octane, Horizon, Sanctum, roles, Health, OpenAPI, error envelope, test framework.
- **M1 Read content:** taxonomy, hot cards/posts, market listings, home slots, public API, seed, search.
- **M2 CMS engine:** full CRUD + editorial workflow + source registry + ingestion manual/CSV + review queue + S3 upload + audit.
- **M3 Razz:** state machine, spot/prize, host access, dice commitment, draw, receipt/verifier, concurrency tests.
- **M4 Cases & hardening:** moderation/correction/takedown, permission audit, security tests, monitoring, CI/CD, backup/runbook.

### Definition of Done
- `composer install`, `php artisan migrate:fresh --seed`, `php artisan test`, `vendor/bin/pint --test`, Larastan, OpenAPI export, Docker build đều thành công.
- **Không hardcode Facebook cookie/token**, không lạm dụng request nội bộ Meta, API contract nhất quán FE/CMS.
- Có README dev/staging/prod, `.env.example`, setup S3/MinIO, Horizon, secrets, retry, restore backup.
- Không còn endpoint thiếu authorization, không expose lỗi stack production, mọi mutation audit được và có tests.

## 15. Tham khảo kỹ thuật
- Laravel Octane + FrankenPHP: https://laravel.com/framework/docs/13.x/octane
- Laravel Horizon: https://laravel.com/framework/docs/13.x/horizon
- Laravel Sanctum: https://laravel.com/framework/docs/13.x/sanctum
- Laravel Filesystem/S3: https://laravel.com/framework/docs/13.x/filesystem
- Scramble: https://scramble.dedoc.co/installation
- Facebook Groups API sunset: https://www.sprinklr.com/help/articles/getting-started-facebook/meta-deprecates-facebook-groups-api/66229eb25f9dd9599d632712
- Nghị định 147/2024/NĐ-CP: https://vanban.chinhphu.vn/?classid=1&docid=211654&orggroupid=2&pageid=27160
