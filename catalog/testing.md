# 🧪 Testing

Browser testing and automation, end-to-end tests on web and mobile, and scraping.

| Name | Type | What it does | Good for | Install | Cost |
|---|---|---|---|---|---|
| [Playwright CLI](https://github.com/microsoft/playwright-cli) | CLI | The agent drives a browser to test | browser testing, e2e, playwright | `npm install -g @playwright/cli` | Free |
| [agent-browser](https://github.com/vercel-labs/agent-browser) | CLI | The agent drives a browser (fast, written in Rust) | browser testing, e2e, scraping | `npm i -g agent-browser && agent-browser install` | Free* |
| [OpenCLI](https://github.com/jackwener/OpenCLI) | CLI | Drive your logged-in Chrome and 170+ sites from the agent | browser automation, chrome, scraping | `npm install -g @jackwener/opencli` | Free |
| [Argent](https://github.com/software-mansion/argent) | MCP server | Agent drives, tests and profiles mobile and web apps | react native, ios, android, e2e | `npx argent@latest init` | Free |
| [Browserbase Skills](https://github.com/browserbase/skills) | Skill | Browser automation, UI testing and web research skills | ui testing, browser automation, scraping | `npx skills add browserbase/skills` | Free* |
| [Obscura](https://github.com/h4ckf0r0day/obscura) | CLI | Headless Rust browser with CLI, CDP and MCP modes | scraping, headless browser, cdp, mcp | `git clone https://github.com/h4ckf0r0day/obscura.git` | Free |
| [Chrome DevTools MCP](https://github.com/ChromeDevTools/chrome-devtools-mcp) | MCP server | Debug, profile and automate a live Chrome browser | web performance, browser debugging, a11y | `/plugin marketplace add ChromeDevTools/chrome-devtools-mcp` | Free |
| [agent-desktop](https://github.com/vercel-labs/agent-desktop) | CLI | Agent drives desktop apps via accessibility trees | desktop apps, gui automation, macos, windows | `npm install -g agent-desktop` | Free |
| [agent-device](https://github.com/callstack/agent-device) | CLI | Agents drive and verify apps on mobile, web and TV | mobile, ios, android, app testing | `npm install -g agent-device@nightly-0.22` | Free |
| [Lusor](https://github.com/lusor-ai/lusor) | Skill | Agents drive real iPhone and Android apps | mobile, android, ios, app testing | `npx skills add lusor-ai/lusor` | Free* |

`*` in the Cost column means optional paid parts or restrictions, explained in the entry's notes below.

## Details

The full notes for each entry, in the same order as the table.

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

<details>
<summary><b>Chrome DevTools MCP</b>: debug and drive a live Chrome browser</summary>

**Cost:** Free · **Works with:** Claude Code, Codex, Copilot and VS Code, Gemini CLI, Cursor and other MCP clients

The Chrome team's MCP server, CLI and skills that let your agent control and inspect a live Chrome browser.

**What it does:** it records performance traces, reads network requests and console messages with source-mapped stack traces, takes screenshots and snapshots, and automates clicks and forms through Puppeteer. Bundled skills cover accessibility audits, cookie and session debugging, LCP optimization, memory leaks and the CLI.

**When to use:** when the agent needs to debug a page, check performance or Core Web Vitals, inspect network calls, or test a flow in a real browser.

> [!WARNING]
> Runs code on your machine and exposes the browser's content to the agent, so avoid sharing sensitive data in the session. Google collects usage statistics by default (turn off with the no-usage-statistics flag), and performance tools may send trace URLs to the Chrome UX Report API. Officially supports Google Chrome and Chrome for Testing only. Needs Node.js.

**Install**

```bash
/plugin marketplace add ChromeDevTools/chrome-devtools-mcp
/plugin install chrome-devtools-mcp@chrome-devtools-plugins
```

**Repository:** [ChromeDevTools/chrome-devtools-mcp](https://github.com/ChromeDevTools/chrome-devtools-mcp) · BSD-3-Clause

</details>

<details>
<summary><b>agent-desktop</b>: operate desktop apps through accessibility trees</summary>

**Cost:** Free · **Works with:** any agent that can run shell commands, with a skill for agent harnesses

A CLI from Vercel Labs that lets an agent see and operate desktop apps on macOS, Windows and Linux.

**What it does:** reads an app's accessibility tree as JSON, with a ref for every element. The agent clicks, types or sets values on a ref, then takes a new snapshot to check the result. It runs headless by default and has no model inside.

**When to use:** when a task needs a desktop GUI app, such as finding controls, filling fields, navigating menus, managing windows or launching apps.

> [!WARNING]
> This CLI runs on your machine and can control other apps. macOS needs the Accessibility permission, and Linux needs an AT-SPI accessibility bus. Snapshots, clipboard reads and screenshots can contain private desktop content, so keep them out of public logs. The npm package runs a script on install to set up its native binaries.

**Install**

```bash
npm install -g agent-desktop
npx skills add https://github.com/vercel-labs/agent-desktop --skill agent-desktop
```

**Repository:** [vercel-labs/agent-desktop](https://github.com/vercel-labs/agent-desktop) · Apache-2.0

</details>

<details>
<summary><b>agent-device</b>: agents drive and verify apps on devices</summary>

**Cost:** Free · **Works with:** Claude Code, Codex, Cursor, Windsurf, Cline, Goose

A CLI with a built-in MCP server that lets your agent open, inspect and control apps on simulators, emulators and real devices.

**What it does:** agents read accessibility snapshots, act through refs like `@e2`, wait for the UI to settle and save screenshots as evidence. It covers iOS, Android, HarmonyOS, tvOS, Android TV, web, macOS and Linux, and it coordinates device access across parallel worktrees.

**When to use:** when the agent should check its own changes in the running app, for example to reproduce a bug or capture evidence.

> [!WARNING]
> Runs a CLI and a background daemon on your machine and controls devices and simulators. It needs Node.js 22.12 or newer (24 for web), plus the SDK for each target platform. The install tag is a nightly build.

**Install**

```bash
npm install -g agent-device@nightly-0.22
```

**Repository:** [callstack/agent-device](https://github.com/callstack/agent-device) · MIT

</details>

<details>
<summary><b>Lusor</b>: drive real iPhone and Android apps from your agent</summary>

**Cost:** Free* (local CLI is free; Lusor Cloud Phones are $40/month per phone) · **Works with:** Claude, ChatGPT, Cursor, Codex, Grok, Hermes, OpenCode, Pi

Skills, a plugin and a CLI that let an agent operate real mobile apps on your own phone or on a cloud phone.

**What it does:** ships a skill pack for apps such as Airbnb, Gmail, Google Maps, Slack, Spotify, Uber and a web browser skill, plus a plugin with 19 `lusor_*` MCP tools and `/setup`, `/agent`, `/scrape`, `/map`, `/crawl` and `/interact` commands. Locally it works with Android over Wi-Fi, USB `adb` or an emulator, and with iPhone through a WebDriverAgent runner on a Mac with Xcode.

**When to use:** when a task needs a real signed-in mobile app, such as reading app data, QA on a device or a repeatable phone flow.

> [!WARNING]
> Requires a Lusor account for cloud phones, the hosted MCP server and personal iPhone pairing; cloud phones are paid. The plugin connects to Lusor's hosted MCP service, so your phone content goes through it. The agent acts inside signed-in apps, so review what it is allowed to do. The README's AndroidWorld benchmark is the vendor's own, and a new repository (created in October 2026).

**Install**

```bash
npx skills add lusor-ai/lusor
```

**Repository:** [lusor-ai/lusor](https://github.com/lusor-ai/lusor) · MIT

</details>

[← Back to the README](../README.md)
