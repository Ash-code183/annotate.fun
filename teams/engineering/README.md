# Engineering Team — annotate.fun

## Team Structure

```
CEO
└── Frontend Engineer   (worker UI + design system)
└── Backend Engineer    (API + annotation pipeline)
└── Release Engineer    (git + deploys + PRs)
└── QA Engineer         (worker flow testing + visual QA)
└── Content Writer      (copy + brand voice)
```

## How We Work

**Parallel execution (Paperclip coordinates):**
- Frontend + Backend can work simultaneously on different features
- QA runs after both finish, before Release ships
- Content Writer updates copy post-ship or in parallel with design work

**gstack skills each agent uses:**

Every agent in this team has access to the full gstack skill suite at `~/.claude/skills/gstack/`. The most-used skills per agent:

| Agent | Most Used | When |
|-------|-----------|------|
| CEO | /plan-ceo-review, /office-hours | New features, scope decisions |
| Frontend | /frontend-design, /design-review, /qa | UI build, visual audit |
| Backend | /implementing, /investigate, /health | Feature build, bug fix |
| Release | /ship, /land-and-deploy | Every deploy |
| QA | /qa, /benchmark | Post-feature, pre-ship |
| Content | /brand-voice-enforcement | All copy changes |

## Heartbeat Tasks

Paperclip agents run on heartbeat cycles. Default tasks:

- **CEO**: Review open issues weekly, flag scope creep
- **QA**: Run worker critical path test on every deploy
- **Content**: Audit microcopy for brand voice drift monthly
- **Release**: Keep CHANGELOG current, open issues for stale PRs

## Decisions Log

| Date | Decision | Agent | Rationale |
|------|----------|-------|-----------|
| 2026-04-10 | Worker-first design thesis | CEO | Supply-side moat is annotators |
| 2026-04-10 | Amber + Instrument Serif palette | Frontend | Only serif in category — signals human work |
| 2026-04-10 | Paperclip + gstack stack | Release | gstack for individual skill depth, Paperclip for multi-agent coordination |
