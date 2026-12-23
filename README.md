# HARVOX AI Workspace Skill

An all-in-one AI workspace skill for AI agents — chat, code generation, debugging, file analysis, voice-style commands, study tools, productivity planning, project scaffolding and automation planning in one skill.

By **Haris Khan** ([@hariskhan123786](https://github.com/hariskhan123786)).

## What it does

The skill routes every request to the right mode and does the work in that mode:

- **Chat** — direct answers, explanations and brainstorming with continuity
- **Code Generator** — complete, runnable code with file structure and run commands
- **Debug Assistant** — root-cause first, then the fix and how to verify it
- **File Analyzer** — summarize, extract and answer questions about uploaded files
- **Voice Assistant** — short, hands-free style commands and dictation-friendly replies
- **Study Tools** — notes, flashcards, MCQs and revision plans
- **Productivity Planner** — daily plans, tasks, reminders and focus sessions
- **Project Generator** — full app plans and scaffolds, stack to deployment
- **Automation Planner** — multi-step workflows with approval gates before anything irreversible

It also keeps a running memory of your projects, preferences and open tasks, and follows strict safety rules: no secret values in output, approval before destructive or external actions, and honest reporting of what was verified.

## How to use

### Claude Code / Cursor / Codex (SKILL.md agents)

Copy this folder into your agent's skills directory, for example:

```bash
git clone https://github.com/hariskhan123786/harvox-ai-skill.git
cp -r harvox-ai-skill ~/.claude/skills/harvox-ai-workspace
```

Then just ask your agent to build, debug, analyze or plan — the skill activates from its description, or invoke it by name: `harvox-ai-workspace`.

### Agensi

This skill is packaged for the [Agensi](https://www.agensi.io) marketplace format: `SKILL.md` at the root with `references/` playbooks and prompt templates.

## Repository layout

```
SKILL.md                  # the skill: mode routing + per-mode instructions
references/workflows.md   # 7 step-by-step playbooks
references/prompts.md     # per-mode prompt templates
```

## The HARVOX app

This skill is the agent version of HARVOX AI, a full MERN-stack AI workspace web app with AI chat, code generation, debugging, voice assistant and file analysis.

- App repo: [HARVOX_AI2](https://github.com/hariskhan123786/HARVOX_AI2)
- Live demo: https://harvox-ai-2.vercel.app

## Author

**Muhammad Haris Khan** — Full Stack Developer, Quetta, Pakistan.
GitHub: [@hariskhan123786](https://github.com/hariskhan123786)
