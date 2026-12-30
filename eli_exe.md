# KeyHound (`keyhound.dev`) — Əli İcra Planı (`eli_exe.md`)

> **Layihə:** KeyHound (`keyhound.dev`)  
> **Rol & İş Günləri:** Brend Direktoru, İllüstrator & Viral Kontent — **YALNIZ Gün 1 (Bazar ertəsi) və Gün 5 (Cümə)** (`90–120 dəq/gün`, son təhvil saat **`21:00`**). *(Ç.a., Çərş., C.a., Şənbə = `0` tapşırıq; Bazar = `15 dəq` komanda sinxronu.)*  
> **Alətlər (`$0`):** Figma Free / Inkscape / Krita / CapCut Free + bütün SVG-lər üçün məcburi [SVGOMG](https://jakearchibald.github.io/svgomg/). **Sıfır kod, sıfır Git.**  
> **Kilidli Rəng Palitrası:** Əsas fon `#000000` · Panel/Kart `#0A0A0A` · Çərçivə `#262626` · Əsas xətt/mətn `#FAFAFA` · İkinci mətn `#A3A3A3` · Critical `#EF4444` · High `#F59E0B` · Clean/Protected `#10B981`.  
> **Qırmızı Xətlər:**
> 1. Rastr şəkli `Image Trace` etmək və ya SVG daxilinə `<image>` gömmək **qəti qadağandır** — yalnız təmiz Pen/Shape vektor `<path>`.
> 2. Google Drive təhvil qovluğu (`KeyHound-Brand-Hub/`): Sayt aktivləri → `02_READY_FOR_CAVID_WEB/` · Sosial postlar → `03_SOCIAL_POSTS_READY/`.

---

## HƏFTƏ 3 — `KeyHound` Əsas Brend Paketi (Loqo, Favicon, OpenGraph & Sosial Banner)

### GÜN 1 (Bazar ertəsi, `21:00` → `02_READY_FOR_CAVID_WEB/`)

1. **`logo.svg`** (`viewBox="0 0 180 40"`, təmiz vektor, SVGOMG sonrası **`< 3 KB`**):
   - Sol hissədə (`32×32` sahədə) kəskin həndəsi minimal kiber-tazı + açar silueti (`#FAFAFA` cizgi, vizor/xalta nöqtəsi `#EF4444`).
   - Sağda təmiz sans-serif `KeyHound` yazısı (`#FAFAFA`, şrift path-a çevrilmiş / outline edilmiş).

2. **`icon.svg`** (`viewBox="0 0 32 32"`, təmiz vektor, SVGOMG sonrası **`< 2 KB`**):
   - `#000000` yumru-künclü kvadrat (`width="32" height="32" rx="7"`) üzərində yalnız tazı/açar emblemi (`#FAFAFA` + `#EF4444` vurğu). `16×16 px` brauzer tabında bulanmadan kəskin seçilməlidir.

3. **`apple-touch-icon.png`** (`180×180 px`, PNG **`< 35 KB`**, kənardan `24px` padding, `#000000` fon) və **`icon-512.png`** (`512×512 px`, PNG **`< 75 KB`**, kənardan `64px` padding, `#000000` fon — həm PWA, həm bütün sosial hesabların profil şəkli).

- **DoD (Bitmə Meyarı):** 4 faylın hamısı `21:00`-da `02_READY_FOR_CAVID_WEB/` qovluğundadır; `logo.svg < 3 KB`, `icon.svg < 2 KB`, `0` `<image>` teqi, `16px` ölçüdə aydın oxunur.

---

### GÜN 5 (Cümə, `21:00` → `02_READY_FOR_CAVID_WEB/`)

1. **`opengraph-image.png`** (`1200×630 px`, PNG **`< 220 KB`**, `#000000` fon, bütün yazılar kənardan **`80px` safe-zone** daxilində):
   - Sol tərəfdə `KeyHound` loqosu + iri başlıq (`#FAFAFA`): `"Shipped with AI? Sniff out leaked keys & open Supabase tables in 25s."` (`"leaked keys"` və `"25s"` sözləri `#EF4444`).
   - Sağ tərəfdə `#0A0A0A` fonlu, `#262626` çərçivəli minimal hesabat kartı: `#EF4444` pill `"2 CRITICAL LEAKS"`, altında `"service_role JWT · public.users RLS OFF"`, sağ aşağıda `"keyhound.dev"` (`#A3A3A3`).

2. **`social-banner-x.png`** (`1500×500 px`, PNG **`< 300 KB`**, `#000000` fon):
   - Sol aşağı `420×260 px` sahəni profil avatarı örtməsin deyə **tam boş** saxla.
   - Sağ-mərkəzdə: `"Passive Security Scanner for Lovable, Bolt, Cursor & Next.js"` (`#FAFAFA`) + `"GET/HEAD Only · Zero PII · keyhound.dev"` (`#10B981` / `#A3A3A3`).

- **DoD (Bitmə Meyarı):** `opengraph-image.png` (`1200×630`, `< 220 KB`) və `social-banner-x.png` (`1500×500`, `< 300 KB`) `21:00`-da Drive-dadır; `320px` enə kiçildəndə başlıq 1 saniyəyə oxunur.

---

## HƏFTƏ 4 — Maskot Vəziyyət İllüstrasiyaları (3 Baza SVG) & Viral Karikatura #1

### GÜN 1 (Bazar ertəsi, `21:00` → `02_READY_FOR_CAVID_WEB/`)

*(Bu 3 baza maskot pozası həm saytın UI vəziyyətlərinə qoyulur, həm də sonrakı bütün karikaturalarda hazır modul kimi təkrar istifadə olunur.)*

1. **`state-scanning.svg`** (`viewBox="0 0 240 160"`, şəffaf fon, SVGOMG **`< 8 KB`**):
   - `#FAFAFA` minimal həndəsi cizgili KeyHound kiber-tazısı burnunu yerə yaxınlaşdırıb kod izi qoxulayır; burnundan üfüqi `#EF4444` lazer skan xətti uzanır.

2. **`state-critical.svg`** (`viewBox="0 0 240 160"`, şəffaf fon, SVGOMG **`< 8 KB`**):
   - KeyHound tazısı dik həyəcan duruşunda, göz vizoru `#EF4444` qırmızı parlayır, pəncəsinin yanında sınmış qırmızı qıfıl və `"sk-proj-..."` etiketi dayanır.

3. **`state-clean.svg`** (`viewBox="0 0 240 160"`, şəffaf fon, SVGOMG **`< 8 KB`**):
   - Sakit oturan KeyHound tazısı, önündə `#10B981` zümrüd yaşılı qalxan və içində ağ `✓` təsdiq işarəsi.

- **DoD (Bitmə Meyarı):** Hər 3 SVG `< 8 KB`, şəffaf fonlu (`#000000` və `#0A0A0A` kart üstündə təmiz görünür), `0` rastr element.

---

### GÜN 5 (Cümə, `21:00` → `03_SOCIAL_POSTS_READY/`)

1. **`comic-01-openai-bill.png`** (`1080×1350 px`, 4:5 şaquli, 2×2 bərabər panel, PNG **`< 1.2 MB`**, xarici fon `#000000`, panellər `#0A0A0A` + `2px` `#262626` sərhəd):
   - **Panel 1 (Yuxarı Sol):** Yuxulu founder əlində kofe noutbukdakı konfettiyə baxır. Yazı: `"Just shipped my first AI SaaS in 48 hours!"`
   - **Panel 2 (Yuxarı Sağ):** Telefon ekranı yaxın planda `#EF4444` qırmızı həyəcanla yanır: `"OpenAI Billing Alert: -$4,820.00"` — founder kofeni püskürür.
   - **Panel 3 (Aşağı Sol):** KeyHound tazısı (`state-critical` pozası) brauzerin `Sources -> assets/index-8a9f.js` pəncərəsinə pəncəsini vurur; ekranda qırmızı parlayan `OPENAI_API_KEY = "sk-proj-..."`.
   - **Panel 4 (Aşağı Sağ):** Founder başını masaya qoyub; yanında KeyHound tazısı lövhə tutur: `"25-second passive check (free) → keyhound.dev"`.

2. **`comic-01-caption.txt`:**
   ```text
   The most expensive morning coffee an indie founder ever drank.
   (Check your frontend bundle in 25s -> keyhound.dev)
   ```

- **DoD (Bitmə Meyarı):** `1080×1350 px`, `< 1.2 MB`, bütün panel yazıları mobil ekranda zoom etmədən oxunur, `21:00`-da `03_SOCIAL_POSTS_READY/` qovluğundadır.

---

## HƏFTƏ 5 — Product Hunt Launch Qalereyası, Karikatura #2 & `"500 AI Apps"` İnfografikası

### GÜN 1 (Bazar ertəsi, `21:00` → `02_READY_FOR_CAVID_WEB/`)

1. **`ph-slide-01-hero.png`** (`1270×760 px`, PNG **`< 450 KB`**, `#000000` fon):
   - Solda KeyHound loqosu + tazı maskotu + başlıq: `"Sniff Out Leaked API Keys & Open Supabase Tables in 25s"`; altında 3 `#10B981` madde: `"✓ Passive GET/HEAD Only"`, `"✓ Zero Customer PII Stored"`, `"✓ Copy-Paste SQL & Cursor Fix Prompts"`. Sağda Cavidin canlı saytından təmiz tizer kart görüntüsü.

2. **`ph-slide-02-before-after.png`** (`1270×760 px`, PNG **`< 450 KB`**, `#000000` fon):
   - İkiyə bölünmüş müqayisə — Solda `#EF4444` sərhədli kart: `"BEFORE: 2 Critical Leaks Exposed (service_role + public.\"orders\" RLS OFF)"`; Sağda `#10B981` sərhədli kart: `"3 MINUTES LATER: All Leaks Resolved ✓ + Protected by KeyHound Badge"`.

3. **`ph-avatar-240.gif`** (`240×240 px`, GIF **`< 400 KB`**, 2–3 kadrlı hamar loop: `#000000` fonda KeyHound tazısının vizoru `#FAFAFA` → `#EF4444` → `#10B981` yanıb-sönür).

- **DoD (Bitmə Meyarı):** 3 Product Hunt faylı dəqiq ölçülərdə `21:00`-da Cavidin Həftə 5 Gün 2 PH quraşdırması üçün hazırdır.

---

### GÜN 5 (Cümə, `21:00` → `03_SOCIAL_POSTS_READY/`)

1. **`comic-02-rls-no-walls.png`** (`1080×1350 px`, 4:5, 2×2 panel, PNG **`< 1.2 MB`**):
   - **Panel 1 (Yuxarı Sol):** Founder boş sahədə tək dayanan polad qapıya nəhəng qıfıl vurur: `"AUTH LOGIN + PRIVATE USERS DB"`.
   - **Panel 2 (Yuxarı Sağ):** Kamera geri çəkilir — qapının sağında və solunda **divar yoxdur**; yerdə `#EF4444` ox: `"Supabase RLS = OFF"`.
   - **Panel 3 (Aşağı Sol):** Yad bir tip əlində çay qapının yanından sakitcə keçib `"GET /rest/v1/users?select=*"` qutusunu aparıb gedir.
   - **Panel 4 (Aşağı Sağ):** KeyHound tazısı `#10B981` qalxanı yerə vurub qapının iki tərəfinə dəmir divar ucaldır: `"ALTER TABLE public.\"users\" ENABLE ROW LEVEL SECURITY;"`. Sağ aşağıda: `"keyhound.dev"`.

2. **`infographic-500-apps.png`** (`1080×1350 px`, PNG **`< 800 KB`**, `#000000` fon):
   - Başlıq: `"We Passively Scanned 500+ AI-Built Web Apps. Here's What Leaked:"`
   - 3 `#0A0A0A` statistik blok (Cavidanın Həftə 5 Gün 5-də verdiyi real faizlər yazılır):
     - Blok 1 (`#EF4444`): `"XX% — Publicly Readable Supabase Tables (RLS Disabled)"`
     - Blok 2 (`#EF4444`): `"YY% — Hardcoded Secret / AI API Keys in JS Chunks"`
     - Blok 3 (`#F59E0B`): `"ZZ% — Production Source Maps (.js.map) Exposed"`
   - Alt sətir (`#A3A3A3`): `"100% Passive GET/HEAD Research · Audit yours in 25s at keyhound.dev"`

- **DoD (Bitmə Meyarı):** Hər iki `1080×1350` PNG faylı `< 1.2 MB` çəkidə `21:00`-da `03_SOCIAL_POSTS_READY/` qovluğundadır.

---

## HƏFTƏ 6 — `"24/7 Deploy Leak Guard"` MRR Gözətçi İllüstrasiyası & 15-Saniyəlik Viral Motion Çarxı

### GÜN 1 (Bazar ertəsi, `21:00` → `02_READY_FOR_CAVID_WEB/`)

1. **`guard-24-7.svg`** (`viewBox="0 0 280 160"`, şəffaf fon, SVGOMG **`< 10 KB`**):
   - Arxa planda ay/gecə ikonu və yatan founder silueti (`#A3A3A3`); ön planda oyaq keşik çəkən KeyHound tazısı `#10B981` yaşıl radar qalxanı ilə `"git push → deploy"` oxunu skan edir (Cavidin `/dashboard` və `$19/ay` upsell kartı üçün).

2. **`upsell-deploy-guard.png`** (`1080×560 px`, PNG **`< 250 KB`**, `#000000` fon):
   - Solda `guard-24-7` illüstrasiyası; sağda mətn: `"One new AI prompt can disable RLS again."` (`#FAFAFA`) + `"24/7 Automatic Deploy Leak Guard · keyhound.dev"` (`#10B981`).

- **DoD (Bitmə Meyarı):** `guard-24-7.svg < 10 KB` və `upsell-deploy-guard.png < 250 KB` `21:00`-da Drive-dadır.

---

### GÜN 5 (Cümə, `21:00` → `03_SOCIAL_POSTS_READY/`)

1. **`reel-01-make-it-work.mp4`** (`1080×1920 px`, `9:16` şaquli, **`14–15 saniyə`**, `30 fps`, MP4 H.264 **`< 8 MB`**, CapCut Free keyframe zoom/shake + ekranda böyük altyazı):
   - **`00.0s – 03.5s` (Kadr 1):** Yorğun founder ekrana qışqırır. İri başlıq: `Prompt: "Supabase 401 error!! Just make it work!"`
   - **`03.5s – 07.5s` (Kadr 2):** AI robotu `#EF4444` parlayan `service_role` dinamitini birbaşa `client-bundle.js` üstünə skoçlayır. Yazı: `AI: "Fixed! Zero errors in browser ✅"`
   - **`07.5s – 11.5s` (Kadr 3):** Ekran `#EF4444` titrəyir; KeyHound tazısı lazerlə dinamiti tutur və fitili kəsir. Yazı: `"CRITICAL LEAK CAUGHT IN 3.1s"`
   - **`11.5s – 15.0s` (Kadr 4):** `#000000` fonda `#10B981` yaşıl qalxan + `KeyHound` loqosu: `"Check your AI app free in 25s → keyhound.dev"`

2. **`reel-01-caption.txt`:**
   ```text
   Prompt: "just make it work" — AI: "say less" 💀
   Check your AI-built app in 25s (passive GET-only): https://keyhound.dev
   ```

- **DoD (Bitmə Meyarı):** `1080×1920` MP4 `< 8 MB`, səssiz rejimdə (mute) başdan-sona 100% anlaşılır, `21:00`-da `03_SOCIAL_POSTS_READY/` qovluğundadır.
