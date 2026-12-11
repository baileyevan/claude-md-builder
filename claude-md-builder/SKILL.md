---
name: claude-md-builder
description: Build or rebuild a project's CLAUDE.md by learning what the project is, from the user's own words and the codebase, then asking questions until it is clear. Use when the user asks to create, write, set up or redo a CLAUDE.md, or starts work in a project that has none.
---

# CLAUDE.md builder

Goal: a CLAUDE.md written only after you and the user agree on exactly what this project is and how it is built. Writing early is the failure: every guess baked into CLAUDE.md misleads every later session.

## 1. Detect the branch

Look at the project folder (ignore `.git`, `node_modules`, build output, lockfiles, and an existing CLAUDE.md).

- **Existing project**: there is source code, docs, or config to learn from → go to step 2.
- **New project**: the folder is empty or holds only boilerplate → go to step 5.

If an existing CLAUDE.md is present, read it and ask whether to improve it or start over.

## 2. Ask for the user's description

Before reading code, ask: "In your own words, what is this project, who is it for, and what are you trying to build next?" Wait for the answer. It is the lens for the scan, and later the yardstick for disagreements.

## 3. Scan the whole codebase

Learn the project end to end. For anything beyond a small repo, hand the sweep to an `Explore` subagent ("very thorough") and ask it to return a short summary covering:

- Purpose and main features, as the code shows them
- Stack: languages, frameworks, key libraries, versions
- Layout: what each top-level folder holds, entry points
- Commands: install, dev, build, test, lint, format (from `package.json`, `Makefile`, `pyproject.toml`, CI files, etc.)
- Conventions: naming, patterns, state management, error handling, test style
- Gotchas: odd setup, env vars needed, generated files, things that look wrong but are intentional
- Contradictions: anything that disagrees with the user's description, or half-finished work

Done when every bullet has an answer or is marked unknown.

## 4. Close the gaps with questions

Compare the user's description with the scan. Ask about every mismatch and every unknown that would change how an agent works here. Ask in small batches (`AskUserQuestion` when the choices are clear, plain questions otherwise), and keep asking until you can state the project back in one paragraph and the user confirms it is right.

Good questions to cover when the scan did not settle them: the next goal, what is off-limits or fragile, preferred patterns when several exist in the code, how changes are verified, and any rule the user always has to repeat to agents.

Done when the user has confirmed your one-paragraph summary. Then go to step 6.

## 5. New project: grill first

There is nothing to learn from yet, so the shared understanding has to come from the user. Tell them:

> This project is empty, so I need to understand it from you. Type **/grill-me** and describe what you want to build. It will interview you until the plan is sharp. When it's done, come back to me (or invoke this skill again) and I'll write the CLAUDE.md from what we settled.

Stop here and wait. When the grilling is finished, summarise the agreed plan in one paragraph, get the user's confirmation, fill any gaps from step 4's list, then go to step 6.

## 6. Write CLAUDE.md

Write `CLAUDE.md` at the project root. Keep it short; it loads into every session. Include only what an agent cannot find quickly by looking: the purpose, the reasons behind choices, the unwritten rules, the gotchas. Point to files rather than copying them.

```markdown
# <Project name>

<2–4 sentences: what it is, who it's for, the current goal.>

## Stack
<One line per key technology, only what matters for working here.>

## Layout
<Top-level folders that aren't self-explanatory, one line each.>

## Commands
<Install / dev / build / test / lint, exact commands.>

## Conventions
<Rules to follow, stated positively: "Use X for Y".>

## Gotchas
<Fragile areas, intentional oddities, things to leave alone.>
```

Drop any section with nothing worth saying. Show the draft to the user, apply their edits, then save it. Done when the file is saved and the user has approved it.
