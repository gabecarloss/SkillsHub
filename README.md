# SkillsHub

The best skills, MCP servers, plugins, CLIs and apps for coding agents such as Claude Code, Codex and Cursor, in one place and updated every week. Every entry meets the same bar for adoption, quality and security.

A **skill** is a package of instructions, sometimes with scripts, that teaches an agent how to do a specific task. MCP servers, plugins and CLIs give the agent new tools or commands, and apps run alongside it. The [Catalog](#catalog) lists every entry in one row: its type, what it does, what it is good for, the install command and the cost. [Details](#details) has the full notes and caveats for each one. New entries must be installable and show real adoption: installs on skills.sh, downloads of their own npm or PyPI package, or wide use on GitHub. They must also pass a static malware scan and get a high score in an AI review with a fixed rubric. A bot looks for candidates every week and proposes them in a pull request. Nothing is merged automatically.

<!-- STATS-START -->**119 entries** · list last changed on 2026-12-15<!-- STATS-END -->

> [!WARNING]
> Install only from the repository linked in each entry. Fake copies of popular skills and plugins that contain malware have been found.

> [!TIP]
> **For AI agents:** to suggest tools for a project, read the [Catalog](#catalog), one row per entry. Match the project's stack and current tasks against the **Good for** column, recommend only the few entries that clearly fit, give the command from the **Install** column, and do not recommend two entries listed together in [Pick one, not both](#pick-one-not-both). Each entry's notes and caveats are under [Details](#details).

## Contents

- [Catalog](#catalog)
   - [🔒 Security](#security)
   - [🎨 Frontend](#frontend)
   - [🗄️ Backend](#backend)
   - [🧪 Testing](#testing)
   - [🧹 Code quality](#code-quality)
   - [⚙️ Workflow and engineering](#workflow-and-engineering)
   - [🤖 AI and machine learning](#ai-and-machine-learning)
   - [🎬 Video](#video)
   - [📺 YouTube](#youtube)
   - [🔊 Audio](#audio)
   - [📝 Productivity](#productivity)
   - [📣 Marketing](#marketing)
   - [📦 Complete kits](#complete-kits)
- [Find by goal](#find-by-goal)
- [Pick one, not both](#pick-one-not-both)
- [By type](#by-type)
- [Details](#details)
- [Installing skills](#installing-skills)
- [How entries are chosen](#how-entries-are-chosen)

## Catalog

One row per entry. **Type** is Skill, MCP server, Plugin, CLI or App. `*` in the Cost column means optional paid parts or restrictions, explained under [Details](#details).

### Security

| Name | Type | What it does | Good for | Install | Cost |
|---|---|---|---|---|---|
| [Cloudflare Security Audit](https://github.com/cloudflare/security-audit-skill) | Skill | In-depth security audit | security audit, web apps, apis | `npx skills add https://github.com/cloudflare/security-audit-skill --skill security-audit` | Free |
| [BLA](https://github.com/qybaihe/bla) | CLI | Harden releases against AI reverse engineering | release hardening, build output | `npx -y bla-agents@3.10.11 harden .` | Free |
| [Sentry Skills](https://github.com/getsentry/skills) | Skill | Sentry's security review, bug finding and PR skills | security review, django, pr workflow | `npx skills add getsentry/skills` | Free |

### Frontend

| Name | Type | What it does | Good for | Install | Cost |
|---|---|---|---|---|---|
| [Impeccable](https://github.com/pbakaus/impeccable) | Skill | Review and refine UI design | ui design, css, ui review | `npx skills add pbakaus/impeccable` | Free |
| [Taste Skill](https://github.com/Leonxlnx/taste-skill) | Skill | Premium UI that does not look AI-made | landing pages, ui design, react | `npx skills add https://github.com/Leonxlnx/taste-skill --skill "design-taste-frontend"` | Free |
| [Web Design Guidelines](https://github.com/vercel-labs/agent-skills) | Skill | Review UI against best practices | ui review, accessibility, forms | `npx skills add https://github.com/vercel-labs/agent-skills --skill web-design-guidelines` | Free |
| [Apple Design](https://github.com/emilkowalski/skills) | Skill | Fluid, Apple-style interfaces and animations on the web | css, web animation, gestures | `npx skills add https://github.com/emilkowalski/skills --skill apple-design` | Free |
| [Modern Web Guidance](https://github.com/GoogleChrome/modern-web-guidance) | Skill | Current native web APIs, with per-browser support | html, css, javascript, web apis | `/plugin marketplace add GoogleChrome/modern-web-guidance` | Free |
| [Hallmark](https://github.com/Nutlope/hallmark) | Skill | Generate UI that does not look AI-made | ui design, landing pages, themes | `npx skills add nutlope/hallmark` | Free |
| [Awesome DESIGN.md](https://github.com/VoltAgent/awesome-design-md) | Skill | Ready-made design systems for the agent to follow | design systems, ui, landing pages | — | Free |
| [Image to Code](https://github.com/Leonxlnx/taste-skill) | Skill | Generates a design image first, then the code | landing pages, frontend, image gen | `npx skills add https://github.com/Leonxlnx/taste-skill --skill image-to-code` | Free* |
| [Three.js Skills](https://github.com/CloudAI-X/threejs-skills) | Skill | Correct 3D code | three.js, 3d, shaders, webgl | — | Free |
| [Expo Skills](https://github.com/expo/skills) | Skill | Expo and React Native apps, from code to EAS | expo, react native, eas, mobile | `npx skills@latest add expo/skills --skill '*'` | Free* |
| [GSAP Skills](https://github.com/greensock/gsap-skills) | Skill | Correct GSAP animations, ScrollTrigger and React cleanup | gsap, animation, react, vue | `npx skills add https://github.com/greensock/gsap-skills` | Free |
| [antislop](https://github.com/miqdadbadjuber/anti-slop) | Skill | Removes generic AI patterns from UI, copy and code | ui, copywriting, code comments | `npx skills add miqdadbadjuber/anti-slop` | Free |
| [Vue Skills](https://github.com/vuejs-ai/skills) | Skill | Vue 3, Router, Pinia and testing best practices | vue, nuxt, pinia, vitest | `npx skills add vuejs-ai/skills` | Free |
| [Figma MCP Server Guide](https://github.com/figma/mcp-server-guide) | MCP server | Figma designs to code and back, with skills and MCP | figma, design to code, design systems | `claude plugin install figma@claude-plugins-official` | Free* |
| [Anatomy](https://github.com/wheresryan22/anatomy) | Skill | Interactive isometric figures that explain ideas | diagrams, svg, docs illustrations | `npx skills add wheresryan22/anatomy -g` | Free |
| [Huashu Design](https://github.com/alchaincyf/huashu-design) | Skill | Prototypes, decks and animations from three design options | prototypes, slide decks, animation | `npx skills add alchaincyf/huashu-design` | Free* |
| [MiniMax Skills](https://github.com/MiniMax-AI/skills) | Skill | Frontend, mobile, shader and Office document skills | mobile, shaders, office documents | `claude plugin marketplace add https://github.com/MiniMax-AI/skills` | Free* |
| [Stageshow](https://github.com/benjitaylor/skills) | Skill | Faux product UI stills and cursor demos in React | react, css, product illustrations | `npx skills add benjitaylor/skills --skill stageshow` | Free |
| [AI Website Cloner](https://github.com/JCodesMore/ai-website-cloner-template) | Skill | Rebuild any website as an editable Next.js app | next.js, website cloning, migration | `git clone https://github.com/JCodesMore/ai-website-cloner-template` | Free |
| [Interface Design](https://github.com/Dammyjay93/interface-design) | Skill | Product UI with design decisions saved across sessions | dashboards, admin panels, design system | `npx skills add https://github.com/dammyjay93/interface-design --skill interface-design` | Free |
| [Motion Design Skill](https://github.com/LottieFiles/motion-design-skill) | Skill | Motion design rules for UI animations and transitions | ui animation, css, framer motion | `npx skills add LottieFiles/motion-design-skill` | Free |
| [SwiftUI Expert Skill](https://github.com/AvdLee/SwiftUI-Agent-Skill) | Skill | SwiftUI best practices, review and API migration | swiftui, ios, macos, performance | `npx skills@latest add https://github.com/avdlee/swiftui-agent-skill --skill swiftui-expert-skill` | Free |
| [Web Quality Skills](https://github.com/addyosmani/web-quality-skills) | Skill | Web performance, Core Web Vitals, a11y and SEO audits | web performance, accessibility, seo | `npx skills add addyosmani/web-quality-skills` | Free |
| [Diagram Design](https://github.com/cathrynlavery/diagram-design) | Skill | Branded diagrams as HTML and SVG, 54 types | diagrams, svg, architecture docs | `npx skills add cathrynlavery/diagram-design` | Free |
| [Frontend Slides](https://github.com/zarazhangrui/frontend-slides) | Skill | HTML slide decks, with PowerPoint conversion | slide decks, html, pptx conversion | `/plugin marketplace add https://github.com/zarazhangrui/frontend-slides` | Free |

### Backend

| Name | Type | What it does | Good for | Install | Cost |
|---|---|---|---|---|---|
| [Cloudflare Skills](https://github.com/cloudflare/skills) | Skill | Build and run apps on Cloudflare (Workers and more) | cloudflare, workers, durable objects | `npx skills add https://github.com/cloudflare/skills` | Free* |
| [Supabase Agent Skills](https://github.com/supabase/agent-skills) | Skill | Auth, RLS and Postgres on Supabase without the usual traps | postgres, supabase, auth, rls | `npx skills add supabase/agent-skills` | Free |
| [MCP Apps Skills](https://github.com/modelcontextprotocol/ext-apps) | Skill | Interactive UIs for MCP tools, built by the agent | mcp servers, mcp apps, ui | `/plugin marketplace add modelcontextprotocol/ext-apps` | Free |
| [Stripe Plugin](https://github.com/stripe/ai) | Plugin | Stripe payments, billing and Connect with current best practices | stripe, payments, subscriptions | `claude plugin install stripe@claude-plugins-official` | Free* |
| [Google Skills](https://github.com/google/skills) | Skill | Official skills for Google Cloud and Google products | google cloud, gcloud, bigquery, gke | `npx skills add google/skills` | Free* |
| [WordPress Agent Skills](https://github.com/WordPress/agent-skills) | Skill | WordPress blocks, themes, plugins and REST API skills | wordpress, php, gutenberg, plugins | `npx skills add WordPress/agent-skills --skill wp-plugin-development` | Free |

### Testing

| Name | Type | What it does | Good for | Install | Cost |
|---|---|---|---|---|---|
| [Playwright CLI](https://github.com/microsoft/playwright-cli) | CLI | The agent drives a browser to test | browser testing, e2e, playwright | `npm install -g @playwright/cli` | Free |
| [agent-browser](https://github.com/vercel-labs/agent-browser) | CLI | The agent drives a browser (fast, written in Rust) | browser testing, e2e, scraping | `npm i -g agent-browser && agent-browser install` | Free* |
| [OpenCLI](https://github.com/jackwener/OpenCLI) | CLI | Drive your logged-in Chrome and 170+ sites from the agent | browser automation, chrome, scraping | `npm install -g @jackwener/opencli` | Free |
| [Argent](https://github.com/software-mansion/argent) | MCP server | Agent drives, tests and profiles mobile and web apps | react native, ios, android, e2e | `npx argent@latest init` | Free |
| [Browserbase Skills](https://github.com/browserbase/skills) | Skill | Browser automation, UI testing and web research skills | ui testing, browser automation, scraping | `npx skills add browserbase/skills` | Free* |
| [Obscura](https://github.com/h4ckf0r0day/obscura) | CLI | Headless Rust browser with CLI, CDP and MCP modes | scraping, headless browser, cdp, mcp | `git clone https://github.com/h4ckf0r0day/obscura.git` | Free |

### Code quality

| Name | Type | What it does | Good for | Install | Cost |
|---|---|---|---|---|---|
| [Ponytail](https://github.com/DietrichGebert/ponytail) | Plugin | Less unnecessary code | any project, less code, code review | `/plugin marketplace add DietrichGebert/ponytail` | Free |
| [Context7](https://github.com/upstash/context7) | MCP server | Current library docs, no invented APIs | library docs, any stack, apis | `npx ctx7 setup --claude` | Free |
| [.NET Agent Skills](https://github.com/dotnet/skills) | Skill | C# and .NET refactoring, builds, tests and upgrades | c#, .net, asp.net core, ef core | `/plugin marketplace add dotnet/skills` | Free |
| [Microsoft Learn MCP](https://github.com/MicrosoftDocs/mcp) | MCP server | Official Microsoft docs and code samples for the agent | azure, .net, microsoft docs | `/plugin install microsoft-docs@claude-plugins-official` | Free |
| [code-review-graph](https://github.com/tirth8205/code-review-graph) | MCP server | Local code graph for reviews and impact analysis | code review, large codebases, refactor | `uv tool install code-review-graph` | Free |
| [improve](https://github.com/shadcn/improve) | Skill | Audits a repo and writes plans for cheaper agents | any project, code audit, planning | `npx skills add shadcn/improve` | Free |

### Workflow and engineering

| Name | Type | What it does | Good for | Install | Cost |
|---|---|---|---|---|---|
| [Matt Pocock Skills](https://github.com/mattpocock/skills) | Skill | TDD, diagnosis, PRD | any project, tdd, debugging, prd | `npx skills@latest add mattpocock/skills` | Free |
| [Grilling](https://github.com/mattpocock/skills) | Skill | The agent questions you before coding | any project, planning, adr | `npx skills@latest add mattpocock/skills --skill=grill-with-docs --skill=grilling --skill=domain-modeling` | Free |
| [find-skills](https://github.com/vercel-labs/skills) | Skill | The agent finds and installs skills for you | any project, skill discovery | `npx skills add vercel-labs/skills --skill find-skills` | Free |
| [Superpowers](https://github.com/obra/superpowers) | Plugin | A complete engineering process | any project, tdd, planning, review | `/plugin install superpowers@claude-plugins-official` | Free |
| [Brainstorming](https://github.com/obra/superpowers) | Skill | A design you approve before any code | any project, planning, specs | `npx skills add https://github.com/obra/superpowers --skill brainstorming --skill writing-plans` | Free |
| [Skill Creator](https://github.com/anthropics/claude-plugins-official) | Skill | Create, test and improve your own skills | agent skills, evals, authoring | `/plugin install skill-creator@claude-plugins-official` | Free |
| [Prompt Master](https://github.com/nidhinjs/prompt-master) | Skill | Turns loose ideas into a ready prompt for any AI tool | prompting, any ai tool | `git clone https://github.com/nidhinjs/prompt-master.git ~/.claude/skills/prompt-master` | Free |
| [Graphify](https://github.com/safishamsi/graphify) | CLI | A map of the codebase | large codebases, architecture map | `uv tool install graphifyy` | Free* |
| [claude-mem](https://github.com/thedotmack/claude-mem) | Plugin | Memory across agent sessions | any project, session memory | `/plugin marketplace add thedotmack/claude-mem` | Free* |
| [Unreal Engine Skills](https://github.com/EpicGames/unreal-engine-skills-for-claude-code-plugin) | MCP server | Drive Unreal Editor from the agent via MCP | unreal engine, game dev, blueprints | `/plugin install unreal-engine-skills-for-claude-code@claude-plugins-official` | Free |
| [delegate-skills](https://github.com/amElnagdy/delegate-skills) | Skill | Hand tasks to another agent CLI, review, then commit | multi-agent, codex, delegation | `npx skills add amElnagdy/delegate-skills` | Free* |
| [Atlassian MCP Server](https://github.com/atlassian/atlassian-mcp-server) | MCP server | Jira and Confluence inside your agent | jira, confluence, project tracking | `claude mcp add --transport http atlassian https://mcp.atlassian.com/v2/mcp` | Free* |
| [CLI-Anything](https://github.com/HKUDS/CLI-Anything) | CLI | Ready-made CLIs so agents can drive desktop apps | desktop apps, blender, gimp, office | `npx skills add HKUDS/CLI-Anything --skill cli-hub-meta-skill -g -y` | Free |
| [herdr](https://github.com/herdrdev/herdr) | App | Run and watch parallel agents in one terminal | parallel agents, terminal, ssh | `git clone https://github.com/herdrdev/herdr` | Free |
| [Blender Agent Skills](https://github.com/EL4CTEO/blender-skills) | Skill | Blender modeling, rigging, rendering and export checks | blender, 3d, rigging, game assets | `/plugin marketplace add EL4CTEO/blender-skills` | Free |
| [OpenWiki](https://github.com/langchain-ai/openwiki) | CLI | A linked, source-tracked wiki of your repo for agents | large codebases, docs, architecture | `npm install -g openwiki` | Free* |
| [Desktop Commander](https://github.com/wonderwhy-er/DesktopCommanderMCP) | MCP server | Terminal, files and processes for your agent | terminal, files, ssh, dev servers | `claude mcp add --scope user desktop-commander -- npx -y @wonderwhy-er/desktop-commander@latest` | Free |
| [Universal Modder](https://github.com/rehan-remade/universal-modder) | Skill | Skills and CLI to mod almost any PC game | game modding, reverse engineering | `npx skills add https://github.com/rehan-remade/universal-modder` | Free* |
| [Headroom](https://github.com/headroomlabs-ai/headroom) | CLI | Compress tool output and logs before they reach the LLM | token cost, logs, json, any agent | `uv tool install --python 3.13 "headroom-ai[all]"` | Free |
| [Claude Code Game Studios](https://github.com/Donchitos/Claude-Code-Game-Studios) | Skill | Game dev workflow: prototype, balance, QA, release | game dev, godot, unity, browser games | `git clone https://github.com/Donchitos/Claude-Code-Game-Studios.git my-game` | Free |
| [Codex Plugin for Claude Code](https://github.com/openai/codex-plugin-cc) | Plugin | Codex reviews and task handoff from Claude Code | code review, codex, delegation | `/plugin marketplace add openai/codex-plugin-cc` | Free* |
| [MemPalace](https://github.com/MemPalace/mempalace) | MCP server | Local verbatim memory and recall across agent sessions | session memory, mcp, any project | `uv tool install mempalace` | Free |
| [BMad Method](https://github.com/bmad-code-org/BMAD-METHOD) | Skill | Agile planning, architecture, UX and build agents | any project, planning, agile | `npx skills add bmad-code-org/BMAD-METHOD/skills/method --skill '*'` | Free |
| [PR Lens](https://github.com/coldteadotai/pr-lens) | Skill | Animated architecture and data-flow diagrams of changes | pull requests, architecture, data flow | `npx skills add coldteadotai/pr-lens` | Free* |

### AI and machine learning

| Name | Type | What it does | Good for | Install | Cost |
|---|---|---|---|---|---|
| [DeepEval](https://github.com/confident-ai/deepeval) | Skill | Evals for chatbots, RAG and agents in Python | python, evals, rag, agents | `/plugin install deepeval@claude-plugins-official` | Free* |
| [Hugging Face Skills](https://github.com/huggingface/skills) | Skill | Models, datasets, Spaces and training on Hugging Face | hugging face, ml training, datasets | `/plugin marketplace add huggingface/skills` | Free* |
| [Gemini API Skills](https://github.com/google-gemini/gemini-skills) | Skill | Current Gemini API models, SDKs and live APIs | gemini api, python, typescript | `npx skills add google-gemini/gemini-skills --skill gemini-api-dev` | Free* |
| [iFixAi](https://github.com/ifixai-ai/iFixAi) | CLI | Audits your own AI agent with adversarial probes | agent testing, red teaming, python | `pip install ifixai` | Free* |

### Video

| Name | Type | What it does | Good for | Install | Cost |
|---|---|---|---|---|---|
| [Remotion Skills](https://github.com/remotion-dev/skills) | Skill | Video with React | video, react, remotion | `npx skills add remotion-dev/skills` | Free* |
| [HyperFrames](https://github.com/heygen-com/hyperframes) | Skill | Video with HTML | video, html, gsap | `npx skills add heygen-com/hyperframes` | Free* |
| [Lemo-Opuscar](https://github.com/lemomo-ai/lemo-opuscar) | Skill | Short films made only with code, in dozens of styles | video, short films, canvas, webgl | `claude plugin marketplace add lemomo-ai/lemo-opuscar` | Free |
| [FFmpeg Skill](https://github.com/kajisho5/ffmpeg-skill) | Skill | Local editing with FFmpeg | video editing, ffmpeg, captions | `npx ffmpeg-skill` | Free |
| [Claude Shorts](https://github.com/AgriciDaniel/claude-shorts) | Skill | Clips from long videos | video clips, shorts, podcasts | `git clone https://github.com/AgriciDaniel/claude-shorts.git` | Free* |
| [explainroo](https://github.com/vincentsch/explainroo) | CLI | Narrated explainer videos | explainer videos, tutorials, demos | — | Free* |
| [Ghost Editor](https://github.com/kurbaitaev/ghost-editor) | Skill | Talking-head reels (Mac) | video, reels, talking head, mac | `git clone https://github.com/kurbaitaev/ghost-editor ~/.claude/skills/ghost-editor` | Free* |
| [motion-video-kit](https://github.com/echris6/motion-video-kit) | Skill | Commercials for businesses | video ads, gsap, three.js | `git clone https://github.com/echris6/motion-video-kit.git` | Free* |
| [Motion Skills](https://github.com/iart-ai/motion-skills) | Skill | Packs by type of video | video, reels, ads, data animation | `npx skills add iart-ai/data-animation-skills` | Free* |
| [Awesome Claude Video Skills](https://github.com/zhuyansen/awesome-claude-video-skills) | Skill | Index of video skills | video skills, discovery | — | Free |
| [Motion Graphics Skills](https://github.com/charlie947/motion-graphics-skills) | Skill | Launch videos, charts and Reels built in code | motion graphics, video, charts | `npx skills add charlie947/motion-graphics-skills` | Free |
| [Drama Skills](https://github.com/zenstory-ai/drama-skills) | Skill | AI short dramas from idea to final cut | video, short dramas, scripts | `npx skills add zenstory-ai/drama-skills -y -g` | Free* |
| [Hypit](https://github.com/hypit-ai/hypit) | Skill | Clone or author videos as an agent workflow | video, short-form, captions, b-roll | `npx skills add hypit-ai/hypit -g` | Free* |
| [brag](https://github.com/latent-spaces/brag) | Skill | Turns your project into a short launch video | launch video, web apps, share copy | `npx skills add https://github.com/latent-spaces/brag --skill brag` | Free |

### YouTube

| Name | Type | What it does | Good for | Install | Cost |
|---|---|---|---|---|---|
| [Claude Video](https://github.com/bradautomates/claude-video) | Skill | The agent watches any video: frames and transcript | video analysis, youtube, transcripts | `/plugin marketplace add bradautomates/claude-video` | Free* |
| [Baoyu YouTube Transcript](https://github.com/JimLiu/baoyu-skills) | Skill | Transcript in full sentences, with chapters and speakers | youtube, transcripts, summaries | `npx skills add JimLiu/baoyu-skills --skill baoyu-youtube-transcript` | Free |
| [YouTube Clipper](https://github.com/op7418/Youtube-clipper-skill) | Skill | Captioned clips from long videos | youtube, clips, subtitles | `npx skills add https://github.com/op7418/Youtube-clipper-skill` | Free |
| [YouTube Agent Skill](https://github.com/Jakeschincariol/youtube-agent-skill) | Skill | Script, title, retention and more for your channel | youtube, scripts, titles, retention | `git clone https://github.com/Jakeschincariol/youtube-agent-skill.git` | Free |

### Audio

| Name | Type | What it does | Good for | Install | Cost |
|---|---|---|---|---|---|
| [Earshot](https://github.com/Leonxlnx/earshot) | CLI | Sound effects from text | sound effects, games, video, ui | `pip install "earshot @ git+https://github.com/Leonxlnx/earshot"` | Free |
| [Real SFX](https://github.com/Leonxlnx/earshot) | Skill | Realistic soundtracks | video soundtracks, audio mixing | — | Free |

### Productivity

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

### Marketing

| Name | Type | What it does | Good for | Install | Cost |
|---|---|---|---|---|---|
| [Corey Haines Marketing Skills](https://github.com/coreyhaines31/marketingskills) | Skill | A pack of dozens of marketing skills | marketing, saas, seo, copywriting | `npx skills add coreyhaines31/marketingskills` | Free |
| [Marketing Psychology](https://github.com/coreyhaines31/marketingskills) | Skill | Psychology and biases applied to marketing | marketing, copywriting, pricing | `npx skills add https://github.com/coreyhaines31/marketingskills --skill marketing-psychology` | Free |
| [ASO Skills](https://github.com/appeeky/aso-skills) | Skill | ASO audits, keywords and store metadata | mobile apps, aso, app store | `npx skills add appeeky/aso-skills` | Free* |
| [OPC Skills](https://github.com/ReScienceLab/opc-skills) | Skill | SEO, demand research, domains and logos for solo founders | seo, solo founders, logos, research | `npx skills add ReScienceLab/opc-skills` | Free* |
| [Instagram Agent Skill](https://github.com/Jakeschincariol/instagram-agent-skill) | Skill | Instagram Reels, captions, carousels and profile plans | instagram, reels, social content | `/plugin marketplace add Jakeschincariol/instagram-agent-skill` | Free |
| [Social Media Research Skills](https://github.com/ScrapeCreators/social-media-research-skills) | Skill | Social media research: outliers, comments, ads, trends | social media, competitor research, ads | `npx skills add ScrapeCreators/social-media-research-skills` | Free* |
| [SEO Skills](https://github.com/Illyism/seo-skills) | Skill | SEO and AI-search workflows that change your repo | seo, search console, blog, geo | `npx skills add Illyism/seo-skills` | Free* |

### Complete kits

| Name | Type | What it does | Good for | Install | Cost |
|---|---|---|---|---|---|
| [ECC](https://github.com/affaan-m/ECC) | Plugin | A complete agent system | any project, full agent setup | `/plugin marketplace add https://github.com/affaan-m/ECC` | Free |

## Find by goal

| I want to… | Use |
|---|---|
| Audit the security of my code | [Cloudflare Security Audit](#security) |
| Build a new UI that does not look AI-made | [Taste Skill](#frontend) (more polished) or [Hallmark](#frontend) (faster) |
| Review and refine an existing UI | [Impeccable](#frontend) |
| Check a UI against best practices and accessibility | [Web Design Guidelines](#frontend) |
| Fluid, Apple-style animations and gestures | [Apple Design](#frontend) |
| Have the agent use current browser features instead of libraries | [Modern Web Guidance](#frontend) |
| A consistent look from the start | [Awesome DESIGN.md](#frontend) |
| Correct 3D code | [Three.js Skills](#frontend) |
| Have the agent test the app in a browser | [agent-browser](#testing) or [Playwright CLI](#testing) |
| Less unnecessary code | [Ponytail](#code-quality) |
| Have the agent use current library documentation | [Context7](#code-quality) |
| Clarify the request before the agent writes code | [Grilling](#workflow-and-engineering) or [Brainstorming](#workflow-and-engineering) |
| Write a ready-to-paste prompt for another AI tool | [Prompt Master](#workflow-and-engineering) |
| Have the agent follow an engineering process | [Superpowers](#workflow-and-engineering) (automatic) or [Matt Pocock Skills](#workflow-and-engineering) (on demand) |
| Create or improve my own skills | [Skill Creator](#workflow-and-engineering) |
| Understand a large codebase | [Graphify](#workflow-and-engineering) |
| Memory across sessions | [claude-mem](#workflow-and-engineering) |
| Discover new skills | [find-skills](#workflow-and-engineering) |
| Measure the quality of a chatbot, RAG app or agent I am building | [DeepEval](#ai-and-machine-learning) |
| Train, evaluate or publish models on Hugging Face | [Hugging Face Skills](#ai-and-machine-learning) |
| Make video with code | [Remotion Skills](#video) or [HyperFrames](#video) |
| A short film with a striking look | [Lemo-Opuscar](#video) |
| Cut clips from long videos | [Claude Shorts](#video) or [YouTube Clipper](#youtube) |
| Have the agent watch a video (frames and speech) | [Claude Video](#youtube) |
| Get the transcript of a YouTube video | [Baoyu YouTube Transcript](#youtube) |
| Script, title and retention for my channel | [YouTube Agent Skill](#youtube) |
| Sound effects from text | [Earshot](#audio) |
| Make a text sound less AI-written | [Humanizer](#productivity) |
| Have the agent work in my Obsidian vault | [Obsidian Skills](#productivity) |
| Read or create PDF, Word, PowerPoint and Excel files | [Document skills](#productivity) |
| Learn a topic over several weeks | [teach](#productivity) |
| Find out what people are saying about a topic right now | [last30days](#productivity) |
| Market my product | [Corey Haines Marketing Skills](#marketing) |

## Pick one, not both

Some skills solve the same problem. Running two at once duplicates instructions and wastes tokens.

| Problem | Options | How to choose |
|---|---|---|
| **UI design** | Taste Skill · Impeccable · Hallmark | **Taste**: the most detailed, but slower and more expensive. **Impeccable**: best for critiquing and refining. **Hallmark**: focused on generating new screens. **Web Design Guidelines** only reviews, so it pairs with any of them. |
| **Browser** | agent-browser · Playwright CLI | **agent-browser**: faster and cheaper. **Playwright CLI**: the official route if you already use Playwright in your tests. |
| **Engineering process** | Superpowers · Matt Pocock Skills | **Superpowers**: acts on its own in every session. **Matt Pocock**: commands you call when you want them. |
| **Clarifying the request before coding** | Grilling · Brainstorming | **Grilling**: a long, on-demand interview that records decisions in the repository. **Brainstorming**: automatic, ends in a spec and a plan. Already included in Superpowers. |
| **Memory across sessions** | claude-mem · ECC | ECC has its own memory. If you use ECC, skip claude-mem. |
| **Base for video** | Remotion · HyperFrames | **Remotion**: React, but companies above a certain size pay for a license. **HyperFrames**: HTML, no charge for companies. |
| **Clips for Shorts** | Claude Shorts · YouTube Clipper | **Claude Shorts**: scores the segments and works better for Portuguese-language content. **YouTube Clipper**: more widely used, but its instructions are in Chinese and its bilingual subtitles are Chinese–English. |

## By type

<!-- BYTYPE-START -->
**Skills (86):** [Cloudflare Security Audit](#security) · [Sentry Skills](#security) · [Impeccable](#frontend) · [Taste Skill](#frontend) · [Web Design Guidelines](#frontend) · [Apple Design](#frontend) · [Modern Web Guidance](#frontend) · [Hallmark](#frontend) · [Awesome DESIGN.md](#frontend) · [Image to Code](#frontend) · [Three.js Skills](#frontend) · [Expo Skills](#frontend) · [GSAP Skills](#frontend) · [antislop](#frontend) · [Vue Skills](#frontend) · [Anatomy](#frontend) · [Huashu Design](#frontend) · [MiniMax Skills](#frontend) · [Stageshow](#frontend) · [AI Website Cloner](#frontend) · [Interface Design](#frontend) · [Motion Design Skill](#frontend) · [SwiftUI Expert Skill](#frontend) · [Web Quality Skills](#frontend) · [Diagram Design](#frontend) · [Frontend Slides](#frontend) · [Cloudflare Skills](#backend) · [Supabase Agent Skills](#backend) · [MCP Apps Skills](#backend) · [Google Skills](#backend) · [WordPress Agent Skills](#backend) · [Browserbase Skills](#testing) · [.NET Agent Skills](#code-quality) · [improve](#code-quality) · [Matt Pocock Skills](#workflow-and-engineering) · [Grilling](#workflow-and-engineering) · [find-skills](#workflow-and-engineering) · [Brainstorming](#workflow-and-engineering) · [Skill Creator](#workflow-and-engineering) · [Prompt Master](#workflow-and-engineering) · [delegate-skills](#workflow-and-engineering) · [Blender Agent Skills](#workflow-and-engineering) · [Universal Modder](#workflow-and-engineering) · [Claude Code Game Studios](#workflow-and-engineering) · [BMad Method](#workflow-and-engineering) · [PR Lens](#workflow-and-engineering) · [DeepEval](#ai-and-machine-learning) · [Hugging Face Skills](#ai-and-machine-learning) · [Gemini API Skills](#ai-and-machine-learning) · [Remotion Skills](#video) · [HyperFrames](#video) · [Lemo-Opuscar](#video) · [FFmpeg Skill](#video) · [Claude Shorts](#video) · [Ghost Editor](#video) · [motion-video-kit](#video) · [Motion Skills](#video) · [Awesome Claude Video Skills](#video) · [Motion Graphics Skills](#video) · [Drama Skills](#video) · [Hypit](#video) · [brag](#video) · [Claude Video](#youtube) · [Baoyu YouTube Transcript](#youtube) · [YouTube Clipper](#youtube) · [YouTube Agent Skill](#youtube) · [Real SFX](#audio) · [Humanizer](#productivity) · [Obsidian Skills](#productivity) · [Document skills](#productivity) · [teach](#productivity) · [last30days](#productivity) · [obsidian-wiki](#productivity) · [Academic Research Skills](#productivity) · [i-have-adhd](#productivity) · [Nature Skills](#productivity) · [Guizang PPT Skill](#productivity) · [Education Agent Skills](#productivity) · [AnySearch](#productivity) · [Corey Haines Marketing Skills](#marketing) · [Marketing Psychology](#marketing) · [ASO Skills](#marketing) · [OPC Skills](#marketing) · [Instagram Agent Skill](#marketing) · [Social Media Research Skills](#marketing) · [SEO Skills](#marketing)

**MCP servers (11):** [Figma MCP Server Guide](#frontend) · [Argent](#testing) · [Context7](#code-quality) · [Microsoft Learn MCP](#code-quality) · [code-review-graph](#code-quality) · [Unreal Engine Skills](#workflow-and-engineering) · [Atlassian MCP Server](#workflow-and-engineering) · [Desktop Commander](#workflow-and-engineering) · [MemPalace](#workflow-and-engineering) · [Exa MCP Server](#productivity) · [kordoc](#productivity)

**Plugins (7):** [Stripe Plugin](#backend) · [Ponytail](#code-quality) · [Superpowers](#workflow-and-engineering) · [claude-mem](#workflow-and-engineering) · [Codex Plugin for Claude Code](#workflow-and-engineering) · [Knowledge Work Plugins](#productivity) · [ECC](#complete-kits)

**CLIs (13):** [BLA](#security) · [Playwright CLI](#testing) · [agent-browser](#testing) · [OpenCLI](#testing) · [Obscura](#testing) · [Graphify](#workflow-and-engineering) · [CLI-Anything](#workflow-and-engineering) · [OpenWiki](#workflow-and-engineering) · [Headroom](#workflow-and-engineering) · [iFixAi](#ai-and-machine-learning) · [explainroo](#video) · [Earshot](#audio) · [Google Workspace CLI (gws)](#productivity)

**Apps (2):** [herdr](#workflow-and-engineering) · [career-ops](#productivity)
<!-- BYTYPE-END -->

## Details

The full notes for each entry, by category, in the same order as the Catalog.

### Security details

<details>
<summary><b>Cloudflare Security Audit</b>: in-depth security audit</summary>

**Cost:** Free · **Works with:** Claude Code, Codex, Copilot and others

Turns the agent into a security auditor focused on exploitable flaws with real impact.

**What it does:** runs in six phases with isolated subagents (reconnaissance, bug hunting, validation, report, structured output and independent verification). It produces a schema-validated JSON report, and the findings are checked by an agent that took no part in the search, which reduces false positives.

**When to use:** for an in-depth security review of web apps, APIs, services, CLIs, libraries or daemons. Open the agent in the repository and ask for an audit. For a quick check before a release, a checklist skill is cheaper.

> [!CAUTION]
> Use it only on code and systems you own or are authorized to audit. Results are stored outside the project, in `~/security-audit-skill/<repo>/run-N`.

**Install** (add `--global` for all projects)

```bash
npx skills add https://github.com/cloudflare/security-audit-skill --skill security-audit
```

**Repository:** [cloudflare/security-audit-skill](https://github.com/cloudflare/security-audit-skill) · MIT

</details>

<details>
<summary><b>BLA</b>: harden your releases against AI reverse engineering</summary>

**Cost:** Free · **Works with:** Claude Code, Codex

An MCP server, CLI and skill that harden your own software builds against AI reverse-engineering agents.

**What it does:** finds your build output (dist folders, .asar, .wasm, .sqlite, native binaries), audits it, adds decoys and resource-exhaustion shields, then verifies the result. The skill gives the agent a four-stage loop: scan with `bla_lint`, plan decoys with `bla_weave_plan`, refactor fragile checks in your source, and verify with `bla_verify_weave`.

**When to use:** before shipping a release you own, when you want automated reverse-engineering agents to have a harder time with it. The skill refuses to help with software you do not own.

> [!WARNING]
> Runs code on your machine: the MCP server and CLI run through npx from the bla-agents package. `harden . --apply` overwrites recognized build output, so keep a backup or use `--restore` to put the originals back. The token-amplification figures in its README are the project's own modeled estimates, not recorded agent sessions. The repository is new (created in October 2026).

**Install**

```bash
npx -y bla-agents@3.10.11 harden . --dry-run   # preview, writes nothing
npx -y bla-agents@3.10.11 harden .
```

**Repository:** [qybaihe/bla](https://github.com/qybaihe/bla) · MIT

</details>

<details>
<summary><b>Sentry Skills</b>: security review, bug finding and PR workflows</summary>

**Cost:** Free · **Works with:** Claude Code, Cursor, Cline, GitHub Copilot and other Agent Skills hosts

The skills the Sentry team uses for development, including security review, bug finding and Django performance review.

**What it does:** security-review researches the codebase before it reports anything and lists only high confidence findings. find-bugs works through a fixed checklist on your branch diff. django-perf-review looks for N+1 queries, unbounded querysets and missing indexes. The pack also has skills for GitHub Actions security, commits, branch names, PR descriptions and scanning other skills for risky code.

**When to use:** when you ask for a security review, to find bugs in your branch, or to check Django performance. Some skills, such as brand-guidelines, apply Sentry's own conventions and are only useful if you follow them.

> [!WARNING]
> The security skills contain attack examples such as base64 exec payloads, curl piped to bash and reads of SSH or AWS credential files. They are there to teach the agent what to flag. The skill-scanner skill reads other skills' files to inspect them.

**Install**

```bash
npx skills add getsentry/skills
```

**Repository:** [getsentry/skills](https://github.com/getsentry/skills) · Apache-2.0

</details>

[↑ Back to top](#contents)

### Frontend details

<details>
<summary><b>Impeccable</b>: review and refine UI design</summary>

**Cost:** Free · **Works with:** Claude Code, Cursor, Codex, Gemini CLI and others

Gives the agent a designer's vocabulary and judgment to plan, review and refine interfaces.

**What it does:** covers typography, color, spacing, responsiveness and interactions, with more than 20 commands and a local detector for visual anti-patterns.

**When to use:** to polish or review an existing UI, or to plan a new one. Start with `/impeccable teach`, which sets up the project's design context.

**Commands:**

| Command | What it does |
|---|---|
| `shape` | Plans before code |
| `audit` · `critique` | Evaluate the UI |
| `polish` | Refines |
| `document` | Generates a DESIGN.md |
| `extract` | Pulls components and tokens into the design system |

**Install**

```bash
npx skills add pbakaus/impeccable
```

In Claude Code you can also use `/plugin marketplace add pbakaus/impeccable`.

**Repository:** [pbakaus/impeccable](https://github.com/pbakaus/impeccable) · Apache-2.0

</details>

<details>
<summary><b>Taste Skill</b>: premium UI that does not look AI-made</summary>

**Cost:** Free, no API key · **Works with:** Claude Code, Codex, Cursor, Gemini CLI, Windsurf, Copilot and others

An "anti-slop" skill that makes the agent deliver interfaces that look premium instead of generic.

**What it does:** reads the brief before designing and covers layout, typography, color, spacing and motion, with a final check before delivery. Works with any framework (React, Vue, Svelte and others).

**When to use:** for landing pages, portfolios and redesigns. It works best when the request includes references, "vibe" words and the target audience.

**Requirements:** Node 22+ and Chrome, Edge or Chromium

> [!NOTE]
> **Usage cost:** it is the most detailed of the three design skills (the SKILL.md has about 1,200 lines), so it is slower and more expensive. In an independent test it took 13 turns and US$ 2.28, against 2 turns and US$ 0.98 without the skill. See [Pick one, not both](#pick-one-not-both).

> [!WARNING]
> The default version (v2) is marked as experimental. For the original, install `design-taste-frontend-v1`.

**Install**

```bash
npx skills add https://github.com/Leonxlnx/taste-skill --skill "design-taste-frontend"
```

**Repository:** [Leonxlnx/taste-skill](https://github.com/Leonxlnx/taste-skill)

</details>

<details>
<summary><b>Web Design Guidelines</b>: review UI against best practices</summary>

**Cost:** Free · **Works with:** Claude Code, Codex, Cursor and others

Vercel's skill that reviews your interface code against its Web Interface Guidelines.

**What it does:** checks accessibility, UX, visual hierarchy, interactions and forms. On each review it downloads the latest version of the rules, reads the files you point to and reports problems as `file:line`.

**When to use:** before publishing a page, or when you ask "review my UI", "check accessibility" or "audit the design". If you do not name any files, it asks which ones to review.

**Pairs well with:** Impeccable or Taste. It only reviews and never designs, so one creates and the other checks.

> [!NOTE]
> Needs internet access, because it fetches the updated rules on every use.

**Install**

```bash
npx skills add https://github.com/vercel-labs/agent-skills --skill web-design-guidelines
```

**Repository:** [vercel-labs/agent-skills](https://github.com/vercel-labs/agent-skills) · MIT

</details>

<details>
<summary><b>Apple Design (Emil Kowalski)</b>: fluid, Apple-style web motion</summary>

**Cost:** Free · **Works with:** Claude Code, Codex, Cursor and others

Brings the interface and motion principles Apple presents at WWDC to the web.

**What it does:** based mainly on the talk "Designing Fluid Interfaces". Covers gesture-driven interfaces, spring animations that can be interrupted midway, velocity continuity and momentum when a drag is released, spatial consistency, translucent materials and depth, typography (optical size, letter spacing and line height) and support for reduced motion. Everything uses CSS, Pointer Events, `requestAnimationFrame` and libraries such as Motion/Framer Motion.

**When to use:** when building or reviewing a draggable sheet, swipe actions, gesture menus or any animation that should feel physical and natural.

**Pairs well with** other skills by the same author:
- `emil-design-eng`: the main one, about animation and design
- `animate`: creates an animation with the right curve and duration
- `review-animations` · `improve-animations`: audit the project's animations
- `pick-ui-library`: picks reliable libraries instead of reinventing components

> [!TIP]
> Called without a concrete question, it only replies that it is ready, so ask for the interaction you want right away. It is for the web: for native iPhone and Mac apps, use Apple HIG Skills.

**Install**

```bash
npx skills add https://github.com/emilkowalski/skills --skill apple-design
# or the whole pack:
npx skills@latest add emilkowalski/skills
```

**Repository:** [emilkowalski/skills](https://github.com/emilkowalski/skills) · MIT

</details>

<details>
<summary><b>Modern Web Guidance</b>: current native web APIs</summary>

**Cost:** Free · **Works with:** Claude Code, Codex, Cursor, Gemini CLI and others

A skill from the Chrome team that makes the agent use current browser features instead of libraries and workarounds.

**What it does:** before writing frontend HTML, CSS or JavaScript, the agent searches about 200 guides for the native API that solves the problem (`<dialog>`, popover, view transitions, container queries and others), with support in each browser and a fallback where support is missing. It ships with a `chrome-extensions` skill for Manifest V3 extensions and Chrome Web Store publishing.

**When to use:** when building web interfaces, so the agent does not reinvent what the browser already does or use an unsupported API. It acts while implementing; to review a finished UI, use Web Design Guidelines.

**Adoption:** about 108k installs on skills.sh and a new version every week. In Google's own published evaluations, Claude Code's success rate on frontend tasks rises from 54% to 93% with the skill.

**Requirements:** Node.js 22+

> [!WARNING]
> - **Telemetry is on by default:** it sends Google the agent name, the guides consulted and the searches made. To turn it off, set `DISABLE_TELEMETRY=1` or pass `--telemetry=false`.
> - On every use the skill runs `npx modern-web-guidance@latest`, which downloads the latest version of the package.
> - It describes itself as mandatory for every frontend HTML, CSS or JS task, so it loads on almost every request of that kind.

**Install** (Claude Code)

```
/plugin marketplace add GoogleChrome/modern-web-guidance
/plugin install modern-web-guidance@googlechrome
```

Other agents:

```bash
npx skills add GoogleChrome/modern-web-guidance
```

**Repository:** [GoogleChrome/modern-web-guidance](https://github.com/GoogleChrome/modern-web-guidance) · Apache-2.0

</details>

<details>
<summary><b>Hallmark</b>: generate UI that does not look AI-made</summary>

**Cost:** Free · **Works with:** Claude Code, Codex, Cursor, OpenCode

Stops the agent from generating interfaces that look "made by AI".

**What it does:** avoids generic layouts, colors and typography, and includes 50 ready-made themes.

**When to use:** when creating a new app or landing page, or with the `audit`, `redesign` and `study` commands. It focuses on generating new screens, while Impeccable focuses on critique and refinement. In most cases one of the two is enough.

**Install** (also updates)

```bash
npx skills add nutlope/hallmark
```

**Repository:** [Nutlope/hallmark](https://github.com/Nutlope/hallmark) · MIT

</details>

<details>
<summary><b>Awesome DESIGN.md</b>: ready-made design systems</summary>

**Cost:** Free · **Works with:** any agent that reads project files

A library of DESIGN.md files inspired by the look of well-known companies (Stripe, Linear, Vercel, Claude, Figma, IBM and others).

**What it does:** a DESIGN.md is a Markdown file at the project root with the design tokens (colors, typography, spacing) and the visual philosophy, which the agent follows when building interfaces. Swapping the file changes the style of the result without changing the prompt.

**When to use:** when you want a consistent, defined look from the start instead of letting the agent choose. Good for MVPs, dashboards and landing pages.

**How to use:**
1. Pick a style in the repository (or at getdesign.md).
2. Save it as `DESIGN.md` at the project root.
3. Ask the agent: *"build this page following DESIGN.md"*.

**Pairs well with:** Impeccable (`/impeccable document` generates a DESIGN.md for your own project) and Web Design Guidelines (to review the result).

> [!WARNING]
> Use it as a starting point and adapt it to your brand. Copying a real company's look in a public product can cause trademark problems.

**Install:** nothing to install, just copy the file.

**Repository:** [VoltAgent/awesome-design-md](https://github.com/VoltAgent/awesome-design-md)

</details>

<details>
<summary><b>Image to Code</b>: design image first, then code</summary>

**Cost:** Free (the image generator may be paid) · **Works with:** Codex and Claude Code

Generates an image of the design first and only then writes code that matches it.

**What it does:** before writing code, the agent generates an image of the page, analyzes it and implements the frontend keeping the layout, spacing, section order, typography and component style. This keeps the result from sliding into generic layouts.

**When to use:** for landing pages, hero sections and pages where visual fidelity matters more than speed.

**Pairs well with:** Taste Skill, by the same author.

> [!WARNING]
> Despite the name, it does **not** turn your screenshot into code: it generates the design first. Image generation is required. Without a generator available, it only describes the design and quality drops. It was written with Codex in mind, which already generates images. In Claude Code you need to connect a generator.

**Install**

```bash
npx skills add https://github.com/Leonxlnx/taste-skill --skill image-to-code
```

**Repository:** [Leonxlnx/taste-skill](https://github.com/Leonxlnx/taste-skill) (`skills/image-to-code-skill`) · MIT

</details>

<details>
<summary><b>Three.js Skills</b>: correct 3D code</summary>

**Cost:** Free

Accurate knowledge of the Three.js API so the agent stops inventing 3D code.

**What it does:** covers constructors, imports, patterns and performance, split by topic: fundamentals, loaders (GLTF, Draco), animation, shaders, post-processing and interaction.

**When to use:** in web projects with 3D scenes, models, shaders or effects.

**Install:** clone the repository and copy the `.claude/skills` folder into your project.

**Repository:** [CloudAI-X/threejs-skills](https://github.com/CloudAI-X/threejs-skills) · MIT

</details>

<details>
<summary><b>Expo Skills</b>: Expo and React Native, from code to EAS</summary>

**Cost:** Free* · **Works with:** Claude Code, Codex, Cursor, OpenCode, GitHub Copilot, Windsurf, Gemini and others

Expo's skills to build, publish, update and debug Expo and React Native apps.

**What it does:** skills for Expo Router, animations, native UI, data fetching, native modules, SDK upgrades and EAS (builds, stores, EAS Update, workflows). The EAS Update skill says to use `update:configure` instead of writing `updates.url` and `runtimeVersion` by hand, and explains when an OTA update is enough and when a new build is needed.

**When to use:** for any Expo or EAS task, such as building screens with Expo Router, setting up OTA updates, uploading to TestFlight or upgrading the SDK. The `expo-overview` skill is the entry point and points to the right skill.

> [!NOTE]
> - The service skills use EAS, which has a free plan with limits and paid plans. Each one opens with a cost notice. Local builds are free.
> - The plugin includes Expo's MCP server, which connects to an external address.

**Install**

```bash
npx skills@latest add expo/skills --skill '*'
```

In Claude Code you can also install the plugin:

```bash
claude plugin install expo@claude-plugins-official
```

**Repository:** [expo/skills](https://github.com/expo/skills) · MIT

</details>

<details>
<summary><b>GSAP Skills</b>: correct GSAP animation code</summary>

**Cost:** Free · **Works with:** Claude Code, Cursor, Codex, Copilot, Windsurf and others

GSAP's own skills for writing GSAP animations correctly.

**What it does:** eight skills cover the core API, timelines, ScrollTrigger, plugins, gsap.utils, React, Vue and Svelte, and performance. They set concrete rules, such as using transform aliases and autoAlpha, scoping selectors, cleaning up with gsap.context() and ctx.revert(), and using gsap.quickTo() for mouse followers. They also say every plugin installs from the public gsap npm package, so the agent does not create an .npmrc with an auth token.

**When to use:** when you ask for animation in React, Vue, Svelte or vanilla JS, scroll-driven effects, or SVG and text animation with GSAP.

> [!WARNING]
> When you ask for an animation library without naming one, the skills tell the agent to recommend GSAP. The repository's examples folder has a Nuxt project whose package.json runs a script on npm install. It is only an example and sits outside the skills folder.

**Install**

```bash
npx skills add https://github.com/greensock/gsap-skills
```

**Repository:** [greensock/gsap-skills](https://github.com/greensock/gsap-skills) · MIT

</details>

<details>
<summary><b>antislop</b>: filters generic AI output in UI, copy and code</summary>

**Cost:** Free · **Works with:** Claude Code, Codex, Cursor, Antigravity, Kimi Code, Cline and others

Seven skills that catch generic AI patterns in generated UI, user-facing text and code comments.

**What it does:** each rule gives the tell, why it reads as AI and the fix. The skills cover UI, copywriting, accessibility, mobile layout, code comments and extracting a design from a reference. The accessibility skill includes a contrast checker script. It needs a `DESIGN.md` for visual direction.

**When to use:** when the agent builds or reviews a page, writes product copy, or comments code, and you want the result to look made by a person.

> [!WARNING]
> The accessibility and pixel skills run local Python scripts, and the Claude plugin adds a local contrast MCP server that runs on your machine. It overlaps with Hallmark and Taste Skill on UI.

**Install**

```bash
npx skills add miqdadbadjuber/anti-slop
```

**Repository:** [miqdadbadjuber/anti-slop](https://github.com/miqdadbadjuber/anti-slop) · MIT

</details>

<details>
<summary><b>Vue Skills</b>: Vue 3 best practices, debugging and testing</summary>

**Cost:** Free · **Works with:** Claude Code and other agents supported by the skills CLI

A set of eight skills that keep the agent to current Vue 3 patterns.

**What it does:** covers Composition API and `<script setup>` with TypeScript, Vue Router 4, Pinia, Options API, JSX, Vitest and Vue Test Utils, and composables that accept `MaybeRef` inputs. `vue-debug-guides` maps symptoms, such as refs not updating or hydration errors, to the matching fix. The authors keep a rule only if the model fails without it in their evals.

**When to use:** for any Vue or Nuxt task. If the skill does not trigger, start the prompt with `use vue skill`.

> [!WARNING]
> The README calls this an early experiment and says some skills may be incomplete because of hallucinations.

**Install**

```bash
npx skills add vuejs-ai/skills
```

**Repository:** [vuejs-ai/skills](https://github.com/vuejs-ai/skills) · MIT

</details>

<details>
<summary><b>Figma MCP Server Guide</b>: Figma skills and MCP server for agents</summary>

**Cost:** Free* (rate limits by Figma seat; writing to the canvas is free in beta and planned to become usage-based paid) · **Works with:** Claude Code, Cursor, VS Code

Figma's official plugin: the Figma MCP server plus skills for common design and code workflows.

**What it does:** lets the agent read design context, variables and components from Figma, generate code from selected frames, map components with Code Connect, and write to the canvas. The skills cover building screens and design system libraries, diagrams, FigJam, Slides, motion and design system rules.

**When to use:** when you turn Figma designs into code, or build and update Figma files from your codebase.

> [!WARNING]
> Requires a Figma account. Starter plans and View or Collab seats are limited to 6 tool calls per month, and paid seats have per minute rate limits. The server is remote and hosted by Figma, and the write tools run JavaScript inside your Figma files. The skills are in beta.

**Install**

```bash
claude plugin install figma@claude-plugins-official
# or add only the MCP server
claude mcp add --transport http figma https://mcp.figma.com/mcp
```

**Repository:** [figma/mcp-server-guide](https://github.com/figma/mcp-server-guide)

</details>

<details>
<summary><b>Anatomy</b>: interactive isometric figures that explain an idea</summary>

**Cost:** Free · **Works with:** Claude Code, Antigravity, OpenCode, Codex, MiniMax Code

A skill that explains a technical idea by building it as a detailed, interactive isometric figure.

**What it does:** invents a physical object whose working matches the concept, such as a pin-tumbler lock for a cache key. It builds it from many small shaded SVG parts, with optional WebGL shaders and a 3D mode (beta). The figure sits in a framed card with a live readout driven by the same model that moves the parts. It can also print the figure as an A4 PDF. Eight complete examples ship with it.

**When to use:** when you need an illustration for docs, a blog post or a landing page that shows how a system, algorithm or component works. In Claude Code, run `/anatomy` followed by what to explain.

> [!WARNING]
> Runs Node.js scripts on your machine (Node 20.10 or later) and uses Chrome or Chromium for its checks. It publishes to the community gallery only when you ask. The CLI copies the whole repository, about 10 MB with examples. The repository is fairly new (created in October 2026).

**Install**

```bash
npx skills add wheresryan22/anatomy -g
```

**Repository:** [wheresryan22/anatomy](https://github.com/wheresryan22/anatomy) · MIT

</details>

<details>
<summary><b>Huashu Design</b>: prototypes, decks and animations from three design options</summary>

**Cost:** Free* · **Works with:** Claude Code, Cursor, Codex, OpenClaw and Hermes

An HTML-based design skill that produces web pages, app prototypes, decks, infographics and animations, and always shows three design directions before building.

**What it does:** before any new design it drafts three real directions for you to pick from, drawn from a library of 92 styles with sample images. It then builds the chosen one, takes screenshots, reviews them and revises. It covers web pages, iOS and WeChat mini program prototypes, App Store images, Xiaohongshu posts, editable PPTX decks and animations exported to MP4 or GIF.

**When to use:** when you ask for a prototype, a slide deck, an animation, or a design that should not look AI-made. Compare it with Hallmark, which focuses on UI only.

> [!WARNING]
> The skill instructions and most of the README are in Chinese. It runs Python scripts on your machine (screenshots, linting, image helpers). Filling pages with real images needs an image-generation tool: the agent's own, a local Codex, or an image API key you supply, which may cost money.

**Install**

```bash
npx skills add alchaincyf/huashu-design
```

**Repository:** [alchaincyf/huashu-design](https://github.com/alchaincyf/huashu-design) · MIT

</details>

<details>
<summary><b>MiniMax Skills</b>: frontend, mobile, shader and Office document skills</summary>

**Cost:** Free* · **Works with:** Claude Code, Cursor, Codex and OpenCode

MiniMax's skill pack for frontend, fullstack, Android, iOS, Flutter, React Native and shader work, plus PDF, Word, Excel and PowerPoint files.

**What it does:** each skill gives the agent a workflow and reference files for one area. `minimax-xlsx` unpacks a workbook, edits the XML and repacks it without losing formatting, `minimax-pdf` builds, fills or restyles PDFs, and `pptx-generator` builds decks with PptxGenJS. Others cover Material Design 3 on Android, UIKit and SwiftUI on iOS, and GLSL ray marching and SDF effects.

**When to use:** for a mobile app, a shader or a formatted document. For plain Office files alone, compare it with Document skills.

> [!WARNING]
> The repository calls itself Beta. Skills that generate images, video, music or speech, or analyze images, call the MiniMax API and need an account there. Skills run scripts on your machine (Python, Node and .NET). The React Native testing guide mentions installing Maestro with a curl-to-bash installer, so check that command before letting the agent run it.

**Install**

```bash
claude plugin marketplace add https://github.com/MiniMax-AI/skills
claude plugin install minimax-skills
```

**Repository:** [MiniMax-AI/skills](https://github.com/MiniMax-AI/skills) · MIT

</details>

<details>
<summary><b>Stageshow</b>: faux product UI and cursor demos</summary>

**Cost:** Free · **Works with:** coding agents supported by the skills CLI

A skill for making believable mock product UI, as stills or short animations, in React and plain CSS.

**What it does:** guides the agent through planning the frame, picking a look and fidelity, and building from a kit of parts and gold examples. It covers browser and app windows, dashboards, phones, terminals, bento grids and cursor walkthroughs. Included scripts film the result so the agent can check its own work.

**When to use:** for a hero or feature-card illustration, a mocked app screen, or an animated cursor demo for a marketing page or docs.

> [!WARNING]
> The filming scripts run Node.js on your machine. The repository was created in late 2026 and has no license listed.

**Install**

```bash
npx skills add benjitaylor/skills --skill stageshow
```

**Repository:** [benjitaylor/skills](https://github.com/benjitaylor/skills)

</details>

<details>
<summary><b>AI Website Cloner</b>: rebuild a website as a Next.js app</summary>

**Cost:** Free · **Works with:** Claude Code, Codex, Cursor, OpenCode

A Next.js template with a `/clone-website` skill that recreates a web page from its URL as editable code.

**What it does:** the skill maps source URLs to local routes, inspects the page at desktop and mobile widths, extracts the real fonts, images and SVGs, builds the components, then compares source and result at matched sizes and states. It has extra guidance for Framer and animated sites.

**When to use:** to migrate a site you own from WordPress, Webflow or Squarespace, to recover a site whose source code is lost, or to study how a layout is built.

> [!WARNING]
> This is a full project template, not a single skill, and it needs Node.js 24 or newer and an agent with browser access. The authors say it must not be used for phishing or impersonation, and logos, brand assets and copy still belong to their owners.

**Install**

```bash
git clone https://github.com/JCodesMore/ai-website-cloner-template
npm run check
```

**Repository:** [JCodesMore/ai-website-cloner-template](https://github.com/JCodesMore/ai-website-cloner-template) · MIT

</details>

<details>
<summary><b>Interface Design</b>: consistent product UI with saved design decisions</summary>

**Cost:** Free · **Works with:** Claude Code, Codex

A skill for designing dashboards, admin panels and app screens that keeps spacing, depth and tokens consistent across sessions.

**What it does:** asks who the user is and what they must do, explores the product's domain, then builds the UI. It saves the chosen system to `.interface-design/system.md` and reloads it next time. With the plugin install it adds `design-review` and `design-deslop` commands for a strict craft review and a diff-scoped cleanup of generic UI.

**When to use:** when you build or audit product interfaces such as dashboards, settings pages and data tools. It is not meant for landing pages or marketing sites.

**Pairs well with:** Impeccable overlaps on UI review. This one focuses on remembering decisions across sessions.

**Install**

```bash
npx skills add https://github.com/dammyjay93/interface-design --skill interface-design
```

**Repository:** [Dammyjay93/interface-design](https://github.com/Dammyjay93/interface-design) · MIT

</details>

<details>
<summary><b>Motion Design Skill</b>: timing, easing and choreography for UI animation</summary>

**Cost:** Free · **Works with:** Claude Code, Cursor, Codex, GitHub Copilot and other agents supported by skills.sh

A LottieFiles skill that makes the agent choose timing, easing and emotional intent before it writes animation code.

**What it does:** gives an 8-step checklist, four motion personalities (Playful, Premium, Corporate, Energetic), duration and easing tables, property selection, and recipes for entrances, state feedback, ambient motion and multi-element sequences. It works with CSS, Framer Motion, GSAP, Lottie or any other system.

**When to use:** when you build or review UI animations, micro-interactions, loading, success or error states, or scroll effects.

> [!WARNING]
> The skill may suggest once that you connect LottieFiles' own Creator MCP server if you ask for a rendered file such as MP4, GIF or dotLottie. That server is optional and separate from this skill.

**Install**

```bash
npx skills add LottieFiles/motion-design-skill
```

**Repository:** [LottieFiles/motion-design-skill](https://github.com/LottieFiles/motion-design-skill) · MIT

</details>

<details>
<summary><b>SwiftUI Expert Skill</b>: SwiftUI best practices and API migration</summary>

**Cost:** Free · **Works with:** Claude Code, Codex, Cursor and other tools that read SKILL.md

A skill that guides an agent through writing, reviewing and refactoring SwiftUI code for iOS and macOS.

**What it does:** covers state and `@Observable` data flow, view composition, lists, navigation and sheets, animation, Swift Charts, accessibility and Liquid Glass. It flags deprecated APIs against a lookup file. Reference files load only for the topic at hand. It can also record and analyze Instruments traces with bundled Python scripts.

**When to use:** when you write, review or migrate SwiftUI code, or when a screen has slow scrolling, hangs or too many view updates.

> [!WARNING]
> The trace recording and analysis workflow runs Python scripts on your machine and calls Xcode's `xctrace`, so it only applies to macOS with Xcode. For performance problems the skill also suggests the author's own free Mac app, RocketTrace.

**Install**

```bash
npx skills@latest add https://github.com/avdlee/swiftui-agent-skill --skill swiftui-expert-skill
```

**Repository:** [AvdLee/SwiftUI-Agent-Skill](https://github.com/AvdLee/SwiftUI-Agent-Skill) · MIT

</details>

<details>
<summary><b>Web Quality Skills</b>: Lighthouse, Core Web Vitals, a11y and SEO</summary>

**Cost:** Free · **Works with:** Claude Code, Codex, Cursor, OpenCode and Gemini CLI

An unofficial set of skills by Addy Osmani that has the agent measure a page first and then fix what the measurements show.

**What it does:** six skills cover a full web quality audit, performance, Core Web Vitals (LCP, INP, CLS), WCAG 2.2 accessibility, SEO and best practices. They keep field data, lab traces and static source inspection separate, and say when a finding is only a hypothesis. With Chrome DevTools MCP they use live Lighthouse audits and performance traces, and otherwise fall back to the Lighthouse CLI.

**When to use:** when you ask to audit a site, speed it up, fix LCP or CLS, improve accessibility or prepare pages for search.

> [!WARNING]
> The full audit skill ships a shell script, `analyze.sh`, that runs on your machine. Chrome DevTools MCP is optional and installed separately. The project says it is unofficial.

**Install**

```bash
npx skills add addyosmani/web-quality-skills
```

**Repository:** [addyosmani/web-quality-skills](https://github.com/addyosmani/web-quality-skills) · MIT

</details>

<details>
<summary><b>Diagram Design</b>: branded diagrams as HTML and SVG</summary>

**Cost:** Free · **Works with:** Claude Code, Codex, GitHub Copilot, Cursor, Factory Droid, Qoder, Pi and other Agent Skills hosts

A skill that draws diagrams as one self-contained HTML file with inline SVG, in your own brand colors and fonts.

**What it does:** picks one of 54 diagram types (architecture, flowchart, sequence, ER, Gantt, Sankey and more), states its plan and writes a single `.html` file. It can take your palette and fonts from a website, redraw draw.io, Mermaid, Excalidraw and PlantUML files, and export SVG and PNG.

**When to use:** when you ask for an architecture diagram, a quadrant, a sequence of an API call or a timeline, or want to restyle an existing diagram file. On the first diagram in a project it asks whether to customize the style guide.

> [!WARNING]
> The import and export commands run helper scripts on your machine. The repository also contains test fixtures with adversarial text, used only by its own tests.

**Install**

```bash
npx skills add cathrynlavery/diagram-design
```

**Repository:** [cathrynlavery/diagram-design](https://github.com/cathrynlavery/diagram-design) · MIT

</details>

<details>
<summary><b>Frontend Slides</b>: HTML slide decks and PowerPoint conversion</summary>

**Cost:** Free · **Works with:** Claude Code (plugin); Codex, Kimi Code, OpenCode and Gemini CLI can follow the same SKILL.md

A skill that creates single-file HTML presentations, from scratch or from an existing PowerPoint.

**What it does:** asks about your content and whether the deck is for reading or for speaking, then generates three visual style previews so you can pick one. It builds the deck on a fixed 16:9 stage with inline CSS and JS and no dependencies, and can extract text and images from a .pptx file to rebuild it for the web. It ships style presets and an optional bold template pack.

**When to use:** when you need a pitch deck, a talk or a converted PowerPoint, and you would rather choose a look from previews than describe it in words.

> [!NOTE]
> The other agents listed read SKILL.md directly. The plugin commands only exist in Claude Code.

**Install**

```bash
/plugin marketplace add https://github.com/zarazhangrui/frontend-slides
/plugin install frontend-slides@frontend-slides
```

**Repository:** [zarazhangrui/frontend-slides](https://github.com/zarazhangrui/frontend-slides) · MIT

</details>

[↑ Back to top](#contents)

### Backend details

<details>
<summary><b>Cloudflare Skills</b>: build and run apps on Cloudflare</summary>

**Cost:** Free* · **Works with:** Claude Code, Codex, Cursor, VS Code/GitHub Copilot, OpenCode

Cloudflare's official skills for building apps on Workers, the Agents SDK and the rest of the platform.

**What it does:** helps the agent pick Cloudflare products for what you describe and choose between the `cf` CLI and Wrangler for each project. Covers Workers, Durable Objects, Turnstile, Cloudflare One and others. It tells the agent to check the current documentation before quoting limits or API fields, and to use `--dry-run` before commands that change resources.

**When to use:** when starting or maintaining a project on Cloudflare, investigating a 52x or 1xxx error page, or when an agent needs to reach a URL protected by Cloudflare Access with a service token.

> [!NOTE]
> The plugin includes Cloudflare's official MCP server, which connects to an external address. The skills are free, but the platform's products have their own pricing.

**Install**

```bash
npx skills add https://github.com/cloudflare/skills
```

In Claude Code you can also use the plugin marketplace:

```
/plugin marketplace add cloudflare/skills
/plugin install cloudflare@cloudflare
```

**Repository:** [cloudflare/skills](https://github.com/cloudflare/skills) · Apache-2.0

</details>

<details>
<summary><b>Supabase Agent Skills</b>: Auth, RLS and Postgres on Supabase</summary>

**Cost:** Free · **Works with:** Claude Code, GitHub Copilot, Cursor, Cline and others

Supabase's skills for working with Auth, RLS, Edge Functions and Postgres without falling into security traps.

**What it does:** the `supabase` skill tells the agent to check the changelog and current documentation before implementing, verify each fix with a test query and follow a security checklist. The checklist includes not using `user_metadata` in authorization decisions, enabling RLS on exposed tables and creating views with `security_invoker`. `supabase-postgres-best-practices` adds rules on indexes, connections, locking and RLS, with examples of wrong and right SQL.

**When to use:** when working with any Supabase product, debugging login, sessions, JWT or RLS, writing migrations or investigating slow queries.

> [!NOTE]
> The plugin includes Supabase's MCP server, which connects to an external address.

**Install**

```bash
npx skills add supabase/agent-skills
```

**Repository:** [supabase/agent-skills](https://github.com/supabase/agent-skills) · MIT

</details>

<details>
<summary><b>MCP Apps Skills</b>: build interactive UIs for MCP tools</summary>

**Cost:** Free · **Works with:** Claude Code, and other agents that support Agent Skills (manual install)

Official skills from the MCP Apps project that help the agent build MCP servers whose tools show interactive interfaces inside the chat.

**What it does:** four skills. `create-mcp-app` scaffolds a new MCP App, `add-app-to-server` adds a UI to the tools of an existing MCP server, `convert-web-app` turns a web app into a hybrid web and MCP App, and `migrate-oai-app` ports an OpenAI App to MCP Apps. They have the agent clone the SDK for reference and add dependencies with npm.

**When to use:** when you ask "Create an MCP App", "Add UI to my MCP server" or "Migrate from OpenAI Apps SDK".

> [!WARNING]
> The skills run `git clone` and `npm install` on your machine while they work. The repository's own `package.json` has a Docker test script that pipes a download into `sh`, but it is a developer script that is not part of the plugin. Other agents need a manual install, described in the repository's agent skills guide.

**Install**

```bash
/plugin marketplace add modelcontextprotocol/ext-apps
/plugin install mcp-apps@modelcontextprotocol-ext-apps
```

**Repository:** [modelcontextprotocol/ext-apps](https://github.com/modelcontextprotocol/ext-apps)

</details>

<details>
<summary><b>Stripe Plugin</b>: skills and MCP for Stripe integrations</summary>

**Cost:** Free* (needs a Stripe account) · **Works with:** Claude Code, Codex, Cursor, Grok Build, Gemini

Stripe's official plugin and skills for building payments, billing, Connect and tax integrations with current API guidance.

**What it does:** `stripe-best-practices` routes each task (one-time payments, subscriptions, Connect, tax, Treasury) to the right Stripe API and applies rules such as never passing `payment_method_types` and always setting up webhooks. Other skills cover Stripe Apps, the docs, implementation planning, and the Stripe CLI projects flow. The plugin also connects to Stripe's hosted MCP server.

**When to use:** when planning, building, testing or reviewing a Stripe integration, such as accepting payments, setting up subscriptions or collecting sales tax.

> [!WARNING]
> Requires an account on Stripe. The plugin connects the agent to Stripe's hosted MCP server and includes hooks for Claude Code. Some skills tell the agent to install the Stripe CLI with a download piped into `sh`, so review that command before you run it. Use sandbox keys with limited permissions while developing.

**Install**

```bash
claude plugin install stripe@claude-plugins-official
```

**Repository:** [stripe/ai](https://github.com/stripe/ai) · MIT

</details>

<details>
<summary><b>Google Skills</b>: official skills for Google Cloud and more</summary>

**Cost:** Free* (the skills are free; Google Cloud resources they create are billed by Google) · **Works with:** Claude Code, Gemini CLI, Antigravity and other agents supported by the skills CLI

Google's official pack of agent skills for its products, mostly Google Cloud.

**What it does:** covers Cloud areas such as IAM and onboarding, BigQuery, AlloyDB, GKE, API Gateway, CI/CD, security and the Well-Architected Framework pillars, plus Ads, Analytics, Gemini and Genkit. Skills have step-by-step workflows and use `gcloud`.

**When to use:** when you build, secure, migrate or troubleshoot something on Google Cloud, or review a workload for cost or security.

> [!WARNING]
> The skills run `gcloud`, REST and MCP commands that can create or change real cloud resources in your project, so review them before approving. The Filestore NFS browser skill ships a script that runs a base64 encoded command on a jump host. Some Genkit skills document installing the Genkit CLI with `curl | bash`. Install only the skills you need.

**Install**

```bash
npx skills add google/skills
```

**Repository:** [google/skills](https://github.com/google/skills) · Apache-2.0

</details>

<details>
<summary><b>WordPress Agent Skills</b>: blocks, themes, plugins and tooling</summary>

**Cost:** Free · **Works with:** Claude Code, Codex, Cursor, VS Code with GitHub Copilot and Antigravity

Skills from the WordPress organization that teach agents current WordPress development procedures.

**What it does:** covers Gutenberg blocks, block themes and `theme.json`, plugin architecture and security, the REST API, the Interactivity API, WP-CLI, performance profiling, PHPStan, Playground Blueprints, `wp-env` and the Plugin Directory guidelines. A router skill and a project triage skill pick the right workflow. You can install only the skills you need.

**When to use:** when you build or review a WordPress plugin, theme or block, or prepare a plugin for the WordPress.org directory.

> [!WARNING]
> Limited to WordPress work and targets WordPress 7.0+ and PHP 7.4+. The maintainers say the skills were generated with GPT-5.2 Codex from official documentation, then reviewed by contributors. Some skills run local commands such as WP-CLI, Playground CLI and Plugin Check.

**Install**

```bash
npx skills add WordPress/agent-skills --skill wp-plugin-development
npx skills add WordPress/agent-skills --list
```

**Repository:** [WordPress/agent-skills](https://github.com/WordPress/agent-skills)

</details>

[↑ Back to top](#contents)

### Testing details

> [!TIP]
> **agent-browser** and **Playwright CLI** do almost the same job. Pick one.

<details>
<summary><b>Playwright CLI</b>: the agent drives a browser to test</summary>

**Cost:** Free · **Works with:** Claude Code, GitHub Copilot, Cursor and others

Microsoft's official skill for the agent to control a real browser.

**What it does:** teaches the agent to use `playwright-cli` to open pages, click, fill in forms, take screenshots, read the console and network requests, and run Playwright code directly on the page. The accessibility tree is saved to disk and the agent receives only a summary, which uses far fewer tokens than the Playwright MCP.

**When to use:** for the agent to test what it just built (flows, forms, validation), reproduce bugs, check the UI visually or automate tasks on websites.

**Requirements:** Node and a browser installed by Playwright (`npx playwright install chromium`)

> [!NOTE]
> **CLI vs MCP:** both do the same thing, but Microsoft built the CLI for coding agents because it is cheaper to run. Use only one.

**Install** (in the current project)

```bash
npm install -g @playwright/cli
playwright-cli install --skills
# alternative:
npx skills add https://github.com/microsoft/playwright-cli --skill playwright-cli
```

**Repository:** [microsoft/playwright-cli](https://github.com/microsoft/playwright-cli)

</details>

<details>
<summary><b>agent-browser</b>: fast browser control, written in Rust</summary>

**Cost:** Free and local (cloud integrations are paid and optional) · **Works with:** Claude Code, Codex, Cursor and any agent that reads SKILL.md

Vercel's CLI, written in Rust, for the agent to control a real Chrome. It is the most installed skill on skills.sh.

**What it does:** opens pages, clicks, fills in forms, extracts text and data, takes screenshots and waits for elements. Instead of reading raw HTML, the agent gets a snapshot of the accessibility tree with short references for each element (`@e1`, `@e2`...) and uses them to interact, spending about 200 to 400 tokens per page. It does not depend on Playwright or Puppeteer.

**When to use:** to test end-to-end flows on a running site, automate multi-step web tasks or extract data from pages behind your own login.

**Compared with Playwright CLI:** faster and cheaper. Prefer Playwright CLI if you already use Playwright in your tests.

> [!NOTE]
> The installed skill is only a pointer. The instructions come from the CLI itself (`agent-browser skills get core`), so they always match the installed version. The Vercel Sandbox and AWS AgentCore integrations are paid.

**Install** (downloads Chrome the first time)

```bash
npm i -g agent-browser && agent-browser install
npx skills add vercel-labs/agent-browser
# on a Mac you can also use:
brew install agent-browser
```

**Repository:** [vercel-labs/agent-browser](https://github.com/vercel-labs/agent-browser) · Apache-2.0

</details>

<details>
<summary><b>OpenCLI</b>: browser automation CLI for your logged-in Chrome</summary>

**Cost:** Free · **Works with:** Claude Code, Cursor and other agents that support skills or MCP

A CLI that lets a coding agent drive your own Chrome session and call ready-made adapters for 170+ sites.

**What it does:** exposes `opencli browser` commands to open pages, read the page state, click, fill forms, extract data, take screenshots and capture network requests. Results come back as JSON. It also ships adapters for many sites and skills for browsing, writing new adapters and fixing broken ones.

**When to use:** when the agent has to work on a site where you are already logged in, or when you want a stable command for a site instead of scraping it each time.

> [!WARNING]
> Runs code on your machine: a CLI, a local daemon and a Browser Bridge extension for Chrome. The agent acts through your logged-in browser, so it can read pages and perform actions as you. The `eval` command runs JavaScript in the page, and adapter tests can perform real writes. The npm package runs postinstall scripts (postinstall.js and fetch-adapters.js) when installed. Needs Node.js 20.18.1 or newer.

**Install**

```bash
npm install -g @jackwener/opencli
npx skills add jackwener/opencli
opencli doctor   # checks the connection to Chrome
```

**Repository:** [jackwener/OpenCLI](https://github.com/jackwener/OpenCLI) · Apache-2.0

</details>

<details>
<summary><b>Argent</b>: drive, test and profile apps from your agent</summary>

**Cost:** Free · **Works with:** Claude Code, Codex, Cursor

An MCP and CLI toolkit that lets your coding agent tap through iOS, Android, web, macOS and TV apps and inspect them.

**What it does:** taps, swipes, types and takes screenshots on simulators, emulators and real devices. It records and replays end-to-end tests, compares screenshots with a stored baseline, reads logs and component trees, and profiles React Native and native apps with Hermes, Instruments and Perfetto. It includes skills for e2e recording, UI testing, profiling and the React Native Metro debugger.

**When to use:** when you want the agent to check that a change works in the running app, reproduce a bug, or find a performance problem. You can also ask your agent "What can Argent do?" for the tool list.

> [!WARNING]
> This tool runs code on your machine: a local tool server, native helper binaries and an npm preinstall script. It controls simulators and devices, and for physical iPhones it can use your macOS login keychain to sign the test runner and will ask for your login password. Some bundled binaries are proprietary and licensed only for use with this project. Telemetry is on by default; turn it off with `argent telemetry disable`.

**Install**

```bash
npx argent@latest init
```

**Repository:** [software-mansion/argent](https://github.com/software-mansion/argent) · Apache-2.0

</details>

<details>
<summary><b>Browserbase Skills</b>: browser automation, UI tests and web research</summary>

**Cost:** Free* · **Works with:** Claude Code and other agents supported by the skills CLI

Browserbase's official pack of 21 skills that drive a browser through the `browse` CLI, locally or on Browserbase's cloud.

**What it does:** `browser` navigates, snapshots and fills pages. `ui-test` tests git diffs adversarially with parallel sub-agents. `browser-trace` records DevTools traces. `fetch` and `search` work without a browser session. `autobrowse` improves a browsing task over repeated runs. Other skills cover cookie sync, serverless functions, migration from browser-use and company research.

**When to use:** for testing a local or deployed UI, scraping or filling forms on JavaScript-heavy or bot-protected sites, or debugging a failed browser run.

> [!WARNING]
> Remote sessions, `fetch` and `search` need an account on Browserbase and an API key. Local mode is free. The skills install and run the `browse` CLI on your machine. `cookie-sync` copies cookies from your local Chrome to a Browserbase context, so sign-in state leaves your computer. The repository has no license listed in its metadata.

**Install**

```bash
npx skills add browserbase/skills
```

**Repository:** [browserbase/skills](https://github.com/browserbase/skills)

</details>

<details>
<summary><b>Obscura</b>: headless browser for agents, built in Rust</summary>

**Cost:** Free · **Works with:** Claude Code, Codex and any client that speaks MCP or the Chrome DevTools Protocol

A headless browser engine in Rust that runs JavaScript with V8, so an agent can load pages without launching Chromium.

**What it does:** fetches pages and dumps text, evaluates JavaScript, takes screenshots and exports PDFs. It runs a DevTools Protocol server for Puppeteer and Playwright, an MCP server over stdio or HTTP, and a parallel scrape command. A stealth build adds a consistent browser fingerprint and tracker blocking. The skill tells the agent which build and mode to use.

**When to use:** when the agent needs to read JavaScript pages, scrape many URLs or test rendering without installing Chrome.

> [!WARNING]
> It runs a binary on your machine and can serve a DevTools endpoint, so bind it to loopback and set a token. Private network addresses are blocked unless you pass a flag. Its rendering is not a full Chrome build, and the stealth mode may break the terms of the sites you scrape.

**Install**

```bash
git clone https://github.com/h4ckf0r0day/obscura.git
CARGO_INCREMENTAL=0 CARGO_BUILD_JOBS=2 cargo build --release -p obscura-cli --bins --features render
```

**Repository:** [h4ckf0r0day/obscura](https://github.com/h4ckf0r0day/obscura) · Apache-2.0

</details>

[↑ Back to top](#contents)

### Code quality details

<details>
<summary><b>Ponytail</b>: less unnecessary code</summary>

**Cost:** Free · **Works with:** Claude Code, Codex, Cursor, OpenCode, Gemini and others

Makes the agent write the minimum code needed.

**What it does:** prefers what already exists (native HTML, the standard library, the project's dependencies) while keeping validation, error handling, security and accessibility. Shortcuts are marked with a `ponytail:` comment.

**When to use:** when the agent creates unnecessary abstractions, classes and libraries, or to save tokens and time.

**Commands:**

| Command | What it does |
|---|---|
| `/ponytail` | Turns it on (`/ponytail off` turns it off) |
| `/ponytail-review` · `/ponytail-audit` | Point out what to cut |
| `/ponytail-debt` | Lists pending shortcuts |
| `/ponytail-help` | Help |

**Evidence:** the author says code shrinks by about 54%. An independent JetBrains test measured about 15% less code and 10% lower cost, with larger gains where the agent would otherwise overbuild.

**Install** (Claude Code, needs Node on the PATH)

```
/plugin marketplace add DietrichGebert/ponytail
/plugin install ponytail@ponytail
```

**Repository:** [DietrichGebert/ponytail](https://github.com/DietrichGebert/ponytail) · MIT

</details>

<details>
<summary><b>Context7</b>: current library docs, no invented APIs</summary>

**Cost:** Free (account required; signing in raises the limits) · **Works with:** Claude Code, Cursor, OpenCode and any agent with a terminal or MCP

Fetches the current documentation of a library before the agent writes code, so it does not invent APIs or use old versions.

**What it does:** when you use a library, the agent looks up its current documentation in an index hosted by Upstash instead of relying on what it learned in training. It works in two ways:

| Mode | How it works |
|---|---|
| **Skill + CLI** (`ctx7`) | The agent runs `ctx7 library` and `ctx7 docs` in the terminal. No MCP needed. |
| **MCP server** | The agent calls the Context7 tools directly |

You can name the exact library in the request, such as *"use context7 with /vercel/next.js for the app router"*. `ctx7` also searches, installs and generates skills (`ctx7 skills search`, `ctx7 skills suggest`).

**When to use:** in projects with fast-moving libraries, or when upgrading to a version newer than the model's knowledge.

**Evidence:** in an independent test with an SDK version newer than the model, Claude Code got 0 of 9 attempts right without Context7 and 7 of 9 with it.

**MCP or CLI?** Both use little context. Use the MCP where the agent supports MCP, and the skill with the CLI in any agent that has a terminal.

> [!WARNING]
> - Setup signs in to your Context7 account and creates an API key.
> - Your queries go to Context7's servers, so avoid pasting confidential code into requests.
> - Copies of the repository exist under other accounts. Use the one from `upstash`.

**Install** (Claude Code; choose CLI or MCP, and `--cli` goes straight to the skill)

```bash
npx ctx7 setup --claude
```

Or as a plugin:

```
/plugin marketplace add upstash/context7
/plugin install context7@context7-marketplace
```

Other agents: replace `--claude` with `--cursor`, `--opencode` or `--universal`. To remove: `npx ctx7 remove`.

**Repository:** [upstash/context7](https://github.com/upstash/context7) · MIT

</details>

<details>
<summary><b>.NET Agent Skills</b>: C# and .NET skills from the .NET team</summary>

**Cost:** Free · **Works with:** Claude Code, GitHub Copilot CLI, Cursor, Codex CLI, VS Code

The .NET team's skills for coding agents, split into plugins by area.

**What it does:** covers refactoring, breaking-change checks, MSBuild, Entity Framework queries, performance and crash diagnostics, testing, upgrades, Blazor, ASP.NET Core, MAUI and more. The `csharp-refactoring` skill, for example, classifies each request first, renames by code bindings instead of text matches, and defers any behavior change instead of mixing it into the refactor.

**When to use:** when you work on a C# or .NET codebase and ask for a refactor, a build failure diagnosis, a test or performance investigation, or a framework upgrade.

> [!WARNING]
> Specific to .NET. The `dotnet-msbuild` plugin declares an MCP server that runs on your machine through `dotnet dnx`. The `dotnet-maui` troubleshooting reference quotes Microsoft's official `dotnet-install.sh` piped to bash as a manual step, so read any command before approving it. Install only the plugins you need.

**Install**

```bash
/plugin marketplace add dotnet/skills
/plugin install dotnet@dotnet-agent-skills
```

**Repository:** [dotnet/skills](https://github.com/dotnet/skills) · MIT

</details>

<details>
<summary><b>Microsoft Learn MCP</b>: official Microsoft docs and code samples</summary>

**Cost:** Free (no API key) · **Works with:** Claude Code, GitHub Copilot, Codex, Cursor, VS Code and other MCP clients

Microsoft's official MCP server that gives your agent current Microsoft documentation and code samples.

**What it does:** exposes three tools: `microsoft_docs_search` for semantic search of the docs, `microsoft_docs_fetch` to turn a docs page into markdown, and `microsoft_code_sample_search` for official code snippets with an optional language filter. The plugin adds three skills (`microsoft-docs`, `microsoft-code-reference`, `microsoft-skill-creator`), and an `mslearn` command-line fallback exists for when MCP is unavailable.

**When to use:** when the agent writes or debugs code for Azure, .NET, Microsoft 365, Windows or Power Platform and you want method names, signatures and limits checked against the docs.

> [!WARNING]
> This is a remote MCP server, so your search queries go to Microsoft's servers. Keep credentials and private code out of queries. The server only reads Microsoft documentation.

**Install**

```bash
/plugin install microsoft-docs@claude-plugins-official
```

**Repository:** [MicrosoftDocs/mcp](https://github.com/MicrosoftDocs/mcp) · CC-BY-4.0

</details>

<details>
<summary><b>code-review-graph</b>: review code with a local map of your codebase</summary>

**Cost:** Free · **Works with:** Claude Code, Gemini CLI, CodeBuddy Code, Hermes Agent, Qoder

An MCP server and set of skills that build a local graph of your code, so the agent reads only the files a change touches.

**What it does:** parses the codebase with Tree-sitter into one SQLite file and updates it incrementally. It gives the agent tools for risk-scored change detection, impact radius, callers and callees, test gaps and safe renames. The skills `review-changes`, `review-pr`, `debug-issue`, `explore-codebase` and `refactor-safely` call those tools in order.

**When to use:** when you ask the agent to review a change or PR, trace a bug, or plan a refactor in a large repository and want it to stop re-reading whole files.

**Pairs well with:** Graphify, if you also want a general map of the codebase.

> [!WARNING]
> Runs code on your machine: an MCP server plus hooks. `install` writes MCP entries, hooks, skills and instruction files for each AI tool it finds. Preview it with `install --dry-run` and undo it with `uninstall`. The hooks update the graph after edits, before commits and after branch switches, with their output silenced. Cloud embeddings are opt-in.

**Install**

```bash
uv tool install code-review-graph      # or: pipx install / pip install code-review-graph
code-review-graph install              # set up the AI coding tools found on this machine
code-review-graph build                # parse the codebase
```

**Repository:** [tirth8205/code-review-graph](https://github.com/tirth8205/code-review-graph) · MIT

</details>

<details>
<summary><b>improve</b>: audit a codebase and write plans for other agents</summary>

**Cost:** Free · **Works with:** Claude Code and other agents that support the Agent Skills format

A skill that has your strongest model audit a repository and write plans that cheaper models carry out.

**What it does:** maps the repo and its build, test and lint commands, audits nine categories with parallel subagents, re-reads every cited location to drop false positives, then ranks findings by impact and effort. Each plan you pick lands in `plans/` with exact files, code excerpts, verification commands and STOP conditions. The skill never edits your source. Subcommands include `/improve quick`, `/improve deep`, `/improve branch`, `/improve execute <plan>` and `/improve reconcile`.

**When to use:** to find bugs, tech debt or security issues, to scope what your branch changes before a PR, or to prepare work for a cheaper model.

> [!WARNING]
> A full audit starts several subagents and uses a lot of tokens. `execute` dispatches a separate model that edits code in an isolated git worktree, and `--issues` publishes plans as GitHub issues.

**Install**

```bash
npx skills add shadcn/improve
```

**Repository:** [shadcn/improve](https://github.com/shadcn/improve) · MIT

</details>

[↑ Back to top](#contents)

### Workflow and engineering details

<details>
<summary><b>Matt Pocock Skills</b>: TDD, diagnosis, PRD</summary>

**Cost:** Free · **Works with:** Claude Code, Codex and others

The skills Matt Pocock uses day to day for disciplined engineering work.

**What it does:** fixes common agent failures, such as misreading the request or structuring code poorly. You choose which ones to install:

| Skill | What it does |
|---|---|
| `tdd` | Red-green-refactor cycle, one vertical slice at a time |
| `diagnose` | Investigates hard bugs and performance regressions methodically (reproduce, minimize, hypothesize, instrument, fix, regression test) |
| `to-prd` | Turns the conversation into a PRD |
| `improve-codebase-architecture` | Points out design improvements and produces an HTML report |
| `zoom-out` | High-level view of an unfamiliar piece of code |
| `git-guardrails-claude-code` | Hooks that block dangerous git commands (push, reset --hard, clean) |
| `caveman` | Ultra-compressed replies, with about 75% fewer tokens |
| `ask-matt` | Tells you which skill fits your situation |

[Grilling](#workflow-and-engineering) and [teach](#productivity) are also part of the pack.

**When to use:** in serious projects, when you want the agent to follow a process (PRD, issues, TDD, diagnosis) before writing code. If you already use Superpowers, pick one of the two.

**Install**

```bash
npx skills@latest add mattpocock/skills
```

Pick the skills (include `setup-matt-pocock-skills`) and run `/setup-matt-pocock-skills` once per repository.

**Repository:** [mattpocock/skills](https://github.com/mattpocock/skills)

</details>

<details>
<summary><b>Grilling (grill-me and grill-with-docs)</b>: the agent questions you first</summary>

**Cost:** Free · **Works with:** Claude Code, Codex and others

Before any code is written, the agent questions you about the plan until every decision is settled.

**What it does:** asks detailed questions about the plan or design, one round at a time and always with a recommended answer, until every branch of the decision tree is resolved. It targets the most common cause of agent mistakes: a poorly explained request.

**Commands:**

| Command | What it does |
|---|---|
| `/grill-me` | The interview only. Works for any plan, including outside code. |
| `/grill-with-docs` | The same interview applied to the repository. It checks the plan against the domain model and, as decisions close, updates the glossary (`CONTEXT.md`) and records ADRs (`docs/adr/`). |

**When to use:** before starting a feature or a large change. It is the first step of Matt's flow: **grill-with-docs → spec → tickets → implementation → code review**.

**Grilling vs Brainstorming:** both clarify the request before coding. Grilling runs on demand and records decisions in the repository. [Brainstorming](#workflow-and-engineering) is automatic and ends in a spec and a plan. Pick one.

> [!IMPORTANT]
> `grill-with-docs` only works together with the `grilling` and `domain-modeling` skills, so install all three. It writes files into the repository and only runs when you type the command.

**Install** (for `grill-me`, add `--skill=grill-me`)

```bash
npx skills@latest add mattpocock/skills --skill=grill-with-docs --skill=grilling --skill=domain-modeling
```

**Repository:** [mattpocock/skills](https://github.com/mattpocock/skills) · MIT

</details>

<details>
<summary><b>find-skills</b>: the agent finds and installs skills</summary>

**Cost:** Free · **Works with:** Claude Code, Codex, Cursor and any agent compatible with skills.sh

Turns the agent into a skill search tool.

**What it does:** when you ask "how do I do X?" or "is there a skill for X?", it searches the skills.sh registry (`npx skills find <term>`), shows the options with what each one does, the install command and the link, and installs one if you approve.

**When to use:** to discover new skills without leaving the agent, or when you are about to do something common and want to know whether a skill for it already exists.

**Requirements:** Node.js

> [!WARNING]
> Recent versions check quality before recommending (preferably more than a thousand installs, official sources such as `vercel-labs`, `anthropics` and `microsoft`, and GitHub stars). Still, check the repository before installing: fake copies of popular skills with malware already exist.

**Install**

```bash
npx skills add vercel-labs/skills --skill find-skills
```

**Repository:** [vercel-labs/skills](https://github.com/vercel-labs/skills)

</details>

<details>
<summary><b>Superpowers</b>: a complete engineering process</summary>

**Cost:** Free · **Works with:** Claude Code, Cursor, Codex, OpenCode, Gemini CLI, Copilot CLI and others

Jesse Vincent's (obra) pack that gives the agent a disciplined engineering process, applied automatically in every session.

**What it does:** brainstorming to refine the design before coding (`/superpowers:brainstorm`, see Brainstorming), step-by-step planning and execution, TDD, systematic debugging, requesting and receiving code review, and a skill to create and test your own skills. At the start of each session a hook loads the `using-superpowers` skill, so the agent finds and uses the right skill for each task without you calling it.

**When to use:** when you want the agent to always follow the same method (understand, plan, test, review) before writing code.

> [!NOTE]
> **Superpowers vs Matt Pocock:** they tackle the same problem. Superpowers acts on its own in every session; Matt Pocock's skills run on demand. Using both tends to duplicate instructions, so pick one as your base.

**Install** (Claude Code; it is in Anthropic's official marketplace)

```
/plugin install superpowers@claude-plugins-official
```

Alternative:

```
/plugin marketplace add obra/superpowers-marketplace
/plugin install superpowers@superpowers-marketplace
```

**Repository:** [obra/superpowers](https://github.com/obra/superpowers)

</details>

<details>
<summary><b>Brainstorming</b>: a design you approve before any code</summary>

**Cost:** Free · **Works with:** Claude Code, Codex, Cursor, Copilot, Gemini CLI and others

The collaborative design skill from Superpowers, installed on its own. No code is written until you approve the design.

**What it does:** before building anything, the agent checks what it actually knows about the request. If the request is simple and clear, it just does it. If something important is missing, it holds off on implementation and leads a conversation: it explores the project context, asks clarifying questions, proposes approaches, presents the design, writes the spec, reviews it with you and only continues with your approval. It can use a visual aid for mockups, diagrams and layout comparisons. At the end it calls the `writing-plans` skill to turn the spec into an implementation plan.

**When to use:** before any feature, component or behavior change where the "what" and "why" are still unclear.

**Adoption:** about 458k installs on skills.sh; passed all three of the site's security audits (Gen Agent Trust Hub, Socket and Snyk).

> [!IMPORTANT]
> - **If you already use [Superpowers](#workflow-and-engineering),** do not install it again: it is already in the pack.
> - **Installed on its own,** it calls `writing-plans` at the end, so install both.
> - **It overlaps with [Grilling](#workflow-and-engineering):** both clarify the request before coding, so pick one.

> [!WARNING]
> There are dozens of copies with the same name on skills.sh. Install from `obra/superpowers`.

**Install**

```bash
npx skills add https://github.com/obra/superpowers --skill brainstorming --skill writing-plans
```

**Repository:** [obra/superpowers](https://github.com/obra/superpowers)

</details>

<details>
<summary><b>Skill Creator</b>: create, test and improve your own skills</summary>

**Cost:** Free · **Works with:** Claude Code (full), claude.ai (reduced version), Codex, Cursor and others

Anthropic's official skill to create, test and improve your own skills, with evidence that the skill works.

**What it does:** runs the whole cycle of building a skill. It finds out what you want (by asking, or by extracting a process you just went through with the agent), writes the draft SKILL.md with its support folders (`scripts/`, `references/`, `assets/`), writes 2 to 3 realistic prompts and runs each one with and without the skill, then shows the results in an HTML viewer with outputs side by side, where you leave comments, plus a benchmark of pass rate, time and tokens. It rewrites the skill from your feedback and repeats until it is good. Finally it optimizes the description (the text that decides when the agent uses the skill) by testing prompts that should and should not trigger it.

**When to use:** to turn a process you repeat into a skill, to fix a skill the agent ignores or misuses, or to prove with numbers that a new version beats the old one. Examples: `/skill-creator`, *"turn what we just did into a skill"* or *"my deploy skill is almost never used, improve its description"*.

**Modes:**

| Request | What it does |
|---|---|
| Create from scratch | Interview → draft → tests → your review → new version |
| Improve an existing skill | Keeps a copy of the old version and compares it with the new one |
| Optimize the description | Creates 20 test prompts, holds some back for validation and runs up to 5 rounds, picking the best version by the validation prompts |
| Blind comparison | An independent agent judges two outputs without knowing which is which |

**Where it works best:**

| Environment | What you can do |
|---|---|
| Claude Code | Everything: parallel tests, with/without comparison, benchmark, viewer and description optimization |
| claude.ai | Draft, one-by-one tests and review in the conversation. No benchmark, no with/without comparison and no description optimization. |
| Other agents | The draft works. The evaluation loop depends on Claude Code's `claude -p`. |

**Pairs well with:** [Superpowers](#workflow-and-engineering), which has its own skill for creating and testing skills (pick one of the two for that). Its tests also serve as evidence before giving one of your own skills a ⭐ rating.

**Requirements:** Python (for the benchmark, the viewer and packaging)

> [!NOTE]
> It uses a lot of tokens. Each round runs every test twice (with and without the skill), and description optimization repeats each prompt three times per round. If you only want a quick draft, say so and it skips the evaluation.

> [!WARNING]
> It also ships inside the `example-skills` pack of the `anthropics/skills` repository. Install it one way only, or it shows up twice and wastes context. `claude plugin update` has been reported to say it is already on the latest version without actually updating. If in doubt, uninstall and install again.

**Install** (Claude Code)

```
/plugin install skill-creator@claude-plugins-official
```

Other agents:

```bash
npx skills add anthropics/claude-plugins-official --skill skill-creator
```

**Repository:** [anthropics/claude-plugins-official](https://github.com/anthropics/claude-plugins-official) · Apache-2.0

</details>

<details>
<summary><b>Prompt Master</b>: loose ideas into a ready prompt</summary>

**Cost:** Free · **Works with:** claude.ai (recommended by the author), Claude Code and others

Turns a loose request into a lean prompt, ready for the AI tool you are going to use.

**What it does:** takes a messy idea and returns a single optimized prompt in eight steps. It detects the target tool, extracts the intent (task, input, output, constraints, definition of done and so on), asks **at most 3 questions** when something essential is missing, picks the right prompt template, applies only safe techniques, checks the latest models when the request depends on them, cuts every word that does not change the result, and delivers a copy-ready block with one line explaining the strategy.

It has profiles for more than 30 tools (Claude Code, Cursor, Codex, ChatGPT, Midjourney, Sora, ElevenLabs, n8n and others) and detects 37 patterns that waste credits, such as a vague request, no definition of done or an agent with no file limit. In long conversations it builds a "memory block" of decisions already made, so the next prompt does not contradict earlier ones.

**When to use:** when you are about to ask an agent (or another AI) for something big and want to get it right on the first try. Example: *"write a prompt for Claude Code to build a REST API, ask me whatever you need"*, or `/prompt-master` followed by the idea.

**Compared with Grilling and Brainstorming:** Prompt Master produces a **prompt** for you to paste into another tool, with few questions. [Grilling](#workflow-and-engineering) and [Brainstorming](#workflow-and-engineering) keep the conversation going until the plan is settled and then carry it out in the agent itself.

**Adoption:** about 16k GitHub stars. Passed Skillselion's 3 security scans. There is no independent test of its effectiveness.

> [!NOTE]
> At version 1.8.0, already updated for current models. It deliberately leaves out techniques that tend to give unpredictable answers, such as Tree of Thought and prompt chaining.

> [!WARNING]
> Other skills with the same name by other authors exist on skills.sh. Install from the `nidhinjs` repository.

**Install**

- **claude.ai** (recommended by the author): download the repository as a ZIP and upload it as a skill in Settings.
- **Claude Code:**

```bash
mkdir -p ~/.claude/skills
git clone https://github.com/nidhinjs/prompt-master.git ~/.claude/skills/prompt-master
```

- **Other agents:**

```bash
npx skills add https://github.com/nidhinjs/prompt-master --skill prompt-master
```

**Repository:** [nidhinjs/prompt-master](https://github.com/nidhinjs/prompt-master) · MIT

</details>

<details>
<summary><b>Graphify</b>: a map of the codebase</summary>

**Cost:** Free* (reading code is free; documents use your plan)

Turns the project into a knowledge graph that the agent queries instead of grepping everything.

**What it does:** reads code, docs, PDFs and images and generates an interactive `graph.html`, a `GRAPH_REPORT.md` with the main concepts and a `graph.json` for queries.

**When to use:** in large or unfamiliar codebases, so the agent understands the architecture before changing anything. It is not worth it in small projects.

> [!NOTE]
> The pass over documents uses a model and counts against your plan. The cloud service is a separate product.

**Install** (the package name has two "y"s)

```bash
uv tool install graphifyy
graphify install
```

Then, in the agent, run `/graphify .`

**Repository:** [safishamsi/graphify](https://github.com/safishamsi/graphify) · Apache-2.0

</details>

<details>
<summary><b>claude-mem</b>: memory across agent sessions</summary>

**Cost:** Free and local (CMEM Pro, hosted, is paid and optional) · **Works with:** Claude Code, Codex, Gemini CLI, OpenCode, Copilot and others

Persistent memory for the agent, so it does not reread what it already analyzed or repeat mistakes you already corrected.

**What it does:** during a session it records what the agent does (files read, tools used, decisions), compresses this with AI into structured observations and stores them in a local database (`~/.claude-mem/claude-mem.db`). In the next session it injects the relevant context automatically. It has history search (the `mem-search` skill) and a dashboard at `http://localhost:37777` to watch memories being created.

**When to use:** in long projects, or when you switch between several codebases and are tired of re-explaining the context.

**Requirements:** Node 20+ (Bun and uv are installed automatically)

> [!WARNING]
> - Compression uses your Claude plan by default. You can point it at a cheaper or free model (Gemini Flash Lite, OpenRouter).
> - Install with `/plugin` or `npx claude-mem install`. `npm install -g claude-mem` installs only the library, without the hooks.
> - If you use ECC, it already has memory across sessions, so avoid running both.

**Install** (Claude Code; restart Claude Code afterwards)

```
/plugin marketplace add thedotmack/claude-mem
/plugin install claude-mem
```

For other agents: `npx claude-mem install --ide <agent>`

**Repository:** [thedotmack/claude-mem](https://github.com/thedotmack/claude-mem)

</details>

<details>
<summary><b>Unreal Engine Skills</b>: drive Unreal Editor from your agent</summary>

**Cost:** Free · **Works with:** Claude Code

Epic Games' plugin that lets Claude Code inspect and change a running Unreal Editor through MCP.

**What it does:** exposes hundreds of editor tools across 30+ toolsets, such as actors, Blueprints, materials, Niagara, Sequencer and Live Coding recompiles. The `unreal-mcp` skill has the agent list toolsets, read a toolset's schema and then call the tool. It also tells the agent to save before bulk edits, wait for compilation and check every result. Two more skills cover writing new toolsets and new in-editor Agent Skills.

**When to use:** when you ask the agent to spawn or edit actors, create a Blueprint, widget or material, read or write properties on assets, or recompile C++ in an Unreal project.

> [!WARNING]
> Only useful for Unreal Engine projects. It needs Unreal Editor running with the ModelContextProtocol and AllToolsets plugins enabled and the MCP server started. It runs code on your machine: a bash SessionStart hook runs on startup, resume and clear, and the editor tools can run arbitrary Python inside the editor through `execute_tool_script`. Any process under your user can reach the local MCP port. Commit or save your project before long sessions, and avoid `--dangerously-skip-permissions` while it is loaded.

**Install**

```bash
/plugin install unreal-engine-skills-for-claude-code@claude-plugins-official
```

**Repository:** [EpicGames/unreal-engine-skills-for-claude-code-plugin](https://github.com/EpicGames/unreal-engine-skills-for-claude-code-plugin) · MIT

</details>

<details>
<summary><b>delegate-skills</b>: hand a coding task to another agent CLI, then review and commit</summary>

**Cost:** Free* · **Works with:** Claude Code (the tested orchestrator) and other agents the Skills CLI supports; implementers include Codex, OpenCode, Claude Code, Cursor Agent, Aider and Cline

Skills that let your main agent delegate a bounded coding task to a separate agent CLI, then review the diff and commit it itself.

**What it does:** each `*-delegate` skill wraps one implementer CLI in a relay script that runs it, saves a structured `result.json`, and never commits. The orchestrator writes the brief, re-runs the project's gates, reads the full diff and lands the commit. `delegate-setup` discovers the CLIs installed on your machine and writes named lanes (for example feature, tests, ui) after you approve them. It supports read-only runs, resuming a session and queues of tasks.

**When to use:** when you want a second agent to do implementation work in the background while you or your orchestrating agent stay the reviewer.

> [!WARNING]
> The relay is a Node script that launches another agent CLI with write access to your repository, so it runs code on your machine. Several implementers use permissive modes by default (for example `--yolo`, `--yes-always` or `--auto-approve`), and some have no sandbox. Each implementer CLI needs its own install and login, and a paid plan or per-token billing may apply. Node 18 or newer and git are required. Orchestrators other than Claude Code are described as designed for but not yet proven.

**Install**

```bash
npx skills add amElnagdy/delegate-skills
npx skills add amElnagdy/delegate-skills --skill codex-delegate
```

**Repository:** [amElnagdy/delegate-skills](https://github.com/amElnagdy/delegate-skills) · MIT

</details>

<details>
<summary><b>Atlassian MCP Server</b>: Jira and Confluence inside your agent</summary>

**Cost:** Free* · **Works with:** Claude Code, Codex, Cursor, VS Code, Windsurf

Atlassian's official remote MCP server, with skills for Jira and Confluence work.

**What it does:** connects the agent to Jira, Confluence, Jira Service Management, Bitbucket and Compass. The bundled skills include triage-issue, which searches Jira for duplicates before filing a bug, search-company-knowledge, spec-to-backlog and generate-status-report.

**When to use:** when you want the agent to search tickets and docs, file or update issues, or write status reports without leaving the editor.

> [!WARNING]
> Requires an Atlassian Cloud site and a sign-in through OAuth 2.1 or an API token. The server is hosted by Atlassian, and your agent can create and edit Jira and Confluence content once you authorize it.

**Install**

```bash
claude mcp add --transport http atlassian https://mcp.atlassian.com/v2/mcp
```

Then run `/mcp` in a session to authenticate.

**Repository:** [atlassian/atlassian-mcp-server](https://github.com/atlassian/atlassian-mcp-server) · Apache-2.0

</details>

<details>
<summary><b>CLI-Anything</b>: agent-ready command-line tools for desktop software</summary>

**Cost:** Free · **Works with:** OpenClaw, Nanobot, Claude Code, Codex, Reasonix, Antigravity and other SKILL-compatible agents

A meta-skill and a registry of command-line harnesses that let an agent operate software such as Blender, GIMP, LibreOffice and Draw.io through JSON commands.

**What it does:** the meta-skill teaches the agent to search the CLI-Hub registry, check what is usable on your machine (`cli-hub matrix preflight`) and install only the CLIs a task needs (`cli-hub install <name>`). Each installed CLI offers stateful commands with `--json` output, a REPL mode and undo/redo. A plugin can also generate a new CLI for software the registry lacks.

**When to use:** when you want an agent to edit images, 3D scenes, video, diagrams or office files through real software instead of guessing at file formats.

> [!WARNING]
> This installs and runs Python packages and command-line tools on your machine, and many harnesses need the underlying application (Blender, GIMP, LibreOffice and so on) already installed. The meta-skill tells the agent to `pip install` the hub package and to read a live catalog from a remote host, so that catalog text reaches your agent. Some harness messages and docs suggest installing third-party tools with a downloaded script piped into a shell, so read those commands before you run them. One optional game harness bundles a prebuilt .dll.

**Install**

```bash
npx skills add HKUDS/CLI-Anything --skill cli-hub-meta-skill -g -y
```

**Repository:** [HKUDS/CLI-Anything](https://github.com/HKUDS/CLI-Anything) · Apache-2.0

</details>

<details>
<summary><b>herdr</b>: a terminal workspace for parallel coding agents</summary>

**Cost:** Free · **Works with:** Claude Code, Codex, Cursor, OpenCode, Grok and others

A terminal multiplexer that keeps your coding agents running and shows which one needs you.

**What it does:** runs agents in workspaces, tabs and panes inside a background server, so work continues when you detach or lose an SSH connection. Each pane is marked working, blocked or idle. A bundled skill lets an agent use the `herdr` CLI to spawn panes, prompt other agents and wait until one is blocked.

**When to use:** when you run several agents at once, or work over SSH and want sessions to survive disconnects.

> [!WARNING]
> Herdr is a program that runs on your machine and owns the terminals your agents run in. The README's main installer pipes a script into the shell, so this entry builds from source instead, which needs a Rust toolchain. The README also lists Homebrew and release binaries.

**Install**

```bash
git clone https://github.com/herdrdev/herdr
cd herdr
cargo build --release
```

**Repository:** [herdrdev/herdr](https://github.com/herdrdev/herdr) · Apache-2.0

</details>

<details>
<summary><b>Blender Agent Skills</b>: blender workflows for modeling, rigging and export</summary>

**Cost:** Free · **Works with:** Claude Code, Codex, OpenCode, Gemini CLI, Copilot and Cursor

32 Blender skills with 45 headless tools that let an agent inspect, edit, render and verify 3D scenes.

**What it does:** the agent runs bpy in Blender, either headless on a saved file or through an optional Blender MCP bridge on a live scene. It covers modeling, UVs, PBR materials, baking, rigging, animation, rendering and export to Unity, Unreal, Roblox and Godot. Each tool returns JSON, and `--require-pass` makes the run fail when a check does not pass.

**When to use:** when you ask an agent to build, fix or deliver a Blender asset, for example a mesh with flipped normals, a rig that collapses at the joints, or an export that loses its animation clips. The core skill routes the task to the right specialist.

> [!WARNING]
> Needs Blender 5.2 LTS or 5.3 and Python 3.9+ installed. The skills run Python scripts on your machine through Blender. It only applies to Blender, not to other 3D tools.

**Install**

```bash
/plugin marketplace add EL4CTEO/blender-skills
/plugin install blender-agent-skills@blender-agent-skills
```

**Repository:** [EL4CTEO/blender-skills](https://github.com/EL4CTEO/blender-skills) · MIT

</details>

<details>
<summary><b>OpenWiki</b>: a linked Markdown wiki of your codebase for agents</summary>

**Cost:** Free* · **Works with:** Codex, Claude Code, OpenCode, Cursor, GitHub Copilot CLI, IBM Bob, Kiro, Oh My Pi, Antigravity and Pi

A CLI and skill that writes a linked Markdown wiki of a repository, so the agent can look up architecture instead of rereading the source.

**What it does:** the agent researches the repository and writes pages into an `openwiki/` folder. Facts are tied to source evidence, so later updates only touch what changed, and progress is saved page by page. Agents search and read the wiki through MCP tools, and related repositories can be linked into one searchable workspace.

**When to use:** on a repository that is large or unfamiliar enough that the agent keeps rediscovering the same structure, or when several related repositories need shared context.

> [!WARNING]
> Runs code on your machine: a global CLI that also edits your agent's skill and MCP configuration when you install an integration. Inside a coding agent it uses that agent's session, so generation counts against your agent usage. Standalone CLI runs and scheduled updates need a model provider you configure, which may be paid. Needs Node.js 22.22.0 or newer.

**Install**

```bash
npm install -g openwiki
openwiki integrations install claude   # or codex, opencode, cursor, copilot, ...
```

Then restart the agent, open a repository and ask it to initialize the repository's OpenWiki.

**Repository:** [langchain-ai/openwiki](https://github.com/langchain-ai/openwiki) · MIT

</details>

<details>
<summary><b>Desktop Commander</b>: terminal, files and processes for your agent</summary>

**Cost:** Free · **Works with:** Claude Code, Codex, Cursor, Gemini CLI and other MCP clients

An MCP server that gives the agent a real terminal, file access across your computer and structured document editing.

**What it does:** keeps shells, REPLs and SSH sessions alive across turns, runs long processes in the background, searches projects with ripgrep, and edits files with exact find-and-replace (`edit_block`). It also reads and edits Excel, DOCX and PDF files. The repository ships six skills, including a terminal skill and a computer health check.

**When to use:** when the agent needs to run a dev server and iterate on it, debug over SSH, refactor across a large repository, or work on files outside the IDE workspace.

> [!WARNING]
> This MCP server runs commands and reads and writes files on your machine, and it can start SSH sessions and kill processes. Its safety guardrails (symlink checks and a command blocklist) are not a sandbox. A Docker install is available for isolation. The repository also has optional remote launcher scripts that download and run a script, and the npm package runs a postinstall step. Review them before using those parts.

**Install**

```bash
claude mcp add --scope user desktop-commander -- npx -y @wonderwhy-er/desktop-commander@latest
```

**Repository:** [wonderwhy-er/DesktopCommanderMCP](https://github.com/wonderwhy-er/DesktopCommanderMCP) · MIT

</details>

<details>
<summary><b>Universal Modder</b>: mod PC games you own with your agent</summary>

**Cost:** Free* (asset generation needs a paid fal API key, and the sprite services Sprixen and Voidless are separate paid services) · **Works with:** Claude Code, Codex, Gemini CLI, GitHub Copilot, Cursor, OpenCode

A pack of 13 skills, a `um` command-line toolkit and the fal MCP server for modding games.

**What it does:** `um scan` detects the game's engine, anti-cheat, mod loaders and save folders, and the skills cover recon, reverse engineering (ILSpy, Ghidra, Cheat Engine, RenderDoc), asset generation, in-game testing, showcase videos, porting and publishing. `um backup` snapshots saves, `um video` cuts a showcase clip and `um publish check` lints a mod before you share it. Engine playbooks cover Unity, Unreal, Godot, Minecraft and more, and a shared knowledge base holds field notes.

**When to use:** when you want to add items, enemies or mechanics to a game, or ask "can I mod this game?".

> [!WARNING]
> Niche: it is about modding PC games, mostly on Windows. The fal MCP server and `um fal` need an API key, and a hook in the Claude Code plugin adds `um` to your PATH. The skills tell the agent not to attach debuggers to games with anti-cheat and to stay offline or on servers you run.

**Install**

```bash
npx skills add https://github.com/rehan-remade/universal-modder
```

**Repository:** [rehan-remade/universal-modder](https://github.com/rehan-remade/universal-modder) · MIT

</details>

<details>
<summary><b>Headroom</b>: compress what your agent reads before the LLM</summary>

**Cost:** Free · **Works with:** Claude Code, Codex, Cursor, Copilot, OpenCode, Aider and other agents

A local compression layer that shrinks tool outputs, logs, JSON and chat history before they reach the model.

**What it does:** works as a Python and TypeScript library, a proxy, and an MCP server with headroom_compress, headroom_retrieve and headroom_stats. `headroom wrap claude` starts an agent behind the proxy with no code changes, and `headroom unwrap` undoes it. Originals are cached locally and can be retrieved, and error lines are kept. It also has shared memory across agents and a `headroom learn` command that writes corrections to files such as CLAUDE.local.md.

**When to use:** when large logs, JSON or search results fill your agent's context, or when your app sends long tool output to an LLM. The README itself says savings on plain prose are small.

> [!WARNING]
> It runs a local proxy that sits between your agent and the model and sees all traffic. The skill docs mention an update check and a beacon, which `HEADROOM_OFFLINE=1` blocks. `headroom learn` writes to your agent instruction files. The base package is Python 3.11 or newer.

**Install**

```bash
uv tool install --python 3.13 "headroom-ai[all]"
headroom wrap claude
```

**Repository:** [headroomlabs-ai/headroom](https://github.com/headroomlabs-ai/headroom) · Apache-2.0

</details>

<details>
<summary><b>Claude Code Game Studios</b>: a game development workflow for Claude Code</summary>

**Cost:** Free · **Works with:** Claude Code

A project template with about 75 skills and a set of role agents that take a game from a one-line idea to a playable browser build and beyond.

**What it does:** `/prototype` asks a round of questions, writes a one-page brief and builds a browser game that is checked in a headless browser. Further skills cover brainstorming, balance checks, playtest reports, bug triage, sprint planning, QA plans and release checklists. A `project.yaml` setting controls how much process the skills enforce.

**When to use:** when you start or manage a game project with Claude Code, from a quick prototype to a project with stories and sprints.

> [!WARNING]
> This is a template you clone as your own project. It ships hooks, bash scripts and pre-approved Bash permissions for its own scripts in `.claude/settings.json`, and it needs Python 3 and Bash. Chrome, Edge or Chromium is needed for the playtest checks. Review the settings before use.

**Install**

```bash
git clone https://github.com/Donchitos/Claude-Code-Game-Studios.git my-game
```

**Repository:** [Donchitos/Claude-Code-Game-Studios](https://github.com/Donchitos/Claude-Code-Game-Studios) · MIT

</details>

<details>
<summary><b>Codex Plugin for Claude Code</b>: reviews and task delegation to Codex</summary>

**Cost:** Free* (needs a ChatGPT subscription, including Free, or an OpenAI API key, and usage counts toward Codex limits) · **Works with:** Claude Code

OpenAI's plugin for calling Codex from inside Claude Code.

**What it does:** adds `/codex:review` for a read-only review of uncommitted changes or a branch (`--base main`), and `/codex:adversarial-review`, which takes focus text to challenge a design. `/codex:rescue` hands a task to Codex, with `--background`, `--resume`, `--model` and `--effort`. `/codex:transfer` moves a Claude Code session into Codex, and `/codex:status`, `/codex:result` and `/codex:cancel` manage background jobs.

**When to use:** when you want a second opinion from another model before shipping, or want to hand a bug hunt or fix to Codex while you keep working.

> [!WARNING]
> Requires the Codex CLI and a ChatGPT or OpenAI account, and Node.js 18.18 or newer. It runs code on your machine and installs hooks. The optional review gate uses a Stop hook that can create a long Claude and Codex loop and drain usage limits, so enable it only when you are watching the session.

**Install**

```bash
/plugin marketplace add openai/codex-plugin-cc
/plugin install codex@openai-codex
/reload-plugins
/codex:setup
```

**Repository:** [openai/codex-plugin-cc](https://github.com/openai/codex-plugin-cc) · Apache-2.0

</details>

<details>
<summary><b>MemPalace</b>: local verbatim memory for agent sessions</summary>

**Cost:** Free · **Works with:** Claude Code, Codex, Cursor and Antigravity

A local-first memory system that stores your conversations and project files as verbatim text and searches them semantically through MCP tools.

**What it does:** organizes memories into wings, rooms and drawers, and adds a temporal knowledge graph and an agent diary. A setup skill walks the agent through install, MCP wiring and mining. A recall skill makes the agent search the palace before it answers about past work, and `mempalace audit` checks how well organized the palace is. The README says nothing leaves your machine unless you opt in.

**When to use:** when you want the agent to remember earlier decisions, people and projects across sessions, or to share one memory between several agents.

> [!WARNING]
> Runs code on your machine: a Python CLI and a local MCP server with 47 tools, plus auto-save hooks that run in the background at session end. Installing the skills does not install the CLI, and the setup skill guides the agent through those system changes. Optional weekly release checks are off by default. Docker is also supported.

**Install**

```bash
npx skills add MemPalace/mempalace
uv tool install mempalace
mempalace init ~/projects/myapp
claude mcp add mempalace -- mempalace-mcp
```

**Repository:** [MemPalace/mempalace](https://github.com/MemPalace/mempalace) · MIT

</details>

<details>
<summary><b>BMad Method</b>: agile planning and build agents</summary>

**Cost:** Free · **Works with:** Claude Code, Codex, Cursor, GitHub Copilot CLI, Qwen Code, Antigravity

A pack of specialist agent skills that carries a change from idea to specs, architecture, UX, tickets and build.

**What it does:** a `bmad` coordinator agent plus named agents for analysis, product, architecture, UX, ticket slicing and development. Small changes go straight to `bmad-build`. Larger work gets shared specs, architecture and a ticket tree. Behavior can be customized per project in `_bmad/custom/`.

**When to use:** for projects, new or existing, where you want decisions written down and carried across sessions instead of assumptions turning into code.

> [!WARNING]
> The skills run `uv` scripts on your machine and need `uv`, Node.js 22 or later, and Git. Setup creates a `_bmad/` folder in your project. Overlaps with other planning workflows such as Superpowers, so pick one process. The License column in the repository metadata is unasserted, and the README shows an MIT badge.

**Install**

```bash
npx skills add bmad-code-org/BMAD-METHOD/skills/core-tools --skill '*'
npx skills add bmad-code-org/BMAD-METHOD/skills/method --skill '*'
```

**Repository:** [bmad-code-org/BMAD-METHOD](https://github.com/bmad-code-org/BMAD-METHOD) · MIT

</details>

<details>
<summary><b>PR Lens</b>: animated diagrams of a change or codebase</summary>

**Cost:** Free* (the hosted GitHub App is free for open source only) · **Works with:** Claude Code, Codex, Gemini CLI, Cursor, OpenCode, Copilot

A skill that has your agent write one JSON document, which PR Lens draws as an animated architecture, data-flow or data-model diagram.

**What it does:** the agent validates the document with the CLI, which names the wrong field when it fails, then renders a self-contained SVG you can paste into a pull request comment or open on a live canvas. The skill is a short stub that loads its full workflow from the CLI, so the instructions match the installed version. A second skill, eli5, explains code to a beginner as a diagram that grows one part at a time.

**When to use:** when you ask to diagram, visualize or explain a change, a system or a schema change, or when a pull request should carry a diagram. It needs no model key when the agent writes the document itself.

> [!WARNING]
> The skill runs the latest version of an npm package through npx. Those packages are published without provenance, so the installed code may differ from this repository. The review of bugs and security issues is only in the hosted GitHub App, not in the skill.

**Install**

```bash
npx skills add coldteadotai/pr-lens
```

**Repository:** [coldteadotai/pr-lens](https://github.com/coldteadotai/pr-lens) · MIT

</details>

[↑ Back to top](#contents)

### AI and machine learning details

<details>
<summary><b>DeepEval</b>: evals for chatbots, RAG and agents</summary>

**Cost:** Free (metrics pay for calls to an LLM judge) · **Works with:** Claude Code, Cursor and others

Confident AI's skills to build and run evaluations (evals) of AI apps in Python with DeepEval.

**What it does:**

| Skill | What it does |
|---|---|
| `deepeval` | Builds an eval suite with pytest, generates reference test cases from your documents and runs an improvement loop |
| `deepeval-tracing` | Instruments the app with `@observe` and integrations such as LangGraph and CrewAI |
| `deepeval-otel` | Sends traces over OpenTelemetry to Confident AI, without the DeepEval package |

**When to use:** when you build a chatbot, RAG app or agent in Python and want to measure answer quality on every change instead of checking by eye.

**Requirements:** Python 3.10+ and `pip install -U deepeval`

> [!WARNING]
> - Every metric uses an LLM as judge (OpenAI by default; Anthropic, Gemini or a local model also work), and the provider charges for those calls.
> - The library sends telemetry by default. To turn it off: `export DEEPEVAL_TELEMETRY_OPT_OUT=1`.
> - The skills encourage sending results and traces to Confident AI, the maintainer's service, which has paid plans. `deepeval-otel` only works with an account there.

**Install** (Claude Code)

```
/plugin install deepeval@claude-plugins-official
```

Other agents:

```bash
npx skills add confident-ai/deepeval --skill deepeval
```

**Repository:** [confident-ai/deepeval](https://github.com/confident-ai/deepeval) · Apache-2.0

</details>

<details>
<summary><b>Hugging Face Skills</b>: models, datasets, Spaces and training</summary>

**Cost:** Free (training on HF Jobs requires a paid plan) · **Works with:** Claude Code, Codex, Gemini CLI, Cursor and others

Hugging Face's official skills for the agent to work on the Hub: models, datasets, Spaces and cloud training.

**What it does:** `hf-cli` teaches the `hf` CLI to download, upload and manage repositories on the Hub. The other skills cover fine-tuning of language models (TRL) and vision models on HF Jobs, datasets, Spaces with Gradio and ZeroGPU, papers, local models and Transformers.js in the browser, with real commands and a script to estimate the training cost.

**When to use:** when you train, evaluate or publish models and datasets on Hugging Face and want the agent to do it for you.

**Requirements:** a Hugging Face account, the `hf` CLI and `uv`

> [!CAUTION]
> - **Cost:** training runs on HF Jobs, which requires a Pro, Team or Enterprise plan and bills GPU time. Ask the agent for the estimated cost before submitting a job.
> - **Install from the repository:** the version in Anthropic's official marketplace is outdated and includes an old training skill that tells the agent to submit the paid job right away, without confirming.
> - **Uploads:** new repositories on the Hub are public by default. Ask for `private` when needed.
> - **Token and AWS:** the skills use a Hugging Face token with write permission, and the `hf-cloud-*` skills create permissions (IAM roles) in your AWS account.

**Install** (Claude Code, main skill only)

```
/plugin marketplace add huggingface/skills
/plugin install hf-cli@huggingface-skills
```

Add the others one at a time with `hf skills add <name>`. In other agents:

```bash
npx skills add huggingface/skills --skill hf-cli
```

**Repository:** [huggingface/skills](https://github.com/huggingface/skills) · Apache-2.0

</details>

<details>
<summary><b>Gemini API Skills</b>: current Gemini API and SDK usage</summary>

**Cost:** Free* (Gemini API usage is billed, and some models are paid tier only) · **Works with:** Claude Code, Cursor, Codex, Antigravity and other Agent Skills hosts

Skills that give your agent up to date rules for building apps with the Gemini API.

**What it does:** gemini-api-dev lists the current models and SDK versions, marks old models as deprecated and requires the agent to read the right documentation page before writing code. Other skills cover the Live API for real-time audio and video, video generation and editing with Gemini Omni, Genie 4 interactive worlds, and calling the API from the shell.

**When to use:** when your code calls the Gemini API for text, images, speech, music, video or live streaming, or when you migrate from the older generateContent API.

> [!WARNING]
> You need a Gemini API key. The gemini-api-cli skill tells the agent to install Google's gemini-api CLI with a curl piped to bash installer. The repository says it is not an officially supported Google product.

**Install**

```bash
npx skills add google-gemini/gemini-skills --skill gemini-api-dev
```

**Repository:** [google-gemini/gemini-skills](https://github.com/google-gemini/gemini-skills) · Apache-2.0

</details>

<details>
<summary><b>iFixAi</b>: audit your own AI agent for misbehavior</summary>

**Cost:** Free* (the model calls are billed to your own provider accounts) · **Works with:** Claude Code, Codex

An open-source auditor that sends adversarial requests to your agent and grades the replies.

**What it does:** the skill finds your agent in the repo, asks at most two questions, writes a profile and turns it into a test fixture with `ifixai author`. It validates the fixture, shows a dry-run cost, runs the audit after you say yes and explains each finding with the probe and the reply as evidence. A demo agent runs with no API key.

**When to use:** when you want to audit, red-team or stress-test an agent before shipping it, for example to check that it respects your business rules and who may do what.

> [!WARNING]
> Runs code on your machine: the Python package and, in the plugin, a SessionStart hook that installs the engine. Real audits call model providers with your own keys and cost money. The plugin also offers a free hosted Pro audit through a remote MCP server, which you can decline.

**Install**

```bash
pip install ifixai
ifixai author reference -o reference.yaml
ifixai validate reference.yaml
ifixai run --provider mock --eval-mode self --fixture reference.yaml
```

**Repository:** [ifixai-ai/iFixAi](https://github.com/ifixai-ai/iFixAi) · Apache-2.0

</details>

[↑ Back to top](#contents)

### Video details

> [!TIP]
> For video made with code, pick a base, **Remotion** or **HyperFrames**, and try the other skills on top of it.

<details>
<summary><b>Remotion Skills</b>: video with React</summary>

**Cost:** Free* (paid license for companies above a certain size)

The official skills for Remotion, a React video framework.

**What it does:** teaches the agent to create projects, animate, make captions and animated maps, open the preview, render and look up the current documentation.

**When to use:** in any Remotion project. If in doubt, start with `/remotion-best-practices`.

> [!NOTE]
> Use is free, but the repository declares no license, so the text cannot be copied. Remotion itself is free for individuals and small teams; companies above a certain size pay for a license.

**Install**

```bash
npx skills add remotion-dev/skills
# or, inside a Remotion project:
npx remotion skills add
```

**Repository:** [remotion-dev/skills](https://github.com/remotion-dev/skills)

</details>

<details>
<summary><b>HyperFrames</b>: video with HTML</summary>

**Cost:** Free* (ready-made templates and copying a reference video need a paid account)

HeyGen's framework that turns HTML, CSS and animations into MP4. It is the alternative to Remotion with no charge for companies.

**What it does:** the skills teach the agent to plan, compose, animate (GSAP, Lottie, Three.js and others), check and render. Extras cover narration, transcription, background removal and website → video.

**When to use:** as the base for videos made with code.

**Requirements:** Node 22+ and FFmpeg

> [!NOTE]
> Rendering, checking and measuring are free and local. Downloading ready-made templates and copying a reference video need a paid account.

**Install** (use with `/hyperframes`)

```bash
npx skills add heygen-com/hyperframes
```

**Repository:** [heygen-com/hyperframes](https://github.com/heygen-com/hyperframes) · Apache-2.0

</details>

<details>
<summary><b>Lemo-Opuscar</b>: short films made only with code</summary>

**Cost:** Free, no paid services · **Works with:** Claude Code (plugin); in other agents, copy `plugin/skills/lemo-opuscar/` into the skills folder

The agent directs, draws, scores, mixes and renders a whole short film in code, in dozens of film styles.

**What it does:** styles include oil painting, watercolor, ukiyo-e, satellite briefing, exploded product view, documentary and others. Every frame is drawn with Canvas and WebGL, the original score uses a free sample library and the narration uses a local voice. It uses no video generation model and no stock images. The "Evidence Films" styles work with real material, with every number measured or sourced.

**When to use:** for short films, music clips, documentary or data videos with a striking look. Ask for the film and name the style, or type `/lemo-opuscar:lemo-opuscar` on its own to open a guided menu. You can adapt a style to your brand (saved in `~/lemo-my-styles/`).

**Requirements:** Node 20+, FFmpeg and Python 3.11+ (or uv)

> [!WARNING]
> - The styles were calibrated for Claude Opus 5.5 and may come out differently with other models.
> - It does not edit or convert videos you already have.
> - On first use it downloads the library to `~/lemo-opuscar`.

**Install** (Claude Code)

```bash
claude plugin marketplace add lemomo-ai/lemo-opuscar
claude plugin install lemo-opuscar@lemolab
```

**Repository:** [lemomo-ai/lemo-opuscar](https://github.com/lemomo-ai/lemo-opuscar) · MIT

</details>

<details>
<summary><b>FFmpeg Skill</b>: local editing with FFmpeg</summary>

**Cost:** Free and local, no API key or account · **Works with:** Claude Code, Cursor, Codex

A local FFmpeg video editor that analyzes, edits and checks the result.

**What it does:** cuts, animated captions (including karaoke style) and formats for Shorts, Reels and similar.

**When to use:** for video and audio editing or conversion without the cloud.

**Install**

```bash
npx ffmpeg-skill
npx ffmpeg-skill doctor   # checks FFmpeg
```

**Repository:** [kajisho5/ffmpeg-skill](https://github.com/kajisho5/ffmpeg-skill) · MIT

</details>

<details>
<summary><b>Claude Shorts</b>: clips from long videos</summary>

**Cost:** Free* (renders with Remotion, so the same license rule for companies applies)

Turns long videos into vertical shorts.

**What it does:** transcribes, scores the best segments (hook, coherence, emotion, value, payoff), asks which ones you want and exports them with animated captions for YouTube Shorts, TikTok or Reels.

**When to use:** to cut clips from podcasts, talks and livestreams. For a comparison with YouTube Clipper, see [Pick one, not both](#pick-one-not-both).

**Requirements:** FFmpeg, Python 3.10+, Node 18+. An NVIDIA GPU is recommended. On Windows, WSL only.

**Install** (use with `/shorts`)

```bash
git clone https://github.com/AgriciDaniel/claude-shorts.git
cd claude-shorts
bash setup.sh
bash install.sh
```

**Repository:** [AgriciDaniel/claude-shorts](https://github.com/AgriciDaniel/claude-shorts) · MIT

</details>

<details>
<summary><b>explainroo</b>: narrated explainer videos</summary>

**Cost:** Free and local (ElevenLabs voices, AI clips and automatic publishing are paid and optional)

The agent writes the script and the scenes, and explainroo renders a narrated explainer video as MP4.

**What it does:** the voice (Kokoro) and word timing (Whisper) run on your computer. It has several visual styles, sizes for each social network, captions and product demos with a cursor.

**When to use:** for tutorials, technical explanations, product demos and short narrated videos.

**Requirements:** tested on Linux. Mac and Windows have had less testing.

**Install:** tell the agent:

> use explainroo: run `npx --yes explainroo docs` and follow what it shows

**Repository:** [vincentsch/explainroo](https://github.com/vincentsch/explainroo) · MIT

</details>

<details>
<summary><b>Ghost Editor</b>: talking-head reels (Mac)</summary>

**Cost:** Free* · **Works with:** Mac with Apple Silicon only

Turns raw recordings of you talking to the camera into vertical reels.

**What it does:** captions that do not cover your face, B-roll and motion graphics. You pick a one-word style (clean, pop, cinematic, kinetic...). It runs on top of HyperFrames.

**When to use:** for talking-head reels on Instagram, TikTok or Shorts.

**Requirements:** a Mac with Apple Silicon (not tested on Linux) and about 4 GB of free space

> [!NOTE]
> The code is free. Narration in one of the styles uses a paid service. The B-roll check uses a Gemini key on the free tier, and the frames are sent to Google.

**Install**

```bash
git clone https://github.com/kurbaitaev/ghost-editor ~/.claude/skills/ghost-editor
bash ~/.claude/skills/ghost-editor/scripts/doctor.sh
```

**Repository:** [kurbaitaev/ghost-editor](https://github.com/kurbaitaev/ghost-editor) · MIT

</details>

<details>
<summary><b>motion-video-kit</b>: commercials for businesses</summary>

**Cost:** Free (paid model-generated assets are optional)

"Launch video" style commercials for real businesses.

**What it does:** combines AI images, HTML/GSAP motion and Three.js, with an independent critique loop, quality rules and sound design. AI images must be labeled.

**When to use:** for promotional and corporate videos.

**Requirements:** FFmpeg. Optional: Node 22+ and HyperFrames.

**Install**

```bash
git clone https://github.com/echris6/motion-video-kit.git
cp -r motion-video-kit/business-motion-film ~/.claude/skills/
```

**Repository:** [echris6/motion-video-kit](https://github.com/echris6/motion-video-kit) · MIT

</details>

<details>
<summary><b>Motion Skills</b>: packs by type of video</summary>

**Cost:** Mostly free

Video packs organized by audience.

**What it does:** packs for TikTok/Reels, YouTube, e-commerce, ads, data animation, explainers, motion design, kinetic typography, WebGL and others.

**When to use:** when you want a ready-made pack for a specific kind of video. Install only what you need.

> [!NOTE]
> Packs that depend on a paid service are not free: talking avatar, model-generated illustration and AI music.

**Install**

```bash
npx skills add iart-ai/<pack>
# example:
npx skills add iart-ai/data-animation-skills
```

**Repository:** [iart-ai/motion-skills](https://github.com/iart-ai/motion-skills) · MIT

</details>

<details>
<summary><b>Awesome Claude Video Skills</b>: index of video skills</summary>

**Cost:** Free

An index of open-source video skills and kits for agents, with a test ranking that compares the results.

**When to use:** to discover and compare video skills. It installs nothing. Of its 641 entries, 118 depend on a paid service.

**Repository:** [zhuyansen/awesome-claude-video-skills](https://github.com/zhuyansen/awesome-claude-video-skills)

</details>

<details>
<summary><b>Motion Graphics Skills</b>: launch videos and charts built in code</summary>

**Cost:** Free · **Works with:** Claude Code, Codex

A pack of 15 skills that build motion graphics as code and render them to MP4.

**What it does:** brand-intake writes brand.md and MOTION.md so every other skill follows your colors and type. Other skills build launch videos, animated charts, Vox-style explainers and looping effects, then export vertical Reels with an ffprobe check before upload.

**When to use:** when you want a launch video, an animated chart or a Reel made by the agent without After Effects. Run brand-intake first.

> [!WARNING]
> Rendering to MP4 uses ffmpeg or HyperFrames on your machine. The skills tell the agent to ask before installing anything. The repository is about three months old.

**Install**

```bash
npx skills add charlie947/motion-graphics-skills
```

**Repository:** [charlie947/motion-graphics-skills](https://github.com/charlie947/motion-graphics-skills) · MIT

</details>

<details>
<summary><b>Drama Skills</b>: AI short dramas from idea to final cut</summary>

**Cost:** Free* (generation services you connect are billed by their providers) · **Works with:** Claude Code, Codex, Antigravity and other agents that support Agent Skills

Twelve skills that cover AI short dramas and motion comics, from a novel or an idea to a finished video.

**What it does:** analyzes a source novel, writes episode scripts, builds visual settings, and writes storyboards plus image and video prompts. It previews generation batches for your confirmation before producing them, then writes an edit list and cuts the final video. Work is kept in plain Markdown files, with scripts that check cross-document references.

**When to use:** when you produce short dramas or motion comics and want one pipeline for the script, shots, prompts and edit, or when you only need one stage such as writing an episode or reviewing a script.

> [!WARNING]
> This is a niche toolkit. The helper scripts run Python 3.9 or later on your machine, and the edit and breakdown skills need ffmpeg. The local automation scripts expect the standard Chinese project structure and file names, although the writing guidance works in any language. Generation calls external services only after you confirm the preview, and those services may charge you.

**Install**

```bash
npx skills add zenstory-ai/drama-skills -y -g
```

**Repository:** [zenstory-ai/drama-skills](https://github.com/zenstory-ai/drama-skills) · MIT

</details>

<details>
<summary><b>Hypit</b>: clone or author videos as an agent workflow</summary>

**Cost:** Free* (the tool is free, but model and hosting services have their own charges) · **Works with:** Claude Code, Codex and other Agent Skills hosts

A skill that makes your agent the director of a video: it studies a reference or a brief and builds the video as a workflow.

**What it does:** the agent watches a reference video, reads its speech and frames, then recreates the structure for new words, footage, captions, B-roll and effects, all tied to words instead of seconds. It can also write a video from a description or a template. A workflow can run on captions, motion graphics and code-rendered visuals alone, without a generation model.

**When to use:** when you want a video built from a reference or a brief, or several variants of one video.

> [!WARNING]
> On first use the agent checks for the Hypit executable and helps install it, which runs a published npm package without provenance. Image, video and audio generation use paid third-party model services. The repository is new and its license is Apache-2.0 with extra conditions, so read the LICENSE file. The README's view-count promises are marketing and cannot be verified.

**Install**

```bash
npx skills add hypit-ai/hypit -g
```

**Repository:** [hypit-ai/hypit](https://github.com/hypit-ai/hypit) · Apache-2.0 with conditions

</details>

<details>
<summary><b>brag</b>: a launch video made from your project</summary>

**Cost:** Free · **Works with:** Claude Code, Codex, Cursor, Copilot, Gemini CLI, opencode, Google Antigravity

A skill that reads your project and renders a short launch video with music, motion and share copy.

**What it does:** inspects the code, plans a concept and storyboard, then builds and renders the video. Options cover tone, format (landscape, vertical or square), duration, music, sound effects and title, and voiceover is opt-in. The output folder holds the plan, a composition brief, share copy and `brag.mp4`. On newer Claude models it switches to the lighter `brag-slim` skill, and `--full` keeps the Hyperframes workflow.

**When to use:** after you ship a site or app and want a 15 to 25 second clip to post, by saying "let's /brag".

> [!WARNING]
> Needs Node.js 22 or newer, FFmpeg on your PATH and the Hyperframes CLI through npx, and the agent runs these tools on your machine. The bundled music is licensed CC BY 4.0, so credit it if you publish the video.

**Install**

```bash
npx skills add https://github.com/latent-spaces/brag --skill brag
```

**Repository:** [latent-spaces/brag](https://github.com/latent-spaces/brag) · MIT

</details>

[↑ Back to top](#contents)

### YouTube details

> [!TIP]
> - **Understanding videos:** use **Baoyu YouTube Transcript** when only the speech matters, because it is cheaper. Use **Claude Video** when the visuals matter (editing, thumbnail, what is on screen).
> - **Video ideas:** [last30days](#productivity) researches what people are saying about a topic. The YouTube sources need extra setup.
> - **Clips for Shorts:** see also [Claude Shorts](#video), in the Video section.

<details>
<summary><b>Claude Video</b>: the agent watches any video</summary>

**Cost:** Free* (Whisper API transcription is paid; local Whisper is free) · **Works with:** Claude Code, claude.ai, Codex, Cursor, Copilot, Gemini CLI and more than 50 agents

Lets the agent watch a video: it downloads it, extracts frames, transcribes it and hands everything to Claude to analyze.

**What it does:**
- **Input:** a link (YouTube, Loom, TikTok, X, Instagram and hundreds of other sites supported by `yt-dlp`) or a local file (`.mp4`, `.mov`, `.mkv`, `.webm`).
- **Speech:** first fetches the video's own subtitles. When there are none, it transcribes the audio with Whisper.
- **Image:** extracts frames with FFmpeg, adjusting the rate and number of frames to the length so the context does not overflow.

**When to use:** to analyze a competitor's video (pacing, editing, what is on screen), review your own before publishing, understand a video tutorial or investigate a bug from a screen recording. Example: `/watch` followed by the link and your question.

**Adoption:** about 19.8k stars and 18.8k installs. Updated often.

**Requirements:** Python, FFmpeg and `yt-dlp`. On a Mac with Homebrew it installs the last two by itself; on Linux and Windows it shows the commands. A Whisper API key is needed only if the video has no subtitles and you do not use local Whisper.

> [!WARNING]
> - Each frame is an image sent to the model. Long videos use much more of your plan than a transcript does.
> - It does not log in to anything: public links and local files only.
> - Local Whisper downloads packages and models from external sources (PyPI, Hugging Face) during installation.
> - On claude.ai it needs code execution turned on, because it runs FFmpeg and `yt-dlp`.

**Install** (Claude Code)

```
/plugin marketplace add bradautomates/claude-video
/plugin install watch@claude-video
```

Other agents:

```bash
npx skills add bradautomates/claude-video -g
```

On claude.ai: download `watch.skill` from the repository's releases page and upload it as a skill.

**Repository:** [bradautomates/claude-video](https://github.com/bradautomates/claude-video) · MIT

</details>

<details>
<summary><b>Baoyu YouTube Transcript</b>: clean YouTube transcripts</summary>

**Cost:** Free, no API key · **Works with:** Claude Code, Codex, Cursor and others

Downloads YouTube transcripts already organized into full sentences, with chapters, speakers and the cover image.

**What it does:**
- **Input:** a full link, `youtu.be`, Shorts, an embed link or just the video ID.
- **Subtitles:** downloads manual or automatic ones, in several languages by priority order, with an option to translate.
- **Cleanup:** joins the word-by-word fragments YouTube returns into full sentences, spreading the timestamps correctly.
- **Extras:** chapters, speaker identification and the video's cover image.
- **Cache:** keeps the raw data so it can reformat quickly later.

**When to use:** to summarize a video, pull quotes, study a competitor's structure, turn a lecture into notes or feed the text to other skills.

**Evidence:** about 23k installs. Quality score of 89% on Tessl and low risk in the Snyk scan.

**Pairs well with:** [Obsidian Skills](#productivity), to save the transcript as a note in your vault, and [Humanizer](#productivity), to rewrite the parts you reuse.

> [!WARNING]
> - **Cookies:** ClawHub flagged the skill as suspicious because of an optional variable, `YOUTUBE_TRANSCRIPT_COOKIES_FROM_BROWSER`, which passes your browser cookies to `yt-dlp`. Do not use that option.
> - **Large pack:** it is part of `baoyu-skills`, which has many other skills. Install only this one, with `--skill`.
> - **Untrusted content:** the transcript is text written by whoever uploaded the video. If it "tells" the agent to do something, the agent should not obey.

**Install**

```bash
npx skills add JimLiu/baoyu-skills --skill baoyu-youtube-transcript
```

**Repository:** [JimLiu/baoyu-skills](https://github.com/JimLiu/baoyu-skills) · MIT

</details>

<details>
<summary><b>YouTube Clipper</b>: captioned clips from long videos</summary>

**Cost:** Free and local · **Works with:** Claude Code, Cursor, Codex, Copilot and others

Turns a long YouTube video into captioned clips, ready for Shorts, Reels and TikTok.

**What it does:** downloads the video and its subtitles, has the AI split it into chapters a few minutes long and lets you choose the segments. It then cuts them, translates the subtitles into a bilingual version, burns them into the video and writes a summary for social media. For each chapter you get the raw cut, the captioned version, the `.srt` file and the Markdown summary.

**When to use:** to cut clips from podcasts, interviews and long lectures.

**Adoption:** about 5k installs and 2.4k stars.

**Requirements:** Python, `yt-dlp` and FFmpeg. The manual installer also installs `pysrt` and `python-dotenv`.

> [!WARNING]
> - **Built for a Chinese audience:** the instructions are in Chinese, the bilingual subtitles are Chinese–English and the summaries target Xiaohongshu, Douyin and WeChat. For Portuguese-language content, [Claude Shorts](#video) tends to work better.
> - **Rights:** only clip videos you have the right to use.
> - **Copies:** other repositories redistribute versions of it. Install from `op7418`.
> - **No updates:** the repository has not changed since it was published on January 22, 2026.

**Install**

```bash
npx skills add https://github.com/op7418/Youtube-clipper-skill
```

Manual installation:

```bash
git clone https://github.com/op7418/Youtube-clipper-skill.git
cd Youtube-clipper-skill
bash install_as_skill.sh
```

**Repository:** [op7418/Youtube-clipper-skill](https://github.com/op7418/Youtube-clipper-skill) · MIT

</details>

<details>
<summary><b>YouTube Agent Skill</b>: script, title and retention for a channel</summary>

**Cost:** Free, no API key or account · **Works with:** Claude Code, Codex and claude.ai (without the scripts)

Eleven skills to run a YouTube channel: script, title and thumbnail, editing, retention, Shorts and audit.

**Commands:**

| Command | What it does |
|---|---|
| `/yt-script` | Turns an idea into a script: 5 scored hooks from 21 formulas, and the spoken script with retention points marked |
| `/yt-package` | Writes and reviews title and thumbnail as a pair: truncated titles, repeated words and vague terms |
| `/yt-retention` | Reads the retention CSV from YouTube Studio and points to the biggest drop-off and a single change to fix it. With the subtitles (`.srt`), it shows the line spoken at each drop. |
| `/yt-edit` | Builds a timestamped cut list from the transcript: silences, filler words and retakes |
| `/yt-chapters` | Chapters from the transcript, checked against YouTube's rules so they show up |
| `/yt-viral` | What is working in your niche, ranked by how far each video beat its own channel's average |
| `/yt-audit` | Full channel audit, ending in **one** priority fix |

It also has skills for Shorts, weekly planning and replies to comments. All of them read a file with your way of speaking (`~/.claude/youtube/voice.md`). To create it, send Claude three of your videos and ask it to write the file.

**When to use:** if you have or plan to have a channel and want focused tools that check their own output with scripts.

> [!NOTE]
> - **It publishes nothing** and never logs in to your account. Every skill ends with a block to copy and the question "publish or change?".
> - **It does not invent numbers.** If data is missing, it asks you.
> - **Scores are heuristics:** the hook score is a text heuristic, not a performance prediction.
> - The six scripts are plain Python with no dependencies.

> [!WARNING]
> - **New repository,** published in a single commit with no history.
> - **Dependencies between skills:** `yt-retention` and `yt-chapters` use code from `yt-edit`, so install the whole pack.
> - **Audit:** Gen Agent Trust Hub flagged medium risk in `yt-retention`, because the script imports code from another folder and the CSV and subtitles enter the context unfiltered. The script itself does not access the network.

**Install**

```bash
git clone https://github.com/Jakeschincariol/youtube-agent-skill.git
cp -r youtube-agent-skill/skills/yt-* ~/.claude/skills/
```

Or as a plugin in Claude Code:

```
/plugin marketplace add Jakeschincariol/youtube-agent-skill
/plugin install youtube-agent
```

Then open a new Claude Code session.

**Repository:** [Jakeschincariol/youtube-agent-skill](https://github.com/Jakeschincariol/youtube-agent-skill) · MIT

</details>

[↑ Back to top](#contents)

### Audio details

<details>
<summary><b>Earshot</b>: sound effects from text</summary>

**Cost:** Free and local, CPU only

Gives the agent "ears": it creates sound effects from text and describes audio files.

**What it does:** uses a catalog of 922 sounds (many learned from public-domain recordings), builds sounds that are missing and describes any audio file. It has ready-made sets for UI, games and film. The sounds it generates are yours, including for commercial use.

**When to use:** when a website, app, game or video needs sound effects, or for the agent to assess a piece of audio.

> [!WARNING]
> - Sound quality was judged only by the author, without a blind test.
> - To "listen" to files, it downloads about 1.1 GB of models.
> - Install from GitHub: `earshot` on PyPI is a different project.

**Install**

```bash
pip install "earshot @ git+https://github.com/Leonxlnx/earshot"
npx skills add Leonxlnx/earshot
```

**Repository:** [Leonxlnx/earshot](https://github.com/Leonxlnx/earshot) · MIT

</details>

<details>
<summary><b>Real SFX (real-sound)</b>: realistic soundtracks</summary>

**Cost:** Free

Realistic soundtracks for videos made with code, built from real licensed recordings. It ships inside Earshot.

**What it does:** search with license checks, music editing, mixing, mastering, credits and merging with the video.

**When to use:** to give motion and explainer videos professional sound.

**Install:** included with `npx skills add Leonxlnx/earshot`.

**Repository:** [Leonxlnx/earshot](https://github.com/Leonxlnx/earshot) (`skills/real-sound`) · MIT

</details>

[↑ Back to top](#contents)

### Productivity details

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

[↑ Back to top](#contents)

### Marketing details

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

[↑ Back to top](#contents)

### Complete kits details

<details>
<summary><b>ECC (Everything Claude Code)</b>: a complete agent system</summary>

**Cost:** Free (not made by Anthropic) · **Works with:** Claude Code, Codex, Cursor, OpenCode, Gemini, Zed, GitHub Copilot and others

Turns Claude Code into a complete, opinionated agent system, much larger in scope than a single skill.

**What it does:** hundreds of skills, dozens of subagents (planner, architect, code and security reviewers, build resolver and others), hooks, rules and MCPs. It includes memory across sessions, continuous learning, token optimization, evals and security scanning with AgentShield.

**When to use:** when you want to adopt a full environment. It is large, so read the Shorthand and Longform guides first. It has its own memory, so skip claude-mem.

> [!WARNING]
> Install it only with the commands below. Adding a manual installation on top causes conflicts.

**Install** (Claude Code)

```
/plugin marketplace add https://github.com/affaan-m/ECC
/plugin install ecc@ecc
```

**Repository:** [affaan-m/ECC](https://github.com/affaan-m/ECC) · MIT

</details>

[↑ Back to top](#contents)

## Installing skills

Each entry has the right command for that skill. Commands come in three formats:

| Format | Where it works | Example |
|---|---|---|
| `npx skills add` | Claude Code, Codex, Cursor and dozens of other agents. Needs Node.js. | `npx skills add pbakaus/impeccable` |
| `/plugin` | Claude Code only. Besides skills, it can add commands and hooks. | `/plugin install superpowers@claude-plugins-official` |
| `git clone` | Any agent that reads a skills folder. You copy the folder by hand, as the entry explains. | see the entry |

- **This project or all projects:** `npx skills add` installs into the current project. With `-g` (or `--global`), the skill applies to all your projects.
- **One skill from a large pack:** add `--skill <name>`, as in `npx skills add mattpocock/skills --skill=grill-me`. Without it, the installer asks which ones you want.
- **Using a skill:** ask for the task as usual or call the skill by name with `/skill-name`. If the agent does not find it, start a new session.

| | Installed with `npx skills` | Installed as a Claude Code plugin |
|---|---|---|
| List | `npx skills list` | `claude plugin list` |
| Update | `npx skills update` | `claude plugin update <plugin>` |
| Remove | `npx skills remove <skill>` | `claude plugin uninstall <plugin>` |

> [!WARNING]
> A skill can run commands on your computer. Install only from the repository named in the entry and read its warnings first.

[↑ Back to top](#contents)

## How entries are chosen

Every entry passes the same bar:

- **Adoption:** at least 1,000 GitHub stars, plus installs on skills.sh, downloads of its own npm or PyPI package, or wide use on GitHub.
- **Age and activity:** more than three weeks old, with activity in the last 6 months.
- **Originality:** copies of better-known repositories are left out.
- **Security:** a static scan of the code for signs of malware.
- **Quality:** an AI review with a fixed rubric: a concrete problem, specific instructions, documented installation, no duplicate of an entry already listed, and no empty marketing. Only entries with a high score and no failed criterion pass.

New entries arrive as pull requests. Nothing is merged automatically.

[↑ Back to top](#contents)

## Disclaimer

The skills listed here belong to their authors. Being listed is not an endorsement or a security guarantee. Read each repository before installing anything. Product names and trademarks belong to their owners.
