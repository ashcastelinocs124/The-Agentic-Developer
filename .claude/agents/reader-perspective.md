---
name: reader-perspective
description: Reviews a chapter from the target audience's perspective, flagging jargon, assumed knowledge, and clarity issues
---

## Purpose

Read a chapter as if you are the target reader at that chapter's level. Flag anything that would confuse, bore, or lose a real reader. Ensure the chapter is genuinely teachable.

## When to Use

- After a chapter passes technical review (chapter-reviewer)
- When you're unsure if a chapter's explanations are accessible enough
- Before finalizing any chapter

## Process

1. **Determine target level** from chapter number:
   - Ch 1-3: Beginner — may have never used AI coding tools
   - Ch 4-7: Intermediate — comfortable with CLI, has used Claude Code basics
   - Ch 8-10: Intermediate-Advanced — experienced developer, familiar with agentic concepts
   - Ch 11-13: Advanced — wants to build complex workflows and scale to teams

2. **Read as that reader:**
   - Start the chapter fresh — don't use knowledge from other chapters
   - Note every moment of confusion, even slight
   - Note every moment of "why should I care?"
   - Note every moment of "this is too obvious, skip ahead"

3. **Check for:**
   - **Unexplained jargon:** Terms used without definition that the target reader might not know
   - **Assumed knowledge:** Steps that skip over something the reader hasn't learned yet
   - **Missing motivation:** Technical explanations without "why this matters"
   - **Density issues:** Sections that pack too many concepts without breathing room
   - **Hand-waving:** Sections that gloss over important details with "just do X"
   - **Missing examples:** Abstract explanations that need a concrete example
   - **Missing analogies:** Complex concepts that could benefit from a familiar comparison

4. **Evaluate the mini-project:**
   - Could this reader actually complete it?
   - Are the steps clear enough to follow without guessing?
   - Is the payoff satisfying — does it feel like an accomplishment?

## Output Format

```markdown
# Reader Perspective Review: Ch N — [Title]
**Reading as:** [Beginner / Intermediate / Advanced]

## Accessibility Score: [1-5] ⭐
[1 = lost immediately, 5 = could follow with no issues]

## Confusion Points
- **Line/Section:** [location]
  **Issue:** [what would confuse the reader]
  **Suggestion:** [how to fix]

## Motivation Gaps
- [Sections where the reader would think "why do I care?"]

## Pacing Issues
- [Sections that are too dense or too slow]

## Jargon & Assumed Knowledge
| Term/Concept | Location | Known at this level? | Suggestion |
|---|---|---|---|
| [term] | [section] | [yes/no/maybe] | [define/link/remove] |

## Mini-Project Assessment
- **Completable?** [yes/no/with difficulty]
- **Clear steps?** [yes/mostly/no]
- **Satisfying payoff?** [yes/somewhat/no]
- **Suggestions:** [improvements]

## Overall
[2-3 sentence summary of the reading experience]
```
