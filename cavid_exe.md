# KeyHound (`keyhound.dev`) — Cavid İcra Planı (`cavid_exe.md`)

> **Layihə:** KeyHound (`keyhound.dev` — Həftə 3, Gün 6-da alınır və qoşulur; o vaxta qədər `NEXT_PUBLIC_SITE_URL` dinamik fallback ilə cari Vercel URL-də fasiləsiz işləyir).  
> **Rol & İş Günləri:** Frontend, Konversiya Arxitekturası, Dinamik OG/SEO, DevOps & Snayper Outbound Satış Lideri — **Gün 2 (Çərşənbə axşamı), Gün 4 (Cümə axşamı), Gün 6 (Şənbə)** (`5–7+ saat/gün` dərin mühəndislik + GTM).  
> **Sabit Xərc:** `$0/ay` (yalnız `keyhound.dev` `~$10–$12/il`).  
> **Qırmızı Xətlər:** Yalnız `frontend/`, `.github/workflows/ci.yml`, `BUGS.md`, `test_urls.txt`, Vercel/Cloudflare/MoR (`backend/` qadağandır) · `TeaserView` DOM-da sıfır canlı `evidence`/`fix_prompt` sızması · `375px` & `1440px` `0` horizontal overflow · Hər günün sonunda `tsc --noEmit` + `next build` `0` xəta və `HANDOFF.md` yenilənməsi.

---

## HƏFTƏ 3 — `fixGuides` v2 (18+ Provayder + PDF/MD İxrac), `KeyHound` Rebrendinqi, Dinamik `next/og` Mühərriki, `/scan/[id]` & `/report/[id]`, `keyhound.dev` + `demo.keyhound.dev` & MoR

### GÜN 2 (Çərşənbə axşamı) — `fixGuides` v2 (18+ Provayder + Dırnaqlı SQL + Master Prompt/PDF İxracı), `api.ts` Parity, CSP & GitHub Actions CI

1. **`frontend/src/lib/fixGuides.ts:20-43, 244-274` — PostgreSQL Dırnaqlı SQL & 18+ Provayder Snippet-ləri:**
   - `buildRlsSqlSnippet`: Bütün cədvəl və sütun identifikatorlarını sanitizasiya edib cüt dırnağa al (`public."order"`, `public."user"`, `"${safeOwner}"`) — rezerv söz sintaksis xətasını sıfırla. `SELECT`/`INSERT`/`UPDATE`/`DELETE` və Supabase Storage `storage.objects` RLS SQL şablonlarını əlavə et.
   - `getTailoredFixGuide(finding)`: `finding.title` və `finding.module`-u analiz edərək **18+ sızma növünə özəl** `.env.local` bölgüsü, Next.js Route Handler / Edge Function kodu və addım-addım təmir bələdçisi qaytar: Supabase `service_role`, OpenAI, Anthropic, Google Gemini, Stripe, Clerk, AWS, Firebase RTDB/Firestore Security Rules, PostgreSQL/MongoDB/Redis URI, Resend, SendGrid, Groq, Replicate, HuggingFace, GitHub PAT, Slack/Telegram Bot, açıq `.env` və `.git/HEAD`.

2. **`frontend/src/components/ReportView.tsx` & `frontend/src/app/globals.css` — Master Prompt, Markdown & PDF İxracı:**
   - `"Copy Master Cursor / Lovable Fix Prompt"` (bütün tapıntıları tək strukturlaşdırılmış sistem promptunda birləşdirən 1-klik düyməsi).
   - `"Download Markdown Audit (.md)"` (dərhal brauzerdə generasiya olunan fayl).
   - `@media print` korporativ ağ-fonlu `"Export / Print PDF Audit"` stili.

3. **`frontend/src/lib/api.ts:310-420` — `validateEmail` 1:1 Parity & Yeni Endpoint Metodları:**
   - `const EMAIL_LOCAL_PART_RE = /^[a-z0-9._%+-]+$/;` yoxlamasını əlavə et və `normalizedEmail: \`${localPart}@${asciiDomain}\`` qaytar.
   - Yeni müştəri metodlarını yaz: `fetchPublicScanTeaser(scanId)`, `fetchUnlockedReport(scanId, token)`, `triggerPaidRescan(scanId, token)`, `verifyCheckoutSession(sessionId)`.

4. **`frontend/next.config.ts:13-15` & `.github/workflows/ci.yml`:**
   - Production `connect-src`-dən `http://127.0.0.1:8000 http://localhost:8000` sil.
   - Hər push/PR-da paralel Backend (`unittest`) + Frontend (`typecheck` & `next build`) işlədən `.github/workflows/ci.yml` yarat; Vercel Dashboard-da GitHub App-i `javidanhasanov/Startupp` reposuna bağla.

5. **DoD & Yoxlama:**
   ```bash
   npm --prefix frontend run typecheck && npm --prefix frontend run build
   git add frontend/ .github/ && git commit -m "week3-day2: fixGuides v2 (18+ providers, quoted SQL, PDF/MD), api parity, CSP, CI" && git push origin main
   ```

---

### GÜN 4 (Cümə axşamı) — `KeyHound` Tam Rebrendinqi, Dinamik Edge `/api/og/[scanId]` Kart Mühərriki, Value-Gated Paywall & Asimptotik Loader

1. **Tam `KeyHound` Rebrendinqi & `384 KB` SVG Təmizliyi:**
   - `frontend/logo/` artıq qovluğunu sil (`git rm -r frontend/logo`).
   - Əlinin Gün 1 (`21:00`) Drive qovluğundan **`< 3 KB` `logo.svg`**, **`< 2 KB` `icon.svg`**, **`180×180` `apple-touch-icon.png`** fayllarını yerləşdir.
   - `layout.tsx`, `page.tsx`, bütün komponentlər və `/legal/terms`, `/legal/privacy`, `/legal/refund` səhifələrini **`KeyHound`** brendinə keçir (`NEXT_PUBLIC_SITE_URL` dinamik fallback ilə).

2. **`frontend/src/app/api/og/route.tsx` & `frontend/src/app/api/og/[scanId]/route.tsx` — Dinamik `next/og` `ImageResponse` Mühərriki:**
   - Hər paylaşılan `/scan/scn_...` linki üçün real-vaxtda `1200×630` qara/qırmızı yüksək-kontrastlı OG kart generasiya et (Cavidanın `GET /api/scan/{scanId}` datasından: məs: **`"target.lovable.app — 2 CRITICAL & 1 HIGH Leaks Found · Audited by KeyHound"`**; tapıntı yoxdursa yaşıl `#10B981` `"Clean — 0 Critical Leaks"`).

3. **`frontend/src/components/TeaserView.tsx` — Value-Gated Paywall & Semantik Risk Rəngləri:**
   - Qara `#000000`/`#0A0A0A` fonda semantik status rəngləri: `Critical` **`#EF4444`**, `High` **`#F59E0B`**, `Medium` **`#EAB308`**, `Clean` **`#10B981`**.
   - **Value-Gated Paywall:**
     - `critical > 0 || high > 0` → sübut/SQL/prompt **`$19 One-Time Emergency Fix Pack (includes 3 free verification re-scans)`** arxasında kilidli (DOM-da `0` canlı `evidence`/`fix_prompt`).
     - `critical === 0 && high === 0` → **HTTP Header düzəliş kodları (`vercel.json` / `next.config.ts`) 100% PULSUZ AÇIQ!** CTA: `"Get Free 'Protected by KeyHound' Badge"` + `"24/7 Deploy Guard Waitlist"`.

4. **`frontend/src/components/ScanLoader.tsx`, `page.tsx`, `layout.tsx`:**
   - `20000ms` xətti taymeri asimptotik əyri ilə əvəz et (`2.5s`-də `~72%`, API cavabı gələndə `250ms`-də `100%` `#10B981` yaşıl təsdiq).
   - Son skan tizerini `sessionStorage`-da saxla və footer/modaldakı bütün `/legal/*` linklərinə `target="_blank" rel="noopener noreferrer"` qoy.

5. **DoD & Yoxlama:** `/api/og` və `/api/og/[scanId]` `1200×630` `image/png` qaytarır; `TeaserView` SSR/DOM-da `0` gizli sızma; `375px` & `1440px` `0` overflow; `typecheck && build` `0` xəta.

---

### GÜN 6 (Şənbə) — `/scan/[scanId]` & `/report/[scanId]` Route-ları, `keyhound.dev` + İzolyasiyalı `demo.keyhound.dev`, MoR Müraciəti & İlk 20 Snayper DM

1. **`frontend/src/app/scan/[scanId]/page.tsx` & `frontend/src/app/report/[scanId]/page.tsx`:**
   - `/scan/[scanId]`: SSR `generateMetadata` (dinamik `/api/og/[scanId]` kartı ilə) + paylaşıla bilən tizer səhifəsi.
   - `/report/[scanId]`: `?token=...` ilə `GET /api/report/{scanId}?token=` çağırır, token Referer/history-yə sızmasın deyə dərhal `sessionStorage`-a köçürüb URL-dən `window.history.replaceState` ilə təmizləyir; `robots: { index: false, follow: false }` məcburi qurulur.

2. **`keyhound.dev` Domen Alışı, Cloudflare DNS/Email & İzolyasiyalı `demo.keyhound.dev`:**
   - `keyhound.dev` al (`~$10–$12/il` Cloudflare Registrar): `@` A `76.76.21.21` (Vercel), `www` CNAME `cname.vercel-dns.com` (`308` redirect), `api` CNAME (Cavidanın Railway target-i), `demo` CNAME `cname.vercel-dns.com`.
   - Cloudflare Email Routing (`$0`): `support@keyhound.dev` & `security@keyhound.dev` → `hsnovcavidan58@gmail.com`; MX yaşıl olan kimi `/legal/*` səhifələrindəki bütün `mailto:` linklərini **`support@keyhound.dev`** et.
   - **`demo.keyhound.dev`:** Xarici `excellentorg.lovable.app`-ı sil! Qəsdən işləksiz saxta test `service_role` JWT, saxta formatlı `sk-proj-...`, açıq `.js.map` və 1 dummy sətirli test endpoint-i olan mikro-sayt qaldır — `"Try live vulnerable demo"` basanda **real canlı skanda `2 Critical + 1 High + 1 Medium`** çıxsın!
   - `ScanForm.tsx` altında məcburi MoR icazə təsdiqi + **Polar.sh / Lemon Squeezy rəsmi müraciətini göndər!**

3. **50-URL Canlı QA & İlk 15–20 Snayper DM:**
   - `test_urls.txt`-i `50` təzə Lovable/Bolt/v0 URL-nə çatdır; Cavidanın `--batch-triage` siyahısından `Critical/High` çıxan **15–20 founder-ə** onların öz `https://keyhound.dev/scan/scn_...` kartlı linki ilə səmimi DM at.

4. **DoD & Yoxlama:** `keyhound.dev`, `api.keyhound.dev`, `demo.keyhound.dev`, `support@keyhound.dev` canlıdır; MoR müraciəti göndərilib; 15–20 DM çıxıb; `BUGS.md` və `HANDOFF.md` yenilənib.

---

## HƏFTƏ 4 — `"Verify My Fix"` Delta UI, Canlı SVG Badge, Polar/LS Embedded Checkout & 100+ Real Skan Satış Hücumu

### GÜN 2 (Çərşənbə axşamı) — İnteraktiv `"Verify My Fix"` Before/After Diff UI & Canlı SVG Badge Sistemi

1. **`ReportView.tsx`:** `POST /api/report/{scan_id}/rescan?token=` endpoint-inə qoşulan təmir doğrulama paneli — `RESOLVED ✓` (yaşıl `#10B981`), `STILL EXPOSED` (qırmızı `#EF4444`), `NEW REGRESSION` (narıncı `#F59E0B`) və qalan re-scan haqqı sayğacı (`rescans_left`).
2. **`TeaserView.tsx` & `ReportView.tsx`:** Təmiz və ya düzəldilib doğrulanan saytlar üçün `https://api.keyhound.dev/api/badge/{host}.svg` canlı SVG badge-nin 1-klik Markdown və HTML embed kodu.
3. **DoD & Yoxlama:** Re-scan delta və canlı badge render-i desktop + `375px` mobildə `0` xəta ilə işləyir.

---

### GÜN 4 (Cümə axşamı) — Polar.sh / Lemon Squeezy `$19` Embedded Checkout Overlay & Anti-Tamper Post-Payment Axını

1. **`UnlockModal.tsx` & `frontend/src/app/checkout/success/page.tsx`:** Saytdan çıxmadan açılan `$19` Embedded Checkout Overlay (`metadata: { scan_id }`); ödəniş sonrası `/checkout/success` → `verifyCheckoutSession` → `2s` içində açılmış `/report/[scanId]` (MoR təsdiqi gözləmədədirsə zero-downtime waitlist + manual token fallback aktiv qalır).
2. Yeni `35` AI saytında `--batch-triage` → `Critical/High` çıxan **`15` founder-ə** snayper DM.
3. **DoD & Yoxlama:** Checkout → `/checkout/success` → `/report/[scanId]` keçidi mobil & desktop-da qüsursuzdur.

---

### GÜN 6 (Şənbə) — Canlı `$19` E2E Ödəniş Sınağı, Cookie-siz Funnel Analitikası & 20 Snayper DM

1. Canlı prod-da real E2E sınaq: Checkout → Webhook → Resend HTML email → `/report/[id]` → PDF print → `"Verify My Fix"`.
2. Cookie-siz yüngül event telemetriyası (`scan_submit`, `critical_teaser_view`, `unlock_click`, `checkout_open`, `paid_success`, `badge_copy`) + **`20` yeni snayper DM** (həftəlik `35+` DM, ümumi `100+` real skan).
3. **DoD & Yoxlama:** Həftə 4 Go/No-Go konversiya hunisi dəqiq rəqəmlərlə `HANDOFF.md`-də.

---

## HƏFTƏ 5 — Texniki SEO Hücum Səhifələri, Product Hunt Launch, *"500 AI App"* Viral Araşdırması & `$49` Agency Paketi

### GÜN 2 (Çərşənbə axşamı) — 3 Yüksək-Niyyətli SSG SEO Səhifəsi, `sitemap.ts`/`robots.ts` & Product Hunt Hazırlığı

1. `frontend/src/app/lovable-security-check/page.tsx`, `supabase-rls-checker/page.tsx`, `nextjs-secret-scanner/page.tsx`: Hər birində canlı `ScanForm`, stack-ə xas real kod nümunələri və JSON-LD `SoftwareApplication` sxemi + `sitemap.ts` və `robots.ts` (`/scan/*`, `/report/*` `Disallow`).
2. Product Hunt launch səhifəsinin, Əlinin aktivlərinin və Maker ilk şərhinin tam hazırlanması.
3. **DoD & Yoxlama:** Lighthouse Performance/SEO/Accessibility/Best-Practices **`95+`**; bütün SSG marşrutlar statik build olunur.

---

### GÜN 4 (Cümə axşamı) — Product Hunt Launch Günü & *"We Passively Scanned 500 AI-Built Apps"* Viral Texniki Post

1. Product Hunt launch + Cavidanın 500+ saytlıq anonim tədqiqat rəqəmləri ilə `r/vibecoding`, `r/lovable`, `r/Supabase`, `r/SideProject`, `Show HN` və X-də dərin texniki araşdırma postu.
2. Gün ərzində texniki şərhlərə dərhal cavab, UI hotfix və **`15`** snayper DM.
3. **DoD & Yoxlama:** Bütün kanallarda sinxron çıxış tamamlanıb, canlı trafik fasiləsiz konversiya edir.

---

### GÜN 6 (Şənbə) — `$49` 5-Kreditlik B2B/Agency Paketi UI, Canlı Sosial Sübut & Funnel Optimallaşdırması

1. **`UnlockModal.tsx`:** 2 pilləli seçim — **`$19 Single Emergency Fix Pack`** vs **`$49 Builder / Agency Pack (5 Full Audits + Priority Re-Scans)`** (`POST /api/credits/redeem` inteqrasiyası ilə).
2. Landing page-də canlı skan/tutulan sızma sayğacı və real ödəyən founder rəyləri (social proof).
3. **DoD & Yoxlama:** `$19` və `$49` kredit axınları canlıda `0` xəta ilə işləyir.

---

## HƏFTƏ 6 — `$19/ay` MRR `"24/7 Deploy Leak Guard"` Dashboard UI & Post-Fix Upsell Mühərriki

### GÜN 2 (Çərşənbə axşamı) — Şifrəsiz Magic-Link Girişi & `/dashboard` ("My Monitored Apps") Paneli

1. **`frontend/src/app/login/page.tsx` & `frontend/src/app/dashboard/page.tsx`:** HMAC Magic-Link cookie sessiyası ilə işləyən panel — izlənilən domen əlavə/silmə, son skan tarixçəsi, 1-klik kopyalanan **Vercel / GitHub Deploy Webhook URL-i**, Slack/Discord/Telegram/Email alert ayarları.
2. **DoD & Yoxlama:** Magic-link giriş → `/dashboard` → target CRUD mobil və desktop-da `0` xəta.

---

### GÜN 4 (Cümə axşamı) — `"Verify My Fix → $19/mo Deploy Leak Guard"` Upsell Axını

1. **`ReportView.tsx` & `TeaserView.tsx`:** Müştəri zəiflikləri bağlayıb **`"ALL RESOLVED ✓"`** gördüyü anda açılan 1-klik `$19/ay` abunəlik upsell kartı (*"Keep every future Cursor/Lovable deploy clean automatically"* → Polar/LS subscription checkout).
2. **DoD & Yoxlama:** Birdəfəlik hesabatdan aylıq abunəliyə keçid və `/dashboard` aktivləşməsi tam işləkdir.

---

### GÜN 6 (Şənbə) — Deploy-Webhook Canlı E2E Doğrulaması & İlk Birdəfəlik Alıcıların MRR-a Konversiyası

1. Real Vercel `git push` → Deploy Webhook → avtomatik KeyHound skanı → regression alert emaili E2E doğrulaması.
2. Əvvəlki `$19`/`$49` müştərilərinə fərdi founder təklifi ilə ilk `10–20` aylıq MRR abunəçisinin bağlanması; 6-həftəlik yekun gəlir/MRR/konversiya hesabatı `HANDOFF.md`-də.
3. **DoD & Yoxlama:** Avtomatik MRR monitorinq zənciri `100%` canlı və gəlirli işləyir.
