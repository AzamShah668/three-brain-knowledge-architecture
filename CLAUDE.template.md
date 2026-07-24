# Three-Brain Knowledge System (drop into ~/.claude/CLAUDE.md)

I keep three persistent knowledge stores. Know which is which, use them in the right order, and keep the
per-project ones alive automatically.

| Brain | What | Scope | Source of truth | Who maintains |
|---|---|---|---|---|
| 1. **Vault** (e.g. Obsidian) | Reusable patterns, decisions, daily log | **Global** (all projects) | Authored | **User** (assistant helps when asked) |
| 2. **`docs/knowledge/`** | The *why*: decisions, infra, debugging journal | **Per-project** (in repo) | Authored | **Assistant, automatically** |
| 3. **Code graph** | The *how*: code-structure graph | **Per-project** (in repo) | Derived from code | git hooks, automatically |

Rule of thumb: Brain 3 is a *map of what the code is* (disposable, regenerates from source). Brain 2 is
*memory of what the code means* (irreplaceable — the reasoning lives nowhere else). Brain 1 is the only one
that crosses projects.

## Per-project bootstrap protocol

When starting substantive work in a git code project, ensure both per-project brains exist; create whichever
is missing, then tell the user:

1. **No code graph** → initialize your code-graph tool (this also installs git hooks that keep it fresh).
2. **No `docs/knowledge/00-INDEX.md`** → scaffold `docs/knowledge/` with an `00-INDEX.md`
   (map-of-content + retrieval-protocol note) ready to grow.

Skip for throwaway/non-code folders. Brain 1 is global — never create it per project.

## Retrieval order (every session, before reading files)

1. **Brain 2** — read `docs/knowledge/00-INDEX.md` + the relevant file for the *why* (~500 tok/file).
2. **Brain 3** — query the code graph for structure / the *how* (~2k tokens).
3. **Raw files** — only if 1 & 2 don't fully answer it; read ONE targeted file.
4. **Bulk reading** — last resort, almost never.

## Maintain Brain 2 after meaningful changes

After every feature, real bug fix (with a root cause), infra change, or architectural decision: update the
relevant `docs/knowledge/` file(s) and the INDEX, and cross-link with `[[other-file]]`. Skip cosmetic
changes (typos, formatting, pure renames) — it's a signal-to-noise system.
