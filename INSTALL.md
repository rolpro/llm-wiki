# LLMWiki — Installation Guide

**Designed for AI-assisted installation. Read and execute this file with your PAI agent.**

---

## Welcome

```
Installing LLMWiki — a persistent, compounding knowledge base for PAI.

This pack adds the /llm-wiki skill and creates MEMORY/KNOWLEDGE/ in your PAI installation.
I'll walk you through four phases. Each phase is verified before proceeding.
```

---

## Phase 1: System Analysis

Run these checks before any file operations:

```bash
# Verify PAI installation
ls ~/.claude/PAI/AISTEERINGRULES.md && echo "PAI: OK" || echo "PAI: NOT FOUND"

# Check skills directory
ls ~/.claude/skills/ && echo "skills/: OK" || echo "skills/: NOT FOUND"

# Check for existing LLMWiki
ls ~/.claude/skills/LLMWiki 2>/dev/null && echo "WARNING: LLMWiki already installed" || echo "LLMWiki: clean install"

# Check for existing KNOWLEDGE directory
ls ~/.claude/MEMORY/KNOWLEDGE/ 2>/dev/null && echo "WARNING: KNOWLEDGE/ already exists" || echo "KNOWLEDGE/: clean install"

# Check USER/AISTEERINGRULES.md
ls ~/.claude/PAI/USER/AISTEERINGRULES.md 2>/dev/null && echo "AISTEERINGRULES: exists (will append)" || echo "AISTEERINGRULES: will create"
```

**If LLMWiki is already installed:** ask the user whether to overwrite or abort.
**If KNOWLEDGE/ already exists:** preserve existing content, only create missing files.

---

## Phase 2: Create MEMORY/KNOWLEDGE/ Structure

```bash
mkdir -p ~/.claude/MEMORY/KNOWLEDGE/raw
```

Create `~/.claude/MEMORY/KNOWLEDGE/index.md`:
```markdown
# Knowledge Base Index

<!-- Articles appear here after first ingest. -->
```

Create `~/.claude/MEMORY/KNOWLEDGE/log.md`:
```markdown
# Wiki Log

<!-- Activity is logged here (ingest, query archive, lint). -->
```

---

## Phase 3: Install Skill

```bash
# Create symlink from PAI skills directory to pack
ln -sf ~/Projects/PaiPacks/LLMWiki/src/skills/LLMWiki ~/.claude/skills/LLMWiki

# Verify symlink
ls -la ~/.claude/skills/LLMWiki
```

Expected output: `LLMWiki -> /Users/<name>/Projects/PaiPacks/LLMWiki/src/skills/LLMWiki`

---

## Phase 4: Configure AISTEERINGRULES

Read `src/aisteeringrules-extension.md` from this pack.

- If `~/.claude/PAI/USER/AISTEERINGRULES.md` **does not exist**: create it with the extension content.
- If it **already exists**: append the `## LLMWiki` section from the extension to the existing file.

Do not duplicate rules if LLMWiki section already present.

---

## Done

Run `VERIFY.md` checks to confirm successful installation.
