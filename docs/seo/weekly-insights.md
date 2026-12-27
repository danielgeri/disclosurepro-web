# DisclosurePro Weekly SEO & Analytics Feedback Log

This file is updated automatically every Sunday by the **Weekly SEO Feedback Loop** automation using live 28-day metrics from **Google Search Console** and **Google Analytics 4 (`properties/548362622` / `G-V1WBFNJ3ZT`)** via [`scripts/fetch_seo_metrics.py`](../../scripts/fetch_seo_metrics.py).

## One-Time Viewer Access Status
- **Service Account:** `disclosurepro-seo-analytics@project-45afdc2c-be1b-4a48-b04.iam.gserviceaccount.com`
- **Google Analytics 4 (`properties/548362622`):** ✅ Connected & Pulling Live Data
- **Google Search Console (`sc-domain:disclosurepro.ai`):** ✅ Connected & Pulling Live Data (40 top pages tracked, 1,316 impressions, 20 organic clicks, 1.52% CTR)

---

## Live Snapshot — Dec 27, 2026 (`Last 28d vs. Prior 28d`)

### 1. GA4 28-Day Performance & Conversion Metrics
| Metric | Last 28 Days | Prior 28 Days | Change |
| :--- | :---: | :---: | :---: |
| **Active Users** | **101** | 62 | **+62.9%** (first time crossing 100+ users; +14.8% WoW vs. Dec 20) |
| **New Users** | **101** | 61 | **+65.6%** |
| **Sessions** | **103** (`66` blog = `64.1%`) | 71 | **+45.1%** (+6.5% blog sessions vs. Dec 20) |
| **Engaged Sessions** | **25** (`24.3%` eng rate) | 24 (`33.8%`) | **+4.2%** engaged sessions (-9.5 pts eng rate) |
| **Page Views** | **109** | 68 | **+60.3%** |
| **Event Count** | **361** | 248 | **+45.6%** |
| **Distinct Blog Articles in Top 40** | **36** | — | Steady Breadth |

#### CTA Conversion Funnel Audit (App CTR North Star)
| Event Name | 28-Day Clicks | Rate / Status |
| :--- | :---: | :--- |
| `play_store_click` | **0** | Nov 23–28 `/download/` click rolled off 28d window |
| `early_access_click` | **0** | Nov 23–28 `/download/` click rolled off 28d window |
| `cta_download_click` | **0** | Tracking Active |
| `blog_cta_click` | **0** | Blog-to-app bridge still `0.0%` across `66` blog sessions |
| **Total App CTA Clicks** | **0** | **`siteAppCtrPct`: 0.0% / `blogAppCtrPct`: 0.0%** |

**Key GA4 Funnel Leak & Conversion Findings (12 blog pages with >=3 sessions or >=90s dwell & 0 CTA clicks):**
- **First 100+ User / 100+ Session Milestone (+62.9% Users, +60.3% Pageviews):** Traffic crossed `101` active users and `103` sessions (`66` blog sessions) for the first time, even as sitewide engagement rate dipped to `24.3%` due to homepage `/` surging to `31` sessions (`22.6%` eng), pre-Dec-21 404 bounces on `/blog/san-antonio-tx-termites/` (`3` sessions, `0%` eng — restored Dec 21), and legacy-template bounces on `/blog/palm-coast-fl-termites/` (`2` sessions, `0%` eng) and `/blog/edmond-ok-termites/` (`2` sessions, `0%` eng).
- **Zero Tracked App CTA Clicks in Trailing 28 Days (Conversion Bottleneck #1):** Now that the late-November `/download/` clicks rolled off the 28-day window, converting engaged 2–11 minute blog readers into clicks on `/download` and Google Play is our #1 urgent priority. Notice that **7 of our 12 GA4 funnel leaks** (`billings-mt` 657.1s, `deer-valley-az` 509.8s, `palm-bay-fl` 382.8s, `chico-ca` 354.8s, `baton-rouge-la` 272.9s, `sacramento-ca` 134.0s stub, `longmont-co` 115.3s) are STILL unrefreshed legacy templates or only recently refreshed within the last 10 days—and our #1 engaged hub `/blog/seller-disclosure-fraud-nondisclosure-remedies/` (`3` sessions, `66.7%` eng, `191.2s` dwell) still has only 1 passive `[DisclosurePro AI app](/download)` link.
- **Urgent Unrefreshed GA4 Bounces & High-Dwell Leaks Queued First for MWF:**
  1. `/blog/palm-coast-fl-termites/` (**NEW Page-1 GSC clicker: 14 imp, 1 click / 7.14% CTR @ pos 6.36** + **`2` GA4 sessions bouncing at `0.0%` eng / `0.0s` dwell** on legacy Oct 4 template — **queued #2 Monday 9 AM!**).
  2. `/blog/baton-rouge-la-termites/` (**Active GSC clicker: 35 imp, 1 click @ pos 14.06** + **`272.9s` / 4.5m GA4 funnel leak** on legacy Aug 25 template with bold FAQs — **queued #3 Wednesday 9 AM!**).
  3. `/blog/longmont-co-termites/` (**NEW GSC clicker: 11 imp, 1 click / 9.09% CTR @ pos 15.27** + **`115.3s` GA4 funnel leak**, legacy Sep 24 template — queued in `refreshQueue`).
  4. `/blog/chico-ca-termites/` (`12` GSC imp, `1` click / `8.33%` CTR + **`354.8s` / 5.9m dwell, 2 pageviews**, legacy Sep 24 template — queued in `refreshQueue`).
  5. `/blog/sacramento-ca-termites/` (**`134.0s` dwell** on a **thin 48-line Aug 3 stub** — queued in `refreshQueue`).
  6. `/blog/deer-valley-az-termites/` (**`509.8s` / 8.5m dwell**) & `/blog/palm-bay-fl-termites/` (**`382.8s` / 6.4m dwell**) — both still legacy Aug/Sep templates in `refreshQueue`.

### 2. Google Search Console Overview (Nov 27 – Dec 24, 2026)
- **Top 40 Ranking Pages Totals:** **1,316 impressions**, **20 organic clicks** (holding all-time high!), **1.52% CTR** (**NEW ALL-TIME HIGH CTR!** `+16.9%` relative lift vs. `1.30%` on Dec 20, `+38.2%` vs. `1.10%` on Dec 6, and **`2.27x`** vs. `0.67%` on Nov 22), **16 striking-distance opportunities** (`7` unoptimized before today's `3` upgrades; all `4` remaining queued for Mon/Wed/Fri refreshes!).
- **Zero Active 404s Verified!** Both Page-1 404 recoveries (`san-antonio-tx-termites` @ pos `8.0`, 19 imp, 1 click; `colorado-springs-termites` @ pos `7.0`, 16 imp, 1 click) were cleanly restored Dec 21—eliminating 100% of live GSC/GA4 404s.
- **Strategy Validation — Legal Hub, 404 Recovery & Colorado Breakout:**
  - `/blog/seller-disclosure-fraud-nondisclosure-remedies/` surged **+21.8% WoW** to **123 impressions, 2 clicks, climbing onto Page 1 at pos `9.77`** (up from 10.28).
  - `/blog/san-jose-ca-termites/` (restored Dec 7 from 404) broke into the **Top 5 at pos `4.84` (`5.26%` CTR, 1 click)**!
  - `/blog/washington-dc-termites/` (rebuilt Dec 6) climbed to **`8.33%` CTR (`2` clicks / `24` imp @ pos `8.08`)**!
  - **Colorado 3-Clicker Breakout:** `colorado-springs-termites` (`1` click @ pos `7.0`), `lakewood-co-termites` (`1` click @ pos `25.0`), and `longmont-co-termites` (**NEW** `1` click / `9.09%` CTR @ pos `15.27`) all generated clicks just as our new CO CREC Form SPD19 hub went live Dec 25!
- **All 18 Click-Generating URLs (20 total clicks):** `/blog/seller-disclosure-fraud-nondisclosure-remedies/` (**2** / `123` imp / `1.63%` CTR / pos `9.77`), `/blog/washington-dc-termites/` (**2** / `24` / `8.33%` / pos `8.08`), `/` (`1` / `81` / `1.23%` / pos `5.15`), `/blog/honolulu-hi-termites/` (`1` / `58` / `1.72%` / pos `14.24`), `/blog/corpus-christi-tx-roofs/` (`1` / `39` / `2.56%` / pos `18.00`), `/blog/baton-rouge-la-termites/` (`1` / `35` / `2.86%` / pos `14.06`), `/blog/albuquerque-nm-termites/` (`1` / `33` / `3.03%` / pos `6.15`), `/blog/billings-mt-termites/` (`1` / `30` / `3.33%` / pos `20.53`), `/blog/knoxville-tn-termites/` (`1` / `28` / `3.57%` / pos `7.11`), `/blog/san-antonio-tx-termites/` (`1` / `19` / `5.26%` / pos `8.00`), `/blog/san-jose-ca-termites/` (`1` / `19` / `5.26%` / pos `4.84`), `/blog/fayetteville-ar-termites/` (`1` / `17` / `5.88%` / pos `16.41`), `/blog/colorado-springs-termites/` (`1` / `16` / `6.25%` / pos `7.00`), `/blog/yuma-az-termites/` (`1` / `15` / `6.67%` / pos `13.80`), `/blog/palm-coast-fl-termites/` (`1` / `14` / `7.14%` / pos `6.36`), `/blog/lakewood-co-termites/` (`1` / `13` / `7.69%` / pos `25.00`), `/blog/chico-ca-termites/` (`1` / `12` / `8.33%` / pos `39.25`), `/blog/longmont-co-termites/` (`1` / `11` / `9.09%` / pos `15.27`).
- **Critical Diagnostic Audits Uncovered Today:**
  1. **Brand-New 51-Impression Page-1 Conversational Query Wave (`"who in [city, st] can tell whether damage to my house came from termites?"`):** Four legacy Aug/Sep pages suddenly jumped onto **Page 1 (pos 6.93–9.80)** with `0%` CTR for this exact homeowner/AI-search question: `north-peoria-il-termites` (`17` imp @ pos `7.59` — **optimized today!**), `south-bend-in-termites` (`14` imp @ pos `6.93` — **optimized today!**), `new-haven-ct-termites` (`10` imp @ pos `9.30` — **Friday 9 AM refresh!**), and `new-orleans-la-termites` (`10` imp @ pos `9.80` — **Monday 9 AM #1 refresh!**). Added a dedicated **Priority 0** national hub `who-can-tell-if-house-damage-is-from-termites-inspector-vs-engineer` to capture this exact query format nationwide!
  2. **Final Active Page With 10 Corrupted `,000` Currency Typos:** `new-orleans-la-termites` (`10` corrupted dollar typos + attorney impersonation + bold FAQs + Page-1 pos `9.80` query) is now the **ONLY** active GSC/GA4 page with currency bugs — promoted to **#1 in `refreshQueue` for Monday 9 AM**!
  3. **`/blog/california-tds-spq-disclosure-guide/` Needs Full Structural Upgrade:** Rose to **#2 highest-impression page sitewide (`110` imp @ pos `15.73`)**, yet slipped to `0%` CTR and logged a `0%`-eng GA4 bounce; it is still a thin 76-line Nov 9 draft with `0` `/download` prose bridges and no links to newer CA hubs (`sb-326`, `mello-roos`, `section-1-vs-section-2`) — promoted to **#4 in `refreshQueue` (Wednesday 9 AM)**.
  4. **High-Signal State Gaps Without Hubs:** **Montana** (`30` page imp + `10` `"are there termites in montana"` query imp + `1` click + `#1` sitewide GA4 dwell `657.1s` / 11.0m on `billings-mt`), **Washington** (`18` `"wdi inspection tacoma wa"` query imp + `2` GA4 sessions in `bellingham-wa`), **Connecticut** (NEW Page-1 surge: `10` imp @ pos `9.30` in New Haven/Hartford), **Oklahoma** (`2` GA4 sessions in `edmond-ok` + `9` `"termites tulsa"` query imp), **Iowa** (`10` imp `"termite inspections"` cannibalization in `des-moines-ia`), and **Nevada** (`9` imp `"are there termites in las vegas"` in `north-las-vegas-nv`) — all newly prioritized at the top of `editorial-queue.csv`!

### 3. Immediate Closed-Loop Optimizations Applied Today (Top 3 Unoptimized GSC Striking-Distance Pages)
1. **`/blog/north-peoria-il-termites/` (#1 Unoptimized Striking Distance: `"who in peoria, il can tell whether damage to my house came from termites?"`, 17 imp @ pos 7.59, Page 1, 0% CTR):**
   - Retitled from *"The Ultimate Guide..."* to *"Termite Damage in Peoria, IL: Who Inspects It, 765 ILCS 77 & Credits"* and added an early exact-query H2 (`Who in Peoria, IL Can Tell Whether Damage to Your House Came From Termites?`) comparing **IDPH-licensed Structural Pest Control Technicians (NPMA-33)**, **IDFPR Home Inspectors (who disclaim pests)**, and **Illinois Structural Engineers**.
   - Stripped travel-brochure fluff, replaced the legacy green `<div>` CTA with the early dual-button `.mid-article-cta`, added a Peoria neighborhood risk table + `$95–$52,000+` contractor cost table (verified Keller Colonial case-study math), two benefit-first `/download` prose bridges, exact-query `###` FAQs, and 5 trailing-slash internal links (`/blog/illinois-residential-real-property-disclosure-guide/`, `/blog/termite-inspection-wdo-wdi-report-buyer-guide/`, `/blog/buying-house-with-termite-history-disclosure-guide/`, `/blog/how-to-write-repair-credit-addendum-after-inspection/`, `/blog/undisclosed-termite-damage-after-closing-seller-liability/`).
2. **`/blog/fayetteville-ar-termites/` (#2 Unoptimized Striking Distance: `"fayetteville termite damage lawyer"`, 15 query imp @ pos 18.0 + 17 total page imp / 1 click + active GA4 bounce `4.2s` + cannibalizing with `fayetteville-nc-termites` + First-Person Attorney Impersonation):**
   - Retitled to *"Fayetteville, AR Termite Damage: WDI Reports, Caveat Emptor & Lawyers"* (front-loading `Fayetteville, AR` to resolve NC/AR cannibalization), stripped first-person attorney/broker impersonation and Ozark travel fluff, and added a dedicated H2 + FAQ contrasting Arkansas *Currier v. Spencer* post-close fraud litigation (`$15,000–$50,000+`) against pre-close ASPB WDI & AI disclosure review (with non-legal-advice disclaimer).
   - Replaced the legacy green `<div>` with the early dual-button `.mid-article-cta`, added a Washington County neighborhood risk table + `$95–$37,300+` itemized contractor cost table (verified Mount Sequoyah math), two benefit-first `/download` bridges, and 5 trailing-slash internal links (`/blog/arkansas-caveat-emptor-sellers-property-disclosure-guide/`, `/blog/undisclosed-termite-damage-after-closing-seller-liability/`, `/blog/seller-disclosure-fraud-nondisclosure-remedies/`, `/blog/termite-inspection-wdo-wdi-report-buyer-guide/`, `/blog/how-to-write-repair-credit-addendum-after-inspection/`).
3. **`/blog/south-bend-in-termites/` (#3 Unoptimized Striking Distance & Highest-Ranking Unoptimized Page-1 Query: `"who in south bend, in can tell whether damage to my house came from termites?"`, 14 imp @ pos 6.93, 0% CTR):**
   - Retitled from *"The Ultimate Guide..."* to *"Termite Damage in South Bend, IN: Who Inspects It, Form 46234 & Credits"* and added an early exact-query H2 (`Who in South Bend, IN Can Tell Whether Damage to Your House Came From Termites?`) comparing **OISC Category 7B-certified WDI Inspectors (NPMA-33)**, **Indiana Licensed Home Inspectors**, and **Licensed Structural Engineers**.
   - Stripped Notre Dame/Studebaker travel-brochure intro, replaced the legacy green `<div>` with the early dual-button `.mid-article-cta`, added a St. Joseph County neighborhood risk table + `$95–$36,200+` contractor cost table (verified Sunnymede Tudor math), two benefit-first `/download` bridges, exact-query `###` FAQs, and 5 trailing-slash internal links (`/blog/indiana-sellers-residential-real-estate-sales-disclosure-guide/`, `/blog/termite-inspection-wdo-wdi-report-buyer-guide/`, `/blog/buying-house-with-termite-history-disclosure-guide/`, `/blog/how-to-write-repair-credit-addendum-after-inspection/`, `/blog/undisclosed-termite-damage-after-closing-seller-liability/`).

### 4. Mon/Wed/Fri Pipeline Reprogramming for This Week
1. **Editorial Queue Re-prioritization (`docs/seo/editorial-queue.csv`):**
   - Archived the 6 newly completed Dec 21–25 articles (`san-antonio-tx`, `colorado-springs`, `undisclosed-termite-damage-after-closing-seller-liability`, `arkansas`, `tennessee`, `colorado`) to the bottom so **ALL uncompleted rows sit strictly at the very top in clean ascending numeric order (`Priority 0..38`)**.
   - **Placed 4 high-velocity `Priority 0` guides at rows 1–4** for Monday & Wednesday 9 AM:
     - `who-can-tell-if-house-damage-is-from-termites-inspector-vs-engineer` (**Consolidates the brand-new 51-imp Page-1 `"who in [city] can tell whether damage to my house came from termites?"` wave** across IL, IN, CT, and LA).
     - `montana-adverse-material-facts-disclosure-guide` (**Captures Montana's 40+ GSC imp, 1 click, and #1 sitewide GA4 dwell [657.1s / 11.0m]** with zero state hub).
     - `washington-form-17-seller-disclosure-guide` (**Captures Washington's 18 `"wdi inspection tacoma wa"` query imp + 2 GA4 sessions in Bellingham**).
     - `connecticut-residential-property-condition-report-guide` (**Captures Connecticut's new Page-1 surge [10 imp @ pos 9.30]** with zero state hub).
   - **Re-ordered remaining uncompleted priorities (`1–38`)** directly by live Dec 27 demand: promoted `buying-as-is-property-what-sellers-must-still-disclose` to **Priority 1** (mirroring #1 GSC/GA4 clicker `seller-disclosure-fraud-nondisclosure-remedies`), followed by newly added **Oklahoma (2)**, **Georgia (3)**, newly added **Iowa (4)** and **Nevada (5)**, Missouri (6), Minnesota (7), Michigan (8), New Jersey (9), Wisconsin (10), and high-intent HOA/structural/defect & major-metro guides.
2. **Dynamic Sprint Reprogramming (`docs/seo/active-sprint.json`):**
   - Kept **`newArticlesPerRun: 2`** and **`refreshesPerRun: 2`** so Mon/Wed/Fri deliver **6 high-impact refreshes + 6 Priority-0/top-demand guides** this week—clearing **100% of remaining unoptimized striking-distance pages** plus our top GA4 bounces/high-dwell leaks.
   - **Rebuilt 22-slug `refreshQueue`**: Monday 9 AM fixes **`new-orleans-la-termites`** (last active 10-bug `,000` currency page + attorney impersonation + Page-1 pos 9.80 query!) and **`palm-coast-fl-termites`** (Page-1 pos 6.36 clicker bouncing at 0% eng across 2 GA4 sessions); Wednesday 9 AM upgrades **`baton-rouge-la-termites`** (35 imp + 1 click + 272.9s GA4 dwell) and **`california-tds-spq-disclosure-guide`** (#2 page sitewide at 110 imp, thin 76-line draft); Friday 9 AM clears the final two unoptimized striking-distance queries (**`louisville-ky-termites`** pos 19.0 + **`new-haven-ct-termites`** Page-1 pos 9.30), followed by `akron-oh`, `longmont-co`, `seller-disclosure-fraud-nondisclosure-remedies`, `carmel-in`, `corpus-christi-tx-roofs`, `birmingham-al`, `chico-ca`, `sacramento-ca` (48-line stub), `deer-valley-az`, `palm-bay-fl`, `cary-nc`, `brooklyn-ny-roofs`, `alexandria-va`, `charleston-sc`, `lakewood-co`, and `chula-vista-ca`.
   - **Refreshed `priorityInternalLinkTargets`** with exact live `/blog/.../` URLs ranking #4–15 in Dec 27 GSC (including newly restored `san-antonio-tx-termites` & `colorado-springs-termites` and newly published Dec 23–25 hubs `undisclosed-termite-damage-after-closing-seller-liability`, `arkansas`, `tennessee`, `colorado`).
   - **Upgraded `styleAndCtaDirectives`** with the `"Who in [City] Can Tell Whether Damage Came From Termites?"` 3-pro comparison blueprint (WDI inspector vs. general home inspector vs. structural engineer), stricter conversion-first `/download` bridge placement to break the 28-day `0`-click app CTA drought across `66` blog sessions, and the expanded 25-hub state/national linking flywheel.
3. **Prompt & Sidecar Evolution (`docs/seo/prompt-template.md` & `write-blog-posts/sidecar.json`):**
   - Codified the `"Who Can Tell If Damage Is From Termites?"` exact-query framing + 3-inspector comparison table, updated the live hub directory to 25 state/regional + 8 national hubs (including AR, TN, CO, and `undisclosed-termite-damage-after-closing-seller-liability`), and sharpened conversion copy directives in `prompt-template.md` and `sidecar.json` while preserving valid JSON and exact `agent_permissions`.

---

## Live Snapshot — Dec 20, 2026 (`Last 28d vs. Prior 28d`)

### 1. GA4 28-Day Performance & Conversion Metrics
| Metric | Last 28 Days | Prior 28 Days | Change |
| :--- | :---: | :---: | :---: |
| **Active Users** | **88** | 55 | **+60.0%** (+54.4% vs. Dec 6) |
| **New Users** | **88** | 54 | **+63.0%** |
| **Sessions** | **89** (`62` blog = `69.7%`) | 64 | **+39.1%** (+17.0% blog sessions vs. Dec 6) |
| **Engaged Sessions** | **28** (`31.5%` eng rate) | 23 (`35.9%`) | **+21.7%** engaged sessions (-4.4 pts eng rate) |
| **Page Views** | **96** | 61 | **+57.4%** |
| **Event Count** | **330** | 222 | **+48.6%** |
| **Distinct Blog URLs in Top 40** | **38** | — | Steady Breadth |

#### CTA Conversion Funnel Audit (App CTR North Star)
| Event Name | 28-Day Clicks | Rate / Status |
| :--- | :---: | :--- |
| `play_store_click` | **1** | Active (via `/download/`) |
| `early_access_click` | **1** | Active (via `/download/`) |
| `cta_download_click` | **0** | Tracking Active |
| `blog_cta_click` | **0** | Blog-to-app bridge still `0.0%` across `62` blog sessions |
| **Total App CTA Clicks** | **2** | **`siteAppCtrPct`: 2.25% / `blogAppCtrPct`: 0.0%** |

**Key GA4 Funnel Leak & Conversion Findings (14 blog pages with >=3 sessions or >=90s dwell & 0 CTA clicks):**
- **Traffic & Content Velocity Breakthrough (+60.0% Active Users, +57.4% Pageviews):** Active users jumped from `57` (Dec 6) to **`88`** (`+54.4%` in two weeks), led by homepage `/` surging to `25` sessions (`24.0%` eng, which pulled sitewide engagement rate down to `31.5%` even as engaged sessions rose `+21.7%` to `28`) and blog sessions expanding to `62`.
- **High-Intent Legal Hub Validated Immediately:** `/blog/seller-disclosure-fraud-nondisclosure-remedies/` (published Nov 25) surged to **#2 GA4 blog page (`3` sessions, `66.7%` eng, `191.2s` / 3.2m dwell)** AND **#1 click-generating URL in GSC (`101` imp, `2` clicks)**!
- **`/download/` Organic Momentum + Blog Bridge Bottleneck:** `/download/` improved from pos `6.60` (10 imp) to **pos `5.93` (15 imp, 1 click / 6.67% CTR)** while holding a **200% App CTR** in GA4 (`1 play_store_click` + `1 early_access_click`, `90.1s` dwell). Converting engaged 2–13 minute blog readers into `/download` and Google Play clicks remains our #1 conversion priority—upgrading in-copy prose links to **action-oriented, benefit-first anchor copy** this week.
- **Top Unrefreshed GA4 Funnel Leaks & Bouncing Legacy Pages Queued for Immediate MWF Refresh:**
  1. `/blog/knoxville-tn-termites/` (`1` session, `100%` eng, **`138.1s` dwell**, **Page-1 GSC clicker: 25 imp, 1 click @ pos 7.92**, still legacy Aug 29 template — **queued #2 for Monday 9 AM!**).
  2. `/blog/chandler-az-termites/` (`2` sessions, **`0.0%` eng / `2.8s` dwell**, **Page-1 GSC: 22 imp @ pos 5.32**, bouncing on legacy Aug 23 template — **queued #4 for Wednesday 9 AM!**).
  3. `/blog/chico-ca-termites/` (`1` session, `100%` eng, **`354.8s` / 5.9m dwell, 2 pageviews**, **22 GSC imp + 1 click**, legacy Sep 24 template — queued in `refreshQueue`).
  4. `/blog/sacramento-ca-termites/` (`1` session, `100%` eng, **`134.0s` dwell**, **thin 48-line Aug 3 stub** — queued in `refreshQueue`).
  5. `/blog/deer-valley-az-termites/` (`1` session, `100%` eng, **`509.8s` / 8.5m dwell**, legacy Aug 31 template — queued in `refreshQueue`).
  6. `/blog/palm-bay-fl-termites/` (`1` session, `100%` eng, **`382.8s` / 6.4m dwell**, legacy Sep 15 template — queued in `refreshQueue`).
  7. `/blog/washington-dc-termites/` (`4` sessions, #1 GA4 blog page, **doubled to 2 GSC clicks / 7.41% CTR** since our Dec 6 rebuild — monitoring post-Dec-6 cohort).

### 2. Google Search Console Overview (Nov 20 – Dec 17, 2026)
- **Top 40 Ranking Pages Totals:** **1,536 impressions**, **20 organic clicks** (**new all-time high**: `+11.1%` vs. 18 on Dec 6, `+66.7%` vs. 12 on Nov 29, `3.3x` vs. Nov 22), **1.30% CTR** (**+18.2% relative lift** vs. `1.10%` on Dec 6; nearly **2x** vs. `0.67%` on Nov 22), **17 striking-distance opportunities** (**100% now optimized** after today's 3 upgrades!).
- **Strategy Validation — State Hubs, 404 Recovery & Refreshes Driving All-Time High CTR:**
  - `/blog/seller-disclosure-fraud-nondisclosure-remedies/` jumped to **#1 clicker sitewide (`101` imp, `2` clicks / `1.98%` CTR, pos `10.28`)**.
  - `/blog/california-tds-spq-disclosure-guide/` surged **+77.6%** (from 58 on Dec 6 to **103 imp + 1 click**, pos `11.96`).
  - `/blog/washington-dc-termites/` (rebuilt Dec 6) doubled clicks to **2 organic clicks (`7.41%` CTR, pos `7.93`)**.
  - `/blog/san-jose-ca-termites/` (restored Dec 7 from Page-1 404!) climbed from pos `6.22` to **pos `5.09` with 1 organic click (`4.35%` CTR)**.
  - `/blog/kansas-city-mo-termites/` (rebuilt Dec 7) surged **+130%** in impressions (`10` -> `23` imp, `1` click / `4.35%` CTR).
- **All 18 Click-Generating URLs (20 total clicks):** `/blog/seller-disclosure-fraud-nondisclosure-remedies/` (**2** / `101` imp / `1.98%` CTR / pos `10.28`), `/blog/washington-dc-termites/` (**2** / `27` / `7.41%` / pos `7.93`), `/blog/california-tds-spq-disclosure-guide/` (`1` / `103` / pos `11.96`), `/blog/honolulu-hi-termites/` (`1` / `63` / pos `13.57`), `/blog/albuquerque-nm-termites/` (`1` / `38` / pos `6.13`), `/blog/billings-mt-termites/` (`1` / `37` / pos `22.43`), `/blog/corpus-christi-tx-roofs/` (`1` / `34` / pos `22.18`), `/blog/columbia-md-termites/` (`1` / `29` / pos `16.93`), `/blog/knoxville-tn-termites/` (`1` / `25` / pos `7.92`), `/blog/kansas-city-mo-termites/` (`1` / `23` / pos `10.91`), `/blog/san-jose-ca-termites/` (`1` / `23` / pos `5.09`), `/blog/chico-ca-termites/` (`1` / `22` / pos `32.73`), `/blog/san-antonio-tx-termites/` (`1` / `21` / pos `8.48` — **404!**), `/blog/corpus-christi-tx-termites/` (`1` / `19` / pos `10.89`), `/blog/colorado-springs-termites/` (`1` / `16` / pos `7.00` — **404!**), `/blog/lakewood-co-termites/` (`1` / `16` / pos `24.06`), `/blog/yuma-az-termites/` (`1` / `15` / pos `14.07`), `/download/` (`1` / `15` / pos `5.93`).
- **Critical Diagnostic Audits Uncovered Today:**
  1. **TWO URGENT Live Page-1 404s Actively Receiving Clicks:**
     - `https://www.disclosurepro.ai/blog/san-antonio-tx-termites/` (**pos `8.48`, `21` imp, `1` click / `4.76%` CTR** — missing from `src/content/blog/`!).
     - `https://www.disclosurepro.ai/blog/colorado-springs-termites/` (**pos `7.00`, `16` imp, `1` click / `6.25%` CTR** — missing from `src/content/blog/`!).
     - Both promoted to **Priority 0 #1 & #2** (exact GSC slugs preserved!) for Monday 9 AM restoration.
  2. **Exploding 164+ Impression `"[City] Termite Damage Lawyer"` Cluster:** `"round rock termite damage lawyer"` (`30` imp @ pos `4.37`), `"little rock termite damage lawyer"` (`23` imp @ pos `5.26`), `"tampa termite damage lawyer"` / `"attorney"` (`57` combined imp @ pos `10.5–28.8`), `"fayetteville termite damage lawyer"` (`27` imp cannibalized across `fayetteville-nc` & `fayetteville-ar`), `"corpus christi termite damage lawyer"` (`15` imp @ pos `13.2`), `"tallahassee termite damage lawyer"` (`12` imp). Added dedicated **Priority 0** hub `undisclosed-termite-damage-after-closing-seller-liability` for Wednesday 9 AM!
  3. **Core National Hub Still Serving Pre-Nov-18 Legacy Green `<div>` CTA:** `/blog/buying-house-with-termite-history-disclosure-guide/` (published Nov 16) climbed onto **Page 1 (`27` imp @ pos `9.93`, `0%` CTR)** while still using a legacy inline green `<div>` banner and `0` `/download` prose links — promoted to **#3 in `refreshQueue`** (Wednesday 9 AM).
  4. **2 Active Pages Still Have 10 Corrupted `,000` Currency Typos:** `santa-ana-ca-termites` (10 hits, 14 query imp — **#1 Monday refresh**) and `stockton-ca-termites` (10 hits, 19 query imp `"termite inspections stockton"` — **#5 Friday refresh**).
  5. **New State & Cannibalization Clusters:** Ohio termite queries (`"are termites common in ohio"` + `"signs of termites ohio"`, 41+ query imp across `cincinnati-oh` pos 4.0/13.56, `akron-oh` 42 imp, `dayton-oh`), **Arkansas NEW Page-1 surge** (`little-rock-ar` 23 imp @ pos 5.26 + `fayetteville-ar` 8 imp @ pos 18.0 + GA4 — added Priority 0 Arkansas hub!), **Colorado double-clicker surge** (`colorado-springs` 404 + `lakewood-co` 1 click + `longmont-co` 115.3s dwell — promoted CO SPD19 hub to Priority 2!), **Tennessee Page-1 clicker** (`knoxville-tn` 25 imp + 1 click @ pos 7.92 — promoted TN RF201 hub to Priority 1!), and **Washington State surge** (`tacoma-wa` 19 query imp + `bellingham-wa` 2 GA4 sessions — promoted WA Form 17 hub to Priority 3!).

### 3. Immediate Closed-Loop Optimizations Applied Today (Final 3 Unoptimized GSC Striking-Distance Pages — Reaching 17/17 = 100% Coverage)
1. **`/blog/oakland-ca-roofs/` (#1 Unoptimized Striking Distance: `"roofing tips east bay"`, 28 imp @ pos 6.79, 0% CTR + Legacy Attorney Impersonation & Green `<div>` CTA):**
   - Retitled from *"The Ultimate Guide..."* to *"East Bay & Oakland Roofing Tips: California TDS/SPQ Disclosures, WUI Codes & Credits"* and added an early H2 (`Essential Roofing Tips for East Bay & Oakland Homebuyers`) + matching FAQ targeting the exact pos 6.79 query.
   - Stripped attorney impersonation and travel-brochure intro, added East Bay neighborhood roof risk table + `$250–$62,600+` contractor cost table (verified Montclair case study math), early dual-button `.mid-article-cta`, two contextual `/download` prose bridges, and 5 trailing-slash internal links (`/blog/california-tds-spq-disclosure-guide/`, `/blog/roof-certification-remaining-useful-life-negotiation/`, `/blog/unpermitted-adu-garage-conversion-disclosure-risks/`, `/blog/how-to-write-repair-credit-addendum-after-inspection/`, `/blog/berkeley-ca-termites/`).
2. **`/blog/little-rock-ar-termites/` (#2 Unoptimized Striking Distance: `"little rock termite damage lawyer"`, 23 imp @ pos 5.26, 0% CTR + Legacy Attorney Impersonation & Green `<div>` CTA):**
   - Retitled to *"Little Rock Termite Damage: Caveat Emptor, WDI Reports & When to Call a Lawyer"*, stripped first-person attorney/broker impersonation, and added a dedicated H2 + FAQ contrasting Arkansas *Currier v. Spencer* fraud litigation ($15,000–$50,000+) against pre-close ASPB WDI & AI disclosure auditing.
   - Added Pulaski County neighborhood risk table + `$95–$40,500+` itemized contractor cost table (verified Hillcrest math), early dual-button `.mid-article-cta`, two contextual `/download` bridges, and 4 trailing-slash internal links (`/blog/seller-disclosure-fraud-nondisclosure-remedies/`, `/blog/termite-inspection-wdo-wdi-report-buyer-guide/`, `/blog/buying-house-with-termite-history-disclosure-guide/`, `/blog/how-to-write-repair-credit-addendum-after-inspection/`).
3. **`/blog/irvine-ca-termites/` (#3 & Final Unoptimized Striking Distance: `"termite inspections irvine"`, 16 imp @ pos 17.12, 0% CTR + Legacy Green `<div>` CTA & Bold-Text FAQs):**
   - Retitled to *"Termite Inspections in Irvine, CA: Section 1 WDO, HOA Rules & Repair Credits"*, stripped travel-brochure intro, and converted bold FAQs to semantic `###` H3 exact-query headings.
   - Added Irvine master-planned village termite risk table + `$125–$43,500+` contractor cost table (verified Woodbridge math), early dual-button `.mid-article-cta`, two contextual `/download` bridges, and 5 trailing-slash internal links (`/blog/california-tds-spq-disclosure-guide/`, `/blog/section-1-vs-section-2-termite-report-california/`, `/blog/california-sb-326-balcony-inspection-hoa-assessments/`, `/blog/mello-roos-special-tax-districts-california-nhd/`, `/blog/how-to-write-repair-credit-addendum-after-inspection/`).

### 4. Mon/Wed/Fri Pipeline Reprogramming for This Week
1. **Editorial Queue Re-prioritization (`docs/seo/editorial-queue.csv`):**
   - Archived all 12 newly completed Dec 7–18 articles to the bottom so **ALL uncompleted rows sit strictly at the very top in clean ascending numeric order (`Priority 0..34`)**.
   - **Inserted 4 Priority 0 topics at rows 1–4** for Monday & Wednesday 9 AM:
     - `san-antonio-tx-termites` (**URGENT Page-1 404 recovery** — pos `8.48`, `21` imp, `1` click right now).
     - `colorado-springs-termites` (**URGENT Page-1 404 recovery** — pos `7.00`, `16` imp, `1` click right now; exact GSC slug preserved).
     - `undisclosed-termite-damage-after-closing-seller-liability` (**Consolidates exploding 164+ imp `"[city] termite damage lawyer"` cluster** and expands on #1 clicker `seller-disclosure-fraud-nondisclosure-remedies`).
     - `arkansas-caveat-emptor-sellers-property-disclosure-guide` (**Captures Arkansas's new 31+ imp Page-1 surge** across Little Rock & Fayetteville with zero state hub).
   - **Re-ordered remaining uncompleted priorities (`1–34`)** directly by live Dec 20 GSC/GA4 velocity: Tennessee (1), Colorado (2), Washington (3), Georgia (4), Missouri (5), Minnesota (6), Michigan (7), New Jersey (8), Wisconsin (9), Buying As-Is Legal Guide (10), followed by high-intent defect & major-metro guides.
2. **Dynamic Sprint Reprogramming (`docs/seo/active-sprint.json`):**
   - Kept **`newArticlesPerRun: 2`** and **`refreshesPerRun: 2`** so Mon/Wed/Fri execute **6 high-impact refreshes + 6 Priority-0/top-state guides** this week.
   - **Rebuilt 20-slug `refreshQueue`** putting Monday's urgent fixes (`santa-ana-ca-termites` 10 corrupt `$` typos + `knoxville-tn-termites` Page-1 clicker & 138.1s GA4 funnel leak), Wednesday's Page-1 conversions (`buying-house-with-termite-history-disclosure-guide` legacy green `<div>` Page-1 hub + `chandler-az-termites` pos 5.32 / 2 GA4 bounces), and Friday's priorities (`stockton-ca-termites` 10 corrupt `$` typos + `cincinnati-oh-termites` pos 4.0 Ohio cannibalization leader) at the front, followed by `baton-rouge-la`, `carmel-in`, `california-tds-spq-disclosure-guide` (103 imp upgrade), `bend-or`, `chico-ca`, `sacramento-ca` (48-line stub), `cary-nc`, `corpus-christi-tx-roofs`, `deer-valley-az`, `palm-bay-fl`, `lakewood-co`, `akron-oh`, `birmingham-al`, and `chicago-il-roofs`.
   - **Refreshed `priorityInternalLinkTargets`** with exact live `/blog/.../` URLs ranking #4–15 in Dec 20 GSC plus all 9 newly live Dec 7–18 state hubs (excluding the two 404 slugs until Monday restores them).
   - **Upgraded `styleAndCtaDirectives`** with action-oriented `/download` prose anchor copy, the `"[city] termite damage lawyer"` pre-close vs. post-close framing bridge, strict zero-skipping top-of-CSV Priority ordering, and semantic `###` FAQ heading enforcement.
3. **Prompt & Sidecar Evolution (`docs/seo/prompt-template.md` & `write-blog-posts/sidecar.json`):**
   - Codified benefit-first `/download` prose anchor phrasing, the `"termite damage lawyer"` post-close vs. pre-close bridge section, semantic `###` FAQ heading rules, strict top-of-CSV zero-skip selection with exact slug matching for 404 recoveries, and our expanded 22-hub upward-linking directory—while strictly preserving valid JSON and exact `agent_permissions`.

---

## Live Snapshot — Dec 06, 2026 (`Last 28d vs. Prior 28d`)

### 1. GA4 28-Day Performance & Conversion Metrics
| Metric | Last 28 Days | Prior 28 Days | Change |
| :--- | :---: | :---: | :---: |
| **Active Users** | **57** | 63 | -9.5% |
| **New Users** | **57** | 62 | -8.1% |
| **Sessions** | **64** (`53` blog = `82.8%`) | 70 | -8.6% |
| **Engaged Sessions** | **26** (`40.6%` eng rate) | 28 (`40.0%`) | **+8.2 pts WoW eng rate** (vs. `32.4%` Nov 29) |
| **Page Views** | **68** | 82 | -17.1% |
| **Event Count** | **245** | 286 | -14.3% |
| **Distinct Blog URLs in Top 40** | **38** | — | Steady Breadth |

#### CTA Conversion Funnel Audit (App CTR North Star)
| Event Name | 28-Day Clicks | Rate / Status |
| :--- | :---: | :--- |
| `play_store_click` | **1** | Active (via `/download/`) |
| `early_access_click` | **1** | Active (via `/download/`) |
| `cta_download_click` | **0** | Tracking Active |
| `blog_cta_click` | **0** | Blog-to-app bridge still `0.0%` across `53` blog sessions |
| **Total App CTA Clicks** | **2** | **`siteAppCtrPct`: 3.12% (up from 2.82% Nov 29) / `blogAppCtrPct`: 0.0%** |

**Key GA4 Funnel Leak & Conversion Findings (15 blog pages with >=3 sessions or >=90s dwell & 0 CTA clicks):**
- **Engagement Quality Recovery (+8.2 pts WoW):** Sitewide GA4 engagement rate rebounded from **32.4%** (Nov 29) to **40.6%** (Dec 6) as our Nov 23–Dec 4 legacy rewrites (`cleveland-oh`, `corpus-christi-tx`, `johns-creek-ga`, `newport-beach-ca`, `berkeley-ca`, `topeka-ks`) replaced broken-currency stubs. Trailing-slash path fragmentation on `/blog/orange-ca-termites` also dropped out of the rolling 28d top 40.
- **`/download/` Organic + Conversion Validation:** `/download/` entered GSC's Top 40 (**10 imp, 1 organic click / 10.0% CTR, pos 6.6**) while holding a **200% App CTR** (`1 play_store_click` + `1 early_access_click`, `90.1s` dwell) in GA4. Getting engaged 3–11 minute blog readers to click `/download` or Google Play inside article prose remains our #1 growth bottleneck.
- **Top Unrefreshed Funnel Leaks Prioritized Today & This Week:**
  1. `/blog/yuma-az-termites/` (`3` sessions, `166.9s` avg dwell, **#1 clicker in GSC: 2 clicks / 9.09% CTR**, still serving Sep 22 attorney-impersonation template — **optimized today!**).
  2. `/blog/washington-dc-termites/` (`3` sessions, `17.5s` avg dwell, **Page-1 GSC: 29 imp, 1 click @ pos 7.41**, still serving a thin 48-line Aug 3 stub — **optimized today!**).
  3. `/blog/billings-mt-termites/` (`1` session, `100%` eng, **`657.1s` / 11.0m dwell**, **27 GSC imp + 1 click**, legacy Sep 14 template — queued for MWF refresh).
  4. `/blog/deer-valley-az-termites/` (`1` session, `100%` eng, **`509.8s` / 8.5m dwell**, legacy Aug 31 template — queued for MWF refresh).
  5. `/blog/ventura-ca-termites/` (`2` sessions, `351.2s` avg dwell, legacy Sep 20 template — queued for MWF refresh).
  6. `/blog/kansas-city-mo-termites/` (`2` sessions, `45.6s` dwell, **Page-1 GSC: 10 imp + 1 click (10% CTR) @ pos 7.1**, thin 48-line Aug 3 stub — queued #2 for Monday refresh!).
  7. `/blog/bloomington-in-termites/` (`1` session, `169.1s` dwell, **47 GSC imp + 1 click @ pos 17.38**, legacy Oct 3 template — queued for MWF refresh).

### 2. Google Search Console Overview (Nov 6 – Dec 3, 2026)
- **Top 40 Ranking Pages Totals:** **1,638 impressions** (**+33.1% WoW** vs. 1,231 on Nov 29; **+83.6%** in 2 weeks), **18 organic clicks** (**+50.0% WoW** vs. 12 on Nov 29; **3x** vs. Nov 22; **6x** vs. Nov 15), **1.10% CTR** (+13.4% WoW relative lift), **19 striking-distance opportunities** (up from 17).
- **Strategy Validation — Refreshes & State Hubs Converting:**
  - `/blog/california-tds-spq-disclosure-guide/` surged **+81.3% WoW** to **58 impressions + 1 click** (pos `11.64`).
  - Recently refreshed `/blog/albuquerque-nm-termites/` (53 imp @ pos `6.43`) and `/blog/mcallen-tx-termites/` (24 imp @ pos `10.92`) both flipped from `0%` CTR to earning live organic clicks this week!
- **All 17 Click-Generating URLs (18 total clicks):** `/blog/yuma-az-termites/` (**2** / `22` imp / `9.09%` CTR / pos `11.91`), `/blog/honolulu-hi-termites/` (`1` / `71` / pos `15.04`), `/blog/california-tds-spq-disclosure-guide/` (`1` / `58` / pos `11.64`), `/blog/albuquerque-nm-termites/` (`1` / `53` / pos `6.43`), `/blog/columbia-md-termites/` (`1` / `48` / pos `22.08`), `/blog/bloomington-in-termites/` (`1` / `47` / pos `17.38`), `/` (`1` / `40` / pos `3.23`), `/blog/newport-beach-ca-termites/` (`1` / `39` / pos `27.85`), `/blog/san-jose-ca-termites/` (`1` / `36` / pos `6.22` — **404!**), `/blog/carlsbad-ca-termites/` (`1` / `30` / pos `25.10`), `/blog/washington-dc-termites/` (`1` / `29` / pos `7.41`), `/blog/billings-mt-termites/` (`1` / `27` / pos `30.89`), `/blog/mcallen-tx-termites/` (`1` / `24` / pos `10.92`), `/blog/cambridge-ma-termites/` (`1` / `13` / pos `13.46`), `/blog/kansas-city-mo-termites/` (`1` / `10` / pos `7.10`), `/blog/topeka-ks-termites/` (`1` / `10` / pos `5.20`), `/download/` (`1` / `10` / pos `6.60`).
- **Critical Diagnostic Audits Uncovered Today:**
  1. **URGENT Live Page-1 404 Detected:** `https://www.disclosurepro.ai/blog/san-jose-ca-termites/` is actively ranking at **Position 6.22 with 36 impressions and 1 organic click (`2.78%` CTR)** right now while missing from `src/content/blog/`! Promoted to **Priority 0 #1** for Monday 9 AM restoration.
  2. **MWF Queue-Selection Bug Diagnosed & Fixed:** `oregon-sellers-property-disclosure-statement-guide` (`Priority 0`, capturing **100+ Oregon impressions** across Salem & Bend) was skipped by both Wednesday and Friday runs because it was sandwiched between completed (`x`) rows at the top of `editorial-queue.csv`. Reorganized the entire CSV so **ALL uncompleted rows sit strictly in ascending numeric `Priority` order at the very top**, with completed (`x`) archive rows cleanly moved to the bottom.
  3. **3 More Active Pages Have Corrupted `,000` Currency Typos:** `hemet-ca-termites` (11 hits, active GA4 session), `riverside-ca-termites` (10 hits + attorney impersonation, 30+ query imp), and `santa-ana-ca-termites` (10 hits, 16 query imp) — all queued in `refreshQueue`.
  4. **Final Pre-Nov-18 Legacy Green `<div>` CTAs:** Upgraded `boston-ma-roofs` today; promoted `albuquerque-nm-termites` (53 imp @ pos `6.43`, 1 click, 2 GA4 sessions) to **#1 in `refreshQueue`** for Monday 9 AM.
  5. **Surging State Clusters & New Query Gaps:** California (`244+` page imp + `240+` query imp across 16 cities + San Jose 404), Texas (`264+` page imp + `111+` Round Rock query imp), Illinois (`134` imp Chicago Roofs), North Carolina (`103+` page imp + `23` Fayetteville query imp), New York (`101+` page imp + `48` NYC/Rochester query imp), Indiana (`101` page imp + 1 click), Oregon (`100+` imp: Salem `85` query imp + Bend `15`), Hawaii (`71` imp + 1 click), Ohio (`63` imp), Massachusetts (`63` imp + 1 click), Virginia (`65+` Roanoke query imp), Pennsylvania (`56` imp), Utah (`56` query imp), New Mexico (`53` imp + 1 click), Maryland (`48` imp + 1 click), Alabama (`47` imp), Arizona (`45` imp + 2 clicks), **Kentucky (NEW surge: `45` query imp Louisville/Lexington + GA4)**, **Louisiana (NEW surge: `36` imp Baton Rouge @ pos `18.83` + Metairie GA4)**, **Washington D.C. (NEW Page-1 surge: `29` imp, 1 click @ pos `7.41` + 3 GA4 sessions)**, Montana (`27` imp + 1 click + 11.0m dwell), Florida (`24` Boca Raton + `70+` Tampa/Deltona/Miami Beach query imp), Nebraska (`14` imp `"roof damage"` @ pos `10.29`).

### 3. Immediate Closed-Loop Optimizations Applied Today (Top 3 Striking-Distance & Funnel-Leak Pages)
1. **`/blog/boston-ma-roofs/` (#1 Unoptimized Page-1 Striking Distance: 50 total imp @ pos 7.02; `"how do i know if my roof is leaking? (city: boston, state: massachusetts)"` 26 imp @ pos 8.04; 0% CTR + Legacy Green `<div>` CTA):**
   - Retitled from *"Boston Roof Inspections & Disclosures..."* to *"How to Tell If a Boston Roof Is Leaking: Caveat Emptor, ISD Permits & Credits"* to match the exact pos 8.04 search query.
   - Added a dedicated early H2 (`How Do You Know If a Boston Roof Is Leaking?`) and matching FAQ answering the exact query, replaced the pre-Nov-18 green `<div>` with the standardized dual-button `.mid-article-cta` at ~35% depth, added two contextual `/download` prose bridges, and linked up to `/blog/massachusetts-caveat-emptor-title-5-lead-disclosure-guide/`, `/blog/roof-certification-remaining-useful-life-negotiation/`, `/blog/termites-in-old-new-england-homes-disclosure-guide/`, `/blog/unpermitted-adu-garage-conversion-disclosure-risks/`, and `/blog/how-to-write-repair-credit-addendum-after-inspection/`.
2. **`/blog/yuma-az-termites/` (#1 GA4 Funnel Leak: 3 sessions, 166.9s dwell, 0 CTA clicks + #1 Click-Generating Page Sitewide in GSC: 2 clicks / 22 imp / 9.09% CTR / pos 11.91):**
   - Retitled from *"The Ultimate Guide..."* to *"Termites in Yuma, AZ: Arizona SPDS Disclosures, PMD WDIIR Reports & Repair Credits"*, stripped first-person attorney/broker impersonation and travel-brochure intro, and opened immediately with `$12,000–$35,000+` Sonoran Desert slab stakes, *Hill v. Jones*, and the 10-day AAR BINSR clock.
   - Added Yuma neighborhood risk table, `$95–$35,000+` itemized contractor cost table, early dual-button `.mid-article-cta`, two contextual `/download` editorial bridges, exact-query FAQs, and 5 trailing-slash internal links (`/blog/termite-inspection-wdo-wdi-report-buyer-guide/`, `/blog/buying-house-with-termite-history-disclosure-guide/`, `/blog/how-to-write-repair-credit-addendum-after-inspection/`, `/blog/seller-disclosure-fraud-nondisclosure-remedies/`, `/blog/chandler-az-termites/`).
3. **`/blog/washington-dc-termites/` (#3 GA4 Funnel Leak: 3 sessions, 17.5s dwell, 0 CTA clicks + Page-1 GSC Clicker: 29 imp, 1 click / 3.45% CTR @ pos 7.41):**
   - Rebuilt the thin 48-line Aug 3 generic stub into an authoritative due-diligence guide retitled *"Termites in Washington, D.C.: D.C. Code Disclosures, WDI Reports & Credits"*.
   - Added D.C. Code §§ 42-1301–42-1311 statutory Seller's Disclosure Statement & 3-day termination rules, GCAAR WDI addendum nuances, historic Capitol Hill/Georgetown/Dupont Circle/Petworth party-wall joist risk table, `$125–$58,000+` itemized contractor cost table, early dual-button `.mid-article-cta`, two contextual `/download` bridges, exact-query FAQs, and 5 trailing-slash internal links (`/blog/termite-inspection-wdo-wdi-report-buyer-guide/`, `/blog/buying-house-with-termite-history-disclosure-guide/`, `/blog/seller-disclosure-fraud-nondisclosure-remedies/`, `/blog/how-to-write-repair-credit-addendum-after-inspection/`, `/blog/columbia-md-termites/`).

### 4. Mon/Wed/Fri Pipeline Reprogramming for This Week
1. **Editorial Queue Re-prioritization & Structural Fix (`docs/seo/editorial-queue.csv`):**
   - **Moved ALL uncompleted rows strictly to the TOP of the CSV** in ascending numeric `Priority` order (with all 27 completed `x` rows archived cleanly at the bottom) so MWF runs never skip a Priority 0 topic again.
   - **Queued 4 Priority 0 topics at rows 1–4** for immediate Mon/Wed publishing:
     - `san-jose-ca-termites` (**URGENT Page-1 404 recovery** — ranking #6.22 with 36 imp & 1 click right now).
     - `oregon-sellers-property-disclosure-statement-guide` (**Captures Oregon's surging 100+ imp** across Salem & Bend; previously skipped twice).
     - `louisiana-residential-property-disclosure-formosan-termite-guide` (**Captures Louisiana's new 36+ imp surge** in Baton Rouge @ pos 18.83 + Metairie GA4).
     - `kentucky-sellers-disclosure-property-condition-krs-324-guide` (**Captures Kentucky's new 45+ query imp surge** in Louisville/Lexington + GA4).
   - **Re-ordered remaining uncompleted priorities (`1–42`)** strictly by live state GSC/GA4 momentum (VA, MD, AZ, NM, AL, SC, TN, GA, MO, NJ, MN, WI, CO, WA, MI first).
2. **Dynamic Sprint Reprogramming (`docs/seo/active-sprint.json`):**
   - Kept **`newArticlesPerRun: 2`** and **`refreshesPerRun: 2`** so Mon/Wed/Fri deliver **6 high-impact legacy refreshes + 6 Priority-0/top-state hubs** this week.
   - **Rebuilt 18-slug `refreshQueue`** putting Monday's top 2 urgent refreshes (`albuquerque-nm-termites` — last legacy green `<div>` CTA on a Page-1 clicker; `kansas-city-mo-termites` — Page-1 clicker & 2-session GA4 thin Aug 3 stub), Wednesday's Page-1 striking-distance targets (`murrieta-ca-termites` pos 9.27, `omaha-ne-roofs` pos 10.29), and Friday's targets (`jackson-ms-termites` pos 9.38, `thousand-oaks-ca-termites` pos 12.23) first, followed by `springfield-ma`, `simi-valley-ca`, `bloomington-in`, `billings-mt`, broken-currency California pages (`hemet-ca`, `riverside-ca`, `santa-ana-ca`), `irvine-ca`, `chandler-az`, `ventura-ca`, `deer-valley-az`, and `chicago-il-roofs` (134 imp!).
   - **Refreshed `priorityInternalLinkTargets`** with exact verified `/blog/.../` URLs currently ranking #4–15 in GSC plus newly published hubs (excluding `san-jose-ca-termites` until Monday restores it).
   - **Upgraded `styleAndCtaDirectives`** with dual in-copy `/download` prose bridges, question-query mirroring in `<title>` + early H2, top-of-CSV uncompleted queue rules, and upward linking to newly live state hubs.
3. **Prompt & Sidecar Evolution (`docs/seo/prompt-template.md` & `write-blog-posts/sidecar.json`):**
   - Codified the top-of-CSV uncompleted-row rule (never skip Priority 0!), question-query title/H2 mirroring, 1–2 contextual in-copy `/download` prose bridges alongside the early dual-button `.mid-article-cta`, and expanded upward state-hub linking while strictly preserving valid JSON and exact `agent_permissions`.

---

## Live Snapshot — Nov 29, 2026 (`Last 28d vs. Prior 28d`)

### 1. GA4 28-Day Performance & Conversion Metrics
| Metric | Last 28 Days | Prior 28 Days | Change |
| :--- | :---: | :---: | :---: |
| **Active Users** | **62** | 38 | **+63.2%** |
| **New Users** | **61** | 38 | **+60.5%** |
| **Sessions** | **71** (`54` blog = `76.1%`) | 43 | **+65.1%** |
| **Engaged Sessions** | **23** (`32.4%`) | 22 (`51.2%`) | **+4.5%** |
| **Page Views** | **68** | 57 | **+19.3%** |
| **Event Count** | **248** | 199 | **+24.6%** |
| **Distinct Blog URLs in Top 40** | **38** | — | Steady Breadth |

#### CTA Conversion Funnel Audit (First Live App CTA Clicks Recorded!)
| Event Name | 28-Day Clicks | Rate / Status |
| :--- | :---: | :--- |
| `play_store_click` | **1** | ✅ First live Google Play click recorded (via `/download/`) |
| `early_access_click` | **1** | ✅ First live Early Access click recorded (via `/download/`) |
| `cta_download_click` | **0** | Tracking Active |
| `blog_cta_click` | **0** | Blog-to-app bridge still 0% across 54 blog sessions |
| **Total App CTA Clicks** | **2** | **`siteAppCtrPct`: 2.82% (up from 0.0%) / `blogAppCtrPct`: 0.0%** |

**Key GA4 Funnel Leak & Conversion Findings (15 blog pages with >=3 sessions or >=90s dwell & 0 CTA clicks):**
- **Conversion Proof on `/download/`:** `/download/` logged `1` session, `100%` engagement, `90.1s` avg dwell, and **2 App CTA clicks (`200%` app CTR: 1 `play_store_click` + 1 `early_access_click`)**. Getting blog readers to `/download` (or direct Google Play buttons placed higher in articles) is the highest-leverage conversion bottleneck.
- **Trailing-Slash Path Fragmentation Alert:** `/blog/orange-ca-termites` (no trailing slash) still logged `5` sessions at `0.0%` engagement (`0.0s` dwell) — enforcing strict trailing slashes on all `/blog/<slug>/` internal links.
- **Urgent Unrefreshed Funnel Leaks (Still Serving Legacy Aug/Sep Templates):**
  1. `/blog/berkeley-ca-termites/` (`3` sessions, `33.3%` eng, `52.5s` dwell, `0` CTA clicks — queued for this week's MWF refresh).
  2. `/blog/johns-creek-ga-termites/` (`1` session, `100%` eng, **`1,461.3s` / 24.4m dwell**, **11 corrupted `,000` dollar typos** — queued #3 for Wednesday refresh!).
  3. `/blog/newport-beach-ca-termites/` (`1` session, `100%` eng, **`797.6s` / 13.3m dwell**, **39 GSC imp + 1 click** — queued #4 for Wednesday refresh!).
  4. `/blog/topeka-ks-termites/` (`1` session, 2 pageviews, **`636.5s` / 10.6m dwell**, **pos 4.89 + 1 click (11.1% CTR)** — queued #6 for Friday refresh!).
  5. `/blog/corpus-christi-tx-termites/` (`1` session, `187.9s` dwell, **pos 9.14 + 1 click (14.29% CTR)**, **10 corrupted `,000` dollar typos** — queued #2 for Monday refresh!).
  6. `/blog/cleveland-oh-termites/` (`2` sessions, **`0%` eng / `0s` dwell**, **pos 5.71 + 1 click (14.29% CTR)**, **10 corrupted `,000` dollar typos** causing immediate bounces — queued #1 for Monday refresh!).

### 2. Google Search Console Overview (Oct 30 – Nov 26, 2026)
- **Top 40 Ranking Pages Totals:** **1,231 impressions** (**+38.0% WoW** vs. 892 on Nov 22), **12 organic clicks** (**+100.0% WoW** vs. 6 on Nov 22; **4x** vs. Nov 15), **0.97% CTR** (+44.8% relative lift), **17 striking-distance opportunities** (up from 10).
- **Zero Ranking 404s:** Restoring `dallas-tx-termites` on Monday Nov 23 eliminated all active 404 URLs in GSC/GA4.
- **State Disclosure Hub Proof of Concept:** Newly published `/blog/california-tds-spq-disclosure-guide/` climbed to **Position 8.25** with **32 impressions and 1 organic click (`3.12%` CTR)** — validating our state hub strategy!
- **All 12 Click-Generating URLs:** `/` (`1` / `32` imp / pos `3.41`), `/blog/honolulu-hi-termites/` (`1` / `54` / pos `15.89`), `/blog/newport-beach-ca-termites/` (`1` / `39` / pos `27.85`), `/blog/columbia-md-termites/` (`1` / `38` / pos `24.89`), `/blog/california-tds-spq-disclosure-guide/` (`1` / `32` / pos `8.25`), `/blog/carlsbad-ca-termites/` (`1` / `30` / pos `25.10`), `/blog/bloomington-in-termites/` (`1` / `24` / pos `18.42`), `/blog/yuma-az-termites/` (`1` / `14` / pos `7.07`), `/blog/cambridge-ma-termites/` (`1` / `13` / pos `13.46`), `/blog/topeka-ks-termites/` (`1` / `9` / pos `4.89`), `/blog/cleveland-oh-termites/` (`1` / `7` / pos `5.71`), `/blog/corpus-christi-tx-termites/` (`1` / `7` / pos `9.14`).
- **Critical Diagnostic Audits Uncovered Today:**
  1. **4 Active Traffic/Click Pages Still Have Corrupted `,000` Currency Typos:** `cleveland-oh-termites` (10 hits, pos 5.71 click bouncing at 0% eng!), `corpus-christi-tx-termites` (10 hits, pos 9.14 click), `johns-creek-ga-termites` (11 hits, 24.4m dwell), and `riverside-ca-termites` (10 hits, 30+ query imp). All promoted to the top of `refreshQueue`.
  2. **2 Pre-Nov-18 Refreshes Missing Dual-Button `.mid-article-cta`:** `boston-ma-roofs` (38 imp @ pos 6.84, 0% CTR) and `albuquerque-nm-termites` (36 imp @ pos 6.58, 0% CTR) still use legacy green inline `<div>` banners; added to `refreshQueue`.
  3. **Active Keyword Cannibalization Clusters:**
     - `"termite inspection"`: **19 city pages competing** (`allentown-pa` 18 imp @ pos 12.67, `rochester-ny` 18, `beaumont-tx` 16 @ pos 19.5, `amarillo-tx` 9, `thousand-oaks-ca` 7, `roanoke-va` 7, etc.) — newly published `/blog/termite-inspection-wdo-wdi-report-buyer-guide/` now receiving upward links from refreshed city guides.
     - `"termites in old new england homes"`: **21 impressions split across 4 pages** (`springfield-ma` 10 @ pos 13.3, `norwalk-ct` 4, `cranston-ri` 4, `cambridge-ma` 3 @ pos 4.67) — promoted to **Priority 0** hub!
     - `"termites in utah"` / `"utah termites"`: **67 impressions split across 3 pages** (`salt-lake-city` 35, `sandy` 25, `sandy-hills` 7) — newly published `utah-termites-real-estate-disclosure-guide` (Nov 25) now indexing.
- **Surging State Clusters by Impressions (Top 40 Pages + Query Gaps):** Texas (`205+` page imp + `79+` Round Rock queries), California (`150+` page imp + `100+` query imp across Lake Forest, Riverside, Redwood City, Orange, Lancaster, Tracy), Illinois (`122` imp: Chicago Roofs), New York (`90` imp: Buffalo 69 @ pos 10.75, Corona 11, Brooklyn Roofs 10 @ pos 9.0), North Carolina (`83` imp: Asheville 65, Cary 18 + Fayetteville 16), Oregon (`77+` imp: Salem 63 query imp + Bend 14 @ pos 11.5), Indiana (`60` imp: Carmel 36, Bloomington 24 + 1 click), Virginia (`57+` Roanoke query imp), Hawaii (`54` imp: Honolulu + 1 click), Massachusetts (`51` imp: Boston Roofs 38 @ pos 6.84, Cambridge 13 + 1 click), Ohio (`50` imp: Cincinnati 32, Akron 11, Cleveland 7 + 1 click), Pennsylvania (`48` imp: Allentown), South Carolina (`46+` imp: Columbia 31, Mt Pleasant 15), Maryland (`38` imp + 1 click), New Mexico (`36` imp @ pos 6.58), Alabama (`32` imp: Birmingham), Arizona (`31` imp + 1 click: Chandler 17, Yuma 14).

### 3. Immediate Closed-Loop Optimizations Applied Today (Top 3 Unoptimized Striking-Distance Pages)
1. **`/blog/allentown-pa-termites/` (#1 Unoptimized Striking Distance: 48 total imp @ pos 18.62; `"termite inspection"` 18 imp @ pos 12.67 + `"termites in pennsylvania"` 18 imp @ pos 19.83; 0% CTR):**
   - Retitled from *"The Ultimate Guide..."* to *"Termites in Pennsylvania & Allentown: PAR Form SPD, NPMA-33 Inspections & Credits"*, removed first-person attorney impersonation, added Lehigh Valley neighborhood risk table, `$95–$61,200+` contractor cost table, dual-button `.mid-article-cta`, in-copy `/download` editorial bridge, exact-query FAQs, and upward hub links to `/blog/pennsylvania-sellers-property-disclosure-statement-guide/`, `/blog/termite-inspection-wdo-wdi-report-buyer-guide/`, `/blog/buying-house-with-termite-history-disclosure-guide/`, and `/blog/how-to-write-repair-credit-addendum-after-inspection/`.
2. **`/blog/beaumont-tx-termites/` (#1 Highest-Impression Page Sitewide: 167 total imp; `"termite inspection"` 16 imp @ pos 19.5 + `"termites beaumont tx"` 11 imp @ pos 14.82 + 80+ Beaumont termite control/treatment imp; 0% CTR):**
   - Retitled to *"Termites in Beaumont, TX: Formosan Risks, TDA WDI Inspections & TREC Disclosure Guide"*, removed first-person attorney impersonation, added Beaumont neighborhood risk table, `$95–$63,800+` Formosan structural cost table, dual-button `.mid-article-cta`, in-copy `/download` bridge, exact-query FAQs, and upward hub links to `/blog/texas-trec-sellers-disclosure-guide/`, `/blog/termite-inspection-wdo-wdi-report-buyer-guide/`, `/blog/buying-house-with-termite-history-disclosure-guide/`, and `/blog/how-to-write-repair-credit-addendum-after-inspection/`.
3. **`/blog/round-rock-tx-termites/` (#1 Single Query Sitewide: `"termite inspection round rock tx"` 65 imp + Page-1 High-Intent Striking Distance: `"round rock termite damage lawyer"` 10 imp @ pos 5.70; 0% CTR):**
   - Retitled to *"Termite Inspection Round Rock, TX: TREC Disclosures, WDI Reports & Undisclosed Damage Rights"*, added dedicated section contrasting post-close Texas DTPA / Property Code § 5.008 legal remedies vs. pre-close AI disclosure scanning, Round Rock neighborhood risk table, `$95–$53,800+` cost table, dual-button `.mid-article-cta`, `/download` bridge, exact-query FAQs, and upward hub links to `/blog/texas-trec-sellers-disclosure-guide/`, `/blog/termite-inspection-wdo-wdi-report-buyer-guide/`, `/blog/seller-disclosure-fraud-nondisclosure-remedies/`, and `/blog/how-to-write-repair-credit-addendum-after-inspection/`.

### 4. Mon/Wed/Fri Pipeline Reprogramming for This Week
1. **Editorial Queue Re-prioritization (`docs/seo/editorial-queue.csv`):**
   - **Inserted 3 Priority 0 topics at the VERY TOP of the CSV** so Mon/Wed publish them immediately:
     - `termites-in-old-new-england-homes-disclosure-guide` (**Consolidates 21+ cannibalizing GSC impressions across 4 New England pages**).
     - `hawaii-hrs-508d-sellers-property-disclosure-termite-guide` (**Captures Hawaii's surging 54 imp + 1 click + 241.2s dwell** with zero state hub).
     - `oregon-sellers-property-disclosure-statement-guide` (**Captures Oregon's surging 77+ imp across Salem & Bend** with zero state hub).
   - **Re-ordered uncompleted rows (Priorities 16–28)** directly by live GSC/GA4 state velocity: Indiana (16: 60 imp + 1 click), Ohio (17: 50 imp + 1 click), Virginia (18: 57+ imp), Maryland (19: 38 imp + 1 click + 10.9m dwell), Arizona (20: 31 imp + 1 click), plus added newly validated state hubs for New Mexico (21: 36 imp @ pos 6.58), South Carolina (22: 46+ imp), and Alabama (26: 32 imp) alongside Georgia (23), Tennessee (24), New Jersey (25), Roof Certification (27), and Miami Termites (28).
2. **Dynamic Sprint Reprogramming (`docs/seo/active-sprint.json`):**
   - Kept **`newArticlesPerRun: 2`** and **`refreshesPerRun: 2`** so Mon/Wed/Fri execute **6 high-impact legacy refreshes + 6 new state/regional hubs** this week.
   - **Rebuilt 16-slug `refreshQueue`** putting the 3 urgent broken-currency active-traffic pages (`cleveland-oh-termites`, `corpus-christi-tx-termites`, `johns-creek-ga-termites`) + top high-dwell/click funnel leaks (`newport-beach-ca-termites`, `berkeley-ca-termites`, `topeka-ks-termites`) as Mon/Wed/Fri's immediate 6 refreshes, followed by `yuma-az-termites`, pre-Nov-18 missing-dual-CTA Page-1 pages (`boston-ma-roofs`, `albuquerque-nm-termites`), and newly emerging Page-1 striking-distance targets (`jackson-ms`, `simi-valley-ca`, `murrieta-ca`, `springfield-ma`, `riverside-ca`, `ventura-ca`, `bloomington-in`).
   - **Updated `priorityInternalLinkTargets`** with exact verified `/blog/.../` URLs currently ranking #4–15 in GSC plus core anti-cannibalization hubs.
   - **Upgraded `styleAndCtaDirectives`** with the GA4 `/download/` conversion proof (earlier 35–45% `.mid-article-cta` placement + in-copy `/download` bridge), trailing-slash canonical link enforcement, state-hub replication formula, and pre-Nov-18 legacy green `<div>` upgrade requirement.
3. **Prompt & Sidecar Evolution (`docs/seo/prompt-template.md` & `write-blog-posts/sidecar.json`):**
   - Codified earlier dual-button `.mid-article-cta` placement (~35–45% depth), strict trailing-slash `/blog/<slug>/` linking, zero corrupted `,\d{3}` currency checks, pre-Nov-18 green `<div>` CTA upgrades, and strict lowest-numeric-Priority sorting in both `prompt-template.md` and `sidecar.json` while preserving valid JSON and exact `agent_permissions`.

---

## Live Snapshot — Nov 22, 2026 (`Last 28d vs. Prior 28d`)

### 1. GA4 28-Day Performance & Conversion Metrics
| Metric | Last 28 Days | Prior 28 Days | Change |
| :--- | :---: | :---: | :---: |
| **Active Users** | **55** | 33 | **+66.7%** |
| **New Users** | **54** | 33 | **+63.6%** |
| **Sessions** | **64** (`50` blog = `78.1%`) | 38 | **+68.4%** |
| **Engaged Sessions** | **23** (`35.9%`) | 17 (`44.7%`) | **+35.3%** |
| **Page Views** | **61** | 51 | **+19.6%** |
| **Event Count** | **222** | 174 | **+27.6%** |
| **Distinct Blog URLs in Top 40** | **38** | — | Steady Breadth |

#### CTA Conversion Funnel Audit (App CTR North Star)
| Event Name | 28-Day Clicks | Rate / Status |
| :--- | :---: | :--- |
| `play_store_click` | **0** | Hardened beacon deployed Nov 18 (4d live) |
| `cta_download_click` | **0** | Tracking Active |
| `early_access_click` | **0** | Tracking Active |
| `blog_cta_click` | **0** | Dual-button `.mid-article-cta` rollout in progress |
| **Total App CTA Clicks** | **0** | **`siteAppCtrPct`: 0.0% / `blogAppCtrPct`: 0.0%** |

**Key GA4 Funnel Leak Findings (15 blog pages with >=3 sessions or >=90s dwell & 0 CTA clicks):**
- **Proof that legacy rewrites fix bounce rate:** After our Nov 9 rewrite of `/blog/el-paso-tx-termites/`, its engagement rate jumped from **14.3%** to **100.0%** (`207.3s` avg dwell)!
- **Top Remaining Funnel Leaks Still Serving Legacy Aug/Sep Templates:**
  1. `/blog/orange-ca-termites` (`5` sessions, `0%` eng, `0` CTA clicks — upgraded Nov 15 with dual-button CTA; monitoring post-Nov 18 window).
  2. `/blog/cambridge-ma-termites/` (`3` sessions, `0%` eng, `3.2s` dwell, `0` CTA clicks — still on legacy template; queued #2 for Monday 9 AM refresh!).
  3. `/blog/ventura-ca-termites/` (`2` sessions, `351.2s` dwell, `0` CTA clicks — queued for refresh).
  4. **Ultra-High-Dwell Legacy Readers (`100%` engaged, `0` CTA clicks):** `/blog/johns-creek-ga-termites/` (`1,461s` / 24.4m), `/blog/rio-rancho-nm-termites/` (`1,325s` / 22.1m), `/blog/columbia-md-termites/` (`966.9s` / 16.1m, 2 pageviews + 24 GSC imp), `/blog/cape-coral-fl-termites/` (`433.2s`), `/blog/overland-park-ks-termites/` (`267.4s`), `/blog/honolulu-hi-termites/` (`241.2s` + 37 GSC imp + 1 click), `/blog/bloomington-in-termites/` (`169.1s` + 23 GSC imp + 1 click), `/blog/termites-new-york-city-ny/` (`115.4s` + pos 6.15 GSC query).

### 2. Google Search Console Overview (Oct 23 – Nov 19, 2026)
- **Top 40 Ranking Pages Totals:** **892 impressions**, **6 organic clicks** (**+100% WoW** vs. 3 clicks on Nov 15), **0.67% CTR**, **10 striking-distance opportunities** (pos 4–20, >=10 imp, <4% CTR).
- **Click-Generating URLs:** `/` (`1` click / `19` imp / `5.26%` CTR / pos `3.16`), `/blog/cambridge-ma-termites/` (`1` / `13` / `7.69%` / pos `13.46`), `/blog/yuma-az-termites/` (`1` / `13` / `7.69%` / pos `6.54`), `/blog/bloomington-in-termites/` (`1` / `23` / `4.35%` / pos `18.74`), `/blog/carlsbad-ca-termites/` (`1` / `30` / `3.33%` / pos `25.10`), `/blog/honolulu-hi-termites/` (`1` / `37` / `2.70%` / pos `15.76`).
- **Critical Diagnostic Audits Uncovered Today:**
  1. **Active Page-1 404 Found:** `https://www.disclosurepro.ai/blog/dallas-tx-termites/` is ranking at **Position 8.0 (7 impressions)** right now while missing from `src/content/blog/`! Promoted to **Priority 0** for Monday 9 AM restoration.
  2. **Legacy Currency Corruption Found (`,000` / `,700` / `,200`):** Aug 20 legacy posts (`tulsa-ok-termites`, `tampa-fl-termites`, `honolulu-hi-termites`) suffered stripped `$XX` dollar figures plus first-person attorney impersonation—killing reader trust and CTR. Fixed Tulsa today; queued Honolulu & Tampa for Mon/Wed refresh.
  3. **Major Keyword Cannibalization Alerts:**
     - `"termite inspection"`: **15 city pages competing** (pos 5.0–17.0, 47+ imp) + 115+ local WDO/inspection queries (`round rock` 38 imp, `roanoke` 22 imp, `salem` 22 imp, `deltona` 14 imp, `lake forest` 13 imp).
     - `"termites in utah"`: **46 impressions split across 3 pages** (`salt-lake-city` 22, `sandy` 22, `sandy-hills` 2) with zero Utah state hub.
     - `"termites in old new england homes"`: **17 impressions split across 4 pages** (`cambridge-ma` pos 4.67, `cranston-ri`, `springfield-ma`, `norwalk-ct`).
- **Surging State Clusters by Impressions:** Texas (`190+` imp: Beaumont 111, Round Rock 38, McAllen 15, Dallas 7, Amarillo 7, Corpus Christi 7, Bryan 6), Illinois (`97+` imp: Chicago Roofs), California (`100+` imp: Carlsbad 30, CA TDS/SPQ 21 @ pos 10.33, Buena Park 17, Oceanside 16 @ pos 4.38, Riverside 38+ query imp, Orange 23+ query imp), North Carolina (`71+` imp: Asheville 57, Cary 14, Fayetteville 9), New York (`62+` imp: Buffalo 31 @ pos 9.77, NYC 13 @ pos 6.15, Brooklyn Roofs 9, Rochester 9), Florida (`60+` imp: Deltona 38, Boca Raton 12, Miami Beach 12, Tampa 10), Indiana (`49` imp: Carmel 26, Bloomington 23 + 1 click), Virginia (`47` imp: Roanoke), Utah (`46` imp), Ohio (`39` imp: Cincinnati 20, Dayton 19), New Jersey (`19` imp striking distance in Edison).

### 3. Immediate Closed-Loop Optimizations Applied Today (Top 3 Unoptimized Striking-Distance / Funnel-Leak Pages)
1. **`/blog/oceanside-ca-termites/` (#1 Unoptimized Striking Distance: `"how to identify termite damage in your home (city: oceanside, state: california)"`, 16 imp @ pos 4.38, 0% CTR):**
   - Retitled from generic *"The Ultimate Guide..."* to *"How to Identify Termite Damage in Oceanside, CA Homes: Section 1 WDO & Disclosure Guide"*.
   - Added dedicated H2 + FAQ matching the exact pos 4.38 query, North County neighborhood risk table, `$125–$42,500+` itemized cost table, editorial `/download` bridge, dual-button `.mid-article-cta`, and upward links to `/blog/california-tds-spq-disclosure-guide/`, `/blog/section-1-vs-section-2-termite-report-california/`, and `/blog/how-to-write-repair-credit-addendum-after-inspection/`.
2. **`/blog/termites-new-york-city-ny/` (Pos 6.15 Striking Distance: `"how do i know if my house has termite damage? (city: new city, state: new york)"`, 13 imp, 0% CTR + 115.4s Engaged GA4 Funnel Leak):**
   - Replaced outdated 89-line Aug 3 post citing the obsolete *"48-question PCDS"* with an accurate **March 2024 N.Y. Real Property Law §§ 460–467 (56-question PCDS / $500 opt-out repealed)** guide covering NYC 5 boroughs + Rockland County/New City.
   - Retitled to *"How to Tell If Your NYC or NY House Has Termite Damage: Mandatory PCDS & WDI Guide"*, added `$150–$55,000+` cost table, dual-button `.mid-article-cta`, editorial `/download` bridge, exact-query FAQs, and internal links to `/blog/buffalo-ny-termites/`, `/blog/buying-house-with-termite-history-disclosure-guide/`, and `/blog/how-to-write-repair-credit-addendum-after-inspection/`.
3. **`/blog/tulsa-ok-termites/` (Striking Distance: `"oklahoma termites"`, 16 imp @ pos 11.62, 0% CTR + Corrupted `,000`/`,700` Currency & Attorney Impersonation):**
   - Retitled to *"Oklahoma Termites & Tulsa Disclosure Guide: OREC Rules, ODAFF-1 Reports & Repair Credits"*, eliminated all broken `,000`/`,700` dollar figures and first-person attorney impersonation.
   - Added Oklahoma 60 O.S. §§ 831–839 Disclosure vs. Disclaimer breakdown, OREC 10-day TRR framing, `$100–$38,000+` Tulsa cost table, dual-button `.mid-article-cta`, editorial `/download` bridge, exact-query FAQs, and 3 internal links.

### 4. Mon/Wed/Fri Pipeline Reprogramming for This Week
1. **Editorial Queue Re-prioritization (`docs/seo/editorial-queue.csv`):**
   - **Placed 3 Priority 0 topics at the VERY TOP of the CSV** so Monday/Wednesday execute them immediately:
     - `dallas-tx-termites` (**URGENT Page-1 404 recovery** — ranking #8.0 in GSC right now).
     - `termite-inspection-wdo-wdi-report-buyer-guide` (**Consolidates 15-page `"termite inspection"` cannibalization** + 115+ local WDO/inspection queries).
     - `utah-termites-real-estate-disclosure-guide` (**Consolidates 46 surging GSC impressions** for `"termites in utah"`).
   - **Re-ordered uncompleted rows (Priorities 14–26)** to directly follow surging GSC/GA4 state clusters: Massachusetts (14), New York (15), New Jersey (16), Indiana (17), Virginia (18), Ohio (19), Maryland (20), Tennessee (21), Georgia (22), Arizona (23), Seller Nondisclosure Remedies (24), Roof Age Unknown/Certification (25), and Miami Termites (26) — and stripped legacy `"The Ultimate Guide..."` titles across all remaining metro entries.
2. **Dynamic Sprint Reprogramming (`docs/seo/active-sprint.json`):**
   - **Doubled `refreshesPerRun` from `1` to `2`** (keeping `newArticlesPerRun: 2`) so Mon/Wed/Fri execute **6 legacy page refreshes + 6 new guides** this week to convert high-impression/high-dwell pages to our dual-button App CTR UX faster.
   - **Rebuilt 10-slug `refreshQueue`** prioritizing broken-dollar & top funnel-leak/striking-distance pages: `honolulu-hi-termites`, `cambridge-ma-termites`, `tampa-fl-termites`, `edison-nj-termites`, `miami-beach-fl-termites`, `columbia-md-termites`, `ventura-ca-termites`, `yuma-az-termites`, `lancaster-ca-termites`, `dayton-oh-termites`.
   - **Updated `priorityInternalLinkTargets`** with exact live URLs currently ranking #4–15 in GSC.
   - **Upgraded `styleAndCtaDirectives`** with the Ban on `"The Ultimate Guide..."` titles, the Refresh Integrity Audit (zero broken `,000` dollars, verified 2024–2026 statutes, dual-button `.mid-article-cta`), and upward hub-linking anti-cannibalization rules.
3. **Prompt & Sidecar Evolution (`docs/seo/prompt-template.md` & `write-blog-posts/sidecar.json`):**
   - Codified the High-CTR Title Formula, Refresh Integrity Audit, and Anti-Cannibalization Hub Routing into both `prompt-template.md` and `sidecar.json` while preserving exact schedule and `agent_permissions`.

---

## Conversion Funnel Upgrade — Nov 18, 2026 (`App CTR North Star`)

- **North Star Mandate:** Every weekly feedback loop and MWF run must optimize for **App Click-Through Rate (`siteAppCtrPct` & `blogAppCtrPct`)**—driving clicks to Google Play (`play_store_click`) and iOS/Web access (`blog_cta_click`, `cta_download_click`, `early_access_click`)—not vanity impressions alone.
- **Sitewide Blog-to-App UX Deployed (`src/layouts/BlogPost.astro`, `src/components/CallToAction.astro`, `src/components/BaseHead.astro`):**
  1. **Above-the-fold Quick Scan Strip** right below every article `<h1>` offering 1-click Google Play + iOS/Web access for skimmers.
  2. **Scroll-aware Sticky Bottom App Bar** (`IntersectionObserver`, auto-hides when bottom CTA enters viewport) capturing 3–20 min engaged readers.
  3. **Dual-button `.mid-article-cta` component** + automatic CSS button styling on all 800+ legacy mid-article `/download` links + `transport_type: 'beacon'` on outbound app store clicks.
- **Closed-Loop Analytics & Pipeline Updates (`scripts/fetch_seo_metrics.py`, `docs/seo/prompt-template.md`, `docs/seo/active-sprint.json`):**
  - Added `appConversionSummary` and `topConvertingPages` to `fetch_seo_metrics.py` and expanded `funnelLeaks` to flag any `/blog/` page with `>=3 sessions` or `>=90s avg dwell` and `0` app clicks.
  - Enforced active-escrow framing, in-copy `/download` editorial bridges, and dual-button mid-article CTAs on all upcoming MWF articles and refreshes (`buffalo-ny-termites`, `cambridge-ma-termites`, `ventura-ca-termites`).

---

## Live Snapshot — Nov 15, 2026 (`Last 28d vs. Prior 28d`)

### 1. GA4 28-Day Performance & Conversion Metrics
| Metric | Last 28 Days | Prior 28 Days | Change |
| :--- | :---: | :---: | :---: |
| **Active Users** | **64** | 14 | **+357.1%** |
| **New Users** | **62** | 14 | **+342.9%** |
| **Sessions** | **71** | 15 | **+373.3%** |
| **Engaged Sessions** | **26** (`36.6%`) | 10 (`66.7%`) | **+160.0%** |
| **Page Views** | **81** | 17 | **+376.5%** |
| **Event Count** | **278** | 66 | **+321.2%** |
| **Blog URLs Receiving Traffic** | **40** | 12 | **+233.3%** |

#### CTA Conversion Funnel Audit
| Event Name | 28-Day Clicks | Status |
| :--- | :---: | :--- |
| `play_store_click` | **0** | Tracking Active |
| `cta_download_click` | **0** | Tracking Active |
| `early_access_click` | **0** | Tracking Active |
| `blog_cta_click` | **0** | Tracking Active |
| **Total CTA Conversions** | **0** (`0.0%`) | ⚠️ Urgent Funnel Leaks Identified |

**Identified Funnel Leaks (>=5 sessions & 0 CTA clicks):**
1. `/blog/el-paso-tx-termites/` (7 sessions, 7 active users, 14.3% engagement rate, 0 CTA clicks)
2. `/blog/orange-ca-termites` (5 sessions, 5 active users, 0.0% engagement rate, 0 CTA clicks)

### 2. Google Search Console Overview (Oct 16 – Nov 12, 2026)
- **Pages Receiving Impressions:** **40 pages**
- **Recorded Organic Clicks:** **3 clicks** (`/blog/honolulu-hi-termites/` CTR 14.3%, `/blog/cambridge-ma-termites/` CTR 11.1%, `/blog/carlsbad-ca-termites/` CTR 7.1%)
- **Top Geographic & Defect Clusters by Impressions:**
  - **Texas Termites & Defect Law:** Beaumont (49 imp), Round Rock (18 imp across inspections & termite damage lawyer queries), McAllen (10 imp), Bryan (6 imp), El Paso (4 imp).
  - **Illinois / Chicago Roofing:** Chicago Roofs (27 imp; 22+ imp across "anatomy of a roof in illinois", "common roofing mistakes in illinois", and "chicago roofing problems").
  - **North Carolina Termites:** Asheville (26 imp, pos 34.8), Cary (7 imp), Fayetteville (7 imp).
  - **California Coastal & Desert:** Orange (16 imp across high-intent queries), El Cajon (15 imp), Carlsbad (14 imp, 1 click), Irvine (12 imp), Riverside (17 imp).
  - **Massachusetts Caveat Emptor:** Boston Roofs (14 imp, pos 5.64, "how do i know if my roof is leaking?"), Cambridge Termites (9 imp, 1 click, 3 GA4 sessions).
  - **Florida WDO & Johnson v. Davis:** Tampa ("tampa termite damage lawyer" 7 imp, pos 9.71), Deltona (9 imp), Fort Lauderdale (5 imp), Gainesville (5 imp).
  - **Pennsylvania PAR Disclosures:** Allentown (14 imp, "termites in pennsylvania" 12 imp).

### 3. Immediate Closed-Loop Optimizations Applied Today
1. **`/blog/murfreesboro-tn-termites/` (Striking Distance: "termite letter murfreesboro" 13 imp @ pos 18.8, "termites murfreesboro" 7 imp @ pos 12.4):**
   - Retitled to *"Termite Letter Murfreesboro, TN: Rutherford County WDI Rules, Costs & Credits"*.
   - Replaced first-person attorney impersonation with objective research team voice, leading with $15,000–$50,000 financial stakes and TCA § 66-5-201 rules.
   - Added specific FAQ addressing *"What is a termite letter in Murfreesboro, TN and who pays for it?"* and local pricing benchmarks ($75–$150).
   - Added contextual internal links to `/blog/how-to-write-repair-credit-addendum-after-inspection/`, `/blog/5-disclosure-red-flags/`, and `/blog/ai-home-inspection-report-analyzer-guide/`.
2. **`/blog/mcallen-tx-termites/` (Striking Distance: "termites in mcallen" 10 imp @ pos 11.6):**
   - Retitled to *"Termites in McAllen, TX: Formosan Risks, Texas Disclosures & Repair Credit Guide"*.
   - Upgraded opening hook with $18,000–$56,500 Formosan structural stakes, Texas Property Code § 5.008, and TDA SPCS WDI reports.
   - Added targeted FAQ coverage answering *"Are termites common in McAllen, TX?"* and local repair cost benchmarks.
   - Added internal links to `/blog/texas-trec-sellers-disclosure-guide/` and `/blog/how-to-write-repair-credit-addendum-after-inspection/`.
3. **`/blog/orange-ca-termites/` (Funnel Leak: 5 sessions, 0 CTA clicks; High-Intent Queries: pos 2.86 & pos 6.8):**
   - Retitled to *"Orange, CA Termite Inspections & Disclosures: Section 1 WDO Guide & Repair Credits"*.
   - Added direct FAQ sections answering exact ranking search queries: *"Can termites damage my house structure in one year in Orange, CA?"* (pos 2.86) and *"Why do I have termites in my house in Orange, CA?"* (pos 6.8).
   - Upgraded mid-article callout headline specifically targeting Orange County TDS/SPQ and Section 1 pest reports.

### 4. Mon/Wed/Fri Pipeline Reprogramming for This Week
1. **Editorial Queue Re-prioritization (`docs/seo/editorial-queue.csv`):**
   - **Inserted 2 high-impression query gap guides at Priority 0:**
     - `illinois-roof-inspection-disclosure-guide` (capturing 22+ impressions across Illinois/Chicago roof anatomy & defect queries).
     - `buying-house-with-termite-history-disclosure-guide` (capturing surging "termite damage lawyer" / undisclosed termite damage searches across TX, FL, AL).
   - **Promoted surging state disclosure guides** for high-impression states: Florida (`florida-johnson-v-davis-sellers-disclosure-guide`), Illinois (`illinois-residential-real-property-disclosure-guide`), North Carolina (`north-carolina-rpoads-mineral-oil-gas-disclosure-guide`), Pennsylvania (`pennsylvania-sellers-property-disclosure-statement-guide`), and Massachusetts (`massachusetts-caveat-emptor-title-5-lead-disclosure-guide`).
2. **Dynamic Sprint Tuning (`docs/seo/active-sprint.json`):**
   - Set `newArticlesPerRun: 2` and `refreshesPerRun: 1` so MWF runs balance high-velocity content production with existing page refresh optimization.
   - Queued 3 striking-distance slugs in `refreshQueue`: `boston-ma-roofs` (pos 5.64, 14 imp), `albuquerque-nm-termites` (pos 4.82, 11 imp), and `buffalo-ny-termites` (pos 8.44, 9 imp).
   - Populated `priorityInternalLinkTargets` with exact URLs ranking #4–15 in GSC.
   - Updated `styleAndCtaDirectives` with winning title, hook, cost table, and tailored CTA patterns.
3. **Prompt Evolution (`docs/seo/prompt-template.md`):**
   - Codified exact query matching in FAQ sections, dollar-stakes opening hooks, and tailored mid-article callout headings.

---

## Live Snapshot — Nov 09, 2026 (`Last 28d vs. Prior 28d`)

### 1. GA4 Site-Wide Growth
| Metric | Last 28 Days | Prior 28 Days | Change |
| :--- | :---: | :---: | :---: |
| **Active Users** | **64** | 3 | **+2,033%** |
| **New Users** | **63** | 3 | **+2,000%** |
| **Sessions** | **71** | 3 | **+2,267%** |
| **Engaged Sessions** | **29** (`40.8%`) | 2 (`66.7%`) | **+1,350%** |
| **Page Views** | **83** | 3 | **+2,667%** |
| **Blog URLs Receiving Organic Visits** | **38** | 0 | **New** |

### 2. Key Findings & Immediate Closed-Loop Optimizations Applied
1. **Top Organic Landing Page (`/blog/el-paso-tx-termites/` — 8 sessions, `12.5%` engagement rate):**
   - Previously served one of the Aug 3 generic Mad-Libs clones, explaining its `87.5%` immediate bounce rate.
   - **Action taken:** Replaced with a hyper-localized Chihuahuan Desert / Fort Bliss VA WDI / Texas TREC OP-H guide with custom hero imagery and internal links to the Texas Seller's Disclosure & Repair Credit playbooks. Also restored localized guides for `/blog/las-vegas-nv-termites/` (533s engaged session) and `/blog/memphis-tn-termites/` (137s engaged session) so zero live ranking URLs 404.
2. **Second Funnel Leak (`/blog/orange-ca-termites/` — 5 sessions, `0%` engagement rate):**
   - **Action taken:** Upgraded `<title>`, `<meta description>`, and opening hook (`Orange, CA` + Old Towne + Section 1 WDO internal link), removing slow generic intro filler.
3. **Strong Dwell Time on Localized Guides:**
   - Readers on non-cloned guides are showing **2 to 9+ minutes of engaged dwell time** (`/blog/cary-nc-termites/` `594s`, `/blog/cape-coral-fl-termites/` `433s`, `/blog/norfolk-va-termites/` `317s`, `/blog/overland-park-ks-termites/` `267s`, `/blog/irvine-ca-termites/` `253s`). Newly deployed GA4 CTA events (`play_store_click`, `cta_download_click`, `early_access_click`, `blog_cta_click`) will track conversions on these pages going forward.
