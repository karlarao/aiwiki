# AI Wiki — agent operating manual

Instructions for any AI agent (Claude Code, Codex, etc.) working in this repository. Read this before making changes.

## What this is

A personal wiki of markdown files. The human shares URLs and notes; the agent reads them, categorizes them, and files them into the wiki. **The agent owns the taxonomy** — creating new sections, splitting overgrown ones, reorganizing when patterns emerge. The human curates inputs; the agent curates structure.

## Repository layout

```
README.md          wiki home page (Contents list of topics)
HOWTO.md           user guide for reading/operating the wiki
index.html         static single-page viewer (TiddlyWiki-style) — hand-edited, never generated
wiki-data.js       generated content payload for the viewer — never hand-edited
scripts/
  build-wiki.py    regenerates wiki-data.js from the .md files
  marked.min.js    vendored markdown renderer used by index.html
<topic>/           one folder per topic (ai/, tools/, reading/, ...)
  README.md        index page for the topic — lists and links every page in it
  <page>.md        individual wiki entries
```

## The one rule that must never be skipped

**After adding, editing, moving, renaming, or deleting any `.md` file, regenerate the viewer data:**

```
python3 scripts/build-wiki.py
```

The markdown files are the source of truth; `wiki-data.js` is a derived snapshot that `index.html` loads (browsers can't read local `.md` files directly over `file://`). If you skip the rebuild, the single-page view silently shows stale content. The build is a full scan and takes milliseconds — never bother with incremental schemes.

## Filing a new entry

1. Pick the topic folder (or create a new one if a genuinely new topic is emerging).
2. Write the entry as a `.md` file: first line is `# Title` (this becomes the page title in the viewer).
3. Add a link + one-line description to the topic's `README.md` index.
4. If you created a new topic folder, add it to the Contents list in the root `README.md` and give the folder a `README.md` index of its own.
5. Run `python3 scripts/build-wiki.py`.

## Linking conventions

- Link between entries with relative paths: `[some entry](some-entry.md)`, `[Tools](../tools/README.md)`.
- Folder links like `[Tools](tools/)` resolve to that folder's `README.md` in the viewer.
- The viewer builds each page's "related / linked from" footer from these links, so index links double as backlinks — file them deliberately.
- Broken internal links render struck-through in the viewer; verify targets exist.
- Links to non-markdown files (`.html`, images, PDFs) are passed through as plain relative links.

## Viewer maintenance

- UI or styling changes: edit `index.html` directly (CSS variables at the top control the palette). No build step.
- Never edit `wiki-data.js` by hand; never generate `index.html`.
- The Timeline sidebar tab orders entries by file modification time — touching a file bumps it, so avoid touching files you aren't actually changing.
- Files excluded from the wiki view are listed in `SKIP_FILES` in `scripts/build-wiki.py` (meta files like this one).

## Style

- Entries are curated reference notes, not dumps: a short framing paragraph, then organized links/tables with one-line annotations saying why each item matters.
- Convert relative dates ("today", "last week") to absolute dates when filing.
