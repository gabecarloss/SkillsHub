# 🤖 AI and machine learning

Evals, model training, the Gemini API and agent testing.

| Name | Type | What it does | Good for | Install | Cost |
|---|---|---|---|---|---|
| [DeepEval](https://github.com/confident-ai/deepeval) | Skill | Evals for chatbots, RAG and agents in Python | python, evals, rag, agents | `/plugin install deepeval@claude-plugins-official` | Free* |
| [Hugging Face Skills](https://github.com/huggingface/skills) | Skill | Models, datasets, Spaces and training on Hugging Face | hugging face, ml training, datasets | `/plugin marketplace add huggingface/skills` | Free* |
| [Gemini API Skills](https://github.com/google-gemini/gemini-skills) | Skill | Current Gemini API models, SDKs and live APIs | gemini api, python, typescript | `npx skills add google-gemini/gemini-skills --skill gemini-api-dev` | Free* |
| [iFixAi](https://github.com/ifixai-ai/iFixAi) | CLI | Audits your own AI agent with adversarial probes | agent testing, red teaming, python | `pip install ifixai` | Free* |
| [Agent Skills for Context Engineering](https://github.com/muratcankoylan/Agent-Skills-for-Context-Engineering) | Skill | Context compression, memory and evals for agent sessions | context engineering, agents, memory | `/plugin marketplace add muratcankoylan/Agent-Skills-for-Context-Engineering` | Free |

`*` in the Cost column means optional paid parts or restrictions, explained in the entry's notes below.

## Details

The full notes for each entry, in the same order as the table.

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

<details>
<summary><b>Agent Skills for Context Engineering</b>: manage context in long agent sessions</summary>

**Cost:** Free · **Works with:** Claude Code, and any agent that supports Agent Skills

A collection of about twenty skills on context management, memory, tool design and evaluation for agent systems.

**What it does:** covers context compression with structured summaries, observation masking, KV-cache ordering, filesystem scratchpads and plan files, memory systems, multi-agent patterns and LLM-as-judge evaluation. Each skill lists when to activate it and when to hand off to a sibling skill.

**When to use:** when long sessions lose track of files and decisions, when tool output bloats the window, or when you design agents, tools or evals of your own.

> [!WARNING]
> A large pack that installs all skills as one plugin. Much of the content is guidance for people building agent systems, so some skills will not apply to everyday coding.

**Install**

```bash
/plugin marketplace add muratcankoylan/Agent-Skills-for-Context-Engineering
/plugin install context-engineering@context-engineering-marketplace
```

**Repository:** [muratcankoylan/Agent-Skills-for-Context-Engineering](https://github.com/muratcankoylan/Agent-Skills-for-Context-Engineering) · MIT

</details>

[← Back to the README](../README.md)
