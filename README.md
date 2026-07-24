# 🧠🧠🧠 Three-Brain Knowledge Architecture

> **Give AI coding assistants a memory.** A tool-agnostic pattern that splits what an agent needs to know
> into three stores — by **scope** and by **derived-vs-authored** — so knowledge stops evaporating at the
> end of every chat. In practice it cut per-session context cost by a measured **60–95×**.

![License: MIT](https://img.shields.io/badge/License-MIT-1a3a5c.svg)
![Works with](https://img.shields.io/badge/works%20with-Claude%20Code%20·%20Codex%20·%20Cursor%20·%20Gemini-2c5aa0.svg)
![Type](https://img.shields.io/badge/type-methodology%20%2B%20drop--in%20templates-555.svg)

Designed by **[Azam Rizwan Shah](https://github.com/AzamShah668)**. Battle-tested across a private-cloud
platform, production RAG systems, and multi-agent content pipelines.

---

## The problem

AI coding assistants have amnesia. Every session they **re-derive the same context** by bulk-reading files,
and anything they figure out **evaporates when the chat ends**. Dumping everything into one memory file
doesn't fix it either — three very different kinds of knowledge get tangled together:

- **cross-project lessons** (portable, long-lived),
- **one project's reasoning** (the *why* behind the code — exists nowhere else),
- **the project's code structure** (fully derivable from source).

They have different lifetimes, owners, and refresh rates. So split them.

## The pattern — three distinct brains

| Brain | What it holds | Scope | Source of truth | Maintained by |
|---|---|---|---|---|
| **1 · Vault** | Reusable patterns, decisions, daily log | **Global** (all projects) | Authored | Human (assistant assists on request) |
| **2 · `docs/knowledge/`** | The **why**: decisions, infra, debugging journal | **Per-project** (in the repo) | Authored | Assistant, automatically after each feature |
| **3 · Code graph** | The **how**: code-structure graph | **Per-project** (in the repo) | **Derived from code** | Git hooks, automatically |

```mermaid
flowchart TB
    subgraph Global["🌍 Global — crosses every project"]
        B1["🧠 Brain 1 · Vault<br/>reusable patterns & decisions<br/><i>authored · human-owned</i>"]
    end
    subgraph Repo["📦 Per-project — lives in the repo, travels with the code"]
        B2["🧠 Brain 2 · docs/knowledge/<br/>the WHY — reasoning, infra, bugs<br/><i>authored · agent-maintained</i>"]
        B3["🧠 Brain 3 · Code graph<br/>the HOW — code structure map<br/><i>derived · git-hook auto-built</i>"]
    end
    A(("🤖 AI coding<br/>assistant")) -->|"1 · cheap read"| B2
    A -->|"2 · query, ~2k tokens"| B3
    A -->|"reuse across repos"| B1
    B2 -. "the why lives nowhere else" .-> A
    B3 -. "regenerates from source" .-> A
```

## The two axes that make it click

1. **Scope.** Brain 1 is the *only* one that crosses projects — start a new repo next month and it still
   applies. Brains 2 & 3 live **inside** each repo and travel with the code.
2. **Derived vs authored** (the deep one):
   - **Brain 3 is a map of what the code *is*** — delete it and it regenerates from source. Disposable.
     Therefore it can be a fully automated git-hook daemon.
   - **Brain 2 is memory of what the code *means*** — the reasoning, the past bugs, the "why we chose X".
     It exists **nowhere else**; delete it and it's gone. Therefore it must be deliberately authored.

That asymmetry is *why* Brain 3 can be fully automated while Brain 2 needs an author in the loop.

## Retrieval order — and the 60–95× result

Before ever bulk-reading files, retrieve cheapest-first:

1. **Brain 2** — `docs/knowledge/` for decisions / infra / the why (~500 tokens per file)
2. **Brain 3** — one graph query for structure / the how (~2k tokens)
3. **Raw files** — only if 1 & 2 fall short
4. **Bulk reading** — last resort

> **Measured in practice:** a single ~2k-token graph query replaced ~150k tokens of bulk file reading —
> a **~60–95× reduction** in the context an agent has to load to answer a structural question.

## Make it durable (the bootstrap protocol)

Encode the protocol in your assistant's **global config** (`CLAUDE.md`, or `AGENTS.md` for other tools) so
it's a standing instruction, not a per-session reminder. On the first session in any repo the assistant:

1. **Bootstraps** missing Brain 2 (`docs/knowledge/00-INDEX.md`) and Brain 3 (the code graph + git hooks),
2. **Maintains** Brain 2 after every meaningful change (feature, real bug fix, infra/architectural change),
3. Treats **Brain 1** as global and human-owned.

## Adopt it in your repo

Drop the protocol into your assistant's global config:

- **Claude Code / Claude:** copy [`CLAUDE.template.md`](CLAUDE.template.md) into `~/.claude/CLAUDE.md`
- **Codex / Cursor / Gemini / others:** copy [`AGENTS.template.md`](AGENTS.template.md) into your `AGENTS.md`

Then start a session in any repo — the assistant bootstraps Brains 2 & 3 and starts compounding knowledge.

## Why it works

- **Tool-agnostic.** The same vault can back multiple assistants (e.g. Claude Code *and* Google Antigravity)
  because the protocol lives in config, not in any one tool.
- **Brain 1 compounds.** Every project's extracted patterns and decisions land in the global vault and get
  reused without rediscovery — the system gets smarter the more you build.
- **Cheap by construction.** Structured, cheapest-first retrieval means the agent rarely needs an expensive
  bulk read.

## License

MIT — see [LICENSE](LICENSE). Built and maintained by [Azam Rizwan Shah](https://github.com/AzamShah668)
· [azamshah.me](https://azamshah.me).
