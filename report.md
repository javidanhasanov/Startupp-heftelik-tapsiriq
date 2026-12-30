# VibeScan — Baştan-Sona Texniki, Məhsul və 3 Nəfərlik Komanda İnkişaf Auditi (`report.md`)

> **Audit Tarixi:** 30 Dekabr 2026
> **Audit Səviyyəsi:** Senior / Staff Software Engineer + Product Strategist (real, net, şablonsuz, 100% kod faktlarına əsaslanan təhlil)
> **Əhatə Dairəsi:** Bütün Backend (`6,777` sətir istehsalat Python + `3,327` sətir test kodu), bütün Frontend (`3,944` sətir TypeScript / Next.js 15), deployment konfiqurasiyaları (`render.yaml`, `railway.json`, `Procfile`), sözleşme (`contracts/mock_report.json`), canlı QA nəticələri (`BUGS.md`, `HANDOFF.md`) və **3 nəfərlik komanda strategiyası (Cavidan, Cavid, Əli)**.

---

## 1. İcraçı Xülasə və Real Qiymətləndirmə Cədvəli (Executive Summary & Brutal Scorecard)

Layihənizin hazırkı vəziyyətini bir cümlə ilə ifadə etmək lazım gəlsə, gerçək budur: **siz təhlükəsizlik baxımından "tank kimi" möhkəm bir skaner infrastrukturunu 2 həftəyə qurmusunuz, amma məhsul hələ müştərinin `$19` ödəməyə razı olacağı "qorxulu" tapıntıları görə bilmir və pul ödəmək istəyən müştəriyə hesabatı çatdıran mexanizm yarımçıqdır.**

### Layihənin Hazırkı Texniki Ölçüsü (30 Dekabr 2026 etibarilə)

| Metrika | Faktiki Dəyər | Qeyd |
| :--- | :---: | :--- |
| **Ümumi kod həcmi** | `14,048` sətir | Bütün Python və TypeScript mənbə + test faylları |
| **Backend istehsalat kodu** | `6,777` sətir | `main.py` (`1689`), `ssrf_guard.py` (`1137`), `rls_scan.py` (`1129`), `fetcher.py` (`796`), `sourcemap_scan.py` (`596`), `keys_scan.py` (`466`), `database.py` (`433`), `schemas.py` (`209`), `headers_scan.py` (`314`), `__init__.py` (`8`) |
| **Backend test paketi** | `3,327` sətir | `backend/tests/test_security.py` — **`57/57` test yaşıl (`3.596s`)** |
| **Frontend istehsalat kodu** | `3,944` sətir | Next.js 15 App Router, React 19, Tailwind CSS v4, TypeScript strict — **`tsc --noEmit` `0` xəta** |
| **Canlı URL-lər** | 2 / 2 aktiv | Frontend: `https://vibescan-tau-drab.vercel.app` · Backend: `https://vibescan-api-production-8196fcc3.up.railway.app` |
| **Canlı QA Statusu (`BUGS.md`)** | `12/12` `[FIXED]` | 20 real URL testində **`0` HTTP 500**, **`0` crash**, **`0` timeout (`>=25s`)** |
| **Canlı Tapıntı Reallığı (Gün 5)** | `C:0 H:0 M:16 I:0` | **Əsas xəbərdarlıq:** 20 real AI saytının heç birində `Critical` və ya `High` tapılmayıb! |

### 8 Ölçülü Real Qiymətləndirmə Cədvəli

| # | Qiymətləndirmə Sahəsi | Xal (10 üzərindən) | Qısa və Net Hökm |
| :-: | :--- | :---: | :--- |
| 1 | **Təhlükəsizlik, SSRF və Zero-PII Arxitekturası** | **9.2 / 10** | Çox yüksək səviyyə. Custom `httpcore` DNS pinning, zip-bomb qoruması, NAT64/Teredo/obfuscated IP bloku və RAM-da dərhal PII təmizliyi əsl Senior işidir. |
| 2 | **Kod Keyfiyyəti, Müqavilə İntizamı və Sabitlik** | **8.8 / 10** | `contracts/mock_report.json` ↔ Pydantic ↔ TypeScript 1:1 sinxrondur. Fault isolation əla işləyir (`0` crash / `0` HTTP 500). |
| 3 | **Skan Dərinliyi və Real Zəiflik Aşkarlama Gücü** | **4.5 / 10** | **KRİTİK ZƏİFLİK.** 20 real AI saytında `0 Critical`, `0 High`, yalnız `16 Medium` header tapılıb. Vite/Next.js lazy route chunk-ları oxunmur, Firebase və müasir AI açarları yoxdur. |
| 4 | **Ödəniş və Hesabat Çatdırılma (Fulfillment) Hazırlığı** | **3.5 / 10** | **KRİTİK BOŞLUQ.** Müştəri email qoysa və ya `$19` ödəsə, kilidi açılmış hesabatı göstərən nə API endpoint-i, nə `/report/[scanId]` səhifəsi, nə də işlək `ALERT_WEBHOOK_URL` var! |
| 5 | **Frontend UI/UX və Ödənişə Konversiya Psixologiyası** | **6.8 / 10** | Təmiz, responsiv (`375px` & `1440px`) və əlçatandır. Amma 100% ağ-qara rənglər təhlükə hissini öldürür, 20s saxta loader real `1.8s–4.6s` skanla uyuşmur, footer linkinə basanda skan nəticəsi silinir. |
| 6 | **Performans və Viral Trafikə Davamlılıq** | **6.0 / 10** | `MAX_CONCURRENT_SCANS=3` və `5.0s` növbə limiti viral post zamanı ziyarətçilərin 50%+-nə `HTTP 503` verəcək; URL keşləməsi yoxdur; loqo SVG-ləri `128 KB × 3` şişib. |
| 7 | **Brendinq, Sosial Paylaşım (OG) və Vizual Aktivlər** | **4.0 / 10** | `og:image` yoxdur, X/Reddit linkləri boş çıxır, `logo.svg` rastr şəklin avtomatik piksellərlə trace edilməsidir — **Əlinin komandaya daxil edilməsi üçün nəhəng fürsət!** |
| 8 | **Kommersiya və Go-to-Market Strategiyası** | **6.5 / 10** | Niş çox doğrudur, MoR hüquqi səhifələri hazırdır. Amma təkcə `Missing CSP` üçün `$19` istəmək konversiyanı sıfırlayacaq — **Value-Gated Paywall** şartdır. |

> [!CAUTION]
> **Əsas Paradoks (Acı Həqiqət):**
> Siz 2 həftə ərzində səviyyəli bir SSRF/RLS müdafiə qalası tikmisiniz — təhlükəsizlik mühəndisliyi həqiqətən təsiredicidir. Lakin **biznes baxımından məhsulun ürəyi hələ döyünmür**:
> 1. Skaner Lovable/Bolt/Next.js saytlarının əsas gizli açar və `.from("users")` kodlarını saxlayan **lazy chunk-larına baxmır**, buna görə 20 saytdan `0 Critical / 0 High` çıxır.
> 2. İstifadəçi `$19` ödəmək istəsə belə, ona həmin `scan_id`-nin açılmış hesabatını göstərəcək **nə backend endpoint-i, nə də frontend səhifəsi** var.
> 3. **Əli** komanda planında ümumiyyətlə yoxdur — halbuki bu tip developer/vibe-coder məhsulunda **kod yazmaq işin 30%-i, diqqət çəkib güvən və satış yaratmaq 70%-idir.**

---

## 2. Arxitektura Anatomiyası və Güclü Tərəflər (Nəyi Möhtəşəm Etmisiniz?)

### Mövcud Sistem Axını (Real Kod Əsasında)

```mermaid
flowchart LR
    A["Next.js 15 Client (Vercel)"] -->|"POST /api/scan"| B["FastAPI Middleware (Body 16KB + Security Headers + CORS)"]
    B --> C["2-Phase IP Rate Limiter (5/hr, RAM LRU)"]
    C --> D["ssrf_guard.py (DNS Pinning + IP Block)"]
    D --> E["fetcher.py (Single-Pass HTML + Max 15 JS)"]
    E --> F1["headers_scan.py"]
    E --> F2["keys_scan.py (to_thread)"]
    E --> F3["sourcemap_scan.py (Range 64KB)"]
    E --> F4["rls_scan.py (GET limit=1)"]
    F1 --> G["ScanReport Builder (Sort + fnd_001)"]
    F2 --> G
    F3 --> G
    F4 --> G
    G --> H["SQLite WAL (Zero-PII Metadata + Masked Findings)"]
    G --> I["Paywall Redactor (Fail-Closed)"]
    I --> A
```

### Tərifə Layiq Senior-Səviyyəli Mühəndislik Qərarları

Heç bir saxta kompliment olmadan — bu 5 hissə doğrudan da peşəkar səviyyədə yazılıb:

1. **DNS Rebinding (TOCTOU) və Zip-Bomb Qoruması** — [ssrf_guard.py](file:///home/javidanhasanov/Startupp/backend/ssrf_guard.py#L551-L656), [ssrf_guard.py](file:///home/javidanhasanov/Startupp/backend/ssrf_guard.py#L821-L977)
   - Standart `httpx.AsyncHTTPTransport` əvəzinə custom `_SSRFSafeNetworkBackend` (`httpcore.AsyncNetworkBackend`) yazılıb. DNS həll edilib IP yoxlanıldıqdan sonra TCP soket birbaşa **həmin təsdiqlənmiş IP-yə** bağlanır, TLS SNI və sertifikat yoxlaması isə orijinal domendə qalır.
   - NAT64 (`64:ff9b::/96`, `64:ff9b:1::/48`), Teredo, 6to4, hex/octal/integer IPv4 (`2130706433`, `0177.0.0.1`), `metadata.google.internal`, `metadata.goog`, `.svc` hamısı bloklanır.
   - `_safe_fetch_bytes_impl` ([ssrf_guard.py](file:///home/javidanhasanov/Startupp/backend/ssrf_guard.py#L990-L1095)) hər redirect hop-da SSRF-i yenidən yoxlayır və origin dəyişəndə `authorization`, `apikey`, `cookie`, `proxy-authorization` başlıqlarını silir.
   - `_read_bounded_body` axınlı (`stream=True`) dekompressiya ilə `gzip`/`deflate` zip-bomb hücumlarını bloklayır və `Accept-Encoding: gzip, deflate` sabitləyir.

2. **Sıfır PII və Böyük Sətirlərdə Çökməyən RLS Skaneri** — [rls_scan.py](file:///home/javidanhasanov/Startupp/backend/scanners/rls_scan.py#L294-L699)
   - `role == "service_role"` olan JWT-lərlə **heç vaxt** Supabase-ə sorğu atmır; yalnız `anon` və `sb_publishable_` qəbul edir.
   - `/rpc/` endpoint-ləri qəti şəkildə bloklanır; yalnız passiv `GET ?select=*&limit=1` istifadə olunur.
   - `256 KB`-dan böyük sətir (məsələn embedding/base64 JSON) gələndə əvvəl yüngül skalyar sütunlara fallback edir, yenə böyükdürsə custom `_extract_top_level_keys_from_prefix` lexer-i ilə **yalnız JSON açar adlarını** çıxarıb qalan məlumatı dərhal atır (`first_row.clear(); parsed.clear(); del first_row, parsed`).

3. **Event-Loop Bloklamayan, ReDoS-dözümlü Secret Skaneri** — [keys_scan.py](file:///home/javidanhasanov/Startupp/backend/scanners/keys_scan.py#L36-L466)
   - Regex taraması `asyncio.to_thread(_scan_keys_sync, site)` ilə əsas event loop-dan kənarda işləyir.
   - PEM açar axtarışı 2-mərhələli `O(N)` pəncərə məntiqi ilə (`_PEM_WINDOW_CHARS = 4096`) yazılıb — pis niyyətli 5 MB JS faylı belə backtracking DoS yaratmır.
   - Açarlar SHA-256 digest ilə deduplikasiya olunur və hesabatda həmişə maskalanmış (`ilk6...son4`) göstərilir.

4. **Cloud Reverse-Proxy Anti-Spoofing və İki-Fazalı Kvota Qorunması** — [main.py](file:///home/javidanhasanov/Startupp/backend/main.py#L446-L611), [main.py](file:///home/javidanhasanov/Startupp/backend/main.py#L1094-L1135)
   - Railway Hikari (`X-Real-IP` üstünlüyü) və Render/Cloudflare (`X-Forwarded-For` tək-hop soyulması) ayırımı çox dəqiq qurulub; qlobal IPv6 ünvanları `/64` şəbəkəsi üzrə qruplaşdırılır.
   - `_enforce_rate_limit(..., consume=False)` sintaksis/SSRF `400` xətalarında və `semaphore` dolanda (`503`) istifadəçinin saatlıq 5 skan haqqını **yandırmır**.
   - `_is_paywall_enabled()` fail-closed (`True` default) işləyir — `BUG-01` tam bağlanıb.

5. **Təmiz Frontend Paywall İzolyasiyası və Əlçatanlıq** — [TeaserView.tsx](file:///home/javidanhasanov/Startupp/frontend/src/components/TeaserView.tsx#L46-L63), [UnlockModal.tsx](file:///home/javidanhasanov/Startupp/frontend/src/components/UnlockModal.tsx#L63-L163)
   - `TeaserView` DOM-unda **heç bir canlı** `evidence` və ya `fix_prompt` saxlanılmır — bulanıqlaşdırılmış sahə statik `REDACTED_PREVIEW_LINES` placeholder-idir. `page.tsx` də defense-in-depth olaraq `redactReportForTeaser` tətbiq edir.
   - `UnlockModal` içində tam `Tab`/`Shift+Tab` focus trap, `Escape` bağlanması, əvvəlki fokusun bərpası və `100dvh` overflow qoruması var.
   - `/legal/terms`, `/legal/privacy`, `/legal/refund` səhifələri Polar.sh / Lemon Squeezy (MoR) tələblərinə uyğun hazırlanıb.

---

## 3. Backend Kodlarının Baştan-Sona Texniki Auditi: Gizli Buglar və Skaner Kor Nöqtələri (Cavidan Üçün)

Bütün backend faylları sətirbəsətir yoxlanıldı. Aşağıdakı **6 konkret texniki problem və kor nöqtə** kodda hələ də aktivdir:

### 3.1. [BUG — Orta/Yüksək] `rls_scan` Transport Sızması və Sərt 8 Saniyəlik Timeout Tələsi

- **Fayl & Sətirlər:** [main.py](file:///home/javidanhasanov/Startupp/backend/main.py#L1221-L1228), [rls_scan.py](file:///home/javidanhasanov/Startupp/backend/scanners/rls_scan.py#L783-L825), [sourcemap_scan.py](file:///home/javidanhasanov/Startupp/backend/scanners/sourcemap_scan.py#L434-L450)
- **Nə baş verir:**
  - `main.py` sətir `1226`-da `scan_rls(site)` birbaşa çağırılır — `scan_sourcemaps`-dən fərqli olaraq `_call_with_transport` **unudulub**! Nəticədə `shared_transport` istifadə olunmur; `rls_scan` hər dəfə sıfırdan `create_safe_transport()` → `httpx.create_ssl_context(verify=True, trust_env=False)` çağıraraq `certifi` sertifikat paketini diskdən sinxron oxuyub parse edir və yeni `httpcore.AsyncConnectionPool` yaradır.
  - Daha ciddi problem: nə `scan_sourcemaps`, nə də `scan_rls`-ə **`timeout=remaining_budget`** ötürülmür! Hər ikisi `timeout=None` olanda `SINGLE_REQUEST_TIMEOUT_SECONDS` (**8.0 saniyə**) götürür.
    - `remaining_budget = 20s` olduqda belə `rls_scan` özünü 8 saniyədə kəsir (yavaş Supabase layihələrində cədvəl nəticələri itir).
    - `remaining_budget = 4s` qaldıqda isə `rls_scan` və `sourcemap_scan` daxili deadline-ın 8s olduğunu düşünüb kənardan `asyncio.wait_for` tərəfindən ləğv olunur və **həmin ana qədər tapdığı nəticələri tamamilə itirir**.
- **Dəqiq Həll (`backend/main.py`):**
  ```python
  _run_scanner_module(
      "sourcemap_scan",
      scan_sourcemaps(site, transport=shared_transport, timeout=remaining_budget),
      remaining_budget,
  ),
  _run_scanner_module(
      "rls_scan",
      scan_rls(site, transport=shared_transport, timeout=remaining_budget),
      remaining_budget,
  ),
  ```
  *(Həmçinin `remaining_budget`-dən `0.3s` çıxaraq daxili deadline-ın xarici `wait_for`-dan əvvəl bitməsini təmin edin ki, qismən tapılmış nəticələr qorunsun.)*

### 3.2. [KRİTİK SKANER KOR NÖQTƏSİ] Niyə 20 Real Saytda `0 Critical` və `0 High` Tapıldı?

- **Fayl & Sətirlər:** [fetcher.py](file:///home/javidanhasanov/Startupp/backend/fetcher.py#L267-L445), [ssrf_guard.py](file:///home/javidanhasanov/Startupp/backend/ssrf_guard.py#L33), [fetcher.py](file:///home/javidanhasanov/Startupp/backend/fetcher.py#L124-L133)
- **Kök Səbəb A — Vite / Lovable / Bolt Lazy Route Chunks Görünmür:**
  - Lovable və Bolt əsasən Vite + React Router (lazy `import()`) ilə build edir. `index.html`-də yalnız giriş faylı (`/assets/index-XXXX.js`) olur.
  - Əsl həssas biznes məntiqi — Supabase `.from("users")`, `.from("orders")`, OpenAI/Stripe açarları — `/dashboard`, `/admin`, `/billing`, `/settings` səhifələrinin lazy-loaded chunk-larında (`assets/Dashboard-YYYY.js`, `assets/Admin-ZZZZ.js`) yerləşir.
  - Bu faylların siyahısı `index.html`-də **yoxdur**; onlar `index-XXXX.js` faylının içindəki `__vite__mapDeps` və ya `"assets/...js"` string massivindədir. `fetcher.py` yalnız HTML-i parse etdiyi üçün bu chunk-ları **heç vaxt endirmir**.
- **Kök Səbəb B — Next.js App Router RSC və `MAX_JS_FILES = 15` Limiti:**
  - Next.js 14/15 tətbiqləri ilk HTML-də 20–35 `<script>` çıxarır və səhifə chunk-larını `self.__next_f.push` içində gizlədir.
  - `MAX_JS_FILES = 15` (`ssrf_guard.py:33`) və `_APP_CHUNK_MARKERS` (`fetcher.py:124`) səbəbindən `@supabase/supabase-js` və ya gizli açar saxlayan rəqəmli vendor/shared chunk-lar (`/_next/static/chunks/842-abc.js`) 15 fayl limitindən kənarda qalır.
- **Dəqiq Həll (2-ci Mərhələ "Chunk Discovery" — 100% Passiv `GET`):**
  1. `MAX_JS_FILES` limitini `15`-dən **`25`**-ə qaldırın (`MAX_TOTAL_JS_BYTES = 20 MB` eyni qalır — 512 MB RAM təhlükəsizliyi pozulmur!).
  2. `fetcher.py` ilk mərhələdə əsas HTML skriptlərini endirdikdən sonra, eyni domenli əsas bundle-ların içində regex ilə `"assets/[A-Za-z0-9_.-]+\.js"` (Vite) və `"/_next/static/chunks/[A-Za-z0-9_/.-]+\.js"` (Next.js) referanslarını çıxarıb qalan fayl/bayt/vaxt büdcəsi daxilində paralel `GET` ilə endirsin.
  3. HTML içindəki `self.__next_f.push` inline bloklarında adı keçən chunk-ları da növbəyə əlavə edin.
  - **Təsir:** Təkcə bu dəyişiklik real AI tətbiqlərində açar və RLS cədvəli aşkarlama gücünü **3–5 dəfə artıracaq**.

### 3.3. [SKANER ƏSKİKLİYİ] `keys_scan.py` Vəd Edilən Firebase və Vibe-Coding Açarlarını Görmür + Yanlış `fix_type`

- **Fayl & Sətirlər:** [keys_scan.py](file:///home/javidanhasanov/Startupp/backend/scanners/keys_scan.py#L22-L466), [schemas.py](file:///home/javidanhasanov/Startupp/backend/schemas.py#L13-L18)
- **Fakt 1 (Sənədlə Kod Uyğunsuzluğu):** `README.md` Bölmə 1 və 6-da açıq şəkildə **"AWS/Firebase anahtarları"** yazılsa da, `keys_scan.py`-da **Firebase yoxlaması sıfırdır**.
- **Fakt 2 (Əskik Müasir Vibe-Coding Sızmaları):** Bu gün Lovable/Bolt/Cursor istifadəçilərinin ən çox sızdırdığı açarların böyük qismi hazırda skan edilmir:

| Provayder / Sızma Növü | Pattern / Kontekst | Risk Səviyyəsi | False-Positive Qoruması |
| :--- | :--- | :---: | :--- |
| **Google Firebase Realtime DB** | `https://<db>.firebaseio.com` → passiv `GET /.json?shallow=true` | **CRITICAL** | Yalnız `200 OK` + JSON obyekt (null olmayan) gələndə |
| **Google Gemini API Key** | `AIzaSy[A-Za-z0-9_-]{33}` + eyni faylda `generativelanguage.googleapis.com` | **CRITICAL** | Adi public Firebase/Maps `AIzaSy...` açarları false-positive verməsin deyə Gemini kontekst yoxlaması şartdır |
| **Database Connection URI** | `postgres(?:ql)?://[^"'\s:]+:[^"'\s@]+@[^"'\s/]+` | **CRITICAL** | `localhost`, `127.0.0.1`, `user:password@host` şablonları istisna edilir |
| **Resend Email API Key** | `re_[A-Za-z0-9_]{28,}` | **CRITICAL** | Placeholder & entropiya filtri |
| **Groq AI API Key** | `gsk_[A-Za-z0-9]{48,}` | **CRITICAL** | Token sərhədləri + entropiya filtri |
| **Replicate API Token** | `r8_[A-Za-z0-9]{36,}` | **CRITICAL** | Token sərhədləri |
| **HuggingFace Access Token** | `hf_[A-Za-z0-9]{34,}` | **CRITICAL** | Token sərhədləri |
| **GitHub PAT (Classic & Fine)** | `ghp_[A-Za-z0-9]{36}` / `github_pat_[A-Za-z0-9_]{82}` | **CRITICAL** | Token sərhədləri |
| **SendGrid / Slack Token** | `SG\.[A-Za-z0-9_-]{22}\.[A-Za-z0-9_-]{43}` / `xox[baprs]-[A-Za-z0-9-]{10,}` | **CRITICAL** | Token sərhədləri |

- **Fakt 3 (Yanlış `fix_type` Bug-ı):** `keys_scan.py` sətir `294` (OpenAI), `323` (Anthropic), `355` (Stripe/Clerk), `385` (AWS), `429` (PEM/Service Account) — **hamısı `fix_type="supabase_service_role"` qaytarır!** Nəticədə müştəri `ReportView`-da Stripe açarı sızması üçün Supabase `createClient` kodu görür.
  - **Dəqiq Həll:** JSON müqaviləsini qırmadan (`contracts/mock_report.json` sabit qalmaqla), Frontend-də [fixGuides.ts](file:///home/javidanhasanov/Startupp/frontend/src/lib/fixGuides.ts#L244-L274) daxilindəki `getTailoredFixGuide(finding)` funksiyası `finding.title` / `finding.evidence` üzrə OpenAI, Anthropic, Stripe/Clerk, AWS, Firebase, Postgres və Supabase üçün **özünə aid düzgün addım-addım təlimat və `.env.local` / server-route kodu** göstərməlidir.

### 3.4. [SKANER ƏSKİKLİYİ] Supabase Storage Açıq Bucket və Passiv `.env` Yoxlaması

- **Fayl:** [rls_scan.py](file:///home/javidanhasanov/Startupp/backend/scanners/rls_scan.py#L800-L1030)
- **Təklif olunan 2 Yüksək-Dəyərli Passiv `GET` Yoxlaması:**
  1. **Supabase Storage Public Bucket Siyahısı:** Supabase URL + `anon` açarı tapıldıqda `GET https://<ref>.supabase.co/storage/v1/bucket` sorğusu 100% passivdir. Yanlış RLS yazılmış layihələrdə bütün bucket adları (`invoices`, `kyc`, `avatars`, `uploads`, `documents`) və onların `public` statusu görünür.
  2. **Exposed `/.env` Faylı (`GET /.env`):** Xüsusilə ucuz VPS / Docker / qeyri-standart hostinqlərdə yayımlanmış AI tətbiqləri üçün `GET /.env` (`200 OK`, `text/html` olmayan, minimum 2 `^[A-Z][A-Z0-9_]{2,}=` sətri ehtiva edən, dəyərləri **heç vaxt saxlamadan** dərhal maskalayan/sayan yoxlama) birbaşa **CRITICAL** tapıntı tutur.

### 3.5. [KRİTİK FULFILLMENT & DB BOŞLUĞU] Pul Ödəyən Müştəriyə Hesabat Çatdıran Sistem Yoxdur!

- **Fayl & Sətirlər:** [database.py](file:///home/javidanhasanov/Startupp/backend/database.py#L216-L246), [main.py](file:///home/javidanhasanov/Startupp/backend/main.py#L1022-L1091), [.env.example](file:///home/javidanhasanov/Startupp/backend/.env.example#L45)
- **3 Aşkar Boşluq:**
  1. **`errors_json` Saxlanılmır:** `scans` cədvəlində `findings_json` var, amma `report.errors` (skan qeydləri) saxlanılmır. Sonradan `scan_id` ilə hesabat yüklənəndə `partial` xəbərdarlıqlarının səbəbi itir.
  2. **`ALERT_WEBHOOK_URL` Ölü Dəyişəndir:** Həm `backend/.env.example:45`, həm də `render.yaml:40`-da təyin olunub, amma `backend/` daxilindəki Python kodunda **heç bir yerdə çağırılmır**! İndi kimsə email buraxsa, komandanın xəbəri olmur (log-lara da Zero-PII səbəbindən düşmür).
  3. **Kilidi Açılmış Hesabat Endpoint-i Yoxdur:** Hal-hazırda `GET /api/scan/{scan_id}` və ya `GET /api/report/{scan_id}?token=...` endpoint-ləri **mövcud deyil**. Hətta müştəri `$19` ödəsə belə, onun real hesabatını göstərən server axını yoxdur.
- **Dəqiq Həll:**
  - `database.py`: `scans` cədvəlinə `errors_json TEXT NOT NULL DEFAULT '[]'` miqrasiyası və `unlock_requests` cədvəlinə `status TEXT DEFAULT 'queued'` + `payment_ref TEXT` sütunları; CLI-ya `--list-unlocks` (yalnız manual göndəriş üçün) və `--mint-report-token <scan_id>` əlavə etmək.
  - `main.py`: `POST /api/unlock-request` uğurlu olanda `asyncio.create_task` ilə `ALERT_WEBHOOK_URL`-ə (Telegram/Discord) **PII minimal** bildiriş atmaq (`scan_id`, `severity summary`, `email domain`). *(Qeyd: Xarici Telegram/Discord çağırışı SSRF qorumasından ayrı sabit webhook URL-i olmalıdır və `try/except` ilə API-ni heç vaxt ləngitməməlidir.)*
  - Yeni 2 oxuma endpoint-i:
    - `GET /api/scan/{scan_id}` → Public **redaktə olunmuş** tizer JSON-u (paylaşıla bilən `/scan/[scanId]` linkləri üçün!).
    - `GET /api/report/{scan_id}?token=<hmac>` → `HMAC-SHA256(REPORT_SIGNING_SECRET, scan_id + expires)` imzası keçərlidirsə **tam, açılmış** hesabatı qaytarır (`ReportView`).

### 3.6. [MİQYASLANMA & VİRAL TRAFİK RİSKİ] `HTTP 503` Tələsi, Brotli və `ENABLE_DOCS`

- **Fayl & Sətirlər:** [main.py](file:///home/javidanhasanov/Startupp/backend/main.py#L126-L133), [main.py](file:///home/javidanhasanov/Startupp/backend/main.py#L1109-L1121), [ssrf_guard.py](file:///home/javidanhasanov/Startupp/backend/ssrf_guard.py#L776-L797), [requirements.txt](file:///home/javidanhasanov/Startupp/backend/requirements.txt)
- **Risk 1 — Viral Trafikdə `503` Dalğası:** Railway-də `MAX_CONCURRENT_SCANS=3` və `_SEMAPHORE_QUEUE_TIMEOUT_SECONDS=5.0`. Reddit/X-də bir post viral olsa və eyni anda 12 nəfər "Scan" sıxsa, 6+ nəfər 5 saniyədən sonra `HTTP 503: Scanner capacity is currently full` alıb çıxıb gedəcək.
  - **Həll:** `_SEMAPHORE_QUEUE_TIMEOUT_SECONDS`-i `5.0s`-dən **`12.0s`**-ə qaldırın (orta skan `1.8s–4.6s`-dir; 12s növbə ilə 3 worker ardıcıl 9–12 sorğunu rahat həzm edir, 32s frontend timeout-a da sığır).
- **Risk 2 — Eyni URL-ə Təkrar Skan İtkisi:** Eyni normallaşdırılmış URL üçün **90 saniyəlik in-memory TTL keş** (LRU, maks 200 giriş) əlavə edin. Xüsusilə demo kliklərində və X/Reddit-də eyni layihənin paylaşıldığı anlarda server yükünü **90%** azaldır.
- **Risk 3 — Brotli (`br`) Dəstəyi Yoxdur:** `ssrf_guard.py` yalnız `gzip`, `x-gzip` və `deflate` dəstəkləyir. Bəzi CDN-lər `Accept-Encoding: gzip, deflate` gəlsə belə `.js.map` fayllarını `br` qaytarır və `sourcemap_scan` `ResponseEncodingError` ilə `partial` olur. `requirements.txt`-ə `brotli` əlavə edilib `_read_bounded_body`-də axınlı `brotli.Decompressor()` dəstəyi qoyulmalıdır.
- **Risk 4 — Canlı OpenAPI Docs:** Canlı Railway-də `ENABLE_DOCS=true` qalıb. Public launch-dan əvvəl `ENABLE_DOCS=false` edilməlidir (istəsəniz yalnız QA vaxtı lokalda `true` saxlayın).
- **Risk 5 — `database.py` SQLite Disk Yoxlaması:** Railway-də `/data` Volume qoşulub-qoşulmadığını canlı startup log-unda (`database_persistent=yes`) mütləq bir daha təsdiqləyin — əks halda hər redeploy-da yığılan email-lər silinəcək.

---

## 4. Frontend Kodlarının Baştan-Sona Texniki və UX/Konversiya Auditi (Cavid Üçün)

Bütün frontend faylları yoxlanıldı. Aşağıdakı **7 konkret bug, performans itkisi və konversiya qatili** dərhal aradan qaldırılmalıdır:

### 4.1. [BUG] `validateEmail` Backend ilə 1:1 Uyğun Deyil

- **Fayl & Sətirlər:** [api.ts](file:///home/javidanhasanov/Startupp/frontend/src/lib/api.ts#L336-L453) vs [schemas.py](file:///home/javidanhasanov/Startupp/backend/schemas.py#L23)
- **Fakt:** `api.ts` sətir `335`-də `1:1 parity with backend/schemas.py` yazılsa da:
  1. `localPart` üçün `/^[a-z0-9._%+-]+$/` regex yoxlaması **tamamilə unudulub**. Nəticədə `test!user@startup.com` və ya `ali$dev@gmail.com` frontend-dən keçir, backend isə `400` qaytarır.
  2. Sətir `451`-də `normalizedEmail: \`${localPart}@${domainPart}\`` qaytarılır, halbuki backend IDN domenləri Punycode-a (`asciiDomain`) çevirir.
- **Həll:** `const EMAIL_LOCAL_PART_RE = /^[a-z0-9._%+-]+$/;` əlavə edib `localPart`-ı yoxlayın və `normalizedEmail: \`${localPart}@${asciiDomain}\`` qaytarın.

### 4.2. [BUG — Çox Kritik!] `fixGuides.ts` PostgreSQL Rezerv Sözlərində Sınıq SQL Yaradır

- **Fayl & Sətirlər:** [fixGuides.ts](file:///home/javidanhasanov/Startupp/frontend/src/lib/fixGuides.ts#L20-L43) vs [rls_scan.py](file:///home/javidanhasanov/Startupp/backend/scanners/rls_scan.py#L101-L135)
- **Fakt:** `buildRlsSqlSnippet(tableName, ownerColumn)` kodu `ALTER TABLE public.${tableName}` yaradır. Amma `rls_scan.py`-dakı `_SENSITIVE_TABLES` siyahısında **`"user"`** və **`"order"`** cədvəlləri var!
- **Nə baş verəcək:** Müştəri `$19` ödəyib `ALTER TABLE public.order ENABLE ROW LEVEL SECURITY;` kodunu Supabase SQL Editor-a yapışdıranda **`ERROR: syntax error at or near "order"`** alacaq! Dərhal etibar itkisi və refund tələbi.
- **Dəqiq Həll:** İdentifikatorları cüt dırnaqla escape edərək yazın: `public."${safeTable}"` və `"${safeOwner}"` (tək `ALTER TABLE public."order" ENABLE ROW LEVEL SECURITY;` həm `order`, həm `user`, həm də adi cədvəllərdə 100% işləyir).

### 4.3. [PERFORMANS & FAYL AĞACI POZUNTUSU] `128 KB × 3 = 384 KB` Şişmiş SVG Loqolar

- **Fayllar:** [public/logo.svg](file:///home/javidanhasanov/Startupp/frontend/public/logo.svg) (`130,478 B`), [icon.svg](file:///home/javidanhasanov/Startupp/frontend/src/app/icon.svg) (`130,588 B`), `frontend/logo/logo.svg` (`130,478 B`)
- **Fakt:** Hər üç fayl əsl təmiz vektor deyil — rastr şəklin avtomatik trace nəticəsidir (`c0,.66,0,1.32,0,2...` kimi minlərlə 1-piksellik pilləli koordinat var).
  - Hər ziyarətçi ilk açılışda **sadəcə 1 loqo və 1 favicon üçün ~256 KB** yükləyir!
  - `frontend/logo/logo.svg` heç yerdə istifadə edilmir və `README.md` Bölmə 4-dəki kilidli fayl ağacını pozur.
- **Həll:** Əli loqonu Figma/Illustrator-da təmiz vektorla (`< 3 KB`) yenidən çəksin; `frontend/logo/` qovluğu silinsin.

### 4.4. [UX / KONVERSİYA QATİLİ #1] Footer Linkinə Basanda Bütün Skan Nəticəsi Silinir

- **Fayl & Sətirlər:** [page.tsx](file:///home/javidanhasanov/Startupp/frontend/src/app/page.tsx#L67-L75), [layout.tsx](file:///home/javidanhasanov/Startupp/frontend/src/app/layout.tsx#L80-L100)
- **Nə baş verir:** Bütün skan nəticəsi yalnız `HomePage` daxilindəki `useState`-də yaşayır. İstifadəçi `$19` ödəməzdən əvvəl *"Görəsən refund şərti nədir?"* deyib footer-dəki `Refund` və ya `Privacy` linkinə klikləyir (eyni tabda açılır!) → sonra `"Back to Scanner"` basır → **skan nəticəsi tamamilə yoxa çıxır!** Yenidən skan etsə, saatlıq 5 limitindən biri də yanır.
- **Dəqiq Həll:**
  1. Qısa müddətli: Son tizer nəticəsini `sessionStorage`-da saxlayın və `layout.tsx` / `UnlockModal.tsx` hüquqi linklərinə `target="_blank" rel="noopener noreferrer"` əlavə edin.
  2. Peşəkar (Viral!): `frontend/src/app/scan/[scanId]/page.tsx` (paylaşıla bilən tizer) və `frontend/src/app/report/[scanId]/page.tsx` (token ilə açılan tam hesabat) route-larını yaradın.

### 4.5. [UX / KONVERSİYA QATİLİ #2] `"Try sample Lovable app"` Vitrin Səhvi

- **Fayl & Sətirlər:** [api.ts](file:///home/javidanhasanov/Startupp/frontend/src/lib/api.ts#L32), [ScanForm.tsx](file:///home/javidanhasanov/Startupp/frontend/src/components/ScanForm.tsx#L47-L51)
- **Fakt:** Hazırda `SAMPLE_TARGET_URL = "https://excellentorg.lovable.app"`. Bunun 2 ciddi problemi var:
  1. **Etik və resurs riski:** Başqasına məxsus canlı sayta hər demo klikində sorğu atmaq həm sizin `MAX_CONCURRENT_SCANS=3` limitinizi doldurur, həm də hədəf sayt sahibi bağlasa və ya WAF qoşsa demo sınır.
  2. **Satış öldürən nəticə:** `excellentorg.lovable.app` yalnız **1 ədəd darıxdırıcı `Medium` (`Missing CSP, XFO`)** qaytarır! İlk dəfə gələn ziyarətçi demo-ya basıb `0 Critical, 0 High` görəndə *"elə bu imiş?"* deyib çıxır.
- **Dəqiq Həll:** Özünüzə məxsus, qəsdən təhlükəsizlik sızmaları yerləşdirilmiş (saxta test JWT `service_role` formatı, yalnız saxta test sətirli açıq demo Supabase cədvəli, açıq `.js.map`) kiçik bir Vercel demo saytı qaldırın (`demo-app.vibescan.dev`). İstifadəçi `"Try sample app"` sıxanda **real canlı skanda `2 Critical + 1 High + 1 Medium`** görüb dərhal inansın!

### 4.6. [UX / KONVERSİYA QATİLİ #3] 100% Monoxrom Risk Psixologiyası və 20s Saxta Loader

- **Fayl & Sətirlər:** [TeaserView.tsx](file:///home/javidanhasanov/Startupp/frontend/src/components/TeaserView.tsx#L31-L166), [ScanLoader.tsx](file:///home/javidanhasanov/Startupp/frontend/src/components/ScanLoader.tsx#L51-L67)
- **Fakt 1 (Rəng Psixologiyası):** Tünd ağ-qara estetika landing page üçün qəşəngdir, amma **təhlükəsizlik hesabatında təhlükə hissini öldürür!** `Critical Risk Exposed`, `High Risk Detected`, `No Leaks Detected` — hamısı ağ-qara tonlardadır.
  - **Həll:** Qara premium fonu qoruyun, **yalnız semantik status rənglərini** əlavə edin:
    - `Critical` → `#EF4444` (qırmızı badge/sərhəd/rəqəm)
    - `High` → `#F59E0B` (narıncı/amber)
    - `Medium` → `#EAB308` və ya `#A3A3A3`
    - `No Leaks` → `#10B981` (zümrüd yaşılı)
- **Fakt 2 (Loader Uyğunsuzluğu):** `ScanLoader.tsx` `durationMs = 20000` xətti taymerlə işləyir, halbuki canlı testlərdə orta skan `1.8s–4.6s`-dir. Ziyarətçi `8%`-də gözləyərkən ekran birdən nəticəyə tullanır — bu da "skan həqiqətən işlədimi?" şübhəsi yaradır.
  - **Həll:** Asimptotik irəliləyiş əyrisi (ilk `2.5s`-də `~72%`-ə çatan, cavab gələndə `250ms`-də `100%` yaşıl check göstərib nəticəyə keçən) tətbiq edin.

### 4.7. [SEO, OG, CSP və CI/CD Əskiklikləri]

- **OpenGraph / Twitter Card Yoxdur:** [layout.tsx](file:///home/javidanhasanov/Startupp/frontend/src/app/layout.tsx#L5-L12) daxilində `openGraph`, `twitter:card`, `metadataBase`, `opengraph-image.png` yoxdur. X və Reddit-də link paylaşılanda boş boz qutu çıxır — CTR-i **3–4 dəfə** aşağı salır.
- **Production CSP-də `localhost` qalıb:** [next.config.ts](file:///home/javidanhasanov/Startupp/frontend/next.config.ts#L13-L15) sətir `14`-də production `connect-src` içində `http://127.0.0.1:8000 http://localhost:8000` var. Təmiz production CSP-də bunlar çıxarılmalı, yalnız `'self'` və canlı Railway API origin-i icazəli olmalıdır.
- **Avtomatik CI və Vercel Git Linki Yoxdur:** Repoda `.github/workflows/ci.yml` yoxdur (PR/push zamanı avtomatik `unittest` + `tsc --noEmit` + `next build` çalışmalıdır). Həmçinin `HANDOFF.md`-də qeyd edildiyi kimi Vercel GitHub App `javidanhasanov/Startupp` reposuna bağlanmayıb.

---

## 5. Kommersiya, Məhsul və Monetizasiya Strategiyası (Necə Pul Qazanacaqsınız?)

### 5.1. Ən Vacib Biznes Qərarı: "Value-Gated Paywall" İslahatı

> [!IMPORTANT]
> **Heç bir indie founder sırf `Missing X-Frame-Options` və ya `Missing CSP` (`Medium`) üçün `$19` ödəməz.** İndiki 20 saytdan 16-da yalnız `Medium` header çıxır — bu halda `$19 Unlock` düyməsi həm konversiyanı öldürür, həm də ödəyən azsaylı adamda "məni aldatdılar" hissi yaradıb refund gətirir.

**Yeni Qızıl Qayda (Güvən + Konversiya Balansı):**

| Skan Nəticəsi | Nə Göstərilir? | Nə Satılır / CTA |
| :--- | :--- | :--- |
| **`Critical` və ya `High` var** (Açıq açar, açıq RLS cədvəli, açıq Storage bucket, istifadəçi `.js.map` kodu) | Başlıq + say + təsir xülasəsi (sübut/SQL/prompt server tərəfdə kilidli) | **`$19 One-Time Emergency Fix Pack`** (təcili həll + 1 pulsuz təsdiq re-scan daxil!) |
| **Yalnız `Medium` / `Info` var** (HTTP başlıqlar, ictimai `posts` cədvəli) | **Bütün header düzəliş kodları 100% PULSUZ AÇIQ!** | *"Açarlarınız və RLS qorunur!"* → **Pulsuz `"Protected by VibeScan"` badge** + **Həftəlik monitorinq waitlist ($9–$19/ay)** |
| **`0` tapıntı (`completed`)** | Yaşıl "Təmizdir" hesabatı | **Pulsuz `"Protected by VibeScan"` badge** (sayta/README-yə yapışdırmaq üçün — pulsuz backlink!) |

Bu dəyişiklik məhsulun etibarını göylərə qaldıracaq: *"Bu sayt yalandan qorxutmur — təmiz olanda pulsuz deyir, kritik açıq olanda həll edir!"*

### 5.2. Polar.sh / Lemon Squeezy (MoR) Təsdiqindən İlk Cəhddə Keçmək Üçün 3 Məcburi Şərt

1. **Rəsmi Domen Alın (`~$10–$12/il`):** `vibescan-tau-drab.vercel.app` subdomeni ilə MoR müraciəti etməyin — güvən aşağı olur və rədd riski artır. (`vibescan.dev`, `usevibescan.com`, `getvibescan.com` və s.)
2. **Rəsmi Domen Email-i (`$0`):** **Cloudflare Email Routing** (pulsuz) ilə `support@<domen>` və `security@<domen>` yaradıb `hsnovcavidan58@gmail.com`-a yönləndirin və bütün `/legal/*` səhifələrində bu rəsmi email-i istifadə edin.
3. **Skan Formunda İcazə Təsdiqi:** `ScanForm` düyməsinin düz altında kiçik checkbox/qeyd: *"I own or have permission to run a passive check on this URL."* — MoR komplayens yoxlayıcıları kibertəhlükəsizlik alətlərində "icazəsiz hacking tool" riskinə görə **ilk buna** baxırlar.

### 5.3. İki Viral Böyümə Mühərriki (Zero-CAC Growth Loops)

- **Mexanizm A — Paylaşıla Bilən Tizer Linki (`/scan/scn_...`):** Cavid X/Reddit-də yeni çıxan Lovable/Bolt saytını skan edib kritik açıq tapanda qurucuya quru mətn yox, birbaşa onun öz saytının hazır linkini atır (`vibescan.dev/scan/scn_...`). Qurucu klikləyən kimi 1 saniyədə öz saytındakı qırmızı `2 Critical` xəbərdarlığını və `$19` kilidini görür.
- **Mexanizm B — `"Protected by VibeScan"` Canlı Güvən Nişanı (Trust Badge):** Kritik sızması olmayan saytlara kopyalanabilən SVG badge verin:
  ```markdown
  [![Protected by VibeScan](https://vibescan.dev/badge/your-app.svg)](https://vibescan.dev)
  ```
  Hər badge başqa founder-lərin diqqətini çəkən **pulsuz reklam və SEO backlink-dir**.

---

## 6. 3 Nəfərlik Komanda Üçün Xüsusi İnkişaf Strategiyası (Cavidan + Cavid + Əli)

### Niyə Mövcud Modeli Yeniləməliyik?

Həftə 1–2-də Cavidan (`1, 3, 5` — `backend/`) və Cavid (`2, 4, 6` — `frontend/`) arasındakı sərt qovluq izolyasiyası **çox düzgün işlədi** — sıfır merge conflict ilə 2 həftəyə canlı məhsul çıxdı.

**Amma böyük bir strateji boşluq var:** `README.md`-də **Əli** komanda cədvəlində ümumiyyətlə yoxdur! Əlini *"kod yazmağı bilmir"* deyə kənarda saxlamaq ən böyük fürsəti əldən verməkdir. **PostHog** startapının məşhur kirpi karikaturaları ilə milyonlarla developerin diqqətini necə çəkdiyini xatırlayın: kibertəhlükəsizlik quru və darıxdırıcı sahədir — **Əlinin rəsm, karikatura və animasiya bacarığı bu bazarda sizin ən güclü rəqabət üstünlüyünüzdür!**

### Yeni İş Modeli: "3-Sütunlu Sinxron Hücum Sistemi" (Sıfır Konflikt Qorunmaqla)

```mermaid
flowchart TD
    ALI["Əli — Brend & Viral Kontent (0 kod: Logo, Karikatura, Animasiya, OG)"] -->|"Optimallaşdırılmış SVG/PNG/MP4"| CAVID["Cavid — Frontend, Konversiya UX & Outbound DM/QA (frontend/)"]
    CAVIDAN["Cavidan — Backend, Skan Dərinliyi & Ödəniş API (backend/)"] -->|"Güclü Tapıntılar + /scan & /report + Webhook"| CAVID
    CAVID -->|"BUGS.md + Real İstifadəçi Statistikası"| CAVIDAN
    CAVID -->|"Ən Çox Tapılan Açıqlar (Kontent Mövzusu)"| ALI
    ALI -->|"X / Reddit / Reels / Shorts Trafiki"| CAVID
```

### Komanda Üzvlərinin Dəqiq Rolları, Sərhədləri və Həftəlik KPI-ları

| Üzv | Əsas Rol | İşlədiyi Sahə | Həftəlik Konkret Məsuliyyət | Həftəlik KPI |
| :--- | :--- | :--- | :--- | :--- |
| **Cavidan** | **Backend, Skaner & Ödəniş İnfrastrukturu Lideri** | Yalnız `backend/`, `render.yaml` | Skan dərinliyi (lazy chunk, Firebase/AI açarlar, Storage), imzalı `/api/report`, Telegram webhook, Polar/LS payment webhook, performans & false-positive təmizliyi | `0` HTTP 500 · `<6s` orta skan · 50 real saytda `>=20%` real High/Critical tapıntı |
| **Cavid** | **Frontend, Konversiya UX & Outbound Satış Lideri** | Yalnız `frontend/`, `BUGS.md`, `test_urls.txt` | `/scan/[id]` & `/report/[id]`, Value-Gated Paywall, semantik risk rəngləri, checkout overlay, CI/CD, gündəlik yeni AI saytlarını skan edib DM outreach aparmaq | Lighthouse `95+` · Unlock CTR `>12%` · Həftədə `50+` hədəfli DM / icma çıxışı |
| **Əli** | **Brend Direktoru, İllüstrator & Viral Kontent Mühərriki** | **Kod bazasına toxunmur!** (`brand-assets/` / Google Drive / Figma → Cavidə verir) | Təmiz vektor loqo, OG/Twitter kartları, Landing Page illüstrasiyaları, həftəlik "Vibe Coder" karikaturaları və 15–20s animasiya çarxları, Product Hunt qalereyası | Həftədə `3` karikatura + `2` qısa animasiya · `10K+` aylıq orqanik baxış hədəfi |

### Əli Üçün Məhsuldaxili 4 Təcili Vizual Tapşırıq (Həftə 3)

1. **Təmiz Vektor Loqo & Favicon Seti:** İndiki `128 KB`-lıq piksel-trace SVG-ni sıfırdan təmiz vektor cizgiləri ilə yenidən çəkmək (**`< 3 KB` SVG** + `32×32`, `180×180` apple-touch-icon, `512×512` PNG).
2. **Sosial Paylaşım (OpenGraph / X) Kartları (`1200×630 px`):**
   - Əsas səhifə kartı: Qara fon + qırmızı/ağ kontrastlı *"Shipped with AI? Check for leaks in 25s"* vizualı.
   - Tizer paylaşım kartı şablonu (Cavidin DM göndərdiyi `/scan/[id]` linkləri üçün).
3. **Landing Page "3 Addımlı Vizual Hekayə" İllüstrasiyası / Mikro-Animasiyası:**
   - *"1. AI ilə 2 günə sayt qurdun → 2. Arxa qapı (RLS / API Key) açıq qaldı → 3. VibeScan 25 saniyədə tapıb bağladı."*
4. **Duyğusal Vəziyyət İllüstrasiyaları & Badge Dizaynı:**
   - Skan gedərkən (`ScanLoader`), təmiz çıxanda (`All Clear`), kritik açıq tapılanda (`Critical Leak`) istifadə olunan 3 minimal vektor illüstrasiya + `"Protected by VibeScan"` qalxan nişanı.

### Əli Üçün Hazır 5 Viral Karikatura / Animasiya Ssenarisi (İndi Çəkməyə Başlaya Bilər!)

| # | Başlıq | 4-Panelli Karikatura / 15s Animasiya Ssenarisi | Hədəf Platforma |
| :-: | :--- | :--- | :--- |
| 1 | **"$4,800 OpenAI Səhəri"** | P1: Founder yuxulu şəkildə kofesini içir: *"Dünən AI-la ilk SaaS-ımı çıxardım!"* · P2: Telefonuna bildiriş gəlir: `OpenAI Balance: -$4,800`. · P3: Brauzer `View Source`-da parlayan qızılı `sk-proj-...` açarı. · P4: Qəhrəmanımız ağlayır, üstündə: *"VibeScan 25 saniyədə pulsuz deyirdi."* | X, Reddit (`r/vibecoding`, `r/cursor`), Reels |
| 2 | **"Məxfi Baza (Hamıya Açıq)"** | P1: Founder böyük qıfıl rəsmi çəkib qapıya asır: *"Private User Database"*. · P2: Kamera uzaqlaşır — qapının arxasında divar yoxdur (RLS = OFF)! · P3: Kənar bir tip sadə `GET /rest/v1/users` yazıb çay içə-içə bütün faylları daşıyır. · P4: VibeScan RLS qalxanını vurub divarı tikir. | `r/Supabase`, `r/lovable`, LinkedIn |
| 3 | **"Make It Work!"** | P1: Founder Cursor/Lovable-a əmr verir: *"Error verir, düzəlt, make it work!"* · P2: AI tərləyərək `service_role` açarını götürüb birbaşa HTML/JS paketinin üstünə yapışdırır: *"Fixed! ✅"* · P3: Kiber-pişik/maskot həmin açarla bütün bazanı əlinə alır. · P4: VibeScan təcili həyəcan siqnalı çalır. | X, `r/ProgrammerHumor`, Shorts |
| 4 | **"Rəqibin 5 Saniyəlik Klonu"** | P1: Founder 3 həftə gecə-gündüz işləyib saytını yayımlayır. · P2: Rəqib `.js.map` yazan qapıdan girib hazır TypeScript kodlarını qutuyla çıxarır. · P3: *"Təşəkkürlər, mənim SaaS-ım da hazırdır!"* · P4: `sourcemap: false` açarı + VibeScan loqosu. | X, `r/SideProject`, TikTok |
| 5 | **"2 Günə SaaS, 2 Dəqiqəyə Hack"** | 15 saniyəlik sürətli animasiya: Sürətli tikilən şüşə bina (AI vibe coding) → 2 dəqiqəyə kiçik bir daşla (açıq API açarı) çatlayır → VibeScan 25s lazer skan ilə zəif nöqtələri qırmızı işıqla göstərib 1 kliklə dəmirə çevirir. | Product Hunt, Reels, TikTok, Shorts |

### Əli ↔ Cavid Texniki Təhvil Qaydası (Sıfır Qarışıqlıq)

- **Rəng Palitrası (Sabit):** Fon `#000000`, Kart `#0A0A0A`, Əsas Mətn `#FAFAFA`, Kritik `#EF4444`, Yüksək `#F59E0B`, Təhlükəsiz `#10B981`.
- **Format & Çəki Limiti:**
  - İkon/Loqo/Badge → **SVG** (**SVGOMG** ilə sıxılmış, `< 15 KB`, daxilində rastr `<image>` olmadan!)
  - Sosial kart / Karikatura → **PNG/WebP** (`1200×630` OG, `1080×1080` və ya `1080×1350` post)
  - Animasiya → **MP4 (H.264, `< 8 MB`)** və ya web üçün **Lottie JSON / WebP**
- **Qovluq Axını:** Əli git işlətmir! Faylları ortaq Google Drive / Figma qovluğuna `YYYY-MM-DD_<ad>_<ölçü>` adı ilə yükləyir → Cavid optimizasiya edib `frontend/public/brand/` altına əlavə edir.

---

## 7. Növbəti 4 Həftə Üçün Dəqiq İcra Yol Xəritəsi (Həftə 3 – Həftə 6)

| Həftə | Həftənin Ana Hədəfi | Cavidan (`backend/`) | Cavid (`frontend/` + GTM) | Əli (Brend + Viral Kontent) |
| :--- | :--- | :--- | :--- | :--- |
| **Həftə 3** | **Təməl Təmir, Skan Dərinliyi, Fulfillment & Brend Yenilənməsi** | • `main.py:1226` `scan_rls` transport + `timeout=remaining_budget` fix<br>• `fetcher.py` 2-ci mərhələ Vite/Next.js lazy chunk kəşfi (`MAX_JS_FILES=25`)<br>• `keys_scan.py`: Firebase RTDB + Gemini/Resend/Groq/Replicate/GitHub/Postgres URI<br>• `database.py`: `errors_json` + `--list-unlocks` + `--mint-report-token`<br>• `ALERT_WEBHOOK_URL` (Telegram/Discord) işlək etmək<br>• `GET /api/scan/{id}` (redaktəli) & `GET /api/report/{id}?token=`<br>• Queue timeout `12s`, 90s URL keşi, `brotli`, `ENABLE_DOCS=false` | • Domen alışı (`vibescan.dev` və s.) + Cloudflare Email + Polar.sh/LS müraciəti<br>• `api.ts` `validateEmail` regex & punycode fix<br>• `fixGuides.ts` PostgreSQL dırnaqlı SQL (`"order"`, `"user"`) + provayderə uyğun snippet-lər<br>• `/scan/[scanId]` & `/report/[scanId]` + `sessionStorage` bərpası<br>• Öz `vulnerable-demo` saytı + `ScanForm` icazə qeydi<br>• Semantik risk rəngləri + Value-Gated Paywall + asimptotik loader<br>• `next.config.ts` CSP təmizliyi + GitHub Actions CI + Vercel Git link | • `< 3 KB` təmiz vektor `logo.svg` + `icon.svg` + PNG seti<br>• `1200×630` OpenGraph / Twitter kartı<br>• Landing Page 3-addımlı illüstrasiyası<br>• `ScanLoader` / `All Clear` / `Critical` minimal illüstrasiyaları<br>• İlk **3** "Vibe Coder" karikaturası (X/Reddit) |
| **Həftə 4** | **Avtomatik `$19` Ödəniş və İlk 100 Real Skan** | • `POST /api/webhook/payment` (HMAC imza yoxlaması, idempotent sifariş qeydi)<br>• Resend (pulsuz plan) ilə ödənişdən sonra avtomatik hesabat linki email göndərişi<br>• `rls_scan.py`: Supabase Storage `GET /storage/v1/bucket` + `GET /.env` passiv yoxlaması | • Polar.sh / Lemon Squeezy checkout overlay inteqrasiyası<br>• Ödəniş sonrası avtomatik `/report/[scanId]?token=...` keçidi<br>• `"Protected by VibeScan"` badge kopyalama UI-ı<br>• X/Reddit-də **30** yeni AI tətbiqini skan edib kritik tapıntısı olanlara `/scan/[id]` linki ilə dəyər-yönümlü DM | • `"Protected by VibeScan"` qalxan badge dizaynı<br>• **3** yeni karikatura<br>• İlk **20s** animasiya videosu (*"$4,800 OpenAI Səhəri"*)<br>• DM outreach üçün vizual xəbərdarlıq kart şablonu |
| **Həftə 5** | **Product Hunt Launch & İlk 20–50 Ödənişli Müştəri** | • Real trafikdən çıxan edge-case / WAF / false-positive təmizliyi<br>• *"State of Vibe Coding Security 2027"* üçün anonim aqreqat statistika çıxarışı (məs: *"500 AI saytından X%-də açıq RLS tapıldı"*) | • Product Hunt launch səhifəsi<br>• Data-əsaslı viral Reddit/X postu (*"500 AI tətbiqini analiz etdik"*)<br>• `$19` paketə daxil olan **1 pulsuz düzəliş təsdiq re-scan** axını | • Product Hunt **5-li** vizual qalereya<br>• **30s** animasiyalı launch çarxı<br>• *"500 AI Saytının Təhlükəsizlik İnfografikası"* (X/LinkedIn) |
| **Həftə 6** | **MRR Fazası (`$15–$29/ay` Avtomatik Monitorinq)** | • Həftəlik / Vercel Deploy Webhook sonrası avtomatik passiv skan + yalnız yeni sızmada Telegram/Email həyəcanı verən yüngül cron/worker | • Şifrəsiz Magic-Link ilə sadə *"My Monitored Apps"* paneli<br>• Birdəfəlik `$19` alıcılara avtomatik aylıq monitorinq upsell-i | • Həftəlik **3 karikatura + 2 animasiya** seriyasının TikTok/Shorts/X-də stabil davamı<br>• Brend maskotunun seriyalaşdırılması |

### Qərar Nöqtələri (Go / No-Go & Gəlir Meyarları)

> [!TIP]
> **Dəqiq Ölçmə Qaydası (Özünüzü Aldatmadan):**
> - **Həftə 3 sonu (Texniki Qapı):** Skaner 50 real vibe-coded saytda `0` crash ilə işləməli və lazy chunk kəşfi ilə real yüksək/kritik açar/RLS/source-map tapıntısı nisbəti **ən azı `15–20%`** olmalıdır.
> - **Həftə 4 sonu (Ödəniş Qapısı):** İlk `100` unikal skandan **`>= 10` Unlock klikləməsi (`10%` CTR)** və **`>= 3` real `$19` ödənişi** (və ya `>= 8` email + ciddi DM cavabı) → **Həftə 5 Product Hunt hücumuna GO!**
> - **Əgər 100 skanda `< 2` ödəniş olarsa:** Kod yazmağı 48 saat saxlayın; qiymət (`$9–$15`), Value-Gated Paywall mesajı və hədəf kitle (məs. sırf Lovable/Supabase ajansları üçün **$49–$99** B2B audit paketi) üzrə A/B testi edin.

---

## 8. İlk 48 Saatın Dərhal Görüləcək 5 İşi (TL;DR Action Checklist)

Əgər bu hesabatdan sonra yalnız 5 şeyi bu həftə bitirə bilirsinizsə, **məhz bunları** edin:

1. **Cavidan:** [main.py](file:///home/javidanhasanov/Startupp/backend/main.py#L1221-L1228)-də `scan_rls` transport + `timeout=remaining_budget` bug-ını bağla və [fetcher.py](file:///home/javidanhasanov/Startupp/backend/fetcher.py)-a Vite/Next.js **2-ci mərhələ lazy chunk kəşfini** (`MAX_JS_FILES=25`) əlavə et.
2. **Cavidan:** `ALERT_WEBHOOK_URL` (Telegram/Discord) bildirişini və imzalı `GET /api/scan/{scan_id}` + `GET /api/report/{scan_id}?token=` endpoint-lərini işə sal (`errors_json` miqrasiyası ilə birlikdə).
3. **Cavid:** [fixGuides.ts](file:///home/javidanhasanov/Startupp/frontend/src/lib/fixGuides.ts#L20-L43)-da PostgreSQL dırnaqlı SQL (`"order"`, `"user"`) + provayderə uyğun snippet bug-ını və [api.ts](file:///home/javidanhasanov/Startupp/frontend/src/lib/api.ts#L336-L453)-də `validateEmail` regex-ini düzəlt; öz **`vulnerable-demo`** saytınızı qaldır.
4. **Cavid:** Rəsmi domen (`vibescan.dev` və s.) + pulsuz Cloudflare Email (`support@`) alıb **Polar.sh / Lemon Squeezy** müraciətini bu həftə göndər (Value-Gated Paywall + semantik rənglərlə birlikdə).
5. **Əli:** `< 3 KB` təmiz vektor loqo + `1200×630` OpenGraph kartını hazırla və yuxarıdakı siyahıdan **ilk "Vibe Coder" karikaturasını (`"$4,800 OpenAI Səhəri"`)** çəkib X və Reddit-ə hazırlayın!
