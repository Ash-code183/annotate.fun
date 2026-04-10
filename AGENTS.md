# AGENTS.md — annotate.fun

## Overview

annotate.fun runs on a Paperclip + gstack stack. Paperclip coordinates 5 autonomous agents; gstack's 23 skills power each individual agent's cognitive depth.

> **The key distinction:**
> - **gstack** = Garry Tan's YC mental models encoded as slash commands. Makes a single Claude Code session ship at team speed.
> - **Paperclip** = Coordinates multiple Claude Code agents in parallel with a mission control dashboard, human inbox, and budget controls.
> - **Together**: Paperclip manages the fleet; gstack makes each agent in the fleet sharper.

## Agents

| Agent | Model | Role | Key Skills |
|-------|-------|------|------------|
| `ceo` | opus-4.6 | Product strategy, 10-star experience | plan-ceo-review, office-hours |
| `frontend-engineer` | sonnet-4.6 | Worker UI, annotation workspace | frontend-design, design-review, qa |
| `backend-engineer` | sonnet-4.6 | API, task queue, payouts | implementing, investigate, health |
| `release-engineer` | sonnet-4.6 | Git, versioning, deploys | ship, land-and-deploy, github |
| `qa-engineer` | sonnet-4.6 | Worker flow testing, visual QA | qa, benchmark, design-review |
| `content-writer` | sonnet-4.6 | Copy, brand voice, docs | brand-voice-enforcement |

See `agents/` for full agent definitions.

## Starting an Agent

```bash
# Start a specific agent with a task
npx paperclipai run --agent frontend-engineer --task "Add earnings animation to worker dashboard"

# View all agents and their current tasks
npx paperclipai status

# Open mission control dashboard
npx paperclipai dashboard
```

## Human-in-the-Loop

By default, agents pause for human approval before:
- Creating a PR (release-engineer)
- Deploying to production (release-engineer)
- Running database migrations (backend-engineer)
- Publishing marketing copy changes (content-writer)

Configure in `.paperclip.yaml` under `agents.[name].approval_required`.

## Budget Controls

Each agent has a default budget of $5/session. Override in `.paperclip.yaml`:

```yaml
agents:
  backend-engineer:
    budget:
      per_session: 10
      daily: 50
```

## Context Each Agent Reads

Every agent reads these files at session start:
- `DESIGN.md` — design system (colors, fonts, spacing)
- `COMPANY.md` — product context and strategic thesis
- `agents/[name].md` — their specific identity and instructions
- `CLAUDE.md` — gstack routing rules

## gstack Skill Reference

All agents have access to the full gstack suite. Most-used skills:

```
/plan-ceo-review     — 10-star product check, scope challenge
/office-hours        — "is this worth building?" YC-style
/frontend-design     — distinctive UI with high design quality
/design-review       — visual audit against DESIGN.md
/implementing        — execute from plan with checkpoints
/investigate         — root cause debugging
/ship                — full git → PR → deploy workflow
/qa                  — browser-based test + fix loop
/health              — code quality dashboard
/brand-voice-enforcement — apply brand guidelines to copy
```

Full skill list: `~/.claude/skills/gstack/`
