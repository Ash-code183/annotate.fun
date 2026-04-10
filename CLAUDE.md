# annotate.fun — Claude Code Instructions

## Design System
Always read `DESIGN.md` before making any visual or UI decisions.
All font choices, colors, spacing, and aesthetic direction are defined there.
Do not deviate without explicit user approval.
In QA mode, flag any code that doesn't match DESIGN.md.

Key tokens (memorize these):
- Background: `#FAFAF7` (warm off-white)
- Primary: `#F59E0B` (amber)
- Earnings/Success: `#10B981` (emerald)
- Text: `#1C1917` (warm charcoal)
- Display font: Instrument Serif
- Body font: Geist
- Numbers/Earnings: JetBrains Mono

## Product Context
This is a worker-first data annotation marketplace. Workers annotate AI training data and earn income. The design thesis: every competitor designs for the enterprise buyer — we design for the worker.

**Pages:**
- `index.html` — marketing / landing
- `dashboard.html` — worker dashboard (earnings, available tasks)
- `workspace.html` — annotation workspace (the actual work)
- `app.html` — company/buyer dashboard

## Agent Structure (Paperclip)
This project runs on Paperclip + gstack. See `AGENTS.md` for the full agent org chart.
Config: `.paperclip.yaml`
Company: `COMPANY.md`
Agents: `agents/`

## Skill Routing

When the user's request matches an available gstack skill, ALWAYS invoke it using the Skill tool as your FIRST action.

Key routing rules:
- Product ideas, "is this worth building", scope — invoke `office-hours`
- Bugs, errors, "why is this broken" — invoke `investigate`
- Ship, deploy, push, create PR — invoke `ship`
- QA, test the site, find bugs — invoke `qa`
- Code review, check my diff — invoke `review`
- Update docs after shipping — invoke `document-release`
- Design system, brand — invoke `design-consultation`
- Visual audit, design polish — invoke `design-review`
- Architecture review — invoke `plan-eng-review`
- Strategy, scope, "think bigger" — invoke `plan-ceo-review`
- Save progress, resume — invoke `checkpoint`
- Code quality — invoke `health`
- Worker copy, brand voice — invoke `brand-voice-enforcement`
- New UI pages or components — invoke `frontend-design`

## Critical Rules for This Project

1. **Worker first**: Every feature is evaluated by impact on worker earnings and experience
2. **Design system sacred**: No cold blues, no generic SaaS patterns, no small earnings numbers
3. **Earnings = hero**: On the worker dashboard, earnings must be the biggest, most visible element
4. **Mobile matters**: Many workers are on mobile. Test at 375px viewport.
5. **Never break the critical path**: worker sign up → find task → annotate → submit → earnings update
