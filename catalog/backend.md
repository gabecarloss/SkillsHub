# 🗄️ Backend

Cloud platforms, databases, payments, MCP servers and WordPress.

| Name | Type | What it does | Good for | Install | Cost |
|---|---|---|---|---|---|
| [Cloudflare Skills](https://github.com/cloudflare/skills) | Skill | Build and run apps on Cloudflare (Workers and more) | cloudflare, workers, durable objects | `npx skills add https://github.com/cloudflare/skills` | Free* |
| [Supabase Agent Skills](https://github.com/supabase/agent-skills) | Skill | Auth, RLS and Postgres on Supabase without the usual traps | postgres, supabase, auth, rls | `npx skills add supabase/agent-skills` | Free |
| [MCP Apps Skills](https://github.com/modelcontextprotocol/ext-apps) | Skill | Interactive UIs for MCP tools, built by the agent | mcp servers, mcp apps, ui | `/plugin marketplace add modelcontextprotocol/ext-apps` | Free |
| [Stripe Plugin](https://github.com/stripe/ai) | Plugin | Stripe payments, billing and Connect with current best practices | stripe, payments, subscriptions | `claude plugin install stripe@claude-plugins-official` | Free* |
| [Google Skills](https://github.com/google/skills) | Skill | Official skills for Google Cloud and Google products | google cloud, gcloud, bigquery, gke | `npx skills add google/skills` | Free* |
| [WordPress Agent Skills](https://github.com/WordPress/agent-skills) | Skill | WordPress blocks, themes, plugins and REST API skills | wordpress, php, gutenberg, plugins | `npx skills add WordPress/agent-skills --skill wp-plugin-development` | Free |
| [Salesforce Skills](https://github.com/forcedotcom/sf-skills) | Skill | Official Salesforce skills for Apex, LWC, Flow and Agentforce | salesforce, apex, lwc, agentforce | `npx skills add forcedotcom/sf-skills` | Free* |
| [Power Platform Skills](https://github.com/microsoft/power-platform-skills) | Plugin | Build Power Apps, Pages and Automate solutions | power platform, power apps, dataverse | `/plugin marketplace add microsoft/power-platform-skills` | Free* |
| [Grafana MCP Server](https://github.com/grafana/mcp-grafana) | MCP server | Grafana dashboards, datasources and queries from the agent | grafana, dashboards, observability | `brew install mcp-grafana` | Free |
| [Supabase MCP Server](https://github.com/supabase/mcp) | MCP server | Manage Supabase tables, config and queries from the agent | postgres, supabase, database | `claude mcp add --transport http supabase https://mcp.supabase.com/mcp` | Free* |
| [Kubernetes MCP Server](https://github.com/containers/kubernetes-mcp-server) | MCP server | Kubernetes and OpenShift tools for your agent | kubernetes, openshift, helm, devops | `claude mcp add kubernetes -- npx -y kubernetes-mcp-server@latest` | Free |

`*` in the Cost column means optional paid parts or restrictions, explained in the entry's notes below.

## Details

The full notes for each entry, in the same order as the table.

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

<details>
<summary><b>Salesforce Skills</b>: official skills and plugins for the Salesforce platform</summary>

**Cost:** Free* (needs a Salesforce org to deploy) · **Works with:** Claude Code, Codex, Cursor, OpenCode, Agentforce Vibes

Salesforce's own library of skills and plugins for building and deploying apps on its platform.

**What it does:** covers Agentforce agents, Lightning apps, Flow, Apex, SOQL, Lightning Web Components, React UI bundles, objects and fields, permission sets, DevOps Center and more. Skills give ordered steps and run checks, for example resolving the UI bundle directory before editing and running the deploy sequence in order. Deployment only happens when you ask for it.

**When to use:** when you build or deploy on Salesforce and want the agent to follow Salesforce's own conventions.

> [!WARNING]
> Tied to Salesforce: most skills expect the `sf` CLI and an authenticated org. Some plugins add hooks that run Python scripts on your machine when the agent uses Bash or edits files, and skills can deploy to a live org when you ask. The README warns that skills and plugins may be renamed or removed between releases. The scan flagged only test payloads and false positives.

**Install**

```bash
npx skills add forcedotcom/sf-skills
```

**Repository:** [forcedotcom/sf-skills](https://github.com/forcedotcom/sf-skills) · Apache-2.0

</details>

<details>
<summary><b>Power Platform Skills</b>: microsoft plugins for power apps, pages and automate</summary>

**Cost:** Free* · **Works with:** Claude Code, GitHub Copilot CLI, GitHub Copilot app

Microsoft's plugin marketplace that teaches your agent to build and deploy on Power Platform.

**What it does:** separate plugins for Power Pages sites, model-driven apps, canvas apps, code apps, Power Automate flows, PCF controls, MCP Apps and process intelligence. Skills such as `create-code-app`, `add-sharepoint` and `deploy` follow a fixed workflow: check prerequisites, plan, ask for approval, build and publish to your environment.

**When to use:** when you ask for something like "Create a Power Pages site with React for a job board" or "Why did the last run of my approval flow fail?".

> [!WARNING]
> Free to install, but you need a Power Platform environment where you may create or change resources (Microsoft offers a free developer environment) and a Microsoft sign-in. The skills run commands on your machine, such as the Power Platform CLI, the Azure CLI and Node.js, and some plugins start local MCP servers. The agent asks before running commands or changing files. Use a developer environment, not one with live data. The README also offers a one-line installer that pipes a script to node; this entry uses the marketplace commands instead.

**Install**

```bash
/plugin marketplace add microsoft/power-platform-skills
/plugin install power-pages@power-platform-skills
```

**Repository:** [microsoft/power-platform-skills](https://github.com/microsoft/power-platform-skills) · MIT

</details>

<details>
<summary><b>Grafana MCP Server</b>: Grafana dashboards and data from your agent</summary>

**Cost:** Free · **Works with:** Claude Code, Claude Desktop, Cursor and other MCP clients

Grafana's MCP server gives the agent access to your Grafana instance and the services around it.

**What it does:** searches dashboards, reads compact dashboard summaries or single JSONPath properties, patches dashboards without sending the full JSON, and lists datasources. Notebook and run-panel-query tools are off by default and turn on with `--enabled-tools`.

**When to use:** when you investigate or edit Grafana dashboards, or query datasources, from the agent. Works with local Grafana 9.0 or later and Grafana Cloud.

> [!WARNING]
> An MCP server runs on your machine and acts on your Grafana with a service account token, so give that account only the permissions you need. Some tools can create or change dashboards. Large dashboard calls can use a lot of context.

**Install**

```bash
brew install mcp-grafana
```

**Repository:** [grafana/mcp-grafana](https://github.com/grafana/mcp-grafana) · Apache-2.0

</details>

<details>
<summary><b>Supabase MCP Server</b>: manage Supabase projects from your agent</summary>

**Cost:** Free* (needs a Supabase account; Supabase plan limits apply) · **Works with:** Claude, Cursor, Windsurf and other MCP clients

Supabase's official MCP server connects your agent to your Supabase projects.

**What it does:** lets the agent manage tables, fetch project config and query data. The full tool list is in Supabase's docs. You can restrict it to feature groups, scope it to one project and make it read only through URL options. A local Supabase CLI setup or a self-hosted instance exposes a smaller set of tools.

**When to use:** when you want the agent to inspect or change a Supabase database directly instead of you pasting schemas and results into the chat.

> [!WARNING]
> Requires a Supabase account and a login in your MCP client. The server can read and change your project's data and schema, so read Supabase's security guidance first, and prefer the read only and project scoped options on anything important.

**Install**

```bash
claude mcp add --transport http supabase https://mcp.supabase.com/mcp
```

**Repository:** [supabase/mcp](https://github.com/supabase/mcp) · Apache-2.0

</details>

<details>
<summary><b>Kubernetes MCP Server</b>: manage Kubernetes and OpenShift from your agent</summary>

**Cost:** Free · **Works with:** Claude Code, Claude Desktop, VS Code and other MCP clients

A Go MCP server that talks directly to the Kubernetes API, so it needs no `kubectl` or `helm` on the machine.

**What it does:** lists, gets, creates and deletes any Kubernetes or OpenShift resource, and covers pods (logs, top, exec, run), namespaces, events and OpenShift projects. Toolsets add Helm install, list and uninstall, plus Tekton pipeline and task operations. It supports several clusters from your kubeconfig, TOML config files and optional OpenTelemetry tracing.

**When to use:** when you want the agent to inspect or troubleshoot a cluster, read pod logs or manage Helm releases.

> [!WARNING]
> Runs a local server that uses your kubeconfig, so it can act on your clusters: delete pods, exec into them and install Helm charts. The README's example config sets `read_only = true`, and the docs describe a dedicated read-only ServiceAccount for production.

**Install**

```bash
claude mcp add kubernetes -- npx -y kubernetes-mcp-server@latest
```

**Repository:** [containers/kubernetes-mcp-server](https://github.com/containers/kubernetes-mcp-server) · Apache-2.0

</details>

[← Back to the README](../README.md)
