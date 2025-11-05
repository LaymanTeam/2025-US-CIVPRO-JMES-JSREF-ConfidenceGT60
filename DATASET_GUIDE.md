# Civil Procedure Snippets Dataset - Query Guide

## Dataset Information

**Name:** 2025-US-CIVPRO-JMES-JSREF-ConfidenceGT60
**Version:** 1.0
**Generated:** 2025-11-05
**Confidence Threshold:** ≥ 0.6 (High-confidence snippets only)

## Overview

This dataset contains **4,519 high-quality legal snippets** covering civil procedure rules across all 50 U.S. states, D.C., and territories. Each snippet has been:

1. ✅ Extracted from authoritative sources (Westlaw, LexisNexis)
2. ✅ Filtered by confidence score (≥0.6) for readability and completeness
3. ✅ Organized in a hierarchical, queryable structure
4. ✅ Validated for quality and proper sentence structure

## Data Structure

```
State (55) → Domain (451) → Subdomain (959) → Snippet (4,519)
```

The dataset uses **JSON $ref** for efficient lazy loading and **JMESPath** for powerful querying.

### File Organization

```
08-production-json/
├── index.json                    # Entry point with metadata
├── states/                       # 55 state files
│   ├── ca.json
│   ├── ny.json
│   └── ...
├── domains/                      # 451 domain files
│   ├── ca/
│   │   ├── civil_procedure.json
│   │   └── ...
│   └── ...
├── subdomains/                   # 959 subdomain files
│   ├── ca/civil_procedure/
│   │   ├── personal_jurisdiction.json
│   │   └── ...
│   └── ...
└── snippets/                     # 4,519 snippet files
    ├── ca/civil_procedure/personal_jurisdiction/
    │   ├── CA-CP-PJ-001.json
    │   └── ...
    └── ...
```

## How to Query This Dataset

### Python Setup

```bash
pip install jsonref jmespath
```

### Basic Query Examples

#### 1. Load the Dataset

```python
import jsonref
import json

# Load with automatic $ref resolution (lazy loading)
with open("index.json") as f:
    data = jsonref.load(f, lazy_load=True)

# Check metadata
print(f"Total snippets: {data['total_snippets']}")
print(f"Total states: {data['total_states']}")
print(f"Confidence threshold: {data['confidence_threshold']}")
```

#### 2. Get All Snippets for a State

```python
import jmespath

# Get all California snippets
ca_snippets = jmespath.search(
    "states[?state_code=='CA'].domains[].subdomains[].snippets[]",
    data
)

print(f"California has {len(ca_snippets)} snippets")
```

#### 3. Query by Domain

```python
# Get all "Personal Jurisdiction" snippets across all states
jurisdiction_snippets = jmespath.search(
    "states[].domains[].subdomains[?subdomain=='Personal Jurisdiction'].snippets[]",
    data
)

print(f"Personal Jurisdiction: {len(jurisdiction_snippets)} snippets")
```

#### 4. Query by State + Domain

```python
# Get California Civil Procedure snippets
ca_civil_proc = jmespath.search(
    "states[?state_code=='CA'].domains[?domain=='Civil Procedure'].subdomains[].snippets[]",
    data
)

print(f"CA Civil Procedure: {len(ca_civil_proc)} snippets")
```

#### 5. Filter by Confidence Score

```python
# Get only very high confidence snippets (≥0.8)
high_conf = jmespath.search(
    "states[].domains[].subdomains[].snippets[?confidence_scores.actionable >= `0.8`]",
    data
)

print(f"Very high confidence: {len(high_conf)} snippets")
```

#### 6. Search for Specific Legal Terms

```python
# Find snippets containing "shall" as modal verb
shall_snippets = jmespath.search(
    "states[].domains[].subdomains[].snippets[?contains(confidence_scores.modal_verbs, 'shall')]",
    data
)

print(f"Found {len(shall_snippets)} snippets with 'shall'")
```

#### 7. Get Snippets with Citations

```python
# Find snippets that have legal citations
with_citations = jmespath.search(
    "states[].domains[].subdomains[].snippets[?citation_count > `0`]",
    data
)

print(f"Snippets with citations: {len(with_citations)}")
```

### Direct File Access (No Lazy Loading)

If you know exactly what you need, access files directly:

```python
import json

# Load a specific state
with open("states/ca.json") as f:
    california = json.load(f)
    print(f"CA has {california['domain_count']} domains")

# Load a specific domain
with open("domains/ca/civil_procedure.json") as f:
    ca_civil = json.load(f)
    print(f"Civil Procedure has {ca_civil['subdomain_count']} subdomains")

# Load a specific subdomain
with open("subdomains/ca/civil_procedure/personal_jurisdiction.json") as f:
    jurisdiction = json.load(f)
    print(f"Personal Jurisdiction has {jurisdiction['snippet_count']} snippets")

# Load a specific snippet
with open("snippets/ca/civil_procedure/personal_jurisdiction/CA-CP-PJ-001.json") as f:
    snippet = json.load(f)
    print(snippet['text'])
```

## Snippet Structure

Each snippet JSON file contains:

```json
{
  "snippet_id": "CA-CP-PJ-001",
  "source": "Westlaw",
  "source_file": "Westlaw Fifty State Surveys/Civil Procedure/08 - Personal Jurisdiction.pdf",
  "source_page": 45,
  "state": "CA",
  "domain": "Civil Procedure",
  "subdomain": "Personal Jurisdiction",
  "text": "The court may exercise personal jurisdiction over a nonresident defendant...",
  "summary": "Court may exercise jurisdiction over nonresident defendant...",
  "confidence_scores": {
    "actionable": 0.84,
    "modal_verb_strength": 0.8,
    "subject_strength": 1.0,
    "modal_verbs": ["may"],
    "subjects": ["court"],
    "flags": [],
    "word_count": 42
  },
  "citations": [
    {
      "text": "CCP § 410.10",
      "type": "statute",
      "offset_start": 120,
      "offset_end": 132,
      "method": "eyecite"
    }
  ],
  "citation_count": 1,
  "extracted_date": "2025-11-05T02:38:29.123456"
}
```

## Confidence Score Interpretation

The dataset only includes snippets with `confidence_scores.actionable >= 0.6`:

| Score Range | Quality | Use Case |
|-------------|---------|----------|
| **0.9 - 1.0** | Excellent | Direct legal rules, clear statements |
| **0.7 - 0.9** | Very Good | Actionable guidance with context |
| **0.6 - 0.7** | Good | Complete statements, suitable for AI use |

All snippets in this dataset are suitable for:
- ✅ Providing general legal guidance
- ✅ Identifying potential issues
- ✅ Helping users understand when to consult a lawyer

## Advanced Query Patterns

### Count Snippets Per State

```python
state_counts = jmespath.search(
    "states[].{state: state_code, count: total_snippets}",
    data
)

for state in sorted(state_counts, key=lambda x: x['count'], reverse=True)[:10]:
    print(f"{state['state']}: {state['count']} snippets")
```

### Find Longest Snippets

```python
long_snippets = jmespath.search(
    "states[].domains[].subdomains[].snippets[?confidence_scores.word_count > `100`]",
    data
)

print(f"Snippets > 100 words: {len(long_snippets)}")
```

### Get Snippets by Source

```python
# Westlaw only
westlaw = jmespath.search(
    "states[].domains[].subdomains[].snippets[?source=='Westlaw']",
    data
)

# LexisNexis only
lexis = jmespath.search(
    "states[].domains[].subdomains[].snippets[?source=='LexisNexis']",
    data
)

print(f"Westlaw: {len(westlaw)}, LexisNexis: {len(lexis)}")
```

## Performance Optimization

### Lazy Loading Strategy

The dataset uses `jsonref` with `lazy_load=True` for efficiency:

- **Index file (~5KB)** loads instantly
- **State files** load on-demand when accessed
- **Domain/subdomain files** load only if traversed
- **Snippet files** load only when explicitly referenced

This means querying for California snippets only loads ~50 files, not all 4,519 snippets.

### Caching Strategy

For production use, cache frequently accessed paths:

```python
from functools import lru_cache

@lru_cache(maxsize=128)
def load_state(state_code):
    with open(f"states/{state_code.lower()}.json") as f:
        return json.load(f)

@lru_cache(maxsize=512)
def load_subdomain(state_code, domain, subdomain):
    state = state_code.lower()
    domain_path = domain.lower().replace(" ", "_")
    subdomain_path = subdomain.lower().replace(" ", "_")

    path = f"subdomains/{state}/{domain_path}/{subdomain_path}.json"
    with open(path) as f:
        return json.load(f)
```

## Integration with AI/LLM Applications

### Example: Context for Legal AI

```python
def get_legal_context(state_code, domain, subdomain=None):
    """
    Get legal snippets for AI context window.
    Returns high-confidence snippets suitable for LLM consumption.
    """
    if subdomain:
        # Specific subdomain query
        query = f"""
            states[?state_code=='{state_code}']
            .domains[?domain=='{domain}']
            .subdomains[?subdomain=='{subdomain}']
            .snippets[]
        """
    else:
        # All subdomains in domain
        query = f"""
            states[?state_code=='{state_code}']
            .domains[?domain=='{domain}']
            .subdomains[]
            .snippets[]
        """

    snippets = jmespath.search(query, data)

    # Format for LLM context
    context = []
    for snippet in snippets[:10]:  # Limit to top 10 for token efficiency
        context.append({
            "rule": snippet['text'],
            "confidence": snippet['confidence_scores']['actionable'],
            "citations": len(snippet.get('citations', []))
        })

    return context
```

### Example: RAG (Retrieval-Augmented Generation)

```python
def search_relevant_snippets(user_query, state_code, top_k=5):
    """
    Find relevant snippets for RAG-based legal Q&A.
    """
    # Load all snippets for the state
    snippets = jmespath.search(
        f"states[?state_code=='{state_code}'].domains[].subdomains[].snippets[]",
        data
    )

    # In production, use embeddings for semantic search
    # For demo, use simple keyword matching
    scored = []
    for snippet in snippets:
        text = snippet['text'].lower()
        score = sum(word in text for word in user_query.lower().split())
        if score > 0:
            scored.append((score, snippet))

    # Return top K by relevance
    scored.sort(reverse=True, key=lambda x: x[0])
    return [snippet for _, snippet in scored[:top_k]]
```

## Troubleshooting

### Issue: "Module jsonref not found"
```bash
pip install jsonref
```

### Issue: "Lazy loading not working"
Make sure to use `lazy_load=True`:
```python
data = jsonref.load(f, lazy_load=True)  # ✅ Correct
data = jsonref.load(f)  # ❌ Loads everything at once
```

### Issue: "File not found"
Ensure you're running from the dataset root directory:
```python
import os
os.chdir("path/to/08-production-json")
```

## Citation & Attribution

When using this dataset in your application:

```
Dataset: 2025-US-CIVPRO-JMES-JSREF-ConfidenceGT60
Sources: Westlaw Fifty State Surveys, LexisNexis 50 State Surveys
Processing: Automated extraction and confidence scoring
Quality: High-confidence snippets (≥0.6) suitable for legal AI guidance
```

## Disclaimer

This dataset is intended for **general legal guidance** only. It is:
- ✅ Suitable for helping users understand civil procedure concepts
- ✅ Useful for identifying when legal counsel is needed
- ❌ NOT a replacement for licensed legal advice
- ❌ NOT suitable for court filings or legal citations without verification

**Always consult a qualified attorney for specific legal questions.**

## Support & Maintenance

For questions, issues, or updates regarding this dataset, please refer to the repository documentation or contact the maintainers.

---

**Last Updated:** 2025-11-05
**Dataset Version:** 1.0
**Format:** JSON with $ref (JMESPath compatible)
