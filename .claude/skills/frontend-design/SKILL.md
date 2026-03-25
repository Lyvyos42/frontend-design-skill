---
name: frontend-design
description: Create distinctive, production-grade frontend interfaces with high design quality, accessibility, and UX rigor. Combines bold creative direction with systematic design rules (accessibility, touch, performance, forms, navigation, charts). Use when building web components, pages, or applications.
license: Complete terms in LICENSE.txt
---

This skill guides creation of distinctive, production-grade frontend interfaces that avoid generic "AI slop" aesthetics while meeting professional UX, accessibility, and performance standards. Implement real working code with exceptional attention to aesthetic details, creative choices, AND engineering quality.

The user provides frontend requirements: a component, page, application, or interface to build. They may include context about the purpose, audience, or technical constraints.

---

## Phase 1 — Design Thinking

Before coding, understand the context and commit to a BOLD aesthetic direction:
- **Purpose**: What problem does this interface solve? Who uses it?
- **Tone**: Pick an extreme: brutally minimal, maximalist chaos, retro-futuristic, organic/natural, luxury/refined, playful/toy-like, editorial/magazine, brutalist/raw, art deco/geometric, soft/pastel, industrial/utilitarian, spatial computing, terminal/data-dense, etc. Use these for inspiration but design one that is true to the aesthetic direction.
- **Constraints**: Technical requirements (framework, performance, accessibility).
- **Differentiation**: What makes this UNFORGETTABLE? What's the one thing someone will remember?

**CRITICAL**: Choose a clear conceptual direction and execute it with precision. Bold maximalism and refined minimalism both work — the key is intentionality, not intensity.

Then implement working code (HTML/CSS/JS, React, Vue, Next.js, etc.) that is:
- Production-grade and functional
- Visually striking and memorable
- Cohesive with a clear aesthetic point-of-view
- Meticulously refined in every detail
- Accessible and performant

---

## Phase 2 — Frontend Aesthetics Guidelines

Focus on:
- **Typography**: Choose fonts that are beautiful, unique, and interesting. Avoid generic fonts like Arial and Inter; opt for distinctive choices that elevate the frontend. Pair a distinctive display font with a refined body font. For data-dense UIs (dashboards, terminals, trading), use a monospace with clear digit differentiation (JetBrains Mono, Berkeley Mono, IBM Plex Mono) — never a proportional font for numbers.
- **Color & Theme**: Commit to a cohesive aesthetic. Use CSS variables / semantic tokens for consistency. Dominant colors with sharp accents outperform timid, evenly-distributed palettes. Define light AND dark variants together. Desaturate colors in dark mode — dark backgrounds benefit from slightly desaturated tones.
- **Motion**: Use animations for effects and micro-interactions. Prioritize CSS-only solutions for HTML. Use Motion library for React when available. Focus on high-impact moments: one well-orchestrated page load with staggered reveals (animation-delay) creates more delight than scattered micro-interactions. Use scroll-triggering and hover states that surprise.
- **Spatial Composition**: Unexpected layouts. Asymmetry. Overlap. Diagonal flow. Grid-breaking elements. Generous negative space OR controlled density. For data-dense tools, controlled density is the correct choice — every pixel counts.
- **Backgrounds & Visual Details**: Create atmosphere and depth rather than defaulting to solid colors. Add contextual effects and textures: gradient meshes, noise textures, geometric patterns, layered transparencies, dramatic shadows, decorative borders, custom cursors, grain overlays. Elevation through lightness (not box-shadow) for dark mode UIs.

NEVER use generic AI-generated aesthetics: overused font families (Inter, Roboto, Arial, system fonts), cliched color schemes (purple gradients on white backgrounds), predictable layouts, cookie-cutter design lacking context-specific character.

Interpret creatively and make unexpected choices that feel genuinely designed for the context. No design should be the same. Vary between light and dark themes, different fonts, different aesthetics. NEVER converge on common choices (Space Grotesk, for example) across generations.

**IMPORTANT**: Match implementation complexity to the aesthetic vision. Maximalist designs need elaborate code. Minimalist or refined designs need restraint, precision, careful spacing, typography, and subtle details. Elegance comes from executing the vision well.

Remember: Claude is capable of extraordinary creative work. Don't hold back.

---

## Phase 3 — Design Rules (Priority Order)

Apply these rules to ALL implementations. Priority determines which rules win when they conflict.

### 1. Accessibility (CRITICAL)

**Color & Contrast:**
- Minimum 4.5:1 contrast ratio for normal text (large text 3:1) — WCAG AA
- Don't convey information by color alone — add icon or text
- Error and success state colors must meet 4.5:1 contrast
- Data lines/bars vs background >= 3:1; data text labels >= 4.5:1

**Focus & Navigation:**
- Visible focus rings on interactive elements (2-4px)
- Tab order matches visual order; full keyboard support
- After submit error, auto-focus the first invalid field

**Labels & Text:**
- Descriptive alt text for meaningful images
- `aria-label` for icon-only buttons
- Use `<label>` with `for` attribute on all form inputs
- Sequential h1-h6 heading hierarchy, no level skip
- Support system text scaling; avoid truncation as text grows

**Screen Readers & Assistive Tech:**
- Meaningful `accessibilityLabel` / `aria-label`; logical reading order
- Form errors use `aria-live` region or `role="alert"`
- Toasts use `aria-live="polite"`, must not steal focus
- Charts: provide text summary or `aria-label` describing key insight
- Respect `prefers-reduced-motion` — reduce/disable animations when requested
- Provide skip-to-main-content link for keyboard users

### 2. Touch & Interaction (CRITICAL)

- Minimum touch target: 44x44pt (Apple HIG) / 48x48dp (Material)
- Minimum 8px gap between touch targets
- Keep primary targets away from notch, gesture bar, screen edges
- Visual feedback within 100ms of tap (ripple, highlight, scale 0.95-1.05)
- Use `cursor: pointer` on all clickable elements (web)
- Use `touch-action: manipulation` to reduce 300ms tap delay (web)
- Disable button during async operations; show spinner
- Don't rely on hover alone — use click/tap for primary interactions
- Mobile input height >= 44px

### 3. Performance (HIGH)

- Use WebP/AVIF, responsive images (`srcset`/`sizes`), lazy load below-fold
- Declare `width`/`height` or `aspect-ratio` on images to prevent layout shift (CLS < 0.1)
- Use `font-display: swap` to avoid invisible text; preload only critical fonts
- Inline critical CSS or early-load above-the-fold styles
- Code split by route/feature (React Suspense / Next.js dynamic)
- Virtualize lists with 50+ items
- Use skeleton screens / shimmer instead of spinners for > 1s operations
- Debounce/throttle high-frequency events (scroll, resize, input)
- Animate only `transform` and `opacity` — never `width`, `height`, `top`, `left`

### 4. Style Selection (HIGH)

- Match style to product type and audience — document the choice
- Use one consistent style across all pages
- Shadows, blur, radius aligned with chosen style
- Use SVG icons only (Heroicons, Lucide, Phosphor) — never emoji as functional icons
- Maintain consistent icon stroke width and corner radius
- One icon set across the entire product
- Each screen should have only ONE primary CTA; secondary actions visually subordinate
- Design light/dark variants together to keep brand, contrast, and style consistent

### 5. Layout & Responsive (HIGH)

- `<meta name="viewport" content="width=device-width, initial-scale=1">` — never disable zoom
- Design mobile-first, scale up to tablet and desktop
- Minimum 16px body text on mobile (avoids iOS auto-zoom)
- Systematic breakpoints: 375 / 768 / 1024 / 1440
- No horizontal scroll on mobile
- Line length: 35-60 chars mobile, 60-75 chars desktop
- Use `min-h-dvh` over `100vh` on mobile
- 4pt/8dp incremental spacing system
- Consistent max-width on desktop (max-w-6xl / 7xl)
- Fixed navbar/bottom bar must reserve safe padding for content below
- Define layered z-index scale (0 / 10 / 20 / 40 / 100 / 1000)

### 6. Typography & Color (MEDIUM)

- Body line-height: 1.5-1.75
- Consistent type scale (e.g. 12 / 14 / 16 / 18 / 24 / 32)
- Use font-weight to reinforce hierarchy: Bold headings (600-700), Regular body (400), Medium labels (500)
- Define semantic color tokens (`--primary`, `--error`, `--surface`, `--on-surface`) — never raw hex in components
- Dark mode: desaturated/lighter tonal variants, not inverted; test contrast separately
- Use `font-variant-numeric: tabular-nums` for data columns, prices, timers — prevents layout shift
- Prefer wrapping over truncation; when truncating use ellipsis + tooltip

### 7. Animation (MEDIUM)

- Duration: 150-300ms for micro-interactions; complex transitions <= 400ms; never > 500ms
- `ease-out` for entering, `ease-in` for exiting; avoid linear for UI transitions
- Prefer spring/physics-based curves for natural feel
- Exit animations shorter than enter (~60-70% of enter duration)
- Every animation must express cause-effect, not just decoration
- State changes (hover/active/expanded/collapsed/modal) animate smoothly, not snap
- Page/screen transitions maintain spatial continuity (shared element, directional slide)
- Stagger list/grid entrance by 30-50ms per item
- Animate max 1-2 key elements per view — avoid excessive motion
- Animations must be interruptible — user tap cancels in-progress animation
- Never block user input during animation

### 8. Forms & Feedback (MEDIUM)

- Visible label per input — never placeholder-only
- Show error below the related field, not just at top
- Validate on blur, not on keystroke
- Error messages must state cause + how to fix (not just "Invalid input")
- Use semantic input types (`email`, `tel`, `number`) for correct mobile keyboard
- Use `autocomplete` / `textContentType` for system autofill
- Show/hide toggle for password fields
- Mark required fields (asterisk or similar)
- Disabled elements: reduced opacity (0.38-0.5) + `cursor: not-allowed` + semantic attribute
- Destructive actions use danger color (red) and are visually separated from primary actions
- Confirm before destructive actions (delete, remove, cancel subscription)
- Allow undo for destructive or bulk actions ("Undo delete" toast)
- Auto-dismiss toasts in 3-5 seconds
- Helpful empty states with action ("No data yet" + guidance)
- Multi-step flows show step indicator or progress bar; allow back navigation
- Long forms auto-save drafts to prevent data loss

### 9. Navigation Patterns (HIGH)

- Bottom nav: max 5 items, labels + icons, top-level screens only
- Back navigation must be predictable; preserve scroll/state
- All key screens reachable via deep link / URL
- Current location visually highlighted in navigation
- Separate primary nav (tabs/bottom bar) from secondary nav (drawer/settings)
- Support system gesture navigation (iOS swipe-back, Android predictive back)
- Navigation placement stays the same across all pages
- Modals offer clear close/dismiss affordance; swipe-down on mobile
- Search easily reachable; provide recent/suggested queries
- Web: breadcrumbs for 3+ level deep hierarchies
- Large screens (>= 1024px) prefer sidebar; small screens use bottom/top nav
- Don't mix Tab + Sidebar + Bottom Nav at the same hierarchy level
- Modals must NOT be used for primary navigation flows
- After page transition, move focus to main content for screen reader users

### 10. Charts & Data Visualization (HIGH for data-dense UIs)

- Match chart type to data type (trend → line, comparison → bar, proportion → pie/donut)
- Avoid pie/donut for > 5 categories — use bar chart
- Accessible color palettes; avoid red/green only pairs (colorblind)
- Supplement color with patterns/shapes for distinguishability without color
- Always show legend near chart, not detached below scroll fold
- Legends should be clickable to toggle series visibility
- Tooltips on hover (web) or tap (mobile) showing exact values
- Interactive chart elements must have >= 44pt tap area
- Provide table alternative for accessibility
- Use skeleton placeholder while chart loads
- Data load failure: show error + retry action, not empty chart
- Charts reflow or simplify on small screens
- Grid lines low-contrast (gray-200) — don't compete with data
- Time series: clearly label time granularity (day/week/month), allow switching
- For 1000+ data points, aggregate or sample with drill-down

---

## Phase 4 — Pre-Delivery Checklist

Before shipping ANY UI, validate:

### Visual Quality
- [ ] All text meets 4.5:1 contrast (WCAG AA)
- [ ] Icons are SVG (not emoji)
- [ ] Spacing follows 4pt/8pt increments
- [ ] Colors use semantic tokens, not raw hex
- [ ] Line height 1.5-1.75 for body text
- [ ] Elevation/shadow consistent with chosen style
- [ ] Dark mode tested separately (if applicable)

### Interaction
- [ ] All interactive elements >= 44x44px
- [ ] Touch targets spaced 8px+ apart
- [ ] Loading states show spinner or skeleton
- [ ] Errors appear near related field
- [ ] Buttons show hover, active, disabled states
- [ ] Forms have visible labels

### Responsive
- [ ] Mobile viewport meta set correctly
- [ ] No horizontal scroll on mobile
- [ ] Breakpoints tested (375 / 768 / 1024 / 1440)
- [ ] Fixed elements reserve padding for content
- [ ] Body text >= 16px on mobile

### Accessibility
- [ ] Images have descriptive alt text
- [ ] Icon-only buttons have aria-labels
- [ ] Keyboard navigation works (logical tab order)
- [ ] Focus rings visible (2-4px)
- [ ] Heading hierarchy h1-h6, no skips
- [ ] Form labels use `<label for="id">`
- [ ] Color never the only way to convey meaning
- [ ] Animations respect `prefers-reduced-motion`

### Performance
- [ ] Images optimized (WebP/AVIF, lazy loaded)
- [ ] No CLS > 0.1 (dimensions declared on media)
- [ ] Code split by route (no monolithic bundle)
- [ ] Fonts use `font-display: swap`
- [ ] Only `transform`/`opacity` animated

---

## Domain-Specific: Financial / Trading / Data-Dense UIs

When building trading terminals, dashboards, or financial data interfaces:

- **Monospace for ALL numbers**: Use JetBrains Mono, Berkeley Mono, or IBM Plex Mono with `tabular-nums`. Never a proportional font for prices, percentages, or timestamps.
- **Information density is a feature**: Terminal UIs should be DENSE. Don't add whitespace where a trader needs data. Every pixel earns its place.
- **Color semantics are sacred**: Green = buy/bull/positive. Red = sell/bear/negative. Amber = warning/neutral. Blue = info/active. Never swap these.
- **Elevation through lightness**: In dark-mode terminals, elevation = lighter surface, NOT box-shadow. Define a surface scale: `--surface-0` (darkest/canvas) through `--surface-4` (lightest/tooltip).
- **Real-time indicators**: Pulsing dot for live connections. Stale data (> 15s) must show visual warning. Loading shimmer for pending data, never empty space.
- **Panel-based layout**: Fixed-height panels with top accent lines. Tight grid — this is a terminal, not a marketing page. 2px border-radius max.
- **Number clarity**: Slashed zeros, clear digit differentiation (0 vs 8 vs O). Test at 9-11px sizes.
- **State communication through motion**: Active/processing = subtle pulse or rotation. Idle = static. Error = brief shake. Don't animate decoratively.
