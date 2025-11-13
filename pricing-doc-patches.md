# Pricing Documentation Patches

These are the specific changes to make to the pricing documentation files in the panewiki repository to add "last updated" and "next review" dates.

---

## 1. Update `docs/haiku-docs/appendix/pricing.md`

### Current Front Matter (approximate)

```yaml
---
id: pricing
title: Claude Model Pricing
models: [opus]
summary: false
readTime: 6m
---
```

### Updated Front Matter (add these fields)

```yaml
---
id: pricing
title: Claude Model Pricing
models: [opus]
summary: false
readTime: 6m
lastUpdated: 2025-11-13
nextReview: 2026-02-13
---
```

### Additional Content to Add

Add this note at the beginning of the document (after front matter and breadcrumb):

```markdown
---
id: pricing
title: Claude Model Pricing
models: [opus]
summary: false
readTime: 6m
lastUpdated: 2025-11-13
nextReview: 2026-02-13
---

# Claude Model Pricing

> **Path:** Home › Appendix › Pricing
> **Validation:** ✓ Passed docs-lint.js

> **Note:** This pricing information was last updated on **November 13, 2025**. Anthropic pricing may change quarterly. Always verify current rates at [anthropic.com/api](https://www.anthropic.com/api).

[Rest of document content...]
```

---

## 2. Update `docs/haiku-docs/architecture/token-economics.md`

### Current Front Matter (approximate)

```yaml
---
id: token-economics
title: Token Economics
models: [opus, haiku]
summary: false
readTime: 10m
---
```

### Updated Front Matter (add these fields)

```yaml
---
id: token-economics
title: Token Economics
models: [opus, haiku]
summary: false
readTime: 10m
lastUpdated: 2025-11-13
nextReview: 2026-02-13
---
```

### Additional Content to Add

Add this note at the beginning of the document:

```markdown
---
id: token-economics
title: Token Economics
models: [opus, haiku]
summary: false
readTime: 10m
lastUpdated: 2025-11-13
nextReview: 2026-02-13
---

# Token Economics

> **Path:** Home › Architecture › Token Economics
> **Validation:** ✓ Passed docs-lint.js

> **Note:** Cost calculations are based on pricing current as of **November 13, 2025**. See [Pricing](../appendix/pricing) for the latest rates.

[Rest of document content...]
```

---

## 3. Create Quarterly Review Calendar

Set a recurring reminder for **February 15, 2026** and quarterly thereafter.

### Calendar Entry Template

**Title:** Quarterly Pricing Review - Documentation Update

**Date:** February 15, 2026 (and every 3 months)

**Description:**

```
Time to review Claude API pricing documentation!

1. Check current pricing at: https://www.anthropic.com/api

2. Compare to our docs:
   - docs/haiku-docs/appendix/pricing.md
   - docs/haiku-docs/architecture/token-economics.md

3. If pricing has changed:
   - Update both documents with new rates
   - Recalculate all example scenarios
   - Update `lastUpdated: YYYY-MM-DD`
   - Update `nextReview: YYYY-MM-DD` (3 months out)
   - Run: node scripts/docs-lint.js
   - Create PR with changes

4. If pricing hasn't changed:
   - Still update `lastUpdated` to show we checked
   - Bump `nextReview` to next quarter
   - Quick PR confirming rates still current

5. Check for any hardcoded prices:
   grep -r "$[0-9]" docs/haiku-docs/ --include="*.md"
```

---

## 4. Update the docs-lint.js Script (Optional Enhancement)

Consider adding a check for stale pricing documentation:

### Add to `scripts/docs-lint.js`

```javascript
// Add this check to the validation function
function checkPricingFreshness(content, filePath) {
  // Only check pricing-related files
  if (!filePath.includes('pricing') && !filePath.includes('token-economics')) {
    return null;
  }

  // Extract lastUpdated date from front matter
  const lastUpdatedMatch = content.match(/lastUpdated:\s*(\d{4}-\d{2}-\d{2})/);

  if (!lastUpdatedMatch) {
    return 'Pricing document missing lastUpdated field in front matter';
  }

  const lastUpdated = new Date(lastUpdatedMatch[1]);
  const now = new Date();
  const daysSinceUpdate = Math.floor((now - lastUpdated) / (1000 * 60 * 60 * 24));

  // Warn if pricing docs are older than 120 days (4 months)
  if (daysSinceUpdate > 120) {
    return `⚠️  Warning: Pricing document hasn't been updated in ${daysSinceUpdate} days. Consider reviewing.`;
  }

  return null;
}
```

---

## Rationale

### Why These Changes?

1. **Transparency**: Users know if they're looking at current information
2. **Maintenance Trigger**: The `nextReview` date creates accountability
3. **Trust**: Showing we actively maintain pricing info builds confidence
4. **Automation**: Can build tooling to alert when reviews are due

### Why Quarterly?

- Anthropic has mentioned pricing may change quarterly
- Matches typical SaaS pricing review cycles
- Frequent enough to stay current, not so frequent as to be burdensome

### Date Format

Use **ISO 8601** format: `YYYY-MM-DD`
- Example: `2025-11-13`
- Unambiguous across regions
- Sorts correctly
- Machine-readable

---

## Implementation Checklist

When applying these patches:

- [ ] Update `pricing.md` front matter with dates
- [ ] Update `pricing.md` content with date note
- [ ] Update `token-economics.md` front matter with dates
- [ ] Update `token-economics.md` content with date note
- [ ] Set calendar reminder for February 15, 2026
- [ ] Run `node scripts/docs-lint.js` to verify
- [ ] Commit with message: `docs: add pricing documentation update tracking`

---

## Sample Commit Message

```
docs: add pricing documentation update tracking

- Add lastUpdated and nextReview fields to pricing docs
- Include user-facing notes about pricing currency
- Set quarterly review schedule starting Feb 2026

Addresses feedback from PR #4 review to track pricing freshness
```

---

## Verification

After applying these patches:

```bash
# Verify the dates are present
grep -r "lastUpdated" docs/haiku-docs/appendix/pricing.md
grep -r "lastUpdated" docs/haiku-docs/architecture/token-economics.md

# Verify linting still passes
node scripts/docs-lint.js

# Check the notes are visible
head -20 docs/haiku-docs/appendix/pricing.md
head -20 docs/haiku-docs/architecture/token-economics.md
```

Expected output should show both documents have:
- ✅ `lastUpdated: 2025-11-13` in front matter
- ✅ `nextReview: 2026-02-13` in front matter
- ✅ User-facing note about pricing currency
- ✅ All linting checks pass
