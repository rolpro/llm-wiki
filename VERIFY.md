# LLMWiki — Verification Checklist

Run after installation to confirm everything is in place.

```bash
echo "=== LLMWiki Verification ==="

# 1. Skill symlink
if [ -L ~/.claude/skills/LLMWiki ]; then
  echo "OK  Skill symlink exists"
  ls -la ~/.claude/skills/LLMWiki
else
  echo "FAIL Skill symlink missing at ~/.claude/skills/LLMWiki"
fi

# 2. SKILL.md reachable
if [ -f ~/.claude/skills/LLMWiki/SKILL.md ]; then
  echo "OK  SKILL.md reachable"
else
  echo "FAIL SKILL.md not found via symlink"
fi

# 3. Templates reachable
for t in article-template raw-template index-template archive-template; do
  if [ -f ~/.claude/skills/LLMWiki/references/$t.md ]; then
    echo "OK  references/$t.md"
  else
    echo "FAIL references/$t.md missing"
  fi
done

# 4. KNOWLEDGE/ structure
for p in ~/.claude/MEMORY/KNOWLEDGE ~/.claude/MEMORY/KNOWLEDGE/raw ~/.claude/MEMORY/KNOWLEDGE/index.md ~/.claude/MEMORY/KNOWLEDGE/log.md; do
  if [ -e "$p" ]; then
    echo "OK  $p"
  else
    echo "FAIL $p missing"
  fi
done

# 5. AISTEERINGRULES
if [ -f ~/.claude/PAI/USER/AISTEERINGRULES.md ]; then
  echo "OK  USER/AISTEERINGRULES.md exists"
  grep -q "LLMWiki" ~/.claude/PAI/USER/AISTEERINGRULES.md && echo "OK  LLMWiki section present" || echo "FAIL LLMWiki section missing"
else
  echo "FAIL USER/AISTEERINGRULES.md missing"
fi

echo "=== Done ==="
```

All lines should show `OK`. Fix any `FAIL` before using the skill.
