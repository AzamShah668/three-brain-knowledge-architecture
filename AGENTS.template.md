# Three-Brain Knowledge System (drop into your AGENTS.md)

Works with any assistant that reads an `AGENTS.md` (Codex, Cursor, Gemini, OpenCode, etc.). Same protocol as
the Claude template — three stores, split by scope and by derived-vs-authored.

| Brain | What | Scope | Source of truth | Who maintains |
|---|---|---|---|---|
| 1. **Vault** | Reusable patterns, decisions, daily log | **Global** | Authored | User (assistant assists) |
| 2. **`docs/knowledge/`** | The *why*: decisions, infra, debugging journal | **Per-project** | Authored | Assistant, automatically |
| 3. **Code graph** | The *how*: code-structure graph | **Per-project** | Derived from code | git hooks, automatically |

## Bootstrap (first session in a repo)
- No code graph → initialize it (installs git hooks that keep it fresh).
- No `docs/knowledge/00-INDEX.md` → scaffold it (map-of-content + retrieval note).
- Brain 1 is global — never create it per project.

## Retrieval order (before bulk-reading)
1. Brain 2 (`docs/knowledge/`, the why) → 2. Brain 3 (code-graph query, the how) → 3. one targeted raw file
→ 4. bulk read (last resort).

## Maintain Brain 2
Update `docs/knowledge/` + its INDEX after every meaningful change (feature, real bug fix, infra/architecture
decision). Skip cosmetic edits. Cross-link related notes.
