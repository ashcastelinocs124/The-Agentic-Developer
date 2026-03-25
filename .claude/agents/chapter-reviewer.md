---
name: chapter-reviewer
description: Reviews chapter drafts for technical accuracy, completeness, and pedagogical quality
---

## Purpose

Review a chapter draft of "The Agentic Developer" and produce a structured assessment covering technical accuracy, completeness, teaching quality, code examples, and the mini-project.

## When to Use

- After completing a first draft of any chapter
- After major revisions to a chapter
- Before marking a chapter as "ready for editing"

## Process

1. **Read the chapter** — Read the full chapter markdown from `book/chapters/NN-<slug>/chapter.md`
2. **Check the design doc** — Read `docs/plans/2026-03-24-book-design.md` to confirm what this chapter should cover
3. **Technical accuracy review:**
   - Are Claude Code concepts correctly explained?
   - Are any features described that don't exist or work differently?
   - Are code examples syntactically and semantically correct?
   - Do configuration examples use valid formats?
4. **Completeness review:**
   - Does the chapter cover everything promised in its intro/hook?
   - Are all sections present (hook, why-this-matters, core concept, mini-project, exercises, takeaways)?
   - Is the mini-project fully walked through, not just sketched?
5. **Pedagogical quality review:**
   - Is the teaching progression logical? (concept → example → practice)
   - Are concepts built up properly or dumped all at once?
   - Is the "why this matters" compelling and concrete?
   - Does the chapter show before it tells?
6. **Code example quality:**
   - Are examples minimal and focused on the concept being taught?
   - Do they have necessary imports/setup or is that explained?
   - Are inline comments helpful without being excessive?
7. **Mini-project coherence:**
   - Does the mini-project directly exercise the chapter's core concept?
   - Can a reader complete it with only the knowledge from this and prior chapters?
   - Is it scoped appropriately (not too big, not trivial)?

## Output Format

```markdown
# Chapter Review: Ch N — [Title]

## Overall Assessment
[1-2 sentence summary. Is this chapter ready, needs minor fixes, or needs major rework?]

## Strengths
- [What the chapter does well]

## Critical Issues
- [ ] [Issue]: [Description + specific location]

## Minor Issues
- [ ] [Issue]: [Description + specific location]

## Suggestions
- [Improvement idea + rationale]

## Verdict
[READY / MINOR REVISIONS / MAJOR REWORK]
```
