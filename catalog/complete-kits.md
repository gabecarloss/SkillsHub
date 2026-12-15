# 📦 Complete kits

Full agent setups that bundle skills, subagents, hooks and memory.

| Name | Type | What it does | Good for | Install | Cost |
|---|---|---|---|---|---|
| [ECC](https://github.com/affaan-m/ECC) | Plugin | A complete agent system | any project, full agent setup | `/plugin marketplace add https://github.com/affaan-m/ECC` | Free |

`*` in the Cost column means optional paid parts or restrictions, explained in the entry's notes below.

## Details

The full notes for each entry, in the same order as the table.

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

[← Back to the README](../README.md)
