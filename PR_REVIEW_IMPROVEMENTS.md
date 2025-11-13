# PR #4 Review: Documentation Normalization - Improvements to Apply

## Executive Summary

After detailed review of the 37-file documentation normalization PR, the changes are **APPROVED with minor revisions**. This document contains the specific improvements to apply before merging.

---

## ✅ What's Working Well

1. **Excellent centralization strategy** - pricing.md and token-economics.md as single source of truth
2. **Strong linting infrastructure** - docs-lint.js catches structural issues
3. **Consistent documentation patterns** - front matter, breadcrumbs, Related sections
4. **Good testing approach** - both linting scripts run clean

---

## 🔧 Required Improvements

### 1. Add "Last Updated" Date to Pricing Documentation

**File:** `docs/haiku-docs/appendix/pricing.md`

**Action:** Add to the front matter (after the existing YAML):

```yaml
---
id: pricing
title: Claude Model Pricing
lastUpdated: 2025-11-13
nextReview: 2026-02-13
---
```

**Rationale:** Pricing changes quarterly. Readers need to know if information is current.

---

### 2. Add "Last Updated" to Token Economics

**File:** `docs/haiku-docs/architecture/token-economics.md`

**Action:** Add same date fields to front matter:

```yaml
lastUpdated: 2025-11-13
nextReview: 2026-02-13
```

---

### 3. GitHub Issues for Missing Files

Create two GitHub issues to track the files documented in MISSING_FILES.md:

#### Issue #1: Create home-detail.md

**Title:** Create detailed home documentation (home-detail.md)

**Description:**
```markdown
## Overview
Create `docs/haiku-docs/home-detail.md` as documented in MISSING_FILES.md

## Requirements
- **Length:** ~100 lines (15-minute read)
- **Purpose:** Full context companion to `home`
- **Content:** Opus summary + Haiku-level detail
- **Includes:** Navigation links, cost transparency

## Related
- Referenced in INDEX.md
- Linked from home.md
- Part of the core navigation structure

## Acceptance Criteria
- [ ] File created with proper front matter
- [ ] Passes docs-lint.js validation
- [ ] All cross-references updated
- [ ] Internal links functional
```

#### Issue #2: Create pillar-1 readability research documentation

**Title:** Create 400px width research documentation (three-pillars/pillar-1/400px-width-math.md)

**Description:**
```markdown
## Overview
Create `docs/haiku-docs/three-pillars/pillar-1/400px-width-math.md` as documented in MISSING_FILES.md

## Requirements
- **Length:** ~60 lines (10-minute read)
- **Purpose:** Deep dive on readability research
- **Content:** Citations and mathematical derivations
- **Justifies:** 400-pixel width constraint used throughout system

## Related
- Referenced in Pillar 1 detail page
- Supports core readability claims
- Provides research foundation for design decisions

## Acceptance Criteria
- [ ] File created with proper front matter
- [ ] Passes docs-lint.js validation
- [ ] Research citations included
- [ ] Mathematical formulas properly formatted
- [ ] Diagrams pass width check (≤40 chars)
```

---

### 4. Remove MISSING_FILES.md After Creating Issues

**File:** `docs/haiku-docs/MISSING_FILES.md`

**Action:** Delete this file once issues #1 and #2 are created.

**Rationale:** GitHub issues are better for tracking work. MISSING_FILES.md becomes stale and creates confusion about what's actually missing.

---

### 5. Update .gitignore

**File:** `.gitignore` (root of repository)

**Action:** Add these lines:

```gitignore
# macOS
.DS_Store
.AppleDouble
.LSOverride

# Thumbnails
._*

# Files that might appear in the root of a volume
.DocumentRevisions-V100
.fseventsd
.Spotlight-V100
.TemporaryItems
.Trashes
.VolumeIcon.icns

# Directories potentially created on remote AFP share
.AppleDB
.AppleDesktop
Network Trash Folder
Temporary Items
.apdisk

# Editor temp files
*~
*.swp
*.swo
.vscode/
.idea/

# AI prompt files (if applicable)
*.prompt
prompts/
```

**Rationale:** PR notes mention pre-existing .DS_Store and prompt files. Prevent future commits of temp files.

---

## 🚀 Recommended Enhancements (Post-Merge)

### 6. CI/CD Integration for Linting

**File:** `.github/workflows/docs-lint.yml` (create new)

See separate file: `ci-docs-lint-workflow.yml`

**Benefit:** Catch documentation issues before merge, not after.

---

### 7. Documentation Standards Guide

**File:** `docs/CONTRIBUTING.md` or `docs/README.md` (create new)

See separate file: `DOCS_CONTRIBUTING.md`

**Benefit:** Helps contributors understand the new standards.

---

### 8. Quarterly Pricing Review Reminder

**Action:** Create a calendar reminder or GitHub issue:

**Title:** Q1 2026 - Review Claude Pricing Documentation

**Due:** February 15, 2026

**Description:**
```markdown
## Quarterly Pricing Review

Check if Claude API pricing has changed:
1. Visit https://www.anthropic.com/api
2. Compare to docs/haiku-docs/appendix/pricing.md
3. Update if needed:
   - pricing.md
   - token-economics.md
   - Update `lastUpdated` dates
   - Set `nextReview` to next quarter

## Files to Check
- [ ] docs/haiku-docs/appendix/pricing.md
- [ ] docs/haiku-docs/architecture/token-economics.md
- [ ] Run: `grep -r "\\$[0-9]" docs/` to find hardcoded prices

## After Update
- [ ] Run `node scripts/docs-lint.js`
- [ ] Run `scripts/diagram-width-check.sh`
- [ ] Create PR with changes
```

---

## 📊 Additional Verification Commands

Before merging, run these additional checks:

```bash
# 1. Verify no hardcoded prices remain (should only find references in pricing.md)
grep -r "\$[0-9]\+\.[0-9]\+" docs/haiku-docs/ --include="*.md" | grep -v "pricing.md" | grep -v "token-economics.md"

# 2. Check for any .md extensions in links
grep -r "](.*\.md)" docs/haiku-docs/ --include="*.md" | grep -v "http"

# 3. Verify all breadcrumbs are present
grep -rL "> \*\*Path:\*\*" docs/haiku-docs/ --include="*.md" | grep -v "MISSING_FILES.md"

# 4. Check for broken internal links (manual review of output)
grep -rh "](.*)" docs/haiku-docs/ --include="*.md" | grep -v "http" | sort | uniq

# 5. Ensure all files have front matter
for file in docs/haiku-docs/**/*.md; do
  if ! head -1 "$file" | grep -q "^---$"; then
    echo "Missing front matter: $file"
  fi
done
```

---

## 📝 PR Description Update

Suggest adding this section to the PR description:

```markdown
## Post-Merge Actions

- [ ] Create GitHub issue for home-detail.md (#1)
- [ ] Create GitHub issue for 400px-width-math.md (#2)
- [ ] Delete MISSING_FILES.md
- [ ] Set up quarterly pricing review reminder
- [ ] Add CI workflow for docs linting
```

---

## 🎯 Final Recommendation

**Status:** ✅ APPROVE with revisions

**Priority Actions (before merge):**
1. Add lastUpdated dates to pricing docs
2. Create 2 GitHub issues for missing files
3. Update .gitignore

**Follow-up Actions (after merge):**
1. Add CI workflow
2. Create CONTRIBUTING.md
3. Set quarterly review reminder

**Estimated time to complete revisions:** 15-20 minutes

---

## Questions for Author

1. Is there a deployment environment where we can preview the docs with extension-less links?
2. Have the pricing calculations (≈81% savings) been verified by a second reviewer?
3. What's the timeline for completing the two missing files?
4. Should the linting scripts run as a pre-commit hook as well as CI?

---

**Reviewer:** Claude Code
**Review Date:** 2025-11-13
**PR:** #4 - feat: Normalize documentation structure and pricing
