# 🔒 Security

Security audits, security review and release hardening.

| Name | Type | What it does | Good for | Install | Cost |
|---|---|---|---|---|---|
| [Cloudflare Security Audit](https://github.com/cloudflare/security-audit-skill) | Skill | In-depth security audit | security audit, web apps, apis | `npx skills add https://github.com/cloudflare/security-audit-skill --skill security-audit` | Free |
| [BLA](https://github.com/qybaihe/bla) | CLI | Harden releases against AI reverse engineering | release hardening, build output | `npx -y bla-agents@3.10.11 harden .` | Free |
| [Sentry Skills](https://github.com/getsentry/skills) | Skill | Sentry's security review, bug finding and PR skills | security review, django, pr workflow | `npx skills add getsentry/skills` | Free |
| [SkillSpector](https://github.com/NVIDIA/SkillSpector) | CLI | Scans agent skills for malicious patterns before install | skill vetting, supply chain, prompt injection | `python -m pip install --upgrade skillspector` | Free* |
| [Trail of Bits Skills](https://github.com/trailofbits/skills) | Skill | Trail of Bits security audit and testing plugins | security audit, smart contracts, c++, semgrep | `/plugin marketplace add trailofbits/skills` | Free |
| [Snyk Agent Scan](https://github.com/snyk/agent-scan) | CLI | Scans agents, MCP servers and skills for threats | agent security, mcp servers, skills audit | `brew install snyk-agent-scan` | Free* |
| [HackSkills](https://github.com/yaklang/hack-skills) | Skill | Pentest and bug bounty playbooks, from recon to exploits | pentesting, bug bounty, web security, ctf | `npx skills add yaklang/hack-skills` | Free |
| [Zword](https://github.com/sai2fast/zword) | MCP server | Decompile binaries and firmware for the agent | reverse engineering, binaries, firmware | `cargo install --locked --path . --bin zword --bin zword-mcp` | Free |

`*` in the Cost column means optional paid parts or restrictions, explained in the entry's notes below.

## Details

The full notes for each entry, in the same order as the table.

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

<details>
<summary><b>SkillSpector</b>: scan agent skills for security risks before installing</summary>

**Cost:** Free* (static scans are free; the optional LLM analysis uses a model provider you configure and pay for) · **Works with:** scans skills and MCP skills for Claude Code, Codex CLI and Gemini CLI; also ships a skill and OpenCode and Pi extensions

NVIDIA's command-line scanner that checks an agent skill for malicious or risky behavior before you install it.

**What it does:** it scans a Git repo, URL, zip, folder or single file against 71 patterns, including prompt injection, data exfiltration, privilege escalation, supply-chain risks and MCP tool poisoning. It gives a 0 to 100 risk score and reports in terminal, JSON, Markdown or SARIF, and supports a baseline file to suppress known findings. The bundled skill-inspector skill pairs the scan with a manual source review.

**When to use:** before installing a skill from a repository you do not know, or to gate skill installs in CI.

> [!WARNING]
> Runs a Python 3.12 or newer program on your machine and reads the files you point it at. Its source contains detection patterns for things like curl piped to bash and AWS credential paths, which is why a scan of its own code flags them. LLM analysis is optional and sends skill content to the provider you configure, so the skill keeps it off with the no-llm flag unless you ask for it.

**Install**

```bash
python -m pip install --upgrade skillspector
```

**Repository:** [NVIDIA/SkillSpector](https://github.com/NVIDIA/SkillSpector) · Apache-2.0

</details>

<details>
<summary><b>Trail of Bits Skills</b>: security audit and testing plugins</summary>

**Cost:** Free · **Works with:** Claude Code, Codex

A marketplace of Trail of Bits plugins for security analysis, testing and development.

**What it does:** covers smart contract scanners for several blockchains, C/C++ and Rust security review, differential review, GitHub Actions auditing for AI agent risks, Semgrep rule creation, CVSS scoring, mutation testing, fuzzing and YARA rules.

**When to use:** when you audit code or a pull request for security bugs, check a CI workflow that runs AI agents, or write static analysis rules.

> [!WARNING]
> Some plugins run code on your machine: gh-cli and modern-python ship hooks that change PATH, and gh-cli deletes its temporary clones. Several skills expect tools such as uv to be installed. The license is CC-BY-SA-4.0, which has share-alike terms.

**Install**

```bash
/plugin marketplace add trailofbits/skills
```

**Repository:** [trailofbits/skills](https://github.com/trailofbits/skills) · CC-BY-SA-4.0

</details>

<details>
<summary><b>Snyk Agent Scan</b>: scan agents, MCP servers and skills for threats</summary>

**Cost:** Free* (a Snyk account and API token are required, and the free tier has a daily usage limit) · **Works with:** Claude Code, Claude Desktop, Codex, GitHub Copilot, OpenCode, Cursor, VS Code, Windsurf, Kiro, Antigravity

A command-line scanner from Snyk that finds the agent components on your machine and checks them for prompt injection and malware.

**What it does:** discovers installed agents, MCP servers and skills, and scans their descriptions and instructions for prompt injections, risky data handling and hidden malware payloads. You can scan the whole machine, one MCP config, or a single SKILL.md.

**When to use:** before you install a third-party skill or MCP server, or to audit what your agents already have.

> [!WARNING]
> Requires an account on Snyk and a SNYK_TOKEN. To read tool descriptions, the scanner starts stdio MCP servers by running the commands in your config and connects to remote servers, so run it in a sandbox for untrusted configs. The README says its output format is experimental.

**Install**

```bash
brew install snyk-agent-scan
export SNYK_TOKEN=your-api-token-here
```

**Repository:** [snyk/agent-scan](https://github.com/snyk/agent-scan) · Apache-2.0

</details>

<details>
<summary><b>HackSkills</b>: offensive security playbooks for authorized testing</summary>

**Cost:** Free · **Works with:** Claude Code, Codex, Cursor and other Agent Skills clients

A pack of about 100 security skills with one master skill that routes to the right topic.

**What it does:** the `hack` skill first checks authorization, role, scope and what counts as success, then routes to topic skills such as SQL injection, SSRF, JWT and OAuth attacks, recon, Android and iOS testing, Active Directory, Kubernetes and container escapes. Each topic has commands and payload tables. A blue-team path covers alert triage and detection rules.

**When to use:** for authorized bug bounty work, penetration tests, CTFs, code audits and security research.

> [!WARNING]
> The skills contain offensive payloads and commands. The master skill tells the agent to refuse without written authorization, but you are responsible for staying in scope. Some files quote attacks such as piping curl to a shell or reading SSH keys as examples to test for.

**Install**

```bash
npx skills add yaklang/hack-skills
```

**Repository:** [yaklang/hack-skills](https://github.com/yaklang/hack-skills) · MIT

</details>

<details>
<summary><b>Zword</b>: reverse engineering and decompiling for agents</summary>

**Cost:** Free · **Works with:** Claude Code, Claude Desktop, Cursor, Pi, OpenCode, Antigravity

A Rust engine that lets your agent decompile executables, firmware and app packages to typed C pseudocode.

**What it does:** exposes `zword-mcp`, an MCP server, and the `zword` command line. Tools cover finding functions, decompiling, callers and callees, cross-references, string, constant and instruction search, and whole-binary sweeps. Each answer says which parts were read from the file and which were inferred, and cites the original bytes. It reads files and never runs them.

**When to use:** when you ask your agent what an executable, library, APK, IPSW or other binary does, or need the callers of a function in a compiled file.

> [!WARNING]
> New repository (created in December 2026). It runs a local MCP server and CLI on your machine, and `zword-mcp setup` edits the config of each supported client it finds (use `zword-mcp setup --print` for a dry run). Tools open files only under the import root you choose. Building from source needs a recent Rust toolchain. Prebuilt archives are on the repository's GitHub Releases page.

**Install**

```bash
git clone https://github.com/sai2fast/zword
cd zword
cargo install --locked --path . --bin zword --bin zword-mcp
zword-mcp setup
```

**Repository:** [sai2fast/zword](https://github.com/sai2fast/zword) · Apache-2.0

</details>

[← Back to the README](../README.md)
