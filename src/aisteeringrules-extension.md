# AI Steering Rules — LLMWiki Extension

Add this section to `~/.claude/PAI/USER/AISTEERINGRULES.md` after installing the LLMWiki pack.

---

## LLMWiki

**Archive synthesized insights without asking.**
After any deep research, analysis, or query that produces a novel synthesis, create an archive page in `MEMORY/KNOWLEDGE/` via the LLMWiki archive workflow — without asking for confirmation. Only skip if the output is clearly ephemeral (quick lookups, status checks).

Bad: Complete deep research → ask "should I save this to the wiki?"
Correct: Complete deep research → directly archive the synthesis as a wiki page.

**Annotate contradictions, never overwrite.**
When new information contradicts existing wiki content, add a conflict annotation to both the existing article and the new source summary. Never silently replace the old claim.

Bad: New source says X, old article says Y → rewrite old article to say X.
Correct: Note disagreement in both articles with source attribution. Let Roland resolve.

**Orient before ingesting.**
Before any ingest or query, read `MEMORY/KNOWLEDGE/index.md` and the last 5 entries of `log.md`. Prevents duplicate articles and ensures consistent taxonomy.

Bad: Ingest source → create new article without checking if topic already exists.
Correct: Read index → find related articles → merge or create with awareness of existing structure.
