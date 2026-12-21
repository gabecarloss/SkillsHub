# 🧹 Code quality

Leaner code, current library docs, code review and .NET.

| Name | Type | What it does | Good for | Install | Cost |
|---|---|---|---|---|---|
| [Ponytail](https://github.com/DietrichGebert/ponytail) | Plugin | Less unnecessary code | any project, less code, code review | `/plugin marketplace add DietrichGebert/ponytail` | Free |
| [Context7](https://github.com/upstash/context7) | MCP server | Current library docs, no invented APIs | library docs, any stack, apis | `npx ctx7 setup --claude` | Free |
| [.NET Agent Skills](https://github.com/dotnet/skills) | Skill | C# and .NET refactoring, builds, tests and upgrades | c#, .net, asp.net core, ef core | `/plugin marketplace add dotnet/skills` | Free |
| [Microsoft Learn MCP](https://github.com/MicrosoftDocs/mcp) | MCP server | Official Microsoft docs and code samples for the agent | azure, .net, microsoft docs | `/plugin install microsoft-docs@claude-plugins-official` | Free |
| [code-review-graph](https://github.com/tirth8205/code-review-graph) | MCP server | Local code graph for reviews and impact analysis | code review, large codebases, refactor | `uv tool install code-review-graph` | Free |
| [improve](https://github.com/shadcn/improve) | Skill | Audits a repo and writes plans for cheaper agents | any project, code audit, planning | `npx skills add shadcn/improve` | Free |
| [Anti-Slop Oxlint](https://github.com/dmmulroy/anti-slop) | Skill | Installs strict Oxlint rules for TypeScript | typescript, oxlint, lint rules | `npx skills add dmmulroy/anti-slop --skill install-anti-slop` | Free |
| [sem](https://github.com/Ataraxy-Labs/sem) | CLI | Entity-level diffs, callers and test impact for agents | any project, code review, refactor | `brew install sem-cli` | Free* |
| [guard-skills](https://github.com/amElnagdy/guard-skills) | Skill | Guard skills for AI-written code, tests, docs, WordPress | code review, tests, docs, wordpress | `npx skills add amElnagdy/guard-skills` | Free |

`*` in the Cost column means optional paid parts or restrictions, explained in the entry's notes below.

## Details

The full notes for each entry, in the same order as the table.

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

<details>
<summary><b>Anti-Slop Oxlint</b>: lint rules against low-evidence TypeScript</summary>

**Cost:** Free · **Works with:** Claude Code, Codex, Cursor and others that load skills

A skill that copies a set of opinionated Oxlint rules into your repository and wires them into your lint config.

**What it does:** installs the rules, matches your Oxlint version, merges the plugin into your config and enables every generic rule. Rules reject things like chained type assertions, unknown-typed parameters, module mocking and adjacent filter and map passes. It adds optional Effect rules when your repo uses Effect, and can update an existing install while keeping your changes.

**When to use:** when you want agent-written TypeScript or JavaScript held to a stricter lint standard.

> [!WARNING]
> The rules are the author's personal taste, and the README recommends Cloudflare's oxlint-config first. The skill runs a Node script that copies files into your repo and installs dev dependencies. It is not related to the antislop skill listed elsewhere.

**Install**

```bash
npx skills add dmmulroy/anti-slop --skill install-anti-slop
```

**Repository:** [dmmulroy/anti-slop](https://github.com/dmmulroy/anti-slop) · MIT

</details>

<details>
<summary><b>sem</b>: entity-level diffs, callers and impact for git repos</summary>

**Cost:** Free* · **Works with:** Any agent that runs shell commands or speaks MCP

A command-line tool that answers code questions by function, class and method instead of by line.

**What it does:** parses code with tree-sitter and gives one verb per question: `sem find` and `sem grep` for where something is defined or called, `sem impact` for what a change touches and which tests to run, `sem check` to run the project's compiler, linter and tests, and `sem certify` for what a human should review in a commit range. Every verb takes `--json`, and `sem mcp` serves the same verbs as MCP tools.

**When to use:** before a refactor, in code review, or when you want the agent to find callers and affected tests without grepping and reading whole files.

> [!WARNING]
> This tool runs on your machine. `sem check` executes the repository's own compiler, linter and test commands. The cloud-backed queries are opt-in per repo and need a sem account. The npm package runs a postinstall script that downloads the binary. The repository's own install.sh pipes curl to sh, so use brew or cargo as shown below. If GNU Parallel is installed, its `sem` binary can conflict, so run `sem --version` to check.

**Install**

```bash
brew install sem-cli
cargo install --locked sem-cli
```

**Repository:** [Ataraxy-Labs/sem](https://github.com/Ataraxy-Labs/sem) · Apache-2.0

</details>

<details>
<summary><b>guard-skills</b>: review passes for AI-written code, tests and docs</summary>

**Cost:** Free · **Works with:** Claude Code, Codex, Cursor, OpenCode and other agents supported by the skills CLI

Five review skills you run on your agent's output before you commit or merge it.

**What it does:** `clean-code-guard` checks code for catch-all error swallowing, hallucinated APIs and premature abstraction. `test-guard` applies nine rules against mock abuse and duplicate tests. `docs-guard` verifies every symbol and code sample in docs against the source. `wp-guard` and `woo-guard` cover WordPress and WooCommerce escaping, nonces, HPOS and checkout rules.

**When to use:** right after the agent writes or edits code, tests or docs, for example with "Use $test-guard on the tests you just wrote."

**Install**

```bash
npx skills add amElnagdy/guard-skills
```

**Repository:** [amElnagdy/guard-skills](https://github.com/amElnagdy/guard-skills) · MIT

</details>

[← Back to the README](../README.md)
