# claude-md-builder

A [Claude Code](https://claude.com/claude-code) skill that builds a project's `CLAUDE.md` only after Claude actually understands the project.

- **Existing project:** asks you to describe it in your own words, scans the whole codebase, asks about gaps and mismatches until you confirm its summary, then drafts `CLAUDE.md` for your approval.
- **New (empty) project:** sends you to `/grill-me` first to settle the plan, then writes `CLAUDE.md` from what you agreed.

## Install

Clone the repo and copy the skill into your personal skills folder so it works in every project.

**Windows (PowerShell)**

```powershell
git clone https://github.com/baileyevan/claude-md-builder.git
New-Item -ItemType Directory -Force "$HOME\.claude\skills" | Out-Null
Copy-Item -Recurse -Force .\claude-md-builder\claude-md-builder "$HOME\.claude\skills\"
```

**macOS / Linux**

```bash
git clone https://github.com/baileyevan/claude-md-builder.git
mkdir -p ~/.claude/skills
cp -r claude-md-builder/claude-md-builder ~/.claude/skills/
```

Start a new Claude Code session, then type `/claude-md-builder` or ask Claude to create a CLAUDE.md.

## Requirements

- Claude Code
- The `grill-me` skill, for new projects (optional: without it, Claude can still interview you directly)

## Update

`git pull` in the cloned folder, then re-run the copy command.
