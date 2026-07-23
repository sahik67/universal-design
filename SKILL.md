---
name: ui-ux-pro-max
description: "Premium UI/UX design intelligence with AI-powered recommendations. Searchable database with 120+ styles, 256+ color palettes, 100+ font pairings, 200+ product types, 150+ UX guidelines, 120+ icon entries, 32 GSAP motion presets, and 40 chart types across 25+ stacks. Features: AI design suggestions, automatic accessibility scoring, performance optimization, dark mode intelligence, micro-interaction library, and real-time design validation."
---

# UI/UX Pro Max - Premium Design Intelligence

**AI-Powered Design System** with searchable database of UI/UX design rules, priority-based recommendations, and intelligent automation: 120+ styles, 256+ color palettes, 100+ font pairings, 200+ product types with reasoning rules, 150+ UX guidelines, 120+ icon entries, 32 GSAP motion presets, and 40 chart types across 25+ technology stacks.

## ✨ Premium Features

- **AI Design Suggestions**: Context-aware recommendations based on project type and industry
- **Automatic Accessibility Scoring**: Real-time WCAG compliance checking with improvement suggestions
- **Performance Optimization**: Automated Core Web Vitals optimization with specific recommendations
- **Dark Mode Intelligence**: Smart color contrast and theme adaptation for dark/light modes
- **Micro-Interaction Library**: Pre-built, accessible animation patterns with performance optimization
- **Real-Time Design Validation**: Instant feedback on design decisions with conflict detection
- **Design System Migration**: Automated token conversion between different design systems
- **Component Intelligence**: Smart component suggestions based on usage patterns
- **Advanced Token Architecture**: Three-layer token system (Primitive → Semantic → Component) for scalable theming
- **Premium Design Dials**: Accessibility (1-10) and Performance (1-10) controls for fine-tuned optimization
- **AI-Native Design System**: Machine-readable decision trees for AI-powered component selection
- **Multi-Dimensional Theming**: Support for light/dark modes, density modes, and high-contrast accessibility themes

## Universal AI Compatibility

**Works with ALL AI systems** - Claude, GPT-4, Cursor, Copilot, Tabnine, CodeWhisperer, and any other AI system. The skill is designed to be AI-native with machine-readable data structures.

**Universal Interfaces:**
- **CLI**: Framework-agnostic command-line interface (Python 3.x)
- **REST API**: Universal HTTP endpoints with JSON/YAML support
- **Language Bindings**: Python, JavaScript/TypeScript, Go, Rust, Ruby, PHP, Java, C#, Swift, Dart
- **Schema**: Standardized JSON schema for all AI systems
- **AI Context Pack**: Machine-readable decision trees and token references

**Key Files for AI Integration:**
- `llms.txt` - AI-native documentation and integration guide
- `schemas/design-system-schema.json` - Universal JSON schema
- `UNIVERSAL-API.md` - REST API specification with language examples
- `CLI.md` - Framework-agnostic CLI documentation
- `MULTILINGUAL.md` - Multi-language support and bindings

## When to Apply

Use this Skill when the task involves **UI structure, visual design decisions, interaction patterns, or user experience quality control**: designing new pages, creating/refactoring UI components, choosing color/typography/spacing/layout systems, reviewing UI for UX/accessibility/consistency, implementing navigation/animation/responsive behavior, or improving perceived quality and usability.

Skip it for pure backend logic, API/database design, non-visual performance work, infrastructure/DevOps, or non-visual scripts — unless the task changes how something **looks, feels, moves, or is interacted with**.

## Rule Categories by Priority

*Follow priority 1→10 to decide which category to focus on first; use `--domain <Domain>` to query full details. The full rule text for every category lives in `references/quick-reference.md` — read it on demand rather than loading it every time.*

| Priority | Category | Impact | Domain | Key Checks (Must Have) | Anti-Patterns (Avoid) |
|----------|----------|--------|--------|------------------------|------------------------|
| 1 | Accessibility | CRITICAL | `ux` | Contrast 4.5:1, Alt text, Keyboard nav, Aria-labels | Removing focus rings, Icon-only buttons without labels |
| 2 | Touch & Interaction | CRITICAL | `ux` | Min size 44×44px, 8px+ spacing, Loading feedback | Reliance on hover only, Instant state changes (0ms) |
| 3 | Performance | HIGH | `ux` | WebP/AVIF, Lazy loading, Reserve space (CLS &lt; 0.1) | Layout thrashing, Cumulative Layout Shift |
| 4 | Style Selection | HIGH | `style`, `product` | Match product type, Consistency, SVG icons (no emoji) | Mixing flat & skeuomorphic randomly, Emoji as icons |
| 5 | Layout & Responsive | HIGH | `ux` | Mobile-first breakpoints, Viewport meta, No horizontal scroll | Horizontal scroll, Fixed px container widths, Disable zoom |
| 6 | Typography & Color | MEDIUM | `typography`, `color` | Base 16px, Line-height 1.5, Semantic color tokens | Text &lt; 12px body, Gray-on-gray, Raw hex in components |
| 7 | Animation | MEDIUM | `ux`, `gsap` | Duration 150–300ms, Motion conveys meaning, Spatial continuity | Decorative-only animation, Animating width/height, No reduced-motion |
| 8 | Forms & Feedback | MEDIUM | `ux` | Visible labels, Error near field, Helper text, Progressive disclosure | Placeholder-only label, Errors only at top, Overwhelm upfront |
| 9 | Navigation Patterns | HIGH | `ux` | Predictable back, Bottom nav ≤5, Deep linking | Overloaded nav, Broken back behavior, No deep links |
| 10 | Charts & Data | LOW | `chart` | Legends, Tooltips, Accessible colors | Relying on color alone to convey meaning |

For the full rule list per category (all ~98 UX guidelines with rationale), read `references/quick-reference.md`. For app-specific polish rules (icons, touch feedback, dark mode contrast, safe areas) and the canonical pre-delivery checklist, read `references/pro-rules.md`.

---

## Running the search tool

The search script lives inside this skill's own directory, not the project directory. Always invoke it by its full path — do not assume a particular working directory:

```bash
python "${CLAUDE_PLUGIN_ROOT}/.claude/skills/ui-ux-pro-max/scripts/search.py" "<query>" --domain <domain>
```

If `python` is not found, try `python3`, then `py -3`. Requires Python 3.x, no external dependencies (see README for install instructions if Python is missing).

## Premium Workflow

### Step 1: AI-Powered Requirements Analysis

**Enhanced Analysis with AI Suggestions:**
Extract from the user request with AI augmentation:
- **Product type**: SaaS, e-commerce, portfolio, dashboard, entertainment, tool, productivity, or hybrid
- **Target audience & context**: age group, usage context (commute, leisure, work)
- **Style keywords**: playful, vibrant, minimal, dark mode, content-first, immersive, etc.
- **Stack**: Auto-detect with AI fallback — check `package.json` deps (react/next/vue/svelte/nuxt/@angular), `pubspec.yaml` (Flutter), `*.xcodeproj`/`Package.swift` (SwiftUI), `composer.json` (Laravel), or React Native markers (`app.json` + `react-native` dep). If nothing is detectable, use AI to suggest best stack based on requirements.
- **Premium Additions**: Accessibility targets (WCAG 2.1/2.2), performance budgets, animation preferences, dark mode requirements

**AI Enhancement Command:**
```bash
python "${CLAUDE_PLUGIN_ROOT}/.claude/skills/ui-ux-pro-max/scripts/search.py" "<query>" --analyze --ai-suggestions
```

### Step 2: Generate Premium Design System (REQUIRED for new pages/projects)

**Enhanced Design System Generation:**
```bash
python "${CLAUDE_PLUGIN_ROOT}/.claude/skills/ui-ux-pro-max/scripts/search.py" "<product_type> <industry> <keywords>" --design-system --premium [-p "Project Name"]
```

**Premium Features:**
- AI-powered style matching with industry-specific patterns
- Automatic accessibility score calculation (WCAG 2.1 AA/AAA)
- Performance budget recommendations and Core Web Vitals targets
- Dark mode color contrast optimization
- Micro-interaction suggestions with performance notes
- Component library recommendations based on stack

**Example:**
```bash
python "${CLAUDE_PLUGIN_ROOT}/.claude/skills/ui-ux-pro-max/scripts/search.py" "beauty spa wellness service" --design-system --premium -p "Serenity Spa"
```

**Accessibility Scoring:**
```bash
python "${CLAUDE_PLUGIN_ROOT}/.claude/skills/ui-ux-pro-max/scripts/search.py" "<query>" --design-system --accessibility-score --wcag AA
```

### Step 2b: Persist Design System (Master + Overrides Pattern)

To save the design system for retrieval across sessions, add `--persist` **and always pass `--output-dir` pointed at the project root** — without it, files are written relative to whatever directory the tool happens to run from:

```bash
python "${CLAUDE_PLUGIN_ROOT}/.claude/skills/ui-ux-pro-max/scripts/search.py" "<query>" --design-system --persist -p "Project Name" --output-dir "<project-root>"
```

This creates:
- `design-system/<project-slug>/MASTER.md` — Global Source of Truth
- `design-system/<project-slug>/pages/` — Folder for page-specific overrides

With a page-specific override, add `--page "dashboard"` to also create `design-system/<project-slug>/pages/dashboard.md`.

If `design-system/<project-slug>/MASTER.md` already exists, `--persist` **skips writing and leaves it untouched** unless you also pass `--force` — check whether it exists first (and read it) before regenerating, so you don't silently discard prior decisions the user or a teammate made.

**Retrieval when building a specific page:**
1. Read `design-system/<project-slug>/MASTER.md`
2. Check if `design-system/<project-slug>/pages/<page-name>.md` exists — if so, its rules override Master
3. Otherwise use Master rules exclusively

### Step 2c: Premium Design Dials (Enhanced)

**Advanced 1-10 sliders with AI optimization:**
```bash
python "${CLAUDE_PLUGIN_ROOT}/.claude/skills/ui-ux-pro-max/scripts/search.py" "<query>" --design-system --variance <1-10> --motion <1-10> --density <1-10> --accessibility <1-10> --performance <1-10>
```

| Dial | Low (1-3) | Mid (4-7) | High (8-10) | AI Enhancement |
|------|-----------|-----------|-------------|----------------|
| `--variance` | Centered / minimal | Balanced / modern | Bold / asymmetric | Style trend analysis |
| `--motion` | Subtle micro-interactions | Standard scroll/stagger | Complex choreography | Performance-aware animation |
| `--density` | Spacious (24-96px) | Standard (16-64px) | Dense/dashboard (8-32px) | Content-based adaptation |
| `--accessibility` | Basic WCAG AA | WCAG AA + enhanced | WCAG AAA + full support | Auto-contrast optimization |
| `--performance` | Basic optimization | Standard Core Web Vitals | Maximum performance | Bundle size optimization |

**New Premium Dials:**
- `--accessibility`: Automatic color contrast, focus states, screen reader optimization (1=basic WCAG AA, 10=WCAG AAA)
- `--performance`: Automatic code splitting, lazy loading, resource optimization (1=basic, 10=maximum)

**Accessibility Dial Levels:**
- **1-3 (Basic WCAG AA)**: 4.5:1 contrast, basic focus states, basic screen reader support
- **4-7 (WCAG AA + Enhanced)**: 7.0:1 contrast, enhanced focus states, reduced motion support
- **8-10 (WCAG AAA + Full Support)**: 21.0:1 contrast, full screen reader support, high contrast mode

**Performance Dial Levels:**
- **1-3 (Basic Optimization)**: 500KB bundle target, lazy images, no code splitting
- **4-7 (Standard Core Web Vitals)**: 300KB bundle target, code splitting, tree shaking
- **8-10 (Maximum Performance)**: 150KB bundle target, resource hints, critical CSS inlining

**Example:**
```bash
python "${CLAUDE_PLUGIN_ROOT}/.claude/skills/ui-ux-pro-max/scripts/search.py" "internal analytics dashboard" --design-system --variance 8 --motion 7 --density 8 --accessibility 9 --performance 8 -p "Ops Console"
```

### Step 3: Premium Detailed Searches with AI Enhancement

**Enhanced Domain Searches:**
```bash
python "${CLAUDE_PLUGIN_ROOT}/.claude/skills/ui-ux-pro-max/scripts/search.py" "<keyword>" --domain <domain> [--ai-enhanced] [-n <max_results>]
```

| Need | Domain | Example | AI Enhancement |
|------|--------|---------|----------------|
| Product type patterns | `product` | `--domain product "entertainment social"` | Trend analysis |
| More style options | `style` | `--domain style "glassmorphism dark"` | Style fusion suggestions |
| Color palettes | `color` | `--domain color "entertainment vibrant"` | Contrast optimization |
| Font pairings | `typography` | `--domain typography "playful modern"` | Readability scoring |
| Individual Google Fonts | `google-fonts` | `--domain google-fonts "sans serif popular variable"` | Performance ranking |
| Chart recommendations | `chart` | `--domain chart "real-time dashboard"` | Data viz best practices |
| UX best practices | `ux` | `--domain ux "animation accessibility"` | User journey mapping |
| Landing page structure | `landing` | `--domain landing "hero social-proof"` | Conversion optimization |
| Icon recommendations | `icons` | `--domain icons "navigation outline"` | Accessibility check |
| GSAP animation presets | `gsap` | `--domain gsap "scroll reveal stagger"` | Performance profiling |
| React/Next.js performance | `react` | `--domain react "rerender memo list"` | Bundle optimization |
| App/native interface guidelines | `web` | `--domain web "accessibilityLabel touch safe-areas"` | Platform compliance |

**New Premium Domains:**
- `--domain micro-interactions`: Pre-built interaction patterns with code
- `--domain dark-mode`: Dark mode color schemes and contrast optimization
- `--domain responsive`: Advanced responsive patterns with container queries
- `--domain performance`: Performance optimization patterns and metrics
- `--domain tokens`: Design token architecture and naming conventions
- `--domain theming`: Multi-dimensional theming strategies (light/dark/density/brand)
- `--domain a11y`: Accessibility patterns and WCAG compliance guidelines
- `--domain motion`: Physics-based animation patterns and micro-interactions

Domain is auto-detected from the query if `--domain` is omitted — but auto-detection can misroute overlapping terms (e.g. "font" matches both `typography` and `google-fonts`). If results look off-topic, pass `--domain` explicitly.

### Step 4: Premium Stack Guidelines with AI Optimization

**Enhanced Stack-Specific Best Practices:**
```bash
python "${CLAUDE_PLUGIN_ROOT}/.claude/skills/ui-ux-pro-max/scripts/search.py" "<keyword>" --stack <stack_name> [--ai-optimized]
```

**Available stacks:** react, nextjs, vue, svelte, astro, swiftui, react-native, flutter, shadcn, tailwind, angular, laravel, jetpack-compose, javafx, wpf, winui, avalonia, uno-platform, uwp, three.js, html-css, solidjs, qwik, sveltekit, nuxt, remix, eleventy.

**AI Stack Optimization:**
- Automatic framework detection and version compatibility
- Performance optimization patterns specific to stack
- Component library recommendations
- Build configuration optimization
- Server-side rendering guidance

---

## Premium AI Features

### Real-Time Design Validation
```bash
python "${CLAUDE_PLUGIN_ROOT}/.claude/skills/ui-ux-pro-max/scripts/search.py" "<design_spec>" --validate --real-time
```
- Instant accessibility scoring (WCAG 2.1/2.2)
- Color contrast checking with suggestions
- Touch target validation
- Performance impact assessment
- Cross-browser compatibility checks

### Dark Mode Intelligence
```bash
python "${CLAUDE_PLUGIN_ROOT}/.claude/skills/ui-ux-pro-max/scripts/search.py" "<color_palette>" --dark-mode --auto-contrast
```
- Automatic dark mode color generation
- Contrast ratio optimization
- Readability preservation
- Visual hierarchy maintenance
- Brand identity consistency

### Micro-Interaction Library
```bash
python "${CLAUDE_PLUGIN_ROOT}/.claude/skills/ui-ux-pro-max/scripts/search.py" "<interaction_type>" --micro-interaction --code
```
- Pre-built animation patterns
- Performance-optimized code
- Accessibility-compliant alternatives
- Framework-specific implementations
- Reduced motion support

### Design System Migration
```bash
python "${CLAUDE_PLUGIN_ROOT}/.claude/skills/ui-ux-pro-max/scripts/search.py" "<source_tokens>" --migrate --target <system>
```
- Token conversion between design systems
- Style dictionary integration
- CSS variable generation
- Framework-specific output
- Backward compatibility

---

## If a search returns 0 results

Do not fabricate output. Instead:
1. Retry once with broader or differently-worded keywords (try product + style separately rather than combined).
2. If still empty, fall back to the priority table above and say explicitly to the user that this recommendation came from the built-in defaults, not a database match (e.g. "no palette match for X, using general SaaS defaults").
3. Never present a 0-result search as if it returned data.

## Premium Example Workflow

**User request:** "Make an AI search homepage with dark mode and accessibility." (stack detected as Next.js from `package.json`)

**Enhanced Process:**
1. **AI Analysis**: Detects SaaS product type, tech audience, modern style preferences
2. **Premium Design System**: 
   ```bash
   python "${CLAUDE_PLUGIN_ROOT}/.claude/skills/ui-ux-pro-max/scripts/search.py" "AI search SaaS modern" --design-system --premium --accessibility 9 --performance 8 -p "SearchAI"
   ```
3. **AI-Enhanced Results**: 
   - Accessibility score: 94/100 (WCAG AA compliant)
   - Performance budget: 180KB initial load
   - Dark mode optimized palette included
   - Micro-interaction suggestions for search
4. **Stack-Specific Guidelines**: Next.js Server Components optimization
5. **Real-Time Validation**: Continuous design compliance checking

**Premium Output Includes:**
- AI-generated component recommendations
- Automatic color contrast optimization
- Performance-optimized animation patterns
- Dark mode color mappings
- Accessibility-compliant markup suggestions
- Core Web Vitals targets and monitoring

```bash
# Step 2: design system
python "${CLAUDE_PLUGIN_ROOT}/.claude/skills/ui-ux-pro-max/scripts/search.py" "AI search tool modern minimal" --design-system -p "AI Search"

# Step 3: supplement
python "${CLAUDE_PLUGIN_ROOT}/.claude/skills/ui-ux-pro-max/scripts/search.py" "search loading animation" --domain ux

# Step 4: stack guidelines
python "${CLAUDE_PLUGIN_ROOT}/.claude/skills/ui-ux-pro-max/scripts/search.py" "suspense streaming bundle" --stack nextjs
```

Then synthesize the design system + detailed searches and implement.

## Output Formats

`--design-system` supports `-f ascii` (default, terminal display), `-f markdown` (documentation), and `--json` (machine-readable, includes the raw design system dict plus persistence status).

## Tips for Better Results

- Use **multi-dimensional keywords** — combine product + industry + tone + density: `"entertainment social vibrant content-dense"`, not just `"app"`
- Try different phrasings for the same need: `"playful neon"` → `"vibrant dark"` → `"content-first minimal"`
- Use `--design-system` first for full recommendations, then `--domain` to deep-dive any dimension you're unsure about
- Pass the detected stack explicitly for implementation-specific guidance

| Problem | What to Do |
|---------|------------|
| Can't decide on style/color | Re-run `--design-system` with different keywords |
| Dark mode contrast issues | `references/quick-reference.md` §6: `color-dark-mode` + `color-accessible-pairs` |
| Animations feel unnatural | `references/quick-reference.md` §7: `spring-physics` + `easing` + `exit-faster-than-enter` |
| Form UX is poor | `references/quick-reference.md` §8: `inline-validation` + `error-clarity` + `focus-management` |
| Navigation feels confusing | `references/quick-reference.md` §9: `nav-hierarchy` + `bottom-nav-limit` + `back-behavior` |
| Layout breaks on small screens | `references/quick-reference.md` §5: `mobile-first` + `breakpoint-consistency` |
| Performance / jank | `references/quick-reference.md` §3: `virtualize-lists` + `main-thread-budget` + `debounce-throttle` |

## Before Delivering App UI

Read `references/pro-rules.md` and run through its canonical Pre-Delivery Checklist. It covers icon/visual-element discipline, interaction feedback, light/dark contrast, safe-area layout, and accessibility — scoped to native/mobile app UI (iOS/Android/React Native/Flutter).
