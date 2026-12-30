# KeyHound (`keyhound.dev`) — Cavidan İcra Planı (`cavidan_exe.md`)

> **Layihə:** KeyHound (`keyhound.dev` / `api.keyhound.dev` — domen Həftə 3, Gün 6-da qoşulur; o vaxta qədər mövcud Railway URL + `/data/vibescan.db` fasiləsiz qorunur).  
> **Rol & İş Günləri:** Backend, Skaner Mühərriki, Təhlükəsizlik & Ödəniş İnfrastrukturu Lideri — **Gün 1 (Bazar ertəsi), Gün 3 (Çərşənbə), Gün 5 (Cümə)** (`5–7+ saat/gün` dərin mühəndislik).  
> **Sabit Xərc:** `$0/ay` (yalnız `keyhound.dev` `~$10–$12/il`).  
> **Qırmızı Xətlər:** Yalnız `backend/` və `render.yaml` (`frontend/` qadağandır) · Hədəflərə yalnız passiv `GET`/`HEAD` (`POST`/`PUT`/`PATCH`/`DELETE` qadağandır) · Zero-PII & `ilk6...son4` maskalama · `contracts/mock_report.json` ↔ `schemas.py` 1:1 sabitlik · `/data/vibescan.db` adını dəyişmə · Push öncəsi `ssrf_guard.py`, `rls_scan.py`, `main.py` manual diff auditi və `HANDOFF.md` yenilənməsi.

---

## HƏFTƏ 3 — Dərin Skan Mühərriki v2, 18+ Provayder Detektoru, İmzalı Fulfillment API & Kəşfiyyat CLI

### GÜN 1 (Bazar ertəsi) — Transport/Budget Təmiri, Anti-Bomb Brotli Mühərriki & 2-Mərhələli Bundle/RSC Chunk Crawler

1. **`backend/main.py:1288-1298` — Transport Sızması & Sərt 8s Timeout Təmiri + `KeyHound API` Rebrendinqi:**
   - `scan_rls` və `scan_sourcemaps` çağırışlarına `transport=shared_transport` və `timeout=max(0.5, remaining_budget - 0.35)` ötür (`inspect.signature` yoxlaması ilə mövcud unit test mock-ları qorunur). Bununla hər skanda sinxron `certifi` oxunuşu/connection pool sızması kəsilir və daxili deadline xarici `asyncio.wait_for`-dan `350ms` əvvəl bitərək o ana qədər tapılan qismən tapıntıları qoruyur.
   - Eyni commit-də [main.py](file:///home/javidanhasanov/Startupp/backend/main.py#L799) (`title="KeyHound API"`), [main.py](file:///home/javidanhasanov/Startupp/backend/main.py#L978) (`"service": "KeyHound API"`), [main.py](file:///home/javidanhasanov/Startupp/backend/main.py#L1629) və [test_security.py](file:///home/javidanhasanov/Startupp/backend/tests/test_security.py#L695) (`"KeyHound API"`) yenilənir. `/data/vibescan.db` yoluna **toxunulmur**.

2. **`backend/requirements.txt` & `backend/ssrf_guard.py:33, 776-797` — Axınlı Brotli Dekompressiyası & Limit Artımı:**
   - `brotli>=1.1.0` əlavə et; `_read_bounded_body` içində `content-encoding: br` üçün `brotli.Decompressor()` ilə axınlı dekompressiya yaz. Decompressed bayt tavanı keçilən anda TCP axını dərhal kəsilsin (anti-brotli-bomb qorunması).
   - `MAX_JS_FILES` limitini `15` → **`30`** qaldır (`MAX_JS_BYTES = 5 MB`, `MAX_TOTAL_JS_BYTES = 22 MB` tavanı ilə `512 MB` RAM təhlükəsizliyi saxlanılır).

3. **`backend/fetcher.py` — 2-Mərhələli Rekursiv Same-Origin Chunk Crawler & Passiv Root Konfiqurasiya Probları:**
   - **Mərhələ 1 (HTML + Inline Framework Manifest):** `<script src>` və `modulepreload` ilə yanaşı Next.js App Router `self.__next_f.push([...])` RSC inline bloklarından, `window.__NUXT__` mətnlərindən və Vite import-map-larından bütün `/_next/static/chunks/*.js` və `/assets/*.js` yollarını çıxar.
   - **Mərhələ 2 (Recursive Bundle Discovery):** Endirilmiş əsas bundle mətnlərində `O(N)` regex ilə Vite `__vite__mapDeps`, dynamic `import("./...")` və Webpack chunk xəritələrini çıxar. `_has_unsubstituted_placeholder()` və `_LOW_PRIORITY_CHUNK_MARKERS` filtrindən keçir; `/admin`, `/dashboard`, `/billing`, `/settings`, `/auth`, `/supabase`, `/api` açar sözlü chunk-ları **ən yüksək prioritetlə** qalan fayl/bayt/vaxt büdcəsində paralel passiv `GET` ilə endir.
   - **Passiv Root Sızma Probları:** `shared_transport` üzərindən paralel `2.5s` timeout ilə `GET /.env`, `GET /.env.production`, `GET /.git/HEAD` yoxla:
     - SPA `text/html` `200 OK` fallback-larını qəti rədd et.
     - `/.git/HEAD`: yalnız `ref: refs/heads/` və ya 40-simvollu hex SHA strukturu olduqda `HIGH/CRITICAL`.
     - `/.env` / `/.env.production`: `Content-Type` HTML deyilsə və minimum `2` ədəd `^[A-Z][A-Z0-9_]{2,}=` sətri varsa, **bütün dəyərləri RAM-da dərhal silib** yalnız açar adlarını (məs: `OPENAI_API_KEY, DATABASE_URL`) `evidence`-ə yaz (`CRITICAL`).

4. **DoD & Yoxlama:** `backend/tests/test_security.py`-a 10+ yeni regressiya testi (brotli-bomb kəsilməsi, `MAX_JS_FILES=30`, Vite `__vite__mapDeps`, Next.js `__next_f`, `.env` & `.git/HEAD` SPA fallback FP rəddi, Zero-PII dəyər silinməsi, `scan_rls` shared transport & internal deadline).
   ```bash
   backend/.venv/bin/python -m unittest backend/tests/test_security.py -v
   git add backend/ && git commit -m "week3-day1: rls transport/timeout fix, streaming brotli, 2-pass chunk crawler, root probes" && git push origin main
   ```

---

### GÜN 3 (Çərşənbə) — 18+ Provayderlik Entropiya+Kontekst Secret Mühərriki, Passiv Firebase RTDB/Firestore & Supabase Storage/JS-Table Analizi

1. **`backend/scanners/keys_scan.py` — 2-Qatlı (`Regex + Shannon Entropy + Context Window`) Secret Mühərriki:**
   - Bütün regex-lər `O(N)` ReDoS-dözümlü olmalıdır. Tapılan hər açar `ilk6...son4` maskalanır, SHA-256 ilə deduplikasiya edilir, `fix_type="supabase_service_role"` (JSON sözləşməsi sabit!) qaytarılır və dəqiq provayder adı `finding.title`-a yazılır:
     - **AI Provayderləri:** OpenAI (`sk-proj-`, `sk-svcacct-`), Anthropic (`sk-ant-api03-`), **Google Gemini** (`AIzaSy[A-Za-z0-9_-]{33}` **yalnız** eyni faylda `generativelanguage.googleapis.com` / `GoogleGenerativeAI` / `gemini-` konteksti olduqda — adi public Firebase/Maps web key-lərdə `0` FP!), Groq (`gsk_[A-Za-z0-9]{48,}`), Replicate (`r8_[A-Za-z0-9]{36,}`), HuggingFace (`hf_[A-Za-z0-9]{34,}`), Perplexity (`pplx-[A-Za-z0-9]{40,}`).
     - **Ödəniş / Auth / Mesajlaşma / SCM:** Stripe (`sk_live_`, `rk_live_`), Clerk (`sk_live_`), Resend (`re_[A-Za-z0-9_]{28,}`), SendGrid (`SG\.[A-Za-z0-9_-]{22}\.[A-Za-z0-9_-]{43}`), Slack (`xox[baprs]-[A-Za-z0-9-]{10,}`), Telegram Bot tokeni (`\b\d{8,10}:AA[A-Za-z0-9_-]{33}\b` + `api.telegram.org` konteksti), GitHub PAT (`ghp_`, `github_pat_`, `gho_`, `ghs_`).
     - **DB & İnfrastruktur:** PostgreSQL/Neon/Supabase URI (`postgres(?:ql)?://`), MongoDB (`mongodb+srv://`), Redis/Upstash (`rediss?://` + Upstash REST token), AWS (`AKIA[0-9A-Z]{16}` + yaxın pəncərədə secret cütü). `localhost`, `127.0.0.1`, `user:password`, `example.com`, `<...>` şablonları qəti istisna edilir.
   - **Passiv Firebase Açıq Baza Probları (async wrapper `scan_keys(site, transport=..., timeout=...)` daxilində — thread içində şəbəkə I/O yoxdur!):**
     - Tapılan `*.firebaseio.com` / `*.firebasedatabase.app` hostlarına (maks `3` unikal host, `3s` timeout) `GET /.json?shallow=true` at; yalnız `200 OK` + non-null JSON obyekt gələndə top-level açar sayını qeyd edib **`CRITICAL`** işarələ (dəyərlər çəkilmir!).
     - Tapılan Firebase `projectId` üçün Firestore REST `GET /v1/projects/<id>/databases/(default)/documents?pageSize=1` passiv icazə yoxlaması; `200 OK` + sənəd strukturu gələndə dəyərləri RAM-da dərhal silib yalnız kolleksiya açıqlığını **`CRITICAL`** raporla.

2. **`backend/scanners/rls_scan.py` — JS-Table Fallback Genişlənməsi & Passiv Supabase Storage Bucket Analizi:**
   - OpenAPI `/rest/v1/` bağlı olduğu hallarda JS bundle-lardan `.from("table")` / `.from('table')` / `/rest/v1/<table>` referanslarının tam çıxarılması və maks **`15`** həssas cədvələ paralel `GET ?select=*&limit=1` yoxlaması.
   - **Storage Bucket Enumerasiyası:** `GET https://<ref>.supabase.co/storage/v1/bucket` (`apikey` + `Bearer <anon>`) — fayl endirmədən siyahılanan və `public: true` olan `invoices`, `kyc`, `documents`, `backups`, `uploads`, `private`, `receipts` kimi həssas bucket-ları `HIGH`/`CRITICAL` raporla.

3. **`backend/scanners/sourcemap_scan.py` — İstifadəçi `src/` Xəritələmə Təkmilləşdirməsi:**
   - `64 KB` Range/prefix oxunuşunda `"sources"` massivini analiz et; vendor-only map-ları ələməyə davam et, açıq istifadəçi mənbə faylları tapıldıqda dəqiq fayl sayını və 3–5 nümunə yolu (məs: `src/pages/Billing.tsx`) `evidence`-ə yaz.

4. **DoD & Yoxlama:** Hər yeni provayder, entropiya filtri, Gemini-vs-Maps FP, mock Firebase RTDB/Firestore və Supabase Storage testi yaşıl; 20 real URL sınağında real `Critical/High` aşkarlanma artımı təsdiqlənib.
   ```bash
   backend/.venv/bin/python -m unittest backend/tests/test_security.py -v
   git add backend/ && git commit -m "week3-day3: 18+ entropy/context secret engine, firebase rtdb/firestore, supabase storage scan" && git push origin main
   ```

---

### GÜN 5 (Cümə) — SQLite Miqrasiyası, HMAC-İmzalı `/api/report`, Canlı SVG Badge, `ALERT_WEBHOOK_URL`, LRU Keş & `--batch-triage` CLI

1. **`backend/database.py` — İdempotent Sxem Miqrasiyaları & Admin CLI:**
   - Əvvəl `python backend/database.py --backup` al.
   - `scans` cədvəlinə `errors_json TEXT NOT NULL DEFAULT '[]'` və `rescan_count INTEGER NOT NULL DEFAULT 0` sütunları (`PRAGMA table_info` idempotent miqrasiya).
   - `unlock_requests` cədvəlinə `status TEXT NOT NULL DEFAULT 'queued'`, `payment_ref TEXT`, `unlocked_at TEXT`.
   - Yeni funksiyalar: `get_scan_report_by_id(scan_id)`, `get_latest_host_summary(hostname, max_age_days=7)`, `list_unlock_requests(limit=50)`, `mark_unlock_paid(scan_id, email, payment_ref)`.
   - CLI rejimlər: `--list-unlocks`, `--mint-report-token <scan_id> --days 30`, `--aggregate-stats`.

2. **`backend/main.py` — İmzalı Hesabat API, Canlı SVG Badge, Webhook & Viral Trafik Qorunması:**
   - **Stateless HMAC-SHA256 Token:** Format `<exp_unix>.<scope>.<hmac_hex>`, imza açarı `REPORT_SIGNING_SECRET`, doğrulama `hmac.compare_digest`.
   - `GET /api/scan/{scan_id}`: Həmişə `_redact_report_for_paywall(report)` qaytarır (`60/saat` IP limit, `404` yoxdursa).
   - `GET /api/report/{scan_id}?token=...`: Token və `exp` keçərlidirsə açılmış tam `ScanReport` (`403` səhv/bitmiş token, `30/saat` limit, `Cache-Control: private, no-store`).
   - `GET /api/badge/{hostname}.svg`: Son 7 gündə həmin hostda `critical == 0 && high == 0` skan varsa `< 2 KB` yaşıl `"Protected by KeyHound"` SVG, əks halda neytral `"Scanned by KeyHound"` SVG (`Cache-Control: public, max-age=3600`, SVG XSS-ə qarşı hostname strict regex/escape!).
   - **`ALERT_WEBHOOK_URL` Aktivləşdirmə:** `POST /api/unlock-request` uğurlu olanda `asyncio.create_task` ilə Telegram/Discord-a `4.0s` timeout-lu Zero-PII bildiriş (`scan_id`, `host`, `C/H/M/I`, `u***@domain.com`).
   - **Trafik Davamlılığı:** `_SEMAPHORE_QUEUE_TIMEOUT_SECONDS = 12.0` + `90s` in-memory LRU TTL URL skan keşi (`OrderedDict`, maks `256` giriş; `canonical_url` açarı).
   - **Railway Production:** `REPORT_SIGNING_SECRET`, `ALERT_WEBHOOK_URL`, `ENABLE_DOCS=false`, startup log-da `database_persistent=yes` təsdiqi; `api.keyhound.dev` custom domain CNAME target-ini `HANDOFF.md`-ə yaz və `ALLOWED_ORIGINS`-ə `https://keyhound.dev,https://www.keyhound.dev` əlavə et.

3. **`backend/main.py --batch-triage <urls_file> --concurrency 3`:**
   - 50–100 namizəd URL-i avtomatik skan edib terminala/fayla **yalnız `Critical` və ya `High` tapılan saytları**, risk sayını və hazır `https://keyhound.dev/scan/scn_...` linkini çıxaran CLI kəşfiyyat aləti (Cavidin snayper DM-ləri üçün).

4. **DoD & Yoxlama:** `75+` test yaşıl; `50` real AI saytında `0` HTTP 500, orta latency `< 6s`, **`>= 18–25%` real `Critical/High` tapıntı**; canlı Telegram bildirişi və `--mint-report-token` `/api/report/{id}` `200 OK` təsdiqlənib.
   ```bash
   backend/.venv/bin/python -m unittest backend/tests/test_security.py -v
   backend/.venv/bin/python backend/main.py --batch-triage test_urls.txt --concurrency 3
   ```

---

## HƏFTƏ 4 — API/CORS-Reflection Detektoru, Re-Scan Diff Mühərriki, Kriptoqrafik Ödəniş Webhook-u & Resend Çatdırılma

### GÜN 1 (Bazar ertəsi) — Passiv GraphQL/OpenAPI & CORS Origin-Reflection Detektorları + "Before vs After" Re-Scan Diff API

1. **`backend/scanners/headers_scan.py` & `backend/fetcher.py`:**
   - Passiv `Origin: https://keyhound.dev` probe başlığı ilə **Credentialed CORS Origin Reflection** yoxlaması (`Access-Control-Allow-Origin: https://keyhound.dev` + `Access-Control-Allow-Credentials: true` → **`CRITICAL`**!).
   - JS bundle-da `/graphql` və ya API bazası aşkarlandıqda yalnız passiv `GET /api/graphql?query={__typename}` (introspection/open endpoint) və açıq `GET /openapi.json` / `GET /swagger.json` struktur doğrulaması (HTML `200` fallback-ları qəti rədd edilir).

2. **`backend/main.py` & `backend/schemas.py` — `POST /api/report/{scan_id}/rescan?token=...`:**
   - `$19` alıcıya 90s LRU keşini keçərək **`3` dəfəyə qədər** pulsuz düzəliş təsdiq skanı haqqı (`scans.rescan_count < 3`).
   - Tapıntı fingerprint-ləri üzrə əvvəlki hesabatla müqayisəli delta cavab: `{ new_report, resolved_ids, remaining_ids, newly_introduced_ids, rescans_left }`.

3. **DoD & Yoxlama:** CORS reflection, GraphQL/OpenAPI SPA FP və Re-scan delta unit testləri yaşıl + Railway deploy.

---

### GÜN 3 (Çərşənbə) — Polar.sh / Lemon Squeezy HMAC Ödəniş Webhook-u & İdempotent `orders` Mühərriki

1. **`backend/database.py` — `orders` Cədvəli:**
   - `order_id PRIMARY KEY`, `provider`, `tier` (`single_19` | `agency_49`), `credits_remaining`, `scan_id`, `customer_email`, `amount_cents`, `currency`, `report_token_exp`, `email_sent_at`, `created_at` + `UNIQUE(provider, order_id)` idempotency indeksi.

2. **`backend/main.py` — `POST /api/webhook/payment` & `POST /api/checkout/verify-session`:**
   - Raw request body üzərində **Polar.sh** (Standard Webhooks HMAC-SHA256 + `<= 300s` timestamp replay qorunması) və **Lemon Squeezy** (`X-Signature` HMAC-SHA256) doğrulaması (`hmac.compare_digest`, saxta sorğu `401`, duplicate `order_id` → `200 OK` no-op!).
   - Təsdiqlənmiş ödənişdə: `orders` yazılır, `unlock_requests.status = 'paid'` yenilənir, `30` günlük imzalı `report_token` kəsilir, Telegram/Discord-a `NEW SALE ($19/$49)` bildirişi düşür.
   - `POST /api/checkout/verify-session`: Ödənişdən qayıdan müştəriyə yalnız backend-də təsdiqlənmiş `checkout_id`/`order_id` qarşılığında imzalı `report_token` qaytarır (anti-tampering).

3. **DoD & Yoxlama:** Replay/tamper/duplicate-webhook və `verify-session` testləri yaşıl; sandbox ödəniş tam dövr edir.

---

### GÜN 5 (Cümə) — Resend Transactional HTML Hesabat Göndərişi (`$0` Tier) & İlk 100-Skan Canlı Auditi

1. **`backend/main.py` — Resend HTTP API (`httpx.AsyncClient`, ağır SDK yoxdur):**
   - `POST https://api.resend.com/emails` (`from: KeyHound Security <reports@keyhound.dev>`) — ödəniş təsdiqlənən saniyə müştəriyə qaranlıq-rejim HTML + plain-text hesabat linki emaili (`https://keyhound.dev/report/{scan_id}?token=...`), `2x` exponential retry və `orders.email_sent_at` qeydi.

2. **İlk 100 Real Skanın Canlı Keyfiyyət Auditi:**
   - `scans.errors_json` və modul çıxışlarını analiz edib WAF/timeout/edge-case qaynaqlı false-positive və `partial` nisbətini minimuma endir.

3. **DoD & Yoxlama:** Sandbox/real ödənişdən `< 10s` sonra `reports@keyhound.dev` emaili düşür və `/report/{id}?token=` açılır.

---

## HƏFTƏ 5 — Yüksək Yük Stabilliyi, Admin Telemetriya, `$49` Multi-Credit API & 500-App Tədqiqat İxracı

### GÜN 1 (Bazar ertəsi) — `GET /api/admin/stats`, `$49` 5-Kreditlik B2B Paket & 50-Paralel Stress Testi

1. **`GET /api/admin/stats` (`X-Admin-Key` + `hmac.compare_digest`, Zero-PII):** Ümumi skan, `p50/p95` ms, modul üzrə tapıntı paylanması, LRU keş hit-rate, Unlock CTR, `$19`/`$49` gəlir cəmi, cari proses RSS RAM (MB).
2. **`POST /api/credits/redeem`:** `$49` 5-Audit Builder/Agency paketi üçün atomik `UPDATE orders SET credits_remaining = credits_remaining - 1 WHERE credits_remaining > 0` transaksiyası ilə yeni `scan_id`-ni dərhal açan API.
3. **`backend/main.py --stress-test`:** 50 paralel sorğu altında SQLite WAL `busy_timeout`, DNS keş və RAM (`< 380 MB` pik) profilinin təsdiqi; ağır JS buffer-lərinin `del` ilə dərhal azad edilməsi.
4. **DoD & Yoxlama:** 50 paralel sorğuda `0` HTTP 500, `0` SQLite lock xətası, RAM `< 380 MB`.

---

### GÜN 3 (Çərşənbə) — Product Hunt & Viral Reddit Hücumu Günü: WAF Müdafiəsi & Canlı Hotfix Növbətçiliyi

1. Cloudflare Bot Fight / Vercel Attack Mode qaytaran saytlarda saxta `"No Leaks"` əvəzinə dəqiq `"WAF / Bot Challenge Blocked Passive Inspection"` diaqnostikasının qaytarılması.
2. Viral trafikdə çıxan sub-path tətbiqlər, beynəlxalq IDN domenlər və qeyri-standart bundler edge-case-ləri üzrə isti-isti hotfix + deploy.
3. **DoD & Yoxlama:** Launch günü uptime `>= 99.8%`, `0` crash, `503` nisbəti `< 1%`.

---

### GÜN 5 (Cümə) — *"State of Vibe-Coded App Security"* 500+ Saytlıq Anonim Araşdırma Generatoru

1. **`backend/database.py --export-research-report`:** 500+ real skandan **sıfır domen/PII/secret** sızdırmadan dəqiq statistik JSON/Markdown hesabat (stack üzrə zəiflik faizləri, açıq RLS %, top 5 sızan açar kateqoriyası, `.js.map` %, orta düzəliş vaxtı).
2. **DoD & Yoxlama:** Hesabatda `0` URL/email/secret var; rəqəmlər Cavidin viral postu üçün hazırdır.

---

## HƏFTƏ 6 — `$19/ay` MRR `"24/7 Deploy Leak Guard"` Avtomatik Monitorinq & Drift Mühərriki

### GÜN 1 (Bazar ertəsi) — `monitored_targets`, Şifrəsiz HMAC Magic-Link Auth & Abunəlik Webhook-ları

1. **`backend/database.py`:** `monitored_targets` (`id`, `owner_email`, `target_url`, `subscription_id`, `status`, `deploy_hook_token`, `baseline_fingerprints_json`, `last_scanned_at`, `alert_webhook_url`).
2. **`backend/main.py`:** `POST /api/auth/magic-link` + `GET /api/auth/verify` (`HttpOnly; Secure; SameSite=Lax` HMAC cookie sessiyası), `GET/POST/DELETE /api/monitor/targets`, Polar/LS `subscription.created` / `subscription.updated` / `subscription.canceled` emalı.
3. **DoD & Yoxlama:** Magic-link giriş, abunəlik lifecycle və CRUD testləri `100%` yaşıl.

---

### GÜN 3 (Çərşənbə) — Vercel / GitHub Deploy Webhook Trigger-i & Yüngül Asinxron Həftəlik Scheduler

1. **`POST /api/webhook/deploy/{deploy_hook_token}`:** Hər yeni deploy bitəndə passiv skanı işə salan endpoint (`10 skan / gün / hədəf` rate-limit, SSRF qorunması tam aktiv).
2. FastAPI `lifespan` daxilində əlavə Redis/Celery olmadan `asyncio` arxa-plan döngəsi — yalnız boş semaphore slotu olanda həftəlik vaxtı çatmış aktiv hədəfləri skan edir.
3. **DoD & Yoxlama:** Deploy webhook və scheduler canlı trafiki bloklamadan skanı tamamlayır.

---

### GÜN 5 (Cümə) — Sıfır-Spam Fingerprint Drift/Diff Həyəcan Mühərriki

1. Yeni skanın tapıntı SHA-256 izlərini `baseline_fingerprints_json` ilə tutuşdur:
   - **Eyni qalan tapıntılar:** `0` spam email.
   - **Yeni `Critical`/`High` regression:** `< 15s`-də Resend Email + istifadəçinin Slack/Discord/Telegram webhook-una təcili həyəcan.
   - **Bağlanmış zəifliklər:** `RESOLVED` bildirişi və baseline avtomatik yenilənməsi.
2. **DoD & Yoxlama:** Drift/no-spam E2E testi və 6-həftəlik yekun backend sağlamlıq hesabatı `HANDOFF.md`-də.
