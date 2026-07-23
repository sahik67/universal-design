# UI/UX Pro Max - Universal Design Intelligence System

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](https://opensource.org/licenses/MIT)
[![Python 3.6+](https://img.shields.io/badge/python-3.6+-blue.svg)](https://www.python.org/downloads/)
[![AI-Native](https://img.shields.io/badge/AI--Native-2.0-green.svg)](https://github.com/sahik67/universal-design)
[![Universal](https://img.shields.io/badge/Universal-All%20AI%20Systems-orange.svg)](https://github.com/sahik67/universal-design)

**Premium UI/UX design intelligence with AI-powered recommendations.** A searchable database with 120+ styles, 256+ color palettes, 100+ font pairings, 200+ product types, 150+ UX guidelines, 120+ icon entries, 32 GSAP motion presets, and 40 chart types across 25+ technology stacks.

## ✨ Features

### Core Capabilities
- **AI Design Suggestions**: Context-aware recommendations based on project type and industry
- **Automatic Accessibility Scoring**: Real-time WCAG compliance checking with improvement suggestions
- **Performance Optimization**: Automated Core Web Vitals optimization with specific recommendations
- **Dark Mode Intelligence**: Smart color contrast and theme adaptation for dark/light modes
- **Micro-Interaction Library**: Pre-built, accessible animation patterns with performance optimization
- **Real-Time Design Validation**: Instant feedback on design decisions with conflict detection
- **Design System Migration**: Automated token conversion between different design systems
- **Component Intelligence**: Smart component suggestions based on usage patterns

### Advanced Features
- **Advanced Token Architecture**: Three-layer token system (Primitive → Semantic → Component) for scalable theming
- **Premium Design Dials**: Accessibility (1-10) and Performance (1-10) controls for fine-tuned optimization
- **AI-Native Design System**: Machine-readable decision trees for AI-powered component selection
- **Multi-Dimensional Theming**: Support for light/dark modes, density modes, and high-contrast accessibility themes

### Universal AI Compatibility
**Works with ALL AI systems** - Claude, GPT-4, Cursor, Copilot, Tabnine, CodeWhisperer, and any other AI system.

- **CLI**: Framework-agnostic command-line interface (Python 3.x)
- **REST API**: Universal HTTP endpoints with JSON/YAML support
- **Language Bindings**: Python, JavaScript/TypeScript, Go, Rust, Ruby, PHP, Java, C#, Swift, Dart
- **Schema**: Standardized JSON schema for all AI systems
- **AI Context Pack**: Machine-readable decision trees and token references

## 🚀 Quick Start

### Installation

No installation required! The skill is ready to use immediately with Python 3.x.

```bash
# Clone the repository
git clone https://github.com/sahik67/universal-design.git
cd universal-design

# Run a design system query
python scripts/search.py "SaaS dashboard modern" --design-system -p "My Project"
```

### Basic Usage

**Generate Your First Design System:**
```bash
python scripts/search.py "SaaS dashboard modern" --design-system -p "My Project"
```

**Add Premium Design Dials:**
```bash
python scripts/search.py "e-commerce luxury" \
  --design-system \
  --variance 8 \
  --motion 6 \
  --density 4 \
  --accessibility 9 \
  --performance 8 \
  -p "Luxury Store"
```

**Persist Design System:**
```bash
python scripts/search.py "portfolio minimal" \
  --design-system \
  --persist \
  -p "Portfolio" \
  --output-dir "./"
```

## 📖 Documentation

### Core Documentation
- **[README.md](README.md)** - This file
- **[SKILL.md](SKILL.md)** - Complete skill documentation and feature reference
- **[QUICKSTART.md](QUICKSTART.md)** - Quick start guide for immediate use
- **[llms.txt](llms.txt)** - AI-native documentation and integration guide

### Advanced Documentation
- **[references/premium-workflows.md](references/premium-workflows.md)** - Premium workflow templates
- **[references/quick-reference.md](references/quick-reference.md)** - Detailed UX guidelines
- **[references/pro-rules.md](references/pro-rules.md)** - Pre-delivery checklist

### Universal Interfaces
- **[UNIVERSAL-API.md](UNIVERSAL-API.md)** - REST API specification with language examples
- **[CLI.md](CLI.md)** - Framework-agnostic CLI documentation
- **[MULTILINGUAL.md](MULTILINGUAL.md)** - Multi-language support and bindings
- **[schemas/design-system-schema.json](schemas/design-system-schema.json)** - Universal JSON schema

## 🎯 Design Dials

Fine-tune your design system with five premium dials (1-10):

| Dial | Low (1-3) | Mid (4-7) | High (8-10) |
|------|-----------|-----------|-------------|
| **Variance** | Centered/minimal | Balanced/modern | Bold/asymmetric |
| **Motion** | Subtle micro-interactions | Standard scroll/stagger | Complex choreography |
| **Density** | Spacious (24-96px) | Standard (16-64px) | Dense/dashboard (8-32px) |
| **Accessibility** | Basic WCAG AA (4.5:1) | Enhanced AA (7.0:1) | WCAG AAA (21.0:1) |
| **Performance** | Basic (500KB) | Core Web Vitals (300KB) | Maximum (150KB) |

## 🔍 Domain-Specific Searches

### Colors & Typography
```bash
# Color palettes
python scripts/search.py "vibrant tech" --domain color

# Font pairings
python scripts/search.py "modern sans serif" --domain typography
```

### Components & Patterns
```bash
# Micro-interactions
python scripts/search.py "button hover" --domain micro-interactions

# Dark mode
python scripts/search.py "dark mode" --domain dark-mode

# Accessibility
python scripts/search.py "form a11y" --domain a11y
```

### Stack-Specific Guidelines
```bash
# React/Next.js
python scripts/search.py "server components" --stack nextjs

# Vue/Nuxt
python scripts/search.py "composition api" --stack nuxt

# Flutter
python scripts/search.py "widget performance" --stack flutter
```

## 🤖 AI Integration

### For AI Systems

The skill is designed to be AI-native and works with any AI system:

**Universal CLI Interface:**
```bash
python scripts/search.py "<query>" --design-system --json
```

**Generate AI Context Pack:**
```bash
python scripts/automation.py ai-context-pack \
  --design-system "design-system/MASTER.md" \
  --output "ai-context-pack.json"
```

**Machine-Readable Output:**
```bash
python scripts/search.py "<query>" --design-system --json
```

Returns structured JSON with all design decisions for AI consumption.

### AI Context Pack Structure

```json
{
  "version": "1.0",
  "decision_tree": {...},
  "token_reference": {...},
  "pattern_library": {...}
}
```

## 🧪 Automation & Validation

### Validate Design System
```bash
python scripts/automation.py validate \
  --design-system "design-system/MASTER.md" \
  --contrast-target 4.5 \
  --bundle-budget 300
```

### Performance Audit
```bash
python scripts/automation.py performance-audit \
  --project-path "./" \
  --bundle-budget 300 \
  --cls-target 0.1 \
  --fid-target 100 \
  --lcp-target 2500
```

### Token Synchronization
```bash
python scripts/automation.py sync-tokens \
  --source "tokens.json" \
  --target "tokens.css" \
  --format css
```

## 📊 Data Structure

### Component Library
- **50+ premium components** with accessibility features and performance notes
- Framework support for React, Vue, Svelte, Angular
- Variants and state specifications

### Design System Database
- **120+ UI styles** with keywords and best practices
- **256+ color palettes** with contrast ratios
- **100+ font pairings** with readability scoring
- **200+ product types** with reasoning rules
- **150+ UX guidelines** with anti-patterns
- **120+ icon entries** with accessibility notes
- **32 GSAP motion presets** with performance notes
- **40 chart types** with data viz guidelines

## 🌐 Universal API

### REST API Endpoints

**Design System Generation:**
```bash
POST /api/design-system/generate
```

**Domain Search:**
```bash
POST /api/search/domain
```

**Stack Guidelines:**
```bash
POST /api/search/stack
```

**Validation:**
```bash
POST /api/validate/design
```

**Performance Audit:**
```bash
POST /api/audit/performance
```

See [UNIVERSAL-API.md](UNIVERSAL-API.md) for complete API specification.

## 🛠️ Language Bindings

### Available Bindings
- **Python** - Native implementation
- **JavaScript/TypeScript** - npm package
- **Go** - Go module
- **Rust** - Cargo crate
- **Ruby** - Ruby gem
- **PHP** - Composer package
- **Java/Kotlin** - Maven/Gradle
- **C#** - NuGet package
- **Swift** - Swift Package Manager
- **Dart** - Pub package

See [MULTILINGUAL.md](MULTILINGUAL.md) for usage examples.

## 📁 Project Structure

```
ui-ux-pro-max/
├── README.md                   # This file
├── SKILL.md                    # Main skill documentation
├── QUICKSTART.md              # Quick start guide
├── llms.txt                   # AI-native documentation
├── UNIVERSAL-API.md           # REST API specification
├── CLI.md                     # CLI documentation
├── MULTILINGUAL.md            # Multi-language support
├── schemas/
│   └── design-system-schema.json  # Universal JSON schema
├── references/
│   ├── premium-workflows.md   # Premium workflow templates
│   ├── quick-reference.md     # Detailed UX guidelines
│   └── pro-rules.md          # Pre-delivery checklist
├── data/
│   ├── premium-components.csv # Premium component library
│   ├── component-library.csv # Component library comparison
│   ├── styles.csv            # 120+ UI styles
│   ├── colors.csv            # 256+ color palettes
│   ├── typography.csv        # 100+ font pairings
│   ├── products.csv          # 200+ product types
│   ├── ux-guidelines.csv     # 150+ UX guidelines
│   ├── icons.csv             # 120+ icon entries
│   ├── charts.csv            # 40 chart types
│   ├── motion.csv            # 32 GSAP motion presets
│   └── stacks/               # Stack-specific guidelines
└── scripts/
    ├── search.py             # Main search interface
    ├── design_system.py      # Design system generator
    ├── core.py               # Core search functionality
    └── automation.py         # Automation & CI/CD tools
```

## 🎨 Use Cases

### SaaS Dashboard
```bash
python scripts/search.py "analytics dashboard SaaS" \
  --design-system \
  --variance 6 --motion 5 --density 9 --accessibility 8 --performance 9 \
  -p "Analytics Dashboard"
```

### E-Commerce Store
```bash
python scripts/search.py "fashion e-commerce luxury" \
  --design-system \
  --variance 8 --motion 6 --density 4 --accessibility 7 --performance 7 \
  -p "Luxury Store"
```

### Portfolio Website
```bash
python scripts/search.py "developer portfolio minimal" \
  --design-system \
  --variance 2 --motion 3 --density 2 --accessibility 9 --performance 8 \
  -p "Portfolio"
```

### Mobile App
```bash
python scripts/search.py "fitness app mobile" \
  --design-system \
  --variance 7 --motion 6 --density 6 --accessibility 9 --performance 8 \
  -p "Fitness App"
```

## 🔧 Configuration

### Environment Variables

```bash
# Set default output directory
export UIX_OUTPUT_DIR="./design-system"

# Set default project name
export UIX_PROJECT_NAME="My Project"

# Set default contrast target
export UIX_CONTRAST_TARGET=4.5

# Set default bundle budget
export UIX_BUNDLE_BUDGET=300

# Enable verbose mode
export UIX_VERBOSE=1
```

### Configuration File

Create `~/.uixrc.json`:
```json
{
  "default_output_dir": "./design-system",
  "default_project_name": "My Project",
  "default_contrast_target": 4.5,
  "default_bundle_budget": 300,
  "default_format": "ascii",
  "always_persist": false,
  "always_json": false
}
```

## 🧩 Integration Examples

### CI/CD Pipeline
```yaml
# GitHub Actions example
- name: Validate Design System
  run: |
    python scripts/automation.py validate \
      --design-system design-system/MASTER.md \
      --exit-on-fail

- name: Performance Audit
  run: |
    python scripts/automation.py performance-audit \
      --project-path ./
```

### Makefile
```makefile
.PHONY: design-system validate audit

design-system:
	python scripts/search.py "SaaS dashboard" --design-system --persist -p "My Project"

validate:
	python scripts/automation.py validate --design-system design-system/MASTER.md

audit:
	python scripts/automation.py performance-audit --project-path ./
```

## 🤝 Contributing

Contributions are welcome! Please follow these guidelines:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

### Adding Language Bindings

To contribute a new language binding:

1. Follow the naming convention: `ui-ux-pro-max-{language}`
2. Implement the core API:
   - `generate_design_system(config)`
   - `validate_design(config)`
   - `audit_performance(config)`
3. Include TypeScript definitions if applicable
4. Add comprehensive documentation
5. Include test suite
6. Submit pull request

## 📄 License

This project is licensed under the MIT License - see the LICENSE file for details.

## 🙏 Acknowledgments

- Design patterns and best practices from Carbon Design System, Unified UI, DS0, Plex UI, and 7onic
- UX guidelines from industry-leading SaaS products (Notion, Linear, Stripe, Figma, Loom, Intercom)
- Accessibility standards from WCAG 2.1/2.2
- Performance metrics from Core Web Vitals

## 📞 Support

For issues and questions:
- Check the documentation in `references/` folder
- Review troubleshooting in [QUICKSTART.md](QUICKSTART.md)
- Open an issue on GitHub
- Verify your Python installation (3.6+ required)

## 🌟 Star History

If you find this project useful, please consider giving it a star ⭐

---

**Made with ❤️ by [sahik67](https://github.com/sahik67)**

**Version:** 2.0.0 (AI-Native Universal)
**Last Updated:** 2026-07-23
