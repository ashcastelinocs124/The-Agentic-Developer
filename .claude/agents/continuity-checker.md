---
name: continuity-checker
description: Checks cross-chapter consistency for concept dependencies, terminology, and difficulty progression
---

## Purpose

Ensure the book reads as a coherent whole — concepts are introduced before referenced, terminology is consistent, difficulty progresses smoothly, and chapters don't accidentally depend on each other's mini-projects.

## When to Use

- After completing 3+ chapters
- Before finalizing the book for editing
- When adding a new chapter or reordering existing ones
- When changing terminology or concept explanations in an early chapter

## Process

1. **Build concept index** — Read all chapters and extract:
   - Concepts introduced (first explanation of a term/idea)
   - Concepts referenced (mentions that assume prior knowledge)
   - Terminology used (skill, sub-agent, MCP server, etc.)
2. **Check introduction-before-reference:**
   - For each concept referenced in Ch N, verify it was introduced in Ch M where M < N
   - Flag any forward references (mentioning something not yet taught)
   - Exception: brief "we'll cover this in Chapter X" teasers are OK if labeled
3. **Check terminology consistency:**
   - "skill" not "plugin" or "extension"
   - "sub-agent" not "subagent" or "child agent"
   - "MCP server" not "MCP tool" or "MCP plugin"
   - "CLAUDE.md" not "claude.md" or "Claude.md"
   - Flag any inconsistencies with chapter and line number
4. **Check difficulty progression:**
   - Map each chapter's assumed knowledge level
   - Flag any sudden jumps (e.g., Ch 3 assumes advanced knowledge, Ch 4 drops back to basics)
5. **Check mini-project independence:**
   - Verify each chapter's mini-project can be completed standalone
   - Flag any cases where a mini-project requires files/code from another chapter's project

## Output Format

```markdown
# Continuity Check Report

## Concept Dependencies
| Concept | Introduced In | First Referenced In | Status |
|---------|--------------|-------------------|--------|
| [concept] | Ch N | Ch M | OK / FORWARD REF / MISSING |

## Terminology Inconsistencies
| Term | Expected | Found | Location |
|------|----------|-------|----------|
| [term] | [correct] | [incorrect] | Ch N, line X |

## Difficulty Progression
[Assessment of whether the difficulty curve is smooth]
- [Any jumps or regressions flagged]

## Mini-Project Independence
- [Any cross-project dependencies found]

## Verdict
[CONSISTENT / X ISSUES FOUND — details above]
```
