<!--
Create this as a GitHub Issue in the panewiki repository
Title: Create detailed home documentation (home-detail.md)
Labels: documentation, enhancement
-->

## Overview

Create `docs/haiku-docs/home-detail.md` as documented in MISSING_FILES.md

## Context

This file is referenced in multiple places throughout the documentation:
- INDEX.md
- home.md
- System navigation structure

Currently, these links are broken. This issue tracks the creation of this foundational document.

## Requirements

### File Details
- **Path:** `docs/haiku-docs/home-detail.md`
- **Expected Length:** ~100 lines (15-minute read)
- **Purpose:** Full context companion to `home`
- **Content Style:** Opus summary + Haiku-level detail

### Content Requirements

The document should include:

1. **Front Matter** (YAML)
   ```yaml
   ---
   id: home-detail
   title: Home (Detailed)
   models: [opus, haiku]
   summary: false
   readTime: 15m
   ---
   ```

2. **Breadcrumb Navigation**
   ```markdown
   > **Path:** Home › Home Detail
   > **Validation:** ✓ Passed docs-lint.js
   ```

3. **Main Content**
   - Comprehensive overview of the documentation system
   - Navigation guide for different user types (developers, researchers, business stakeholders)
   - Detailed explanation of the three-pillar approach
   - Cost transparency and efficiency metrics
   - Learning path recommendations

4. **Related Footer**
   ```markdown
   **Related**
   - [Next: System Overview](SYSTEM)
   - [See also: Index](INDEX)
   - [Back: Home](home)
   ```

## Acceptance Criteria

- [ ] File created at `docs/haiku-docs/home-detail.md`
- [ ] Contains all required front matter fields
- [ ] Has proper breadcrumb navigation
- [ ] Has validation badge
- [ ] Includes complete Related footer
- [ ] Uses extension-less links for all internal references
- [ ] Passes `node scripts/docs-lint.js`
- [ ] No hardcoded pricing (references `appendix/pricing`)
- [ ] All cross-references to this file are now functional
- [ ] Document is approximately 100 lines (~15 min read)

## Testing

After creating the file, run:

```bash
# Verify linting passes
node scripts/docs-lint.js

# Check for broken links to this file
grep -r "home-detail" docs/haiku-docs/ --include="*.md"

# Verify no .md extensions
grep -r "home-detail.md" docs/haiku-docs/ --include="*.md"
```

## Related

- Tracked in: MISSING_FILES.md (to be deleted after this issue is created)
- Part of: Documentation normalization initiative
- Blocks: Full navigation structure completion

## Additional Notes

- Follow the "summary + detail" parallel documentation pattern used elsewhere
- Reference existing files like `INDEX.md` and `SYSTEM.md` for style consistency
- Coordinate with the creation of the other missing file: `three-pillars/pillar-1/400px-width-math.md`

## Estimated Effort

**2-3 hours** for research, writing, and validation
