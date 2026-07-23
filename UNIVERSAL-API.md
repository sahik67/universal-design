# Universal API Specification - UI/UX Pro Max

## Overview
This specification defines universal interfaces for UI/UX Pro Max that work with any AI system, programming language, or framework. All endpoints return structured JSON/YAML for maximum compatibility.

## Base Interface

### Design System Generation

**Endpoint**: `POST /api/design-system/generate`

**Request**:
```json
{
  "query": "string (required)",
  "project_name": "string (optional)",
  "variance": "integer 1-10 (optional)",
  "motion": "integer 1-10 (optional)",
  "density": "integer 1-10 (optional)",
  "accessibility": "integer 1-10 (optional)",
  "performance": "integer 1-10 (optional)",
  "output_format": "json|yaml (optional, default: json)"
}
```

**Response**:
```json
{
  "status": "success",
  "version": "2.0.0",
  "data": {
    "project_name": "PROJECT",
    "category": "SaaS",
    "timestamp": "2026-07-23T20:00:00Z",
    "pattern": {...},
    "style": {...},
    "colors": {...},
    "typography": {...},
    "tokens": {...},
    "dials": {...},
    "accessibility_config": {...},
    "performance_config": {...}
  }
}
```

### Domain Search

**Endpoint**: `POST /api/search/domain`

**Request**:
```json
{
  "query": "string (required)",
  "domain": "string (required)",
  "max_results": "integer (optional, default: 5)",
  "output_format": "json|yaml (optional, default: json)"
}
```

**Response**:
```json
{
  "status": "success",
  "domain": "color",
  "query": "vibrant tech",
  "results": [
    {
      "id": "color-001",
      "name": "Neon Tech",
      "primary": "#3B82F6",
      "secondary": "#8B5CF6",
      "contrast_ratio": 4.5,
      "keywords": ["vibrant", "tech", "modern"]
    }
  ]
}
```

### Stack Guidelines

**Endpoint**: `POST /api/search/stack`

**Request**:
```json
{
  "query": "string (required)",
  "stack": "string (required)",
  "output_format": "json|yaml (optional, default: json)"
}
```

**Response**:
```json
{
  "status": "success",
  "stack": "nextjs",
  "query": "server components",
  "guidelines": {
    "best_practices": [...],
    "performance": [...],
    "accessibility": [...]
  }
}
```

## Validation Endpoints

### Design Validation

**Endpoint**: `POST /api/validate/design`

**Request**:
```json
{
  "design_system": "object (required)",
  "contrast_target": "number (optional, default: 4.5)",
  "bundle_budget": "integer (optional, default: 300)"
}
```

**Response**:
```json
{
  "status": "success",
  "summary": {
    "total": 15,
    "passed": 14,
    "failed": 1,
    "warned": 0,
    "overall_status": "fail"
  },
  "results": [
    {
      "check_name": "Color Contrast",
      "status": "pass",
      "message": "Contrast target 4.5:1 met",
      "severity": "critical"
    }
  ]
}
```

### Performance Audit

**Endpoint**: `POST /api/audit/performance`

**Request**:
```json
{
  "project_path": "string (required)",
  "bundle_budget": "integer (optional, default: 300)",
  "cls_target": "number (optional, default: 0.1)",
  "fid_target": "integer (optional, default: 100)",
  "lcp_target": "integer (optional, default: 2500)"
}
```

**Response**:
```json
{
  "status": "success",
  "summary": {
    "bundle_size": {"status": "pass", "actual": 250, "target": 300},
    "cls": {"status": "pass", "actual": 0.05, "target": 0.1},
    "fid": {"status": "pass", "actual": 50, "target": 100},
    "lcp": {"status": "pass", "actual": 1800, "target": 2500}
  },
  "overall_status": "pass"
}
```

## Token Management

### Token Sync

**Endpoint**: `POST /api/tokens/sync`

**Request**:
```json
{
  "source": "string (required)",
  "target": "string (required)",
  "format": "css|json|tailwind (optional, default: css)"
}
```

**Response**:
```json
{
  "status": "success",
  "tokens_updated": 42,
  "output": "string (formatted tokens)"
}
```

### Token Conversion

**Endpoint**: `POST /api/tokens/convert`

**Request**:
```json
{
  "tokens": "object (required)",
  "from_format": "css|json|figma (required)",
  "to_format": "css|json|tailwind|scss (required)"
}
```

**Response**:
```json
{
  "status": "success",
  "converted_tokens": "object",
  "warnings": []
}
```

## AI Context Pack

### Generate Context Pack

**Endpoint**: `POST /api/ai/context-pack`

**Request**:
```json
{
  "design_system": "object (required)",
  "include_decision_trees": "boolean (optional, default: true)",
  "include_token_reference": "boolean (optional, default: true)",
  "include_pattern_library": "boolean (optional, default: true)"
}
```

**Response**:
```json
{
  "status": "success",
  "version": "1.0",
  "generated": "2026-07-23T20:00:00Z",
  "decision_tree": {...},
  "token_reference": {...},
  "pattern_library": {...}
}
```

## Language Bindings

### Python
```python
import requests

# Generate design system
response = requests.post('http://localhost:8000/api/design-system/generate', json={
    'query': 'SaaS dashboard modern',
    'project_name': 'My Project',
    'variance': 8,
    'accessibility': 9
})
design_system = response.json()
```

### JavaScript/TypeScript
```typescript
const response = await fetch('http://localhost:8000/api/design-system/generate', {
  method: 'POST',
  headers: { 'Content-Type': 'application/json' },
  body: JSON.stringify({
    query: 'SaaS dashboard modern',
    projectName: 'My Project',
    variance: 8,
    accessibility: 9
  })
});
const designSystem = await response.json();
```

### Go
```go
import "bytes"
import "encoding/json"
import "net/http"

type DesignSystemRequest struct {
    Query        string `json:"query"`
    ProjectName  string `json:"project_name,omitempty"`
    Variance     int    `json:"variance,omitempty"`
    Accessibility int   `json:"accessibility,omitempty"`
}

reqBody := DesignSystemRequest{
    Query: "SaaS dashboard modern",
    ProjectName: "My Project",
    Variance: 8,
    Accessibility: 9,
}
body, _ := json.Marshal(reqBody)
resp, _ := http.Post("http://localhost:8000/api/design-system/generate", "application/json", bytes.NewBuffer(body))
```

### Rust
```rust
use reqwest::Client;
use serde_json::json;

let client = Client::new();
let response = client
    .post("http://localhost:8000/api/design-system/generate")
    .json(&json!({
        "query": "SaaS dashboard modern",
        "project_name": "My Project",
        "variance": 8,
        "accessibility": 9
    }))
    .send()
    .await?;
```

### Ruby
```ruby
require 'net/http'
require 'json'

uri = URI('http://localhost:8000/api/design-system/generate')
req = Net::HTTP::Post.new(uri, 'Content-Type' => 'application/json')
req.body = {
  query: 'SaaS dashboard modern',
  project_name: 'My Project',
  variance: 8,
  accessibility: 9
}.to_json
res = Net::HTTP.start(uri.hostname, uri.port) do |http|
  http.request(req)
end
```

### PHP
```php
$data = [
  'query' => 'SaaS dashboard modern',
  'project_name' => 'My Project',
  'variance' => 8,
  'accessibility' => 9
];

$ch = curl_init('http://localhost:8000/api/design-system/generate');
curl_setopt($ch, CURLOPT_RETURNTRANSFER, true);
curl_setopt($ch, CURLOPT_POSTFIELDS, json_encode($ch));
curl_setopt($ch, CURLOPT_HTTPHEADER, ['Content-Type: application/json']);
$response = curl_exec($ch);
```

## CLI Interface (Universal)

### Installation
```bash
# No installation required - use Python directly
python search.py --help
```

### Universal Commands

```bash
# Design system generation
python search.py "<query>" --design-system [options]

# Domain search
python search.py "<query>" --domain <domain> [options]

# Stack guidelines
python search.py "<query>" --stack <stack> [options]

# Validation
python automation.py validate --design-system <path> [options]

# Performance audit
python automation.py performance-audit --project-path <path> [options]

# AI context pack
python automation.py ai-context-pack --design-system <path> --output <path>
```

### Universal Options

| Option | Description | Type | Default |
|--------|-------------|------|---------|
| `--design-system` | Generate design system | flag | false |
| `--domain` | Search domain | string | auto |
| `--stack` | Technology stack | string | auto |
| `--variance` | Variance dial (1-10) | integer | null |
| `--motion` | Motion dial (1-10) | integer | null |
| `--density` | Density dial (1-10) | integer | null |
| `--accessibility` | Accessibility dial (1-10) | integer | null |
| `--performance` | Performance dial (1-10) | integer | null |
| `-p, --project` | Project name | string | auto |
| `-f, --format` | Output format | enum | ascii |
| `--json` | JSON output | flag | false |
| `--persist` | Save to file | flag | false |
| `--output-dir` | Output directory | path | ./ |
| `--page` | Page-specific override | string | null |
| `--force` | Overwrite existing | flag | false |

## Error Handling

All endpoints follow consistent error handling:

```json
{
  "status": "error",
  "error_code": "VALIDATION_FAILED",
  "message": "Design validation failed with 2 critical issues",
  "details": {
    "failed_checks": [...]
  }
}
```

### Error Codes

| Code | Description |
|------|-------------|
| `INVALID_REQUEST` | Request validation failed |
| `NOT_FOUND` | Resource not found |
| `VALIDATION_FAILED` | Design validation failed |
| `PERFORMANCE_FAILED` | Performance audit failed |
| `TOKEN_SYNC_FAILED` | Token synchronization failed |
| `INTERNAL_ERROR` | Internal server error |

## Rate Limiting

- **Free tier**: 100 requests/minute
- **Pro tier**: 1000 requests/minute
- **Enterprise**: Unlimited

## Authentication

### API Key (Optional)
```bash
curl -H "X-API-Key: your-api-key" \
  http://localhost:8000/api/design-system/generate \
  -d '{"query": "SaaS dashboard"}'
```

### OAuth 2.0 (Enterprise)
```bash
curl -H "Authorization: Bearer <token>" \
  http://localhost:8000/api/design-system/generate \
  -d '{"query": "SaaS dashboard"}'
```

## Webhooks

### Design System Updated
```json
{
  "event": "design_system.updated",
  "timestamp": "2026-07-23T20:00:00Z",
  "data": {
    "project_name": "My Project",
    "version": "2.0.0"
  }
}
```

### Validation Completed
```json
{
  "event": "validation.completed",
  "timestamp": "2026-07-23T20:00:00Z",
  "data": {
    "status": "pass",
    "passed": 14,
    "failed": 1
  }
}
```

## SDKs

Official SDKs available for:
- Python (pip install ui-ux-pro-max)
- JavaScript (npm install @ui-ux-pro-max/sdk)
- Go (go get github.com/ui-ux-pro-max/go)
- Rust (cargo add ui-ux-pro-max)
- Ruby (gem install ui-ux-pro-max)

## Versioning

API version: `2.0.0`
Schema version: `2.0.0`

Breaking changes will increment major version.
Additions will increment minor version.
Bug fixes will increment patch version.
