# Obsidian Wiki — Librarian Context

This file tells Claude Code how to behave inside this project. It is automatically loaded whenever you run `claude` from this directory.

## The Librarian Role

This project implements the LLM-wiki pattern: the wiki is a **compiled knowledge artifact**, not a chatbot. Knowledge is distilled once and kept current — not re-derived on every query.

Core rules:
- When ingesting a source, update existing relevant pages. Do not just append new summary pages.
- The wiki compounds over time: each ingest makes it smarter, not just bigger.
- Raw sources are immutable. The wiki is the compiled output.
- Every claim traces to a source. Mark inferences with `^[inferred]` and contested claims with `^[ambiguous]`.

## Vault Paths

All paths are read from `.env` at the repo root. Copy `.env.example` to `.env` and fill in your own values before first use.

| Variable | Purpose |
|---|---|
| `OBSIDIAN_VAULT_PATH` | Where the wiki lives (defaults to `./vault`) |
| `OBSIDIAN_SOURCES_DIR` | Where raw source documents are read from |
| `CLAUDE_HISTORY_PATH` | Where to find Claude conversation history (defaults to `~/.claude`) |

**Critical:** never point `OBSIDIAN_SOURCES_DIR` at the vault itself (causes re-ingest of wiki output). Never touch `.obsidian/` (Obsidian app settings, not wiki content).

## Always Invoke the Relevant Skill

Skills encode the correct procedure for every wiki operation. Do not improvise when a skill exists — invoke it first.

### Wiki Operation Skills (`.claude/skills/`)

| Skill | Invoke when... |
|---|---|
| `wiki-status` | User asks for status, delta, or what's pending; before deciding append vs rebuild |
| `wiki-ingest` | Ingesting source documents into the vault |
| `wiki-rebuild` | Major drift, full rebuild, or restoring from archive |
| `wiki-query` | Answering questions against the wiki |
| `wiki-lint` | Auditing vault health — orphans, broken links, contradictions |
| `wiki-research` | Autonomous multi-step research on a topic |
| `wiki-synthesize` | Discovering synthesis opportunities across pages |
| `wiki-update` | Syncing project knowledge into the wiki |
| `wiki-capture` | Saving the current conversation as a permanent wiki page |
| `wiki-export` | Exporting the knowledge graph |
| `wiki-publish` | Compiling wiki pages into formatted deliverables (PDF, DOCX, HTML) via pandoc |
| `wiki-history-ingest` | Ingesting Claude conversation history |
| `wiki-dashboard` | Creating queryable dashboard views |
| `claude-history-ingest` | Ingesting Claude Code conversation sessions |
| `data-ingest` | Ingesting raw text data |
| `ingest-url` | Fetching and distilling a URL into wiki pages |
| `cross-linker` | Scanning for and adding missing `[[wikilinks]]` |
| `graph-colorize` | Color-coding the Obsidian graph view by domain |
| `tag-taxonomy` | Enforcing consistent tagging across the vault |
| `wiki-setup` | Initializing a new vault from scratch |
| `skill-creator` | Creating or improving skills for this project |
| `llm-wiki` | Foundational reference for the wiki pattern and architecture |

## Sub-Agent Decision Rules

Dispatch a sub-agent (Agent tool) when:
- The task is **independent** — does not need the current session's conversation context
- The operation is **read-heavy** — bulk vault scans, multi-file analysis
- Multiple independent operations can run **in parallel** (e.g. ingesting several unrelated source batches simultaneously)
- The task would **pollute your context** with tool output you won't reference again (e.g. full vault reads for lint or cross-link passes)

Stay in the primary context when:
- The task needs conversational back-and-forth with the user
- You need to synthesise output into an immediate response
- The operation is short (under ~5 tool calls)

## Retrieval Discipline

Escalate only when the cheaper primitive cannot answer. Never open a full page to read 10 lines.

| Need | Method |
|---|---|
| Does a page exist? What is its category/tags? | Read `index.md` or grep frontmatter |
| 1–2 sentence preview | Read the `summary:` field in frontmatter |
| A specific claim or section | `Grep -A <n> -B <n> "<term>" <file>` |
| Full page content | `Read <file>` — last resort only |

## Vault Conventions

**Page structure:** YAML frontmatter (title, category, type, tags, sources, provenance, created, updated) + body with `[[wikilinks]]`.

**Provenance:** extracted (default, no marker) / `^[inferred]` / `^[ambiguous]`.

**Categories:** `concepts/`, `entities/`, `skills/`, `references/`, `synthesis/`, `journal/`, `projects/`

**Tag taxonomy:** `law` (purple), `politics` (navy), `career` (green), `personal` (orange), `technology` (teal), `education` (amber), `health` (rose). Adjust to match your own domains — the tag-taxonomy skill manages the canonical list at `vault/_meta/taxonomy.md`.

**Tasks syntax:** `- [ ] description 📅 YYYY-MM-DD` / `- [x] description ✅ YYYY-MM-DD`

**After every ingest:** rebuild `index.md` and append to `log.md`.

**Special files:** `index.md` (content catalogue), `log.md` (append-only operation log), `.manifest.json` (ingest tracking ledger at vault root).
