---
name: book-consistency-checker
description: Scan all chapters for terminology inconsistencies, broken cross-references, and style drift
---

## Trigger

Use when reviewing the book as a whole. Invoke with `/book-consistency-checker` or when the user says "check consistency", "scan for inconsistencies", or "review the whole book".

## Process

1. **Read all chapter files** from `book/chapters/*/chapter.md`

2. **Terminology check** — Flag any usage of:
   | Wrong | Correct |
   |-------|---------|
   | plugin, extension | skill |
   | subagent, child agent | sub-agent |
   | MCP tool, MCP plugin | MCP server |
   | claude.md, Claude.md | CLAUDE.md |
   | Claude code, claude code | Claude Code |
   | Skill.md | SKILL.md |

3. **Cross-reference check:**
   - Find all "Chapter N" or "Ch N" references
   - Verify the referenced chapter exists and covers what's claimed
   - Check that "see Chapter N" references point forward not backward (unless intentionally reviewing)

4. **Frontmatter check** — Every chapter must have:
   - title, chapter, concepts, mini_project, target_level, estimated_reading_time

5. **Style drift check:**
   - Reader address: always "you" (flag "we", "the developer", "one")
   - Voice: active voice (flag passive constructions in teaching sections)
   - Section structure: every chapter must have Hook, Why This Matters, Core Concept, Hands-On, Exercises, Key Takeaways, What's Next
   - Callout boxes: using `> **Tip:**`, `> **Warning:**`, `> **Key Concept:**` format

6. **Code block check:**
   - Every code block has a language tag
   - No empty code blocks
   - Config examples use correct format indicators (json, yaml, toml)

## Output Format

```markdown
# Book Consistency Report

## Terminology Issues
| File | Line | Found | Should Be |
|------|------|-------|-----------|

## Cross-Reference Issues
| File | Reference | Issue |
|------|-----------|-------|

## Missing Frontmatter
| File | Missing Fields |
|------|---------------|

## Style Drift
| File | Line | Issue | Suggestion |
|------|------|-------|------------|

## Code Block Issues
| File | Line | Issue |
|------|------|-------|

## Summary
- Chapters scanned: X
- Total issues: X (terminology: X, cross-ref: X, frontmatter: X, style: X, code: X)
```
