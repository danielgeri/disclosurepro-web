# DisclosurePro High-Intent SEO & App Conversion Editorial Guidelines

> **North Star Goal:** Every article exists not just to rank on Google, but to **drive qualified click-throughs to the DisclosurePro AI app** (`play_store_click`, `blog_cta_click`, `cta_download_click`, `early_access_click`) from homebuyers, buyer's agents, and investors actively reviewing real estate disclosure & inspection PDFs. Live GA4 data confirms `/download/` converts at high efficiency once readers arrive—our #1 lever is converting blog readers into `/download` and Google Play clicks.

Use these instructions when generating or refreshing articles from [`docs/seo/editorial-queue.csv`](./editorial-queue.csv) and [`docs/seo/active-sprint.json`](./active-sprint.json).

On each scheduled run:
1. **Refresh Existing Pages (`refreshesPerRun` / `refreshQueue`):** If `refreshesPerRun > 0` and `refreshQueue` in `active-sprint.json` is non-empty, take up to `refreshesPerRun` slugs from `refreshQueue`, upgrade those existing `.md` files in `src/content/blog/` (replacing generic *"The Ultimate Guide..."* titles, fixing any corrupted `,\d{3}` currency typos such as `,000` or `,600`, fixing outdated 2023/2024 statutes, removing first-person attorney/broker impersonation, replacing any legacy inline green `<div>` CTA—even on pre-Nov-18 refreshed posts—with the standardized dual-button `.mid-article-cta` placed at ~35–45% depth, adding an in-copy `/download` editorial bridge, sharpening `description`, `updatedDate`, opening hook, cost table, conversational FAQs, and trailing-slash internal links), and remove the completed slugs from `refreshQueue` in `active-sprint.json`.
2. **Write New Guides (`newArticlesPerRun`):** Scan ALL rows in `editorial-queue.csv` where `Completed` is empty, sort strictly by ascending numeric `Priority` (double-checking the numeric `Priority` column across the entire CSV so `Priority 0` data-driven topics added by Sunday's feedback loop always execute first, followed by the lowest remaining numeric priority!), write each article at `src/content/blog/<Slug>.md`, and mark `Completed` as `x` in `editorial-queue.csv`.
3. If no uncompleted rows and no `refreshQueue` items remain, **STOP and do nothing**—never clear the queue or regenerate duplicates.
4. Verify the build with `npm --prefix /Users/danielgeri/Documents/disclosure-app/web run build`, commit, and push to `main`.

---

## Authoring, SEO & App-CTR Conversion Rules

1. **Authoritative Research Team Voice (No Impersonation):**
   - Write from the perspective of the **DisclosurePro Real Estate Research Team**—an objective, deeply researched real estate due-diligence authority.
   - **NEVER** claim first-person licensure (e.g., do NOT write *"As an experienced real estate attorney and managing broker in..."*).

2. **High-CTR Title Formula, Format & Single `<h1>` Rule:**
   - **Ban generic `"The Ultimate Guide to Spotting..."` titles:** Live GSC data shows that legacy template titles produced **0% CTR** across 25+ striking-distance pages (positions 4–18). Front-load the exact Search Console query + City/State + statutory form or repair-credit hook (e.g., `"Termites in [State] & [City]: [Form], [WDI] Inspections & Credits"` or `"Termite Inspection [City, ST]: [Form], WDI Reports & Undisclosed Damage Rights"`).
   - Return pure Markdown starting with Astro YAML frontmatter:
     ```yaml
     ---
     title: "<Exact or refined high-intent title incorporating target query>"
     description: "<Unique, compelling 140–160 character meta description naturally incorporating the Target Keyword>"
     pubDate: "<Current Date, e.g., Nov 30 2026>"
     heroImage: "../../assets/red_flags_hero.jpg"
     ---
     ```
   - For refreshed articles, always update `updatedDate: "<Current Date, e.g., Nov 30 2026>"`, verify **zero corrupted currency typos** (grep mentally/explicitly for orphaned `,\d{3}` strings like `,000` or `,600` left behind by legacy shell-expansion bugs), verify **current 2024–2026 statutes** (e.g., New York's March 2024 repeal of the $500 PCDS credit / 56-question form; New Jersey's 2024 mandatory PCDS & Flood Risk law), and replace any legacy green inline-styled `<div style="background: linear-gradient...">` banner with the standardized dual-button `<aside class="mid-article-cta">`.
   - **Do NOT start the Markdown body with `# Title`**—`BlogPost.astro` already renders `title` as the page's single `<h1>`. Use sequential `##` (H2) and `###` (H3) headings only.
   - Never leave template placeholders like `{city}`, `{state}`, or `[CITY]`.

3. **Immediate Financial Stakes & Active-Escrow Framing (Zero Travel-Guide Fluff):**
   - Open the first paragraph immediately with concrete dollar stakes (`$X,XXX–$XX,XXX`), the ticking inspection/contingency clock, and the exact state statutory form or inspection standard.
   - Even on defect-focused topics (roofs, termites, sewer scopes, foundation cracks), frame the stakes around **reviewing disclosure & inspection PDFs before waiving contingencies** so readers connect their problem directly to using the DisclosurePro AI app.
   - Never begin with travel-brochure introductions about local scenery, culture, or dining.

4. **Genuine Technical, Legal & Financial Depth (1,300–1,800 Words):**
   - Cover every statutory form name, code section, inspection standard, and negotiation nuance listed in the row's `Focus & Statutory / Technical Details` column.
   - Include an **itemized contractor cost breakdown table (`$5,000–$60,000+`)** detailing inspection, remediation, and structural repair ranges—articles with cost tables achieved 4 to 24+ minutes of engaged reading time in GA4, and verify all case-study sub-items add up accurately.
   - Explain *why* sellers or inspectors phrase defects vaguely inside 100+ page disclosure packets and how contradictions hide across separate PDFs.

5. **Early Dual-Button Mid-Article Callout (~35–45% Depth, No Duplicate Bottom CTA):**
   - Place one `.mid-article-cta` card **earlier in the article (~35–45% depth, right after establishing the local defect + statutory disclosure rules)** so 50–180 second readers see the 1-click Google Play and `/download` buttons before bouncing. Tailor the `<h3>` to the **exact state form or defect**:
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

6. **In-Copy Editorial Product Bridge (Beat Banner Blindness):**
   - Readers often skim past standalone banners unless the prose itself demonstrates *how* the app solves their exact pain point.
   - Inside the **Cross-PDF Contradictions / Manual Review** or **Cost Breakdown / Negotiation** section, weave **one natural contextual Markdown link to `/download`** explaining the workflow win—for example:
     > *"Instead of manually cross-referencing 120+ pages of seller disclosures against buried inspector disclaimers before your contingency deadline, upload your packet to the [DisclosurePro AI app](/download) to flag contradictions, jump to exact PDF page citations, and calculate local repair credits in seconds."*

7. **Conversational Query-Matching FAQ Section:**
   - Include a **3–4 question FAQ section** (`## Frequently Asked Questions About...`) answering exact conversational queries discovered in Search Console (e.g., *"How much does a termite inspection cost in [City] and what does it cover?"*, *"When should I consult a termite damage lawyer for concealed seller defects?"*, *"Can termites damage my house structure in one year?"*).

8. **Internal Linking, Trailing-Slash Canonicals & Anti-Cannibalization Hub Routing (Mandatory — 2 to 4 Guide Links Per Article):**
   - Naturally weave **2 to 4 contextual Markdown links** inside the body pointing to relevant existing guides on the site (in addition to the `/download` app link), prioritizing `priorityInternalLinkTargets` from `active-sprint.json`.
   - **Always use trailing slashes on internal `/blog/<slug>/` URLs** (e.g., `/blog/california-tds-spq-disclosure-guide/`) to prevent GA4 path fragmentation and unnecessary redirects.
   - When writing or refreshing city-level pages, link UP to the relevant state disclosure hub (e.g., `/blog/california-tds-spq-disclosure-guide/`, `/blog/texas-trec-sellers-disclosure-guide/`, `/blog/pennsylvania-sellers-property-disclosure-statement-guide/`, `/blog/florida-johnson-v-davis-sellers-disclosure-guide/`) and national defect hubs (`/blog/termite-inspection-wdo-wdi-report-buyer-guide/`, `/blog/buying-house-with-termite-history-disclosure-guide/`, `/blog/seller-disclosure-fraud-nondisclosure-remedies/`, `/blog/how-to-write-repair-credit-addendum-after-inspection/`) to consolidate multi-city keyword cannibalization.
