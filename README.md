# deep-clean

Full-spectrum consolidation for Claude Code configuration files.

Most dream/consolidation skills only touch memory files. **deep-clean** audits and optimizes everything:

- `CLAUDE.md` — dead file paths, stale structure docs, outdated endpoint lists
- `.claude/rules/` — stack mismatches (frontend rules in a backend project), duplications with CLAUDE.md, vague directives
- `.claude/skills/` — unused skills, stack-irrelevant skills, oversized reference files
- `memory/` — standard dream consolidation (duplicates, contradictions, stale entries, relative dates)

## Install

```bash
# Via skills CLI (Vercel)
skills add JulienMicrofacto/deep-clean-skill -g

# Or manually
git clone https://github.com/JulienMicrofacto/deep-clean-skill.git ~/.claude/skills/deep-clean
```

## Usage

In any Claude Code session:

```
/deep-clean
```

Or just say: "run deep clean"

First run is always a **dry run** (audit report only). Review the report, then say "apply changes" to proceed.

## What It Detects

| Issue | Example |
|-------|---------|
| Dead file paths | CLAUDE.md says `app/foo/bar.py` but it was deleted 2 weeks ago |
| Stack mismatches | `svelte.md` rule in a Python/FastAPI project |
| Duplicated rules | Same git convention in CLAUDE.md AND `rules/conventions.md` |
| Vague directives | "Write clean code" — no measurable threshold |
| Stale memory | Memory entry references a function that was renamed |
| Bloated index | MEMORY.md over 200 lines |
| Contradictions | Rule A says "use tabs", Rule B says "use spaces" |
| Unused skills | Skill installed but never triggered in recent sessions |

## Auto-trigger (optional)

Deep clean can run automatically every 7 days via a Stop hook:

```bash
# Make scripts executable
chmod +x ~/.claude/skills/deep-clean/should-clean.sh
chmod +x ~/.claude/skills/deep-clean/clean-hook.sh
```

Then add to your `~/.claude/settings.json`:

```json
{
  "hooks": {
    "Stop": [{
      "type": "command",
      "command": "bash $HOME/.claude/skills/deep-clean/clean-hook.sh"
    }]
  }
}
```

And add to your `~/.claude/CLAUDE.md`:

```markdown
## Auto Deep Clean
If `~/.claude/.deep-clean-pending` exists at session start, run `/deep-clean` as a background subagent, then delete the flag file.
```

## 6 Phases

1. **AUDIT** — Scan everything, produce a report of all issues found
2. **CLAUDE.MD** — Fix dead paths, update structure, remove duplications, strengthen directives
3. **RULES** — Archive irrelevant rules, deduplicate, add measurable thresholds
4. **SKILLS** — Flag unused/irrelevant skills for removal (never auto-removes)
5. **MEMORY** — Standard dream: dedupe, resolve contradictions, convert relative dates, prune index
6. **VERIFY** — Validate all changes, print before/after summary

## Safety

- First run = dry run (report only, no changes)
- Backs up files before modifying
- Never deletes architectural decisions
- Never auto-removes skills (recommends only)
- All changes are Edit-based, reviewable via `git diff`

## Works With

Any project, any stack. Automatically detects:
- Python (pyproject.toml, requirements.txt)
- Node/TypeScript (package.json)
- Rust (Cargo.toml)
- Go (go.mod)
- Ruby (Gemfile)
- Monorepos (multiple stacks)

## License

MIT
