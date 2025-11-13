# Documentation Contributing Guide

## Overview

This guide explains the documentation standards and conventions used in this project. All documentation follows a normalized structure to ensure consistency, maintainability, and discoverability.

---

## Table of Contents

1. [File Structure](#file-structure)
2. [Required Front Matter](#required-front-matter)
3. [Document Anatomy](#document-anatomy)
4. [Link Format](#link-format)
5. [Pricing References](#pricing-references)
6. [ASCII Diagrams](#ascii-diagrams)
7. [Validation](#validation)
8. [Common Mistakes](#common-mistakes)

---

## File Structure

Documentation lives in `docs/haiku-docs/` with this organization:

```
docs/haiku-docs/
├── INDEX.md                    # Main entry point
├── SYSTEM.md                   # Technical overview
├── appendix/
│   ├── pricing.md             # Single source of truth for pricing
│   └── models.md              # Model roles and capabilities
├── architecture/
│   └── token-economics.md     # Cost calculation details
├── three-pillars/
│   ├── pillar-1/
│   ├── pillar-2/
│   └── pillar-3/
├── implementation/
└── use-cases/
```

### Naming Conventions

- Use kebab-case for file names: `token-economics.md` not `Token_Economics.md`
- Use descriptive names: `pricing.md` not `prices.md` or `costs.md`
- Avoid dates in filenames: `pricing.md` not `pricing-2025.md` (use front matter for dates)

---

## Required Front Matter

Every markdown file MUST start with YAML front matter:

```yaml
---
id: unique-identifier
title: Human-Readable Title
models: [opus, sonnet, haiku]    # Which model(s) wrote this
summary: false                    # true if this is a summary version
readTime: 10m                     # Estimated reading time
lastUpdated: 2025-11-13          # When content was last revised
nextReview: 2026-02-13           # When to review again (optional)
---
```

### Front Matter Fields

| Field | Required | Description | Example |
|-------|----------|-------------|---------|
| `id` | ✅ Yes | Unique identifier (kebab-case) | `token-economics` |
| `title` | ✅ Yes | Display title | `Token Economics` |
| `models` | ✅ Yes | AI model(s) that created content | `[opus]` or `[haiku, sonnet]` |
| `summary` | ✅ Yes | Is this a summary doc? | `true` or `false` |
| `readTime` | ✅ Yes | Estimated reading time | `5m`, `15m`, `45m` |
| `lastUpdated` | ⚠️ Pricing docs only | Last update date (YYYY-MM-DD) | `2025-11-13` |
| `nextReview` | ℹ️ Optional | Next review date | `2026-02-13` |

---

## Document Anatomy

Every document should follow this structure:

```markdown
---
# Front matter here
---

# Document Title

> **Path:** Home › Section › Document
> **Validation:** ✓ Passed docs-lint.js • ✓ Width ≤40 chars

Brief introduction paragraph...

## Section 1

Content here...

## Section 2

Content here...

---

**Related**

- [Next: Related Document](../next-doc)
- [See also: Reference](../reference)
- [Back: Parent Section](../)
```

### Required Sections

1. **Breadcrumb Path** (after title)
   ```markdown
   > **Path:** Home › Architecture › Token Economics
   ```
   - Always start with "Home"
   - Use › (not > or /) as separator
   - Reflects actual navigation hierarchy

2. **Validation Badge** (after breadcrumb)
   ```markdown
   > **Validation:** ✓ Passed docs-lint.js • ✓ Width ≤40 chars
   ```
   - Update after running linting scripts
   - Include both checks if applicable

3. **Related Section** (at end, before closing)
   ```markdown
   **Related**

   - [Next: Logical next document](relative/path)
   - [See also: Related concept](related/path)
   - [Back: Parent section](../)
   ```
   - Must include all three bullet points
   - Order: Next, See also, Back
   - Use extension-less links (see below)

---

## Link Format

### Internal Links (✅ Correct)

```markdown
[Pricing](appendix/pricing)
[Token Economics](architecture/token-economics)
[Back to Index](../)
```

**Rules:**
- ✅ Use relative paths
- ✅ Extension-less (no `.md`)
- ✅ Kebab-case path components
- ✅ Works with most static site generators

### Internal Links (❌ Wrong)

```markdown
[Pricing](appendix/pricing.md)           # ❌ Has .md extension
[Pricing](/docs/haiku-docs/pricing.md)   # ❌ Absolute path
[Pricing](./pricing)                     # ❌ Unnecessary ./
```

### External Links

```markdown
[Anthropic API](https://www.anthropic.com/api)  # ✅ Full URL with https://
```

---

## Pricing References

### ✅ Correct: Link to Centralized Pricing

```markdown
The orchestrated approach costs approximately $0.055,
representing ≈81% savings compared to the naive approach.
See [Pricing](appendix/pricing) for detailed calculations.
```

```markdown
Claude Sonnet costs $3/$15 per million tokens.
For current pricing, see [Pricing](appendix/pricing).
```

### ❌ Wrong: Hardcoded Prices

```markdown
Using Haiku at $0.80 per million tokens...  # ❌ Hardcoded price
```

```markdown
The API costs $3 for input...  # ❌ No reference to pricing doc
```

### Why?

- Pricing changes quarterly
- Centralized updates prevent documentation drift
- Single source of truth: `docs/haiku-docs/appendix/pricing.md`

### When to Update Pricing

1. Check quarterly (every 3 months)
2. Update `docs/haiku-docs/appendix/pricing.md`
3. Update `docs/haiku-docs/architecture/token-economics.md`
4. Update `lastUpdated` field in both files
5. All other docs automatically reference current pricing

---

## ASCII Diagrams

Diagrams must be **40 characters or less** in width.

### ✅ Correct Diagram (40 chars)

```
┌──────────────┐
│ User Request │
└──────────────┘
       │
       ▼
┌──────────────┐
│ Opus: Plan   │
└──────────────┘
```

### ❌ Wrong Diagram (too wide)

```
┌────────────────────────────────────────────────┐
│ This diagram is way too wide and will fail     │
└────────────────────────────────────────────────┘
```

### Why 40 Characters?

- Mobile readability
- Terminal viewing
- Side-by-side comparisons
- See [Readability Research](three-pillars/pillar-1/400px-width-math) for details

### Checking Diagram Width

```bash
./scripts/diagram-width-check.sh
```

---

## Validation

### Before Committing

Run both linting scripts:

```bash
# Check document structure
node scripts/docs-lint.js

# Check diagram widths
./scripts/diagram-width-check.sh
```

### What the Linter Checks

`docs-lint.js` validates:

1. ✅ Front matter presence (`---` on first line)
2. ✅ Breadcrumb path (`> **Path:**`)
3. ✅ Validation badge (`> **Validation:**`)
4. ✅ Related footer with all three sections
5. ✅ Link format (no `.md` extensions)
6. ✅ No hardcoded `$0.80` pricing

### Fixing Validation Errors

**Error: "Missing front matter"**
```markdown
# Add this to the start of the file:
---
id: my-doc
title: My Document
models: [haiku]
summary: false
readTime: 10m
---
```

**Error: "Missing breadcrumb"**
```markdown
# Add after the title:
> **Path:** Home › Section › Document
```

**Error: "Missing validation badge"**
```markdown
# Add after the breadcrumb:
> **Validation:** ✓ Passed docs-lint.js • ✓ Width ≤40 chars
```

**Error: "Missing Related footer"**
```markdown
# Add before the end of the file:
---

**Related**

- [Next: Next Document](next-doc)
- [See also: Related Doc](related-doc)
- [Back: Parent](../)
```

**Error: "Contains .md extension in link"**
```markdown
# Wrong:
[Link](other-doc.md)

# Right:
[Link](other-doc)
```

**Error: "Contains deprecated rate $0.80"**
```markdown
# Wrong:
The cost is $0.80 per request

# Right:
The cost is approximately $0.055 per request.
See [Pricing](appendix/pricing) for details.
```

---

## Common Mistakes

### 1. Forgetting Front Matter

```markdown
❌ # My Document

Content here...
```

```markdown
✅ ---
id: my-document
title: My Document
models: [haiku]
summary: false
readTime: 10m
---

# My Document

Content here...
```

### 2. Using .md Extensions

```markdown
❌ [See the guide](./guide.md)
✅ [See the guide](guide)
```

### 3. Hardcoding Prices

```markdown
❌ Haiku costs $1 per million input tokens.
✅ Haiku costs $1 per million input tokens (see [Pricing](appendix/pricing)).
```

### 4. Wide Diagrams

```markdown
❌ ┌────────────────────────────────────────────────────────┐
✅ ┌──────────────┐
```

### 5. Incomplete Related Section

```markdown
❌ **Related**
- [Next: Something](something)

✅ **Related**
- [Next: Something](something)
- [See also: Other](other)
- [Back: Parent](../)
```

### 6. Wrong Breadcrumb Format

```markdown
❌ > Path: Home > Section > Document
❌ > **Path**: Home / Section / Document
✅ > **Path:** Home › Section › Document
```

---

## Quick Checklist

Before submitting a documentation PR:

- [ ] File has YAML front matter with all required fields
- [ ] Breadcrumb path is correct and uses ›
- [ ] Validation badge is present
- [ ] Related footer has all three sections (Next, See also, Back)
- [ ] All internal links are extension-less (no .md)
- [ ] No hardcoded prices (reference pricing.md instead)
- [ ] ASCII diagrams are ≤40 characters wide
- [ ] `node scripts/docs-lint.js` passes
- [ ] `./scripts/diagram-width-check.sh` passes

---

## Getting Help

- **Linting errors?** See "Fixing Validation Errors" section above
- **Structure questions?** Look at existing files in `docs/haiku-docs/` as examples
- **Pricing updates?** See [Pricing](appendix/pricing) for the current values
- **Not sure?** Ask in PR review or create a draft PR

---

## Examples

### Minimal Valid Document

```markdown
---
id: example
title: Example Document
models: [haiku]
summary: false
readTime: 5m
---

# Example Document

> **Path:** Home › Examples › Example Document
> **Validation:** ✓ Passed docs-lint.js

This is a minimal valid document following all conventions.

## Content

Your content here...

---

**Related**

- [Next: Another Example](another-example)
- [See also: Reference](../reference)
- [Back: Examples](../)
```

### Summary vs Detail Pattern

Many docs have parallel summary/detail versions:

**pillar-1-summary.md:**
```yaml
---
id: pillar-1-summary
title: Pillar 1: Column Format
summary: true        # This is a summary
readTime: 5m
---
```

**pillar-1-detail.md:**
```yaml
---
id: pillar-1-detail
title: Pillar 1: Column Format (Detailed)
summary: false       # This is detailed
readTime: 45m
---
```

---

## Philosophy

These conventions exist to:

1. **Prevent drift**: Centralized pricing means one update fixes everywhere
2. **Improve navigation**: Consistent structure helps readers find information
3. **Enable automation**: Linting catches errors before they reach users
4. **Support maintainability**: Future contributors know the patterns
5. **Enhance accessibility**: Mobile-friendly diagrams, clear paths, time estimates

Following these guidelines makes the documentation better for everyone.

---

**Related**

- [Pricing Documentation](docs/haiku-docs/appendix/pricing.md)
- [Linting Scripts](scripts/)
- [PR Review Guidelines](PR_REVIEW_IMPROVEMENTS.md)
