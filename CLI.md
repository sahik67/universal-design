# Universal CLI Interface - UI/UX Pro Max

## Overview
Framework-agnostic command-line interface that works with any system supporting Python 3.x. No dependencies required.

## Installation

### No Installation Required
The CLI is ready to use immediately with Python 3.x:

```bash
python3 search.py --help
# or
python search.py --help
# or
py -3 search.py --help
```

### System Requirements
- Python 3.6 or higher
- No external dependencies
- Works on Windows, macOS, Linux

## Universal Commands

### Design System Generation

**Basic Usage:**
```bash
python search.py "<query>" --design-system
```

**With Project Name:**
```bash
python search.py "<query>" --design-system -p "My Project"
```

**With Premium Dials:**
```bash
python search.py "<query>" --design-system \
  --variance 8 \
  --motion 6 \
  --density 4 \
  --accessibility 9 \
  --performance 8
```

**Persist to File:**
```bash
python search.py "<query>" --design-system --persist -p "Project" --output-dir "./"
```

### Domain Search

**Basic Search:**
```bash
python search.py "<keyword>" --domain <domain>
```

**With Results Limit:**
```bash
python search.py "<keyword>" --domain <domain> -n 10
```

**Available Domains:**
- `style` - UI styles and design patterns
- `color` - Color palettes and schemes
- `typography` - Font pairings and typography
- `product` - Product types and categories
- `ux` - UX guidelines and best practices
- `landing` - Landing page patterns
- `icons` - Icon libraries and sets
- `charts` - Data visualization types
- `gsap` - Animation presets
- `tokens` - Design token architecture
- `theming` - Theming strategies
- `a11y` - Accessibility patterns
- `micro-interactions` - Interaction patterns

### Stack Guidelines

**Basic Usage:**
```bash
python search.py "<keyword>" --stack <stack_name>
```

**Available Stacks:**
- `react`, `nextjs`, `vue`, `nuxt`, `svelte`, `sveltekit`
- `angular`, `laravel`, `flutter`, `react-native`
- `swiftui`, `jetpack-compose`, `javafx`, `wpf`, `winui`
- `avalonia`, `uno-platform`, `uwp`, `three.js`
- `html-css`, `solidjs`, `qwik`, `remix`, `eleventy`

### Automation Commands

**Validate Design System:**
```bash
python automation.py validate --design-system <path>
```

**Performance Audit:**
```bash
python automation.py performance-audit --project-path <path>
```

**Generate AI Context Pack:**
```bash
python automation.py ai-context-pack --design-system <path> --output <path>
```

**Sync Tokens:**
```bash
python automation.py sync-tokens --source <path> --target <path> --format <format>
```

## Universal Options

### Global Options

| Option | Short | Description | Type | Default |
|--------|-------|-------------|------|---------|
| `--help` | `-h` | Show help message | flag | false |
| `--version` | `-v` | Show version | flag | false |
| `--quiet` | `-q` | Suppress output | flag | false |
| `--verbose` | `-V` | Verbose output | flag | false |

### Design System Options

| Option | Short | Description | Type | Default |
|--------|-------|-------------|------|---------|
| `--design-system` | `-d` | Generate design system | flag | false |
| `--variance` | | Variance dial (1-10) | integer | null |
| `--motion` | | Motion dial (1-10) | integer | null |
| `--density` | | Density dial (1-10) | integer | null |
| `--accessibility` | | Accessibility dial (1-10) | integer | null |
| `--performance` | | Performance dial (1-10) | integer | null |
| `--project` | `-p` | Project name | string | auto |
| `--format` | `-f` | Output format | enum | ascii |
| `--json` | | JSON output | flag | false |
| `--persist` | | Save to file | flag | false |
| `--output-dir` | `-o` | Output directory | path | ./ |
| `--page` | | Page-specific override | string | null |
| `--force` | | Overwrite existing | flag | false |

### Search Options

| Option | Short | Description | Type | Default |
|--------|-------|-------------|------|---------|
| `--domain` | | Search domain | string | auto |
| `--stack` | | Technology stack | string | auto |
| `--max-results` | `-n` | Max results | integer | 5 |
| `--ai-enhanced` | | AI-enhanced search | flag | false |

### Validation Options

| Option | Description | Type | Default |
|--------|-------------|------|---------|
| `--design-system` | Path to design system file | path | required |
| `--contrast-target` | Contrast ratio target | float | 4.5 |
| `--bundle-budget` | Bundle size budget (KB) | integer | 300 |
| `--output-format` | Output format (json/text) | enum | text |
| `--exit-on-fail` | Exit with error on failure | flag | false |

### Performance Audit Options

| Option | Description | Type | Default |
|--------|-------------|------|---------|
| `--project-path` | Path to project | path | required |
| `--bundle-budget` | Bundle size budget (KB) | integer | 300 |
| `--cls-target` | CLS target | float | 0.1 |
| `--fid-target` | FID target (ms) | integer | 100 |
| `--lcp-target` | LCP target (ms) | integer | 2500 |

## Output Formats

### ASCII (Default)
```bash
python search.py "query" --design-system
```
Output: Unicode box with ANSI color swatches

### Markdown
```bash
python search.py "query" --design-system -f markdown
```
Output: Markdown formatted text

### JSON
```bash
python search.py "query" --design-system --json
```
Output: Structured JSON (machine-readable)

## Examples

### Quick Start Examples

**Generate Design System for SaaS Dashboard:**
```bash
python search.py "analytics dashboard SaaS" --design-system -p "Analytics Dashboard"
```

**Generate with All Premium Dials:**
```bash
python search.py "e-commerce luxury" --design-system \
  --variance 8 --motion 6 --density 4 \
  --accessibility 9 --performance 8 \
  -p "Luxury Store"
```

**Search Color Palettes:**
```bash
python search.py "vibrant tech" --domain color
```

**Get React Performance Guidelines:**
```bash
python search.py "server components" --stack nextjs
```

**Validate Design System:**
```bash
python automation.py validate --design-system "design-system/my-project/MASTER.md"
```

**Run Performance Audit:**
```bash
python automation.py performance-audit --project-path "./"
```

### Advanced Examples

**Generate and Persist Design System:**
```bash
python search.py "portfolio minimal" --design-system \
  --persist --force \
  -p "Portfolio" \
  --output-dir "./"
```

**Generate Page-Specific Override:**
```bash
python search.py "dashboard analytics" --design-system \
  --persist --page "dashboard" \
  -p "My Project" \
  --output-dir "./"
```

**Generate AI Context Pack:**
```bash
python automation.py ai-context-pack \
  --design-system "design-system/my-project/MASTER.md" \
  --output "ai-context-pack.json"
```

**Sync Tokens to CSS:**
```bash
python automation.py sync-tokens \
  --source "tokens.json" \
  --target "tokens.css" \
  --format css
```

## Shell Integration

### Bash/Zsh Aliases
```bash
# Add to ~/.bashrc or ~/.zshrc
alias uix='python /path/to/ui-ux-pro-max/scripts/search.py'
alias uix-validate='python /path/to/ui-ux-pro-max/scripts/automation.py validate'
alias uix-audit='python /path/to/ui-ux-pro-max/scripts/automation.py performance-audit'

# Usage
uix "SaaS dashboard" --design-system
uix-validate --design-system "design-system/MASTER.md"
uix-audit --project-path "./"
```

### PowerShell Aliases
```powershell
# Add to PowerShell profile
Set-Alias -Name uix -Value python
function Invoke-UIX { python "F:\skills\ui-ux-pro-max\scripts\search.py" $args }
function Invoke-UIXValidate { python "F:\skills\ui-ux-pro-max\scripts\automation.py" validate $args }

# Usage
Invoke-UIX "SaaS dashboard" --design-system
Invoke-UIXValidate --design-system "design-system\MASTER.md"
```

### Fish Shell Aliases
```fish
# Add to ~/.config/fish/config.fish
alias uix='python /path/to/ui-ux-pro-max/scripts/search.py'
alias uix-validate='python /path/to/ui-ux-pro-max/scripts/automation.py validate'

# Usage
uix "SaaS dashboard" --design-system
uix-validate --design-system "design-system/MASTER.md"
```

## Exit Codes

| Code | Meaning |
|------|---------|
| 0 | Success |
| 1 | General error |
| 2 | Invalid arguments |
| 3 | File not found |
| 4 | Validation failed |
| 5 | Performance audit failed |

## Configuration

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

## Troubleshooting

### Python Not Found
```bash
# Try different Python commands
python3 search.py --help
python search.py --help
py -3 search.py --help
py search.py --help
```

### Permission Denied
```bash
# Make script executable (Unix/Linux/macOS)
chmod +x scripts/search.py
./scripts/search.py --help
```

### Module Not Found
```bash
# Ensure you're in the correct directory
cd /path/to/ui-ux-pro-max
python scripts/search.py --help
```

### Encoding Issues (Windows)
```bash
# Set UTF-8 encoding
$env:PYTHONIOENCODING="utf-8"
python scripts/search.py --help
```

## Performance Tips

1. **Use JSON output** for faster processing
2. **Limit results** with `-n` for large searches
3. **Use domain-specific searches** instead of broad queries
4. **Cache design systems** with `--persist` to avoid regeneration
5. **Use quiet mode** (`-q`) for scripts to reduce output overhead

## Integration Examples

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

### Docker
```dockerfile
FROM python:3.9-slim
WORKDIR /app
COPY ui-ux-pro-max /app/ui-ux-pro-max
RUN pip install --no-deps /app/ui-ux-pro-max
ENTRYPOINT ["python", "/app/ui-ux-pro-max/scripts/search.py"]
```

## Version Information

```bash
python search.py --version
# Output: UI/UX Pro Max CLI v2.0.0
```

## Support

For CLI issues:
1. Check Python version (3.6+ required)
2. Verify file paths are correct
3. Try with `--verbose` flag for detailed output
4. Check configuration file syntax
5. Review troubleshooting section above
