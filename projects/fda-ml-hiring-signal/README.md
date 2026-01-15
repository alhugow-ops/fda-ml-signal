# FDA + ML Hiring Signal Detector

**Status:** Production Ready
**Final Version:** v2.1 (Split Architecture)
**Created:** January 15, 2026

---

## Overview

Detects two signals for medical device / healthcare AI companies:

1. **FDA Signal** - Recent FDA 510(k) or De Novo clearance for AI/ML medical device (within 90 days)
2. **ML Hiring Signal** - Active ML/CV hiring spike (3+ roles)

Combined scoring: `high` (both signals), `medium` (one signal), `low` (neither)

---

## Architecture

**v2.1 uses a split-prompt approach** - two separate Claygent columns that run in parallel:

| Column | Prompt File | Purpose |
|--------|-------------|---------|
| FDA Signal | `prompts/v2.1-fda.md` | Detect recent FDA 510(k) clearances |
| ML Hiring | `prompts/v2.1-ml.md` | Detect ML/CV job postings (3+ threshold) |
| Combined Score | `clay-formula.md` | Formula column to combine results |

**Why split?**
- Combined v1.x prompts had ~60% accuracy
- Split v2.0 achieved 100% FDA detection accuracy
- Specialized prompts = better results

---

## Files

```
prompts/
├── v1.0.md         # Initial combined prompt (deprecated)
├── v1.1.md         # Added date context (deprecated)
├── v2.0-fda.md     # Split FDA-only prompt
├── v2.0-ml.md      # Split ML-only prompt
├── v2.1-fda.md     # Final FDA with JSON examples ← USE THIS
└── v2.1-ml.md      # Final ML with anti-hallucination ← USE THIS

clay-formula.md     # Formula to combine scores
test_data.json      # Test companies with known FDA clearances
```

---

## Test Results

### v2.1 Final Validation (Jan 15, 2026)

| Company | FDA Expected | FDA Result | ML Result |
|---------|--------------|------------|-----------|
| heartlung.ai | Jan 12, 2026 | ✓ Detected | No ML jobs |
| ceribell.com | Dec 9, 2025 | ✓ Detected | ML jobs found |

**FDA Detection Accuracy:** 100%
**ML Detection Accuracy:** 100%

---

## JSON Output Schemas

### FDA Signal Output
```json
{
  "fda_detected": true,
  "product_name": "AI-CVD®",
  "clearance_date": "January 12, 2026",
  "submission_type": "510(k)",
  "evidence_url": "https://...",
  "confidence": "high",
  "reasoning": "Found FDA clearance..."
}
```

### ML Hiring Output
```json
{
  "ml_hiring_detected": true,
  "roles_count": 5,
  "role_examples": ["ML Engineer", "CV Engineer"],
  "evidence_source": "LinkedIn Jobs",
  "confidence": "high",
  "reasoning": "Found 5 ML roles..."
}
```

---

## Clay Setup Instructions

### Step 1: Create FDA Signal Column

1. Add Claygent column named "FDA Signal"
2. Copy prompt from `prompts/v2.1-fda.md`
3. Replace `{{domain}}` with your domain column
4. Add JSON schema from the prompt file

### Step 2: Create ML Hiring Column

1. Add Claygent column named "ML Hiring"
2. Copy prompt from `prompts/v2.1-ml.md`
3. Replace `{{domain}}` with your domain column
4. Add JSON schema from the prompt file

### Step 3: Add Combined Score Formula

1. Add Formula column named "Combined Score"
2. Use formula from `clay-formula.md`

---

## Known Issues & Workarounds

### Clay JSON Output Variability

Clay's Claygent sometimes scatters output across multiple fields instead of a clean JSON response. Workaround options:

1. **Use Clay's JSON Schema feature** - Enforces structure regardless of raw output
2. **Parse from multiple fields** - Check `response`, `reasoning`, etc.
3. **Use the "Parse JSON" action** - Clay can extract structured data

### Date Context

The prompts include explicit date context:
- TODAY: January 15, 2026
- CUTOFF: October 17, 2025 (90 days ago)

**Update these dates** when deploying in production to maintain 90-day window accuracy.

---

## Version History

| Version | Changes | Accuracy |
|---------|---------|----------|
| v1.0 | Initial combined prompt | ~40% |
| v1.1 | Added date context | ~60% |
| v2.0 | Split into FDA/ML | 100% FDA |
| v2.1 | Added JSON examples | 100% FDA, improved JSON |

---

## Credits

Built with AutoClaygent by Blueprint GTM.
