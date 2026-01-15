# Clay Formula: Combine FDA + ML Signals

This formula combines the outputs from the two separate Claygent columns (FDA detection and ML hiring detection) into a single `combined_score`.

---

## Setup in Clay

### Step 1: Create Two Claygent Columns

1. **FDA Signal Column** (use v2.1-fda prompt)
   - Input: Company domain
   - Output: `fda_detected`, `product_name`, `clearance_date`, etc.

2. **ML Hiring Column** (use v2.1-ml prompt)
   - Input: Company domain
   - Output: `ml_hiring_detected`, `roles_count`, `role_examples`, etc.

### Step 2: Add Formula Column for Combined Score

Add a new **Formula** column with this logic:

```javascript
// Clay Formula: Combined Signal Score
// Assumes FDA column is named "FDA Signal" and ML column is named "ML Hiring"

const fda = {{FDA Signal.fda_detected}};
const ml = {{ML Hiring.ml_hiring_detected}};

if (fda === true && ml === true) {
  return "high";
} else if (fda === true || ml === true) {
  return "medium";
} else {
  return "low";
}
```

### Alternative: Robust Version with Null Handling

```javascript
// Handles cases where Claygent may have failed or returned null

const fda = {{FDA Signal.fda_detected}} === true;
const ml = {{ML Hiring.ml_hiring_detected}} === true;

if (fda && ml) {
  return "high";
} else if (fda || ml) {
  return "medium";
} else {
  return "low";
}
```

---

## Scoring Logic

| FDA Detected | ML Hiring (3+ roles) | Combined Score |
|--------------|---------------------|----------------|
| true         | true                | **high**       |
| true         | false               | medium         |
| false        | true                | medium         |
| false        | false               | low            |

---

## Full Output Schema (Combined Row)

After running both Claygents and the formula, each row will have:

```json
{
  "domain": "example.com",

  "fda_detected": true,
  "fda_product_name": "AI-CVD Cardiac CT Analysis",
  "fda_clearance_date": "January 12, 2026",
  "fda_submission_type": "510(k)",
  "fda_evidence_url": "https://...",
  "fda_confidence": "high",
  "fda_reasoning": "Found FDA 510(k) clearance...",

  "ml_hiring_detected": true,
  "ml_roles_count": 5,
  "ml_role_examples": ["ML Engineer", "CV Engineer", "MLOps"],
  "ml_evidence_source": "LinkedIn Jobs",
  "ml_confidence": "high",
  "ml_reasoning": "Found 5 ML roles...",

  "combined_score": "high"
}
```

---

## Usage Tips

1. **Run FDA and ML columns in parallel** - They're independent, so run both at once for speed

2. **Filter by combined_score** - Use Clay's filter to find:
   - `combined_score = "high"` → Hot leads (both signals)
   - `combined_score = "medium"` → Warm leads (one signal)
   - `combined_score = "low"` → Not currently active in AI/ML

3. **Add to your workflow** - Export to CRM with combined_score for prioritization

---

## Troubleshooting

**If combined_score is always "low":**
- Check that FDA/ML columns are returning valid JSON
- Verify the column names match exactly in the formula
- Check that `fda_detected` and `ml_hiring_detected` are boolean (not strings)

**If you get errors:**
- Use the robust version with `=== true` comparisons
- Check Clay's formula syntax (may need `row["FDA Signal"]["fda_detected"]` syntax)
