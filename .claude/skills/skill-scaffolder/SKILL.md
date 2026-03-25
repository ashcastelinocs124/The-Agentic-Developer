---
name: skill-scaffolder
description: Scaffolds complete SKILL.md files for reader mini-projects in Chapters 4 and 11, generating both starter and full-featured versions with educational annotations.
---

# Skill Scaffolder

Generate production-quality SKILL.md files for the reader's own mini-projects. This skill is the backbone of Chapter 4 (Skills) and Chapter 11 (Agent Pipelines), where readers learn to create reusable agentic expertise. It produces two versions of every skill -- a minimal starter that teaches structure, and a full-featured version that demonstrates best practices -- with inline educational commentary explaining every section.

## Trigger Conditions

Activate this skill when:
- The user says "scaffold a skill", "create a SKILL.md", or "generate a skill template"
- The user is working on Chapter 4 or Chapter 11 exercises
- The user provides a skill name and domain/framework target
- The user asks "how do I write a skill for X?"
- The user wants to convert a manual workflow into a reusable skill

## Required Inputs

| Input | Required | Description | Example |
|-------|----------|-------------|---------|
| `skill_name` | Yes | Kebab-case name for the skill | `api-endpoint-generator` |
| `description` | Yes | One-line purpose statement | "Generates REST API endpoints with validation and tests" |
| `framework_or_domain` | Yes | Target tech stack or problem domain | `Express.js`, `React`, `data-pipeline`, `CLI tool` |
| `trigger_phrases` | No | Custom trigger phrases (defaults generated if omitted) | `"create endpoint", "add route", "new API"` |
| `complexity` | No | `starter` / `full` / `both` (default: `both`) | `both` |

## Process

### Step 1: Gather Context

Before generating, collect these details from the user (ask if not provided):

1. **What problem does this skill solve?** -- The repetitive task it eliminates.
2. **What inputs does it need?** -- Parameters the skill requires each time it runs.
3. **What does it produce?** -- Files, code, configuration, or documentation.
4. **What conventions should it enforce?** -- Naming, structure, patterns.
5. **What mistakes should it prevent?** -- Common errors the skill guards against.

### Step 2: Generate the Starter Version

Create a minimal but functional SKILL.md that teaches the reader the anatomy of a skill. This version includes only the essential sections with educational comments explaining WHY each section exists.

**Starter template structure:**

```markdown
---
name: {{skill_name}}
description: {{description}}
---

# {{Skill Name (Title Case)}}

<!-- EDUCATIONAL NOTE: The frontmatter above (between ---) is how Claude Code
     identifies and indexes this skill. The `name` must be unique across your
     project's skills. The `description` is what appears when skills are listed. -->

## Purpose

{{One paragraph explaining what this skill does and why it exists.}}

<!-- EDUCATIONAL NOTE: The Purpose section answers "why would I invoke this?"
     Keep it concrete -- describe the pain point this skill eliminates. -->

## Trigger

Activate when the user says: {{trigger phrases}}

<!-- EDUCATIONAL NOTE: Triggers tell Claude Code WHEN to activate this skill.
     Be specific -- vague triggers cause false activations. Use exact phrases
     the user would naturally say. -->

## Inputs

- `{{input_1}}` (required): {{description}}
- `{{input_2}}` (optional): {{description, default value}}

<!-- EDUCATIONAL NOTE: Inputs are the parameters your skill needs each time
     it runs. Mark required vs optional clearly. Provide defaults for optional
     inputs so the skill works with minimal user effort. -->

## Process

1. {{Step 1 -- what to do first}}
2. {{Step 2 -- the core transformation}}
3. {{Step 3 -- output and verification}}

<!-- EDUCATIONAL NOTE: The Process section is the skill's algorithm. Each step
     should be a clear, atomic instruction. Claude Code follows these literally,
     so be precise. Number them -- order matters. -->

## Output

{{Describe what files/code/config the skill produces.}}

<!-- EDUCATIONAL NOTE: Always describe the expected output explicitly.
     This helps Claude Code verify it completed the skill correctly. -->
```

### Step 3: Generate the Full-Featured Version

Expand the starter into a production-quality skill with all advanced sections. This version demonstrates the patterns used in real-world agentic workflows.

**Full template structure:**

```markdown
---
name: {{skill_name}}
description: {{description}}
---

# {{Skill Name (Title Case)}}

## Purpose

{{Detailed explanation of what this skill does, the problem it solves, and the
value it provides. Include the "before/after" contrast -- what manual work
looked like vs what happens now.}}

## Trigger Conditions

Activate this skill when:
- {{Exact trigger phrase 1}}
- {{Exact trigger phrase 2}}
- {{Contextual condition, e.g., "working in a directory with package.json"}}
- {{Negative condition, e.g., "Do NOT activate for existing file modifications"}}

## Required Inputs

| Input | Required | Type | Default | Description |
|-------|----------|------|---------|-------------|
| `{{input_1}}` | Yes | string | -- | {{description}} |
| `{{input_2}}` | No | string | `{{default}}` | {{description}} |
| `{{input_3}}` | No | boolean | `false` | {{description}} |

## Pre-Conditions

Before running, verify:
- [ ] {{Precondition 1 -- e.g., required files exist}}
- [ ] {{Precondition 2 -- e.g., dependencies are installed}}
- [ ] {{Precondition 3 -- e.g., no conflicting files}}

If any pre-condition fails, stop and inform the user what needs to be fixed.

## Process

### Phase 1: Analysis
1. {{Read existing code/config to understand context}}
2. {{Identify naming conventions, patterns in use}}
3. {{Check for conflicts or duplicates}}

### Phase 2: Generation
4. {{Generate the primary output (files, code, config)}}
5. {{Apply project conventions (naming, structure, formatting)}}
6. {{Add inline documentation and comments}}

### Phase 3: Integration
7. {{Wire up the generated code to existing systems}}
8. {{Update any indexes, registries, or import maps}}
9. {{Generate or update tests}}

### Phase 4: Verification
10. {{Run linting/formatting on generated files}}
11. {{Verify the generated code compiles/parses}}
12. {{Present a summary of what was created}}

## Output Specification

### Files Created
| File | Purpose |
|------|---------|
| `{{path/to/file1}}` | {{what this file does}} |
| `{{path/to/file2}}` | {{what this file does}} |

### Success Criteria
- [ ] All generated files are syntactically valid
- [ ] Generated code follows project conventions
- [ ] No existing files were overwritten without confirmation
- [ ] Tests pass (if generated)

## Error Handling

| Error Condition | Response |
|----------------|----------|
| Input validation fails | List missing/invalid inputs, ask user to correct |
| Conflicting file exists | Show diff, ask user whether to overwrite or rename |
| Dependency not installed | Provide install command, pause until resolved |
| Template rendering fails | Fall back to inline generation, explain what happened |

## Examples

### Example 1: {{Simple use case}}
**User says:** "{{exact user prompt}}"
**Skill produces:**
- {{File 1 with brief description}}
- {{File 2 with brief description}}

### Example 2: {{Complex use case}}
**User says:** "{{exact user prompt}}"
**Skill produces:**
- {{File 1 with brief description}}
- {{File 2 with brief description}}
- {{File 3 with brief description}}

## Conventions Enforced

- {{Convention 1 -- e.g., all skill names are kebab-case}}
- {{Convention 2 -- e.g., descriptions are one sentence, no period}}
- {{Convention 3 -- e.g., triggers use natural language, not commands}}

## Anti-Patterns to Avoid

- **Vague triggers:** "Do stuff" -- triggers must be specific and unambiguous.
- **Missing defaults:** Every optional input needs a sensible default.
- **Monolithic process:** Break steps into phases; never have a single "do everything" step.
- **No verification:** Always include a verification phase that confirms the output is correct.
```

### Step 4: Deliver with Educational Context

When presenting the generated SKILL.md files to the reader:

1. **Show the starter version first.** Explain it is the minimum viable skill -- everything a skill needs to function.
2. **Walk through each section.** For each section, explain:
   - What it does
   - Why it is necessary
   - What happens if you skip it
3. **Show the full version second.** Highlight the additional sections and explain how they make the skill robust:
   - Pre-conditions prevent runtime failures
   - Phased process enables partial recovery
   - Error handling makes the skill self-correcting
   - Examples serve as both documentation and test cases
4. **Challenge the reader.** Suggest one modification they can make to practice (e.g., "Add a new trigger condition" or "Add an anti-pattern you have encountered").

### Step 5: Write the Files

Save the generated SKILL.md files to the appropriate location:

- **If scaffolding for the reader's project:** Write to `<project-root>/.claude/skills/{{skill_name}}/SKILL.md`
- **If generating for the book's examples:** Write to `examples/ch04-custom-skill/.claude/skills/{{skill_name}}/SKILL.md`

Confirm the file was written and display the full path.

## Real-World Examples

### Example A: Generating a "component-generator" skill for a React project

**User says:** "Scaffold a skill called component-generator for React. It should create functional components with TypeScript, CSS modules, and a test file."

**Skill produces (starter):**
```
.claude/skills/component-generator/SKILL.md  (minimal, ~30 lines)
```

**Skill produces (full):**
```
.claude/skills/component-generator/SKILL.md  (complete, ~120 lines)
```

### Example B: Generating an "api-route-builder" skill for Express.js

**User says:** "Create a skill that scaffolds Express.js API routes with input validation, error handling, and integration tests."

**Skill produces both versions** with Express-specific conventions: router file structure, Joi/Zod validation schemas, supertest-based test templates, and automatic route registration.

### Example C: Generating a "pipeline-stage" skill for Chapter 11

**User says:** "I need a skill for creating new stages in my agent pipeline. Each stage has an input schema, a processing function, and an output schema."

**Skill produces both versions** with pipeline-specific sections: stage ordering, input/output contracts, retry configuration, and inter-stage data passing.

## Quality Checklist

Before delivering any generated SKILL.md, verify:

- [ ] Frontmatter has valid `name` (kebab-case) and `description` (one line)
- [ ] At least 3 trigger conditions are defined
- [ ] All required inputs are listed with types and descriptions
- [ ] Process steps are numbered and atomic (one action per step)
- [ ] Output specification lists all files that will be created
- [ ] At least one concrete example is included
- [ ] Educational comments are present in the starter version
- [ ] No placeholder text remains (all `{{}}` tokens are replaced)
