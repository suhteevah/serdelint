---
name: SerdeLint
version: 1.0.0
description: "Data serialization & encoding anti-pattern analyzer -- detects unsafe parsing, encoding mismatches, data loss patterns, schema validation gaps, format interop problems, and serialization output issues in JSON/YAML/XML/CSV/Protobuf/MessagePack code"
homepage: https://serdelint.pages.dev
metadata:
  {
    "openclaw": {
      "emoji": "\ud83d\udce6",
      "primaryEnv": "SERDELINT_LICENSE_KEY",
      "requires": {
        "bins": ["git", "bash"]
      },
      "install": [
        {
          "id": "lefthook",
          "kind": "brew",
          "formula": "lefthook",
          "bins": ["lefthook"],
          "label": "Install lefthook (git hooks manager)"
        }
      ],
      "os": ["darwin", "linux", "win32"]
    }
  }
user-invocable: true
disable-model-invocation: false
---

# SerdeLint -- Data Serialization & Encoding Anti-Pattern Analyzer

SerdeLint scans codebases for data serialization and encoding anti-patterns: unsafe parsing (eval, pickle, yaml.load), encoding mismatches (UTF-8/Latin-1 confusion, missing charset), data loss (floating-point currency, BigInt truncation), schema validation gaps, format interop problems (JSON/XML round-trip, CSV quoting, YAML coercion), and serialization output issues (circular refs, sensitive fields, missing Content-Type). It uses regex-based pattern matching against 90 serialization-specific patterns across 6 categories, lefthook for git hook integration, and produces markdown reports with actionable remediation guidance. 100% local. Zero telemetry.

**Note:** SerdeLint focuses on data serialization and encoding patterns in application code (JSON/YAML/XML/CSV/Protobuf/MessagePack parsing, encoding, validation, and output). It does NOT analyze network protocols or transport-layer encoding.

## Commands

### Free Tier (No license required)

#### `serdelint scan [file|directory]`
One-shot serialization quality scan of files or directories.

**How to execute:**
```bash
bash "<SKILL_DIR>/scripts/dispatcher.sh" --path [target]
```

**What it does:**
1. Accepts a file path or directory (defaults to current directory)
2. Discovers all source files (skips .git, node_modules, binaries, images, .min.js)
3. Runs 30 serialization patterns against each file (free tier limit)
4. Calculates a serialization quality score (0-100) per file and overall
5. Grades: A (90-100), B (80-89), C (70-79), D (60-69), F (<60)
6. Outputs findings with: file, line number, check ID, severity, description, recommendation
7. Exit code 0 if score >= 70, exit code 1 if serialization quality is poor
8. Free tier limited to first 30 patterns (UP + EM categories)

**Example usage scenarios:**
- "Scan my code for serialization issues" -> runs `serdelint scan .`
- "Check this file for unsafe parsing" -> runs `serdelint scan src/parser.ts`
- "Find encoding mismatches" -> runs `serdelint scan src/`
- "Audit my JSON parsing safety" -> runs `serdelint scan .`
- "Check for pickle usage" -> runs `serdelint scan .`

### Pro Tier ($19/user/month -- requires SERDELINT_LICENSE_KEY)

#### `serdelint scan --tier pro [file|directory]`
Extended scan with 60 patterns covering unsafe parsing, encoding, data loss, and schema validation.

**How to execute:**
```bash
bash "<SKILL_DIR>/scripts/dispatcher.sh" --path [target] --tier pro
```

**What it does:**
1. Validates Pro+ license
2. Runs 60 serialization patterns (UP, EM, DL, SV categories)
3. Detects data loss risks and schema validation gaps
4. Identifies floating-point currency, BigInt truncation, missing schema checks
5. Full category breakdown reporting

#### `serdelint scan --format json [directory]`
Generate JSON output for CI/CD integration.

```bash
bash "<SKILL_DIR>/scripts/dispatcher.sh" --path [directory] --format json
```

#### `serdelint scan --format html [directory]`
Generate HTML report for browser viewing.

```bash
bash "<SKILL_DIR>/scripts/dispatcher.sh" --path [directory] --format html
```

#### `serdelint scan --category UP [directory]`
Filter scan to a specific check category (UP, EM, DL, SV, FI, SO).

```bash
bash "<SKILL_DIR>/scripts/dispatcher.sh" --path [directory] --category UP
```

### Team Tier ($39/user/month -- requires SERDELINT_LICENSE_KEY with team tier)

#### `serdelint scan --tier team [directory]`
Full scan with all 90 patterns across all 6 categories including format interop and serialization output.

**How to execute:**
```bash
bash "<SKILL_DIR>/scripts/dispatcher.sh" --path [directory] --tier team
```

**What it does:**
1. Validates Team+ license
2. Runs all 90 patterns across 6 categories
3. Includes format interop checks (JSON/XML round-trip, CSV quoting, YAML coercion, date ambiguity)
4. Includes serialization output checks (circular refs, sensitive fields, missing headers)
5. Full category breakdown with per-file results

#### `serdelint scan --verbose [directory]`
Verbose output showing every matched line and pattern details.

```bash
bash "<SKILL_DIR>/scripts/dispatcher.sh" --path [directory] --verbose
```

#### `serdelint status`
Show license and configuration information.

```bash
bash "<SKILL_DIR>/scripts/dispatcher.sh" status
```

#### `serdelint patterns`
List all detection patterns with IDs, severities, and descriptions.

```bash
bash "<SKILL_DIR>/scripts/dispatcher.sh" patterns
```

## Check Categories

SerdeLint detects 90 serialization anti-patterns across 6 categories:

| Category | Code | Patterns | Description | Severity Range |
|----------|------|----------|-------------|----------------|
| **Unsafe Parsing** | UP | 15 | eval(), pickle, yaml.load, XXE, unserialize, Marshal.load | medium -- critical |
| **Encoding Mismatches** | EM | 15 | UTF-8/Latin-1 confusion, Buffer.from, atob/btoa, missing charset | low -- high |
| **Data Loss Patterns** | DL | 15 | Floating-point currency, BigInt truncation, lossy coercion, silent drops | low -- high |
| **Schema Validation** | SV | 15 | No input validation, missing type checks, any types, no version checking | low -- high |
| **Format Interop** | FI | 15 | JSON/XML round-trip, CSV quoting, YAML boolean coercion, date ambiguity | low -- high |
| **Serialization Output** | SO | 15 | Circular refs, sensitive fields, missing Content-Type, pretty-print in prod | low -- critical |

## Tier-Based Pattern Access

| Tier | Patterns | Categories |
|------|----------|------------|
| **Free** | 30 | UP, EM |
| **Pro** | 60 | UP, EM, DL, SV |
| **Team** | 90 | UP, EM, DL, SV, FI, SO |
| **Enterprise** | 90 | UP, EM, DL, SV, FI, SO + priority support |

## Scoring

SerdeLint uses a deductive scoring system starting at 100 (perfect):

| Severity | Point Deduction | Description |
|----------|-----------------|-------------|
| **Critical** | -25 per finding | Severe risk (unsafe deserialization, code injection, credential exposure) |
| **High** | -15 per finding | Significant problem (encoding mismatch, data loss, schema bypass) |
| **Medium** | -8 per finding | Moderate concern (type coercion, format interop, missing validation) |
| **Low** | -3 per finding | Informational / best practice suggestion |

### Grading Scale

| Grade | Score Range | Meaning |
|-------|-------------|---------|
| **A** | 90-100 | Excellent serialization quality |
| **B** | 80-89 | Good serialization with minor issues |
| **C** | 70-79 | Acceptable but needs improvement |
| **D** | 60-69 | Poor serialization quality |
| **F** | Below 60 | Critical serialization problems |

- **Pass threshold:** 70 (Grade C or better)
- Exit code 0 = pass (score >= 70)
- Exit code 1 = fail (score < 70)

## Configuration

Users can configure SerdeLint in `~/.openclaw/openclaw.json`:

```json
{
  "skills": {
    "entries": {
      "serdelint": {
        "enabled": true,
        "apiKey": "YOUR_LICENSE_KEY_HERE",
        "config": {
          "severityThreshold": "medium",
          "ignorePatterns": ["**/test/**", "**/fixtures/**", "**/*.test.*"],
          "ignoreChecks": [],
          "reportFormat": "text"
        }
      }
    }
  }
}
```

## Important Notes

- **Free tier** works immediately with no configuration
- **All scanning happens locally** -- no code is sent to external servers
- **License validation is offline** -- no phone-home or network calls
- Pattern matching only -- no AST parsing, no external dependencies beyond bash
- Supports scanning all file types in a single pass
- Git hooks use **lefthook** which must be installed (see install metadata above)
- Exit codes: 0 = pass (score >= 70), 1 = fail (for CI/CD integration)
- Output formats: text (default), json, html

## Error Handling

- If lefthook is not installed and user tries hooks, prompt to install it
- If license key is invalid or expired, show clear message with link to https://serdelint.pages.dev/renew
- If a file is binary, skip it automatically with no warning
- If no scannable files found in target, report clean scan with info message
- If an invalid category is specified with --category, show available categories

## When to Use SerdeLint

The user might say things like:
- "Scan my code for serialization issues"
- "Check for unsafe JSON parsing"
- "Find encoding mismatches in my codebase"
- "Detect data loss risks in serialization"
- "Are there any pickle or eval() usages?"
- "Check for missing schema validation"
- "Audit my YAML/XML parsing safety"
- "Find format interop problems"
- "Check for sensitive fields being serialized"
- "Scan for missing Content-Type headers"
- "Run a serialization quality audit"
- "Generate a serde health report"
- "Check if my CSV handling is RFC 4180 compliant"
- "Find floating-point currency calculations"
- "Check for XXE vulnerabilities in XML parsing"
