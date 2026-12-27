# DisclosurePro High-Intent SEO & App Conversion Editorial Guidelines

> **North Star Goal:** Every article exists not just to rank on Google, but to **drive qualified click-throughs to the DisclosurePro AI app** (`play_store_click`, `blog_cta_click`, `cta_download_click`, `early_access_click`) from homebuyers, buyer's agents, and investors actively reviewing real estate disclosure & inspection PDFs. Live GA4 and GSC data (Dec 27: **101 active users +62.9%, 103 sessions [66 blog], 20 organic clicks, NEW all-time high 1.52% CTR, 0 active 404s**) confirm strong organic momentum—while trailing-28d app CTA clicks dropped to `0` across 66 blog sessions. Turning engaged 2–11 minute blog readers into `/download` and Google Play clicks is our #1 conversion imperative.

Use these instructions when generating or refreshing articles from [`docs/seo/editorial-queue.csv`](./editorial-queue.csv) and [`docs/seo/active-sprint.json`](./active-sprint.json).

On each scheduled run:
1. **Refresh Existing Pages (`refreshesPerRun` / `refreshQueue`):** If `refreshesPerRun > 0` and `refreshQueue` in `active-sprint.json` is non-empty, take up to `refreshesPerRun` slugs from the front of `refreshQueue`, upgrade those existing `.md` files in `src/content/blog/` (replacing generic *"The Ultimate Guide..."* titles, rebuilding thin 48-line Aug 3 stubs and short early drafts like `california-tds-spq-disclosure-guide`, fixing any corrupted `,\d{3}` currency typos such as `,000` or `,600`, verifying current 2024–2026 statutes, removing first-person attorney/broker impersonation, upgrading any pre-Nov-18 inline green `<div>` CTA to the standardized dual-button `.mid-article-cta` placed at ~35–40% depth, adding 2 action-oriented in-copy `/download` prose bridges, converting bold-text FAQs to semantic `###` H3 headings, adding neighborhood/specialist/cost tables with verified math, and sharpening `description`, `updatedDate`, opening hook, exact-query FAQs, and trailing-slash internal links), and remove the completed slugs from `refreshQueue` in `active-sprint.json`.
2. **Write New Guides (`newArticlesPerRun`):** `editorial-queue.csv` is strictly organized with **ALL uncompleted rows at the very top in ascending numeric `Priority` order** (`Priority 0` first, followed by `1, 2, 3...`), and completed (`x`) archive rows at the bottom. Select **strictly the FIRST `newArticlesPerRun` uncompleted rows from the top of the CSV** (lowest numeric `Priority` first—NEVER skip a `Priority 0` or lower-numbered row!), write each article at `src/content/blog/<Slug>.md` using the **EXACT `Slug`** from the CSV, and mark `Completed` as `x` in `editorial-queue.csv`.
3. If no uncompleted rows and no `refreshQueue` items remain, **STOP and do nothing**—never clear the queue or regenerate duplicates.
4. Verify the build with `npm --prefix /Users/danielgeri/Documents/disclosure-app/web run build`, commit, and push to `main`.

---

## Authoring, SEO & App-CTR Conversion Rules

1. **Authoritative Research Team Voice (No Impersonation):**
   - Write from the perspective of the **DisclosurePro Real Estate Research Team**—an objective, deeply researched real estate due-diligence authority.
   - **NEVER** claim first-person licensure (e.g., do NOT write *"As an experienced real estate attorney and managing broker in..."*).
   - Whenever discussing post-close fraud remedies, litigation, or `"termite damage lawyer"` queries, include a clear, concise educational non-legal-advice disclaimer.

2. **High-CTR Title Formula, Query Mirroring & Single `<h1>` Rule:**
   - **Ban generic `"The Ultimate Guide to Spotting..."` titles:** Live GSC data proves query-aligned hubs and refreshes lifted sitewide CTR to a **new all-time high of 1.52%** (`2.27x` vs. Nov 22) and pushed rebuilt pages like `washington-dc-termites` to `8.33%` CTR. Front-load the exact Search Console query + City, ST (always include the state abbreviation for shared city names like `Fayetteville, AR`!) + statutory form or repair-credit hook (e.g., `"Termite Damage in [City, ST]: Who Inspects It, [Form] & Credits"`).
   - **Conversational, Tips & Legal-Query Mirroring:** When Search Console surfaces conversational or AI-search queries (e.g., `"who in [city, st] can tell whether damage to my house came from termites?"`, `"roofing tips east bay"`, `"[city] termite damage lawyer"`), mirror that exact natural phrasing in `<title>`, an early `##` H2 section, and the semantic `###` FAQ section.
   - **3-Specialist Comparison Table for `"Who Can Tell..."` Queries:** On any guide answering who can diagnose termite/structural damage, include a clean 3-row table comparing: (1) **State-Licensed WDI/WDO Pest Inspector** (confirms pest species & issues NPMA-33/state clearance), (2) **General Home Inspector** (expressly disclaims WDO!), and (3) **Licensed Structural Engineer (PE/SE)** (evaluates load-bearing safety & stamps repair permits).
   - Return pure Markdown starting with Astro YAML frontmatter:
     ```yaml
     ---
     title: "<Exact or refined high-intent title incorporating target query>"
     description: "<Unique, compelling 140–160 character meta description naturally incorporating the Target Keyword>"
     pubDate: "<Current Date, e.g., Dec 28 2026>"
     heroImage: "../../assets/red_flags_hero.jpg"
     ---
     ```
   - For refreshed articles, always update `updatedDate: "<Current Date, e.g., Dec 28 2026>"`, preserve existing city `heroImage` assets, verify **zero corrupted currency typos** (no orphaned `,\d{3}` strings like `,000` or `,600`), verify **current 2024–2026 statutes** (e.g., New York's March 2024 repeal of the $500 PCDS credit / 56-question form; New Jersey's 2024 mandatory PCDS & Flood Risk law), and replace any legacy green inline-styled `<div style="background: linear-gradient...">` banner with the standardized dual-button `<aside class="mid-article-cta">`.
   - **Do NOT start the Markdown body with `# Title`**—`BlogPost.astro` already renders `title` as the page's single `<h1>`. Use sequential `##` (H2) and `###` (H3) headings only.
   - Never leave template placeholders like `{city}`, `{state}`, or `[CITY]`.

3. **Immediate Financial Stakes, Active-Escrow Framing & Post-Close Legal Bridge (Zero Travel-Guide Fluff):**
   - Open the first paragraph immediately with concrete dollar stakes (`$X,XXX–$XX,XXX`), the ticking inspection/contingency clock, and the exact state statutory form or inspection standard.
   - Even on defect-focused or `"termite damage lawyer"` topics, frame the core comparison around **catching buried disclosure contradictions before waiving contingencies** versus enduring **$15,000–$50,000+ post-close litigation**, so both under-contract buyers and post-close researchers see immediate value in the DisclosurePro AI app.
   - Never begin with travel-brochure introductions about local scenery, universities, culture, or dining.

4. **Genuine Technical, Legal & Financial Depth (1,300–1,800 Words):**
   - Cover every statutory form name, code section, inspection standard, and negotiation nuance listed in the row's `Focus & Statutory / Technical Details` column.
   - Include a **local neighborhood / system risk table** AND an **itemized contractor cost breakdown table (`$5,000–$60,000+`)** detailing inspection, remediation, and structural repair ranges—articles with cost tables consistently earn 3 to 11+ minutes of engaged dwell time in GA4. Always verify every case-study table sums accurately.
   - Explain *why* sellers or inspectors phrase defects vaguely inside 100+ page disclosure packets and how contradictions hide across separate PDFs.

5. **Early Dual-Button Mid-Article Callout (~35–40% Depth, No Duplicate Bottom CTA):**
   - Place one `.mid-article-cta` card **earlier in the article (~35–40% depth, right after establishing the local defect + statutory disclosure rules)** so 50–180 second readers see the 1-click Google Play and `/download` buttons before bouncing. Tailor the `<h3>` to the **exact state form or defect**:
     ```html
     <aside class="mid-article-cta" aria-label="Scan your disclosure packet with DisclosurePro AI">
       <h3>Reviewing a [Exact State Form / Defect Inspection] PDF Right Now?</h3>
       <p>Upload your 100+ page seller disclosures, inspection reports, and WDO/HOA packets to <strong>DisclosurePro AI</strong>—spot buried red flags, verify exact PDF page numbers, and generate your repair credit request in 10 seconds (1st property free).</p>
       <div class="mid-article-cta-buttons">
         <a href="https://play.google.com/store/apps/details?id=ai.disclosurepro.app" target="_blank" rel="noopener noreferrer" class="mid-cta-btn-play" data-gtag-event="play_store_click" data-gtag-label="blog_mid_cta_google_play">Get Free App on Google Play 🚀</a>
         <a href="/download" class="mid-cta-btn-web" data-gtag-event="blog_cta_click" data-gtag-label="blog_mid_cta_ios_web">iPhone &amp; Web Upload &rarr;</a>
       </div>
     </aside>
     ```
   - **Do NOT add a bottom CTA section** at the end of the Markdown file—`BlogPost.astro` automatically renders the above-the-fold quick strip, scroll-aware sticky bar, and bottom `<CallToAction />`.

6. **Dual Action-Oriented In-Copy Editorial Product Bridges (Beat Banner Blindness):**
   - Engaged readers routinely skim past visual CTA cards while reading prose for 3–11 minutes.
   - Weave **2 natural contextual Markdown links to `/download`** directly inside the article prose using **action-oriented, benefit-first anchor phrasing** (never passive brand-only links like `[DisclosurePro AI app](/download)`):
     1. Inside the **Cross-PDF Contradictions / Manual Review** section (e.g., *"Instead of manually cross-referencing 180+ pages of seller disclosures against buried inspector disclaimers before your contingency clock runs out, [scan your disclosure and inspection PDFs free with DisclosurePro AI](/download) to flag contradictions and jump to exact PDF page citations in 10 seconds."*).
     2. Inside the **Repair Credit / Negotiation Strategy** section (e.g., *"[run a 10-second AI contradiction check on your inspection reports](/download) to assemble a page-cited closing credit request"*).

7. **Semantic `###` Conversational Query-Matching FAQ Section:**
   - Include a **3–4 question FAQ section** (`## Frequently Asked Questions About...`) where every question uses a **semantic `###` H3 heading** (NEVER bold `**1. Question?**` text!) answering exact conversational queries discovered in Search Console (e.g., *"Who in [City, ST] can tell whether damage to my house came from termites?"*, *"When should I hire a [City, ST] termite damage lawyer?"*, *"How much does a termite inspection (WDI/WDO) cost in [City]?"*, *"What does [State] law require sellers to disclose about past termites?"*).

8. **Internal Linking, Trailing-Slash Canonicals & 25-Hub Anti-Cannibalization Routing (Mandatory — 2 to 5 Guide Links Per Article):**
   - Naturally weave **2 to 5 contextual Markdown links** inside the body pointing to relevant existing guides on the site (in addition to the `/download` app links), prioritizing `priorityInternalLinkTargets` from `active-sprint.json` (verify target slugs exist in `src/content/blog/`).
   - **Always use trailing slashes on internal `/blog/<slug>/` URLs** (e.g., `/blog/california-tds-spq-disclosure-guide/`) to prevent GA4 path fragmentation and unnecessary redirects.
   - When writing or refreshing city-level pages, link UP to the relevant live state/regional disclosure hub:
     - **State & Regional Hubs (25 Live):** `/blog/california-tds-spq-disclosure-guide/`, `/blog/texas-trec-sellers-disclosure-guide/`, `/blog/florida-johnson-v-davis-sellers-disclosure-guide/`, `/blog/illinois-residential-real-property-disclosure-guide/`, `/blog/north-carolina-rpoads-mineral-oil-gas-disclosure-guide/`, `/blog/pennsylvania-sellers-property-disclosure-statement-guide/`, `/blog/massachusetts-caveat-emptor-title-5-lead-disclosure-guide/`, `/blog/new-york-pcds-property-condition-disclosure-guide/`, `/blog/indiana-sellers-residential-real-estate-sales-disclosure-guide/`, `/blog/ohio-residential-property-disclosure-form-guide/`, `/blog/hawaii-hrs-508d-sellers-property-disclosure-termite-guide/`, `/blog/utah-termites-real-estate-disclosure-guide/`, `/blog/termites-in-old-new-england-homes-disclosure-guide/`, `/blog/oregon-sellers-property-disclosure-statement-guide/`, `/blog/louisiana-residential-property-disclosure-formosan-termite-guide/`, `/blog/kentucky-sellers-disclosure-property-condition-krs-324-guide/`, `/blog/virginia-caveat-emptor-residential-property-disclosure-guide/`, `/blog/maryland-residential-property-disclosure-disclaimer-guide/`, `/blog/arizona-spds-seller-property-disclosure-statement-guide/`, `/blog/new-mexico-adverse-material-facts-disclosure-guide/`, `/blog/alabama-caveat-emptor-sellers-disclosure-guide/`, `/blog/south-carolina-residential-property-condition-disclosure-guide/`, `/blog/arkansas-caveat-emptor-sellers-property-disclosure-guide/`, `/blog/tennessee-residential-property-condition-disclosure-guide/`, `/blog/colorado-crec-spd19-sellers-disclosure-guide/` (plus upcoming `MT`, `WA`, `CT`, `OK`, `GA`, `IA`, `NV` hubs as they publish!).
     - **National Defect, HOA & Legal Hubs (8 Live):** `/blog/termite-inspection-wdo-wdi-report-buyer-guide/`, `/blog/buying-house-with-termite-history-disclosure-guide/`, `/blog/seller-disclosure-fraud-nondisclosure-remedies/`, `/blog/undisclosed-termite-damage-after-closing-seller-liability/`, `/blog/how-to-write-repair-credit-addendum-after-inspection/`, `/blog/roof-certification-remaining-useful-life-negotiation/`, `/blog/california-sb-326-balcony-inspection-hoa-assessments/`, `/blog/mello-roos-special-tax-districts-california-nhd/` (plus upcoming `who-can-tell-if-house-damage-is-from-termites-inspector-vs-engineer` & `buying-as-is-property-what-sellers-must-still-disclose`).
