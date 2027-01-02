# KeyHound (VibeScan) — Həftə 4 İcra Planı (`WEEK4_PLAN.md`)

> **Bu sənəd 4-cü həftə üçün əsas mühəndislik və məhsul icra planıdır.**
> Bütün tapşırıqlar `README.md` (Bölüm 3: AI Qaydaları 1–10, Bölüm 4: Kilitli Fayl Ağacı, Bölüm 5: Sabit JSON Sözleşmesi) və `HANDOFF.md` estafet qaydalarına %100 uyğun şəkildə tərtib edilib.

---

## 1. İcra Konteksti, Hədəf və Sərt Sərhədlər

### Həftə 4 Əsas Hədəf
Domen almadan (`https://vibescan-tau-drab.vercel.app` Frontend + `https://vibescan-api-production-8196fcc3.up.railway.app` Backend) və **0 AZN / $0 büdcə ilə** (heç bir pullu servis, pullu SMTP/Resend, ödəniş şlyuzu, Redis, Celery və ya əlavə infrastruktur qoşmadan) **KeyHound**-u passiv "waitlist demo" vəziyyətindən çıxarıb real istifadəçilər üçün **tam işlək, özünəxidmət (self-serve) təhlükəsizlik auditi, düzəliş və canlı yoxlama (fix-verification) məhsuluna** çevirmək.

### Komanda və Estafet Cədvəli (Zero-Conflict Qovluq İzolyasiyası)

| Geliştirici | İş Günləri | Gündəlik Limit | İcazəli Qovluqlar (Zero-Conflict) | Deploy Hədəfi |
| :--- | :--- | :--- | :--- | :--- |
| **Cavidan (Backend)** | Gün 1, Gün 3, Gün 5 | Max 3–4 saat | Yalnız `backend/` (`frontend/` və `contracts/mock_report.json` toxunulmazdır) | Railway (`vibescan-api`) |
| **Cavid (Frontend)** | Gün 2, Gün 4, Gün 6 | Max 3–4 saat | Yalnız `frontend/`, `test_urls.txt`, `BUGS.md` (`backend/` toxunulmazdır) | Vercel (`vibescan-tau-drab`) |
| **İkisi Birlikte** | Gün 7 (Bazar) | 20 dəq sinxron | **Kod yazmaq qadağandır.** `HANDOFF.md`, `BUGS.md` və `--aggregate-stats` yekun dəyərləndirilməsi | — |

### Pozulmaz Mühəndislik Qaydaları (`README.md` Qaydalar 1–10)
1. **Dəyişməz JSON Sözleşmesi:** `contracts/mock_report.json` (`ScanReport`, `Finding`, `ScanSummary`) 1:1 dəyişməz qalır.
2. **Yalnız Passiv Tarama:** Hədəf saytlara və Supabase/Firebase endpoint-lərinə yalnız `GET` və `HEAD` sorğuları (`ssrf_guard.py` üzərindən) göndərilir; `POST`/`PUT`/`PATCH`/`DELETE` qəti qadağandır.
3. **Sıfır-PII (Zero PII Retention):** Hədəf tətbiqlərdən qayıdan heç bir istifadəçi məlumatı (email, telefon, sətir dəyəri) loqlanmır və diske yazılmır; aşkarlanan gizli açarlar yalnız `ilk6...son4` formatında maskalanır.
4. **Rule 10 (İnsan Yoxlaması):** `backend/ssrf_guard.py`, `backend/scanners/rls_scan.py` və `backend/main.py` dəyişiklikləri push edilməzdən əvvəl Cavidan tərəfindən sətir-sətir manual yoxlanmalıdır.
5. **Gündəlik Git Disiplini:** Hər iş gününün əvvəlində `git pull origin main`, sonunda isə mütləq `HANDOFF.md` yenilənib `git commit && git push` edilir.

---

## 2. Texniki Audit — Mövcud Kod Bazasında Aşkarlanan 9 Konkret Boşluq

| # | Prioritet | Boşluq | Konkret Fayl Yolu |
| :---: | :---: | :--- | :--- |
| 1 | **P0** | Tam Rapor API Endpoint Uyğunsuzluğu (`HTTP 404` kontrakt xətası) | `frontend/src/lib/api.ts` vs `backend/main.py` |
| 2 | **P0** | Paylaşılan `/scan/[scanId]` Route-unun Yoxluğu və `ReportView`-un Yalnız Statik Demoya Bağlanması | `frontend/src/app/page.tsx` (`scan/[scanId]/page.tsx` yoxdur) |
| 3 | **P0** | "3 Pulsuz Yoxlama Yenidən-Skanı" (`Rescan`) Backend Endpoint-inin və Keş Bypass-ın Yoxluğu | `backend/main.py`, `backend/database.py` vs `frontend/src/lib/api.ts` |
| 4 | **P0** | Domen və Pullu Servis Olmadığı Üçün "Ölü Nöqtə" (Dead-End Waitlist) Axını | `backend/main.py`, `backend/schemas.py`, `frontend/src/components/UnlockModal.tsx` |
| 5 | **P1** | Alınmamış `keyhound.dev` Domeninin Hardcode Edilməsi və Canlı SVG Badge-in UI-a Qoşulmaması | `backend/main.py`, `frontend/src/components/TeaserView.tsx` |
| 6 | **P1** | Real AI Tətbiqlərində Passiv Skayner Boşluqları (Boş Cədvəllərdə Açıq OpenAPI, `/.env.local`, Inline HTML) | `backend/scanners/rls_scan.py`, `backend/fetcher.py`, `backend/scanners/keys_scan.py` |
| 7 | **P1** | Düzəlişdən Əvvəl/Sonra Müqayisə Ekranının (Before/After Diff) və `localStorage` Tarixçəsinin Yoxluğu | `frontend/src/components/ReportView.tsx`, `frontend/src/app/page.tsx` |
| 8 | **P2** | Sıfır-PII Aqreqat Statistikanın (`get_aggregate_stats`) Web API və Landing UI-a Çıxarılmaması | `backend/database.py`, `backend/main.py`, `frontend/src/app/page.tsx` |
| 9 | **P2** | İnteraktiv Düzəliş Checklist-i və Təhlükəsiz (Tokensiz) İctimai Paylaşım Ayrımının Yoxluğu | `frontend/src/components/ReportView.tsx`, `frontend/src/components/TeaserView.tsx` |

### Boşluqların Qısa Texniki Təhlili
1. **`[P0]` API Endpoint Uyğunsuzluğu:** `frontend/src/lib/api.ts` (`fetchUnlockedReport`, L1099–1116) `GET /api/scan/{scan_id}/report` çağırır, halbuki `backend/main.py` (`get_signed_full_report`, L1401–1455) `GET /api/report/{scan_id}` (`?token=` və ya `Authorization: Bearer`) gözləyir. İmzalanmış token olsa belə `404` alınır.
2. **`[P0]` `/scan/[scanId]` Yoxluğu:** `backend/main.py` (`--batch-triage`, L2380) və `/api/og/[scanId]` `/scan/scn_...` linklərinə əsaslanır, amma `frontend/src/app/scan/[scanId]/page.tsx` mövcud deyil (`404`). `frontend/src/app/page.tsx` (L384–400) isə `<ReportView />`-a yalnız statik `SAMPLE_DEMO_REPORT` ötürür.
3. **`[P0]` Rescan Endpoint & Keş Bypass Yoxluğu:** `backend/database.py` (L395) `rescan_count` sütununa, `frontend/src/lib/api.ts` (L1118–1136) isə `triggerPaidRescan()` (`POST /api/scan/{scan_id}/rescan`) metoduna malikdir, amma `backend/main.py`-da bu endpoint yoxdur (`404`). Üstəlik 90 saniyəlik `_SCAN_RESULT_CACHE` düzəlişdən dərhal sonra yenidən-skan edən istifadəçiyə köhnə nəticəni qaytarır.
4. **`[P0]` Dead-End Waitlist:** `POST /api/unlock-request` (`backend/main.py`, L1525–1609) və `UnlockModal.tsx` (L179–205) email yazan istifadəçini yalnız `"queued"` ekranında saxlayır. $0 xərcli **Instant Email-Gated Beta Unlock** (`INSTANT_UNLOCK_ENABLED=true` olduqda cavabda HMAC `unlock_token` qaytarılması) olmadan istifadəçi öz real düzəliş kodunu görə bilmir.
5. **`[P1]` `keyhound.dev` & SVG Badge:** `backend/main.py` (L2295, L2446) alınmamış `https://keyhound.dev` URL-ni default edir (`https://vibescan-tau-drab.vercel.app` əvəzinə). `TeaserView.tsx` (L234–237) isə hazır `GET /api/badge/{hostname}.svg` (`backend/main.py`, L1458) əvəzinə statik `img.shields.io` və `1200x630` `/api/og/` şəklini badge kimi verir.
6. **`[P1]` Skayner Boşluqları:** `rls_scan.py` (L1168–1176) cədvəl `0` sətir qaytardıqda anonim `/rest/v1/` OpenAPI sxeminin həssas cədvəl/sütun strukturunu ifşa etməsini ötürür; `fetcher.py` kök probe-larında `/.env.local` və `/openapi.json` yoxdur; `keys_scan.py`-da `site.html` inline `<script>` (`__NEXT_DATA__` / `self.__next_f`) gizli açar sızmalarının tam əhatəsi bərkidilməlidir.
7. **`[P1]` Before/After Diff & `localStorage`:** `ReportView.tsx` və `page.tsx` yalnız `sessionStorage` saxlayır (tab bağlananda itir) və yenidən-skan zamanı hansı boşluğun bağlandığını (`Resolved`) vs. qaldığını (`Still Exposed`) göstərmir.
8. **`[P2]` `GET /api/stats` Yoxluğu:** `database.py`-da hazır olan `get_aggregate_stats()` funksiyası keşlənmiş `GET /api/stats` endpoint-i kimi açılmayıb və `page.tsx`-də canlı sosial sübut göstərilmir.
9. **`[P2]` Checklist & Təhlükəsiz Paylaşım:** `ReportView.tsx` və `TeaserView.tsx`-də tapıntı üzrə *"Mark as Fixed & Key Rotated"* irəliləyiş izləməsi və gizli tokeni sızdırmayan 1-klikli *"Share Public Summary"* düyməsi yoxdur.

---

## 3. Həftə 4 Sabit API və Veri Kontraktları (Backend $\leftrightarrow$ Frontend)

1. **`ScanReport` (`contracts/mock_report.json`):** 100% dəyişməz qalır.
2. **`POST /api/unlock-request` (`UnlockResponse`):**
   - Request: `{"scan_id": "scn_...", "email": "founder@app.com"}`
   - Response (`200 OK`):
     ```json
     {
       "status": "queued",
       "message": "Instant beta access unlocked. Your full security audit and 3 free verification re-scans are ready.",
       "unlock_token": "1769900000.report.<64_hex_hmac>",
       "rescans_remaining": 3
     }
     ```
   - *Qeyd:* `INSTANT_UNLOCK_ENABLED=false` və ya `REPORT_SIGNING_SECRET` təyin edilmədikdə `unlock_token: null` qaytarır (tam geriyə uyğun).
3. **`GET /api/report/{scan_id}`:**
   - Auth: `Authorization: Bearer <unlock_token>` (və ya `?token=<unlock_token>`)
   - Response (`200 OK`): Tam açılmış `ScanReport` + Header-lər `Cache-Control: private, no-store` və `X-Rescans-Remaining: <0..3>` (`Access-Control-Expose-Headers` daxilində).
   - Xətalar: `403` (etibarsız/vaxtı keçmiş token), `404` (tapılmadı).
4. **`POST /api/scan/{scan_id}/rescan`:**
   - Auth: `Authorization: Bearer <unlock_token>` (və ya `?token=<unlock_token>`)
   - Request Body: `{}` və ya `{"scan_id": "scn_..."}`
   - Davranış: `_SCAN_RESULT_CACHE` bypass edilir, `rescan_count < 3` atomik yoxlanılır və artırılır, eyni `scan_id` yenilənir.
   - Response (`200 OK`): Tam açılmış yeni `ScanReport` + `X-Rescans-Remaining: <2|1|0>` (`Cache-Control: private, no-store`).
   - Limit bitdikdə: `HTTP 429` (`{"detail": "Maximum 3 free verification re-scans reached for this audit. Run a new scan from the home page."}`).
5. **`GET /api/stats` (`PublicStatsResponse` — 60s RAM keşli, Sıfır-PII):**
   ```json
   {
     "total_scans": 124,
     "completed_scans": 118,
     "critical_or_high_scans": 31,
     "avg_scan_time_ms": 4820
   }
   ```
6. **Gün 3 Yeni Tapıntı ID-ləri (Gün 4 `fixGuides.ts` sinxronizasiyası üçün):**
   - `fnd_rls_openapi_schema_exposed` (`module: "rls_scan"`, `severity: "medium"`, `fix_type: "supabase_rls"`)
   - `fnd_env_local_exposed` (`module: "keys_scan"`, `severity: "critical"`, `fix_type: "supabase_service_role"`)
   - `fnd_openapi_json_exposed` (`module: "sourcemap_scan"`, `severity: "medium"`, `fix_type: "source_maps"`)

---

## 4. Asılılıq Zənciri Xəritəsi (Estafet Axını)

```text
Gün 1 (Cavidan - Backend)
  ├── POST /api/unlock-request -> unlock_token + rescans_remaining
  ├── POST /api/scan/{id}/rescan -> 3-limit + cache bypass + X-Rescans-Remaining
  └── PUBLIC_SITE_URL -> https://vibescan-tau-drab.vercel.app
         │
         ▼
Gün 2 (Cavid - Frontend)
  ├── api.ts -> GET /api/report/{id} fix + unlock_token + rescan header
  ├── /scan/[scanId]/page.tsx -> dinamik OG + real ReportView / TeaserView
  └── UnlockModal -> email yazan kimi anında real ReportView-a keçid
         │
         ▼
Gün 3 (Cavidan - Backend)
  ├── rls_scan.py -> boş cədvəllərdə açıq OpenAPI sxemi (medium)
  ├── fetcher.py & keys_scan.py -> /.env.local, /openapi.json, inline <script>
  └── GET /api/stats -> 60s keşli sıfır-PII statistika
         │
         ▼
Gün 4 (Cavid - Frontend)
  ├── ReportView -> "Verify Fix (Rescan)" + Before/After Diff UI
  ├── TeaserView & fixGuides -> canlı /api/badge/{host}.svg + yeni şablonlar
  └── page.tsx -> canlı /api/stats zolağı + localStorage "Recent Audits"
         │
         ▼
Gün 5 (Cavidan - Backend)
  ├── 50 real AI saytda --batch-triage -> 0 false-positive, < 25s
  ├── database.py --prune 30 + genişləndirilmiş --smoke-test
  └── Rule 10 manual audit + canlı Railway production yoxlaması
         │
         ▼
Gün 6 (Cavid - Frontend)
  ├── ReportView -> İnteraktiv Düzəliş Checklist-i + Tokensiz "Share Public Summary"
  ├── Pulsuz Beta şəffaflıq mətnləri (UI + /legal/*)
  └── 15-20 real URL ilə canlı E2E QA (375px & 1440px) + BUGS.md bağlanışı
```

---

## 5. Gün-Gün Detallı İcra Planı (Gün 1 – Gün 6)

### GÜN 1 — Cavidan (Backend | max 3–4 saat)
**Fokus:** *Sıfır-xərcli Instant Beta Unlock, 3 limitli Verification Rescan API və canlı Vercel URL uyğunlaşdırması (Gün 2-nin bazası).*
*Başlanğıc:* `git pull origin main`

1. **Email Qarşılığında Pulsuz Beta `unlock_token` Qaytarılması (`INSTANT_UNLOCK_ENABLED`) (~60 dəq)**
   - **Fayl yolu:** `backend/schemas.py`, `backend/main.py`, `backend/.env.example`
   - **Texniki İcra:** `ScanReport` şemasına toxunmadan `UnlockResponse` modelinə `unlock_token: str | None = None` və `rescans_remaining: int = 3` əlavə et. `INSTANT_UNLOCK_ENABLED=true` (default `true`) olduqda `POST /api/unlock-request` email-i SQLite-a yazıb Zero-PII Telegram alert göndərdikdən dərhal sonra `mint_report_token(scan_id, days=30)` ilə token yaradıb cavabda qaytarsın (`REPORT_SIGNING_SECRET` yoxdursa fail-open etmədən `unlock_token=None` qaytarsın).
   - **Done meyarı:** `POST /api/unlock-request` həm `status="queued"` saxlayır, həm də `REPORT_SIGNING_SECRET` aktiv olduqda keçərli HMAC `unlock_token` qaytarır; həmin tokenlə `GET /api/report/{scan_id}` `200 OK` tam rapor verir.

2. **Keş-Bypass Edən `POST /api/scan/{scan_id}/rescan` Endpoint-i və Atomik 3-Rescan Limiti (~90 dəq)**
   - **Fayl yolu:** `backend/database.py`, `backend/main.py`
   - **Texniki İcra:** `database.py`-da `scans.rescan_count` sütununu atomik yoxlayıb artıran `consume_rescan_quota(scan_id, max_rescans=3)` və `get_rescan_count(scan_id)` helper-ləri yaz. `main.py`-da `POST /api/scan/{scan_id}/rescan` yarat: `Bearer` və ya `?token=` HMAC tokeni doğrulansın (`403` etibarsız), limit `>= 3` olduqda `HTTP 429` qaytarsın, `_SCAN_RESULT_CACHE`-i **bypass və yeniləyərək** bazadakı `target_url`-i yenidən skan etsin, eyni `scan_id` üzərində `record_scan` ilə yadda saxlasın və tam `ScanReport` + `X-Rescans-Remaining` header-i (`Access-Control-Expose-Headers`-ə əlavə edilmiş) qaytarsın. `GET /api/report/{scan_id}` cavabına da `X-Rescans-Remaining` əlavə et.
   - **Done meyarı:** Eyni `scan_id` + keçərli tokenlə 3 ardıcıl `POST /api/scan/{id}/rescan` `200 OK` (`X-Rescans-Remaining: 2, 1, 0`) qaytarır, 4-cü cəhd `429` qaytarır, 90s keş köhnə nəticəni saxlamır.

3. **Canlı Vercel URL Default-u, Reqressiya Testləri və Rule 10 Auditi (~45 dəq)**
   - **Fayl yolu:** `backend/main.py`, `backend/tests/test_security.py`, `backend/.env.example`
   - **Texniki İcra:** `--batch-triage` `--site-url` və `PUBLIC_SITE_URL` default dəyərini `https://vibescan-tau-drab.vercel.app` et. `test_security.py` daxilinə `InstantUnlock` və `VerificationRescan` (HMAC qorunması, 3-limit, keş bypass) unit testlərini əlavə et; Rule 10 üzrə `main.py` dəyişikliklərini sətir-sətir yoxla.
   - **Done meyarı:** `backend/.venv/bin/python -m unittest backend/tests/test_security.py -v` 100% `OK` keçir; `frontend/` və `contracts/mock_report.json` üzərində `git diff` sıfırdır.

4. **Handoff və Deploy (Məcburi Son Maddə) (~15 dəq)**
   - **Fayl yolu:** `HANDOFF.md`
   - **Texniki İcra:** `HANDOFF.md` yenilə (görülən iş + sabahkı developer Cavid üçün `UnlockResponse.unlock_token`, `GET /api/report/{scan_id}`, `POST /api/scan/{scan_id}/rescan` və `X-Rescans-Remaining` API/kontrakt qeydi) və `git commit && git push`.
   - **Done meyarı:** Commit `origin/main`-dədir, Railway redeploy olub və `/api/health` `200 OK` qaytarır.

---

### GÜN 2 — Cavid (Frontend | max 3–4 saat)
**Fokus:** *Kontrakt xətasının düzəlişi, `/scan/[scanId]` səhifəsi və email yazan kimi real raporun anında açılması (Gün 1-in bazası üstündə).*
*Başlanğıc:* `git pull origin main`

1. **`api.ts` Endpoint Düzəlişi (`GET /api/report/{scan_id}`) və Token/Rescan Parserləri (~45 dəq)**
   - **Fayl yolu:** `frontend/src/lib/api.ts`, `frontend/src/types/report.ts`
   - **Texniki İcra:** `fetchUnlockedReport()` daxilindəki `/api/scan/${scanId}/report` yolunu `/api/report/${encodeURIComponent(validatedScanId)}` olaraq düzəlt. `UnlockResponse` tipinə `unlock_token?: string | null` və `rescans_remaining?: number` əlavə et. `triggerPaidRescan()` metodunun `X-Rescans-Remaining` header-ini oxuya bilməsi üçün `triggerVerificationRescan()` wrapper-i (və ya opsional callback/obyekt) əlavə et (`ScanReport` tipi dəyişməz qalır).
   - **Done meyarı:** `fetchUnlockedReport` və `requestReportUnlock` Gün 1-in Backend endpoint-ləri ilə xətasız (`200 OK`) işləyir, `npm --prefix frontend run typecheck` `0` xəta verir.

2. **Paylaşıla Bilən `/scan/[scanId]` Səhifəsi və Dinamik OG Sosial Kart Bağlantısı (~90 dəq)**
   - **Fayl yolu:** `frontend/src/app/scan/[scanId]/page.tsx` *(yeni App Router səhifəsi)*
   - **Texniki İcra:** Dinamik `generateMetadata` ilə `/api/og/${scanId}` şəklini `openGraph.images` və `twitter.images`-ə bağla. Səhifə açıldıqda `?token=...` query parametri (və ya həmin `scanId` üçün `localStorage`-da saxlanmış token) varsa `fetchUnlockedReport(scanId, token)` çağırıb **real `<ReportView />`** göstər (URL-dəki `?token=` parametrini `window.history.replaceState` ilə təmizləyib `localStorage`-a köçür ki, ekran paylaşılarkən token sızmasın); token yoxdursa və ya `403` qaytarırsa `fetchPublicScanTeaser(scanId)` ilə `<TeaserView />` göstər.
   - **Done meyarı:** `/scan/scn_...` həm tokensiz (ictimai Teaser + düzgün `/api/og/scn_...` meta teqləri), həm də keçərli tokenlə (real açılmış Rapor) `HTTP 200` ilə problemsiz render olunur.

3. **Ana Səhifə və `UnlockModal`-dan Real Açılmış Rapora Birbaşa Keçid (~60 dəq)**
   - **Fayl yolu:** `frontend/src/components/UnlockModal.tsx`, `frontend/src/app/page.tsx`
   - **Texniki İcra:** `UnlockModal`-da email göndərildikdə `response.unlock_token` gəlirsə, tokeni `localStorage`-da (`keyhound_unlock_tokens_v1` map-ində `scanId -> token`) saxla və istifadəçini dərhal `/scan/${scanId}` üzərindəki **öz real açılmış raporuna** yönləndir (`SAMPLE_DEMO_REPORT` yalnız `"Preview sample demo report"` klikləndikdə göstərilsin). `unlock_token` `null` olarsa mövcud `"Request Received"` ekranı fallback kimi qalsın.
   - **Done meyarı:** Canlı saytı skan edib email yazan istifadəçi 1 saniyə içində öz həqiqi tapıntılarını (`evidence`, SQL, Master Fix Prompt, PDF/MD export) ekranda açıq görür.

4. **Handoff və Deploy (Məcburi Son Maddə) (~15 dəq)**
   - **Fayl yolu:** `HANDOFF.md`
   - **Texniki İcra:** `HANDOFF.md` yenilə (görülən iş + sabahkı developer Cavidan üçün `/scan/[scanId]` URL strukturu, token saxlama davranışı və Gün 3-də lazım olan `GET /api/stats` / skayner kontrakt qeydi) və `git commit && git push`.
   - **Done meyarı:** `npm --prefix frontend run build` xətasız keçib, commit `origin/main`-dədir və canlı Vercel-də `/scan/[scanId]` işləyir.

---

### GÜN 3 — Cavidan (Backend | max 3–4 saat)
**Fokus:** *Real tətbiqlər üçün skayner dərinliyinin artırılması (boş cədvəl OpenAPI sızması, `/.env.local`, `/openapi.json`, inline HTML) və sıfır-PII `GET /api/stats` (Gün 4-ün bazası).*
*Başlanğıc:* `git pull origin main`

1. **Supabase Açıq OpenAPI Sxem Sızması Detektoru (`rls_scan.py`) (~60 dəq)**
   - **Fayl yolu:** `backend/scanners/rls_scan.py`
   - **Texniki İcra:** Cədvəllərdən `0` sətir qayıtdığı üçün `critical` RLS tapıntısı çıxmadığı halda belə, əgər anonim `GET /rest/v1/` OpenAPI sxemi açıqdırsa və daxilində həssas cədvəl/sütun tərkibi (`users`, `payments`, `orders`, `api_keys`, `password`, `stripe` və s.) görünürsə, bir ədəd birləşdirilmiş `medium` tapıntı (`id="fnd_rls_openapi_schema_exposed"`, `fix_type="supabase_rls"`) yarat (yalnız həssas cədvəl/sütun adlarını sadala; yalnız `posts`/`products` kimi public cədvəllər olduqda sus). Rule 10 üzrə manual yoxla.
   - **Done meyarı:** Həssas cədvəlləri boş olan, amma PostgREST OpenAPI sxemi anonim açıq qalan Supabase layihələrində dəqiq `medium` tapıntı çıxır; yalnız public cədvəlli layihələrdə `0` false-positive qalır.

2. **Passiv `/.env.local` & `/openapi.json` Kök Yoxlaması və İinline HTML Gizli Açar Skanı (~75 dəq)**
   - **Fayl yolu:** `backend/fetcher.py`, `backend/scanners/keys_scan.py`
   - **Texniki İcra:** `fetcher.py`-dakı `2.5s` paralel root probe siyahısına passiv `GET /.env.local` (`/.env` ilə eyni sərt qayda: `>= 2` `KEY=` sətiri, `text/html` rəddi, yalnız açar adları çıxarılıb dəyərlərin dərhal RAM-dan silinməsi — `CRITICAL`, `id="fnd_env_local_exposed"`) və `GET /openapi.json` (yalnız `application/json` + etibarlı `"openapi"`/`"paths"` açarları və həssas daxili endpoint-lər olduqda — `MEDIUM`, `id="fnd_openapi_json_exposed"`, `sourcemap_scan`) əlavə et. `keys_scan.py`-ın `site.html` içindəki inline `<script>` (`__NEXT_DATA__` / `self.__next_f`) bloklarında qalan gizli açarları da (dublikatsız SHA-256 ilə) tutduğunu təmin et.
   - **Done meyarı:** SPA HTML `200 OK` fallback saytlarında `0` false-positive verir; həqiqi `/.env.local` və inline `<script>` gizli açar sızmalarını maskalanmış (`ilk6...son4`) şəkildə tutur.

3. **Keşlənmiş Sıfır-PII `GET /api/stats` Endpoint-i və Test Paketi (~60 dəq)**
   - **Fayl yolu:** `backend/main.py`, `backend/schemas.py`, `backend/tests/test_security.py`
   - **Texniki İcra:** `database.py`-dakı mövcud `get_aggregate_stats()` bazasında 60 saniyə RAM-keşli, IP rate-limitli (`120/saat`), sıfır-PII `GET /api/stats` endpoint-i aç (`total_scans`, `completed_scans`, `critical_or_high_scans`, `avg_scan_time_ms` qaytarır — heç bir URL, email və ya `scan_id` açıqlamır). Bütün Gün 3 funksiyaları üçün `test_security.py`-a unit testlər əlavə et.
   - **Done meyarı:** `GET /api/stats` `< 10ms` (keşdən) cavab verir, sıfır PII qaytarır və bütün backend unit testləri `OK` keçir.

4. **Handoff və Deploy (Məcburi Son Maddə) (~15 dəq)**
   - **Fayl yolu:** `HANDOFF.md`
   - **Texniki İcra:** `HANDOFF.md` yenilə (görülən iş + sabahkı developer Cavid üçün `GET /api/stats` JSON sxemi, canlı `GET /api/badge/{hostname}.svg` istifadəsi və yeni `fnd_rls_openapi_schema_exposed` / `fnd_env_local_exposed` / `fnd_openapi_json_exposed` tapıntı ID-ləri üzrə kontrakt qeydi) və `git commit && git push`.
   - **Done meyarı:** Commit `origin/main`-dədir və canlı Railway-də `GET /api/stats` `200 OK` qaytarır.

---

### GÜN 4 — Cavid (Frontend | max 3–4 saat)
**Fokus:** *Canlı "Verify Fix (Rescan)" Before/After müqayisə UI-ı, real SVG Badge qoşulması, yeni Fix Guides və canlı telemetriya + `localStorage` tarixçəsi (Gün 1 & 3-ün bazası üstündə).*
*Başlanğıc:* `git pull origin main`

1. **`ReportView` Daxilində Canlı "Verify Fix (Re-scan)" Düyməsi və Before/After Diff Paneli (~75 dəq)**
   - **Fayl yolu:** `frontend/src/components/ReportView.tsx`, `frontend/src/app/scan/[scanId]/page.tsx`
   - **Texniki İcra:** Açılmış real rapor ekranında (`!isDemoPreview` və token mövcud olduqda) **"Verify Fix — Re-scan Live URL (`N` free left)"** düyməsini aktivləşdir. Yenidən-skan bitdikdə əvvəlki tapıntı siyahısı ilə yeni tapıntı siyahısını `finding.id` üzrə müqayisə edib yuxarıda aydın nəticə kartı göstər: bağlananlar yaşıl **`Resolved ✅`**, hələ açıq qalanlar **`Still Exposed ⚠️`**; əgər `critical === 0 && high === 0` olubsa birbaşa təbrik + canlı `"Protected by KeyHound"` badge kodunu göstər.
   - **Done meyarı:** İstifadəçi yenidən-skan düyməsinə basdıqda real skan gedir, qalan limit (`2 left`, `1 left`, `0 left`) yenilənir və bağlanan/qalan tapıntı fərqi ekranda görünür.

2. **Canlı Backend SVG Badge (`/api/badge/{hostname}.svg`) və Gün 3-ün Yeni `fixGuides` Şablonları (~60 dəq)**
   - **Fayl yolu:** `frontend/src/components/TeaserView.tsx`, `frontend/src/components/ReportView.tsx`, `frontend/src/lib/fixGuides.ts`
   - **Texniki İcra:** `TeaserView` (və təmizlənmiş `ReportView`) içindəki statik `img.shields.io` və `/api/og/` badge kodlarını canlı `${API_BASE_URL}/api/badge/${hostname}.svg` şəkli və `${SITE_BASE_URL}/scan/${report.scan_id}` linki ilə əvəzlə (canlı `<img />` preview daxil). `fixGuides.ts` daxilinə Gün 3-də əlavə olunan `fnd_rls_openapi_schema_exposed`, `/.env.local` və `/openapi.json` tapıntıları üçün dəqiq kopyalanan düzəliş kodları və AI prompt şablonları əlavə et.
   - **Done meyarı:** Kopyalanan Markdown/HTML badge kodu birbaşa canlı Backend SVG endpoint-ini göstərir və bütün yeni tapıntı növləri öz spesifik düzəliş şablonuna yönlənir.

3. **Ana Səhifədə Canlı Telemetriya Zolağı (`GET /api/stats`) və `localStorage` "Recent Audits" (~60 dəq)**
   - **Fayl yolu:** `frontend/src/lib/api.ts`, `frontend/src/app/page.tsx`
   - **Texniki İcra:** `api.ts`-ə `fetchPublicStats()` əlavə et (uğursuz olarsa UI-ı bloklamadan səssiz gizlənsin) və ana səhifədə hero bölməsinin altında yüngül statistika sətiri göstər. Bundan əlavə, istifadəçinin etdiyi son 5 skanın yalnız sıfır-həssas xülasəsini (`scan_id`, `url`, `scanned_at`, `summary`, açılıbsa status etiketi) `localStorage`-da saxlayıb ana səhifədə **"Recent Audits on This Device"** siyahısı kimi göstər ki, 1 kliklə `/scan/[scanId]` səhifəsinə qayıda bilsin (silmə `"Clear history"` düyməsi ilə).
   - **Done meyarı:** Səhifə yeniləndikdə və ya tab bağlanıb açıldıqda istifadəçi əvvəlki skanına 1 kliklə qayıda bilir; `/api/stats` rəqəmləri canlı göstərilir.

4. **Handoff və Deploy (Məcburi Son Maddə) (~15 dəq)**
   - **Fayl yolu:** `HANDOFF.md`
   - **Texniki İcra:** `HANDOFF.md` yenilə (görülən iş + sabahkı developer Cavidan üçün 50 saytlıq real sahə testi zamanı yoxlanmalı yeni UI axınları və API/kontrakt qeydi) və `git commit && git push`.
   - **Done meyarı:** `npm --prefix frontend run typecheck && npm --prefix frontend run build` `0` xəta ilə keçib və dəyişikliklər canlı Vercel-dədir.

---

### GÜN 5 — Cavidan (Backend | max 3–4 saat)
**Fokus:** *50 real AI veb tətbiqi üzərində sahə sınağı, false-positive sıfırlama, SQLite disk qorunması və canlı E2E smoke suite (Gün 6-nın bazası).*
*Başlanğıc:* `git pull origin main`

1. **50 Real AI Tətbiqi üzərində `--batch-triage` Sınağı və Skayner Dəqiqləşdirməsi (~90 dəq)**
   - **Fayl yolu:** `backend/scanners/keys_scan.py`, `backend/scanners/rls_scan.py`, `backend/scanners/sourcemap_scan.py`, `backend/fetcher.py`
   - **Texniki İcra:** İctimai paylaşılmış 50 real AI-quruluşlu tətbiq URL-i üzərində (izolyasiya olunmuş `/tmp` DB ilə) `backend/main.py --batch-triage ... --site-url https://vibescan-tau-drab.vercel.app --concurrency 3` işlət. Çıxan bütün tapıntıları və `partial`/`failed` hallarını analiz et; hər hansı vendor bundle, framework chunk, qeyri-standart CSP/CORS və ya Supabase edge-case false-positive verirsə skayner filtrlərini bərkit.
   - **Done meyarı:** 50 real URL-də `0` HTTP 500 çöküşü, orta skan vaxtı `< 8s` (maksimum `< 25s`) və yoxlanılmış tapıntılarda `0` false-positive `Critical`/`High`.

2. **Pulsuz Disk Həcmi Üçün SQLite Avto-Təmizləmə (`--prune`) və Genişləndirilmiş `--smoke-test` (~60 dəq)**
   - **Fayl yolu:** `backend/database.py`, `backend/main.py`, `backend/tests/test_security.py`
   - **Texniki İcra:** `database.py`-a `prune_old_unclaimed_scans(max_age_days=30)` funksiyası və `--prune [DAYS]` CLI rejimi əlavə et (`unlock_requests` cədvəlində qeydi olan skanlara **toxunmadan** yalnız 30 gündən köhnə sahibsiz skanları silib WAL checkpoint etsin). `main.py --smoke-test` skriptinə `GET /api/stats`, `GET /api/badge/{host}.svg`, `GET /api/scan/{id}` və HMAC yoxlamalarını əlavə et.
   - **Done meyarı:** `database.py --prune 30` sahibsiz köhnə qeydləri təmizləyir, `unlock_requests` bağlı qeydləri 100% qoruyur; unit testlər və canlı `--smoke-test` tam `PASS` verir.

3. **Canlı Railway Production Konfiqurasiya və Rule 10 Təhlükəsizlik Auditi (~45 dəq)**
   - **Fayl yolu:** `backend/ssrf_guard.py`, `backend/scanners/rls_scan.py`, `backend/main.py`
   - **Texniki İcra:** Rule 10 üzrə həftə ərzində dəyişən 3 kritik faylı sətir-sətir yoxla (`GET`/`HEAD` xaricində heç bir xarici sorğu yoxdur, PII loqlanmır). Canlı Railway mühitində `INSTANT_UNLOCK_ENABLED=true`, `PAYWALL_ENABLED=true`, `ENABLE_DOCS=false`, `DATABASE_PATH=/data/vibescan.db`, `REPORT_SIGNING_SECRET` və `ALERT_WEBHOOK_URL` aktivliyini canlı smoke test ilə təsdiqlə.
   - **Done meyarı:** Canlı Railway API-yə qarşı `--smoke-test https://vibescan-api-production-8196fcc3.up.railway.app --origin https://vibescan-tau-drab.vercel.app --verify-unlock` `0` xəta ilə keçir.

4. **Handoff və Deploy (Məcburi Son Maddə) (~15 dəq)**
   - **Fayl yolu:** `HANDOFF.md`
   - **Texniki İcra:** `HANDOFF.md` yenilə (görülən iş + 50 saytlıq triage xülasəsi, canlı test üçün hazır `scan_id` nümunələri və sabahkı developer Cavid üçün son buraxılış API/kontrakt qeydi) və `git commit && git push`.
   - **Done meyarı:** Bütün backend testləri yaşıl, commit `origin/main`-dədir və canlı Railway tam stabildir.

---

### GÜN 6 — Cavid (Frontend | max 3–4 saat)
**Fokus:** *İnteraktiv Düzəliş Checklist-i, Təhlükəsiz İctimai Paylaşım ("Share Audit"), Hüquqi Şəffaflıq və Canlı E2E QA bağlanışı (Gün 5-in təmiz canlı API bazası üstündə).*
*Başlanğıc:* `git pull origin main`

1. **İnteraktiv Düzəliş İzləmə Checklist-i və Təhlükəsiz İctimai Paylaşım Düyməsi (~60 dəq)**
   - **Fayl yolu:** `frontend/src/components/ReportView.tsx`, `frontend/src/components/TeaserView.tsx`
   - **Texniki İcra:** `ReportView`-dakı hər tapıntı kartına `localStorage`-da (`keyhound_checklist_${scan_id}`) saxlanan **"Mark as Fixed & Key Rotated"** checkbox-u və yuxarıda **`X of Y issues remediated`** proqres göstəricisi əlavə et. Həm `TeaserView`, həm də `ReportView` başlığına **"Share Public Summary"** düyməsi əlavə et — həmişə **tokensiz** `${SITE_BASE_URL}/scan/${report.scan_id}` linkini kopyalasın ki, qurucu öz audit xülasəsini komandası və ya X/Reddit ilə paylaşarkən gizli `unlock_token` sızmasın.
   - **Done meyarı:** Tapıntılar işarələndikdə proqres bar yenilənir və səhifə yenilənəndə qalır; "Share Public Summary" kopyalanan URL-də heç vaxt `token` olmur.

2. **Pulsuz Beta Şəffaflıq Yeniləməsi (UI & Hüquqi Mətn Uyğunluğu) (~45 dəq)**
   - **Fayl yolu:** `frontend/src/components/TeaserView.tsx`, `frontend/src/components/UnlockModal.tsx`, `frontend/src/app/legal/terms/page.tsx`
   - **Texniki İcra:** Ödəniş şlyuzu qoşulana qədər istifadəçini çaşdırmamaq üçün CTA və modal mikro-mətnlərini aydınlaşdır (*"Free During Public Beta ($19 value — $0 today, instant email unlock + 3 free verification re-scans)"*), beləliklə istifadəçi kart tələb olunmadığını və email yazan kimi raporun dərhal açılacağını görüb yüksək konversiya ilə istifadə etsin.
   - **Done meyarı:** İstifadəçi axınında heç bir aldadıcı və ya yarımçıq ödəniş addımı yoxdur; bütün `/legal/*` səhifələri və `UnlockModal` 100% eyni şəffaf şərtləri əks etdirir.

3. **Canlı Vercel + Railway üzərində Tam E2E İstifadəçi Yolu QA (`375px` Mobil & `1440px` Desktop) (~90 dəq)**
   - **Fayl yolu:** `test_urls.txt`, `BUGS.md`
   - **Texniki İcra:** Canlı `https://vibescan-tau-drab.vercel.app` üzərindən 15–20 real tətbiqlə tam zənciri yoxla: `URL Skan -> Teaser -> Email ilə Anında Açılış -> Real Rapor -> Master Prompt & PDF/MD Export -> Checklist -> Verify Fix (Rescan) -> Tokensiz /scan/[scanId] Paylaşımı & OG Şəkli -> Canlı SVG Badge -> Recent Audits`. Mobil (`375px`) daşma və UI xətası çıxarsa dərhal həll et və `BUGS.md`-də yekun QA cədvəlini bağla.
   - **Done meyarı:** `BUGS.md`-də `0 [OPEN]` P0/P1 xəta var; `npm --prefix frontend run typecheck && npm --prefix frontend run build` `0` xəta ilə keçir.

4. **Handoff və Deploy (Məcburi Son Maddə) (~15 dəq)**
   - **Fayl yolu:** `HANDOFF.md`
   - **Texniki İcra:** `HANDOFF.md` yenilə (görülən iş + Həftə 4 yekun E2E QA nəticələri, canlı axın metrikləri və növbəti həftə üçün API/kontrakt qeydi) və `git commit && git push`.
   - **Done meyarı:** Commit `origin/main`-dədir, canlı Vercel və Railway tam sinxron işləyir və Həftə 4 buraxılışı real istifadəçilər üçün tam hazırdır.

---

## 6. Həftə 4 Yekun Bitmə Meyarları (Definition of Done — DoD)

### Avtomatlaşdırılmış Yoxlama Komandaları
```bash
# Backend (Cavidan)
backend/.venv/bin/python -m unittest backend/tests/test_security.py -v
backend/.venv/bin/python backend/main.py --smoke-test https://vibescan-api-production-8196fcc3.up.railway.app --origin https://vibescan-tau-drab.vercel.app --verify-unlock
backend/.venv/bin/python backend/database.py --aggregate-stats

# Frontend (Cavid)
npm --prefix frontend run typecheck && npm --prefix frontend run build
```

### Məhsul və İstifadəçi Dəyəri Meyarları
- **0 Xərc & 0 Domen Asılılığı:** Bütün axın mövcud pulsuz Vercel + Railway infrastrukturunda 100% işləyir.
- **Tam Özünəxidmət (Self-Serve) Dövrü:** İstifadəçi URL-i skan edir $\rightarrow$ email yazır $\rightarrow$ dərhal real raporunu açır $\rightarrow$ düzəlişi tətbiq edir $\rightarrow$ **"Verify Fix"** ilə yenidən skan edib `Resolved ✅` görür $\rightarrow$ canlı **"Protected by KeyHound"** SVG badge-ini alır.
- **Sıfır Qəza & Sıfır False-Positive:** 50 real AI saytında `0` HTTP 500 və `0` saxta `Critical`/`High` xəbərdarlığı.
