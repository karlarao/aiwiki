---
name: wiki
description: File entries (URLs, notes, references) into the AI Wiki in this repository. Use when the user shares a link or note to save to the wiki, asks to add/update/reorganize wiki entries, or mentions "the wiki". Categorizes the input, writes the markdown entry, updates the topic indexes, and regenerates the single-page viewer data.
---

# AI Wiki filing skill

This repository is a personal wiki of markdown files with a TiddlyWiki-style single-page viewer (`index.html`). Full operating manual: **read `AGENTS.md` at the repo root before filing** — it is the source of truth. Summary of the procedure:

## Filing entries

1. **Read what was shared.** For URLs, fetch and read the page so the entry can be annotated with what it is and why it matters — entries are curated reference notes, not link dumps.
2. **Categorize.** Pick a topic folder. You own the taxonomy: create a new topic folder when a genuinely new topic emerges, split overgrown sections, reorganize when patterns appear.
3. **Write or update the entry** (`.md` file, first line `# Title`). Link related entries with relative links — these power the viewer's related/backlink footers.
4. **Update the indexes:** add the entry to the topic's `README.md` with a one-line description; if you created a new topic folder, give it a `README.md` and add it to the Contents list in the root `README.md`.
5. **Regenerate the viewer data (never skip):**

   ```
   python3 scripts/build-wiki.py
   ```

   Without this, `index.html` shows stale content. The script works from any cwd.

## Rules

- Never edit `wiki-data.js` by hand (generated) or regenerate `index.html` (static viewer — direct edits only, for UI changes).
- If asked what's in the wiki or where something is filed, search the markdown files directly. The viewer's Timeline is driven by file modification times — avoid touching files you aren't actually changing.
