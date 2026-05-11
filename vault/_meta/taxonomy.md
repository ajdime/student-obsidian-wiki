---
title: Tag Taxonomy
type: meta
updated:
---

# Tag Taxonomy

The canonical tag vocabulary for this vault. Every page should use tags from this list. Add new tags here first before using them on a page.

The `tag-taxonomy` skill enforces this list and the `graph-colorize` skill reads it to colour the Obsidian graph view.

## Domain tags (colour-coded)

These are the broad subject-area tags. Each maps to a colour group in the Obsidian graph view.

| Tag | Colour | Use for |
|---|---|---|
| `law` | purple | Legal concepts, cases, statutes, doctrine |
| `politics` | navy | Political theory, parties, elections, governance |
| `career` | green | Jobs, employers, professional development, networking |
| `personal` | orange | Journal, relationships, life admin |
| `technology` | teal | Software, tools, technical concepts |
| `education` | amber | Courses, study materials, university units |
| `health` | rose | Medical, fitness, nutrition, wellbeing |

## Structural tags

These describe what *kind* of page something is, regardless of subject.

| Tag | Use for |
|---|---|
| `concept` | An idea, theory, or framework |
| `entity` | A specific person, organisation, or place |
| `project` | An ongoing piece of work |
| `synthesis` | Cross-cutting page that draws together multiple concepts |
| `journal` | Dated personal reflection or log entry |
| `reference` | Resources to look up (cheatsheets, indexes, contact lists) |

## How to extend

1. Add the new tag to the appropriate table above.
2. Run the `tag-taxonomy` skill to validate existing pages still align.
3. Run the `graph-colorize` skill to refresh the Obsidian graph colours if you added a domain tag.

## Rules

- **One tag per axis.** A page about a Victorian property law case should be tagged `law` + `concept` (or `case`), not `law` + `politics` + `concept` + `evidence`.
- **Lowercase, hyphenated.** `human-rights`, not `Human Rights` or `humanRights`.
- **No throwaway tags.** If you'd only ever use a tag once, it doesn't belong here — use a wikilink instead.
