# Premium Workflows - UI/UX Pro Max

## Unified Premium Design System Workflow

### Phase 1: Project Analysis & Setup

**1.1 AI-Powered Requirements Analysis**
```bash
python "${CLAUDE_PLUGIN_ROOT}/.claude/skills/ui-ux-pro-max/scripts/search.py" "<query>" --analyze --ai-suggestions
```

Extract and analyze:
- **Product Type**: SaaS, e-commerce, portfolio, dashboard, entertainment, tool, productivity, hybrid
- **Target Audience**: Age group, usage context (commute, leisure, work)
- **Style Keywords**: playful, vibrant, minimal, dark mode, content-first, immersive
- **Stack Detection**: Auto-detect from package.json, pubspec.yaml, *.xcodeproj, composer.json
- **Premium Requirements**: Accessibility targets, performance budgets, animation preferences

**1.2 Stack Detection & Validation**
- React/Next.js: Check `package.json` for react/next dependencies
- Vue/Nuxt: Check `package.json` for vue/nuxt dependencies  
- Flutter: Check `pubspec.yaml` for flutter dependencies
- SwiftUI: Check `*.xcodeproj` or `Package.swift`
- Laravel: Check `composer.json`
- React Native: Check `app.json` + `react-native` dependency

### Phase 2: Premium Design System Generation

**2.1 Generate Design System with All Premium Dials**
```bash
python "${CLAUDE_PLUGIN_ROOT}/.claude/skills/ui-ux-pro-max/scripts/search.py" \
  "<product_type> <industry> <keywords>" \
  --design-system --premium \
  --variance <1-10> \
  --motion <1-10> \
  --density <1-10> \
  --accessibility <1-10> \
  --performance <1-10> \
  -p "Project Name"
```

**2.2 Design Dial Configuration Guide**

| Dial | Purpose | Low (1-3) | Mid (4-7) | High (8-10) |
|------|---------|-----------|-----------|-------------|
| **Variance** | Visual style diversity | Centered/minimal | Balanced/modern | Bold/asymmetric |
| **Motion** | Animation complexity | Subtle micro-interactions | Standard scroll/stagger | Complex choreography |
| **Density** | Information density | Spacious (24-96px) | Standard (16-64px) | Dense/dashboard (8-32px) |
| **Accessibility** | WCAG compliance level | Basic WCAG AA (4.5:1) | Enhanced AA (7.0:1) | WCAG AAA (21.0:1) |
| **Performance** | Optimization level | Basic (500KB) | Core Web Vitals (300KB) | Maximum (150KB) |

**2.3 Persist Design System (Master + Overrides Pattern)**
```bash
python "${CLAUDE_PLUGIN_ROOT}/.claude/skills/ui-ux-pro-max/scripts/search.py" \
  "<query>" --design-system --persist \
  -p "Project Name" \
  --output-dir "<project-root>"
```

This creates:
- `design-system/<project-slug>/MASTER.md` - Global Source of Truth
- `design-system/<project-slug>/pages/` - Folder for page-specific overrides

**2.4 Page-Specific Overrides**
```bash
python "${CLAUDE_PLUGIN_ROOT}/.claude/skills/ui-ux-pro-max/scripts/search.py" \
  "<query>" --design-system --persist \
  --page "dashboard" \
  -p "Project Name" \
  --output-dir "<project-root>"
```

Creates: `design-system/<project-slug>/pages/dashboard.md`

### Phase 3: Domain-Specific Deep Dives

**3.1 Color & Typography**
```bash
# Color palettes with accessibility optimization
python "${CLAUDE_PLUGIN_ROOT}/.claude/skills/ui-ux-pro-max/scripts/search.py" \
  "<industry> vibrant" --domain color --ai-enhanced

# Font pairings with readability scoring
python "${CLAUDE_PLUGIN_ROOT}/.claude/skills/ui-ux-pro-max/scripts/search.py" \
  "modern sans serif" --domain typography --ai-enhanced
```

**3.2 Component Patterns**
```bash
# Micro-interactions with code
python "${CLAUDE_PLUGIN_ROOT}/.claude/skills/ui-ux-pro-max/scripts/search.py" \
  "button hover feedback" --domain micro-interactions --code

# Dark mode optimization
python "${CLAUDE_PLUGIN_ROOT}/.claude/skills/ui-ux-pro-max/scripts/search.py" \
  "<palette>" --domain dark-mode --auto-contrast
```

**3.3 Advanced Layout Patterns**
```bash
# Responsive patterns with container queries
python "${CLAUDE_PLUGIN_ROOT}/.claude/skills/ui-ux-pro-max/scripts/search.py" \
  "bento grid dashboard" --domain responsive

# Accessibility patterns
python "${CLAUDE_PLUGIN_ROOT}/.claude/skills/ui-ux-pro-max/scripts/search.py" \
  "form validation a11y" --domain a11y
```

### Phase 4: Stack-Specific Implementation

**4.1 React/Next.js Optimization**
```bash
python "${CLAUDE_PLUGIN_ROOT}/.claude/skills/ui-ux-pro-max/scripts/search.py" \
  "server components bundle" --stack nextjs --ai-optimized
```

**4.2 Vue/Nuxt Guidelines**
```bash
python "${CLAUDE_PLUGIN_ROOT}/.claude/skills/ui-ux-pro-max/scripts/search.py" \
  "composition api performance" --stack nuxt --ai-optimized
```

**4.3 Flutter Best Practices**
```bash
python "${CLAUDE_PLUGIN_ROOT}/.claude/skills/ui-ux-pro-max/scripts/search.py" \
  "widget animation performance" --stack flutter --ai-optimized
```

### Phase 5: Validation & Quality Assurance

**5.1 Real-Time Design Validation**
```bash
python "${CLAUDE_PLUGIN_ROOT}/.claude/skills/ui-ux-pro-max/scripts/search.py" \
  "<design_spec>" --validate --real-time
```

Checks:
- Accessibility scoring (WCAG 2.1/2.2)
- Color contrast ratios
- Touch target validation
- Performance impact assessment
- Cross-browser compatibility

**5.2 Pre-Delivery Checklist**
Run through `references/pro-rules.md` canonical checklist:
- Icon/visual-element discipline
- Interaction feedback
- Light/dark contrast
- Safe-area layout
- Accessibility compliance

## Premium Workflow Templates

### Template 1: SaaS Dashboard
```bash
# Phase 1: Analysis
python "${CLAUDE_PLUGIN_ROOT}/.claude/skills/ui-ux-pro-max/scripts/search.py" \
  "analytics dashboard SaaS" --analyze --ai-suggestions

# Phase 2: Design System (high density, high accessibility, high performance)
python "${CLAUDE_PLUGIN_ROOT}/.claude/skills/ui-ux-pro-max/scripts/search.py" \
  "analytics dashboard SaaS" \
  --design-system --premium \
  --variance 6 --motion 5 --density 9 --accessibility 8 --performance 9 \
  -p "Analytics Dashboard" \
  --persist --output-dir "./"

# Phase 3: Domain searches
python "${CLAUDE_PLUGIN_ROOT}/.claude/skills/ui-ux-pro-max/scripts/search.py" \
  "data visualization charts" --domain chart --ai-enhanced

python "${CLAUDE_PLUGIN_ROOT}/.claude/skills/ui-ux-pro-max/scripts/search.py" \
  "table sorting filtering" --domain ux

# Phase 4: Stack implementation
python "${CLAUDE_PLUGIN_ROOT}/.claude/skills/ui-ux-pro-max/scripts/search.py" \
  "virtualized list performance" --stack react
```

### Template 2: E-Commerce Store
```bash
# Phase 1: Analysis
python "${CLAUDE_PLUGIN_ROOT}/.claude/skills/ui-ux-pro-max/scripts/search.py" \
  "fashion e-commerce luxury" --analyze --ai-suggestions

# Phase 2: Design System (bold variance, standard motion, spacious density)
python "${CLAUDE_PLUGIN_ROOT}/.claude/skills/ui-ux-pro-max/scripts/search.py" \
  "fashion e-commerce luxury" \
  --design-system --premium \
  --variance 8 --motion 6 --density 4 --accessibility 7 --performance 7 \
  -p "Luxury Store" \
  --persist --output-dir "./"

# Phase 3: Domain searches
python "${CLAUDE_PLUGIN_ROOT}/.claude/skills/ui-ux-pro-max/scripts/search.py" \
  "product card gallery" --domain landing --ai-enhanced

python "${CLAUDE_PLUGIN_ROOT}/.claude/skills/ui-ux-pro-max/scripts/search.py" \
  "checkout flow conversion" --domain ux

# Phase 4: Dark mode optimization
python "${CLAUDE_PLUGIN_ROOT}/.claude/skills/ui-ux-pro-max/scripts/search.py" \
  "luxury brand palette" --domain dark-mode --auto-contrast
```

### Template 3: Portfolio Website
```bash
# Phase 1: Analysis
python "${CLAUDE_PLUGIN_ROOT}/.claude/skills/ui-ux-pro-max/scripts/search.py" \
  "developer portfolio minimal" --analyze --ai-suggestions

# Phase 2: Design System (minimal variance, subtle motion, spacious density)
python "${CLAUDE_PLUGIN_ROOT}/.claude/skills/ui-ux-pro-max/scripts/search.py" \
  "developer portfolio minimal" \
  --design-system --premium \
  --variance 2 --motion 3 --density 2 --accessibility 9 --performance 8 \
  -p "Portfolio" \
  --persist --output-dir "./"

# Phase 3: Domain searches
python "${CLAUDE_PLUGIN_ROOT}/.claude/skills/ui-ux-pro-max/scripts/search.py" \
  "minimal landing hero" --domain landing --ai-enhanced

python "${CLAUDE_PLUGIN_ROOT}/.claude/skills/ui-ux-pro-max/scripts/search.py" \
  "project case study" --domain ux
```

## Advanced Token Architecture Workflow

### Step 1: Define Primitive Tokens
```css
/* Primitive tokens - never use directly in components */
:root {
  --color-blue-500: #3B82F6;
  --color-gray-50: #F9FAFB;
  --spacing-4: 4px;
  --spacing-8: 8px;
  --font-sans: 'Inter', system-ui;
}
```

### Step 2: Create Semantic Tokens
```css
/* Semantic tokens - public API for components */
:root {
  --color-action-primary: var(--color-blue-500);
  --color-background-default: var(--color-gray-50);
  --space-gap-sm: var(--spacing-4);
  --space-gap-md: var(--spacing-8);
  --font-body: var(--font-sans);
}
```

### Step 3: Build Component Tokens
```css
/* Component tokens - scoped to specific components */
:root {
  --button-primary-bg: var(--color-action-primary);
  --button-primary-padding: var(--space-gap-md);
  --card-bg: var(--color-background-default);
}
```

### Step 4: Theme Switching
```css
/* Dark mode - swap semantic layer only */
[data-theme="dark"] {
  --color-action-primary: var(--color-blue-400);
  --color-background-default: var(--color-gray-900);
}

/* High contrast mode */
[data-theme="high-contrast"] {
  --color-action-primary: var(--color-yellow-500);
  --color-background-default: var(--color-black);
}
```

## Integration with AI Tools

### AI-Ready Design System
The skill generates design systems with machine-readable decision trees for AI-powered development:

- **Component Decision Trees**: AI can select appropriate components based on context
- **Token References**: AI understands token hierarchy and naming conventions
- **Pattern Matching**: AI recognizes and applies established UI patterns
- **Accessibility Rules**: AI automatically incorporates WCAG compliance

### AI Context Pack Export
```bash
python "${CLAUDE_PLUGIN_ROOT}/.claude/skills/ui-ux-pro-max/scripts/search.py" \
  "<query>" --design-system --ai-context-pack
```

Exports:
- Component decision trees (YAML)
- Token architecture (JSON)
- Pattern library (Markdown)
- Accessibility rules (structured data)

## Automation & CI/CD Integration

### Automated Design Validation
```bash
# Run in CI/CD pipeline
python "${CLAUDE_PLUGIN_ROOT}/.claude/skills/ui-ux-pro-max/scripts/search.py" \
  "design-system/<project>/MASTER.md" \
  --validate --output-format json \
  --exit-on-fail
```

### Token Sync Pipeline
```bash
# Sync design tokens from Figma to code
python "${CLAUDE_PLUGIN_ROOT}/.claude/skills/ui-ux-pro-max/scripts/search.py" \
  --sync-tokens \
  --source figma \
  --target design-system/<project>/tokens.json
```

### Performance Monitoring
```bash
# Monitor Core Web Vitals compliance
python "${CLAUDE_PLUGIN_ROOT}/.claude/skills/ui-ux-pro-max/scripts/search.py" \
  --performance-audit \
  --bundle-size-budget 300KB \
  --cls-target 0.1 \
  --fid-target 100ms
```

## Quick Reference

### Common Commands

| Task | Command |
|------|---------|
| Generate design system | `--design-system --premium` |
| Add accessibility dial | `--accessibility <1-10>` |
| Add performance dial | `--performance <1-10>` |
| Persist to project | `--persist --output-dir <path>` |
| Page-specific override | `--page <name> --persist` |
| Validate design | `--validate --real-time` |
| Stack guidelines | `--stack <name> --ai-optimized` |
| Domain search | `--domain <domain> --ai-enhanced` |

### Dial Quick Settings

| Use Case | Variance | Motion | Density | Accessibility | Performance |
|----------|----------|--------|---------|---------------|-------------|
| **Dashboard** | 6 | 5 | 9 | 8 | 9 |
| **Landing Page** | 8 | 7 | 4 | 7 | 7 |
| **Portfolio** | 2 | 3 | 2 | 9 | 8 |
| **E-Commerce** | 8 | 6 | 4 | 7 | 7 |
| **Admin Panel** | 5 | 4 | 8 | 8 | 9 |
| **Mobile App** | 7 | 6 | 6 | 9 | 8 |

### Emergency Fixes

| Issue | Quick Fix |
|-------|-----------|
| Low contrast | Run with `--accessibility 9` |
| Slow load time | Run with `--performance 9` |
| Too cramped | Run with `--density 3` |
| Too plain | Run with `--variance 8` |
| Too chaotic | Run with `--variance 2` |
| Janky animations | Run with `--motion 3` |
