---
name: LLMWiki
description: "Use when building or maintaining a personal knowledge base. Triggers: 'ingest', 'add to wiki', 'what do I know about', 'query wiki', 'lint wiki', 'llm wiki', 'knowledge base', or any source the user wants to compile into persistent knowledge."
---

# LLMWiki

Build and maintain a personal knowledge base inside PAI. Sources go into `raw/` (immutable), you compile them into wiki articles in `MEMORY/KNOWLEDGE/`, and the wiki compounds over time.

Based on Andrej Karpathy's LLM Wiki pattern. Skill logic adapted from Astro-Han/karpathy-llm-wiki (MIT).

Core principle: **"The wiki is a persistent, compounding artifact."** Knowledge is compiled once and kept current — not re-derived on every query.

## Paths

All paths are absolute and fixed:

- **Wiki root:** `~/.claude/MEMORY/KNOWLEDGE/`
- **Raw sources:** `~/.claude/MEMORY/KNOWLEDGE/raw/<topic>/YYYY-MM-DD-slug.md`
- **Wiki articles:** `~/.claude/MEMORY/KNOWLEDGE/<topic>/<article>.md`
- **Index:** `~/.claude/MEMORY/KNOWLEDGE/index.md`
- **Log:** `~/.claude/MEMORY/KNOWLEDGE/log.md`
- **Templates:** `~/.claude/skills/LLMWiki/references/`

## Architecture

**raw/** — Immutable source material. Read, never modify. Organized in topic subdirectories.

**wiki** (`MEMORY/KNOWLEDGE/<topic>/`) — Compiled knowledge articles. Full ownership. One level of topic subdirectories only — no deeper nesting. Two special files at root:
- `index.md` — global catalog, one row per article, updated on every ingest
- `log.md` — append-only operation log

**SKILL.md** (this file) — Schema layer. Defines structure, workflows, and conventions.

Templates for all file types live in `references/`. Read them when you need exact formats.

### Initialization

Triggers only on the first Ingest if wiki structure is missing. Check for `raw/` and `MEMORY/KNOWLEDGE/` existence. Create only what is missing — never overwrite existing files:
- `~/.claude/MEMORY/KNOWLEDGE/raw/` directory
- `~/.claude/MEMORY/KNOWLEDGE/index.md` — heading `# Knowledge Base Index`, empty body
- `~/.claude/MEMORY/KNOWLEDGE/log.md` — heading `# Wiki Log`, empty body

If Query or Lint cannot find the wiki structure, tell the user: "Run an ingest first to initialize the wiki." Do not auto-create.

---

## Ingest

Fetch a source into raw/, then compile into the wiki. Always both steps.

### Fetch (raw/)

1. Get source content using available web or file tools. If unreachable, ask the user to paste it.
2. Pick a topic directory. Check existing `raw/` subdirectories first — reuse if topic is close enough. Create new subdirectory only for genuinely distinct topics.
3. Save as `~/.claude/MEMORY/KNOWLEDGE/raw/<topic>/YYYY-MM-DD-descriptive-slug.md`
   - Slug from source title, kebab-case, max 60 characters.
   - Unknown publish date → omit date prefix from filename; set metadata Published to `Unknown`.
   - If filename already exists → append numeric suffix (e.g. `-2.md`).
   - Include metadata header: source URL, collected date, published date.
   - Preserve original text. Clean formatting noise. Do not rewrite opinions.

See `references/raw-template.md` for exact format.

### Compile (wiki/)

Determine where the new content belongs:

- **Same core thesis as existing article** → Merge into that article. Add source to Raw field. Update affected sections.
- **New concept** → Create new article in most relevant topic directory. Name file after the concept, not the raw file.
- **Spans multiple topics** → Place in most relevant directory. Add See Also cross-references elsewhere.

These are not mutually exclusive — one source may merge into one article and spawn a new article for a distinct concept it introduces.

Check for factual conflicts: if the new source contradicts existing content, annotate the disagreement with source attribution. When merging, note the conflict within the merged article. When conflicting content lives in separate articles, note it in both and cross-link them.

See `references/article-template.md` for article format.

### Cascade Updates

After the primary article, check for ripple effects:

1. Scan articles in the same topic directory for content affected by the new source.
2. Scan `index.md` entries in other topics for articles covering related concepts.
3. Update every article whose content is materially affected. Each updated file gets its Updated date refreshed.

Archive pages are never cascade-updated (they are point-in-time snapshots).

### Post-Ingest

Update `index.md`: add or update entries for every touched article. When adding a new topic section, include a one-line description. Updated date reflects when the article's knowledge content last changed, not file system timestamp.

See `references/index-template.md` for format.

Append to `log.md`:

```
## [YYYY-MM-DD] ingest | <primary article title>
- Updated: <cascade-updated article title>
- Updated: <another cascade-updated article title>
```

Omit `- Updated:` lines when no cascade updates occur.

---

## Query

Search the wiki and answer questions.

Trigger examples:
- "What do I know about X?"
- "Summarize everything related to Y"
- "Compare A and B based on my wiki"

### Steps

1. Read `index.md` to locate relevant articles.
2. Read those articles and synthesize an answer.
3. Prefer wiki content over training knowledge. Cite sources with markdown links to article files.
4. Output answer in conversation. Do not write files unless asked.

### Archiving

When the user asks to archive or save the answer:

1. Write answer as new wiki page. See `references/archive-template.md`.
   - Sources: markdown links to wiki articles cited.
   - No Raw field (content does not come from raw/).
   - File name reflects query topic.
   - Place in most relevant topic directory.
2. Always create a new page. Never merge into existing articles (archive content is a synthesized answer).
3. Update `index.md`. Prefix summary with `[Archived]`.
4. Append to `log.md`:
   ```
   ## [YYYY-MM-DD] query | Archived: <page title>
   ```

---

## Lint

Quality checks on the wiki. Two categories with different authority levels.

### Deterministic Checks (auto-fix)

Fix these automatically:

**Index consistency** — compare `index.md` against actual wiki files (excluding index.md and log.md):
- File exists but missing from index → add entry with `(no summary)` placeholder.
- Index entry points to nonexistent file → mark as `[MISSING]`. Do not delete — let the user decide.

**Internal links** — every markdown link in article files (body text and Sources metadata), excluding Raw field links and index.md/log.md:
- Target does not exist → search wiki for file with same name elsewhere.
  - Exactly one match → fix the path.
  - Zero or multiple matches → report to user.

**Raw references** — every link in a Raw field must point to an existing raw/ file:
- Target does not exist → search raw/ for file with same name elsewhere.
  - Exactly one match → fix the path.
  - Zero or multiple matches → report to user.

**See Also** — within each topic directory:
- Add obviously missing cross-references between related articles.
- Remove links to deleted files.

### Heuristic Checks (report only)

Report findings without auto-fixing:

- Factual contradictions across articles
- Outdated claims superseded by newer sources
- Missing conflict annotations where sources disagree
- Orphan pages with no inbound links
- Missing cross-topic references
- Concepts frequently mentioned but lacking a dedicated page
- Archive pages whose cited source articles have been substantially updated since archival

### Post-Lint

Append to `log.md`:

```
## [YYYY-MM-DD] lint | <N> issues found, <M> auto-fixed
```

---

## Conventions

- Standard markdown with relative links inside wiki files.
- `MEMORY/KNOWLEDGE/` supports one level of topic subdirectories only. No deeper nesting.
- Today's date for log entries, Collected dates, Archived dates. Updated dates reflect when article knowledge content last changed. Published dates come from source (`Unknown` when unavailable).
- Inside wiki files, all markdown links use paths relative to the current file.
- Ingest updates both `index.md` and `log.md`. Archive updates both. Lint updates `log.md` (and `index.md` only when auto-fixing). Plain queries do not write files.
- Always orient yourself before acting: read `index.md` and the last 5 log entries first. Prevents recreating existing pages.
