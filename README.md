# Student Obsidian Wiki

An LLM-maintained personal knowledge base for students, built on **Obsidian** + **Claude Code**.

Drop your readings, lecture notes, articles, and conversations into one folder; Claude distils them into an interconnected wiki of pages you can read, search, and revise from. The wiki **compounds over time** — each ingest makes it smarter, not just bigger.

This repo is a clean starter template. It contains the vault structure, the skills Claude needs to operate the wiki, and sane defaults — but no personal content. Fork it, fill it with your own material, and make it yours.

---

## What's in this repo

```
student-obsidian-wiki/
├── .claude/skills/          22 wiki skills (ingest, query, lint, publish, …)
├── vault/                   the Obsidian vault — your knowledge base
│   ├── .obsidian/           pre-configured plugins, themes, hotkeys
│   ├── _meta/taxonomy.md    canonical tag list (edit to match your domains)
│   ├── _raw/                drop sources here for ingestion
│   └── career/, study/, …   content categories
├── .env.example             template for your local paths
├── CLAUDE.md                project context — auto-loaded by Claude Code
└── README.md                you are here
```

---

## Quickstart

> ⚠️ **In progress.** Full step-by-step walkthrough (with screenshots) coming soon. The short version:
>
> 1. Unzip this repo somewhere sensible (e.g. `~/Documents/student-obsidian-wiki` on macOS, `C:\Users\<you>\Documents\student-obsidian-wiki` on Windows).
> 2. Copy `.env.example` to `.env` and fill in the paths.
> 3. Open Obsidian → **Open folder as vault** → point at `vault/`.
> 4. From a terminal in the repo root, run `claude` and say *"set up my wiki"*.

---

## 1. Claude Code plugins

Claude Code "plugins" bundle reusable skills. The wiki ships with all of its own skills under `.claude/skills/`, and these four plugins round out the experience — install them all so the wiki works at full capability out of the box.

Open Claude Code in this repo, then run:

```
/plugin marketplace add anthropics/claude-code
/plugin install obsidian-skills
/plugin install superpowers
/plugin install document-skills
/plugin install claude-md-management
```

| Plugin | What it adds |
|---|---|
| **`obsidian-skills`** | `defuddle` (clean web-page extractor, used by `ingest-url` and `wiki-research`) plus helper skills for Obsidian-flavoured markdown, `.canvas`, and `.base` files. |
| **`superpowers`** | General software-engineering skills (brainstorming, debugging, plan writing, TDD) used when extending the wiki or creating new skills. |
| **`document-skills`** | PDF, DOCX, PPTX, and XLSX extraction — needed for ingesting non-markdown source documents. |
| **`claude-md-management`** | Helpers for keeping the `CLAUDE.md` instructions file current as the wiki evolves. |

---

## 2. Obsidian plugins

These come **pre-bundled** in `vault/.obsidian/plugins/` — when you open the vault for the first time, Obsidian will detect and offer to enable them. The vault is configured to enable them automatically.

| Plugin | What it does | Used by |
|---|---|---|
| `obsidian-tasks-plugin` | Powers the `- [ ] task 📅 YYYY-MM-DD` syntax used across the wiki | All skills that emit task syntax |
| `obsidian-pandoc` | Exports notes to PDF, DOCX, LaTeX, PPTX from inside Obsidian | `wiki-publish` (also callable directly) |
| `colored-tags` | Auto-colours tag pills based on the tag name | The graph view + tag panel readability |
| `highlightr-plugin` | Coloured text highlights (`==text==` becomes coloured) with hotkey shortcuts | Reading and annotating long documents |
| `calendar` | Sidebar calendar for daily notes and dated content | Browsing journal/dated entries |
| `obsidian-importer` | Imports content from Notion, Roam, Bear, etc. | Optional — only if migrating from another tool |
| `obsidian-minimal-settings` + `obsidian-style-settings` | Powers the bundled "Minimal" theme's customisation options | Visual polish only |
| `obsidian-hider` | Hides UI chrome (tab bar, status bar, etc.) for distraction-free reading | Visual polish only |

If you don't want the visual-polish plugins, you can safely disable them in Obsidian settings — no skill depends on them.

---

## 3. System tools

The wiki itself is just markdown — but Claude Code, Obsidian, and a handful of helper utilities need to be installed before things work end-to-end. Pick your platform below.

### What each tool is for

Skim this once so you know what you can skip if you're trying to keep the install light.

| Tool | Why it's needed |
|---|---|
| **Claude Code** | The engine that runs every wiki skill. Required. |
| **Obsidian** | The viewer/editor for the vault. Required. |
| **Node.js** | Used by Claude Code for some plugins (notably `defuddle` from `obsidian-skills`). Required. |
| **Python 3** | Used by `document-skills` to extract text from PDFs, DOCX, XLSX, PPTX. Required if you'll ingest non-markdown sources. |
| **Git** | Lets you version-control your wiki and pull updates. Strongly recommended. |
| **pandoc** | Powers the `wiki-publish` skill (export to PDF, DOCX, HTML, LaTeX). Required for any export. |
| **poppler** | CLI tools (`pdftotext`, `pdftoppm`) for high-quality PDF extraction. Optional but improves PDF ingest. |
| **LaTeX** | Needed only if you want pandoc to produce typeset PDFs. ~4 GB — skip unless you care about print-quality output. |
| **LibreOffice** | Converts old `.doc`, `.ppt`, `.xls` files when ingesting them. Skip unless you have legacy Office files. |

---

### 🪟 Windows

#### a. Install a package manager

Windows 11 already has [`winget`](https://learn.microsoft.com/en-us/windows/package-manager/winget/) built in — open **PowerShell** and check:

```powershell
winget --version
```

If it errors, install [App Installer](https://apps.microsoft.com/detail/9NBLGGH4NNS1) from the Microsoft Store first.

For a couple of tools that aren't on winget, you'll also want **[Scoop](https://scoop.sh)**:

```powershell
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser
Invoke-RestMethod -Uri https://get.scoop.sh | Invoke-Expression
```

#### b. Install the required tools

In PowerShell:

```powershell
winget install --id OpenJS.NodeJS.LTS
winget install --id Python.Python.3.14
winget install --id Git.Git
winget install --id JohnMacFarlane.Pandoc
winget install --id Obsidian.Obsidian
```

For **Claude Code**, follow the official installer at <https://claude.com/code> — it auto-detects Windows and walks you through the install.

#### c. Install the optional tools

```powershell
scoop install poppler              # Better PDF extraction
winget install --id MiKTeX.MiKTeX  # LaTeX (~1 GB; skip if you don't need typeset PDFs)
winget install --id TheDocumentFoundation.LibreOffice  # Only if ingesting legacy .doc/.ppt files
```

#### d. Verify

Close and re-open PowerShell so the new `PATH` entries load, then:

```powershell
claude --version
node --version
python --version
git --version
pandoc --version
```

Each should print a version number. If any errors with "command not found", the most common fix is to restart your terminal one more time, or sign out and back in to Windows.

---

### 🍎 macOS

#### a. Install Homebrew

If you don't already have it:

```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```

Follow the post-install instructions it prints — they'll tell you to add Homebrew to your shell `PATH`. On Apple Silicon Macs that's usually:

```bash
echo 'eval "$(/opt/homebrew/bin/brew shellenv)"' >> ~/.zprofile
eval "$(/opt/homebrew/bin/brew shellenv)"
```

#### b. Install the required tools

```bash
brew install node python git pandoc
brew install --cask obsidian
```

For **Claude Code**, follow the official installer at <https://claude.com/code> — the macOS option is a one-line `curl` command.

#### c. Install the optional tools

```bash
brew install poppler                          # Better PDF extraction
brew install --cask mactex-no-gui             # LaTeX (~4 GB; skip if you don't need typeset PDFs)
brew install --cask libreoffice               # Only if ingesting legacy .doc/.ppt files
```

#### d. Verify

```bash
claude --version
node --version
python3 --version
git --version
pandoc --version
```

Each should print a version number. If `claude` isn't found, open a new terminal window or run `source ~/.zprofile`.

---

### Both platforms — final check

Open Claude Code from inside the `student-obsidian-wiki` folder and ask it to confirm everything is wired up:

```
claude
> check that node, python, pandoc, and git are all installed and reachable
```

If anything is missing it'll tell you which command failed.

---

## 4. First run

You've installed everything. Time to wire it together and ingest your first document. Allow ~10 minutes.

### a. Configure your environment

Open a terminal in the repo root (the `student-obsidian-wiki/` folder) and copy the env template:

**Windows (PowerShell):**
```powershell
Copy-Item .env.example .env
notepad .env
```

**macOS (Terminal):**
```bash
cp .env.example .env
open -e .env
```

You only need to set one variable to start — leave the rest blank:

```env
OBSIDIAN_VAULT_PATH=./vault
OBSIDIAN_SOURCES_DIR=
```

`OBSIDIAN_VAULT_PATH=./vault` is correct as-is. `OBSIDIAN_SOURCES_DIR` is where you'll later point Claude at a folder of readings/PDFs/notes to ingest in bulk — leave it empty for now and we'll use the `_raw/` drop-folder instead.

Save and close.

### b. Open the vault in Obsidian

1. Launch Obsidian.
2. On the welcome screen, click **Open folder as vault**.
3. Navigate to `student-obsidian-wiki/vault` and click **Select Folder**.
4. Obsidian will detect the bundled community plugins and ask whether to trust them — click **Trust author and enable plugins**.
5. The vault opens. You should see `index.md`, `hot.md`, `log.md`, and the empty content folders in the left sidebar.

Leave Obsidian open in the background while you work — pages Claude creates will appear here in real time.

### c. Launch Claude Code

Back in your terminal, in the repo root:

```
claude
```

Claude will start, read `CLAUDE.md` automatically, and tell you the wiki skills are loaded. You're now talking to your wiki librarian.

### d. Confirm everything works

Ask Claude for a status report:

```
> wiki-status
```

It should respond with something like *"Vault is empty. No sources configured. Manifest has 0 entries."* That's the expected starting state.

### e. Ingest your first document

Drop a markdown file, PDF, or article you want to remember into `vault/_raw/`. Anything works — a journal entry, a class reading, a saved web article.

Then in Claude:

```
> ingest the file in _raw
```

Claude will:
1. Read the file
2. Extract the meaningful claims and concepts
3. Write one or more new pages into the appropriate vault category (`study/`, `career/`, etc.)
4. Update `index.md`, `log.md`, and `hot.md`
5. Delete the original from `_raw/` (it's been distilled)

Switch over to Obsidian — the new pages should appear in the sidebar immediately. Open one. You'll see frontmatter at the top, a body in clean prose, and `[[wikilinks]]` to related concepts (which won't resolve yet because you've only ingested one file — that's normal).

### What to do next

Try these as you build up content:

| Want to… | Ask Claude |
|---|---|
| See what's in the wiki | `wiki-status`, or `what does the wiki know about <topic>` |
| Bulk-ingest a folder | Set `OBSIDIAN_SOURCES_DIR` in `.env`, then `ingest my sources` |
| Save a web article | `ingest this URL: <url>` |
| Find broken links / orphans | `wiki-lint` |
| Connect related pages | `cross-link the wiki` |
| Export a section as PDF | `publish my study notes on <topic>` |

The wiki gets smarter the more you put in. Don't stress about structure early — Claude reorganises as you go.

---

## Credits

Inspired by Andrej Karpathy's LLM-wiki pattern. Built and maintained by [Archie Dimer](https://github.com/ajdime).
