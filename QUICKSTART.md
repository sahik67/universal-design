# UI/UX Pro Max - Quick Start Guide

## Installation

No installation required! The skill is ready to use immediately.

## Basic Usage

### 1. Generate Your First Design System

```bash
python "${CLAUDE_PLUGIN_ROOT}/.claude/skills/ui-ux-pro-max/scripts/search.py" \
  "SaaS dashboard modern" \
  --design-system \
  -p "My Project"
```

This generates a complete design system with:
- Color palette
- Typography recommendations
- Layout patterns
- Component specifications
- Pre-delivery checklist

### 2. Add Premium Design Dials

Fine-tune your design system with premium dials:

```bash
python "${CLAUDE_PLUGIN_ROOT}/.claude/skills/ui-ux-pro-max/scripts/search.py" \
  "e-commerce luxury" \
  --design-system \
  --variance 8 \
  --motion 6 \
  --density 4 \
  --accessibility 9 \
  --performance 8 \
  -p "Luxury Store"
```

### 3. Persist Your Design System

Save your design system for future use:

```bash
python "${CLAUDE_PLUGIN_ROOT}/.claude/skills/ui-ux-pro-max/scripts/search.py" \
  "portfolio minimal" \
  --design-system \
  --persist \
  -p "Portfolio" \
  --output-dir "./"
```

This creates:
- `design-system/portfolio/MASTER.md` - Your main design system
- `design-system/portfolio/pages/` - Folder for page-specific overrides

## Common Workflows

### Quick Start for Different Project Types

#### SaaS Dashboard
```bash
python "${CLAUDE_PLUGIN_ROOT}/.claude/skills/ui-ux-pro-max/scripts/search.py" \
  "analytics dashboard SaaS" \
  --design-system \
  --variance 6 --motion 5 --density 9 --accessibility 8 --performance 9 \
  -p "Analytics Dashboard"
```

#### E-Commerce Store
```bash
python "${CLAUDE_PLUGIN_ROOT}/.claude/skills/ui-ux-pro-max/scripts/search.py" \
  "fashion e-commerce luxury" \
  --design-system \
  --variance 8 --motion 6 --density 4 --accessibility 7 --performance 7 \
  -p "Luxury Store"
```

#### Portfolio Website
```bash
python "${CLAUDE_PLUGIN_ROOT}/.claude/skills/ui-ux-pro-max/scripts/search.py" \
  "developer portfolio minimal" \
  --design-system \
  --variance 2 --motion 3 --density 2 --accessibility 9 --performance 8 \
  -p "Portfolio"
```

#### Mobile App
```bash
python "${CLAUDE_PLUGIN_ROOT}/.claude/skills/ui-ux-pro-max/scripts/search.py" \
  "fitness app mobile" \
  --design-system \
  --variance 7 --motion 6 --density 6 --accessibility 9 --performance 8 \
  -p "Fitness App"
```

## Domain-Specific Searches

### Colors & Typography
```bash
# Color palettes
python "${CLAUDE_PLUGIN_ROOT}/.claude/skills/ui-ux-pro-max/scripts/search.py" \
  "vibrant tech" --domain color

# Font pairings
python "${CLAUDE_PLUGIN_ROOT}/.claude/skills/ui-ux-pro-max/scripts/search.py" \
  "modern sans serif" --domain typography
```

### Components & Patterns
```bash
# Micro-interactions
python "${CLAUDE_PLUGIN_ROOT}/.claude/skills/ui-ux-pro-max/scripts/search.py" \
  "button hover" --domain micro-interactions

# Dark mode
python "${CLAUDE_PLUGIN_ROOT}/.claude/skills/ui-ux-pro-max/scripts/search.py" \
  "dark mode" --domain dark-mode

# Accessibility
python "${CLAUDE_PLUGIN_ROOT}/.claude/skills/ui-ux-pro-max/scripts/search.py" \
  "form a11y" --domain a11y
```

### Stack-Specific Guidelines
```bash
# React/Next.js
python "${CLAUDE_PLUGIN_ROOT}/.claude/skills/ui-ux-pro-max/scripts/search.py" \
  "server components" --stack nextjs

# Vue/Nuxt
python "${CLAUDE_PLUGIN_ROOT}/.claude/skills/ui-ux-pro-max/scripts/search.py" \
  "composition api" --stack nuxt

# Flutter
python "${CLAUDE_PLUGIN_ROOT}/.claude/skills/ui-ux-pro-max/scripts/search.py" \
  "widget performance" --stack flutter
```

## Design Dial Reference

| Dial | Range | Effect |
|------|-------|--------|
| **Variance** | 1-10 | Visual style diversity (1=minimal, 10=bold) |
| **Motion** | 1-10 | Animation complexity (1=subtle, 10=complex) |
| **Density** | 1-10 | Information density (1=spacious, 10=dense) |
| **Accessibility** | 1-10 | WCAG compliance (1=AA basic, 10=AAA full) |
| **Performance** | 1-10 | Optimization level (1=basic, 10=maximum) |

## Output Formats

### ASCII (Default)
```bash
python "${CLAUDE_PLUGIN_ROOT}/.claude/skills/ui-ux-pro-max/scripts/search.py" \
  "query" --design-system
```

### Markdown
```bash
python "${CLAUDE_PLUGIN_ROOT}/.claude/skills/ui-ux-pro-max/scripts/search.py" \
  "query" --design-system -f markdown
```

### JSON
```bash
python "${CLAUDE_PLUGIN_ROOT}/.claude/skills/ui-ux-pro-max/scripts/search.py" \
  "query" --design-system --json
```

## Validation & Quality Assurance

### Validate Design System
```bash
python "${CLAUDE_PLUGIN_ROOT}/.claude/skills/ui-ux-pro-max/scripts/automation.py" \
  validate \
  --design-system "design-system/my-project/MASTER.md" \
  --contrast-target 4.5 \
  --bundle-budget 300
```

### Performance Audit
```bash
python "${CLAUDE_PLUGIN_ROOT}/.claude/skills/ui-ux-pro-max/scripts/automation.py" \
  performance-audit \
  --project-path "./" \
  --bundle-budget 300 \
  --cls-target 0.1 \
  --fid-target 100 \
  --lcp-target 2500
```

### Generate AI Context Pack
```bash
python "${CLAUDE_PLUGIN_ROOT}/.claude/skills/ui-ux-pro-max/scripts/automation.py" \
  ai-context-pack \
  --design-system "design-system/my-project/MASTER.md" \
  --output "ai-context-pack.json"
```

## Advanced Features

### Page-Specific Overrides
```bash
python "${CLAUDE_PLUGIN_ROOT}/.claude/skills/ui-ux-pro-max/scripts/search.py" \
  "dashboard analytics" \
  --design-system \
  --persist \
  --page "dashboard" \
  -p "My Project" \
  --output-dir "./"
```

### Force Regenerate Design System
```bash
python "${CLAUDE_PLUGIN_ROOT}/.claude/skills/ui-ux-pro-max/scripts/search.py" \
  "query" \
  --design-system \
  --persist \
  --force \
  -p "My Project" \
  --output-dir "./"
```

## Troubleshooting

### Python Not Found
Try these alternatives:
```bash
python3 "${CLAUDE_PLUGIN_ROOT}/.claude/skills/ui-ux-pro-max/scripts/search.py" "query"
py -3 "${CLAUDE_PLUGIN_ROOT}/.claude/skills/ui-ux-pro-max/scripts/search.py" "query"
```

### No Results Found
- Try broader keywords
- Use different phrasing
- Check domain with `--domain` flag
- Verify query spelling

### Design System Already Exists
Use `--force` to overwrite:
```bash
python "${CLAUDE_PLUGIN_ROOT}/.claude/skills/ui-ux-pro-max/scripts/search.py" \
  "query" --design-system --persist --force -p "Project" --output-dir "./"
```

## Best Practices

1. **Start with design system generation** before diving into specific domains
2. **Use premium dials** to fine-tune for your specific needs
3. **Persist your design system** to maintain consistency across sessions
4. **Validate regularly** to ensure accessibility and performance compliance
5. **Use page-specific overrides** for unique page requirements
6. **Consult quick-reference.md** for detailed UX guidelines
7. **Run pre-delivery checklist** from `references/pro-rules.md` before shipping

## Next Steps

- Read `SKILL.md` for complete feature documentation
- Check `references/premium-workflows.md` for advanced workflows
- Consult `references/quick-reference.md` for detailed UX guidelines
- Review `references/pro-rules.md` for pre-delivery checklist

## Support

For issues or questions:
1. Check the documentation in `references/` folder
2. Review the troubleshooting section above
3. Verify your Python installation (3.x required)
