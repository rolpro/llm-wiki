# LLMWiki — PAI Pack

A [PAI](https://github.com/danielmiessler/Personal_AI_Infrastructure) Pack that adds a persistent, compounding knowledge base to your Personal AI Infrastructure. Based on Andrej Karpathy's LLM Wiki pattern.

Instead of re-deriving knowledge from raw documents on every query (RAG), LLMWiki compiles knowledge once into structured wiki pages that grow richer with every source and every question.

## What It Does

- **Ingest** — fetch a source (URL, file, text), save it to `raw/`, compile into wiki articles with cross-references
- **Query** — ask questions against the wiki; synthesize answers with citations; archive valuable answers as new wiki pages
- **Lint** — health-check the wiki: fix broken links automatically, report contradictions and orphaned pages

## Architecture

```
~/.claude/MEMORY/KNOWLEDGE/
├── index.md          ← catalog of all wiki articles
├── log.md            ← append-only activity timeline
├── raw/              ← immutable source material (never modified)
└── <topic>/          ← compiled wiki articles by topic
    └── <article>.md
```

Three layers from Karpathy:
1. **raw/** — sources the LLM reads but never modifies
2. **wiki** (`MEMORY/KNOWLEDGE/`) — LLM-compiled and maintained
3. **schema** — this SKILL.md, defining structure and workflows

## Installation

Point your AI agent at this pack:

```
"Install the LLMWiki pack from https://github.com/rolpro/llm-wiki"
```

Or follow `INSTALL.md` manually.

## Credits

Skill logic adapted from [Astro-Han/karpathy-llm-wiki](https://github.com/Astro-Han/karpathy-llm-wiki) (MIT).
Original pattern by [Andrej Karpathy](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f).

## License

MIT
