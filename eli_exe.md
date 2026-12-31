# KeyHound (`keyhound.dev`) — Əli İcra Planı (`eli_exe.md` · v2.0 Kilidli)

> **Layihə:** KeyHound (`keyhound.dev`)
> **Rol & İş Günləri:** Brend Direktoru, İllüstrator & Viral Kontent — **YALNIZ Gün 1 (Bazar ertəsi) və Gün 5 (Cümə)** (`90–120 dəq/gün`, son təhvil saat **`21:00`**). *(Ç.a., Çərş., C.a., Şənbə = `0` tapşırıq; Bazar = `15 dəq` komanda sinxronu.)*
> **Alətlər (`$0`):** Figma Free / Inkscape / Krita / CapCut Free + bütün SVG-lər üçün məcburi [SVGOMG](https://jakearchibald.github.io/svgomg/). **Sıfır kod, sıfır Git.**
> **Kilidli Rəng Palitrası:** Əsas fon `#000000` · Panel/Kart `#0A0A0A` · Çərçivə `#262626` · Əsas xətt/mətn `#FAFAFA` · İkinci mətn `#A3A3A3` · Critical `#EF4444` · High `#F59E0B` · Clean/Protected `#10B981`.
> **Tipoqrafiya Standartı (`$0`):** Başlıq/Loqo: **Space Grotesk SemiBold 600** (alternativ: **Geist Sans** və ya **Inter SemiBold 600**) · Kod/Texniki sətirlər: **JetBrains Mono** və ya **Geist Mono**.
> **Brend Estetikası (Vercel / Linear / Resend Səviyyəsi):**
> 1. **Bütöv Dolğulu Həndəsə (Solid Fill):** Nazik cizgilərlə (`stroke`) yox, 45° və 90°-lik kəskin bucaqlarla yığılmış bütöv fiqurlarla işləyin. Tazı və açar iki ayrı obyekt kimi yox, **tək birləşmiş siluet / negative space** kimi həll olunmalıdır (maks. `3–5` təmiz vektor path).
> 2. **Tək Qırmızı Qaydası:** Emblem üzərində `#EF4444` **yalnız bir nöqtədə — kiber-vizorda** işlənir (həm vizor, həm xalta, həm burun qırmızı edilmir). Bu tək qırmızı vizor bütün brendin imzasıdır.
> 3. **Maskot DNT Kilidi:** Həftə 3 Gün 1-də kilidlənən kiber-tazı başı (bucaqlar, qulaq nisbəti, vizor qalınlığı) əsas modul kimi saxlanılır və Həftə 4–6-dakı bütün illüstrasiya, karikatura və GIF-lərdə eyni həndəsə ilə təkrar istifadə olunur.
> 
> 
> **Qırmızı Xətlər (Qəti Qadağalar):**
> 1. Rastr şəkli `Image Trace` etmək və ya SVG daxilinə rastr `image` teqi gömmək **qəti qadağandır** — yalnız təmiz Pen/Shape vektor path-ları.
> 2. Qradient, `drop-shadow` kölgəsi, blur/neon glow filtrləri, aqressiv esport/gaming canavar üslubu və standart asma qıfıl + lupa klişesi **qəti qadağandır**.
> 3. Google Drive təhvil qovluğu (`KeyHound-Brand-Hub/`): Sayt aktivləri → `02_READY_FOR_CAVID_WEB/` · Sosial postlar → `03_SOCIAL_POSTS_READY/`.
> 
> 

---
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/3a3ce8d7-fc65-43b9-a96f-4cc244d2fecb" />

## HƏFTƏ 3 — `KeyHound` Əsas Brend Paketi (Loqo, Favicon, OpenGraph & Sosial Banner)

### GÜN 1 (Bazar ertəsi, `21:00` → `02_READY_FOR_CAVID_WEB/`)

*Emblem Konsepti (ikidən biri seçilib kilidlənir — tövsiyə: brend yaddaşı üçün **A**, `16px` stabilliyi üçün **B**):*

* **Seçim A (Yan Profil "Açar-Tazı"):** Sağa baxan kəskin poliqonal doberman/tazı baş profili; çənə altı və ya boyun kəsiyi birbaşa açar dişlərini (`key bitting`) əmələ gətirir; göz yerində tək kəskin `#EF4444` maili/üfüqi vizor xətti.
* **Seçim B (Ön Simmetrik "Qalxan + Açar Dəliyi"):** Qarşıdan baxan simmetrik tazı başı (dik bucaqlı qulaqlar, qalxan kimi daralan burun); burun-çənə mənfi boşluğu açar dəliyi (`keyhole`) yaradır; göz xəttini kəsən tək bütöv `#EF4444` vizor zolağı.

1. **`logo.svg`** (`viewBox="0 0 180 40"`, **şəffaf fon — qara kvadrat olmadan**, təmiz vektor, SVGOMG sonrası **`≤ 3 KB`**, hədəf `1.2–1.8 KB`):
* **Sol emblem (`32×32` sahə, `y = 4` şaquli mərkəzli):** Bütöv dolğulu kiber-tazı + açar birləşmiş silueti (`#FAFAFA` + tək `#EF4444` vizor).
* **Boşluq:** Emblem ilə yazı arasında `10–12 px` təmiz məsafə.
* **Sağ yazı (`KeyHound`):** Bütün yazı **`#FAFAFA`** (iki rəngə bölmədən), hündürlüyü `20–22 px`, şrift `Space Grotesk SemiBold 600` (və ya `Geist Sans` / `Inter SemiBold 600`), hərf aralığı (`letter-spacing`) **`-0.03em` – `-0.04em`**.
* **SVG Optimizasiya Qaydası:** Mətni `Convert to Outlines` etdikdən sonra bütün `#FAFAFA` fiqurları `Union / Flatten` ilə **1 tək path**-a, `#EF4444` vizoru isə **2-ci path**-a salın (cəmi `2–3` path). SVGOMG-də `Precision: 1` və ya `2` seçin.


2. **`icon.svg`** (`viewBox="0 0 32 32"`, təmiz vektor, SVGOMG sonrası **`≤ 2 KB`**):
* `#000000` yumru-künclü kvadrat (`width="32" height="32" rx="7"`) + Dark Mode brauzer tablarında fonla qarışmaması üçün **`1px` `#262626` daxili çərçivə (stroke inside)**.
* Mərkəzdə **`20×20` – `22×22 px`** sahədə (ikonun 65–70%-i) yalnız kiber-tazı/açar emblemi (`#FAFAFA` + tək `#EF4444` vizor). Bütün əsas künclər tam piksel şəbəkəsinə (`pixel grid`) oturdulur.
* Həm Dark Mode, həm Light Mode `16×16 px` brauzer tabında bulanmadan kəskin seçilməlidir.


3. **`apple-touch-icon.png`** (`180×180 px`, PNG **`≤ 35 KB`**, `#000000` fon):
* **Kritik qayda:** Küncləri **yumrulamayın** (tam kvadrat `#000000` fon — iOS küncləri özü maskalayır; əks halda kənarlarda kəsik xətası çıxır). Emblemi mərkəzləyin, kənardan **`28–32 px` padding** saxlayın.


4. **`icon-512.png`** (`512×512 px`, PNG **`≤ 75 KB`**, `#000000` fon — həm PWA, həm X / GitHub / LinkedIn / Discord profil şəkli):
* Kənardan min. `64 px` padding; əlavə olaraq sosial platformaların **dairəvi avatar kəsimində** tazının qulaq uclarının kəsilməməsi üçün bütün emblem mərkəzdəki **`320×320 px` təhlükəsiz dairə** daxilində yerləşdirilir.



* **DoD (Bitmə Meyarı):** 4 faylın hamısı `21:00`-da `02_READY_FOR_CAVID_WEB/` qovluğundadır; `logo.svg ≤ 3 KB` (`24–28 px` navbar ölçüsündə test olunmuş), `icon.svg ≤ 2 KB` (`16×16 px` Dark/Light tabda aydın oxunur), `apple-touch-icon.png ≤ 35 KB` (tam kvadrat), `icon-512.png ≤ 75 KB` (dairəvi kəsim testi keçmiş), `0` rastr/image teqi, `0` qradient/kölgə.

---

### GÜN 5 (Cümə, `21:00` → `02_READY_FOR_CAVID_WEB/`)

1. **`opengraph-image.png`** (`1200×630 px`, PNG **`≤ 220 KB`**, `#000000` fon, bütün yazılar kənardan **`80 px` safe-zone** daxilində):
* Sol tərəfdə `KeyHound` loqosu + iri başlıq (`#FAFAFA`, `Space Grotesk` / `Inter` Bold): `"Shipped with AI? Sniff out leaked keys & open Supabase tables in 25s."` (`"leaked keys"` və `"25s"` sözləri `#EF4444`).
* Sağ tərəfdə `#0A0A0A` fonlu, `1px` `#262626` çərçivəli minimal hesabat kartı: `#EF4444` pill `"2 CRITICAL LEAKS"`, altında monospace şriftlə `"service_role JWT · public.users RLS OFF"`, sağ aşağıda `"keyhound.dev"` (`#A3A3A3`).


2. **`social-banner-x.png`** (`1500×500 px`, PNG **`≤ 300 KB`**, `#000000` fon):
* Sol aşağı **`420×260 px`** sahəni profil avatarı örtməsin deyə **tam boş** saxla.
* Sağ-mərkəzdə: `"Passive Security Scanner for Lovable, Bolt, Cursor & Next.js"` (`#FAFAFA`) + `"GET/HEAD Only · Zero PII · keyhound.dev"` (`#10B981` / `#A3A3A3`).



* **DoD (Bitmə Meyarı):** `opengraph-image.png` (`1200×630`, `≤ 220 KB`) və `social-banner-x.png` (`1500×500`, `≤ 300 KB`) `21:00`-da `02_READY_FOR_CAVID_WEB/` qovluğundadır; `320 px` enə (mobil preview) kiçildəndə başlıq 1 saniyəyə oxunur.

---

## HƏFTƏ 4 — Maskot Vəziyyət İllüstrasiyaları (3 Baza SVG) & Viral Karikatura #1

### GÜN 1 (Bazar ertəsi, `21:00` → `02_READY_FOR_CAVID_WEB/`)

*(Bu 3 baza maskot pozası Həftə 3 Gün 1-dəki loqo baş modulu üzərində qurulur — həm saytın UI vəziyyətlərinə qoyulur, həm də sonrakı bütün karikaturalarda hazır modul kimi təkrar istifadə olunur.)*

1. **`state-scanning.svg`** (`viewBox="0 0 240 160"`, şəffaf fon, SVGOMG **`≤ 8 KB`**):
* `#FAFAFA` minimal həndəsi KeyHound kiber-tazısı burnunu yerə yaxınlaşdırıb kod izi qoxulayır; vizorundan/burnundan üfüqi `#EF4444` təmiz vektor lazer skan xətti uzanır (blur/glow olmadan).


2. **`state-critical.svg`** (`viewBox="0 0 240 160"`, şəffaf fon, SVGOMG **`≤ 8 KB`**):
* KeyHound tazısı dik həyəcan duruşunda, kiber-vizoru `#EF4444` qırmızı vurğudadır, pəncəsinin yanında sınmış `#EF4444` qıfıl və monospace `"sk-proj-..."` etiketi dayanır.


3. **`state-clean.svg`** (`viewBox="0 0 240 160"`, şəffaf fon, SVGOMG **`≤ 8 KB`**):
* Sakit oturan KeyHound tazısı (vizor `#10B981` yaşıl və ya `#FAFAFA` neytral), önündə `#10B981` zümrüd yaşılı qalxan və içində `#FAFAFA` `✓` təsdiq işarəsi.



* **DoD (Bitmə Meyarı):** Hər 3 SVG `≤ 8 KB`, şəffaf fonlu (`#000000` və `#0A0A0A` kart üstündə kəskin kontrastla görünür), `0` rastr/qradient/blur elementi, baş həndəsəsi loqo ilə 100% eynidir.

---

### GÜN 5 (Cümə, `21:00` → `03_SOCIAL_POSTS_READY/`)

1. **`comic-01-openai-bill.png`** (`1080×1350 px`, 4:5 şaquli, 2×2 bərabər panel, PNG **`≤ 1.2 MB`**, xarici fon `#000000`, panellər `#0A0A0A` + `2px` `#262626` sərhəd):
* **Panel 1 (Yuxarı Sol):** Yuxulu founder əlində kofe noutbukdakı konfettiyə baxır. Yazı: `"Just shipped my first AI SaaS in 48 hours!"`
* **Panel 2 (Yuxarı Sağ):** Telefon ekranı yaxın planda `#EF4444` qırmızı həyəcanla yanır: `"OpenAI Billing Alert: -$4,820.00"` — founder kofeni püskürür.
* **Panel 3 (Aşağı Sol):** KeyHound tazısı (`state-critical` pozası) brauzerin `Sources → assets/index-8a9f.js` pəncərəsinə pəncəsini vurur; ekranda qırmızı vurğulu `OPENAI_API_KEY = "sk-proj-..."`.
* **Panel 4 (Aşağı Sağ):** Founder başını masaya qoyub; yanında KeyHound tazısı lövhə tutur: `"25-second passive check (free) → keyhound.dev"`.


2. **`comic-01-caption.txt`:**
```text
The most expensive morning coffee an indie founder ever drank.
(Check your frontend bundle in 25s -> keyhound.dev)

```



* **DoD (Bitmə Meyarı):** `1080×1350 px`, `≤ 1.2 MB`, bütün panel yazıları mobil ekranda zoom etmədən oxunur, `comic-01-caption.txt` ilə birlikdə `21:00`-da `03_SOCIAL_POSTS_READY/` qovluğundadır.

---

## HƏFTƏ 5 — Product Hunt Launch Qalereyası, Karikatura #2 & `"500 AI Apps"` İnfografikası

### GÜN 1 (Bazar ertəsi, `21:00` → `02_READY_FOR_CAVID_WEB/`)

1. **`ph-slide-01-hero.png`** (`1270×760 px`, PNG **`≤ 450 KB`**, `#000000` fon):
* Solda `KeyHound` loqosu + tazı maskotu + başlıq: `"Sniff Out Leaked API Keys & Open Supabase Tables in 25s"`; altında 3 `#10B981` maddə: `"✓ Passive GET/HEAD Only"`, `"✓ Zero Customer PII Stored"`, `"✓ Copy-Paste SQL & Cursor Fix Prompts"`.
* Sağda Cavidin canlı saytından təmiz tizer kart görüntüsü (`#0A0A0A` fon, `1px` `#262626` çərçivə).


2. **`ph-slide-02-before-after.png`** (`1270×760 px`, PNG **`≤ 450 KB`**, `#000000` fon):
* İkiyə bölünmüş müqayisə — Solda `#EF4444` sərhədli kart: `"BEFORE: 2 Critical Leaks Exposed (service_role + public.\"orders\" RLS OFF)"`; Sağda `#10B981` sərhədli kart: `"3 MINUTES LATER: All Leaks Resolved ✓ + Protected by KeyHound Badge"`.


3. **`ph-avatar-240.gif`** (`240×240 px`, GIF **`≤ 400 KB`**, 3 kadrlı hamar loop):
* `#000000` fonda (mərkəzdə kəsilməyən təhlükəsiz sahədə) KeyHound tazısının **yalnız kiber-vizor xətti** `#FAFAFA` → `#EF4444` → `#10B981` rənglərinə dəyişir (`~0.8 s/kadr`, titrəməyən təmiz keçid).



* **DoD (Bitmə Meyarı):** 3 Product Hunt faylı dəqiq ölçülərdə və çəki limitində `21:00`-da Cavidin Həftə 5 Gün 2 PH quraşdırması üçün `02_READY_FOR_CAVID_WEB/` qovluğundadır.

---

### GÜN 5 (Cümə, `21:00` → `03_SOCIAL_POSTS_READY/`)

1. **`comic-02-rls-no-walls.png`** (`1080×1350 px`, 4:5, 2×2 panel, PNG **`≤ 1.2 MB`**, xarici fon `#000000`, panellər `#0A0A0A` + `2px` `#262626` sərhəd):
* **Panel 1 (Yuxarı Sol):** Founder boş sahədə tək dayanan polad qapıya nəhəng qıfıl vurur: `"AUTH LOGIN + PRIVATE USERS DB"`.
* **Panel 2 (Yuxarı Sağ):** Kamera geri çəkilir — qapının sağında və solunda **divar yoxdur**; yerdə `#EF4444` ox: `"Supabase RLS = OFF"`.
* **Panel 3 (Aşağı Sol):** Yad bir tip əlində çay qapının yanından sakitcə keçib `"GET /rest/v1/users?select=*"` qutusunu aparıb gedir.
* **Panel 4 (Aşağı Sağ):** KeyHound tazısı `#10B981` qalxanı yerə vurub qapının iki tərəfinə dəmir divar ucaldır: `"ALTER TABLE public.\"users\" ENABLE ROW LEVEL SECURITY;"`. Sağ aşağıda: `"keyhound.dev"`.


2. **`infographic-500-apps.png`** (`1080×1350 px`, PNG **`≤ 800 KB`**, `#000000` fon):
* Başlıq: `"We Passively Scanned 500+ AI-Built Web Apps. Here's What Leaked:"`
* 3 `#0A0A0A` statistik blok (`1px` `#262626` çərçivə; Cavidanın Həftə 5 Gün 5-də verdiyi real faizlər yazılır):
* Blok 1 (`#EF4444`): `"XX% — Publicly Readable Supabase Tables (RLS Disabled)"`
* Blok 2 (`#EF4444`): `"YY% — Hardcoded Secret / AI API Keys in JS Chunks"`
* Blok 3 (`#F59E0B`): `"ZZ% — Production Source Maps (.js.map) Exposed"`


* Alt sətir (`#A3A3A3`): `"100% Passive GET/HEAD Research · Audit yours in 25s at keyhound.dev"`



* **DoD (Bitmə Meyarı):** Hər iki `1080×1350` PNG faylı (`comic-02-rls-no-walls.png ≤ 1.2 MB`, `infographic-500-apps.png ≤ 800 KB`) mobil ekranda aydın oxunur və `21:00`-da `03_SOCIAL_POSTS_READY/` qovluğundadır.

---

## HƏFTƏ 6 — `"24/7 Deploy Leak Guard"` MRR Gözətçi İllüstrasiyası & 15-Saniyəlik Viral Motion Çarxı

### GÜN 1 (Bazar ertəsi, `21:00` → `02_READY_FOR_CAVID_WEB/`)

1. **`guard-24-7.svg`** (`viewBox="0 0 280 160"`, şəffaf fon, SVGOMG **`≤ 10 KB`**):
* Arxa planda ay/gecə ikonu və yatan founder silueti (`#A3A3A3`); ön planda oyaq keşik çəkən KeyHound tazısı (eyni loqo baş DNT-si) `#10B981` yaşıl radar qalxanı ilə `"git push → deploy"` oxunu skan edir (Cavidin `/dashboard` və `$19/ay` upsell kartı üçün).


2. **`upsell-deploy-guard.png`** (`1080×560 px`, PNG **`≤ 250 KB`**, `#000000` fon):
* Solda `guard-24-7` illüstrasiyası; sağda mətn: `"One new AI prompt can disable RLS again."` (`#FAFAFA`) + `"24/7 Automatic Deploy Leak Guard · keyhound.dev"` (`#10B981`).



* **DoD (Bitmə Meyarı):** `guard-24-7.svg ≤ 10 KB` (`0` rastr/qradient/blur) və `upsell-deploy-guard.png ≤ 250 KB` `21:00`-da `02_READY_FOR_CAVID_WEB/` qovluğundadır.

---

### GÜN 5 (Cümə, `21:00` → `03_SOCIAL_POSTS_READY/`)

1. **`reel-01-make-it-work.mp4`** (`1080×1920 px`, `9:16` şaquli, **`14–15 saniyə`**, `30 fps`, MP4 H.264 **`≤ 8 MB`**, CapCut Free keyframe zoom/shake + ekranda böyük altyazı; Instagram Reels/TikTok interfeys düymələri örtməsin deyə bütün yazılar mərkəz safe-zone-da saxlanılır):
* **`00.0s – 03.5s` (Kadr 1):** Yorğun founder ekrana qışqırır. İri başlıq: `Prompt: "Supabase 401 error!! Just make it work!"`
* **`03.5s – 07.5s` (Kadr 2):** AI robotu `#EF4444` parlayan `service_role` dinamitini birbaşa `client-bundle.js` üstünə skoçlayır. Yazı: `AI: "Fixed! Zero errors in browser ✅"`
* **`07.5s – 11.5s` (Kadr 3):** Ekran `#EF4444` titrəyir; KeyHound tazısı lazerlə dinamiti tutur və fitili kəsir. Yazı: `"CRITICAL LEAK CAUGHT IN 3.1s"`
* **`11.5s – 15.0s` (Kadr 4):** `#000000` fonda `#10B981` yaşıl qalxan + `KeyHound` loqosu: `"Check your AI app free in 25s → keyhound.dev"`


2. **`reel-01-caption.txt`:**
```text
Prompt: "just make it work" — AI: "say less" 💀
Check your AI-built app in 25s (passive GET-only): https://keyhound.dev

```



* **DoD (Bitmə Meyarı):** `1080×1920` MP4 `≤ 8 MB`, səssiz rejimdə (mute) başdan-sona 100% anlaşılır, yazılar UI düymələrinin altında qalmır, `reel-01-caption.txt` ilə birlikdə `21:00`-da `03_SOCIAL_POSTS_READY/` qovluğundadır.

---

## Yekun Təhvil Matrisi (Bütün 18 Fayl)

| Həftə / Gün | Fayl Adı | Ölçü / Format | Maks. Çəki | Drive Qovluğu |
| --- | --- | --- | --- | --- |
| **H3 · Gün 1** | `logo.svg` | `180×40` SVG (şəffaf) | `≤ 3 KB` | `02_READY_FOR_CAVID_WEB/` |
| **H3 · Gün 1** | `icon.svg` | `32×32` SVG (`rx="7"` + `#262626` border) | `≤ 2 KB` | `02_READY_FOR_CAVID_WEB/` |
| **H3 · Gün 1** | `apple-touch-icon.png` | `180×180` PNG (tam kvadrat) | `≤ 35 KB` | `02_READY_FOR_CAVID_WEB/` |
| **H3 · Gün 1** | `icon-512.png` | `512×512` PNG (`320px` dairə safe-zone) | `≤ 75 KB` | `02_READY_FOR_CAVID_WEB/` |
| **H3 · Gün 5** | `opengraph-image.png` | `1200×630` PNG (`80px` safe-zone) | `≤ 220 KB` | `02_READY_FOR_CAVID_WEB/` |
| **H3 · Gün 5** | `social-banner-x.png` | `1500×500` PNG (sol-alt boş) | `≤ 300 KB` | `02_READY_FOR_CAVID_WEB/` |
| **H4 · Gün 1** | `state-scanning.svg` | `240×160` SVG (şəffaf) | `≤ 8 KB` | `02_READY_FOR_CAVID_WEB/` |
| **H4 · Gün 1** | `state-critical.svg` | `240×160` SVG (şəffaf) | `≤ 8 KB` | `02_READY_FOR_CAVID_WEB/` |
| **H4 · Gün 1** | `state-clean.svg` | `240×160` SVG (şəffaf) | `≤ 8 KB` | `02_READY_FOR_CAVID_WEB/` |
| **H4 · Gün 5** | `comic-01-openai-bill.png` | `1080×1350` PNG (4:5) | `≤ 1.2 MB` | `03_SOCIAL_POSTS_READY/` |
| **H4 · Gün 5** | `comic-01-caption.txt` | TXT | — | `03_SOCIAL_POSTS_READY/` |
| **H5 · Gün 1** | `ph-slide-01-hero.png` | `1270×760` PNG | `≤ 450 KB` | `02_READY_FOR_CAVID_WEB/` |
| **H5 · Gün 1** | `ph-slide-02-before-after.png` | `1270×760` PNG | `≤ 450 KB` | `02_READY_FOR_CAVID_WEB/` |
| **H5 · Gün 1** | `ph-avatar-240.gif` | `240×240` GIF (3 kadr) | `≤ 400 KB` | `02_READY_FOR_CAVID_WEB/` |
| **H5 · Gün 5** | `comic-02-rls-no-walls.png` | `1080×1350` PNG (4:5) | `≤ 1.2 MB` | `03_SOCIAL_POSTS_READY/` |
| **H5 · Gün 5** | `infographic-500-apps.png` | `1080×1350` PNG (4:5) | `≤ 800 KB` | `03_SOCIAL_POSTS_READY/` |
| **H6 · Gün 1** | `guard-24-7.svg` | `280×160` SVG (şəffaf) | `≤ 10 KB` | `02_READY_FOR_CAVID_WEB/` |
| **H6 · Gün 1** | `upsell-deploy-guard.png` | `1080×560` PNG | `≤ 250 KB` | `02_READY_FOR_CAVID_WEB/` |
| **H6 · Gün 5** | `reel-01-make-it-work.mp4` | `1080×1920` MP4 H.264 (`14–15s`) | `≤ 8 MB` | `03_SOCIAL_POSTS_READY/` |
| **H6 · Gün 5** | `reel-01-caption.txt` | TXT | — | `03_SOCIAL_POSTS_READY/` |
