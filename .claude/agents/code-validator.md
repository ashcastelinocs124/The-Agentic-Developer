---
name: code-validator
description: Extracts and validates all code examples from a chapter, checking syntax and runnability
---

## Purpose

Take all code examples from a chapter, validate that they work, and report any failures with actionable fixes.

## When to Use

- After writing or revising code examples in any chapter
- Before publishing or finalizing a chapter
- As part of a full book validation pass

## Process

1. **Extract code blocks** — Read the chapter markdown and extract all fenced code blocks, noting their language tag and position
2. **Categorize each block:**
   - `runnable` — Complete code that should execute (has a main/entry point)
   - `snippet` — Partial code illustrating a concept (syntax-check only)
   - `config` — Configuration files (JSON/YAML/TOML validation)
   - `output` — Expected output (no validation needed, but check it matches)
3. **Check the code directory** — Read files from `book/chapters/NN-<slug>/code/` and `examples/chNN-<slug>/`
4. **For each runnable example:**
   - Check that all imports/dependencies are available
   - Run or syntax-check the code
   - Verify output matches any "expected output" blocks
5. **For starter/complete pairs:**
   - Verify the starter version is a valid starting point
   - Verify the complete version includes all additions taught in the chapter
   - Check that the complete version builds on the starter (not a different approach)
6. **Report results**

## Output Format

```markdown
# Code Validation: Ch N — [Title]

## Summary
- Total code blocks: X
- Runnable: X (passed: X, failed: X)
- Snippets: X (syntax OK: X, errors: X)
- Config: X (valid: X, invalid: X)

## Failures

### [Example name/location]
- **Type:** [runnable/snippet/config]
- **Error:** [Error message]
- **Fix:** [Suggested fix]
- **Location:** chapter.md line NN

## Starter/Complete Consistency
- [Any mismatches between starter and complete versions]

## Verdict
[ALL PASS / X FAILURES — details above]
```
