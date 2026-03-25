---
title: "Chapter 1: What Is Agentic Coding?"
chapter: 1
concepts: [agentic coding, the agent loop, tool use, autonomous execution, human-in-the-loop]
mini_project: "Your First Agentic Task"
target_level: "beginner"
estimated_reading_time: "25 minutes"
---

# Chapter 1: What Is Agentic Coding?

## You're Still Writing Every Line by Hand

It's 11 PM. You're three hours into a feature that should have taken one. You've got eight browser tabs open — Stack Overflow, the framework docs, a GitHub issue from 2023 that *almost* matches your problem. You copy a code snippet, paste it in, tweak it, run it, watch it fail. Fix the import. Run again. Wrong return type. Fix that. Run again. Now the tests break. You open the test file. You read the error. You scroll up. You scroll down. You go back to the browser.

This is how most software gets written in 2026. And it's wildly inefficient.

Not because you're bad at coding — you're doing exactly what the job requires: reading context, making decisions, executing changes, verifying results, and repeating. The problem is that you're doing all of it manually, even the parts that don't require your judgment.

What if you could describe what you wanted, and a system would read the code, plan the approach, make the changes, run the tests, read the errors, fix them, and keep going — only stopping when it needed your input on an actual decision?

That's agentic coding.

## Why This Matters

The shift from "AI-assisted coding" to "agentic coding" is the difference between a calculator and an employee.

A calculator does exactly what you tell it, one operation at a time. You type `2 + 2`, you get `4`. You type the next operation. If you make a typo, the calculator doesn't notice — it just gives you the wrong answer. This is how most developers use AI today: paste code into a chatbot, get a snippet back, paste it into your editor, see if it works.

An agent operates differently. You give it a goal. It figures out the steps. It executes them. When something goes wrong, it reads the error, reasons about what happened, adjusts its approach, and tries again. It uses tools — reading files, writing code, running commands, searching documentation — in a loop until the job is done or it hits something that requires your judgment.

Here's the concrete difference:

**AI-assisted** (chatbot style):
1. You ask: "Write me a function that parses CSV files"
2. AI responds with a code block
3. You paste it into your editor
4. You realize it doesn't handle your specific column format
5. You go back to the chat, explain the issue
6. AI gives you a new code block
7. You paste again, run tests, find another issue
8. Repeat

**Agentic** (agent style):
1. You say: "Add CSV parsing to the data ingestion pipeline. It should handle the format in sample-data.csv and pass the existing tests."
2. The agent reads your codebase to understand the pipeline
3. It reads sample-data.csv to understand the format
4. It writes the parsing function, fitting it into your existing architecture
5. It runs the tests
6. Two tests fail — it reads the errors, fixes the issues
7. Tests pass — it presents the result for your review

Same outcome. Radically different process. In the second version, you stayed focused on *what* you wanted. The agent handled the *how*.

## The Agent Loop

Every agentic coding system runs on the same fundamental cycle. Understanding this loop is the key to understanding everything in this book.

The diagram below is not a straight line — it's a **loop**. The agent cycles back from evaluation to reasoning until the job is done:

```
┌─────────────────────────────────────┐
│                                     │
│   Prompt (your request + context)   │
│                                     │
└──────────────┬──────────────────────┘
               │
               ▼
┌─────────────────────────────────────┐
│                                     │
│   Reasoning (what should I do?)     │
│                                     │
└──────────────┬──────────────────────┘
               │
               ▼
┌─────────────────────────────────────┐
│                                     │
│   Tool Use (read, write, run, etc.) │
│                                     │
└──────────────┬──────────────────────┘
               │
               ▼
┌─────────────────────────────────────┐
│                                     │
│   Result (what happened?)           │
│                                     │
└──────────────┬──────────────────────┘
               │
               ▼
┌─────────────────────────────────────┐
│                                     │
│   Evaluation (done? or keep going?) │──── Done → Present to user
│                                     │
└──────────────┬──────────────────────┘
               │
               │ Not done
               │
               └──────── Back to Reasoning
```

Let's break this down:

### 1. Prompt

The loop starts with your request plus the context surrounding it — your recent conversation history and any information the agent gathers as it works. The quality of this starting context dramatically affects everything that follows. In Chapter 2, you'll learn how to give the agent persistent context about your project so it doesn't start from zero every time.

### 2. Reasoning

The agent reads your prompt and its context, then decides what to do first. This isn't pattern matching or template filling — it's genuine planning. The agent might think: "The user wants CSV parsing added to the data pipeline. I should first read the existing pipeline code to understand the architecture, then look at the sample data to understand the format."

### 3. Tool Use

This is what separates an agent from a chatbot. Instead of just generating text, the agent *acts*. It has tools:

- **Read** — open and read files in your project
- **Write/Edit** — create or modify files
- **Bash** — run shell commands (tests, builds, linters, git, and more)
- **Glob** — find files by name or pattern (e.g., "find all TypeScript files")
- **Grep** — search code contents (e.g., "find every function that calls the database")

The agent picks the right tool for the current step and uses it. In our CSV example, it might first use Read to open the pipeline code, then Read again to examine the sample data.

### 4. Result

The tool returns a result — the contents of a file, the output of a command, a search result. The agent reads this result the same way you would. If it ran the tests and they failed, it reads the failure output to understand what went wrong.

### 5. Evaluation

After seeing the result, the agent decides: am I done, or do I need another loop? If the tests passed, it's done — it presents the result to you. If the tests failed, it goes back to reasoning: "Test X failed because the date column isn't being parsed correctly. I need to update the parse function to handle the date format."

This loop continues — sometimes 3 iterations, sometimes 30 — until the task is complete or the agent needs your input.

> **Key Concept:** The power of agentic coding isn't in any single step. It's in the loop. A chatbot gives you one shot at an answer. An agent iterates until the answer actually works in your codebase.

## The Five Qualities of Agentic Coding

Not every AI coding tool is agentic. Here's the checklist:

| Quality | What it means |
|---------|--------------|
| **Autonomy** | The agent decides its own next steps. You describe the goal, it determines the actions. |
| **Tool use** | The agent interacts with your real files, terminal, and test suite — not a disconnected sandbox. |
| **Iteration** | When something fails, the agent reads the error, adjusts, and retries. No copy-paste loops. |
| **Context awareness** | The agent reads your existing code and writes new code that matches your patterns. |
| **Human-in-the-loop** | You stay in control. The agent asks permission before dangerous operations and presents results for review. |

The last one is worth emphasizing: agentic doesn't mean fully autonomous. It means *autonomy within boundaries you set*. You can steer, correct, or stop the agent at any point.

## Claude Code: Your Agent

Throughout this book, you'll use Claude Code — a command-line interface (CLI) agent built by Anthropic. It runs in your terminal, inside your project directory, with direct access to your files and tools.

Here's what makes Claude Code specifically interesting for learning agentic development:

**It's transparent.** You can see every tool call the agent makes — every file it reads, every command it runs. There's no black box. This makes it an ideal learning environment because you can observe the agent loop in real time.

**It's extensible.** Claude Code has a rich extension system — you can teach it new abilities through skills, delegate work to sub-agents, connect it to external services, and automate actions with hooks. Each of these is a chapter in this book.

**It's configurable.** Through CLAUDE.md files, you teach the agent about your project, your preferences, and your constraints. The agent doesn't start from zero — it starts from the context you provide.

**It runs locally.** Your code stays on your machine. The agent operates in your terminal, with your permissions. You're not uploading your codebase to a web interface.

## Hands-On: Your First Agentic Task

Time to see the agent loop in action. You'll install Claude Code, give it a real task, and watch it work.

### Step 1: Install Claude Code

**Prerequisites:** You need Node.js version 18 or later. Check if you have it:

```bash
node --version
```

If you see `v18.x.x` or higher, you're good. If you get "command not found" or a version below 18, install Node.js from [nodejs.org](https://nodejs.org) first.

Now install Claude Code globally using npm (Node Package Manager — it comes bundled with Node.js):

```bash
npm install -g @anthropic-ai/claude-code
```

Verify the installation:

```bash
claude --version
```

You should see a version number. If you get "command not found," your npm global install directory may not be in your system's PATH (the list of directories your terminal searches for commands). Run `npm bin -g` to see where npm installed it, then add that directory to your PATH.

> **Tip:** If you're using nvm (Node Version Manager) or a similar tool to manage multiple Node.js versions, make sure you're on Node 18 or later before installing.

**Authentication:** The first time you run Claude Code, it will prompt you to log in with your Anthropic account. Follow the on-screen instructions — you'll either authenticate through your browser or provide an API key. You'll need an account at [anthropic.com](https://anthropic.com) before proceeding.

### Step 2: Create a Test Project

Create a small project for the agent to work with:

```bash
mkdir hello-agent && cd hello-agent
npm init -y
```

Now create a file called `math.js` with a deliberate bug. Open your editor and save the following:

```javascript
// math.js
function add(a, b) {
  return a - b; // Bug: subtracts instead of adding
}

function multiply(a, b) {
  return a * b;
}

module.exports = { add, multiply };
```

> **Note:** This code uses Node.js's CommonJS module syntax (`require`/`module.exports`). If you're more familiar with `import`/`export`, don't worry — the pattern is the same and the agent handles either style.

Next, create a file called `math.test.js`:

```javascript
// math.test.js
const { add, multiply } = require('./math');

console.log('Test 1: add(2, 3) should be 5');
const result1 = add(2, 3);
console.log(`  Result: ${result1} — ${result1 === 5 ? 'PASS' : 'FAIL'}`);

console.log('Test 2: multiply(4, 5) should be 20');
const result2 = multiply(4, 5);
console.log(`  Result: ${result2} — ${result2 === 20 ? 'PASS' : 'FAIL'}`);
```

Run the tests to confirm the bug exists:

```bash
node math.test.js
```

You should see:

```
Test 1: add(2, 3) should be 5
  Result: -1 — FAIL
Test 2: multiply(4, 5) should be 20
  Result: 20 — PASS
```

Good. Test 1 fails because `add` subtracts instead of adding. Now let's see how an agent handles this.

### Step 3: Let the Agent Fix It

Start Claude Code in your project directory:

```bash
claude
```

After a moment, you'll see Claude Code's interactive prompt — a `>` input area where you can type requests in plain English. Type:

```
The tests in math.test.js are failing. Find the bug and fix it.
```

Now watch what happens. The agent will:

1. **Read math.test.js** — to understand what the tests expect
2. **Run the tests** — to see the actual failure
3. **Read math.js** — to find the source of the bug
4. **Reason** — "The `add` function uses `-` instead of `+`"
5. **Edit math.js** — change `a - b` to `a + b`
6. **Run the tests again** — to verify the fix
7. **Present the result** — "Fixed the bug. The `add` function was subtracting instead of adding."

> **Key Concept:** You just watched the full agent loop: the agent read context, reasoned about the problem, used a tool to fix it, and verified the result. Every task in this book follows this same cycle.

### Step 4: Try a Harder Task

The bug fix was simple. Let's give the agent something that requires more iteration. Still in the same project, type:

```
Add a divide function to math.js that handles division by zero gracefully. Add tests for it in math.test.js. Make sure all tests pass.
```

This time, watch the agent work through multiple steps:

1. Read the existing code to understand the patterns
2. Add the `divide` function to `math.js`
3. Add test cases to `math.test.js` — including a division by zero test
4. Run the tests
5. If anything fails, read the error and fix it
6. Run the tests again until they all pass

The agent might take 3-5 iterations. Each one is the loop running again: reason → tool use → result → evaluate → repeat.

> **Key Concept:** Notice that you didn't tell the agent *how* to handle division by zero. You said "handle it gracefully" and let the agent decide the implementation. That's the difference between commanding and delegating.

### Step 5: Review What Happened

After the agent finishes, open `math.js` and `math.test.js` in your editor. Read the code the agent wrote. Ask yourself:

- Does the code match the patterns in your existing file?
- Is the division-by-zero handling reasonable?
- Are the test cases thorough?

If you'd do something differently, tell the agent. This is the human-in-the-loop part — you review, the agent revises.

## The Spectrum of Agentic Work

Not every task benefits from full agentic autonomy. Think of it as a spectrum:

**Quick questions** → Use the agent as a chatbot. "What does this regex do?" No tool use needed.

**Targeted edits** → One or two loop iterations. "Rename this function from `getData` to `fetchUserProfile` across the codebase." The agent searches, edits, done.

**Feature implementation** → Multiple loops. "Add pagination to the users endpoint." The agent reads the API, reads the database layer, writes the implementation, updates the tests, runs them, fixes failures.

**Complex debugging** → Many loops with branching investigation. "The checkout flow is broken in production but works locally." The agent reads logs, forms hypotheses, adds instrumentation, narrows the cause.

**Full workflows** → Chained agent actions across multiple concerns. "Take this spec document and implement it with tests, documentation, and a pull request." This is where the advanced techniques in later chapters come in — skills, sub-agents, and agent pipelines.

You'll work your way up this spectrum throughout the book. By the end, you'll be orchestrating agents that handle entire development workflows while you focus on architecture and product decisions.

## What Agentic Coding Is Not

Let's clear up some misconceptions:

**It's not "no-code."** You still need to understand code. The agent writes it, but you review it. You need to know if the code is correct, secure, and maintainable. Agentic coding makes you faster, not ignorant.

**It's not replacing developers.** It's changing what developers spend their time on. Less time typing boilerplate and chasing syntax errors. More time on architecture, design, and product decisions.

**It's not magic.** The agent makes mistakes. Sometimes it goes in circles. Sometimes it misunderstands your intent. The skill of agentic development is learning how to communicate clearly with agents, set up the right context, and know when to step in.

**It's not one-size-fits-all.** Some tasks are faster to do by hand. A quick one-line fix doesn't need an agent. Part of becoming an agentic developer is knowing when to delegate and when to just type.

## Exercises

### Try It (Guided)

Create a new file called `string-utils.js` with a function `capitalize` that capitalizes the first letter of a string. Deliberately introduce a bug (e.g., return the string unchanged). Write a simple test file. Then ask Claude Code to find and fix the bug.

**Steps:**
1. Create `string-utils.js` with the buggy function
2. Create `string-utils.test.js` with a test that will fail
3. Run `node string-utils.test.js` to confirm the failure
4. Start `claude` and ask it to fix the failing test
5. Observe the agent loop: what tools did it use? How many iterations?

### Challenge

Ask Claude Code to add three more utility functions to `string-utils.js`: `reverse`, `isPalindrome`, and `truncate` (with a configurable max length and ellipsis). Tell it to add tests for all three. Don't specify the implementation details — see how the agent interprets your requirements.

After it finishes, review the code. Would you implement any of these differently? If so, tell the agent what to change and watch it revise.

### Deep Dive

Start a new project and ask Claude Code to build something from scratch — a simple CLI tool that counts words in a file, a URL shortener in memory, or a todo list that saves to JSON. Give it only a high-level description. Observe:

- How does it structure the project?
- How many iterations does the loop take?
- Where does it make assumptions? Are they reasonable?
- At what point does it ask you for input vs decide on its own?

Write down your observations. These patterns will become important in Chapter 3 when you learn how prompting style affects agent behavior.

## Key Takeaways

- **Agentic coding** means giving an AI agent a goal and letting it work through the steps autonomously — reading, writing, running, and iterating until the task is done.
- **The agent loop** is the core mechanism: prompt → reasoning → tool use → result → evaluation → repeat. Understanding this loop is understanding agentic development.
- **Tool use** is what separates agents from chatbots. Agents interact with your real codebase — your files, your terminal, your tests.
- **Human-in-the-loop** means you stay in control. The agent works autonomously within boundaries, but you review, steer, and decide.
- **The spectrum** of agentic work ranges from quick questions to full workflows. Matching the right level of autonomy to the task is a core skill you'll develop throughout this book.

## What's Next

You've seen the agent loop in action and run your first agentic tasks. But you probably noticed something: the agent started from scratch every time. It didn't know your coding style, your project's conventions, or your preferences.

In Chapter 2, you'll write a CLAUDE.md file that teaches the agent your project's conventions, coding style, and constraints — so it stops generating generic code and starts generating *your* code. This is where agentic coding stops being a party trick and starts becoming a genuine workflow.
