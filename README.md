<!-- markframe:start -->
<p align="center">
  <picture><source media="(prefers-color-scheme: dark)" srcset="./brand/readme/hero.svg"/><source media="(prefers-color-scheme: light)" srcset="./brand/readme/hero-light.svg"/><img src="./brand/readme/hero.svg" width="100%" alt="scriv2obsidian -- Move out of Scrivener. Keep every snapshot."/></picture>
</p>

<p align="center">
  <a href="#quick-start"><picture><source media="(prefers-color-scheme: dark)" srcset="./brand/readme/nav-quick-start.svg"/><source media="(prefers-color-scheme: light)" srcset="./brand/readme/nav-quick-start-light.svg"/><img src="./brand/readme/nav-quick-start.svg" alt="Quick Start"/></picture></a>&nbsp;
  <a href="#before-and-after"><picture><source media="(prefers-color-scheme: dark)" srcset="./brand/readme/nav-before-after.svg"/><source media="(prefers-color-scheme: light)" srcset="./brand/readme/nav-before-after-light.svg"/><img src="./brand/readme/nav-before-after.svg" alt="Before &amp; After"/></picture></a>&nbsp;
  <a href="#how-snapshots-become-history"><picture><source media="(prefers-color-scheme: dark)" srcset="./brand/readme/nav-git-snapshots.svg"/><source media="(prefers-color-scheme: light)" srcset="./brand/readme/nav-git-snapshots-light.svg"/><img src="./brand/readme/nav-git-snapshots.svg" alt="Git Snapshots"/></picture></a>&nbsp;
  <a href="docs/FAQ.md"><picture><source media="(prefers-color-scheme: dark)" srcset="./brand/readme/nav-faq.svg"/><source media="(prefers-color-scheme: light)" srcset="./brand/readme/nav-faq-light.svg"/><img src="./brand/readme/nav-faq.svg" alt="FAQ"/></picture></a>
</p>

<p align="center">
  <a href="#before-and-after"><picture><source media="(prefers-color-scheme: dark)" srcset="./brand/readme/card-preserves-links-comments.svg"/><source media="(prefers-color-scheme: light)" srcset="./brand/readme/card-preserves-links-comments-light.svg"/><img src="./brand/readme/card-preserves-links-comments.svg" width="48.8%" alt="Preserves Links &amp; Comments"/></picture></a>&nbsp;
  <a href="#how-snapshots-become-history"><picture><source media="(prefers-color-scheme: dark)" srcset="./brand/readme/card-dated-snapshot-replay.svg"/><source media="(prefers-color-scheme: light)" srcset="./brand/readme/card-dated-snapshot-replay-light.svg"/><img src="./brand/readme/card-dated-snapshot-replay.svg" width="48.8%" alt="Dated Snapshot Replay"/></picture></a>
  <br/>
  <a href="#what-survives-and-what-does-not"><picture><source media="(prefers-color-scheme: dark)" srcset="./brand/readme/card-typed-character-place-sheets.svg"/><source media="(prefers-color-scheme: light)" srcset="./brand/readme/card-typed-character-place-sheets-light.svg"/><img src="./brand/readme/card-typed-character-place-sheets.svg" width="48.8%" alt="Typed Character &amp; Place Sheets"/></picture></a>&nbsp;
  <a href="#quick-start"><picture><source media="(prefers-color-scheme: dark)" srcset="./brand/readme/card-inspect-dry-run-convert.svg"/><source media="(prefers-color-scheme: light)" srcset="./brand/readme/card-inspect-dry-run-convert-light.svg"/><img src="./brand/readme/card-inspect-dry-run-convert.svg" width="48.8%" alt="Inspect, Dry-Run &amp; Convert"/></picture></a>
</p>

---
<!-- markframe:end -->

# scrivener-to-obsidian

Turn a Scrivener project into an Obsidian vault **without losing your history.** Binder order, synopses, notes, labels, footnotes, links, research files, and every snapshot you ever took, replayed as git commits with their original titles and dates.

One static binary. Go standard library only. No pandoc, no network, and your `.scriv` package is never touched.

> Part of [Oakfall](https://oakfall.app/), a writing studio for Obsidian. This importer writes the Oakfall vault spec, so the plugin picks your projects up as-is. It is also useful on its own.

## What happens to your project

<!-- markframe:block:importer-pipeline:start -->
<p align="center">
  <picture><source media="(prefers-color-scheme: dark)" srcset="./brand/readme/diagram-importer-pipeline.svg"/><source media="(prefers-color-scheme: light)" srcset="./brand/readme/diagram-importer-pipeline-light.svg"/><img src="./brand/readme/diagram-importer-pipeline.svg" width="100%" alt="SCRIVENER 3 TO OAKFALL VAULT PIPELINE -- .SCRIV PACKAGE → OWN RTF READER → VAULT TREE → GIT HISTORY"/></picture>
</p>
<!-- markframe:block:importer-pipeline:end -->

## Before and after

| In Scrivener | In your vault |
|---|---|
| Binder folder | Folder, numbered to keep the order |
| Document | `NN Title.md` |
| Folder with its own text | Folder note `NN Title/NN Title.md` |
| Title, created, modified | Frontmatter |
| Synopsis (index card) | `synopsis:` |
| Document notes | `> [!note]` callout at the end of the file |
| Label, status | `label:`, `status:` by name |
| Keywords | `tags:` |
| Custom metadata | `meta:` keyed by field title |
| Footnotes | `[^1]` Markdown footnotes |
| Comments | `%% comment %%` right after the anchored text |
| Internal links | `[[Title]]` wikilinks |
| Web links | `[text](url)` |
| Inline images | `_attachments/`, embedded with `![[...]]` |
| Research PDFs and images | Copied into `Research/` |
| Bookmarks | `bookmarks:` as wikilinks |
| Snapshots | git commits, see below |
| Trash | Skipped unless you ask |

## How snapshots become history

Scrivener keeps each snapshot as a dated RTF file next to the document. The importer sorts every snapshot in the project by date and commits them in order, each one touching only its own document, with the author date set to when you took it. Your current text lands in a final import commit on top.

<!-- markframe:block:importer-snapshot-flow:start -->
<p align="center">
  <picture><source media="(prefers-color-scheme: dark)" srcset="./brand/readme/diagram-importer-snapshot-flow.svg"/><source media="(prefers-color-scheme: light)" srcset="./brand/readme/diagram-importer-snapshot-flow-light.svg"/><img src="./brand/readme/diagram-importer-snapshot-flow.svg" width="100%" alt="CHRONOLOGICAL SNAPSHOT REPLAY INTO GIT -- 2020-01-19 → 2020-02-13 → 2021-10-02 → FINAL IMPORT"/></picture>
</p>
<!-- markframe:block:importer-snapshot-flow:end -->

Each snapshot commit carries trailers a tool can filter on without guessing:

```
snap(Manuscript/01 Part One/02 Chapter Two.md): Second Draft

Snapshot-Title: Second Draft
Snapshot-Doc-Id: 9B2C1F7A-4E63-4D8B-A1F0-2C5E7D9A3B41
Snapshot-Source: scrivener
Word-Count: 2417
```

`git log --grep="Snapshot-Doc-Id: 9B2C..."` lists one document's snapshots across renames. The Oakfall plugin shows the same list in a sidebar with side-by-side compare and restore.

## Quick start

<!-- markframe:block:importer-quickstart-cli:start -->
<p align="center">
  <picture><source media="(prefers-color-scheme: dark)" srcset="./brand/readme/code-importer-quickstart-cli.svg"/><source media="(prefers-color-scheme: light)" srcset="./brand/readme/code-importer-quickstart-cli-light.svg"/><img src="./brand/readme/code-importer-quickstart-cli.svg" width="100%" alt="SESSION 1 — INSPECT BEFORE CONVERTING, THEN REPLAY SNAPSHOTS AS GIT COMMITS"/></picture>
</p>

<details>
<summary>Copy runnable commands</summary>

```bash
go install github.com/oakfall/scrivener-to-obsidian/cmd/scriv2obsidian@main
scriv2obsidian inspect ~/Dropbox/Apps/Scrivener/Novel.scriv
scriv2obsidian convert -out ~/Writing -git ~/Dropbox/Apps/Scrivener/Novel.scriv
```

</details>
<!-- markframe:block:importer-quickstart-cli:end -->

Open `~/Writing` as a vault in Obsidian. Done.

| Flag | Effect |
|---|---|
| `-out DIR` | Vault directory to write into. Required. |
| `-git` | Initialise a repository if needed and replay snapshots as commits. Needs `git` on PATH. |
| `-poetry` | Treat single paragraph breaks as line breaks, blank lines as stanza breaks. Use for verse. |
| `-no-prefix` | Write `order:` frontmatter instead of numeric file prefixes. |
| `-include-trash` | Export the Trash folder too. |
| `-author "Name <email>"` | Git identity for the commits. Defaults to your git config. |
| `-dry-run` | Print the plan and write nothing. |

Run it as many times as you like; the source package is read-only to the tool.

## What survives and what does not

**Survives:** paragraphs, line breaks, bold, italic, underline, strikethrough, super and subscript, bulleted and numbered lists, tabs, web links, internal links, comments, footnotes, inline images, curly quotes and dashes, every Unicode character.

**Does not:** Scrivener named styles, fonts, colours, alignment, and tables. Scrivener 1 and 2 projects are not read; open and save them in Scrivener 3 first.

**Characters and places.** Scrivener has no document type for a character sheet, so the importer reads the Novel template's convention: a document under a folder called Characters becomes a character, one under Places, Settings, or Locations becomes a setting, at the root or inside Research. Each is matched by name in the prose, and a subfolder of Characters is written as its documents' faction, the way a cast is grouped. Sheets kept anywhere else stay text; a reader can retype a folder afterwards.

**Two behaviours worth knowing.** Trash is skipped, including snapshots of trashed documents; `inspect` shows those separately, and `-include-trash` brings them along. When Scrivener left two snapshot files for one instant, one per time zone the Mac was in, the importer keeps one if the bytes are identical and both if they differ.

## Questions

[FAQ](docs/FAQ.md): backlinks on research files, numbering, folder notes, trash, snapshot counts, poetry, what formatting survives, iCloud.

## Why another converter

The existing tools export text and folders. None carry snapshots across, and most drop notes, footnotes, and links. This one is built around a small written [vault spec](https://github.com/oakfall/oakfall/blob/main/docs/spec.md) so the output is usable by any tool, with or without a plugin, and it reads RTF itself because pandoc's RTF reader silently deletes hyperlink fields, which is where Scrivener keeps comments and internal links.

## Status

<!-- markframe:block:importer-validation-stats:start -->
<p align="center">
  <picture><source media="(prefers-color-scheme: dark)" srcset="./brand/readme/stats-importer-validation-stats.svg"/><source media="(prefers-color-scheme: light)" srcset="./brand/readme/stats-importer-validation-stats-light.svg"/><img src="./brand/readme/stats-importer-validation-stats.svg" width="100%" alt="REAL-PROJECT VALIDATION · I0–I7 DONE -- BOOKS: 14, WORD DELTA: ≤ 0.16%, RUNTIME DEPS: 0, SOURCE PACKAGE: Read-Only"/></picture>
</p>
<!-- markframe:block:importer-validation-stats:end -->

Pre-release, working. The full pipeline runs: binder, layout, frontmatter, footnotes and comments, links, inline images, research assets, snapshots to the files store and to git. Validated on fourteen real Scrivener 3 projects: document, snapshot, and asset counts matched the packages exactly, and word counts came within 0.16% of an independent RTF conversion. What remains for v0.1.0 is release binaries. Until then:

```
go install github.com/oakfall/scrivener-to-obsidian/cmd/scriv2obsidian@main
```

## License and affiliation

Apache License 2.0, copyright 0xSpectra LLC and the Oakfall Authors; see NOTICE. An independent project, not affiliated with or endorsed by Literature & Latte, the makers of Scrivener, or by Obsidian. Those names are trademarks of their respective owners.
