---
name: code-example-generator
description: Generate working, tested code examples for chapter mini-projects with starter and complete versions
---

## Trigger

Use when creating code examples for any chapter. Invoke with `/code-example-generator` or when the user says "generate examples for chapter N", "write the code for chapter N", or "create the mini-project code".

## Inputs

- **Chapter number** (1-13)
- **Example description** (what the code should demonstrate)
- **Language/framework** (if not obvious from the chapter)

## Process

1. **Read the chapter** at `book/chapters/NN-<slug>/chapter.md` to understand:
   - What concept the code should illustrate
   - What the mini-project is
   - What the reader has learned so far

2. **Generate two versions:**

### Starter Version
The code the reader begins with. It should:
- Be a valid, runnable starting point
- Have clear `// TODO` or `# TODO` comments where the reader will add code
- Include all boilerplate/setup so the reader focuses on the concept, not scaffolding
- Have a README with setup instructions

### Complete Version
What the reader should end up with. It should:
- Include everything from the starter plus all additions taught in the chapter
- Be fully runnable with no TODOs remaining
- Have inline comments on key lines explaining what they do and why
- Produce clear, visible output so the reader can verify it works

3. **Generate supporting files:**
   - `README.md` — Setup instructions, dependencies, how to run
   - `package.json` / `requirements.txt` / equivalent — Dependencies
   - Test file(s) if the example is testable

4. **Validate:**
   - Syntax-check all generated code
   - Verify imports/dependencies exist
   - Run if possible, or at minimum ensure it parses

## Output Structure

```
book/chapters/NN-<slug>/code/
├── starter/
│   ├── README.md
│   ├── [source files with TODOs]
│   └── [dependency file]
├── complete/
│   ├── README.md
│   ├── [source files, fully implemented]
│   └── [dependency file]
└── tests/
    └── [test files]
```

Also copy/mirror the complete version to `examples/chNN-<slug>/` as the standalone runnable example.

## Code Style Rules

- **Minimal** — Only the code needed to illustrate the concept. No extra features.
- **Commented** — Inline comments on non-obvious lines. Not every line.
- **Real** — Use realistic names and data, not `foo`/`bar`/`example`
- **Self-contained** — Each example should run with only its declared dependencies
- **Current** — Use the latest stable APIs and syntax for the language/framework

## After Generating

Suggest running the `code-validator` agent to verify all examples work.
