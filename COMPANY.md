# annotate.fun — AI Company Structure

> Powered by gstack workflow skills on top of Paperclip agent orchestration.

## What We're Building

**annotate.fun** is a gig economy platform where workers annotate AI training data and earn a livelihood. Two-sided marketplace: workers get flexible income; AI/ML companies get high-quality labeled datasets.

**Strategic thesis:** Every competitor (Scale AI, Labelbox, Appen, SuperAnnotate) designs for the B2B buyer and makes the worker invisible. annotate.fun's supply-side moat IS the workers — we win by being the platform annotators prefer.

## Agent Org Chart

```
CEO (claude-opus-4-6)
└── Engineering Team
    ├── Frontend Engineer  — worker UI, annotation workspace, dashboard
    ├── Backend Engineer   — API, annotation queue, data pipeline
    ├── Release Engineer   — git, versioning, deploys, PRs
    ├── QA Engineer        — worker experience testing, accuracy flows
    └── Content Writer     — worker onboarding, marketing copy, email
```

## What Paperclip Adds (on top of gstack)

gstack gives each individual Claude Code session 23 opinionated skills (CEO review, design review, ship, QA, investigate, etc.). Paperclip adds the **coordination layer**:

- **Parallel execution**: Frontend + Backend + Content all run simultaneously with separate contexts
- **Mission control dashboard**: See all 5 agents, their active tasks, recent activity
- **Human-in-the-loop inbox**: Approvals, reviews, decisions surface here before agents proceed
- **Budget controls**: Per-agent spend limits prevent runaway costs
- **Audit trail**: Every decision and action is logged

## Skills Stack

Each agent inherits the full gstack skill suite (`~/.claude/skills/gstack/`) plus annotate.fun-specific context:

| Agent | Primary Skills | Context |
|-------|---------------|---------|
| CEO | plan-ceo-review, office-hours, brainstorming | Product strategy, 10-star worker experience |
| Frontend Engineer | frontend-design, design-review, qa | DESIGN.md (amber palette, Instrument Serif, worker-first) |
| Backend Engineer | implementing, investigate, health | Annotation queue, task assignment, payout logic |
| Release Engineer | ship, land-and-deploy, github | GitHub: Ash-code183/annotate.fun |
| QA Engineer | qa, benchmark, design-review | Worker flows, annotation accuracy, earnings display |
| Content Writer | brand-voice-enforcement, writing-documentation | Warm, labor-movement energy, earnings-forward voice |

## Design System Reference

All agents read `DESIGN.md` before making any visual or UI decisions. Key tokens:
- **Primary**: Amber `#F59E0B` — earthy, optimistic, "earning" energy
- **Success/Earnings**: Emerald `#10B981`
- **Display font**: Instrument Serif (only serif in the category — signals human work)
- **Body**: Geist
- **Numbers**: JetBrains Mono (trustworthy precision for earnings)
- **Background**: `#FAFAF7` (warm off-white — not clinical cold white)

## Pipeline Flow

```
Idea / Task
  → CEO reviews scope + 10-star check
  → Frontend + Backend work in parallel
  → QA tests worker and company flows
  → Release Engineer ships + deploys
  → Content Writer updates copy post-ship
```

## Running the Company

```bash
# Install Paperclip
npm install -g paperclipai

# Import this company (from companies registry)
npx companies.sh add Ash-code183/annotate.fun

# Or run locally
npx paperclipai onboard --yes
```

## Import gstack Company Template

Paperclip's company registry includes gstack as an importable template. This project
extends that template with annotate.fun-specific agents and context:

```bash
npx companies.sh add paperclipai/companies/gstack  # base gstack engineering team
# then override with annotate.fun agents above
```
