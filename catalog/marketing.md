# 📣 Marketing

Marketing copy, SEO, app store optimization and social media.

| Name | Type | What it does | Good for | Install | Cost |
|---|---|---|---|---|---|
| [Corey Haines Marketing Skills](https://github.com/coreyhaines31/marketingskills) | Skill | A pack of dozens of marketing skills | marketing, saas, seo, copywriting | `npx skills add coreyhaines31/marketingskills` | Free |
| [Marketing Psychology](https://github.com/coreyhaines31/marketingskills) | Skill | Psychology and biases applied to marketing | marketing, copywriting, pricing | `npx skills add https://github.com/coreyhaines31/marketingskills --skill marketing-psychology` | Free |
| [ASO Skills](https://github.com/appeeky/aso-skills) | Skill | ASO audits, keywords and store metadata | mobile apps, aso, app store | `npx skills add appeeky/aso-skills` | Free* |
| [OPC Skills](https://github.com/ReScienceLab/opc-skills) | Skill | SEO, demand research, domains and logos for solo founders | seo, solo founders, logos, research | `npx skills add ReScienceLab/opc-skills` | Free* |
| [Instagram Agent Skill](https://github.com/Jakeschincariol/instagram-agent-skill) | Skill | Instagram Reels, captions, carousels and profile plans | instagram, reels, social content | `/plugin marketplace add Jakeschincariol/instagram-agent-skill` | Free |
| [Social Media Research Skills](https://github.com/ScrapeCreators/social-media-research-skills) | Skill | Social media research: outliers, comments, ads, trends | social media, competitor research, ads | `npx skills add ScrapeCreators/social-media-research-skills` | Free* |
| [SEO Skills](https://github.com/Illyism/seo-skills) | Skill | SEO and AI-search workflows that change your repo | seo, search console, blog, geo | `npx skills add Illyism/seo-skills` | Free* |
| [Founder Skill](https://github.com/Jakeschincariol/founder-skill) | Skill | Validate a business idea: buyers, pricing, margins, launch | startups, pricing, unit economics, launch | `/plugin marketplace add Jakeschincariol/founder-skill` | Free |
| [Digital Marketing Pro](https://github.com/indranilbanerjee/digital-marketing-pro) | Plugin | 164 marketing skills: strategy, SEO, ads, content | marketing, seo, paid ads, agencies | `claude plugin install digital-marketing-pro --marketplace indranilbanerjee/neels-plugins` | Free* |
| [OpenSEO](https://github.com/every-app/open-seo) | Plugin | SEO research and audits with real data through MCP | seo, keyword research, audits | `/plugin marketplace add every-app/open-seo` | Free* |
| [App Store Screenshots](https://github.com/ParthJadhav/app-store-screenshots) | Skill | Editor and export for App Store and Play screenshots | ios, android, app store, screenshots | `npx skills add ParthJadhav/app-store-screenshots` | Free |

`*` in the Cost column means optional paid parts or restrictions, explained in the entry's notes below.

## Details

The full notes for each entry, in the same order as the table.

<details>
<summary><b>Corey Haines Marketing Skills</b>: dozens of marketing skills</summary>

**Cost:** Free · **Works with:** Claude Code, Codex, Cursor, Windsurf and others

Dozens of professional-grade marketing skills focused on SaaS and digital products. Install only the ones you need.

**Main skills:**

| Area | Skills |
|---|---|
| 🏁 **Start here** | `product-marketing-context`: records audience, positioning and differentiators for the other skills to use |
| ✍️ Copy | `copywriting` · `copy-editing` |
| 📈 Conversion | `page-cro` · `form-cro` · `popup-cro` · `paywall-upgrade-cro` |
| 🔍 SEO | `seo-audit` · `programmatic-seo` · `ai-seo` (showing up in AI answers) |
| 📅 Content | `content-strategy` · `social-content` (LinkedIn, X and Instagram) |
| 🚀 Strategy | `pricing-strategy` · `launch-strategy` · `competitor-alternatives` |
| 📊 Data | `analytics-tracking` · `ab-test-setup` (event plan, GA4, A/B tests) |
| 🤝 Other | `cold-email` · `churn-prevention` · `marketing-ideas` · `marketing-psychology` |

**When to use:** when you need to market your product without a dedicated team, or want the agent to follow good practice instead of giving generic advice.

> [!NOTE]
> The pack grows fast (already more than 60 skills), so check its README for the current list. The README promotes the author's paid courses and services, but the skills themselves are free.

**Install** (the installer asks which skills you want)

```bash
npx skills add coreyhaines31/marketingskills
# or a specific one:
npx skills add coreyhaines31/marketingskills --skill <name>
```

**Repository:** [coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills)

</details>

<details>
<summary><b>Marketing Psychology</b>: psychology and biases for marketing</summary>

**Cost:** Free · **Works with:** Claude Code, Codex, Cursor and others

More than 70 mental models and behavioral science principles applied to marketing. Part of the Corey Haines Marketing Skills pack.

**What it does:** covers thinking models (first principles, jobs to be done, inversion), buyer psychology (social proof, loss aversion, anchoring), persuasion techniques (reciprocity, commitment, authority, scarcity) and pricing psychology (prices ending in .99, discounts as a percentage or an amount). For each case it identifies which models apply, explains the psychology behind them, suggests concrete applications and shows how to use them ethically.

**When to use:** when writing copy, building sales pages, setting prices or working out why customers buy or not. For a page, use it with `page-cro`; for pricing, with `pricing-strategy`; for copy, with `copywriting`.

**Evidence:** in a Tessl evaluation, it raised the agent's success rate by about 1.2x.

**Install** (without `--skill` you can pick other skills from the pack)

```bash
npx skills add https://github.com/coreyhaines31/marketingskills --skill marketing-psychology
```

**Repository:** [coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills)

</details>

<details>
<summary><b>ASO Skills</b>: App Store and Google Play optimization</summary>

**Cost:** Free* (the skills are free; live store data comes from the Appeeky service, whose pricing is not stated in the repository) · **Works with:** Claude Code, Cursor and other agents that support Agent Skills

A set of 40 skills for App Store Optimization and app marketing.

**What it does:** `aso-audit` scores a listing across weighted factors and says how much of the weight it could actually assess. `keyword-research` ranks keywords by volume, difficulty and relevance and groups them. `metadata-optimization` writes title, subtitle and keyword field variants with character counts. Other skills cover competitors, screenshots, localization, reviews, Apple Search Ads and more, and `/aso-router` picks the right one.

**When to use:** when you ask for an ASO audit, keyword ideas, a rewritten store listing, or a plan for a launch or seasonal update.

> [!WARNING]
> Real keyword and ranking data comes from the Appeeky MCP or API, a third-party service that needs its own account. Without it the skills ask you to paste your metadata. The skills are focused on mobile app stores.

**Install**

```bash
npx skills add appeeky/aso-skills
```

**Repository:** [appeeky/aso-skills](https://github.com/appeeky/aso-skills) · MIT

</details>

<details>
<summary><b>OPC Skills</b>: skills for solo founders: SEO, research, logos</summary>

**Cost:** Free* · **Works with:** Claude Code, Cursor, Codex, Windsurf, Factory Droid, OpenCode and others

A pack of skills for one-person companies: search optimization, demand research, domain hunting and brand assets.

**What it does:** `seo-geo` audits a site and gives meta tag, schema and AI-search guidance, `reddit` and `twitter` search those platforms, `requesthunt` collects feature requests from Reddit, X and GitHub, `domain-hunter` compares registrar prices, `logo-creator` and `banner-creator` generate and process images, and `archive` stores session learnings as indexed markdown.

**When to use:** when you are launching a product alone and want the agent to check search visibility, research what users ask for, or produce a logo or banner.

> [!WARNING]
> The Free* cost covers the skills only. `logo-creator` needs Gemini, remove.bg and Recraft API keys, `nanobanana` uses Gemini image generation, and `twitter` goes through twitterapi.io, all of which can be paid. `domain-hunter` needs `twitter` and `reddit`, and `logo-creator` and `banner-creator` need `nanobanana`. The `requesthunt` setup downloads and runs an installer script from the RequestHunt service and needs a login. The skills run Python scripts on your machine, and `archive` adds a session hook. The GEO percentages in `seo-geo` are the skill's own claims and were not verified.

**Install**

```bash
npx skills add ReScienceLab/opc-skills
npx skills add ReScienceLab/opc-skills --skill reddit
```

**Repository:** [ReScienceLab/opc-skills](https://github.com/ReScienceLab/opc-skills) · Apache-2.0

</details>

<details>
<summary><b>Instagram Agent Skill</b>: thirteen skills for running an Instagram account</summary>

**Cost:** Free · **Works with:** Claude Code (other agents can paste a single SKILL.md as a mode, with the scripts lost)

Thirteen skills that write Reels, captions, carousels, stories, DMs and plans for an Instagram account, and leave posting to you.

**What it does:** `/ig-reel` drafts three hooks from 26 formulas, scores them and builds a timed beat sheet. `/ig-caption` lints the caption and shows the first 125 characters the feed displays. `/ig-viral` ranks reels by how far each beat its own account's median. `/ig-profile` scores a profile out of 100, and `/ig-human` strips AI wording and invisible characters from drafts. Nothing is posted for you.

**When to use:** when you plan or write content for Instagram, such as "make a reel about X", "write the caption" or "what's working in my niche". Fill in `templates/voice.md` first, since every skill reads it.

> [!WARNING]
> Five Python scripts (hook scoring, beat timing, caption linting, humanizer, swipe-file builder) run on your machine, on your text only. `/ig-viral` is meant to read pages in your own logged-in browser at human speed and never asks for a password. The repository is new.

**Install**

```bash
/plugin marketplace add Jakeschincariol/instagram-agent-skill
/plugin install instagram-agent
# or copy the skills by hand
git clone https://github.com/Jakeschincariol/instagram-agent-skill.git
cp -r instagram-agent-skill/skills/ig-* ~/.claude/skills/
```

**Repository:** [Jakeschincariol/instagram-agent-skill](https://github.com/Jakeschincariol/instagram-agent-skill) · MIT

</details>

<details>
<summary><b>Social Media Research Skills</b>: outliers, comments, competitors and ads</summary>

**Cost:** Free* (the skills are free, but they call the paid ScrapeCreators API with your key) · **Works with:** Claude Code, Cursor, Codex, GitHub Copilot, Gemini CLI, Windsurf and VS Code

Research workflows for public social data on TikTok, Instagram, YouTube, Reddit, X, LinkedIn and more, each ending in a written report.

**What it does:** finds outlier posts against a creator's own median, mines comments for objections and audience language, analyzes video transcripts, compares competitors, tears down Meta, Google and LinkedIn ads, finds trends and builds influencer prospect lists. Reports cite source URLs.

**When to use:** when you research a niche, a competitor or a product idea from public social posts.

> [!WARNING]
> Requires an account and API key from ScrapeCreators, set as `SCRAPECREATORS_API_KEY`. The dossier does not state its pricing. The skills run curl calls to that service from your machine and only cover public data.

**Install**

```bash
npx skills add ScrapeCreators/social-media-research-skills
export SCRAPECREATORS_API_KEY=sk_...
```

**Repository:** [ScrapeCreators/social-media-research-skills](https://github.com/ScrapeCreators/social-media-research-skills) · MIT

</details>

<details>
<summary><b>SEO Skills</b>: SEO workflows that end in repo changes</summary>

**Cost:** Free* · **Works with:** Claude Code, Cursor, Codex and other tools that read SKILL.md

A pack of 32 SEO and AI-search skills that make changes in your site's repository instead of producing audit reports.

**What it does:** rewrites page titles, refreshes blog posts against the current search results, plans a 30-day push for one money page, fixes internal links and robots rules, builds comparison pages and checks Google Search Console data. `seo-autopilot` keeps its state in an `seo/` folder and runs a daily, weekly and monthly routine.

**When to use:** when you own a site in a code repository and want an agent to handle on-page SEO, content refreshes or AI-search visibility.

> [!WARNING]
> Some skills use optional third-party services. The Search Console skills use a hosted MCP server run by the author's LinkDR product, and others use Ahrefs or DataForSEO, which have their own accounts and costs. Several skills point to the author's other products.

**Install**

```bash
npx skills add Illyism/seo-skills
```

**Repository:** [Illyism/seo-skills](https://github.com/Illyism/seo-skills) · MIT

</details>

<details>
<summary><b>Founder Skill</b>: test a business idea before you launch it</summary>

**Cost:** Free · **Works with:** Claude Code (a single SKILL.md can also be pasted into any chat)

Eleven skills that take a business idea through a board review, competitor map, simulated buyer panel, pricing, unit economics, marketing and a launch plan.

**What it does:** each skill reads what the previous one wrote into a founder folder in your project. The consumer panel runs sub-agents as simulated buyers, small Python tools compute a price range and break-even and year-one numbers, and the planner compiles a verdict from those numbers.

**When to use:** when you are deciding whether a product or business idea is worth building, or need pricing, margins and a launch plan before spending money.

> [!WARNING]
> Runs Python scripts on your machine (Python 3.8 or newer, nothing to pip install). A full buyer panel is 100 sub-agent calls, so try the quick mode first. Simulated buyers tend to be agreeable, so treat the buy rate as an upper bound. Not financial or legal advice. New repository.

**Install**

```bash
/plugin marketplace add Jakeschincariol/founder-skill
/plugin install founder-skill@founder-skill
```

**Repository:** [Jakeschincariol/founder-skill](https://github.com/Jakeschincariol/founder-skill) · MIT

</details>

<details>
<summary><b>Digital Marketing Pro</b>: marketing plugin with 164 skills for SEO, ads and content</summary>

**Cost:** Free* (live ad-platform connectors need your own accounts there) · **Works with:** Claude Code, Codex, Cursor and others

An open-source marketing plugin with 164 skills and 24 specialist agents, built around a saved profile for each brand.

**What it does:** `/digital-marketing-pro:brand-setup` saves a brand's voice, audience, jurisdictions and competitors, and the other skills read it. Commands include `campaign-plan`, `seo-audit`, `content-engine`, `competitor-analysis`, `landing-page-audit` and a pre-publish `check` for claims, brand voice and compliance. `engagement` runs a full 12-part strategy flow for one brand.

**When to use:** for agencies or in-house teams that plan campaigns, audit SEO and landing pages, or draft content for one or several brands.

> [!WARNING]
> Runs Python scripts (3.10 or newer) and a hook on your machine, and stores brand data under `~/.claude-marketing`. Live writes sent by the plugin need a typed yes and a single-use approval, but writes through connected MCP servers only rely on your host's permission prompt. The README badge says MIT while the repository metadata lists AGPL-3.0, so check the license before using it.

**Install**

```bash
claude plugin install digital-marketing-pro --marketplace indranilbanerjee/neels-plugins
```

**Repository:** [indranilbanerjee/digital-marketing-pro](https://github.com/indranilbanerjee/digital-marketing-pro) · AGPL-3.0

</details>

<details>
<summary><b>OpenSEO</b>: SEO research and audits with real data</summary>

**Cost:** Free* (data costs money, see the note) · **Works with:** Claude Code, Codex, Cursor and ChatGPT

An open source alternative to Semrush and Ahrefs, with an MCP server and skills that give your agent SEO data.

**What it does:** skills for keyword research and clustering, competitor analysis, link prospecting, local SEO, site audits and AI visibility. They call MCP tools such as `get_keyword_metrics`, `get_ranked_keywords` and `get_serp_results`, and deliver the result as a report.

**When to use:** when you plan content, check competitors or audit a site and want data instead of generic advice.

> [!WARNING]
> Requires a DataForSEO API key when you self-host (you pay DataForSEO directly), or the hosted OpenSEO service at $10/month. The MCP server connects to the hosted OpenSEO server, and some skills trigger paid SERP calls.

**Install**

```bash
/plugin marketplace add every-app/open-seo
```

**Repository:** [every-app/open-seo](https://github.com/every-app/open-seo) · MIT

</details>

<details>
<summary><b>App Store Screenshots</b>: editor for store screenshots</summary>

**Cost:** Free · **Works with:** Claude Code, Cursor, Windsurf, OpenCode, Codex and other agents supported by the skills CLI

A skill that sets up a Next.js editor for making App Store and Google Play marketing screenshots.

**What it does:** copies a prebuilt editor into your project, asks about your app, screenshots, platforms, locales and style, then lets you edit copy and layout on a connected canvas with real device frames. It saves the deck to `app-store-screenshots.json` and exports PNG bundles at the sizes Apple and Google require.

**When to use:** when you need store screenshots for an iOS, Mac or Android app and want to iterate on them in the browser.

> [!WARNING]
> The skill scaffolds a project, installs dependencies with your package manager and starts a local dev server. It works from your own app screenshots, which you must supply.

**Install**

```bash
npx skills add ParthJadhav/app-store-screenshots
```

**Repository:** [ParthJadhav/app-store-screenshots](https://github.com/ParthJadhav/app-store-screenshots) · MIT

</details>

[← Back to the README](../README.md)
