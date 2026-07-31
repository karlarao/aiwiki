# AI Wiki

A personal wiki curated by AI — bookmarks, references, and notes you flag, categorized by topic and browsable as a single TiddlyWiki-style page.

## Workflow

1. You share URLs or notes with your AI agent (Claude Code, Codex, Cowork, ...).
2. The agent reads each one, categorizes it, and files it into the wiki as an annotated markdown entry.
3. Categories evolve organically as the collection grows — the agent is in charge of the taxonomy: creating new sections, splitting overgrown ones, reorganizing when patterns emerge.

You curate inputs; the agent curates structure. See the [HOWTO](HOWTO.md) for how to read and operate the wiki; agents follow the operating manual in `AGENTS.md`.

**Single-page view:** open [`index.html`](index.html) in a browser — every entry opens inline with rendered markdown, plus search, close all/open all, related-entry footers, and a Timeline/All/Folders sidebar. `index.html` is a static viewer; after any wiki change regenerate the content payload (`wiki-data.js`) with `python3 scripts/build-wiki.py`.

## Contents

- [AI](ai/) — AI models, agents, and usage
- [Tools](tools/) — software and utilities worth remembering
- [Reading](reading/) — articles, papers, and long-form pieces

## Recent activity

The folder tree is the mind-map: each top-level directory is a topic root, files within are leaves. To see what's been touched recently, use the **Timeline** tab in the [`index.html`](index.html) single-page view — it groups every entry by last-modified date.
