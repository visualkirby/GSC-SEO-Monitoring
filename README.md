# GSC SEO Monitoring

**Google Search Console | Technical SEO | Case Study**

[![🌐 View Live Site](https://img.shields.io/badge/🌐_View_Live_Site-03a6a5)](https://benchlineanalytics.com)

A real Google Search Console indexing audit for benchlineanalytics.com. Rather than treat "not indexed" as a single problem, every excluded URL was individually classified by its actual cause, separating correct WordPress behavior from genuine indexing gaps -- then only the real gaps got fixed.

---

# Project Overview

"5 indexed, 8 not indexed" tells you nothing on its own. This case study shows the actual diagnostic process: pulling every excluded URL from Search Console, checking each one's specific exclusion reason, and sorting them into three buckets -- expected/correct (robots.txt blocks, redirects, deprioritized thin content), genuinely broken (dead links), and genuinely missed (real pages Google never crawled). Only the last two categories needed action.

[![📋 Full Indexing Audit](https://img.shields.io/badge/📋_Full_Indexing_Audit-05467c)](Indexing_Audit.md)

---

# What's Inside

1️⃣ **Sitemap verification:** Confirmed the live sitemap (`page-sitemap.xml`, 8 pages) was already submitted and successfully read, closing out a stale assumption that a different sitemap file still needed submitting.

2️⃣ **Full exclusion classification:** Every one of the 8 non-indexed URLs checked individually in GSC and sorted by real cause: robots.txt blocks, benign redirects, deprioritized thin content, dead links, and genuinely never-crawled pages.

3️⃣ **Priority crawl requests:** Used the URL Inspection tool to manually request indexing for the 3 real product pages Google had discovered via the sitemap but never actually crawled. All 3 confirmed "Indexing requested."

4️⃣ **Dead link cleanup:** Traced 2 real 404s back to footer navigation links pointing at removed pages; removed the dead links and replaced them with a real, live page.

---

# Key Metrics

| Category | Count | Action Taken |
|---|---|---|
| Indexed | 5 | None needed |
| Blocked by robots.txt (expected) | -- | None needed |
| Benign redirect | 1 | None needed |
| Deprioritized thin content (expected) | 1 | None needed |
| **Never crawled (real gap)** | **3** | **Priority crawl requested** |
| **Dead links (real gap)** | **2** | **Removed, replaced with live page** |

![Page Indexing](screenshots/gsc-indexing-2026-08-10.png)

---

# Weekly Tracking

Ongoing snapshots captured weekly, separate from the audit case study above. Shows real ups and downs over time, not just the fixed-point before/after.

**Goal, tied to the FreelanceFlow relaunch:** 0 real 404s and 90%+ pages indexed by Pre-Launch (currently 2 real 404s, 52% indexed). See `FreelanceFlow-App/docs/metrics-goals.md` for the full framework.

| Date | Indexed | Not Indexed | Total Clicks (3mo) | Impressions (3mo) | Avg. Position | Screenshots |
|---|---|---|---|---|---|---|
| 2026-08-10 | 7 | 11 | 2 | 86 | 17.2 | [Overview](screenshots/gsc-overview-2026-08-10.png) · [Performance](screenshots/gsc-performance-2026-08-10.png) · [Indexing](screenshots/gsc-indexing-2026-08-10.png) |
| 2026-08-24 | 12 | 11 | 4 (Overview widget, ~6-week window) / 141 impr. (Site Kit 28-day widget) | -- | Not captured this pull (Performance page itself wasn't screenshotted) | Indexed count up 7->12, real improvement. Not-indexed breakdown pulled for the first time: 2 real 404s, 4 pages with redirect, 1 noindex, 1 robots-blocked, 2 "discovered, not yet indexed," 1 "crawled, not indexed" -- the 2 404s are the only clear action item, rest are mostly intentional/expected for a small site. Click/impression figures come from two different widgets with different date windows this pull (flagged, not reconciled) -- next pull should screenshot the Performance page directly for a clean apples-to-apples number. | [Overview](screenshots/gsc-overview-2026-08-24.png) · [Indexing](screenshots/gsc-indexing-2026-08-24.png) |
| 2026-10-11 | 13 | 16 | 5 | 424 | 27.7 | First pull in 7 weeks, Performance page captured directly this time (3-month window). Indexed up 12 -> 13, but not-indexed grew 11 -> 16. **Regression: 404s went from 2 to 4, and the 404 fix validation shows Failed.** Page with redirect: 6 (was 4). Both 404s and redirects are the action items. | [Overview](screenshots/gsc-overview-2026-10-11.png) · [Performance](screenshots/gsc-performance-2026-10-11.png) · [Indexing](screenshots/gsc-indexing-2026-10-11.png) |
| 2026-10-19 | 11 | 19 | 5 | 466 | 26.5 | **Regression: indexed down 13 -> 11, not indexed up 16 -> 19, 404s up 4 -> 6.** New 404s include both lead-magnet pages and both /products/ pages. Page with redirect: 7 (was 6). The Pages report itself says "Last update: 10/11/26", so Google hasn't refreshed indexing since the last pull; the 10/11 row was read before that update landed. Impressions up 424 -> 466, position 27.7 -> 26.5, clicks flat at 5. | [Overview](screenshots/gsc-overview-2026-10-19.png) · [Performance](screenshots/gsc-performance-2026-10-19.png) · [Indexing](screenshots/gsc-indexing-2026-10-19.png) |
| 2026-10-26 | 10 | 19 | 5 | 523 | 24.7 | Pages report updated 10/22 (the first refresh since 10/11). **Indexed down 11 -> 10.** Not indexed flat at 19: page with redirect 8 (was 7), 404s 6 (flat, fix still not started), noindex 1, discovered-not-indexed 2, crawled-not-indexed 2. Impressions up 466 -> 523 and average position 26.5 -> 24.7; clicks flat at 5. | [Overview](screenshots/gsc-overview-2026-10-26.png) · [Performance](screenshots/gsc-performance-2026-10-26.png) · [Indexing](screenshots/gsc-indexing-2026-10-26.png) |
| 2026-12-25 | 9 | 30 | 0 | 694 | 13 | First pull in 8 weeks; Pages report updated 12/20. **Regression: indexed down 10 -> 9, not indexed up 19 -> 30, 404s up 6 -> 11.** The 404s include three lead-magnet pages (`/get-the-checklist/`, `/get-the-worth-it-sheet/`, `/get-the-scorecard/`) and the FreelanceFlow and Career Engine product pages; the fix still hasn't started. Noindex went 1 -> 6, all cart, checkout and account pages, which is normal for WooCommerce. Page with redirect flat at 8. **Clicks 5 -> 0: the earlier 5 aged out of the 3-month window and there have been none since 9/24.** Impressions up 523 -> 694 and average position 24.7 -> 13, mostly from the query "benchline" (391). No security issues or manual actions. | [Overview](screenshots/gsc-overview-2026-12-25.png) · [Performance](screenshots/gsc-performance-2026-12-25.png) · [Indexing](screenshots/gsc-indexing-2026-12-25.png) |

---

# BigQuery Trends Discovery (added 2026-08-24)

A companion research stream, separate from the GSC audit above: the `seo-geo-research-agent` runs saved BigQuery queries against Google's own public Trends dataset (`bigquery-public-data.google_trends`), looking for real breakout search terms relevant to whichever product is currently in Pre-Launch or Launch. Real, working access confirmed live under the existing `upwork-acquisition-system` GCP project, which already carries billing/quota from prior Upwork pipeline work.

![BigQuery Trends demo query, confirming real live access](screenshots/bigquery-trends-demo-2026-08-24.png)

Schema confirmed directly (not assumed) before writing any discovery query: `term, week, score, rank, percent_gain, refresh_date, dma_name, dma_id` across all 4 tables in the dataset (`top_terms`, `top_rising_terms`, `international_top_terms`, `international_top_rising_terms`).

![Confirmed schema for top_rising_terms](screenshots/bigquery-trends-schema-2026-08-24.png)

Two starter discovery queries built and saved in the project's Queries list:

| Query | Filters | First run (2026-08-24) |
|---|---|---|
| `FreelanceFlow_Discovery_RisingTerms` | upwork, freelance, gig work, job scorer, proposal generator (90-day window) | 0 rows |
| `CareerEngine_Discovery_RisingTerms` | resume, job search, job application, career engine, ai job (90-day window) | 0 rows |

**0 rows is a real, expected finding, not a failed query** — niche B2B terms rarely break into Google's national top-25 rising sample, which skews toward sports, entertainment, and broad consumer topics. The value of these saved queries is catching the rare time a relevant term does break out, not producing a steady stream of hits. See `FreelanceFlow-App/docs/growth-log.md` for the ongoing log of future runs.

---

# Tools Used

- Google Search Console (URL Inspection, Coverage report, Sitemaps)
- Yoast SEO (sitemap generation)
- WordPress (footer navigation)
- Google BigQuery (`bigquery-public-data.google_trends` public dataset)

---

# Author

**Sawandi Kirby**

Data Analytics & Business Intelligence
Benchline Analytics - Data intelligence for organizations that mean business.

- GitHub: https://github.com/visualkirby
- LinkedIn: https://linkedin.com/in/sawandi-kirby
- Kaggle: https://kaggle.com/sawandikirby
