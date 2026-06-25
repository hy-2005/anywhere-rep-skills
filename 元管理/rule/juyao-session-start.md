---
description: Juyao Init + Session Start when juyao missing or present
alwaysApply: true
---

# Juyao

Each new conversation:

1. If `./juyao/` missing → **Init** empty scaffold (no copy from other projects; no `.md` in `我的笔记/`; no Skill source write). See `juyao/元管理/skill/init-scaffold.md` after first init.
2. If `./juyao/` incomplete → add missing scaffold files only; do not overwrite existing content.
3. Then **Session Start**: read `juyao/README.md` → project docs → todos → summarize in 2–3 sentences → ask to continue.
4. **Never** write `./juyao/我的笔记/` without explicit user command（「存入我的笔记」「记到我的复盘」等）.
5. Full protocol: `juyao/元管理/skill/SKILL.md` or `.cursor/skills/juyao-knowledge-base/SKILL.md`.
