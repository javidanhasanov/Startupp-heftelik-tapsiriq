# VibeScan — Cavid üçün 2-ci Həftə İcra Planı (`cavid_exe.md`)

> **Rol:** Frontend UI, API İnteqrasiyası, 20 Saytlıq Canlı QA, Hüquqi Səhifələr & Vercel Deploy  
> **İş Günləri:** Gün 2 (Çərşənbə axşamı), Gün 4 (Cümə axşamı), Gün 6 (Şənbə), Gün 7 (Bazar — Kodsuz Sync)  
> **2-ci Həftənin Tək Ana Çıktısı:** Real Backend API-yə qoşulmuş, paywall/email kilidi sızdırmayan, Vercel-də canlı yayımlanan Beta sayt, `test_urls.txt`-dəki **20 real sayt üzrə tam `BUGS.md` hesabatı** və Polar.sh / Lemon Squeezy (MoR) təsdiqinə hazır `/legal/*` səhifələri.

---

## 1. Cari Frontend Auditi — Real Vəziyyət (26 Dekabr 2026)

Bu sənəd `README.md`-nin kopyası deyil, `frontend/` və `backend/` kodlarının faktiki sətir-sətir yoxlanışına əsaslanır.

### Artıq Hazır Olanlar
- ✅ Next.js 15.3 (App Router) + React 19 + TypeScript + Tailwind CSS v4 monoxrom UI (`9e564e6` loqo/tema uyğunlaşdırması) — `npm --prefix frontend run typecheck` **0 xəta ilə keçir**.
- ✅ `frontend/src/types/report.ts` — `contracts/mock_report.json` və `backend/schemas.py` ilə 1:1 uyğundur.
- ✅ `ScanForm.tsx`, `ScanLoader.tsx`, `TeaserView.tsx` (anti-unblur DOM maskalaması), `UnlockModal.tsx`, `ReportView.tsx` və `fixGuides.ts` hazırdır.
- ✅ `frontend/src/app/layout.tsx` — footer-də `"Passive checks only (GET/HEAD). Zero customer PII or raw secrets are stored."` qeydi və `/legal/terms`, `/legal/privacy`, `/legal/refund` linkləri mövcuddur.
- ✅ `test_urls.txt` — 20 real Lovable, Netlify və Vercel URL-i hazırdır.

### Real Kodda Tapılan 6 Kritik Problem & Production Tələsi (Bu Həftə Bağlanmalıdır!)
1. **KRİTİK — `$19` Paywall Sızması (`frontend/src/app/page.tsx`, sətir 232–243):**  
   Hazırda `"Preview demo unlocked report"` düyməsi `<ReportView report={report} isDemoPreview />` göstərir. 1-ci həftə `report` mock idi deyə problem görünmürdü. **2-ci həftədə canlı API qoşulan kimi `report` istifadəçinin real `evidence` və `fix_prompt` məlumatlarını saxlayacaq!** Bu düzəldilməzsə, hər kəs 1 kliklə `$19` kilidini keçə biləcək.
2. **Landing səhifəsində Dev Mock Checkbox (`frontend/src/app/page.tsx`, sətir 155–167):**  
   `"Preview full 20s staged loader (default mock delay: 1.5s)"` checkbox-u və `simulateFullLoader` state-i canlı məhsulda yarımçıq demo təsiri yaradır və MoR (Polar.sh / Lemon Squeezy) nəzarətindən keçməyə mane olur.
3. **İşləməyən İlk Klik Nümunə URL-i (`SAMPLE_TARGET_URL`):**  
   `frontend/src/lib/api.ts`-dəki `"https://example-lovable-app.vercel.app"` real backend-də DNS (`NXDOMAIN`) xətası verir. İstifadəçi `"Try sample Lovable app"` → `"Scan App Free"` basanda dərhal `HTTP 400` görəcək.
4. **Timeout vs. Cancel (`AbortError`) səssiz itməsi (`api.ts` + `page.tsx`, sətir 82):**  
   `page.tsx` bütün `AbortError` xətalarını səssizcə `idle` vəziyyətinə qaytarır. Backend-in 25s skan + 5s semafor gözləmə büdcəsi var. Client-də **32s timeout** tətbiq edilməli və istifadəçi ləğvi (`options.signal?.aborted`) ilə 32s timeout **ayrı** idarə olunmalıdır — yoxsa timeout olan skanlar heç bir xəta mesajı vermədən yoxa çıxar.
5. **`API_BASE_URL` slash normallaşdırılması və `400 / 429 / 503` xəta müqaviləsi (`api.ts`):**  
   Vercel-də `NEXT_PUBLIC_API_URL` sonunda `/` qalsa `//api/scan` yaranar. Həmçinin `validateEmail` limiti `320` yox, backend ilə 1:1 **`254` simvol** olmalı və `..` (ardıcıl nöqtə) rədd edilməlidir.
6. **Vercel Monorepo Xarici Fayl Importu & `404` Hüquqi Səhifələr:**  
   `frontend` içindən `../contracts/mock_report.json` (`@contracts/*`) import edilir. Vercel-də **"Include source files outside of the Root Directory in the Build Step"** aktiv edilməzsə build çökə bilər. Footer-dəki `/legal/*` linkləri isə hazırda `404` qaytarır.

---

## 2. 2-ci Həftənin Pozulmaz Qaydaları (Red Lines)

- **Klasör İzolyasiyası (`README.md` Qayda 3):** Sən **YALNIZ** `frontend/`, `test_urls.txt`, `BUGS.md` və `HANDOFF.md` faylları ilə işləyirsən. `backend/` və `contracts/mock_report.json` fayllarına toxunma.
- **Kilitli Fayl Ağacı (`README.md` Qayda 1):** Yeni yalnız bu fayllar yaradıla bilər: `BUGS.md`, `frontend/src/app/legal/terms/page.tsx`, `frontend/src/app/legal/privacy/page.tsx`, `frontend/src/app/legal/refund/page.tsx`. `cavid_exe.md` yalnız lokal olmalıdır — `.git/info/exclude` faylına əlavə et.
- **Anti-Unblur Qaydası:** `TeaserView.tsx` real `finding.evidence` və `finding.fix_prompt` dəyərlərini heç vaxt DOM-a yazmamalıdır. Demo report preview isə yalnız **`SAMPLE_DEMO_REPORT`** (`mock_report.json`) göstərməlidir.
- **70 / 20 / 10 Kota Qaydası:** 70% kod/deploy, 20% `npm run typecheck && npm run build` + 375px/1440px yoxlama, 10% `HANDOFF.md` + `git push`.

---

## 3. GÜN 2 (Çərşənbə axşamı) — Real FastAPI İnteqrasiyası, Paywall Qoruması və Xəta İdarəetməsi

**Məqsəd:** Mock rejimi ləğv edib frontend-i lokal FastAPI backend-inə (`http://127.0.0.1:8000`) bağlamaq, 4 kritik kodu (`paywall leak`, `mock checkbox`, `sample URL`, `timeout`) düzəltmək və bütün xəta ssenarilərini UI-da təmiz göstərmək.

- [ ] **Başlanğıc sinxronizasiyası və lokal mühit**
  ```bash
  git pull origin main
  echo "cavid_exe.md" >> .git/info/exclude
  cp frontend/.env.local.example frontend/.env.local
  ```
  - `HANDOFF.md`-nin ən üstündə Cavidanın Gün 1 qeydini (endpoint status kodlarını) oxu.
  - `frontend/.env.local` daxilində `NEXT_PUBLIC_API_URL=http://127.0.0.1:8000` olduğunu yoxla.
  - 1-ci terminalda backend-i (`cd backend && source .venv/bin/activate && uvicorn main:app --reload --port 8000`), 2-ci terminalda frontend-i (`cd frontend && npm run dev`) qaldır.

- [ ] **`frontend/src/lib/api.ts` — Real API qoşulması və xəta müqaviləsi**
  - `API_BASE_URL`-dən sonda olan `/` işarələrini sil:
    ```ts
    export const API_BASE_URL = (
      process.env.NEXT_PUBLIC_API_URL ?? "http://127.0.0.1:8000"
    ).replace(/\/+$/, "");
    ```
  - `SAMPLE_DEMO_REPORT` sabiti ixrac et (`mockReportJson as ScanReport`, yalnız Demo Report Preview üçün).
  - `SAMPLE_TARGET_URL`-i **real işləyən** (DNS-i açılan və tez cavab verən) URL ilə əvəz et (`test_urls.txt`-dən yoxlanmış 1 URL) **VƏ YA** `ScanForm.tsx`-dəki helper linkini birbaşa `"Preview sample report"` edərək `SAMPLE_DEMO_REPORT` aç.
  - `validateEmail`-i `backend/schemas.py` ilə 1:1 eyniləşdir: max uzunluq `254`, `..` (ardıcıl nöqtə) qadağandır.
  - `scanUrl` funksiyasını `POST ${API_BASE_URL}/api/scan` çağırışına keçir:
    - **32 saniyəlik client timeout:** ayrı daxili `timeoutController` istifadə et; istifadəçinin `options.signal` ləğvi `AbortError` kimi qalsın, timeout isə aydın `Error("The scan timed out after 30 seconds. The target site may be slow or blocking automated requests.")` atsın.
    - **`400 Bad Request`:** JSON-dakı `detail` string-ini birbaşa göstər (SSRF blok, DNS xətası, yanlış URL).
    - **`429 Too Many Requests`:** `Retry-After` header-ini (saniyə) oxuyub dəqiqə/saniyə formatında aydın mesaj göstər (`"Hourly scan limit reached. Please try again in ~X min."`).
    - **`503 Service Unavailable`:** `"Scanner capacity is currently full. Please retry in a few seconds."`
    - **Şəbəkə / CORS `TypeError`:** `"Unable to reach the VibeScan API. Please check your connection or try again shortly."`
  - `requestReportUnlock` funksiyasını `POST ${API_BASE_URL}/api/unlock-request` çağırışına keçir (eyni `400 / 429 / 503` və şəbəkə xəta idarəetməsi ilə).

- [ ] **`frontend/src/app/page.tsx` — Paywall sızmasını bağla və dev UI-ı təmizlə**
  - **KRİTİK FIX:** `resultView === "report"` olduqda canlı `report` yerinə **`SAMPLE_DEMO_REPORT`** ötür:
    ```tsx
    <ReportView
      report={SAMPLE_DEMO_REPORT}
      isDemoPreview
      onBackToTeaser={() => setResultView("teaser")}
      onReset={handleReset}
    />
    ```
  - `simulateFullLoader` state-ini, `"Preview full 20s staged loader (default mock delay: 1.5s)"` checkbox-unu və `MOCK_SCAN_DELAY_MS` / `delayMs` istifadəsini sil.
  - `TeaserView.tsx` və `UnlockModal.tsx` daxilində demo preview düyməsinin açıq şəkildə `"Sample demo report"` kimi adlandırıldığına əmin ol (istifadəçi öz real hesabatını açdığını sanmasın).

- [ ] **7-Ssenarili Lokal E2E Test Matrisi**
  1. **Normal skan:** `test_urls.txt`-dən 1 real Lovable/Vercel URL skan et → `TeaserView` düzgün nəticə göstərməlidir; DOM-da (`Inspect Element`) real `evidence` və `fix_prompt` olmamalıdır.
  2. **Paywall yoxlaması:** `Preview demo unlocked report` bas → yalnız `example-lovable-app.vercel.app` mock məlumatı görünməlidir, **real skan tapıntıları yox**.
  3. **SSRF bloku (`400`):** `http://127.0.0.1` daxil et → aydın bloklama mesajı.
  4. **DNS xətası (`400`):** `https://this-domain-does-not-exist-vibescan.vercel.app` → aydın `detail` mesajı.
  5. **İstifadəçi Cancel:** Skan gedərkən `Cancel` bas → sakitcə `idle` ekranına qayıtmalıdır (xəta banneri yox).
  6. **Rate limit (`429`):** Ardıcıl 6 dəfə real skan at → 6-cı sorğu UI-da `Retry-After` ilə aydın limit mesajı göstərməlidir.
  7. **Şəbəkə xətası + UnlockRequest:** Backend-i dayandır → skan at → səliqəli API unreachable mesajı. Sonra backend-i qaldır, `UnlockModal`-dan email göndər → `"Request Received"` ekranı.

- [ ] **Typecheck, Build, `HANDOFF.md` və Push**
  ```bash
  cd frontend && npm run typecheck && npm run build
  ```
  - `HANDOFF.md` faylının ən üstünə `[2026-12-XX] — Cavid (Week 2, Day 2)` bloku əlavə et (edilmiş dəyişikliklər, paywall fix təsdiqi, `next build` nəticəsi).
  ```bash
  git status
  git add frontend/ HANDOFF.md
  git commit -m "week2-day2: live api integration, paywall fix, and error handling"
  git push origin main
  ```

---

## 4. GÜN 4 (Cümə axşamı) — Vercel Canlı Deploy və 20 Real Sayt üzrə `BUGS.md` QA Auditi

**Məqsəd:** Frontend-i canlı Vercel domeninə çıxarıb Cavidanın Render/Railway API-sinə bağlamaq və `test_urls.txt`-dəki **20 saytın tamamını** canlı interfeysdən test edib bütün problemləri `BUGS.md`-yə yazmaq.

- [ ] **Sinxronizasiya və canlı Backend URL-ni al**
  ```bash
  git pull origin main
  ```
  - `HANDOFF.md`-dən Cavidanın Gün 3-də paylaşdığı canlı Backend URL-ni (`https://<LIVE_BACKEND_URL>`) götür.

- [ ] **Vercel Production Deploy**
  - GitHub reposunu Vercel-ə qoş:
    - **Root Directory:** `frontend`
    - **Framework Preset:** `Next.js`
    - **Build & Development Settings:** *"Include source files outside of the Root Directory in the Build Step"* → **ON** (`@contracts/mock_report.json` üçün vacibdir!).
    - **Environment Variable:** `NEXT_PUBLIC_API_URL` = `https://<LIVE_BACKEND_URL>` *(mütləq `https://`, sonda `/` olmadan!)*.
  - Deploy bitəndə canlı URL-i (`https://<PROJECT>.vercel.app`) yoxla.

- [ ] **Cavidan ilə 2-Addımlı Koordinasiya (Vacib!)**
  1. Canlı Vercel URL-ni **dərhal** Cavidana göndər ki, Render/Railway `ALLOWED_ORIGINS` dəyişəninə əlavə edib restart etsin (yoxsa brauzerdə CORS xətası çıxacaq).
  2. **Rate Limit QA strategiyası:** `RATE_LIMIT_PER_HOUR=5` ikən 6 skan atıb canlı UI-da `429` mesajının göründüyünü təsdiqlə. Sonra Cavidana yaz, o müvəqqəti `RATE_LIMIT_PER_HOUR=30` etsin — 20 saytı fasiləsiz skan edib bitirəndə dərhal `5`-ə qaytarıldığını təsdiqlə.

- [ ] **20 Real Sayt üzrə Canlı QA Testi (`test_urls.txt` → `BUGS.md`)**
  - `test_urls.txt`-dəki **20 URL-in hamısını** canlı Vercel interfeysindən bir-bir skan et (həm masaüstü `1440px`, həm də ən azı 3–4 saytı mobil `375px` ölçüsündə yoxla).
  - Hər hansı yanlış siqnal (false-positive), yavaşlıq (`>15s`), `partial`/`failed` statusu, Cloudflare bloku, kəsilmiş mətn və ya horizontal scroll tapdıqda kök dizində **`BUGS.md`** yaradıb bu formatda qeyd et:
    ```markdown
    ### BUG-XX [BACKEND / FRONTEND] [P0 / P1 / P2] — Qısa başlıq
    - **URL:** https://...
    - **Nəticə / Status:** completed / partial / failed (XX.Xs)
    - **Gözlənilən vs Faktiki:** [dəqiq izah]
    - **Sübut / Ekran ölçüsü:** [mətn/header/375px overflow]
    - **Status:** [OPEN]
    ```
  - **Prioritetlər:** `P0` = çökme / 500 / paywall sızması / timeout, `P1` = false-positive (məs. public tablonun `critical` çıxması və ya `anon` açarın sızıntı sayılması), `P2` = UI alignment / mobil boşluq / aydın olmayan mesaj.

- [ ] **`HANDOFF.md` yeniləməsi və Push**
  - Canlı Vercel URL-ni, 20 saytlıq QA xülasəsini (neçə `completed`, neçə `partial`, neçə `failed`, ümumi bug sayı) `HANDOFF.md`-yə yaz:
  ```bash
  git add BUGS.md HANDOFF.md
  git commit -m "week2-day4: vercel deploy notes and 20-url live qa report in BUGS.md"
  git push origin main
  ```

---

## 5. GÜN 6 (Şənbə) — UI Bugfix, MoR Hüquqi Səhifələri (`/legal/*`) və Yekun Beta Cilalaması

**Məqsəd:** `BUGS.md`-dəki UI xətalarını sıfırlamaq və Polar.sh / Lemon Squeezy (MoR) müraciəti üçün tələb olunan 3 hüquqi səhifəni canlıya çıxarmaq.

- [ ] **Sinxronizasiya və Backend fix-lərinin spot-check-i**
  ```bash
  git pull origin main
  ```
  - Cavidanın Gün 5-də `[FIXED]` işarələdiyi backend maddələrindən 3–5 URL-i canlı Vercel saytında yenidən skan edib təsdiqlə.

- [ ] **`BUGS.md`-dəki bütün `[FRONTEND]` xətalarını düzəlt**
  - Mobil (`375px`) overflow, uzun URL/evidence sətirlərinin qırılması (`break-all` / `min-w-0`), modal klaviatura/focus, `TeaserView` boşluqları və mətn aydınlığını düzəlt.
  - Həll etdiyin hər frontend maddəsini `BUGS.md`-də `[FIXED]` kimi işarələ.

- [ ] **3 MoR-Uyğun Hüquqi Səhifəni Yarat (`frontend/src/app/legal/*`)**
  *(Təmiz monoxrom dizayn, `max-w-3xl mx-auto`, `Back to Scanner` linki, real əlaqə email-i və son yenilənmə tarixi ilə)*
  1. **`frontend/src/app/legal/terms/page.tsx` (Terms of Service):**
     - Skanerin **yalnız passiv `GET`/`HEAD`** sorğuları göndərdiyini açıq qeyd et.
     - İstifadəçinin yalnız **özünə məxsus və ya test etməyə səlahiyyətli olduğu** domenləri skan edə biləcəyini yaz (Acceptable Use).
     - Nəticələrin avtomatlaşdırılmış məsləhət xarakteri daşıdığını (hüquqi zəmanət / pentest sertifikatı olmadığını) və `$19 One-Time Audit` şərtlərini göstər.
  2. **`frontend/src/app/legal/privacy/page.tsx` (Privacy Policy):**
     - **Zero Customer PII & Zero Raw Secret Retention:** Supabase RLS yoxlamasında qayıdan heç bir real data və ya tam gizli açar saxlanmır.
     - SQLite-da yalnız nəyin saxlandığını şəffaf yaz: aqreqat skan metrikaları (`scan_id`, `target_url`, tarix, müddət, severity sayları) və istifadəçinin könüllü verdiyi `email`.
     - Məlumat silmə (deletion) müraciəti üçün əlaqə email-ini əlavə et.
  3. **`frontend/src/app/legal/refund/page.tsx` (Refund Policy):**
     - `$19 One-Time Audit` rəqəmsal məhsulunun çatdırılma və geri ödəniş qaydasını yaz (texniki xəta səbəbindən çatdırılmayan/tamamlana bilməyən audit üçün aydın refund müddəti və email ilə müraciət addımları).

- [ ] **Footer & Navigasiya Yoxlaması**
  - `frontend/src/app/layout.tsx`-dəki `Terms`, `Privacy`, `Refund` linklərinin hər birinin `200 OK` açıldığını, `375px` və `1440px`-də səliqəli göründüyünü yoxla.
  - `npm run typecheck && npm run build` işlət, push et və canlı Vercel-də 3 səhifəni açaraq təsdiqlə.

- [ ] **`HANDOFF.md` yeniləməsi və Push**
  ```bash
  git status
  git add frontend/ BUGS.md HANDOFF.md
  git commit -m "week2-day6: ui bugfixes and mor-compliant legal pages"
  git push origin main
  ```

---

## 6. GÜN 7 (Bazar) — 20 Dəqiqəlik Sinxronizasiya Zəngi (Kod Yazmaq Qadağandır)

- [ ] Cavidan ilə canlı Vercel URL-dən **1 tam E2E axın** test edin: `URL skan et → Teaser → Email göndər → Backend SQLite-da qeydi təsdiqlə`.
- [ ] `BUGS.md`-də açıq kritik (`P0` / `P1`) UI və ya backend bug qalmadığını təsdiqləyin.
- [ ] 3-cü həftə (Gün 2 — Çərşənbə axşamı) üçün hazırlıq: **Polar.sh / Lemon Squeezy** müraciəti, 15 saniyəlik ekran kaydı GIF və Reddit/X üçün 3 dəyər-yönümlü Soft Launch postu.

---

## 7. 2-ci Həftə Bitmə Meyarı (Definition of Done)

- [ ] `frontend/src/lib/api.ts` real canlı Backend API-yə qoşuludur (`400`, `429` + `Retry-After`, `503`, `timeout` və şəbəkə xətaları təmiz göstərilir).
- [ ] `$19` paywall sızması bağlanıb: Demo Preview yalnız `SAMPLE_DEMO_REPORT` göstərir, `TeaserView` DOM-unda real `evidence`/`fix_prompt` yoxdur.
- [ ] Landing səhifəsindən mock loader checkbox-u silinib və nümunə düyməsi `NXDOMAIN` vermir.
- [ ] Canlı Vercel URL-i kənardan açılır, `ALLOWED_ORIGINS` ilə CORS problemsiz işləyir.
- [ ] `test_urls.txt`-dəki **20/20 sayt** test olunub və nəticələr `BUGS.md`-də sənədləşdirilib.
- [ ] `/legal/terms`, `/legal/privacy`, `/legal/refund` səhifələri canlıda `200 OK` açılır və MoR tələblərinə uyğundur.
- [ ] `375px` və `1440px` ekranlarda kritik UI/overflow xətası yoxdur; `npm run typecheck && npm run build` yaşıl keçir.
- [ ] `backend/` qovluğuna toxunulmayıb və `HANDOFF.md` aktualdır.
