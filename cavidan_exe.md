# VibeScan — Cavidan üçün 2-ci Həftə İcra Planı (`cavidan_exe.md`)

> **Rol:** Backend, Skan Mühərriki, Təhlükəsizlik & Render/Railway Deploy  
> **İş Günləri:** Gün 1 (Bazar ertəsi), Gün 3 (Çərşənbə), Gün 5 (Cümə), Gün 7 (Bazar — Kodsuz Sync)  
> **2-ci Həftənin Tək Ana Çıktısı:** SQLite (`scans` + `unlock_requests`), IP rate-limit, CORS və reverse-proxy ayarları bərkidilmiş, Render/Railway-də stabil işləyən və `test_urls.txt`-dəki **20 real saytın tamamında 0 çökme (0 HTTP 500) + təmiz false-positive nisbəti** ilə çalışan canlı Backend API.

---

## 1. Cari Kod Auditi — Real Vəziyyət (26 Dekabr 2026)

Bu siyahı `README.md`-nin kor-koranə kopyası deyil, repodakı faktiki kod yoxlanışına əsaslanır (`3e62a0c` və `9e564e6` commitləri daxil olmaqla).

### Artıq Hazır Olanlar (Planından Öndə)
- ✅ `backend/database.py` — SQLite WAL rejimi, `busy_timeout=5000`, `scans` və `unlock_requests` (`UNIQUE(scan_id, email)`) cədvəlləri, `init_db`, `record_scan`, `record_unlock_request` yazılıb.
- ✅ `backend/main.py` — `POST /api/unlock-request`, `record_scan` yazılması, sliding-window IP rate-limiting (`RATE_LIMIT_PER_HOUR=5` skan üçün, `max(20, limit * 4)` unlock üçün), `TRUSTED_PROXY_COUNT`-a bağlı `_extract_client_ip`, sərtləşdirilmiş `ALLOWED_ORIGINS` (`*` və `null` rədd edilir) və `MAX_CONCURRENT_SCANS=4` semafor izolyasiyası hazırdır.
- ✅ `backend/tests/test_security.py` — `BUG-01`..`BUG-25` üzrə **22/22 təhlükəsizlik və regressiya testi keçir**.
- ✅ `backend/schemas.py` — `contracts/mock_report.json` ilə 1:1 uyğundur, `UnlockRequest` üçün `scn_<14 simvol>` və sərt email doğrulaması mövcuddur.

### Real Boşluqlar və Production Tələləri (2-ci Həftədə Həll Edilməlidir)
1. **`HANDOFF.md` geridə qalıb:** `3e62a0c` və `9e564e6` commitləri push edilib, amma `HANDOFF.md` hələ də `backend/database.py` və `POST /api/unlock-request` fayllarının mövcud olmadığını yazır. Çərşənbə axşamı (Gün 2) Cavid `frontend/src/lib/api.ts`-i canlı API-yə qoşanda bloklanmaması üçün bu Gün 1-də dərhal yenilənməlidir.
2. **Sessiz SQLite xətaları (`backend/main.py`):** `_lifespan` (`init_db`) və `run_scan` (`record_scan`) hazırda `except Exception: pass` edir. Buludda volume yolu səhv olarsa, `unlock_requests` və `scans` məlumatları səssizcə itə bilər.
3. **Render / Railway `TRUSTED_PROXY_COUNT` tələsi:** Default dəyər `0`-dır. Reverse proxy arxasında `0` qalarsa, bütün dünya üzrə istifadəçilər tək proxy IP kimi görünəcək və **hamısı birlikdə saatda cəmi 5 skan limitinə** düşəcək.
4. **Tək Worker məcburiyyəti (`--workers 1`):** Rate-limit bucketləri (`_SCAN_RATE_BUCKETS`, `_UNLOCK_RATE_BUCKETS`) və `scan_semaphore` yaddaşdaxili (in-memory) strukturlardır. Birdən çox worker işə salınsa, həm limitlər pozular, həm də 512 MB konteyner OOM (Out of Memory) olar.
5. **Python versiya uyğunluğu:** Lokalda Python `3.15.3` işləyir, Render/Railway üçün sabit `PYTHON_VERSION=3.12.8` təyin edilməlidir.
6. **Müvəqqəti (Ephemeral) Fayl Sistemi:** Render/Railway konteyneri hər redeploy-da lokal faylları silir. Cümə günü (Gün 5) yenidən deploy edəndə SQLite bazası sıfırlanmasın deyə Persistent Disk/Volume (`/data/vibescan.db`) və ya deploy-dan əvvəl backup strategiyası vacibdir.
7. **2-Addımlı CORS & Cavid-in 20-URL QA limiti:** Cavid Gün 4-də Vercel linkini verən kimi `ALLOWED_ORIGINS` yenilənməlidir; ayrıca `RATE_LIMIT_PER_HOUR=5` olduğu üçün Cavid 20 saytı test edəndə 6-cı sorğuda `429` alacaq.

---

## 2. 2-ci Həftənin Pozulmaz Qaydaları (Red Lines)

- **Klasör İzolyasiyası (`README.md` Qayda 3):** `9e564e6` commitində `frontend/` fayllarına toxunulmuşdu. 2-ci həftədə Cavid `frontend/` üzərində aktiv işləyir — merge conflict olmaması üçün sən **YALNIZ** `backend/`, `HANDOFF.md` və `BUGS.md` (`[FIXED]` qeydləri) ilə işlə.
- **Kilitli Fayl Ağacı (`README.md` Qayda 1):** `cavidan_exe.md` yalnız lokal iş siyahısıdır; repoya push etmə və `.gitignore`-u dəyişmə. `.git/info/exclude` faylına əlavə et.
- **Qayda 10 (Manual Diff Review):** `backend/ssrf_guard.py`, `backend/scanners/rls_scan.py` və `backend/main.py` fayllarında edilən hər dəyişiklik push-dan əvvəl sətir-sətir manual yoxlanmalıdır.
- **Qayda 5 & 6 (Hüquqi / PII):** Hədəf sayta yalnız `GET`/`HEAD` göndərilir. Supabase RLS cavabındakı real istifadəçi dataları **heç vaxt** loga və ya SQLite-a yazılmır.
- **70 / 20 / 10 Kota Qaydası:** Günün 70%-i kod/deploy, 20%-i test/bugfix, 10%-i mütləq `HANDOFF.md` + `git push`.

---

## 3. GÜN 1 (Bazar ertəsi) — Lokal Bərkitmə, E2E Doğrulama və İnteqrasiya Handoff-u

**Məqsəd:** Mövcud `database.py` və `main.py` kodunu production-hazır vəziyyətə gətirmək, bütün edge-case-ləri lokalda sübut etmək və Cavida Gün 2 üçün 100% dəqiq API müqaviləsi təhvil vermək.

- [ ] **Git sinxronizasiyası və fayl gigiyenası**
  ```bash
  git pull origin main
  echo "cavidan_exe.md" >> .git/info/exclude
  git status --short
  ```
  - `backend/vibescan.db` (və `-wal`/`-shm` fayllarının) git tərəfindən izlənilmədiyini (`git ls-files | grep -i '\.db'` boş qaytardığını) yoxla.

- [ ] **SQLite səssiz xəta loglaması (`backend/main.py`)**
  - `_lifespan` (`init_db`) və `run_scan` (`record_scan`) daxilindəki `except Exception: pass` bloklarına **PII olmayan** standart Python `logging` xəbərdarlığı əlavə et:
    ```python
    logger = logging.getLogger("vibescan.api")
    # ...
    except Exception as exc:
        logger.warning("SQLite operation failed (%s)", type(exc).__name__)
    ```
  - Qayda 9 qorunur (API çökmür), amma Render/Railway loglarında disk/icazə problemi dərhal görünür.
  - **Heç vaxt** `email`, `scan_id`-dən gələn payload və ya raw exception mətnində PII loglama.

- [ ] **Qayda 10 manual audit (push-dan əvvəl məcburi)**
  - `git diff 7ed6a89..HEAD -- backend/ssrf_guard.py backend/scanners/rls_scan.py backend/main.py` ilə və ya faylları birbaşa gözdən keçir:
    - `ssrf_guard.py`: yalnız `GET`/`HEAD`, bütün özəl/loopback/metadata/NAT64 IP-lər bloklanır, hər redirect hop-u yenidən yoxlanır.
    - `rls_scan.py`: `service_role` heç vaxt istifadə edilmir, yalnız `GET ?select=*&limit=1`, sətir dəyərləri dərhal silinir.
    - `main.py`: `CORS` `*` və `null` rədd edilir, `allow_credentials=False`, rate-limit aktivdir.

- [ ] **Avtomatlaşdırılmış təhlükəsizlik test paketini işə sal**
  ```bash
  backend/.venv/bin/python -m unittest backend/tests/test_security.py -v
  ```
  - Gözlənilən nəticə: `Ran 22 tests ... OK` (sıfır xəta).

- [ ] **Lokal Uvicorn + Real `curl` E2E Testi**
  - Serveri işə sal (1-ci terminal):
    ```bash
    cd backend
    source .venv/bin/activate
    uvicorn main:app --reload --port 8000
    ```
  - 2-ci terminalda aşağıdakıları ardıcıl yoxla:
    1. **Health:** `curl -i http://127.0.0.1:8000/api/health` → `200 OK`, `{"status":"ok"}`, `X-Content-Type-Options: nosniff`, `X-Frame-Options: DENY`.
    2. **CORS preflight (Frontend üçün):**
       ```bash
       curl -i -X OPTIONS http://127.0.0.1:8000/api/scan \
         -H "Origin: http://localhost:3000" \
         -H "Access-Control-Request-Method: POST" \
         -H "Access-Control-Request-Headers: Content-Type"
       ```
       → `Access-Control-Allow-Origin: http://localhost:3000` qayıtmalıdır.
    3. **SSRF blok testi:**
       ```bash
       curl -i -X POST http://127.0.0.1:8000/api/scan \
         -H "Content-Type: application/json" \
         -d '{"url":"http://127.0.0.1"}'
       ```
       → `400 Bad Request` (`{"detail":"..."}`).
    4. **Unlock Request — valid, dublikat və invalid:**
       - Valid: `curl -i -X POST http://127.0.0.1:8000/api/unlock-request -H "Content-Type: application/json" -d '{"scan_id":"scn_01j9x7k2m4p8q3","email":"test@example.com"}'` → `200 OK`, `{"status":"queued",...}`.
       - Dublikat: eyni sorğunu təkrar göndər → yenə `200 OK`, bazada 2-ci sətir yaranmamalıdır (`INSERT OR IGNORE`).
       - Invalid `scan_id`: `{"scan_id":"bad","email":"test@example.com"}` → `400` (`detail` string).
       - Invalid email: `{"scan_id":"scn_01j9x7k2m4p8q3","email":"not-an-email"}` → `400` (`detail` string).
    5. **Rate Limit (`429`) yoxlaması:**
       - Ardıcıl 6 dəfə `POST /api/scan` göndər (`{"url":"https://excellentorg.lovable.app"}` və ya istənilən ictimai URL).
       - 6-cı sorğu mütləq `429 Too Many Requests` və `Retry-After` header-i qaytarmalıdır.
    6. **SQLite qeydiyyat yoxlaması:**
       ```bash
       sqlite3 backend/vibescan.db "SELECT COUNT(*) FROM scans; SELECT COUNT(*) FROM unlock_requests;"
       ```
       - Hər iki cədvəldə yeni sətirlər görünməlidir.

- [ ] **`HANDOFF.md` yeniləməsi (Gün 2 üçün kritik)**
  - Ən üstə `[2026-12-XX] — Cavidan (Week 2, Day 1)` bloku əlavə et.
  - Cavid-in `frontend/src/lib/api.ts`-i dəqiq inteqrasiya edə bilməsi üçün bu status kodlarını açıq yaz:
    - `200 OK`: `ScanReport` / `UnlockResponse`
    - `400 Bad Request`: `{"detail": "<oxunaqlı string>"}` (validasiya / SSRF / DNS xətası)
    - `429 Too Many Requests`: `{"detail": "Hourly scan limit exceeded..."}` + `Retry-After` header (saniyə)
    - `503 Service Unavailable`: semafor dolu olduqda (`Retry-After: 5`) və ya DB yazıla bilmədikdə
  - `git add backend/main.py HANDOFF.md && git commit -m "week2-day1: sqlite error logging, e2e verification, and api handoff" && git push origin main`

---

## 4. GÜN 3 (Çərşənbə) — Render / Railway Deploy və Bulud Təhlükəsizlik Doğrulaması

**Məqsəd:** Backend-i stabil, SSRF-dən qorunan və real müştəri IP-lərini düzgün ayıran bulud mühitinə çıxarmaq.

- [ ] **Render (və ya Railway) servis konfiqurasiyası**
  - **Root Directory:** `backend`
  - **Build Command:** `pip install -r requirements.txt`
  - **Start Command:**
    ```bash
    uvicorn main:app --host 0.0.0.0 --port $PORT --workers 1
    ```
    *(Mütləq `--workers 1`! In-memory rate-limit və 512 MB RAM qorunması üçün.)*
  - **Health Check Path:** `/api/health`
  - **Persistent Disk / Volume:** Mümkünsə `/data` mount et (SQLite redeploy zamanı silinməsin).

- [ ] **Production Environment Variables cədvəli**

  | Dəyişən | Dəyər | Niyə Vacibdir? |
  | :--- | :--- | :--- |
  | `PYTHON_VERSION` | `3.12.8` | Lokal `3.15.3` yerinə buludda sabit dəstəklənən runtime. |
  | `ALLOWED_ORIGINS` | `http://localhost:3000` *(Gün 4-də Vercel URL əlavə ediləcək)* | Sərt CORS; `*` və `null` rədd edilir, sonda `/` olmamalıdır. |
  | `RATE_LIMIT_PER_HOUR` | `5` | SaaS kvota və DoS qorunması. |
  | `MAX_CONCURRENT_SCANS` | `3` | 512 MB RAM konteynerdə paralel JS yükləmə OOM-unun qarşısını alır. |
  | `TRUSTED_PROXY_COUNT` | `1` | **Kritik:** Render/Railway proxy arxasında real klient IP-sini `X-Forwarded-For`-dan oxuyur. |
  | `DATABASE_PATH` | `/data/vibescan.db` *(disk yoxdursa `vibescan.db`)* | Redeploy zamanı `unlock_requests` məlumatlarını qoruyur. |
  | `ENABLE_DOCS` | `true` *(3-cü həftə launch-da `false` edilə bilər)* | Gün 3–5 QA rahatlığı üçün. |
  | `ALERT_WEBHOOK_URL` | *(boş burax — 3-cü həftə)* | 3-cü həftə Telegram/Discord webhook üçün ayrılıb. |

- [ ] **Canlı Production Smoke & Təhlükəsizlik Testləri**
  *(Aşağıdakı `<LIVE_API_URL>` yerinə Render/Railway linkini yaz.)*
  1. **Health yoxlaması:** `curl -i https://<LIVE_API_URL>/api/health` → `200 OK`.
  2. **Canlı SSRF + Cloud Metadata bloku:**
     ```bash
     curl -i -X POST https://<LIVE_API_URL>/api/scan -H "Content-Type: application/json" -d '{"url":"http://127.0.0.1"}'
     curl -i -X POST https://<LIVE_API_URL>/api/scan -H "Content-Type: application/json" -d '{"url":"http://169.254.169.254/latest/meta-data/"}'
     ```
     → Hər ikisi `400 Bad Request` qaytarmalıdır.
  3. **Real `X-Forwarded-For` / `TRUSTED_PROXY_COUNT` testi:**
     - Öz Wi-Fi şəbəkəndən 1–2 skan at, sonra mobil internetdən (başqa IP) skan at; yaxud öz IP-ndə 6 sorğu ilə `429` alıb mobil internetdən `200 OK` aldığını təsdiqlə. Əgər mobil internet də `429` alarsa, `TRUSTED_PROXY_COUNT` dəyəri səhvdir — dərhal `1` / `2` olaraq tənzimlə.
  4. **Bulud çıxış IP-sindən 5 real sayt testi (`test_urls.txt`):**
     - `excellentorg.lovable.app`, `barefakta.lovable.app`, `glittery-blini-4413ef.netlify.app`, `costpertoken.vercel.app`, `findrectoronto.vercel.app`.
     - Cavab müddəti `< 25000 ms`, HTTP `200`, `status` isə `completed` və ya `partial` olmalıdır (`500` yolverilməzdir).
     - Render/Railway loglarında OOM, traceback və ya `SQLite operation failed` olmamalıdır.

- [ ] **Gün 4 (Cavid) Koordinasiya Protokolu — `HANDOFF.md`-yə yaz!**
  1. Cavid Vercel linkini (`https://<project>.vercel.app`) yaradan kimi **o dəqiqə** Render/Railway `ALLOWED_ORIGINS` dəyişəninə əlavə edib restart et (sonda `/` olmadan).
  2. **20-URL QA vs. Rate Limit planı:** Cavid əvvəlcə `RATE_LIMIT_PER_HOUR=5` ikən 6-cı sorğu ilə UI-dakı `429` xəta mesajını təsdiqləsin. Sonra 20 saytı fasiləsiz skan edə bilməsi üçün müvəqqəti `RATE_LIMIT_PER_HOUR=30` et, test bitən kimi **dərhal `5`-ə qaytar**.

- [ ] **`HANDOFF.md` yeniləməsi və push**
  - Canlı Backend URL-i, Render/Railway redeploy qeydini və Gün 4 koordinasiya addımlarını `HANDOFF.md`-yə yazıb `git push origin main` et.

---

## 5. GÜN 5 (Cümə) — `BUGS.md` Təmizliyi, False-Positive Sıfırlama və 20/20 Benchmark

**Məqsəd:** Cavid-in Gün 4-də 20 real saytda tapdığı bütün backend xətalarını sıfırlamaq, yanlış həyəcan siqnallarını təmizləmək və canlı sistemi sabit saxlamaq.

- [ ] **Sinxronizasiya və `BUGS.md` triajı**
  ```bash
  git pull origin main
  ```
  - `BUGS.md`-dəki backend maddələrini prioritetləşdir:
    - **P0 — Crash / Timeout / OOM:** Böyük JS faylları, redirect döngələri, SSL/encoding xətaları. Heç biri `500` verməməlidir.
    - **P1 — False Positives (`README.md` Qayda 8):**
      - `rls_scan.py`: `posts`, `articles`, `products`, `plans`, `pricing`, `faqs`, `public_*` yalnız `info` olmalıdır; yalnız həssas tablo/sütun adları `critical` olmalıdır.
      - `sourcemap_scan.py`: SPA HTML 404 fallback və ya açıq-mənbə CDN map-ları false-positive verməməlidir.
      - `keys_scan.py`: Supabase `anon` / publishable açarları heç vaxt sızıntı kimi işarələnməməlidir; bütün aşkarlanan açarlar maskalanmalıdır (`ilk6...son4`).
      - `headers_scan.py`: CSP `frame-ancestors` varsa `X-Frame-Options` əskikliyi false-positive olmamalıdır.
    - **P2 — Cloudflare / WAF / Partial degraded cavablar:** `errors` siyahısındakı mesajların aydın və oxunaqlı olduğunu yoxla.

- [ ] **Hər düzəldilən bug üçün regressiya testi əlavə et**
  - `backend/tests/test_security.py` faylına yeni test case-lər əlavə et və bütün paketin yaşıl olduğunu təsdiqlə:
    ```bash
    backend/.venv/bin/python -m unittest backend/tests/test_security.py -v
    ```

- [ ] **20/20 Canlı Benchmark (bütün `test_urls.txt`)**
  - Lokal `uvicorn` (və ya müvəqqəti `RATE_LIMIT_PER_HOUR=30` ilə canlı API) üzərində `test_urls.txt`-dəki **20 URL-in hamısını** skan et:
    - `0` HTTP `500` xətası.
    - Bütün cavablar `< 25` saniyə.
    - Bütün cavablar `contracts/mock_report.json` sxeminə 100% uyğun (`ScanReport.model_validate`).
    - Cavid-in Gün 4-də bildirdiyi hər bir false-positive təsdiqlənib təmizlənib.

- [ ] **Təhlükəsiz Redeploy & Bağlanış**
  - Persistent Disk yoxdursa, deploy-dan əvvəl mövcud `unlock_requests` / `scans` məlumatlarını qoru (və ya yoxla ki, itiriləcək real istifadəçi email-i yoxdur).
  - Deploy sonrası `RATE_LIMIT_PER_HOUR=5` olduğunu **təsdiqlə**!
  - `BUGS.md`-də həll etdiyin hər backend maddəsini `[FIXED]` olaraq işarələ (Cavid-in UI maddələrinə toxunma).
  - Qayda 10 diff yoxlamasını təkrarla, `HANDOFF.md`-ni yenilə və push et:
    ```bash
    git status
    git add backend/ BUGS.md HANDOFF.md
    git commit -m "week2-day5: fix qa bugs, eliminate false positives, and redeploy"
    git push origin main
    ```

---

## 6. GÜN 7 (Bazar) — 20 Dəqiqəlik Sinxronizasiya Zəngi (Kod Yazmaq Qadağandır)

- [ ] Cavid ilə birlikdə canlı Vercel linkindən **1 tam E2E axın** test edin: `URL daxil et → Loader → Teaser → Email daxil et → SQLite unlock_requests cədvəlində qeydi təsdiqlə`.
- [ ] `BUGS.md`-də açıq kritik backend və ya UI bug qalmadığını təsdiqləyin.
- [ ] 3-cü həftə (Gün 1–3) hədəflərini razılaşdırın:
  - `ssrf_guard.py` son redirect/IPv6 bypass yoxlaması + API-key qorumalı sadə admin statistikası endpoint-i.
  - `POST /api/unlock-request` üçün Telegram/Discord webhook bildirişi (`ALERT_WEBHOOK_URL`).
  - Cavid üçün Polar.sh / Lemon Squeezy müraciəti və ilk 50 real skan (Soft Launch).

---

## 7. 2-ci Həftə Bitmə Meyarı (Definition of Done)

- [ ] Canlı Render/Railway API URL-i `/api/health` → `200 OK` qaytarır və `HANDOFF.md`-də yazılıb.
- [ ] `ALLOWED_ORIGINS` canlı Vercel domenini ehtiva edir (`*` / `null` yoxdur).
- [ ] `TRUSTED_PROXY_COUNT=1` real müştəri IP-lərini fərqləndirir və `RATE_LIMIT_PER_HOUR=5` canlıda aktivdir.
- [ ] `--workers 1` və `MAX_CONCURRENT_SCANS=3` ilə OOM olmadan işləyir.
- [ ] `test_urls.txt`-dəki **20/20 real sayt** `0` HTTP `500` xətası və `< 25s` müddətlə skan olunur.
- [ ] `POST /api/unlock-request` göndərilən email-ləri SQLite `unlock_requests` cədvəlinə dublikatsız yazır.
- [ ] `backend/tests/test_security.py` bütün testləri keçir və `BUGS.md`-dəki backend maddələri `[FIXED]` işarələnib.
- [ ] `frontend/` qovluğuna 2-ci həftə boyunca toxunulmayıb və `HANDOFF.md` aktualdır.
