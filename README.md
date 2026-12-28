# SkillsHub

The best skills, MCP servers, plugins, CLIs and apps for coding agents such as Claude Code, Codex and Cursor, in one place and updated every week. Every entry meets the same bar for adoption, quality and security.

A **skill** is a package of instructions, sometimes with scripts, that teaches an agent how to do a specific task. MCP servers, plugins and CLIs give the agent new tools or commands, and apps run alongside it. The catalog is split into [areas](#areas), one file each. Every area file starts with a table, one row per entry: its type, what it does, what it is good for, the install command and the cost. The full notes and caveats for each entry come after the table. New entries must be installable and show real adoption: installs on skills.sh, downloads of their own npm or PyPI package, or wide use on GitHub. They must also pass a static malware scan and get a high score in an AI review with a fixed rubric. A bot looks for candidates every week and proposes them in a pull request. Nothing is merged automatically.

<!-- STATS-START -->**190 entries** · list last changed on 2026-12-28<!-- STATS-END -->

> [!WARNING]
> Install only from the repository linked in each entry. Fake copies of popular skills and plugins that contain malware have been found.

> [!TIP]
> **For AI agents:** the catalog is split into one file per area, listed in [Areas](#areas). Each file starts with a table, one row per entry, followed by the full notes for each entry.
>
> - **To review every entry:** if you can run commands, run `git clone --depth 1 https://github.com/gabecarloss/SkillsHub` and read every file in `catalog/` in full. Do not rely on the summary of a web page read.
> - **If you can only read web pages:** open each area's **raw** link in the [Areas](#areas) table. Each area's table fits in a single read.
>
> To suggest tools for a project, match the project's stack and current tasks against the **Good for** column, recommend only the few entries that clearly fit, give the command from the **Install** column, and do not recommend two entries listed together in [Pick one, not both](#pick-one-not-both). Each entry's notes and caveats follow the table in its area file.

## Contents

- [Areas](#areas)
- [Find by goal](#find-by-goal)
- [Pick one, not both](#pick-one-not-both)
- [Installing skills](#installing-skills)
- [How entries are chosen](#how-entries-are-chosen)

## Areas

One file per area, with a table of its entries first and the full notes after it. **Type** is Skill, MCP server, Plugin, CLI or App. `*` in the Cost column means optional paid parts or restrictions, explained in the entry's notes.

<!-- AREAS-START -->
| Area | What it covers | Entries | Types | Read in one fetch |
|---|---|---|---|---|
| [🔒 Security](catalog/security.md) | Security audits, security review and release hardening. | 8 | 4 Skills · 1 MCP server · 3 CLIs | [raw](https://raw.githubusercontent.com/gabecarloss/SkillsHub/main/catalog/security.md) |
| [🎨 Frontend](catalog/frontend.md) | UI design, CSS and animation, 3D, mobile apps, design systems, diagrams and slide decks. | 40 | 37 Skills · 1 MCP server · 1 Plugin · 1 CLI | [raw](https://raw.githubusercontent.com/gabecarloss/SkillsHub/main/catalog/frontend.md) |
| [🗄️ Backend](catalog/backend.md) | Cloud platforms, databases, payments, MCP servers and WordPress. | 11 | 6 Skills · 3 MCP servers · 2 Plugins | [raw](https://raw.githubusercontent.com/gabecarloss/SkillsHub/main/catalog/backend.md) |
| [🧪 Testing](catalog/testing.md) | Browser testing and automation, end-to-end tests on web and mobile, and scraping. | 10 | 2 Skills · 2 MCP servers · 6 CLIs | [raw](https://raw.githubusercontent.com/gabecarloss/SkillsHub/main/catalog/testing.md) |
| [🧹 Code quality](catalog/code-quality.md) | Leaner code, current library docs, code review and .NET. | 9 | 4 Skills · 3 MCP servers · 1 Plugin · 1 CLI | [raw](https://raw.githubusercontent.com/gabecarloss/SkillsHub/main/catalog/code-quality.md) |
| [⚙️ Workflow and engineering](catalog/workflow-and-engineering.md) | Engineering process, planning, session memory, skill authoring, multi-agent work, large codebases and game development. | 45 | 23 Skills · 9 MCP servers · 4 Plugins · 6 CLIs · 3 Apps | [raw](https://raw.githubusercontent.com/gabecarloss/SkillsHub/main/catalog/workflow-and-engineering.md) |
| [🤖 AI and machine learning](catalog/ai-and-machine-learning.md) | Evals, model training, the Gemini API and agent testing. | 5 | 4 Skills · 1 CLI | [raw](https://raw.githubusercontent.com/gabecarloss/SkillsHub/main/catalog/ai-and-machine-learning.md) |
| [🎬 Video](catalog/video.md) | Video made with code, editing, clips for Shorts, motion graphics and video ads. | 20 | 19 Skills · 1 CLI | [raw](https://raw.githubusercontent.com/gabecarloss/SkillsHub/main/catalog/video.md) |
| [📺 YouTube](catalog/youtube.md) | Transcripts, video analysis, clips and channel scripts. | 5 | 5 Skills | [raw](https://raw.githubusercontent.com/gabecarloss/SkillsHub/main/catalog/youtube.md) |
| [🔊 Audio](catalog/audio.md) | Sound effects, soundtracks and audio mixing. | 2 | 1 Skill · 1 CLI | [raw](https://raw.githubusercontent.com/gabecarloss/SkillsHub/main/catalog/audio.md) |
| [📝 Productivity](catalog/productivity.md) | Writing, notes, office documents, research, learning and Google Workspace. | 23 | 14 Skills · 6 MCP servers · 1 Plugin · 1 CLI · 1 App | [raw](https://raw.githubusercontent.com/gabecarloss/SkillsHub/main/catalog/productivity.md) |
| [📣 Marketing](catalog/marketing.md) | Marketing copy, SEO, app store optimization and social media. | 11 | 9 Skills · 2 Plugins | [raw](https://raw.githubusercontent.com/gabecarloss/SkillsHub/main/catalog/marketing.md) |
| [📦 Complete kits](catalog/complete-kits.md) | Full agent setups that bundle skills, subagents, hooks and memory. | 1 | 1 Plugin | [raw](https://raw.githubusercontent.com/gabecarloss/SkillsHub/main/catalog/complete-kits.md) |
<!-- AREAS-END -->

[↑ Back to top](#contents)

## Find by goal

| I want to… | Use |
|---|---|
| Audit the security of my code | [Cloudflare Security Audit](catalog/security.md) |
| Build a new UI that does not look AI-made | [Taste Skill](catalog/frontend.md) (more polished) or [Hallmark](catalog/frontend.md) (faster) |
| Review and refine an existing UI | [Impeccable](catalog/frontend.md) |
| Check a UI against best practices and accessibility | [Web Design Guidelines](catalog/frontend.md) |
| Fluid, Apple-style animations and gestures | [Apple Design](catalog/frontend.md) |
| Have the agent use current browser features instead of libraries | [Modern Web Guidance](catalog/frontend.md) |
| A consistent look from the start | [Awesome DESIGN.md](catalog/frontend.md) |
| Correct 3D code | [Three.js Skills](catalog/frontend.md) |
| Have the agent test the app in a browser | [agent-browser](catalog/testing.md) or [Playwright CLI](catalog/testing.md) |
| Less unnecessary code | [Ponytail](catalog/code-quality.md) |
| Have the agent use current library documentation | [Context7](catalog/code-quality.md) |
| Clarify the request before the agent writes code | [Grilling](catalog/workflow-and-engineering.md) or [Brainstorming](catalog/workflow-and-engineering.md) |
| Write a ready-to-paste prompt for another AI tool | [Prompt Master](catalog/workflow-and-engineering.md) |
| Have the agent follow an engineering process | [Superpowers](catalog/workflow-and-engineering.md) (automatic) or [Matt Pocock Skills](catalog/workflow-and-engineering.md) (on demand) |
| Create or improve my own skills | [Skill Creator](catalog/workflow-and-engineering.md) |
| Understand a large codebase | [Graphify](catalog/workflow-and-engineering.md) |
| Memory across sessions | [claude-mem](catalog/workflow-and-engineering.md) |
| Discover new skills | [find-skills](catalog/workflow-and-engineering.md) |
| Measure the quality of a chatbot, RAG app or agent I am building | [DeepEval](catalog/ai-and-machine-learning.md) |
| Train, evaluate or publish models on Hugging Face | [Hugging Face Skills](catalog/ai-and-machine-learning.md) |
| Make video with code | [Remotion Skills](catalog/video.md) or [HyperFrames](catalog/video.md) |
| A short film with a striking look | [Lemo-Opuscar](catalog/video.md) |
| Cut clips from long videos | [Claude Shorts](catalog/video.md) or [YouTube Clipper](catalog/youtube.md) |
| Have the agent watch a video (frames and speech) | [Claude Video](catalog/youtube.md) |
| Get the transcript of a YouTube video | [Baoyu YouTube Transcript](catalog/youtube.md) |
| Script, title and retention for my channel | [YouTube Agent Skill](catalog/youtube.md) |
| Sound effects from text | [Earshot](catalog/audio.md) |
| Make a text sound less AI-written | [Humanizer](catalog/productivity.md) |
| Have the agent work in my Obsidian vault | [Obsidian Skills](catalog/productivity.md) |
| Read or create PDF, Word, PowerPoint and Excel files | [Document skills](catalog/productivity.md) |
| Learn a topic over several weeks | [teach](catalog/productivity.md) |
| Find out what people are saying about a topic right now | [last30days](catalog/productivity.md) |
| Market my product | [Corey Haines Marketing Skills](catalog/marketing.md) |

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
