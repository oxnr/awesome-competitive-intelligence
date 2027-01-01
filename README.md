# Awesome Competitive Intelligence

> A curated list of tools, frameworks, and resources for competitive intelligence in SaaS and tech.

## Contents

- [Analysis Tools](#analysis-tools)
- [Frameworks](#frameworks)
- [Templates & Guides](#templates--guides)
- [Data Sources](#data-sources)
- [Reports & Research](#reports--research)
- [Books](#books)
- [Communities](#communities)

## Analysis Tools

### AI-Powered
- [ZeroIntel](https://zerointel.xyz) — AI-powered competitive intelligence reports. Get detailed competitor analysis for $49-$249 instead of $5K+ from consultants.
- [Crayon](https://www.crayon.co/) — AI-driven competitive intelligence platform for enterprise teams.
- [Klue](https://klue.com/) — Competitive enablement for sales teams.
- [Kompyte](https://www.kompyte.com/) — Automated competitor tracking and battlecards.
- [AdMapix](https://www.admapix.com/) — AI ad creative intelligence for researching competitor advertising and market signals across mobile games, apps, and ecommerce.
- [FalcoScan](https://falcoscan.com/) — AI market intelligence with product rankings, competitor tracking and sourced information on shutdowns and acquisitions.
- [Adspy](https://www.adspy.sh) — MCP server for researching competitors' public Meta, Google, TikTok and Pinterest ads and organic social posts from Claude, ChatGPT or Codex, with counts and dates (no spend or ROAS).
- [Staila AI Visibility Checker](https://staila.app/ai-visibility-checker?utm_source=github-oxnr&utm_medium=github&utm_campaign=staila) — Asks ChatGPT, Gemini and Claude five buyer questions about your category and shows which competitors they name. Free, needs a work email.

### Traditional Tools

* [Free Competitor Comparison Tool](https://sarvaiyaharsh30-eng.github.io/competitor-intelligence-automation-kit/free-competitor-comparison-tool.html) — Free browser-based tool for turning structured competitor data into comparison tables; entered data is processed locally in the browser.
- [SEMrush](https://www.semrush.com/) — SEO and competitive research suite.
- [Ahrefs](https://ahrefs.com/) — Backlink analysis and competitive SEO research.
- [SimilarWeb](https://www.similarweb.com/) — Website traffic and engagement analytics.
- [SpyFu](https://www.spyfu.com/) — Competitor keyword and PPC research.
- [EarlyLore](https://earlylore.com/) — Research workspace for founders to study real SaaS products, revenue signals, and competitor product-page changes before building.
- [Screpy](https://screpy.com/) — Technical SEO audits, rank tracking, and competitor comparison for website visibility.
- [BuiltWith](https://builtwith.com/) — Technology stack lookup for any website.
- [Vaneform](https://vaneform.com/) — Free website traffic checker for estimated monthly visits, trends, top countries and traffic sources, plus category leaderboards.
- [Google Ads Transparency Scraper](https://apify.com/johnvc/google-ads-transparency-api) — Unofficial Apify scraper that returns the ads a company runs from the Google Ads Transparency Center as JSON (format, regions, first and last shown dates, preview link), for tracking competitor ad messaging; paid per result.

### Open Source
- [Wappalyzer](https://github.com/wappalyzer/wappalyzer) — Technology profiler for websites.
- [theHarvester](https://github.com/laramies/theHarvester) — Email, subdomain, and name harvesting.

## Frameworks

### Porter's Five Forces
Analyze competitive intensity through:
1. Threat of new entrants
2. Bargaining power of suppliers
3. Bargaining power of buyers
4. Threat of substitutes
5. Industry rivalry

### SWOT Analysis
Classic framework: Strengths, Weaknesses, Opportunities, Threats. Best used for positioning against specific competitors.

### Jobs-to-Be-Done (JTBD)
Understand what job customers hire your product (and competitors' products) to do. Reveals competitive dynamics that feature comparisons miss.

### Competitive Positioning Map
Plot competitors on a 2x2 matrix using the two dimensions most important to your buyers. Identifies gaps and opportunities.

## Templates & Guides

Free resources for doing competitive intelligence:

- [Competitive Analysis Template](https://gist.github.com/oxnr/95860d7b0221914d4a5ab00509b13d4b) — Structured framework for analyzing competitors, including product comparison, pricing intel, GTM analysis, and SWOT.
- [How to Monitor SaaS Competitors](https://gist.github.com/oxnr/fbd033df6b72c0f11974e07e71ccbfb6) — Practical playbook covering the 5 signals that matter, with automation setup instructions.
- [CI Tools Comparison 2026](https://gist.github.com/oxnr/aeee88bbd176ef3251fa1c3087ff602e) — Side-by-side comparison of competitive intelligence tools from free to enterprise, with decision framework.

## Data Sources

### Public Financial Data
- [SEC EDGAR](https://www.sec.gov/edgar) — Public company filings (10-K, 10-Q, 8-K).
- [Crunchbase](https://www.crunchbase.com/) — Startup funding data.
- [PitchBook](https://pitchbook.com/) — Private company financials and M&A.
- [Funding Signals](https://fundingsignals.net/) — API for scored SEC Form D funding data to track company capital raises; free tier available.
- [Crunchbase Company API](https://apify.com/johnvc/crunchbase-company-api) — Apify API that returns a company's Crunchbase profile as JSON (funding, investors, employee count, HQ, status), for checking several competitors in one call; paid per company.

### Product & Pricing Intelligence
- [G2](https://www.g2.com/) — Software reviews and comparisons.
- [Capterra](https://www.capterra.com/) — Software comparison platform.
- [TrustRadius](https://www.trustradius.com/) — B2B technology reviews.
- [Datacircle](https://datacircle.dev) — Comparison of listed GTM APIs, with one row per plan and endpoint: what it costs per 1,000, what it charges when it finds nothing, its rate limits, its speed and the fields it returns. Anyone can download the sheet as CSV, JSON or a zip, with no sign-up.

### Market Data
- [UpvotePulse](https://upvotepulse.com/) — Read-only public Reddit data API, managed keyword/subreddit monitors (private Atom 1.0, Slack/Discord/Telegram, HMAC webhooks), and hosted MCP for competitive and brand mention research. Unaffiliated with Reddit, Inc.
- [Statista](https://www.statista.com/) — Market statistics and industry reports.
- [IBISWorld](https://www.ibisworld.com/) — Industry market research reports.
- [Gartner](https://www.gartner.com/) — Technology research and Magic Quadrants.
- [SocialScrape](https://socialscrape.dev) — API and MCP server for tracking competitors on social media: their posts and comments on 29 platforms, and the ads they are running, as JSON; 100 free credits, then paid.

### Job Postings (Competitive Signal)
Track competitor hiring patterns to predict product roadmap and expansion:
- [LinkedIn Jobs](https://www.linkedin.com/jobs/)
- [Glassdoor](https://www.glassdoor.com/)
- [levels.fyi](https://www.levels.fyi/) — Compensation data across tech companies.
- [Google Jobs Scraper](https://apify.com/johnvc/Google-Jobs-Scraper) — Apify API that returns Google Jobs listings as JSON, for tracking which roles a competitor is hiring for and where.
- [Pandapi Hiring Alerts](https://rabiislimane.github.io/pandapi-tools/hiring-alerts/) — Daily list of the new jobs your target companies posted on their own career sites (title, department, location, salary where published), run on Apify.

## Reports & Research

### AI-Generated Reports
- [ZeroIntel Reports](https://zerointel.xyz/order) — Custom AI-powered competitive intelligence reports delivered in 24 hours. Tiers from $49 (Quick Intel) to $249 (War Room).
- [ZeroIntel Sample Report](https://zerointel.xyz/sample-report) — See a sample competitive analysis report.
- [DDScore Sample Report](https://www.ddscore.ai/example-report#er-section-7) — A fictional SaaS due diligence case showing how external research can test differentiation claims and uncover customer alternatives.

### SaaS Comparisons
Popular head-to-head comparisons for B2B buyers:
- [ClickUp vs Monday](https://zerointel.xyz/comparisons/) — Project management tools
- [Jira vs Linear](https://zerointel.xyz/comparisons/) — Developer issue tracking
- [Pipedrive vs HubSpot CRM](https://zerointel.xyz/comparisons/) — Sales CRM platforms
- [AI UGC video cost comparison](https://www.nolyn.ai/case-studies/ai-ugc-video-cost) — Compares December 2026 pricing and per-video costs across nine AI ad tools.
- [View all comparisons →](https://zerointel.xyz/comparisons/)

## Books

- *Competitive Strategy* by Michael Porter — The foundational text on competitive analysis.
- *Blue Ocean Strategy* by W. Chan Kim & Renée Mauborgne — Creating uncontested market space.
- *Competitive Intelligence Advantage* by Seena Sharp — Practical CI for business.
- *The Art of War* by Sun Tzu — Timeless principles of competitive strategy.

## Communities

- [SCIP (Strategic and Competitive Intelligence Professionals)](https://www.scip.org/) — Professional association for CI practitioners.
- [r/competitiveintelligence](https://www.reddit.com/r/competitiveintelligence/) — Reddit community.
- [Competitive Intelligence on LinkedIn](https://www.linkedin.com/groups/70221/) — LinkedIn group.

## Contributing

Pull requests welcome. Please keep entries relevant to competitive intelligence for tech/SaaS companies.

## License

CC0 1.0 Universal
