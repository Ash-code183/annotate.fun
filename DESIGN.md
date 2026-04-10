# Design System — annotate.fun

## Product Context
- **What this is:** Gig economy platform where workers annotate AI training data and earn a livelihood
- **Who it's for:** Two audiences — (1) Workers seeking flexible income from annotation tasks; (2) AI/ML companies needing high-quality labeled datasets
- **Space/industry:** Data annotation, gig economy, AI infrastructure
- **Project type:** Two-sided marketplace web app (marketing site + worker dashboard + annotation workspace + company dashboard)

## Strategic Design Thesis
**EUREKA:** Every competitor (Scale AI, Labelbox, Appen, SuperAnnotate) designs for the B2B buyer and makes the worker invisible. annotate.fun's supply-side moat IS the workers — you win by being the platform annotators prefer. The entire design is worker-first.

## Aesthetic Direction
- **Direction:** Warm Bold Utilitarian
- **Decoration level:** Intentional (texture and warmth serve the human-work theme)
- **Mood:** Labor-movement poster energy meets a slick modern product. Functional density in the annotation workspace; editorial boldness in marketing. Warm, confident, earnings-forward.
- **Competitive gap exploited:** The entire category uses enterprise-cold blues, dark tech palettes, or generic SaaS blue. annotate.fun uses amber + warm ink — distinctive at a glance, signals accessibility and optimism.

## Typography
- **Display/Hero:** Instrument Serif — warm, humanist, contemporary. Zero competitors use any serif. Signals that human work is valued here, not just algorithmic processing.
- **Body/UI:** Geist — clean, functional, excellent at data density. Designed for interfaces.
- **Data/Earnings:** JetBrains Mono — trustworthy precision for earnings numbers, task counts, accuracy scores.
- **Loading:** Google Fonts CDN
  ```
  https://fonts.googleapis.com/css2?family=Instrument+Serif:ital@0;1&family=Geist:wght@300;400;500;600;700&display=swap
  JetBrains Mono via: https://fonts.googleapis.com/css2?family=JetBrains+Mono:wght@400;500;600;700&display=swap
  ```
- **Scale:**
  - Display XL: Instrument Serif 72-96px / italic variant for hero emphasis
  - Display: Instrument Serif 48-64px
  - H1: Instrument Serif 36-40px
  - H2: Geist 700 24-28px
  - H3: Geist 600 18-20px
  - Body: Geist 400/500 16-18px
  - Small: Geist 400 14px
  - Label: Geist 500 12px uppercase letter-spacing: 0.08em
  - Numbers/Earnings: JetBrains Mono 600-700

## Color
- **Approach:** Balanced — amber primary, emerald semantic for earnings, warm neutrals
- **Warm off-white (bg):** `#FAFAF7` — not clinical cold white, feels like warm paper
- **Surface (cards):** `#FFFFFF`
- **Dark (text / dark sections):** `#1C1917` — warm charcoal, not cold black
- **Primary (amber):** `#F59E0B` — earthy, optimistic, "earning" energy. Unique in category.
- **Primary deep:** `#92400E` — amber for text on light backgrounds
- **Primary light:** `#FEF3C7` — amber tint for hover states, badges
- **Emerald (earnings/success):** `#10B981` — money, completion, positive
- **Emerald deep:** `#065F46` — text on light for earnings
- **Warm gray muted:** `#78716C`
- **Border:** `#E7E5E4`
- **Dark mode:** Swap bg to `#0C0A09`, surface to `#1C1917`, reduce amber saturation 15%

## Spacing
- **Base unit:** 8px
- **Density:** Comfortable on marketing, compact in annotation workspace
- **Scale:** 4, 8, 12, 16, 24, 32, 48, 64, 96, 128

## Layout
- **Approach:** Hybrid
  - Marketing/Landing: editorial — asymmetric hero, grid-breaking headlines, big type as visual element
  - App/Dashboard: grid-disciplined — 12-column, predictable sidebar + main layout
  - Annotation workspace: ultra-dense, function-first, every px earns its place
- **Grid:** 12 columns, 24px gutters
- **Max content width:** 1280px marketing / 1440px app
- **Border radius:** sm:4px, md:8px, lg:12px, xl:16px, full:9999px

## Motion
- **Approach:** Intentional
- **Earnings counter:** Animated number roll on dashboard load (JetBrains Mono, amber → emerald)
- **Task completion:** Subtle burst animation + checkmark on annotation submit
- **Page transitions:** 200ms ease-out fades
- **Easing:** enter(ease-out 200ms) exit(ease-in 150ms) move(ease-in-out 250ms)
- **Micro-interactions:** Button press scale(0.98), card hover translateY(-2px) + shadow

## Decisions Log
| Date | Decision | Rationale |
|------|----------|-----------|
| 2026-04-09 | Instrument Serif for display | Only serif in category — signals human work |
| 2026-04-09 | Amber primary (#F59E0B) | Category monoculture is blue — amber is unique and warm |
| 2026-04-09 | Worker-first design | Supply moat is annotators — design for them |
| 2026-04-09 | Warm off-white bg (#FAFAF7) | Warmer than pure white, more human than clinical SaaS |
| 2026-04-09 | JetBrains Mono for earnings | Precision + trust for financial numbers |
