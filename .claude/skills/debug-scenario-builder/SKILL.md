---
name: debug-scenario-builder
description: Create intentionally broken codebases with planted bugs for Chapter 8 debugging exercises
---

## Trigger

Use when building debugging exercises for Chapter 8. Invoke with `/debug-scenario-builder` or when the user says "create a debug scenario", "plant some bugs", or "build a broken codebase".

## Inputs

- **Difficulty level:** easy / medium / hard
- **Bug categories** (one or more):
  - `logic` — Incorrect conditions, off-by-one, wrong variable
  - `async` — Race conditions, missing awaits, callback hell
  - `dependency` — Wrong version, missing package, incompatible APIs
  - `config` — Wrong env vars, incorrect file paths, bad settings
  - `type` — Type mismatches, null/undefined, wrong data shape
- **Language/framework** (default: Node.js/TypeScript)
- **Number of bugs** to plant (default: 3)

## Process

1. **Design the scenario:**
   - Create a small but realistic application (50-150 lines of core logic)
   - The app should do something meaningful (API server, data processor, CLI tool)
   - It should *almost* work — most of it is correct

2. **Plant the bugs:**

   **Easy difficulty:**
   - Bugs are in obvious locations (main logic, not buried in helpers)
   - Error messages point toward the bug
   - No red herrings
   - 1-2 bugs

   **Medium difficulty:**
   - Bugs may be in helper functions or configuration
   - Error messages are somewhat misleading
   - 1 mild red herring (something that looks wrong but isn't)
   - 2-3 bugs

   **Hard difficulty:**
   - Bugs interact with each other (fixing one reveals another)
   - Error messages are misleading or absent (silent failures)
   - 2+ red herrings
   - 3-4 bugs
   - At least one bug requires understanding the system as a whole, not just one file

3. **Generate the files:**

### Broken Codebase
```
examples/ch08-debug-scenarios/<scenario-name>/
├── README.md          — Setup instructions + "this app should do X but it's broken"
├── src/               — Source code with planted bugs
├── package.json       — Dependencies
└── tests/             — Tests that FAIL (proving the bugs exist)
```

### Answer Key (separate, hidden from reader initially)
```
examples/ch08-debug-scenarios/<scenario-name>/.answer-key/
├── bugs.md            — Location, explanation, and fix for each bug
├── red-herrings.md    — What looks wrong but isn't, and why
├── debugging-path.md  — Recommended order to find bugs + reasoning process
└── fixed/             — The fully fixed codebase
```

4. **Verify:**
   - The broken version fails in the expected ways
   - The fixed version passes all tests
   - Each bug is independently fixable
   - The debugging-path.md describes a realistic agentic debugging process

## Bug Planting Rules

- **Bugs must be realistic** — things a real developer would accidentally write
- **No syntax errors** — the code must parse and start running
- **Bugs should be findable through systematic investigation** — not random guessing
- **Each bug should teach something** about the debugging process
- **The broken app should start** — it fails during operation, not at startup (unless that's the lesson)

## Output

Write the scenario to `examples/ch08-debug-scenarios/<scenario-name>/` and confirm:
- Broken version fails as expected
- Fixed version passes all tests
- Answer key is complete
