# 📝 Productivity

Writing, notes, office documents, research, learning and Google Workspace.

| Name | Type | What it does | Good for | Install | Cost |
|---|---|---|---|---|---|
| [Humanizer](https://github.com/blader/humanizer) | Skill | Removes the "AI feel" from text | writing, copy editing, docs | `/plugin marketplace add blader/humanizer` | Free |
| [Obsidian Skills](https://github.com/kepano/obsidian-skills) | Skill | The agent reads and writes in your Obsidian vault | obsidian, notes, markdown | `claude plugin marketplace add obsidianmd/obsidian-skills` | Free |
| [Document skills](https://github.com/anthropics/skills) | Skill | Read and create real PDF, Word, PowerPoint and Excel files | pdf, docx, pptx, xlsx | `/plugin marketplace add anthropics/skills` | Free |
| [teach](https://github.com/mattpocock/skills) | Skill | The agent teaches you a topic over several sessions | learning, tutoring, any topic | `npx skills@latest add mattpocock/skills --skill=teach` | Free |
| [last30days](https://github.com/mvanhorn/last30days-skill) | Skill | What people said about a topic in the last 30 days | research, trends, social media | `/plugin marketplace add mvanhorn/last30days-skill` | Free* |
| [Exa MCP Server](https://github.com/exa-labs/exa-mcp-server) | MCP server | Web search and page fetching for agents | web search, research, current facts | `claude plugin install exa@claude-plugins-official` | Free* |
| [obsidian-wiki](https://github.com/Ar9av/obsidian-wiki) | Skill | A cited, linked Obsidian wiki the agent maintains | obsidian, knowledge base, memory | `/plugin marketplace add Ar9av/obsidian-wiki` | Free |
| [Google Workspace CLI (gws)](https://github.com/googleworkspace/cli) | CLI | Gmail, Drive, Calendar and Sheets from the terminal | gmail, google drive, calendar, sheets | `npm install -g @googleworkspace/cli` | Free |
| [kordoc](https://github.com/chrisryugj/kordoc) | MCP server | Read and write Korean HWP and HWPX documents | korean docs, hwp, pdf, ocr | `npx -y kordoc@latest setup` | Free |
| [career-ops](https://github.com/career-ops-hq/career-ops) | App | Scans job boards, scores listings, tailors your CV | job search, cv, cover letters | `npx @santifer/career-ops init` | Free |
| [Knowledge Work Plugins](https://github.com/anthropics/knowledge-work-plugins) | Plugin | Role-based plugins for engineering, data, design and more | engineering, data, design, sales | `claude plugin marketplace add anthropics/knowledge-work-plugins` | Free* |
| [Academic Research Skills](https://github.com/Imbad0202/academic-research-skills) | Skill | Research, write, peer-review and revise academic papers | research papers, peer review, citations | `/plugin marketplace add Imbad0202/academic-research-skills` | Free* |
| [i-have-adhd](https://github.com/ayghri/i-have-adhd) | Skill | Action-first, numbered agent replies for ADHD readers | any project, output style, adhd | `claude plugin install i-have-adhd@i-have-adhd` | Free |
| [Nature Skills](https://github.com/Yuan1z0825/nature-skills) | Skill | Academic writing, citations and figures for papers | research papers, citations, scientific figures | `npx skills add Yuan1z0825/nature-skills --agent codex --skill nature-figure --yes --copy` | Free* |
| [Guizang PPT Skill](https://github.com/op7418/guizang-ppt-skill) | Skill | HTML slide decks with a presenter mode | slide decks, html, talks | `npx skills add https://github.com/op7418/guizang-ppt-skill --skill guizang-ppt-skill` | Free |
| [Education Agent Skills](https://github.com/GarethManning/education-agent-skills) | Skill | Teaching, curriculum and assessment skills | teaching, curriculum, assessment | `npx skills add GarethManning/education-agent-skills` | Free |
| [AnySearch](https://github.com/anysearch-ai/anysearch-skill) | Skill | Web, vertical and batch search with page extraction | web search, research, fact checking | `curl -L -o anysearch-skill.zip https://github.com/anysearch-ai/anysearch-skill/archive/refs/tags/v4.0.0.zip` | Free* |
| [Oh Story](https://github.com/zenstory-ai/oh-story-claudecode) | Skill | Web novel writing: scan, outline, draft, de-AI, covers | web novels, fiction writing, chinese | `npx skills add zenstory-ai/oh-story-claudecode -y -g` | Free* |
| [Kami](https://github.com/tw93/Kami) | Skill | Typeset PDFs, slides and cards with ready templates | pdf, resumes, slide decks, cjk | `npx skills add tw93/kami -a claude-code codex cursor -g -y` | Free |
| [Excel MCP Server](https://github.com/haris-musa/excel-mcp-server) | MCP server | Create and edit Excel files with charts and PivotTables | excel, xlsx, pivot tables, charts | `claude mcp add excel --scope user -- uvx excel-mcp-server stdio --allow-dir /path/to/workbooks` | Free |
| [Bright Data MCP](https://github.com/brightdata/brightdata-mcp) | MCP server | Web search, scraping and browser tools for agents | web scraping, research, search | `claude mcp add --transport http brightdata "https://mcp.brightdata.com/mcp?token=YOUR_API_TOKEN"` | Free* |
| [Tavily MCP](https://github.com/tavily-ai/tavily-mcp) | MCP server | Web search, extract, map and crawl for the agent | web search, research, crawling | `claude mcp add --transport http tavily https://mcp.tavily.com/mcp` | Free* |
| [MCP Server Chart](https://github.com/antvis/mcp-server-chart) | MCP server | Generate 25+ chart types from your agent | charts, data analysis, visualization | `npx -y @antv/mcp-server-chart` | Free |

`*` in the Cost column means optional paid parts or restrictions, explained in the entry's notes below.

## Details

The full notes for each entry, in the same order as the table.

<details>
<summary><b>Humanizer</b>: removes the "AI feel" from text</summary>

**Cost:** Free · **Works with:** Claude Code, Codex, OpenCode, claude.ai and Claude Desktop (by uploading the repository ZIP as a skill in Settings) and others

Rewrites AI-sounding text so it reads as written by a person, without changing the content or inventing anything.

**What it does:** looks for about 25 typical patterns of AI-generated text, based on Wikipedia's "Signs of AI writing" guide (such as empty punchlines, forced lists of three and "it's not X, it's Y"), flags the strongest ones first and then reviews its own rewrite. **Voice calibration:** paste 2 or 3 paragraphs you wrote and it imitates your style.

**When to use:** for emails, posts, articles, documentation or any AI-drafted text that will go out under your name. Example: `/humanizer` followed by the text, or *"use the humanizer skill to rewrite this email"*.

> [!NOTE]
> It improves style, but it does not guarantee the text will pass AI detectors and it does not replace your own review of the content.

**Install** (Claude Code; needs Claude Code 2.1.142+, and the command becomes `/humanizer:humanizer`)

```
/plugin marketplace add blader/humanizer
/plugin install humanizer@humanizer
```

Alternative:

```bash
npx skills add blader/humanizer --global
```

**Repository:** [blader/humanizer](https://github.com/blader/humanizer) · MIT

</details>

<details>
<summary><b>Obsidian Skills</b>: the agent works in your Obsidian vault</summary>

**Cost:** Free · **Works with:** Claude Code, Codex, OpenCode, Cursor, Gemini CLI, Copilot and others

Teaches the agent to work in your Obsidian vault properly instead of treating everything as plain Markdown.

**Skills included:**

| Skill | What it does |
|---|---|
| `obsidian-markdown` | Writes notes with wikilinks (`[[note]]`), embeds, callouts and properties |
| `obsidian-bases` | Creates and edits Bases (`.base`) with views, filters, formulas and summaries |
| `json-canvas` | Creates and edits Canvas files (`.canvas`), such as mind maps built from your notes |
| `obsidian-cli` | Uses the Obsidian CLI to search and change the vault |
| `defuddle` | Turns web pages into clean Markdown (no ads or menus) before saving, using fewer tokens |

**When to use:** if you use Obsidian as a second brain and want the agent to create, organize and link notes, or save research straight into the vault.

> [!NOTE]
> The Markdown, Bases and Canvas skills work in any agent that reads and writes files in the vault. The CLI skill needs the Obsidian CLI turned on in settings. Defuddle is a separate tool, installed on its own.

**Install** (Claude Code)

```bash
claude plugin marketplace add obsidianmd/obsidian-skills
claude plugin install obsidian@obsidian-skills
```

Alternative:

```bash
npx skills add https://github.com/kepano/obsidian-skills
```

**Repository:** [kepano/obsidian-skills](https://github.com/kepano/obsidian-skills) · MIT

</details>

<details>
<summary><b>Document skills: PDF, Word, PowerPoint and Excel</b>: real office files</summary>

**Cost:** Free · **Works with:** Claude Code, claude.ai (already included in paid plans) and the API

The official skills Anthropic itself uses behind the scenes for Claude to create and edit documents.

**What it does:** teaches the agent to work with real files instead of improvising:

| Skill | Use |
|---|---|
| `pdf` | Extract text, tables and form fields, fill in forms, merge and split PDFs |
| `docx` | Create and edit Word documents, including comments and tracked changes |
| `pptx` | Create and edit presentations, including from a template |
| `xlsx` | Create and edit spreadsheets with formulas and formatting |

**When to use:** whenever the agent needs to read data from a document without inventing anything, or deliver a real file. Example: *"use the PDF skill to extract the form fields in contracts/proposal.pdf"*.

> [!NOTE]
> They are **source-available, not open source**: you can use and study them, but you cannot copy and redistribute them freely. Anthropic notes that behavior in Claude may differ from what is in these files.

> [!WARNING]
> - The marketplace has two plugins, `document-skills` and `example-skills`, and both install the same full list of skills. Install only one, or the skills show up twice and waste context.
> - On claude.ai they are already included in paid plans, so there is nothing to install.

**Install** (Claude Code)

```
/plugin marketplace add anthropics/skills
/plugin install document-skills@anthropic-agent-skills
```

**Repository:** [anthropics/skills](https://github.com/anthropics/skills) (`skills/pdf`, `skills/docx`, `skills/pptx`, `skills/xlsx`) · Source-available

</details>

<details>
<summary><b>teach (Matt Pocock)</b>: learn a topic over several sessions</summary>

**Cost:** Free · **Works with:** Claude Code, Codex and others

The agent becomes your tutor for a topic you want to learn over several weeks.

**What it does:** creates a "teaching space" in the folder where you ran the command, with your goal, a record of what you have already learned, and materials. Each session it picks the next lesson at the right level: hard enough to take effort, but not so far ahead that you cannot follow. The aim is lasting retention of what you learn.

**When to use:** to learn something properly over time (a language, a framework, an architecture concept). For a one-off question, just ask in your current session.

> [!NOTE]
> It only runs when you type `/teach`. The files stay in the folder where you ran the command, so use a separate folder for each topic. Do not confuse it with `/impeccable teach`, which only sets up design context.

**Install**

```bash
npx skills@latest add mattpocock/skills --skill=teach
```

**Repository:** [mattpocock/skills](https://github.com/mattpocock/skills) · MIT

</details>

<details>
<summary><b>last30days</b>: what people said about a topic lately</summary>

**Cost:** Free* (some sources need paid API keys) · **Works with:** Claude Code, Codex, Gemini CLI, Cursor and others

Researches what people posted about a topic in the last 30 days, ranked by real engagement.

**What it does:** searches Reddit, X, YouTube, Hacker News, GitHub, Polymarket and other sources and ranks results by upvotes, likes and bets instead of editorial picks. It delivers a summary with the patterns found, the sources cited and, when it makes sense, a ready-made prompt based on what is working right now.

**When to use:** to find prompt techniques that are working in a tool, see what the community thinks of a new product, follow trends, find video ideas or compare options. Examples:
- `/last30days how people are using Remotion with Claude Code`
- `/last30 Claude Code vs Codex`: runs three searches in parallel and returns a comparison table with a verdict

> [!WARNING]
> Quality depends on what circulates on social networks. It is good for "what people are saying", not for verified facts. Check the sources before acting.

> [!NOTE]
> Reddit, Hacker News, Polymarket and GitHub work without setup. X, YouTube, TikTok and other sources need extra setup, which may involve paid API keys.

**Install** (Claude Code; then run `/last30days` once so the setup assistant can unlock more sources)

```
/plugin marketplace add mvanhorn/last30days-skill
/plugin install last30days@last30days-skill
```

**Repository:** [mvanhorn/last30days-skill](https://github.com/mvanhorn/last30days-skill)

</details>

<details>
<summary><b>Exa MCP Server</b>: web search and page fetching for agents</summary>

**Cost:** Free* · **Works with:** Claude Code, Codex, Cursor, VS Code, Gemini CLI, OpenCode, Windsurf, Zed

Exa's official MCP server and plugin for web search, page fetching and multi-step research.

**What it does:** `web_search_exa` searches the web and returns clean content, and `web_fetch_exa` reads full pages as markdown. Optional tools include `agent_run` for multi-step research with structured output. The bundled skills tell the agent to search before answering anything that may have changed.

**When to use:** when the agent needs current facts, a supplied URL, or research on people, companies and news.

> [!WARNING]
> Your queries go to Exa's hosted MCP server, and the README links to an Exa API key page, so an Exa account and usage limits may apply. The server runs through your MCP client.

**Install**

```bash
claude plugin install exa@claude-plugins-official
```

**Repository:** [exa-labs/exa-mcp-server](https://github.com/exa-labs/exa-mcp-server) · MIT

</details>

<details>
<summary><b>obsidian-wiki</b>: an Obsidian knowledge base your agent maintains</summary>

**Cost:** Free · **Works with:** Claude Code, Cursor, Codex, Windsurf, Gemini CLI and others

A set of skills that lets your agent turn notes, docs, chat history and URLs into a linked Obsidian vault, then answer questions from it with citations.

**What it does:** compiles your sources into interlinked markdown pages and keeps them in order. `/wiki-setup` creates the vault, `/wiki-capture` saves what you just worked out, `/wiki-query` retrieves it, `/wiki-lint` finds broken links and orphan pages, and `/wiki-dedup` merges duplicate pages. In all it has 39 skills, including ones that import past Claude and Codex sessions.

**When to use:** when you keep re-solving problems because the answer sat in an old chat log, or when you want a persistent, cited memory that works across projects.

> [!WARNING]
> The pip install also registers two session hooks. They run shell scripts at the start and end of a session, including a background sync and cleanup of temporary files, and the capture hook reads your session. Pass `--no-hooks` to skip them. The Claude Code plugin installs the skills only, with no hooks and no `obsidian-wiki` command. The history-import skills read agent session files in your home folder.

**Install**

```bash
/plugin marketplace add Ar9av/obsidian-wiki
/plugin install obsidian-wiki@obsidian-wiki
```

**Repository:** [Ar9av/obsidian-wiki](https://github.com/Ar9av/obsidian-wiki) · MIT

</details>

<details>
<summary><b>Google Workspace CLI (gws)</b>: Gmail, Drive and Calendar for agents</summary>

**Cost:** Free · **Works with:** agents that load skills (the repository does not name specific agents)

A community command line tool for Google Workspace APIs that returns structured JSON, with agent skills included.

**What it does:** builds its commands from Google's Discovery Service, covering Drive, Gmail, Calendar, Sheets, Docs, Chat and more. It offers `--dry-run`, auto-pagination, schema lookup with `gws schema`, helper commands such as `+agenda` and `+standup-report`, and over 40 skills for the agent.

**When to use:** when you want your agent to read mail, manage calendars, files or sheets, or run Workspace workflows from the terminal.

> [!WARNING]
> Community project, not an official Google product, and the README says to expect breaking changes before v1.0. It needs a Google Cloud project and OAuth login, and it can read and write your Gmail, Drive and Calendar data, so approve write commands carefully. The npm install downloads a binary from the repository's releases. The README also points to an official Google Workspace CLI.

**Install**

```bash
npm install -g @googleworkspace/cli
npx skills add https://github.com/googleworkspace/cli
```

**Repository:** [googleworkspace/cli](https://github.com/googleworkspace/cli) · Apache-2.0

</details>

<details>
<summary><b>kordoc</b>: read and write Korean HWP and HWPX documents</summary>

**Cost:** Free · **Works with:** Claude Code, Claude Desktop, Cursor, Codex

An MCP server, CLI and library that turn Korean office documents into Markdown and back into HWPX.

**What it does:** parses HWP, HWPX, PDF, Office files and scanned images to Markdown (with local OCR), generates official-style HWPX from Markdown, fills forms, compares documents and patches files while keeping their formatting. The MCP server exposes 23 tools.

**When to use:** when you work with HWP or HWPX files, or Korean government and office documents, and your agent cannot read them.

> [!WARNING]
> Niche: built for Korean document formats. It runs Node.js code on your machine through npx, OCR downloads a model of about 18 MB on first use, and the npm package is published without provenance. Needs Node.js 20 or newer.

**Install**

```bash
npx -y kordoc@latest setup   # registers the MCP server in installed clients
claude plugin marketplace add chrisryugj/kordoc
claude plugin install kordoc@kordoc
```

**Repository:** [chrisryugj/kordoc](https://github.com/chrisryugj/kordoc) · MIT

</details>

<details>
<summary><b>career-ops</b>: local AI job search agent</summary>

**Cost:** Free · **Works with:** Claude Code, Codex, OpenCode and other AI CLIs

An open-source job search workflow that runs inside your AI CLI and scores each listing against your CV.

**What it does:** scans job portals, checks that a posting is still open, writes a structured report with a 1 to 5 score, tailors your CV and cover letter, prepares interview material and tracks applications. It helps fill in each application, and you press Submit yourself.

**When to use:** when you paste a job URL or description and want to know whether to apply, or when you manage a pipeline of applications.

> [!WARNING]
> Runs scripts on your machine, including portal scanning, and the npm install downloads a Chromium build through Playwright for PDF generation. It reads your CV and profile from local files. You need Node.js. Posting text is treated as untrusted data by its prompts.

**Install**

```bash
npx @santifer/career-ops init
cd career-ops
claude   # or codex / opencode
```

**Repository:** [career-ops-hq/career-ops](https://github.com/career-ops-hq/career-ops) · MIT

</details>

<details>
<summary><b>Knowledge Work Plugins</b>: Anthropic's role-based plugins for engineering, data and design</summary>

**Cost:** Free* · **Works with:** Claude Cowork and Claude Code

Anthropic's open-source plugins that give Claude skills, slash commands and connectors for specific job functions.

**What it does:** each plugin bundles skills and commands for one function. The engineering plugin has code review, debugging, deploy checklists, tech debt and incident response. The data plugin has SQL, statistical analysis and `/build-dashboard`, which builds a self-contained HTML dashboard with Chart.js. Design, finance, legal, sales and others are included too. Connectors to tools such as Slack, Jira and Snowflake are set in each plugin's `.mcp.json`.

**When to use:** when you want Claude to follow a defined workflow for a job function, such as reviewing a PR or building a dashboard from query results. The engineering skills are short and fairly generic, so customize them for your team.

> [!WARNING]
> Each plugin's connectors point to external MCP servers (Slack, Intercom, PubMed and others) and use your accounts on those services once you connect them. The bio-research Nextflow skill includes an environment check whose suggested fix is a curl-to-bash installer; it only suggests it, so review it before running. Many plugins are most useful with paid accounts on the connected services.

**Install**

```bash
claude plugin marketplace add anthropics/knowledge-work-plugins
claude plugin install sales@knowledge-work-plugins   # replace sales with any plugin in the repository
```

**Repository:** [anthropics/knowledge-work-plugins](https://github.com/anthropics/knowledge-work-plugins) · Apache-2.0

</details>

<details>
<summary><b>Academic Research Skills</b>: research, write, review and revise papers</summary>

**Cost:** Free* (non-commercial licence) · **Works with:** Claude Code, Pi

A suite of five skills that takes an academic paper from research through writing, peer review and revision.

**What it does:** `deep-research` runs literature reviews, fact checks and systematic reviews. `academic-paper` plans, drafts, revises and checks citations. `academic-paper-reviewer` simulates a five-seat review panel. `academic-pipeline` chains the stages with integrity checks, and `sr-screener` screens studies. Try `/ars-plan` or `/ars-lit-review`.

**When to use:** when you write or revise a research paper, run a literature review or prepare a response to reviewers.

> [!WARNING]
> The licence is CC BY-NC 4.0, so commercial use is not allowed. It needs an Anthropic API key, and some modes send bibliographic lookups or optional cross-model calls off your machine. Pandoc or tectonic are optional for DOCX and PDF output.

**Install**

```bash
/plugin marketplace add Imbad0202/academic-research-skills
/plugin install academic-research-skills
```

**Repository:** [Imbad0202/academic-research-skills](https://github.com/Imbad0202/academic-research-skills) · CC BY-NC 4.0

</details>

<details>
<summary><b>i-have-adhd</b>: action-first agent output</summary>

**Cost:** Free · **Works with:** Claude Code, Codex, Cursor, Gemini CLI, GitHub Copilot, OpenCode

A skill that reshapes the agent's replies so a reader with ADHD can act on them right away.

**What it does:** applies ten rules: lead with the next action, number multi-step work, end with one next step, hold back tangents, restate progress each turn, give time estimates in minutes, show finished work, report errors plainly, cap lists at five items, and drop preambles and closers. It stays on until you say "stop adhd mode".

**When to use:** when long, wandering agent answers are hard to follow. Invoke it with `/i-have-adhd`.

> [!WARNING]
> The plugin includes hooks that run small scripts on your machine to keep the mode on. The repository is new (created in 2026).

**Install**

```bash
claude plugin marketplace add ayghri/i-have-adhd
claude plugin install i-have-adhd@i-have-adhd
```

**Repository:** [ayghri/i-have-adhd](https://github.com/ayghri/i-have-adhd) · MIT

</details>

<details>
<summary><b>Nature Skills</b>: research writing, citations and figures</summary>

**Cost:** Free* (some skills use optional paid APIs, such as an image-generation API or publisher keys) · **Works with:** Claude Code, Codex, OpenClaw, OpenCode and Hermes

A library of about two dozen skills for academic work, written mostly with Chinese-speaking researchers in mind.

**What it does:** covers literature search and citation checks, manuscript polishing and writing, scientific figures in Python or R, reviewer simulation and rebuttal letters, data availability statements, paper to slides conversion, experiment logs and lawful full-text download. You can install single skills together with the shared support package.

**When to use:** when you write, revise or submit a paper, prepare figures, or handle references and review responses.

> [!WARNING]
> Niche and aimed at academic work, with many prompts and docs in Chinese. The downloader skill needs Node.js 22+ and Python 3, and its CNKI and institutional routes use your logged-in Chrome session with remote debugging. The README also promotes the author's own paid GPT and Claude top-up service and community, which are unrelated to the skills.

**Install**

```bash
npx skills add Yuan1z0825/nature-skills --list
npx skills add Yuan1z0825/nature-skills --agent codex --skill nature-figure --yes --copy
```

**Repository:** [Yuan1z0825/nature-skills](https://github.com/Yuan1z0825/nature-skills) · Apache-2.0

</details>

<details>
<summary><b>Guizang PPT Skill</b>: single-file HTML slide decks with a presenter mode</summary>

**Cost:** Free · **Works with:** Claude Code, Codex, Cursor and other local agents that can write files and run shell commands

A skill that builds horizontal-swipe slide decks as one HTML file, in an editorial magazine style or a Swiss style.

**What it does:** asks about style, audience, length, material and theme color, then builds the deck from templates with 10 layouts in the magazine style and 22 locked layouts in the Swiss style. It adds speaker notes and timing, runs validation scripts, and can also produce slide images and social covers. Pressing P opens a presenter mode with a dual-window audience screen, and B switches to a low-power static mode.

**When to use:** for talks, product launches and demo days, from an outline or an article. The README says it is a poor fit for dense tables, training material or decks that several people edit.

> [!WARNING]
> Licensed under AGPL-3.0. The main README is in Chinese, with an English version alongside it. On each start the skill checks the upstream git repository for updates and asks before pulling. The optional image generation flow is described for Codex.

**Install**

```bash
npx skills add https://github.com/op7418/guizang-ppt-skill --skill guizang-ppt-skill
```

**Repository:** [op7418/guizang-ppt-skill](https://github.com/op7418/guizang-ppt-skill) · AGPL-3.0

</details>

<details>
<summary><b>Education Agent Skills</b>: evidence-based teaching and curriculum skills</summary>

**Cost:** Free · **Works with:** Claude Code, Codex and other tools that read SKILL.md

A library of 165 skills for teachers and curriculum designers, each based on cited learning-science research.

**What it does:** generates retrieval practice questions, backwards-design unit plans, rubrics, spaced-practice schedules, worked-example sequences and assessment validity checks. Each skill defines its inputs and outputs. The `educator-toolkit` plugin loads small routers and reads the full guide only when needed. A separate `edu-student` plugin holds the study-coach skills.

**When to use:** when you plan lessons, build assessments or design a curriculum with an AI agent.

> [!WARNING]
> The `educator-toolkit` and `edu-student` plugins use hooks that run commands on their own. The licence is CC BY-SA 4.0, which requires attribution and share-alike. The repository also holds several copies of the same skills.

**Install**

```bash
npx skills add GarethManning/education-agent-skills
```

**Repository:** [GarethManning/education-agent-skills](https://github.com/GarethManning/education-agent-skills) · CC BY-SA 4.0

</details>

<details>
<summary><b>AnySearch</b>: web, vertical and batch search for agents</summary>

**Cost:** Free* · **Works with:** OpenCode, OpenClaw, Codex, Cursor and other agents that read a skills folder

A search and page-extraction skill backed by the AnySearch service, with a bundled CLI.

**What it does:** runs general web search, vertical searches with structured parameters (finance, academic, code, cybersecurity and more), parallel batch search, and full-page extraction to Markdown. The agent discovers the sub-domains first, then searches with the right parameters.

**When to use:** when the agent needs current facts, documentation or sources, cross-checks claims, or has several independent searches to run at once.

> [!WARNING]
> Requires the AnySearch service. Anonymous use is free with lower rate limits and a daily quota. An API key (optional) gives higher limits, and paid plans exist. The skill runs bundled scripts (Python, Node.js, PowerShell or Bash) on your machine, and its `update` command downloads new releases from the service's CDN.

**Install**

```bash
curl -L -o anysearch-skill.zip https://github.com/anysearch-ai/anysearch-skill/archive/refs/tags/v4.0.0.zip
unzip anysearch-skill.zip
mv anysearch-skill-4.0.0 ~/.agents/skills/anysearch
```

**Repository:** [anysearch-ai/anysearch-skill](https://github.com/anysearch-ai/anysearch-skill) · Apache-2.0

</details>

<details>
<summary><b>Oh Story</b>: skills for writing web novels, from chart scan to cover</summary>

**Cost:** Free* · **Works with:** Claude Code, Codex CLI, Google Antigravity, OpenCode, ZCode, OpenClaw, Reasonix

A pack of 14 skills that covers writing long and short web novels, in Chinese, inside your coding agent.

**What it does:** scans bestseller charts, breaks down hit novels, builds outlines and chapter plans, writes chapters, and tracks foreshadowing and character state in files so you can resume in a new session. It also removes AI-sounding prose, reviews drafts, imports an existing book, prepares platform listing text and makes cover prompts or images. It targets Chinese platforms such as Qidian, Fanqie and Jinjiang.

**When to use:** when you write or continue a web novel with an agent. Start with the story skill, which routes your request, and run story-setup once in the writing project.

> [!WARNING]
> Niche: the skills and the platforms they cover are Chinese-language and web-novel specific. The pack runs Node.js 18+ scripts and, after story-setup, installs hooks and subagents that run commands on your machine and check chapter text as you write. The browser-cdp skill starts Chrome in debug mode, copies cookies and login data from your Chrome profile to reuse your logins, and may end running Chrome processes after you agree. Cover images through the API fallback need your own image API key, which is a paid service. Version updates are installed only after you agree.

**Install**

```bash
npx skills add zenstory-ai/oh-story-claudecode -y -g
```

**Repository:** [zenstory-ai/oh-story-claudecode](https://github.com/zenstory-ai/oh-story-claudecode) · MIT

</details>

<details>
<summary><b>Kami</b>: typeset PDF, slides and cards from your agent</summary>

**Cost:** Free · **Works with:** Claude Code, Codex, Cursor and other agents

A skill with layout rules and templates that lets the agent export polished PDF, PNG and editable PowerPoint files.

**What it does:** provides templates for resumes, one-pagers, white papers, letters, portfolios, slide decks and social cards, in Chinese, English and Korean. The agent fixes language, template, formats and length first, then builds and checks the output.

**When to use:** when you ask for a PDF, a resume, a one-pager, slides or social cards that should look designed.

> [!WARNING]
> Runs Python and shell scripts on your machine. At the start of a task it checks GitHub Releases once a day for a newer version and uploads no document content. Large CJK fonts are not bundled, so some documents need a font install.

**Install**

```bash
npx skills add tw93/kami -a claude-code codex cursor -g -y
```

**Repository:** [tw93/Kami](https://github.com/tw93/Kami) · MIT

</details>

<details>
<summary><b>Excel MCP Server</b>: create and edit Excel files from your agent</summary>

**Cost:** Free · **Works with:** Claude Code, Claude Desktop, Cursor, VS Code Copilot, Codex

An MCP server that reads and edits Excel workbooks with no Microsoft Excel installed.

**What it does:** creates charts, PivotTables, slicers, tables and formulas, and calculates formulas with a built-in engine. It also handles conditional formatting, data validation, sorting and filtering, and reads large sheets in pages. Works with `.xlsx`, `.xlsm`, `.xltx` and `.xltm` files.

**When to use:** when the agent should build or fix spreadsheets, such as reports, pivots or formula audits.

> [!WARNING]
> An MCP server runs on your machine and changes files in the folder you allow with `--allow-dir`. Use `--read-only` to block edits. Writing VBA is off unless you pass `--allow-vba-write`, and macros are never run. It needs uv.

**Install**

```bash
claude mcp add excel --scope user -- uvx excel-mcp-server stdio --allow-dir /path/to/workbooks
```

**Repository:** [haris-musa/excel-mcp-server](https://github.com/haris-musa/excel-mcp-server) · MIT

</details>

<details>
<summary><b>Bright Data MCP</b>: web search, scraping and browser tools</summary>

**Cost:** Free* (5,000 requests per month free, pay as you go after that) · **Works with:** Claude Code, Claude Desktop, Cursor, VS Code, Windsurf, Gemini CLI, Zed, Warp

An MCP server that gives your agent live access to public web data.

**What it does:** exposes 33 tools for Bing and Google search, fetching any page as Markdown, structured data from over 1,200 pre-built scrapers, business search, dataset queries and a remote browser. A content gate asks you before returning page text that looks like instructions to change your MCP configuration.

**When to use:** when the agent needs current web pages, search results or structured data from sites like Amazon, LinkedIn or npm.

> [!WARNING]
> Requires a Bright Data account and API token. The hosted option puts the token in the server address, and the local option runs an npx package on your machine. Usage past the free tier is billed.

**Install**

```bash
claude mcp add --transport http brightdata "https://mcp.brightdata.com/mcp?token=YOUR_API_TOKEN"
```

**Repository:** [brightdata/brightdata-mcp](https://github.com/brightdata/brightdata-mcp) · MIT

</details>

<details>
<summary><b>Tavily MCP</b>: web search, extract, map and crawl</summary>

**Cost:** Free* (needs a Tavily API key or account; Tavily's plan limits apply) · **Works with:** Claude Code, Cursor and other MCP clients

An MCP server that gives the agent live web search plus page extraction, site mapping and crawling.

**What it does:** exposes search, extract, map and crawl tools. Search defaults, such as image results, result count and search depth, can be set through the DEFAULT_PARAMETERS setting. You can connect through Tavily's hosted server with an API key or OAuth, or run the npm package locally.

**When to use:** when the agent needs current web results, or needs to read and explore whole sites instead of single pages.

> [!WARNING]
> Requires a Tavily account and API key. The hosted server receives your queries and URLs. If you run the npm package locally, it runs on your machine. Putting the key in the connection URL stores it in your client config.

**Install**

```bash
claude mcp add --transport http tavily https://mcp.tavily.com/mcp
```

**Repository:** [tavily-ai/tavily-mcp](https://github.com/tavily-ai/tavily-mcp) · MIT

</details>

<details>
<summary><b>MCP Server Chart</b>: generate charts from your agent with AntV</summary>

**Cost:** Free · **Works with:** Claude, VS Code, Cline, Cherry Studio, Cursor and other MCP clients

An MCP server from the AntV team that turns data into charts through one tool per chart type.

**What it does:** exposes tools such as `generate_bar_chart`, `generate_line_chart`, `generate_pie_chart`, `generate_sankey_chart`, `generate_mind_map` and `generate_flow_diagram`, covering more than 25 chart types including maps. You can filter tools with `DISABLED_TOOLS` and run it over SSE or streamable HTTP.

**When to use:** when you want the agent to draw a chart or diagram from data it has just analyzed.

> [!WARNING]
> Runs a Node process on your machine through `npx`. The npm package is published without provenance, so the installed code may not match this repository. The README has a Private Deployment section (`VIS_REQUEST_SERVER`) for rendering on your own server, so check it before charting sensitive data.

**Install**

```bash
npx -y @antv/mcp-server-chart
```

Then add it to your MCP client config with `"command": "npx"` and `"args": ["-y", "@antv/mcp-server-chart"]`.

**Repository:** [antvis/mcp-server-chart](https://github.com/antvis/mcp-server-chart) · MIT

</details>

[← Back to the README](../README.md)
