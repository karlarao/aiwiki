# HOWTO: using this wiki

Quick guide for reading and operating the AI Wiki.

## Reading the wiki

Open `index.html` in a browser (double-click it, or `open index.html` from a terminal). Everything below happens inside that one page — no server needed.

- **Topic bar** (black bar at the top) — one link per topic; click to open that topic's index page.
- **Clicking any wiki link** opens that entry as a card at the top of the page, with its markdown rendered. External links open in a new browser tab.
- **Card toolbar** (hover over a card's top-right): `close`, `close others`, `permalink` (copies a URL that opens straight to that entry).
- **Card footer** — `related in <topic>:` lists the other pages in the same topic; `linked from:` lists every page that references this one.
- **Sidebar search** — type to live-filter every entry by title and content; Enter opens the first hit; Esc clears.
- **Sidebar commands** — `close all` (clear the page), `open all` (open every entry), `permaview` (copies a URL reproducing everything currently open — good for bookmarking a reading session).
- **Sidebar tabs** — `Timeline` (entries grouped by last-modified date, newest first), `All` (alphabetical), `Folders` (grouped by topic).
- The URL hash always tracks what you have open, so browser bookmarks and refresh restore your view.

## Adding entries

Paste URLs or notes to your agent inside this repo and ask it to file them. Agents read `AGENTS.md` (or `CLAUDE.md`, which points to it) and know the drill: categorize, write the entry, update the topic index, and regenerate the page data.

A ready-made skill lives at `.claude/skills/wiki/SKILL.md` — Claude Code picks it up automatically in this repo, and you can also upload it to your Claude skills (claude.ai → Settings → Capabilities) to file entries from other surfaces, like your phone driving a Cowork session.

To rebuild the single-page view manually after hand-editing a `.md` file:

```
python3 scripts/build-wiki.py
```

That refreshes `wiki-data.js` (the content snapshot the page loads); then refresh the browser. If the page ever looks stale, this is why.

## Changing the look

Edit `index.html` directly — the colors are CSS variables at the top of the file, and no build step is needed. Refresh to see changes.

## Publishing

The wiki is plain static files, so pushing the repo to GitHub with Pages enabled publishes it as-is — `index.html`, `wiki-data.js`, and `scripts/marked.min.js` are everything the page needs. Commit `wiki-data.js` (it's generated, but the published page reads it).

## How it works (30 seconds)

The `.md` files are the wiki; `index.html` is a static viewer; `scripts/build-wiki.py` snapshots all markdown into `wiki-data.js`, which the page loads and renders in-browser with `scripts/marked.min.js`. Browsers block `file://` pages from reading other local files, which is why the snapshot exists.
