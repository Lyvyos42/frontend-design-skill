# Frontend Design Skill for Claude Code

A Claude Code skill that combines **bold creative direction** with **systematic UX/accessibility rules** to produce distinctive, production-grade frontend interfaces.

Built by merging the creative philosophy of avoiding generic "AI slop" aesthetics with 99+ professional UX rules covering accessibility, touch interaction, performance, forms, navigation, and data visualization.

## Why This Exists

Most AI-generated UIs look the same: Inter font, purple gradients, rounded cards, safe layouts. This skill fixes that by enforcing creative intentionality while also ensuring every design meets professional standards.

**The problem with "creative-only" skills:** Bold designs that fail WCAG contrast, break on mobile, or ignore keyboard navigation.

**The problem with "rules-only" skills:** Systematic designs that are accessible but generic and forgettable.

**This skill:** Both. Creative boldness + engineering rigor.

## What It Covers

### Creative Direction (Phase 1-2)
- Commit to a bold aesthetic tone before coding
- Distinctive typography (never Inter, Roboto, Arial)
- Cohesive color with dominant + accent strategy
- Motion with purpose (staggered reveals, scroll-triggered, hover states)
- Spatial composition (asymmetry, overlap, grid-breaking)
- Atmosphere (grain, noise, gradients, textures)

### Design Rules — 10 Categories (Phase 3)

| Priority | Category | Key Rules |
|----------|----------|-----------|
| CRITICAL | **Accessibility** | 4.5:1 contrast, focus rings, aria-labels, screen readers, reduced-motion |
| CRITICAL | **Touch & Interaction** | 44px targets, 8px spacing, 100ms feedback, no hover-only |
| HIGH | **Performance** | WebP/AVIF, CLS < 0.1, code splitting, skeleton screens, transform-only animation |
| HIGH | **Style Selection** | SVG icons only, one CTA per screen, consistent elevation, light/dark together |
| HIGH | **Layout & Responsive** | Mobile-first, 16px min body, systematic breakpoints, no horizontal scroll |
| MEDIUM | **Typography & Color** | Semantic tokens, tabular-nums for data, type scale, weight hierarchy |
| MEDIUM | **Animation** | 150-300ms duration, ease-out enter / ease-in exit, interruptible, cause-effect only |
| MEDIUM | **Forms & Feedback** | Visible labels, error near field, validate on blur, progressive disclosure, undo |
| HIGH | **Navigation** | Bottom nav max 5, predictable back, deep linking, gesture support |
| HIGH | **Charts & Data** | Accessible colors, legends, tooltips, table alternatives, responsive reflow |

### Pre-Delivery Checklist (Phase 4)
28-item validation across visual quality, interaction, responsive, accessibility, and performance.

### Financial / Trading UI Rules (Bonus)
Specialized rules for terminals, dashboards, and data-dense interfaces: monospace numbers, sacred color semantics, elevation through lightness, panel-based layouts, real-time indicators.

## Installation

### Option 1: Clone to your global skills
```bash
git clone https://github.com/Lyvyos42/frontend-design-skill.git
cp -r frontend-design-skill/.claude/skills/frontend-design ~/.claude/skills/
```

### Option 2: Add to a specific project
```bash
git clone https://github.com/Lyvyos42/frontend-design-skill.git
cp -r frontend-design-skill/.claude/skills/frontend-design /your-project/.claude/skills/
```

### Option 3: Manual
Copy the file `.claude/skills/frontend-design/SKILL.md` into your `.claude/skills/frontend-design/` directory (global or per-project).

## Usage

In Claude Code, the skill activates automatically when you ask to build frontend components, pages, or applications. You can also invoke it explicitly:

```
/frontend-design
```

Example prompts that trigger the skill:
- "Build a pricing page for a SaaS product"
- "Create a dashboard with real-time charts"
- "Design a login page with a distinctive aesthetic"
- "Build a trading terminal UI"

## Credits

This skill merges ideas from:
- **[ui-ux-pro-max-skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill)** — 99 UX rules, 161 color palettes, accessibility standards, pre-delivery checklists
- **Claude Code's default frontend-design skill** — creative boldness, anti-AI-slop philosophy
- **Trading terminal design patterns** — Bloomberg-style density, financial color semantics, monospace number rules

## License

MIT
