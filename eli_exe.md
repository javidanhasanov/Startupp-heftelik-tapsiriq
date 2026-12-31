
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/3a3ce8d7-fc65-43b9-a96f-4cc244d2fecb" />




# KeyHound (`keyhound.dev`) — Əli Təhvil Planı (`eli_exe.md` · v2.1)

**Layihə:** KeyHound (`keyhound.dev`)
**Rol:** Brend Direktoru, İllüstrator və Viral Kontent Dizayneri
**Alətlər (`$0`):** Figma Free / Inkscape / Krita / CapCut Free · SVG optimizasiyası üçün məcburi **SVGOMG** (`jakearchibald.github.io/svgomg/`) · PNG sıxışdırma üçün məcburi **Squoosh** (`squoosh.app`) və ya **TinyPNG** (`tinypng.com`). **Sıfır kod, sıfır Git.**

**Google Drive Təhvil Strukturu (`KeyHound-Brand-Hub/`):**

* `01_SOURCE_FILES/` — Bütün redaktə edilə bilən işçi fayllar (`.fig`, `.svg`, `.kra`)
* `02_READY_FOR_CAVID_WEB/` — Sayt, PWA, OpenGraph, Product Hunt və dashboard aktivləri
* `03_SOCIAL_POSTS_READY/` — Sosial media karikaturaları, infografika, Reels və mətn faylları

---

## Brend Standartları və Texniki Qaydalar

**Kilidli Rəng Palitrası:**

* Əsas fon: `#000000`
* Panel / Kart fonu: `#0A0A0A`
* Çərçivə (border): `#262626`
* Əsas mətn / Vektor dolğusu: `#FAFAFA`
* İkinci dərəcəli mətn: `#A3A3A3`
* Critical / Vizor imzası: `#EF4444`
* High / Xəbərdarlıq: `#F59E0B`
* Clean / Protected: `#10B981`

**Tipoqrafiya Standartı (`$0`):**

* Loqo və başlıqlar: **Space Grotesk SemiBold 600** (alternativ: **Geist Sans** və ya **Inter SemiBold 600**)
* Texniki kod, API açarları və SQL sətirləri: **JetBrains Mono** və ya **Geist Mono**

**Estetika Qaydaları (Vercel / Linear / Resend Səviyyəsi):**

1. **Bütöv Dolğulu Həndəsə (Solid Fill):** Nazik xətlərlə (`stroke`) yox, 45° və 90°-lik kəskin bucaqlarla yığılmış bütöv fiqurlarla işləyin. Tazı və açar iki ayrı obyekt kimi yox, **tək birləşmiş siluet / negative space** kimi həll olunmalıdır (maksimum `3–5` təmiz vektor path).
2. **Tək Qırmızı Qaydası:** Statik brend loqosunda və ikonlarda `#EF4444` **yalnız bir nöqtədə — kiber-vizorda** istifadə olunur (xalta, burun və ya əlavə hissələr qırmızı edilmir). **İstisna:** Dinamik UI vəziyyətlərində (`state-clean.svg`) və status animasiyasında (`ph-avatar-240.gif`) vizor status rənginə (`#10B981` və ya `#FAFAFA`) keçə bilər.
3. **Maskot DNT Kilidi:** Paket 1-də təsdiqlənən kiber-tazı başı (bucaqlar, qulaq nisbəti, vizor qalınlığı) əsas modul kimi kilidlənir və Paket 2–4-dəki bütün UI vəziyyətlərində, karikaturalarda və video çarxda eyni həndəsə ilə təkrar istifadə olunur.

**Qəti Qadağalar:**

1. Rastr şəkli `Image Trace` etmək və ya SVG faylının içinə rastr `image` teqi yerləşdirmək qəti qadağandır — yalnız təmiz Pen/Shape vektor path-ları istifadə olunur.
2. Qradient, `drop-shadow` kölgəsi, Gaussian blur və neon glow filtrləri bütün fayllarda (video daxil olmaqla) qəti qadağandır.
3. Aqressiv esport/gaming canavar üslubu qəti qadağandır.
4. Standart asma qıfıl + lupa klişesi **əsas brend emblemində** (`logo.svg`, `icon.svg`) qəti qadağandır (illüstrasiya və karikatura süjetlərində sınmış qıfıl vizualı istifadə oluna bilər).

---

## Paket 1 — Əsas Brend, İkon və Sosial Profil Aktivləri

**Emblem Konsepti (təhvilə başlamazdan əvvəl biri seçilib kilidlənir):(bunlardan birini eli ozun sec!!! hansinda yaxsisansa!)**

* **Seçim A (Yan Profil "Açar-Tazı"):** Sağa baxan kəskin poliqonal doberman/tazı baş profili; çənə altı və ya boyun kəsiyi birbaşa açar dişlərini (`key bitting`) formalaşdırır; göz yerində tək kəskin `#EF4444` vizor xətti. *Kritik şərt:* `16×16 px` ölçüdə əriməməsi üçün açar dişləri maksimum **2 iri həndəsi kəsiklə** məhdudlaşdırılmalıdır.
* **Seçim B (Ön Simmetrik "Qalxan + Açar Dəliyi"):** Qarşıdan baxan simmetrik tazı başı (dik bucaqlı qulaqlar, qalxan kimi daralan burun); burun-çənə mənfi boşluğu açar dəliyi (`keyhole`) yaradır; göz xəttini kəsən tək bütöv `#EF4444` vizor zolağı. `16×16 px` tablarda və dairəvi avatarlarda ən stabil seçimdir.

**Təhvil Siyahısı (`02_READY_FOR_CAVID_WEB/`):**

1. **`logo.svg`** (`viewBox="0 0 180 40"`, şəffaf fon — qara kvadrat olmadan, SVGOMG sonrası `≤ 3 KB`, hədəf `1.2–1.8 KB`)
* **Sol emblem:** `32×32 px` sahə (`y = 4` şaquli mərkəzli), `#FAFAFA` bütöv siluet + tək `#EF4444` vizor.
* **Boşluq:** Emblem ilə yazı arasında `10–12 px` məsafə.
* **Sağ yazı (`KeyHound`):** Tam `#FAFAFA` (iki rəngə bölmədən), hündürlüyü `20–22 px`, `Space Grotesk SemiBold 600` (və ya `Geist Sans` / `Inter SemiBold 600`), `letter-spacing: -0.03em` – `-0.04em`.
* **Optimizasiya:** Mətni `Convert to Outlines` etdikdən sonra bütün `#FAFAFA` fiqurları `Union / Flatten` ilə 1 path-a, `#EF4444` vizoru 2-ci path-a salın (cəmi `2–3` path). SVGOMG `Precision: 1` və ya `2`.


2. **`logo-light.svg`** (`viewBox="0 0 180 40"`, şəffaf fon, SVGOMG sonrası `≤ 3 KB`)
* `logo.svg`-nin ağ/açıq fonlu sənədlər, press-kit və PDF hesabatlar üçün eyni həndəsəli versiyası: bütün `#FAFAFA` sahələr `#000000` edilir, `#EF4444` vizor olduğu kimi saxlanılır.


3. **`icon.svg`** (`viewBox="0 0 32 32"`, SVGOMG sonrası `≤ 2 KB`)
* `#000000` yumru-künclü kvadrat (`width="32" height="32" rx="7"`) + Dark Mode brauzer tablarında fonla qarışmaması üçün `1px #262626` daxili çərçivə (`stroke inside`).
* Mərkəzdə `20×20` – `22×22 px` sahədə (ikonun 65–70%-i) yalnız emblem (`#FAFAFA` + tək `#EF4444` vizor). Bütün əsas künclər tam piksel şəbəkəsinə (`pixel grid`) oturdulur.
* Həm Dark Mode, həm Light Mode `16×16 px` brauzer tabında bulanmadan seçilməlidir.


4. **`apple-touch-icon.png`** (`180×180 px`, PNG `≤ 35 KB`, `#000000` fon)
* **Kritik qayda:** Küncləri **yumrulamayın** (tam kvadrat `#000000` fon — iOS küncləri özü maskalayır). Emblem mərkəzdə, kənardan `28–32 px` padding saxlanılır.


5. **`icon-512.png`** (`512×512 px`, PNG `≤ 75 KB`, `#000000` fon — PWA, X, GitHub, LinkedIn və Discord avatarı)
* Kənardan minimum `64 px` padding; sosial platformaların dairəvi avatar kəsimində tazı qulaqlarının kəsilməməsi üçün bütün emblem mərkəzdəki `320×320 px` təhlükəsiz dairə daxilində yerləşdirilir.


6. **`opengraph-image.png`** (`1200×630 px`, PNG `≤ 220 KB`, `#000000` fon, bütün yazılar kənardan `80 px` safe-zone daxilində)
* **Sol tərəf:** `KeyHound` loqosu + iri başlıq (`#FAFAFA`, `Space Grotesk` / `Inter` Bold): `"Shipped with AI? Sniff out leaked keys & open Supabase tables in 25s."` (`"leaked keys"` və `"25s"` sözləri `#EF4444`).
* **Sağ tərəf:** `#0A0A0A` fonlu, `1px #262626` çərçivəli minimal hesabat kartı: `#EF4444` pill `"2 CRITICAL LEAKS"`, altında monospace şriftlə `"service_role JWT · public.users RLS OFF"`, sağ aşağıda `"keyhound.dev"` (`#A3A3A3`).
* `320 px` mobil preview enində başlıq dərhal oxunmalıdır.


7. **`social-banner-x.png`** (`1500×500 px`, PNG `≤ 300 KB`, `#000000` fon)
* Sol aşağı `420×260 px` sahə profil avatarı örtməsin deyə **tam boş** saxlanılır.
* Sağ-mərkəzdə: `"Passive Security Scanner for Lovable, Bolt, Cursor & Next.js"` (`#FAFAFA`) + `"GET/HEAD Only · Zero PII · keyhound.dev"` (`#10B981` / `#A3A3A3`).



**Paket 1 Bitmə Meyarı (DoD):** 7 faylın hamısı göstərilən ölçü və çəki limitlərindədir; `logo.svg` `24–28 px` navbar ölçüsündə, `icon.svg` `16×16 px` Dark/Light tabda, `icon-512.png` dairəvi kəsimdə, `opengraph-image.png` isə `320 px` mobil enində testdən keçib; `0` rastr teqi, `0` qradient/kölgə.

---

## Paket 2 — Maskot UI Vəziyyətləri və Viral Karikatura #1

*(3 baza UI illüstrasiyası Paket 1-dəki loqo baş modulu və ortaq bədən karkası üzərində qurulur; eyni vektorlar Paket 3 və Paket 4-də təkrar istifadə edilir.)*

**Təhvil Siyahısı (`02_READY_FOR_CAVID_WEB/`):**

8. **`state-scanning.svg`** (`viewBox="0 0 240 160"`, şəffaf fon, SVGOMG sonrası `≤ 8 KB`)
* `#FAFAFA` minimal həndəsi KeyHound kiber-tazısı burnunu yerə yaxınlaşdırıb kod izi qoxulayır; vizorundan/burnundan üfüqi `#EF4444` təmiz vektor skan xətti uzanır (blur/glow olmadan).


9. **`state-critical.svg`** (`viewBox="0 0 240 160"`, şəffaf fon, SVGOMG sonrası `≤ 8 KB`)
* KeyHound tazısı dik həyəcan duruşunda, vizor `#EF4444` qırmızı vurğudadır; pəncəsinin yanında sınmış `#EF4444` qıfıl və monospace `"sk-proj-..."` etiketi dayanır.


10. **`state-clean.svg`** (`viewBox="0 0 240 160"`, şəffaf fon, SVGOMG sonrası `≤ 8 KB`)
* Sakit oturan KeyHound tazısı (vizor `#10B981` yaşıl və ya `#FAFAFA` neytral), önündə `#10B981` qalxan və içində `#FAFAFA` `✓` təsdiq işarəsi.



**Təhvil Siyahısı (`03_SOCIAL_POSTS_READY/`):**

11. **`comic-01-openai-bill.png`** (`1080×1350 px`, 4:5 şaquli, 2×2 bərabər panel, PNG `≤ 1.2 MB`, xarici fon `#000000`, panellər `#0A0A0A` + `2px #262626` sərhəd)
* **Panel 1 (Yuxarı Sol):** Yuxulu founder əlində kofe noutbukdakı konfettiyə baxır. Yazı: `"Just shipped my first AI SaaS in 48 hours!"`
* **Panel 2 (Yuxarı Sağ):** Telefon ekranı yaxın planda `#EF4444` həyəcanla yanır: `"OpenAI Billing Alert: -$4,820.00"` — founder kofeni püskürür.
* **Panel 3 (Aşağı Sol):** KeyHound tazısı (`state-critical` pozası) brauzerin `Sources → assets/index-8a9f.js` pəncərəsinə pəncəsini vurur; ekranda `#EF4444` vurğulu `OPENAI_API_KEY = "sk-proj-..."`.
* **Panel 4 (Aşağı Sağ):** Founder başını masaya qoyub; yanında KeyHound tazısı lövhə tutur: `"25-second passive check (free) → keyhound.dev"`.


12. **`comic-01-caption.txt`**
```text
The most expensive morning coffee an indie founder ever drank.
Check your frontend bundle in 25s (free, passive GET-only) -> https://keyhound.dev

```



**Paket 2 Bitmə Meyarı (DoD):** Hər 3 SVG `≤ 8 KB`, şəffaf fonlu (`#000000` və `#0A0A0A` üstündə yüksək kontrastlı), baş həndəsəsi loqo ilə 100% eynidir; `comic-01-openai-bill.png` mobil ekranda zoom etmədən oxunur və `comic-01-caption.txt` ilə birlikdə yüklənib.

---

## Paket 3 — Product Hunt Qalereyası, Viral Karikatura #2 və İnfografika

**Komanda Asılılıqları (Bloklanmamaq üçün):**

* `ph-slide-01-hero.png` üçün Cavid canlı saytdan təmiz tizer kart görüntüsünü əvvəlcədən təqdim edir.
* `infographic-500-apps.png` dizayn şablonu `XX% / YY% / ZZ%` yer tutucuları ilə əvvəlcədən yığılır; Cavidan real skan faizlərini təqdim etdikdən sonra rəqəmlər yazılıb son PNG eksport olunur.

**Təhvil Siyahısı (`02_READY_FOR_CAVID_WEB/`):**

13. **`ph-slide-01-hero.png`** (`1270×760 px`, PNG `≤ 450 KB`, `#000000` fon)
* **Sol tərəf:** `KeyHound` loqosu + tazı maskotu + başlıq: `"Sniff Out Leaked API Keys & Open Supabase Tables in 25s"`; altında 3 `#10B981` maddə: `"✓ Passive GET/HEAD Only"`, `"✓ Zero Customer PII Stored"`, `"✓ Copy-Paste SQL & Cursor Fix Prompts"`.
* **Sağ tərəf:** Cavidin canlı saytından təmiz tizer kart görüntüsü (`#0A0A0A` fon, `1px #262626` çərçivə).


14. **`ph-slide-02-before-after.png`** (`1270×760 px`, PNG `≤ 450 KB`, `#000000` fon)
* İkiyə bölünmüş müqayisə — Solda `#EF4444` sərhədli kart: `"BEFORE: 2 Critical Leaks Exposed (service_role + public.\"orders\" RLS OFF)"`; Sağda `#10B981` sərhədli kart: `"3 MINUTES LATER: All Leaks Resolved ✓ + Protected by KeyHound Badge"`.


15. **`ph-avatar-240.gif`** (`240×240 px`, GIF `≤ 400 KB`, 3 kadrlı hamar loop)
* `#000000` fonda (mərkəzdə kəsilməyən təhlükəsiz sahədə) KeyHound tazısının **yalnız kiber-vizor xətti** `#FAFAFA` → `#EF4444` → `#10B981` rənglərinə dəyişir (`~0.8 s/kadr`, titrəməyən təmiz keçid).



**Təhvil Siyahısı (`03_SOCIAL_POSTS_READY/`):**

16. **`comic-02-rls-no-walls.png`** (`1080×1350 px`, 4:5 şaquli, 2×2 panel, PNG `≤ 1.2 MB`, xarici fon `#000000`, panellər `#0A0A0A` + `2px #262626` sərhəd)
* **Panel 1 (Yuxarı Sol):** Founder boş sahədə tək dayanan polad qapıya nəhəng qıfıl vurur: `"AUTH LOGIN + PRIVATE USERS DB"`.
* **Panel 2 (Yuxarı Sağ):** Kamera geri çəkilir — qapının sağında və solunda divar yoxdur; yerdə `#EF4444` ox: `"Supabase RLS = OFF"`.
* **Panel 3 (Aşağı Sol):** Yad bir tip əlində çay qapının yanından sakitcə keçib `"GET /rest/v1/users?select=*"` qutusunu aparıb gedir.
* **Panel 4 (Aşağı Sağ):** KeyHound tazısı `#10B981` qalxanı yerə vurub qapının iki tərəfinə dəmir divar ucaldır: `"ALTER TABLE public.\"users\" ENABLE ROW LEVEL SECURITY;"`. Sağ aşağıda: `"keyhound.dev"`.


17. **`comic-02-caption.txt`**
```text
Adding a login page without Supabase Row Level Security is like putting a vault door in an empty field.
Verify your public tables in 25s (passive GET-only) -> https://keyhound.dev

```


18. **`infographic-500-apps.png`** (`1080×1350 px`, 4:5 şaquli, PNG `≤ 800 KB`, `#000000` fon)
* **Başlıq:** `"We Passively Scanned 500+ AI-Built Web Apps. Here's What Leaked:"`
* **3 `#0A0A0A` statistik blok (`1px #262626` çərçivə — Cavidanın verdiyi real faizlər):**
* Blok 1 (`#EF4444`): `"XX% — Publicly Readable Supabase Tables (RLS Disabled)"`
* Blok 2 (`#EF4444`): `"YY% — Hardcoded Secret / AI API Keys in JS Chunks"`
* Blok 3 (`#F59E0B`): `"ZZ% — Production Source Maps (.js.map) Exposed"`


* **Alt sətir (`#A3A3A3`):** `"100% Passive GET/HEAD Research · Audit yours in 25s at keyhound.dev"`


19. **`infographic-500-apps-caption.txt`**
```text
We ran passive GET/HEAD checks across 500+ AI-built web apps.
Open Supabase tables and exposed client-side keys are far more common than most founders think.
Run a 25-second check on your own deployment -> https://keyhound.dev

```



**Paket 3 Bitmə Meyarı (DoD):** 3 Product Hunt faylı dəqiq ölçülərdə və çəki limitindədir; `comic-02` və `infographic-500-apps` mobil ekranda tam oxunur, real rəqəmlərlə doldurulub və hər ikisinin `.txt` caption faylı hazırdır.

---

## Paket 4 — 24/7 Deploy Guard Aktivləri və 15 Saniyəlik Motion Çarxı

**Təhvil Siyahısı (`02_READY_FOR_CAVID_WEB/`):**

20. **`guard-24-7.svg`** (`viewBox="0 0 280 160"`, şəffaf fon, SVGOMG sonrası `≤ 10 KB`)
* Arxa planda ay/gecə ikonu və yatan founder silueti (`#A3A3A3`); ön planda oyaq keşik çəkən KeyHound tazısı (eyni loqo baş DNT-si) `#10B981` yaşıl radar qalxanı ilə `"git push → deploy"` oxunu skan edir (Cavidin `/dashboard` və `$19/ay` upsell kartı üçün).


21. **`upsell-deploy-guard.png`** (`1080×560 px`, PNG `≤ 250 KB`, `#000000` fon)
* Solda `guard-24-7` illüstrasiyası; sağda mətn: `"One new AI prompt can disable RLS again."` (`#FAFAFA`) + `"24/7 Automatic Deploy Leak Guard · keyhound.dev"` (`#10B981`).



**Təhvil Siyahısı (`03_SOCIAL_POSTS_READY/`):**

22. **`reel-01-make-it-work.mp4`** (`1080×1920 px`, 9:16 şaquli, `14–15 saniyə`, `30 fps`, MP4 H.264 `≤ 8 MB`, CapCut Free keyframe zoom/shake + iri altyazı; Instagram Reels / TikTok düymələri örtməsin deyə bütün yazılar mərkəz safe-zone daxilində; Kadr 3–4-də Paket 2-dəki `state-critical` və `state-clean` vektorları yenidən istifadə olunur)
* **`00.0s – 03.5s` (Kadr 1):** Yorğun founder ekrana baxır. İri başlıq: `Prompt: "Supabase 401 error!! Just make it work!"`
* **`03.5s – 07.5s` (Kadr 2):** AI robotu `#EF4444` kəskin vektor qığılcımlı (blur/glow olmadan) `service_role` dinamitini birbaşa `client-bundle.js` üstünə skoçlayır. Yazı: `AI: "Fixed! Zero errors in browser."`
* **`07.5s – 11.5s` (Kadr 3):** Ekran `#EF4444` çərçivə ilə titrəyir; KeyHound tazısı təmiz vektor lazerlə dinamiti tutur və fitili kəsir. Yazı: `"CRITICAL LEAK CAUGHT IN 3.1s"`
* **`11.5s – 15.0s` (Kadr 4):** `#000000` fonda `#10B981` yaşıl qalxan + `KeyHound` loqosu: `"Check your AI app free in 25s → keyhound.dev"`


23. **`reel-01-caption.txt`**
```text
Prompt: "just make it work" — AI: "say less."
Check your AI-built app in 25s (free, passive GET-only): https://keyhound.dev

```



**Paket 4 Bitmə Meyarı (DoD):** `guard-24-7.svg ≤ 10 KB` (`0` rastr/qradient/blur), `upsell-deploy-guard.png ≤ 250 KB`, `reel-01-make-it-work.mp4 ≤ 8 MB` (səssiz rejimdə başdan-sona aydın anlaşılır, yazılar UI düymələrinin altında qalmır) və `reel-01-caption.txt` hazırdır.

---

## Mənbə Fayllarının Arxivləşdirilməsi

**Təhvil Siyahısı (`01_SOURCE_FILES/`):**

24. **`keyhound-brand-master.fig`** *(və ya Inkscape / Krita işçi faylları paketi)*
* Bütün loqo, ikon, maskot komponentləri, karikatura panelləri və Product Hunt slaydlarının redaktə edilə bilən master versiyası (hər paket bitdikcə yenilənir).



---

## Yekun Təhvil Matrisi (Cəmi 24 Fayl)

| # | Paket | Fayl Adı | Ölçü / Format | Maks. Çəki | Drive Qovluğu |
| --- | --- | --- | --- | --- | --- |
| 1 | Paket 1 | `logo.svg` | `180×40` SVG (şəffaf, Dark BG) | `≤ 3 KB` | `02_READY_FOR_CAVID_WEB/` |
| 2 | Paket 1 | `logo-light.svg` | `180×40` SVG (şəffaf, Light BG) | `≤ 3 KB` | `02_READY_FOR_CAVID_WEB/` |
| 3 | Paket 1 | `icon.svg` | `32×32` SVG (`rx="7"` + `#262626` border) | `≤ 2 KB` | `02_READY_FOR_CAVID_WEB/` |
| 4 | Paket 1 | `apple-touch-icon.png` | `180×180` PNG (tam kvadrat) | `≤ 35 KB` | `02_READY_FOR_CAVID_WEB/` |
| 5 | Paket 1 | `icon-512.png` | `512×512` PNG (`320px` dairə safe-zone) | `≤ 75 KB` | `02_READY_FOR_CAVID_WEB/` |
| 6 | Paket 1 | `opengraph-image.png` | `1200×630` PNG (`80px` safe-zone) | `≤ 220 KB` | `02_READY_FOR_CAVID_WEB/` |
| 7 | Paket 1 | `social-banner-x.png` | `1500×500` PNG (sol-alt `420×260` boş) | `≤ 300 KB` | `02_READY_FOR_CAVID_WEB/` |
| 8 | Paket 2 | `state-scanning.svg` | `240×160` SVG (şəffaf) | `≤ 8 KB` | `02_READY_FOR_CAVID_WEB/` |
| 9 | Paket 2 | `state-critical.svg` | `240×160` SVG (şəffaf) | `≤ 8 KB` | `02_READY_FOR_CAVID_WEB/` |
| 10 | Paket 2 | `state-clean.svg` | `240×160` SVG (şəffaf) | `≤ 8 KB` | `02_READY_FOR_CAVID_WEB/` |
| 11 | Paket 2 | `comic-01-openai-bill.png` | `1080×1350` PNG (4:5, 2×2 panel) | `≤ 1.2 MB` | `03_SOCIAL_POSTS_READY/` |
| 12 | Paket 2 | `comic-01-caption.txt` | TXT | — | `03_SOCIAL_POSTS_READY/` |
| 13 | Paket 3 | `ph-slide-01-hero.png` | `1270×760` PNG *(Cavid UI asılılığı)* | `≤ 450 KB` | `02_READY_FOR_CAVID_WEB/` |
| 14 | Paket 3 | `ph-slide-02-before-after.png` | `1270×760` PNG | `≤ 450 KB` | `02_READY_FOR_CAVID_WEB/` |
| 15 | Paket 3 | `ph-avatar-240.gif` | `240×240` GIF (3 kadr loop) | `≤ 400 KB` | `02_READY_FOR_CAVID_WEB/` |
| 16 | Paket 3 | `comic-02-rls-no-walls.png` | `1080×1350` PNG (4:5, 2×2 panel) | `≤ 1.2 MB` | `03_SOCIAL_POSTS_READY/` |
| 17 | Paket 3 | `comic-02-caption.txt` | TXT | — | `03_SOCIAL_POSTS_READY/` |
| 18 | Paket 3 | `infographic-500-apps.png` | `1080×1350` PNG *(Cavidan data asılılığı)* | `≤ 800 KB` | `03_SOCIAL_POSTS_READY/` |
| 19 | Paket 3 | `infographic-500-apps-caption.txt` | TXT | — | `03_SOCIAL_POSTS_READY/` |
| 20 | Paket 4 | `guard-24-7.svg` | `280×160` SVG (şəffaf) | `≤ 10 KB` | `02_READY_FOR_CAVID_WEB/` |
| 21 | Paket 4 | `upsell-deploy-guard.png` | `1080×560` PNG | `≤ 250 KB` | `02_READY_FOR_CAVID_WEB/` |
| 22 | Paket 4 | `reel-01-make-it-work.mp4` | `1080×1920` MP4 H.264 (`14–15s`, 30fps) | `≤ 8 MB` | `03_SOCIAL_POSTS_READY/` |
| 23 | Paket 4 | `reel-01-caption.txt` | TXT | — | `03_SOCIAL_POSTS_READY/` |
| 24 | Mənbə | `keyhound-brand-master.fig` | İşçi mənbə faylı (`.fig` / `.svg` / `.kra`) | — | `01_SOURCE_FILES/` |

