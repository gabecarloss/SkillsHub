# ⚙️ Workflow and engineering

Engineering process, planning, session memory, skill authoring, multi-agent work, large codebases and game development.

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
| [Unity Skills](https://github.com/Unity-Technologies/skills) | Skill | Unity Editor skills: UI, audio, web builds, multiplayer, UGS | unity, game dev, c#, urp | `npx skills add Unity-Technologies/skills` | Free |
| [Task Observer](https://github.com/rebelytics/one-skill-to-rule-them-all) | Skill | Turns session corrections into reviewed skill updates | any project, skill improvement | `npx skills@1.8.1 add rebelytics/one-skill-to-rule-them-all --skill task-observer` | Free |
| [Replica Skill](https://github.com/Jakeschincariol/replica-skill) | Skill | Clean-room app rebuild pipeline with tests and parity score | app cloning, saas, playwright, product research | `/plugin marketplace add Jakeschincariol/replica-skill` | Free |
| [Thinking Skills](https://github.com/tjboudreaux/cc-thinking-skills) | Skill | 28 reasoning frameworks for decisions, debugging and risk | any project, decisions, debugging | `npx skills add tjboudreaux/cc-thinking-skills` | Free |
| [Rust Anything](https://github.com/erkamyaman/rust-anything) | CLI | Port code to Rust and check it against the original | rust, migration, performance | `cargo install rust-anything` | Free |
| [tstack](https://github.com/t3dotgg/tstack) | Skill | Skills to file, babysit, review and merge PRs | pull requests, code review, github | `git clone https://github.com/t3dotgg/tstack` | Free |
| [Khazix Skills](https://github.com/KKKKhazix/khazix-skills) | Skill | Doc and memory cleanup, goal briefs, multi-model review | any project, docs cleanup, goals, code review | `/plugin marketplace add KKKKhazix/khazix-skills` | Free |
| [n8n Skills](https://github.com/czlonkowski/n8n-skills) | Skill | 14 skills for building n8n workflows with n8n-mcp | n8n, workflow automation, mcp | `/plugin marketplace add czlonkowski/n8n-skills` | Free |
| [Context Mode](https://github.com/mksglu/context-mode) | Plugin | Sandbox and search that keep tool output out of context | token cost, logs, long sessions | `/plugin marketplace add mksglu/context-mode` | Free* |
| [Pinky](https://github.com/DIYgod/pinky) | App | Agents operate your real phone, with approvals | mobile, ios, android, phone tasks | `brew install --cask diygod/tap/pinky` | Free* |
| [kicad-happy](https://github.com/aklofas/kicad-happy) | Skill | KiCad schematic and PCB review, EMC, SPICE, BOM | kicad, pcb design, electronics | `/plugin marketplace add aklofas/kicad-happy` | Free* |
| [MATLAB MCP Server](https://github.com/matlab/matlab-mcp-server) | MCP server | Run and check MATLAB code from your agent | matlab, numerical computing, simulation | `go install github.com/matlab/matlab-mcp-server/cmd/matlab-mcp-server@latest` | Free* |
| [Darwin Skill](https://github.com/alchaincyf/darwin-skill) | Skill | Score and evolve your skills with blind A/B runs | agent skills, evals, skill tuning | `npx skills add alchaincyf/darwin-skill` | Free |
| [Azure DevOps MCP Server](https://github.com/microsoft/azure-devops-mcp) | MCP server | Azure DevOps work items, repos and pipelines from the agent | azure devops, work items, pipelines | `npx -y @azure-devops/mcp {organization}` | Free* |
| [Unity MCP](https://github.com/IvanMurzak/Unity-MCP) | MCP server | Agent edits Unity scenes, assets, C# and tests via MCP | unity, game dev, c#, mcp | `npm install -g unity-mcp-cli` | Free |
| [JS Mastery Skills](https://github.com/jsmastery-pro/skills) | Skill | Spec-driven workflow from scope to shipped code | any project, planning, specs | `npx skills@latest add jsmastery-pro/skills -a claude-code` | Free |
| [Xcode Build Optimization](https://github.com/AvdLee/Xcode-Build-Optimization-Agent-Skill) | Skill | Benchmark and speed up Xcode builds with approval gates | xcode, swift, build performance | `npx skills add https://github.com/avdlee/xcode-build-optimization-agent-skill` | Free |
| [GitLab MCP Server](https://github.com/zereight/gitlab-mcp) | MCP server | GitLab MRs, issues and pipeline logs from the agent | gitlab, merge requests, ci pipelines | `npm install -g @zereight/mcp-gitlab` | Free |
| [fastsh](https://github.com/QwinkleTee/fastsh) | MCP server | Fast Windows command runner and MCP server for agents | windows, shell, mcp, batch commands | — | Free |
| [IWE](https://github.com/iwe-org/iwe) | CLI | Markdown notes as a graph your agent can query | markdown, notes, agent memory, mcp | `brew install iwe-org/iwe/iwe` | Free* |
| [DSH Go](https://github.com/ccch1mneyyy/dsh-Go) | App | Run and watch many coding agents from your phone | mobile, remote agents, ssh, multi-agent | — | Free |

`*` in the Cost column means optional paid parts or restrictions, explained in the entry's notes below.

## Details

The full notes for each entry, in the same order as the table.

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

[Grilling](workflow-and-engineering.md) and [teach](productivity.md) are also part of the pack.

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

**Grilling vs Brainstorming:** both clarify the request before coding. Grilling runs on demand and records decisions in the repository. [Brainstorming](workflow-and-engineering.md) is automatic and ends in a spec and a plan. Pick one.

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
> - **If you already use [Superpowers](workflow-and-engineering.md),** do not install it again: it is already in the pack.
> - **Installed on its own,** it calls `writing-plans` at the end, so install both.
> - **It overlaps with [Grilling](workflow-and-engineering.md):** both clarify the request before coding, so pick one.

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

**Pairs well with:** [Superpowers](workflow-and-engineering.md), which has its own skill for creating and testing skills (pick one of the two for that). Its tests also serve as evidence before giving one of your own skills a ⭐ rating.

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

**Compared with Grilling and Brainstorming:** Prompt Master produces a **prompt** for you to paste into another tool, with few questions. [Grilling](workflow-and-engineering.md) and [Brainstorming](workflow-and-engineering.md) keep the conversation going until the plan is settled and then carry it out in the agent itself.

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

<details>
<summary><b>Unity Skills</b>: Unity's own skills for editor, build and game services</summary>

**Cost:** Free · **Works with:** Claude Code, GitHub Copilot, Cursor, Cline and other agents that read skills

Unity's collection of skills for working in a Unity project, covering UI, physics, audio, URP, WebGL builds, multiplayer and Unity Gaming Services.

**What it does:** each skill drives the open Unity Editor through the Unity CLI and points the agent at the docs for your project's Unity version. Skills ask for a baseline and a restore point before changes and stop at checkpoints for your approval. Examples include optimize-audio, optimize-web, build-multiplayer-game, build-live-game, migrate-birp-to-urp and implement-in-app-purchases.

**When to use:** when you ask your agent to change or fix something in a Unity project, such as shrinking a web build, setting up in-app purchases or fixing blurry pixel art.

> [!WARNING]
> The skills run Unity CLI commands against your open Editor and project, and some use WebFetch for documentation. They work best with the Unity CLI installed, and the unity-cli skill mentions a shell install script for it. Claude Code and Codex users can install Unity's official plugin instead, which ships the same skills. Specific to Unity.

**Install**

```bash
npx skills add Unity-Technologies/skills
```

**Repository:** [Unity-Technologies/skills](https://github.com/Unity-Technologies/skills)

</details>

<details>
<summary><b>Task Observer</b>: turns session corrections into reviewed skill updates</summary>

**Cost:** Free · **Works with:** Claude Code, Claude apps (web, desktop, Cowork)

A meta-skill that watches your work sessions and proposes small updates to your skills, each with its evidence and a written reason.

**What it does:** it logs corrections, repeated workflows and gaps as observation files, then proposes edits to existing skills or flags repeating work as new skill candidates. Changes are staged and nothing touches a skill until you approve and install it. It also checks new skills against cross-cutting principles it has collected.

**When to use:** when you keep correcting the same behavior across sessions and want those fixes to end up in your skills.

> [!WARNING]
> Installing the skill alone is not enough: add the activation block from the repository to your CLAUDE.md and, in Claude Code, a session-start hook that runs a command in every session. The skill writes observation files to a workspace folder and ships helper bash scripts. An optional, experimental plugin adds a turn-end hook.

**Install**

```bash
npx skills@1.8.1 add rebelytics/one-skill-to-rule-them-all --skill task-observer
```

**Repository:** [rebelytics/one-skill-to-rule-them-all](https://github.com/rebelytics/one-skill-to-rule-them-all) · CC-BY-4.0

</details>

<details>
<summary><b>Replica Skill</b>: rebuild an app clean-room, then fix what users hate</summary>

**Cost:** Free · **Works with:** Claude Code (a single SKILL.md can also be pasted into any chat)

Eleven skills that map an existing app, rebuild its features and flows in your own code, test the clone and plan a launch.

**What it does:** it covers recon, architecture, design tokens, build, backend, Playwright tests, a parity score against the original, review mining for user complaints, rebranding, launch copy and deploy. Standard-library Python tools handle the layout diff, parity score, contrast check and review ranking, and none of them touch the network.

**When to use:** when you want your own version of an app category, or want to find out what an app's users dislike before deciding to build a competitor.

> [!WARNING]
> Runs Python scripts on your machine (Python 3.8 or newer). The skills rebuild features and flows only, never the original's code, logo, copy or content, and they restrict research to public sources and your own account. Check the original product's terms and local law before shipping. New repository.

**Install**

```bash
/plugin marketplace add Jakeschincariol/replica-skill
/plugin install replica-skill@replica-skill
```

**Repository:** [Jakeschincariol/replica-skill](https://github.com/Jakeschincariol/replica-skill) · MIT

</details>

<details>
<summary><b>Thinking Skills</b>: 28 reasoning frameworks for decisions and debugging</summary>

**Cost:** Free · **Works with:** Claude Code, GitHub Copilot, Codex, Cursor and other Agent Skills tools

A catalog of 28 skills that give an agent a fixed procedure for diagnosing problems, making decisions and managing risk.

**What it does:** each skill lists when to use it and when not to, a numbered procedure, an output format and a verification step. Examples are scientific method for localizing bugs, pre-mortem for launch plans, reversibility for architecture decisions, theory of constraints for bottlenecks and red team for authorized security review. A router skill picks none, one or up to three frameworks for the problem.

**When to use:** when a task needs a clear reasoning frame, such as a vague request, a costly decision or a hard-to-find bug.

> [!NOTE]
> The skills are manual-only, so the agent runs one only when you name it, for example: Use thinking-pre-mortem to stress-test this launch plan. The repository's own audit rates the measured gain as provisional.

**Install**

```bash
npx skills add tjboudreaux/cc-thinking-skills
```

**Repository:** [tjboudreaux/cc-thinking-skills](https://github.com/tjboudreaux/cc-thinking-skills) · MIT

</details>

<details>
<summary><b>Rust Anything</b>: port to Rust and check against the original</summary>

**Cost:** Free, runs locally with no account or telemetry · **Works with:** Claude Code, Codex

A CLI, skill and MCP server that record how your original program behaves and replay the same inputs against the Rust port.

**What it does:** profiles hot functions, bridges one unit at a time, records the original's behavior, then runs `diff`, `bench` and `gate` on the port. It supports TypeScript, JavaScript, Python, Go, Ruby, Java, C, PHP, C#, Kotlin, PowerShell and Swift. It can also start a new Rust CLI from a spec you approve.

**When to use:** when you rewrite or port code to Rust, or want a slow function to run faster in Rust.

> [!WARNING]
> It is a CLI that runs on your machine and builds and executes code in your project, so use it in a project you trust. The repository is new (created in November 2026). A passing gate does not cover inputs that were never tested.

**Install**

```bash
cargo install rust-anything
rust-anything doctor
```

**Repository:** [erkamyaman/rust-anything](https://github.com/erkamyaman/rust-anything) · MIT

</details>

<details>
<summary><b>tstack</b>: skills that take a change to a merged PR</summary>

**Cost:** Free · **Works with:** Claude Code, Codex

Ten skills for filing, reviewing, babysitting and merging pull requests.

**What it does:** `file-pr` writes a short PR that leads with the problem. `babysit-pr` watches CI and review bots and fixes real findings. `modernize` rebases an old PR and decides whether it should still exist. `takeover` finishes someone else's PR and keeps their credit. `council` and `sol-loop` loop reviews across models. `full-send` runs the whole path to a merge, and `full-stop` stops when the PR is ready.

**When to use:** when you say "file a PR", "babysit", "modernize", "take over" or "full send".

> [!WARNING]
> `full-send` can merge PRs and force-push your branch without asking, so use it only when you mean it. The skills need an authenticated GitHub CLI and Python 3, and `council` and `sol-loop` need subagents on other providers' models. Some skills call others, so install all of them. The repository was created in October 2026.

**Install**

```bash
git clone https://github.com/t3dotgg/tstack
cp -R tstack/skills/* ~/.claude/skills/
```

**Repository:** [t3dotgg/tstack](https://github.com/t3dotgg/tstack) · MIT

</details>

<details>
<summary><b>Khazix Skills</b>: doc cleanup, goal writing, multi-model help and research</summary>

**Cost:** Free · **Works with:** Claude Code, Codex and other agents that support Agent Skills

A pack of seven skills from one maintainer, covering project knowledge cleanup, goal briefs, calling other agent CLIs, disk analysis, research reports and long-form writing.

**What it does:** `neat-freak` aligns project docs, rule files and agent memory with the real code state after a work session. `leader` turns a vague idea into a goal brief for `/goal` mode. `agent-cast` calls other AI CLIs on your machine to plan, review or do work in a separate copy. `storage-analyzer` scans a disk and sorts cleanup candidates. `hv-analysis` writes a long research report. `khazix-writer` writes Chinese long-form articles in the author's style, and `aihot` fetches an AI news digest.

**When to use:** after a coding session to tidy docs and memory, before a long autonomous run to write its goal, or when you want a second model to review your plan or diff.

> [!WARNING]
> `agent-cast` runs other agent command-line tools installed on your machine, and `storage-analyzer` scans your disk and can move files to the trash from a local web page. The skill text is mostly in Chinese, and `khazix-writer` is built for Chinese articles.

**Install**

```bash
/plugin marketplace add KKKKhazix/khazix-skills
/plugin install khazix-skills@khazix-skills
```

**Repository:** [KKKKhazix/khazix-skills](https://github.com/KKKKhazix/khazix-skills) · MIT

</details>

<details>
<summary><b>n8n Skills</b>: 14 skills for building n8n workflows</summary>

**Cost:** Free · **Works with:** Claude Code

A plugin bundling 14 skills, a router skill and hooks that teach your agent to build n8n workflows with the n8n-mcp server.

**What it does:** covers expression syntax, n8n-mcp tool usage, workflow patterns, validation errors, node configuration, Code nodes in JavaScript and Python, error handling, binary data, sub-workflows, AI agents and self-hosting. Hooks surface the right skill when the agent calls workflow tools.

**When to use:** when you build or debug n8n workflows with an agent, for example a webhook to Slack flow or a failing validation.

> [!WARNING]
> Needs the n8n-mcp MCP server installed and configured first. The plugin installs hooks that run shell commands on your machine around workflow tool calls, and its mcp.json refers to a hosted n8n-mcp endpoint. Read the hook scripts before enabling.

**Install**

```bash
/plugin marketplace add czlonkowski/n8n-skills
```

**Repository:** [czlonkowski/n8n-skills](https://github.com/czlonkowski/n8n-skills) · MIT

</details>

<details>
<summary><b>Context Mode</b>: keep tool output out of the context window</summary>

**Cost:** Free* (the plugin is free; the separate hosted Context Mode Gateway needs its own account and subscription) · **Works with:** Claude Code, Codex, Gemini CLI, Copilot CLI, OpenCode, Pi, OMP and other agents

A local plugin that runs tool work in a sandbox and returns only the part the agent asks for.

**What it does:** executes commands and scripts in a local sandbox, indexes the full output in a SQLite FTS5 database under `~/.context-mode`, and answers searches over it. Code Mode lets the agent write a short script so only the script's output enters the context. It includes `ctx-stats`, `ctx-doctor` and `ctx-upgrade` commands, and the README reports zero telemetry.

**When to use:** when long sessions fill up with logs, file reads, web pages or command output and the agent loses track.

> [!WARNING]
> Installs hooks and a local MCP server, and runs sandboxed code on your machine. The license is Elastic-2.0 (source-available, not OSI open source).

**Install**

```bash
/plugin marketplace add mksglu/context-mode
/plugin install context-mode@context-mode
```

**Repository:** [mksglu/context-mode](https://github.com/mksglu/context-mode) · Elastic-2.0

</details>

<details>
<summary><b>Pinky</b>: let agents operate your real phone, with approvals</summary>

**Cost:** Free* · **Works with:** Claude Code, Claude Desktop, Codex, Cursor and any agent that can use MCP servers

A desktop app that exposes your iPhone or Android phone to an agent over MCP, while you watch, approve risky steps and take over.

**What it does:** gives the agent phone tools such as phone_connect, phone_tap, phone_type, phone_swipe, phone_observe and phone_release. Approvals are enforced by Pinky's gateway, so the agent cannot approve itself. Payments wait for your click by default, banking and password-manager apps are hidden from agents, and every run is recorded with screenshots and a screen recording on your computer. It also runs tasks by itself with a model you choose, including in its app on the phone.

**When to use:** when a task has to happen on a phone, such as reordering from an app, reading a list across screens or testing an app on real hardware, and you want to see each step and approve the risky ones.

> [!WARNING]
> This app runs on your computer and controls a real phone, so it can act in your apps. Android needs a companion app on the phone, and iPhone setup depends on the iOS version. The Windows installer is not signed yet. Pinky sends anonymous usage statistics and crash reports unless you turn them off in Settings or set DO_NOT_TRACK=1. The model service you pick for Pinky's own tasks has its own fees. The repository was created in November 2026, so it is new.

**Install**

```bash
brew install --cask diygod/tap/pinky
```

Or download the installer for your system from the repository's latest release.

**Repository:** [DIYgod/pinky](https://github.com/DIYgod/pinky) · Apache-2.0

</details>

<details>
<summary><b>kicad-happy</b>: KiCad design review, EMC, SPICE and BOM sourcing skills</summary>

**Cost:** Free* · **Works with:** Claude Code, Codex, GitHub Copilot CLI, Google Antigravity, opencode

A set of skills that lets your agent review KiCad schematics and PCB layouts and prepare boards for fabrication.

**What it does:** parses schematics, PCBs and Gerbers into structured data, finds subcircuits and power trees, and runs EMC pre-compliance checks and SPICE simulations. It also extracts specs from datasheet PDFs, searches DigiKey, Mouser, LCSC and element14 for parts, manages the BOM, and covers JLCPCB and PCBWay ordering rules.

**When to use:** when you ask it to review a KiCad project, check a board before fab, debug a schematic, source parts or export a BOM. The skill triggers on .kicad_sch, .kicad_pcb and similar files.

> [!WARNING]
> Runs Python scripts on your machine. The distributor skills use API keys for services such as DigiKey and download datasheets from the network. SPICE runs need a simulator such as ngspice installed. EMC findings marked heuristic are screening, not a compliance result.

**Install**

```bash
/plugin marketplace add aklofas/kicad-happy
/plugin install kicad-happy@kicad-happy
```

**Repository:** [aklofas/kicad-happy](https://github.com/aklofas/kicad-happy) · MIT

</details>

<details>
<summary><b>MATLAB MCP Server</b>: run and check MATLAB code from your agent</summary>

**Cost:** Free* (needs a MATLAB license) · **Works with:** Claude Code, Claude Desktop, GitHub Copilot in VS Code, Codex

The official MCP server from MathWorks that lets an AI agent drive a local MATLAB installation.

**What it does:** starts and quits MATLAB, writes and runs MATLAB code, and checks your MATLAB code for style and correctness. You can set options such as the initial working folder through server arguments.

**When to use:** when your project uses MATLAB and you want the agent to run and verify code instead of guessing.

> [!WARNING]
> Runs a local program that executes MATLAB code on your machine. It needs MATLAB R2021a or later installed and on your PATH, which is licensed separately by MathWorks. Per the README, use is only permitted under the MathWorks Software License Agreement, and one server must not be shared by multiple users. The README also has a Data Collection section, so read it first.

**Install**

```bash
go install github.com/matlab/matlab-mcp-server/cmd/matlab-mcp-server@latest
claude mcp add --transport stdio matlab -- /fullpath/to/matlab-mcp-server-binary
```

Prebuilt binaries for Windows, Linux and macOS are also available from the repository's GitHub Releases.

**Repository:** [matlab/matlab-mcp-server](https://github.com/matlab/matlab-mcp-server)

</details>

<details>
<summary><b>Darwin Skill</b>: test and evolve your own skills</summary>

**Cost:** Free · **Works with:** Claude Code and other agents that support skills

A skill that scores your SKILL.md files and improves them only when real runs show a gain.

**What it does:** runs a free health check over your skills, then runs each skill against a bare-model baseline and has independent judges blind-compare the outputs. A script decides keep or revert using fixed rules, ties go to the shorter version, and a held-out test set guards against tuning to the tests. Changes are made on a git branch and rolled back with git revert.

**When to use:** when you ask to optimize a skill, score it or run a skill health check, for example after a model upgrade or when you have many skills and want to know which help.

**Pairs well with:** Skill Creator. Use that to create a skill and this one to evolve it.

> [!WARNING]
> Spawns several sub-agents per test and edits your skill files, so it uses extra tokens. It pauses for your approval at the test set, the baseline and the final diff. The health check costs almost nothing. It also runs the bundled scripts/darwin.py on your machine.

**Install**

```bash
npx skills add alchaincyf/darwin-skill
```

**Repository:** [alchaincyf/darwin-skill](https://github.com/alchaincyf/darwin-skill) · MIT

</details>

<details>
<summary><b>Azure DevOps MCP Server</b>: Azure DevOps work items, repos and pipelines for your agent</summary>

**Cost:** Free* (requires an Azure DevOps organization) · **Works with:** VS Code with GitHub Copilot, Visual Studio 2022, Codex, Claude Code, Cursor, OpenCode, Kilo Code

Microsoft's MCP server that lets an agent work with Azure DevOps.

**What it does:** exposes tools for projects, work items, repositories, pull requests, pipelines and builds, wikis, test plans, and advanced security. Prompts such as "List my work items for project 'Contoso'" or "Create a wiki page" map to those tools. The local server can load only the tool groups you need with the `-d` domains option.

**When to use:** when your team tracks work in Azure DevOps and you want the agent to read or update it directly. The repository recommends Microsoft's hosted remote server for most setups and keeps this local stdio server for cases that need it.

> [!WARNING]
> Requires an Azure DevOps organization and a Microsoft account with access to it. The local server runs on your machine through npx and can change work items, wikis and repositories. The npm package is published without provenance.

**Install**

```bash
npx -y @azure-devops/mcp {organization}
```

**Repository:** [microsoft/azure-devops-mcp](https://github.com/microsoft/azure-devops-mcp) · MIT

</details>

<details>
<summary><b>Unity MCP</b>: AI agent tools for the Unity Editor</summary>

**Cost:** Free · **Works with:** Claude Code, Codex, Cursor, GitHub Copilot, Gemini and other MCP clients

An MCP server, Unity package and CLI that connect your agent to the Unity Editor and to a running game.

**What it does:** exposes tools to read and change scenes, prefabs and assets, run C# in the Editor, run tests, take screenshots and read the console. Any C# method can be turned into a tool. The `unity-mcp-cli` command installs the plugin into a project and configures your agent.

**When to use:** for Unity projects where you want the agent to edit scenes and prefabs, fix failing EditMode tests, or inspect console errors.

> [!WARNING]
> Runs a local server and a Unity plugin on your machine, and its C# execution tool can run code in the Editor. The local server starts with auth `none` and listens only on 127.0.0.1, so switch to `token` if others use the machine. The Cloud connection option needs a browser sign-in. Requires Unity 2022.3 or newer and Node.js 22.14 or newer for the CLI.

**Install**

```bash
npm install -g unity-mcp-cli
unity-mcp-cli install-plugin ./MyUnityProject
```

**Repository:** [IvanMurzak/Unity-MCP](https://github.com/IvanMurzak/Unity-MCP) · Apache-2.0

</details>

<details>
<summary><b>JS Mastery Skills</b>: a spec-driven workflow from scope to shipped code</summary>

**Cost:** Free · **Works with:** Claude Code, Codex, Cursor, Gemini CLI and other Agent Skills clients

Nine skills, one per phase, that take a change from a rough idea to verified and documented code.

**What it does:** `/scope` plans the work, `/audit` writes the AGENTS.md context files, `/architect` records a design decision as a spec, `/develop` builds from that spec, `/check` verifies the running app or reviews the diff on a second model, `/test` writes tests, `/document` writes PR text and changelogs, `/sync` keeps docs current, and `/debug` finds the root cause of a bug. State lives in files, so work continues across sessions.

**When to use:** when you want a repeatable process for a new product or a feature in an existing codebase. You can run only the phases a change needs, for example `/debug` alone for a bug.

> [!NOTE]
> The skills write files into your repository (docs/specs, docs/scope, AGENTS.md), so review the diff after each run.

**Install**

```bash
npx skills@latest add jsmastery-pro/skills -a claude-code
```

**Repository:** [jsmastery-pro/skills](https://github.com/jsmastery-pro/skills) · MIT

</details>

<details>
<summary><b>Xcode Build Optimization</b>: benchmark and speed up Xcode builds</summary>

**Cost:** Free · **Works with:** Claude Code, Codex, Cursor and others

Six skills that benchmark an Xcode project, find what slows its builds, and fix only the changes you approve.

**What it does:** an orchestrator benchmarks clean and incremental builds, then runs specialist analyzers for compile hotspots, project settings and Swift Package Manager overhead. It writes a plan to `.build-benchmark/optimization-plan.md` with approval checkboxes. A fixer applies the checked items and re-benchmarks to verify the result.

**When to use:** when Xcode builds feel slow, when a clean or incremental build time has regressed, or before tuning build settings and script phases.

> [!WARNING]
> Needs macOS with Xcode. The skills run `xcodebuild` and bundled Python scripts on your machine, and the fixer edits project files once you approve items. Install all six skills, because the orchestrator depends on the specialist ones.

**Install**

```bash
npx skills add https://github.com/avdlee/xcode-build-optimization-agent-skill
```

**Repository:** [AvdLee/Xcode-Build-Optimization-Agent-Skill](https://github.com/AvdLee/Xcode-Build-Optimization-Agent-Skill) · MIT

</details>

<details>
<summary><b>GitLab MCP Server</b>: GitLab merge requests, pipelines and issues for agents</summary>

**Cost:** Free · **Works with:** Claude Code, Codex, Cursor, VS Code, GitHub Copilot

An MCP server that gives your agent GitLab projects, merge requests, issues, pipelines and wikis through the GitLab API.

**What it does:** starts with 40 tools, and the agent can call `discover_tools` to turn on more categories (294 tools in total). Examples: `list_merge_request_changed_files` with batched `get_merge_request_file_diff` to review an MR, and `get_pipeline_job_output` with pagination to read job logs. It supports a personal access token or OAuth.

**When to use:** when your team uses GitLab and you want the agent to review merge requests, read failed pipeline logs or manage issues without pasting URLs and diffs into chat.

> [!WARNING]
> Requires a GitLab account and a personal access token (or OAuth). It runs a local Node.js server on your machine. Set `GITLAB_API_URL` for a self-hosted GitLab. Do not set `GITLAB_TOOLSETS=all`, because it loads almost every tool and uses a large share of the context window.

**Install**

```bash
npm install -g @zereight/mcp-gitlab
read -rs GITLAB_PERSONAL_ACCESS_TOKEN && export GITLAB_PERSONAL_ACCESS_TOKEN
claude mcp add gitlab --transport stdio --scope local --env GITLAB_PERSONAL_ACCESS_TOKEN="$GITLAB_PERSONAL_ACCESS_TOKEN" -- zereight-mcp-gitlab
```

**Repository:** [zereight/gitlab-mcp](https://github.com/zereight/gitlab-mcp) · MIT

</details>

<details>
<summary><b>fastsh</b>: fast command runner and MCP server for Windows agents</summary>

**Cost:** Free · **Works with:** Claude Code, Claude Desktop, Cursor, Codex CLI, Windsurf, Copilot CLI, OpenCode and others (24 clients listed in the README)

A standalone Windows executable that gives coding agents one long-running command runner over MCP.

**What it does:** the agent sends commands to a program that is already running, so each tool call skips shell startup. It has 59 built-in commands (`rg`, `fd`, `awk`, `jq`, `sed`, `diff`, `outline`, `fetch` and more), runs several independent commands in one `run_batch` call, and closes orphaned child pipes after 150 ms instead of waiting out a 25 to 60 second timeout. `fetch` returns a compact structural map of a web page.

**When to use:** when your agent runs on Windows 10 or 11 and spends noticeable time on shell startup, repeated searches or stalled commands.

> [!WARNING]
> Windows only, and a new repository (created in December 2026). The `install` command edits the config of the agents it finds: it adds the MCP server, writes usage rules and, unless you pass `--no-hooks`, adds PreToolUse hooks. It saves `.fastsh.bak` backups, and `fastsh uninstall` removes its changes. Binaries are not Authenticode-signed, so SmartScreen may prompt; check `SHA256SUMS.txt`. Run `install --dry-run` first.

**Install**

```bash
gh release download --repo QwinkleTee/fastsh --pattern "fastsh-windows-x86_64.exe"
.\fastsh-windows-x86_64.exe install --dry-run
.\fastsh-windows-x86_64.exe install --with-rules
```

**Repository:** [QwinkleTee/fastsh](https://github.com/QwinkleTee/fastsh) · MIT

</details>

<details>
<summary><b>IWE</b>: Markdown knowledge graph for you and your agents</summary>

**Cost:** Free* · **Works with:** Claude Code, Claude Desktop, Codex, Gemini, Cursor and any MCP client

A Rust CLI, MCP server and language server that turn a folder of Markdown notes into a graph.

**What it does:** builds the hierarchy from ordinary Markdown links, with no database. `iwe find` and `iwe tree` search it, for example `iwe find --included-by project:0 --filter 'status: draft'`. Renaming a note updates every link to it. `iwe update` can check edits against a document schema and stop when the number of changed documents differs from what the agent expected.

**When to use:** when decisions, specs and plans live in Markdown and you want the agent to find and update them across sessions.

> [!WARNING]
> The CLI and the `iwec` MCP server run on your machine against the folder you point them at. The optional iWe app and iwe.md online workspaces need an account; the CLI does not.

**Install**

```bash
brew install iwe-org/iwe/iwe
```

Then run `iwe init` in your notes folder and add the `iwec` MCP server with `--workspace` set to that folder.

**Repository:** [iwe-org/iwe](https://github.com/iwe-org/iwe) · Apache-2.0

</details>

<details>
<summary><b>DSH Go</b>: one app for DeepSeek Harness and other coding agents</summary>

**Cost:** Free · **Works with:** DeepSeek Harness, Claude Code, Codex, Antigravity, Gemini CLI, OpenCode, Qwen Code, Goose, Pi and custom ACP agents

A community client for Android, iOS, HarmonyOS, Windows, macOS and Linux that runs and watches coding agents from one interface.

**What it does:** chats with DSH on your phone or switches to other agents in the same UI, and connects to a computer over SSH, DSH Remote or the desktop LAN gateway. Agent Hive puts agents from several devices on one map, with a shared task board and one approval queue. It also ships companion, pet and Tavern modules, which Simple mode hides. Model requests go to the provider you configure.

**When to use:** when you want to start, watch or approve agent runs from your phone or from several machines.

> [!WARNING]
> A new repository (created in October 2026) licensed AGPL-3.0. The app can connect to remote hosts over SSH and, on Android, control the phone, so grant permissions deliberately. The iOS and HarmonyOS builds are unsigned, the macOS build is not notarized, and desktop builds bundle Node 22. Anonymous aggregate stats can be turned off in Settings.

**Install**

```bash
# Linux x64 shown; the Releases page also has Android, iOS, HarmonyOS, Windows and macOS builds
gh release download --repo ccch1mneyyy/dsh-Go --pattern "dsh-go-linux-x64-*.AppImage"
```

**Repository:** [ccch1mneyyy/dsh-Go](https://github.com/ccch1mneyyy/dsh-Go) · AGPL-3.0

</details>

[← Back to the README](../README.md)
