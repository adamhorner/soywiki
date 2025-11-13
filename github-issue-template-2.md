<!--
Create this as a GitHub Issue in the panewiki repository
Title: Create 400px width research documentation (three-pillars/pillar-1/400px-width-math.md)
Labels: documentation, research, enhancement
-->

## Overview

Create `docs/haiku-docs/three-pillars/pillar-1/400px-width-math.md` to document the readability research supporting the 400-pixel width constraint used throughout the system.

## Context

The documentation system uses a 400-pixel (40-character) constraint for ASCII diagrams and column formatting. This decision is referenced in multiple places but lacks detailed justification. This file will provide:

- Research citations supporting the width constraint
- Mathematical derivations
- Readability science backing the design decision
- Visual examples demonstrating the principle

Currently, Pillar 1 documentation references this file, but it doesn't exist, creating broken links.

## Requirements

### File Details
- **Path:** `docs/haiku-docs/three-pillars/pillar-1/400px-width-math.md`
- **Expected Length:** ~60 lines (10-minute read)
- **Purpose:** Deep dive on readability research
- **Content Style:** Technical, research-focused, citation-heavy

### Content Requirements

1. **Front Matter** (YAML)
   ```yaml
   ---
   id: 400px-width-math
   title: "Readability Research: 400px Width Constraint"
   models: [opus]
   summary: false
   readTime: 10m
   ---
   ```

2. **Breadcrumb Navigation**
   ```markdown
   > **Path:** Home › Three Pillars › Pillar 1 › 400px Width Math
   > **Validation:** ✓ Passed docs-lint.js • ✓ Width ≤40 chars
   ```

3. **Main Content Sections**

   - **Introduction**: Why optimal line width matters for comprehension

   - **Historical Research**:
     - Studies on optimal reading line length (cite papers)
     - Eye tracking research
     - Typography research from 1950s-present

   - **The Math**:
     - Characters per line (CPL) optimal ranges
     - Fixation and saccade metrics
     - Relationship between line length and reading speed
     - Comprehension retention vs. line width

   - **Application to ASCII**:
     - Translating pixel widths to character counts
     - Monospace font considerations
     - Mobile device constraints
     - Terminal width standards

   - **Visual Examples**:
     - Diagrams at different widths (with ASCII examples)
     - Comparison of comprehension times
     - Mobile vs. desktop readability

   - **Conclusion**: Why 400px (~40 chars) is the sweet spot

4. **Related Footer**
   ```markdown
   **Related**
   - [Next: Pillar 1 Detail](pillar-1-detail)
   - [See also: Diagram Guidelines](../../appendix/diagram-guidelines)
   - [Back: Pillar 1](../)
   ```

5. **ASCII Diagrams** (if included)
   - Must follow the ≤40 character width rule being documented
   - Should demonstrate the principle visually

## Research References to Consider

Include citations from:

- Bringhurst, Robert. "The Elements of Typographic Style"
- Dyson, M. C., & Haselgrove, M. (2001). "The influence of reading speed and line length on the effectiveness of reading from screen"
- Ling & van Schaik (2007). "The influence of line spacing and text alignment on visual search of web pages"
- Bernard et al. (2002). "Optimal line length in digital text"
- Historical studies: Tinker & Paterson (1940s-1960s) typography research

## Acceptance Criteria

- [ ] File created at `docs/haiku-docs/three-pillars/pillar-1/400px-width-math.md`
- [ ] Contains all required front matter fields
- [ ] Has proper breadcrumb navigation with all levels
- [ ] Has validation badge
- [ ] Includes complete Related footer
- [ ] Uses extension-less links
- [ ] Passes `node scripts/docs-lint.js`
- [ ] Passes `./scripts/diagram-width-check.sh`
- [ ] Contains at least 3-5 research citations
- [ ] Includes mathematical formulas or derivations
- [ ] Has visual examples (ASCII diagrams preferred)
- [ ] Document is approximately 60 lines (~10 min read)
- [ ] All cross-references to this file now resolve

## Testing

After creating the file, run:

```bash
# Verify linting passes
node scripts/docs-lint.js

# Verify diagram widths (critical for this file!)
./scripts/diagram-width-check.sh

# Check for broken links to this file
grep -r "400px-width-math" docs/haiku-docs/ --include="*.md"

# Verify academic tone and citations present
grep -i "et al\|[0-9]\{4\}" docs/haiku-docs/three-pillars/pillar-1/400px-width-math.md
```

## Related

- Tracked in: MISSING_FILES.md (to be deleted after this issue is created)
- Part of: Documentation normalization initiative
- Supports: Pillar 1 (Column Format) documentation
- Justifies: Diagram width constraints in `scripts/diagram-width-check.sh`

## Additional Notes

- This is a technical document - prioritize accuracy over accessibility
- Include actual research citations with proper formatting
- Consider adding a "Further Reading" section
- May want to include inline mathematical notation (use standard markdown math if possible)
- The document itself serves as an example of the constraint it documents

## Estimated Effort

**3-5 hours** including:
- Literature research (1-2 hours)
- Writing and citations (1-2 hours)
- Creating examples/diagrams (30 min)
- Validation and testing (30 min)

## Resources

- [Typography research database](https://typography.guru/)
- [Readability research collection](https://www.nngroup.com/articles/line-length/)
- [Academic paper search](https://scholar.google.com/)
