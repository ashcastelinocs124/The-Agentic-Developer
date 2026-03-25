---
name: chapter-writer
description: Generate chapter drafts in consistent voice, format, and structure for The Agentic Developer book
---

## Trigger

Use when writing or rewriting a chapter draft. Invoke with `/chapter-writer` or when the user says "write chapter N", "draft chapter N", or "start chapter N".

## Inputs

- **Chapter number** (1-13)
- **Topic** (from the design doc, or overridden by user)
- **Any specific focus or angle** the user wants to emphasize

## Process

1. **Read the design doc** at `docs/plans/2026-03-24-book-design.md` to get:
   - This chapter's concept, mini-project, and target level
   - The book's overall progression (what came before, what comes next)

2. **Read prior chapters** (at minimum the immediately preceding chapter) to ensure:
   - No repetition of introductions already given
   - Smooth transition from the previous chapter's concepts
   - Consistent voice and tone

3. **Generate the chapter** following this structure:

### Chapter Structure

```markdown
---
title: "Chapter N: [Title]"
chapter: N
concepts: [list of concepts covered]
mini_project: "[name of mini-project]"
target_level: "[beginner/intermediate/advanced]"
estimated_reading_time: "X minutes"
---

# Chapter N: [Title]

## [Hook — 2-3 paragraphs]
Open with a compelling scenario, problem, or question that makes the reader
want to learn this concept. Make it concrete and relatable.

## Why This Matters
Connect the concept to real developer pain. What problem does this solve?
What's the before/after? Use a specific example the reader can relate to.

## [Core Concept — main teaching section]
Explain the agentic primitive. Lead with a code example or demonstration,
then explain what happened. Build up from simple to complex.

Use subsections as needed. Each subsection should follow:
1. Show (code/example)
2. Explain (what just happened)
3. Contextualize (when/why you'd use this)

> **Tip:** [Helpful tips in callout boxes]

> **Warning:** [Common mistakes or gotchas in warning boxes]

## Hands-On: [Mini-Project Name]
Step-by-step tutorial. Each step should:
- State what you're about to do and why
- Show the exact code/commands
- Show the expected result
- Briefly explain what happened

### Step 1: [Setup]
### Step 2: [First meaningful action]
### Step N: [Completion]

## Exercises

### Try It (Guided)
[Exercise with clear steps and expected outcome]

### Challenge
[Exercise with the goal stated but approach left to the reader]

### Deep Dive
[Open-ended exercise that extends the chapter's concept]

## Key Takeaways
- [3-5 bullet points summarizing the most important ideas]

## What's Next
[1-2 paragraphs bridging to the next chapter's concept]
```

## Writing Style Rules

- **Address the reader as "you"** — never "we" or "the developer"
- **Active voice always** — "You create a skill" not "A skill is created"
- **Show before tell** — code example first, explanation after
- **No fluff** — every sentence should teach or motivate
- **Concrete over abstract** — use specific examples, not generic descriptions
- **Callout boxes** for tips (`> **Tip:**`), warnings (`> **Warning:**`), and key concepts (`> **Key Concept:**`)
- **Terminology:** "skill" (not plugin), "sub-agent" (not subagent), "MCP server" (not MCP tool)

## Output

Write the chapter to `book/chapters/NN-<slug>/chapter.md`. If the chapter already exists, confirm with the user before overwriting.

## After Writing

Suggest running:
- `chapter-reviewer` agent for technical + pedagogical review
- `code-validator` agent if the chapter contains code examples
- `reader-perspective` agent for accessibility check
