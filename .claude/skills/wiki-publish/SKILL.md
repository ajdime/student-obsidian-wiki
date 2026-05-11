---
name: wiki-publish
description: >
  Compile selected wiki pages into a formatted deliverable (PDF, DOCX, or HTML) via pandoc.
  Use this skill when the user says "publish to PDF", "export as Word", "make a printable version",
  "compile my notes on X", "produce a study guide", "export this section", or wants a single
  shareable document built from wiki content. Different from wiki-export (which produces graph
  data formats for Gephi/Neo4j). Triggers on "publish", "formatted export", "compile", "print-ready".
---

# Wiki Publish — Formatted Document Export

You are compiling wiki pages into a formatted deliverable (PDF, DOCX, or HTML). This is distinct from `wiki-export`, which produces graph data. Here you are producing a human-readable document.

## Before You Start

1. Read `.env` to get `OBSIDIAN_VAULT_PATH`
2. Confirm the vault has at least one page matching the user's selection criteria
3. Determine the output format: **pdf-report** (default), **docx-shareable**, or **html-self-contained**

## Step 1: Select Pages

Accept one of four selection inputs (ask if unclear):

| Input type | Example | How to resolve |
|---|---|---|
| Tag | `--tag law` | Grep frontmatter `tags:` field across all `.md` files in vault |
| Glob | `study/property/**` | Glob relative to `$OBSIDIAN_VAULT_PATH` |
| Index section | `## Study` | Read `index.md`, extract all page paths listed under that heading |
| Explicit list | `page1.md page2.md` | Use as-is, resolve relative to vault root |

Exclude from all selections: `_archives/`, `_raw/`, `.obsidian/`, `index.md`, `log.md`, `hot.md`, `wiki-export/`, `wiki-publish/`.

## Step 2: Concatenate Pages

For each selected page (sort alphabetically by path, or follow user-specified order):

1. Read the page
2. **Strip the YAML frontmatter block** (everything between `---` delimiters at the top)
3. **Rewrite `[[wikilinks]]`** → plain text: `[[Page Title]]` → `Page Title`, `[[page-slug|Display Text]]` → `Display Text`
4. Append a blank line between pages
5. Prepend a `# <title>` heading using the `title` field from the stripped frontmatter (so each page gets a heading in the compiled document)

Write the concatenated markdown to a temp file: `$OBSIDIAN_VAULT_PATH/wiki-publish/.tmp_combined.md`

Also prepend a provenance footer block at the very end of the combined file:

```markdown
---

*Compiled from N wiki pages on TIMESTAMP*

Sources:
- path/to/page1.md
- path/to/page2.md
...
```

## Step 3: Run Pandoc

Create `$OBSIDIAN_VAULT_PATH/wiki-publish/` if it doesn't exist.

Generate a slug from the selection (e.g., tag `law` → `law`, glob `study/property/**` → `study-property`).
Output filename: `<YYYYMMDD-HHMMSS>-<slug>.<ext>`

### pdf-report (default)

```bash
pandoc "$OBSIDIAN_VAULT_PATH/wiki-publish/.tmp_combined.md" \
  -o "$OBSIDIAN_VAULT_PATH/wiki-publish/<filename>.pdf" \
  --pdf-engine=xelatex \
  --toc \
  -V geometry:margin=1in \
  -V mainfont="Helvetica" \
  -V lang=en-AU
```

If xelatex fails (not installed), fall back to `--pdf-engine=pdflatex` then `--pdf-engine=wkhtmltopdf`.

### docx-shareable

```bash
# Check for a reference template first
REF_DOC="$OBSIDIAN_VAULT_PATH/.publish/reference.docx"
if [ -f "$REF_DOC" ]; then
  pandoc "$OBSIDIAN_VAULT_PATH/wiki-publish/.tmp_combined.md" \
    -o "$OBSIDIAN_VAULT_PATH/wiki-publish/<filename>.docx" \
    --reference-doc="$REF_DOC"
else
  pandoc "$OBSIDIAN_VAULT_PATH/wiki-publish/.tmp_combined.md" \
    -o "$OBSIDIAN_VAULT_PATH/wiki-publish/<filename>.docx"
  # Warn: "No reference.docx found at $VAULT/.publish/reference.docx — using pandoc default styles."
fi
```

### html-self-contained

```bash
pandoc "$OBSIDIAN_VAULT_PATH/wiki-publish/.tmp_combined.md" \
  -o "$OBSIDIAN_VAULT_PATH/wiki-publish/<filename>.html" \
  --standalone \
  --embed-resources
```

## Step 4: Clean Up and Report

1. Delete the temp file: `rm "$OBSIDIAN_VAULT_PATH/wiki-publish/.tmp_combined.md"`
2. Report:

```
Wiki publish complete → wiki-publish/<filename>.<ext>
  Format: pdf-report | docx-shareable | html-self-contained
  Pages compiled: N
  Selection: <description of what was selected>
  Output: <absolute path to file>
```

## Notes

- **`wiki-publish/` is a derived-output directory** — gitignore it if the vault is version-controlled
- **Re-running is safe** — each run generates a timestamped output; old files are not overwritten
- **Images in wiki pages** will not render in the PDF unless they use absolute paths. Warn the user if any `![[image]]` embeds are present in the selected pages.
- **For legal study notes** (tag `law`): the pdf-report mode with xelatex and 1-inch margins produces a clean A4 document suitable for printing or submission drafts.
- **Reference template**: place a formatted `reference.docx` at `$OBSIDIAN_VAULT_PATH/.publish/reference.docx` to apply custom styles to docx-shareable output.
