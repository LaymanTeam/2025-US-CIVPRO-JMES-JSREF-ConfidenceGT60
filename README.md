# Civil Procedure Legal Snippets - Production Dataset (≥0.6 Confidence)

## Overview

This dataset contains **high-confidence legal snippets** (confidence ≥ 0.6) suitable for legal AI applications. The snippets provide the **general gist** of civil procedure rules across all U.S. states and territories.

## ⚠️ Important Disclaimer

This dataset is intended to:
- ✅ Give users the **general idea** of civil procedure rules
- ✅ Help identify potential legal issues
- ✅ Provide context for **when to consult a lawyer**

This dataset is **NOT** intended to:
- ❌ Replace legal advice from a qualified attorney
- ❌ Provide court-ready legal citations
- ❌ Give definitive answers on edge cases

**Always consult a licensed attorney for specific legal questions.**

## Structure

```
index.json                    # Entry point with metadata
├── states/                   # $ref → domains
│   ├── al.json
│   └── ...
├── domains/                  # $ref → subdomains
│   ├── al/
│   │   ├── civil_procedure.json
│   │   └── ...
│   └── ...
├── subdomains/               # $ref → snippets
│   ├── al/
│   │   ├── civil_procedure/
│   │   │   ├── depositions.json
│   │   │   └── ...
│   │   └── ...
│   └── ...
└── snippets/                 # Actual snippet data (confidence ≥ 0.6)
    ├── al/
    │   ├── civil_procedure/
    │   │   ├── depositions/
    │   │   │   ├── AL-CP-DEP-001.json
    │   │   │   └── ...
    │   │   └── ...
    │   └── ...
    └── ...
```

## Usage

### Python with jsonref

```python
import jsonref
import jmespath

# Load with automatic $ref resolution
with open("index.json") as f:
    data = jsonref.load(f, lazy_load=True)

# Query examples

# 1. Get all California Civil Procedure snippets
ca_civil = jmespath.search(
    "states[?state_code=='CA'].domains[?domain=='Civil Procedure'].subdomains[].snippets[]",
    data
)

# 2. Get Personal Jurisdiction snippets for all states
personal_jurisdiction = jmespath.search(
    "states[].domains[].subdomains[?subdomain=='Personal Jurisdiction'].snippets[]",
    data
)

# 3. Count snippets per state
state_counts = jmespath.search(
    "states[].{state: state_code, count: total_snippets}",
    data
)
```

### Direct File Access

```python
import json

# Load California's Civil Procedure domain
with open("domains/ca/civil_procedure.json") as f:
    civil_proc = json.load(f)

# Load specific subdomain
with open("subdomains/ca/civil_procedure/personal_jurisdiction.json") as f:
    jurisdiction = json.load(f)

# Load individual snippet
with open("snippets/ca/civil_procedure/personal_jurisdiction/CA-CP-PJ-001.json") as f:
    snippet = json.load(f)
```

## Confidence Scoring

Each snippet includes confidence scores:

```json
{
  "confidence_scores": {
    "actionable": 0.84,
    "modal_verb_strength": 1.0,
    "subject_strength": 1.0,
    "modal_verbs": ["shall", "must"],
    "subjects": ["court", "party"],
    "flags": []
  }
}
```

**This dataset only includes snippets with `actionable >= 0.6`**, ensuring:
- ✅ Clear, complete legal statements
- ✅ Proper grammar and sentence structure
- ✅ Suitable for direct AI consumption
- ✅ Reliable for providing general legal guidance

## Data Sources

- **Westlaw**: 22 PDFs covering Civil Procedure domains
- **LexisNexis**: 10 Excel files with 50-state survey data

## Performance

- **Lazy loading**: Only loads files you access
- **Small files**: Each snippet = separate file for efficient querying
- **Git-friendly**: Suitable for version control and deployment

## Generation Date

See `index.json` for generation timestamp and statistics.

## License

Consult with your legal team regarding appropriate use and licensing.
