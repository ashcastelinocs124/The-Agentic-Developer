# The Agentic Developer

**Learn agentic software development by pair-programming with an AI agent.**

This isn't a traditional book. Each chapter is an installable Claude Code skill that teaches you interactively — right inside your terminal. You run `/ch1`, and the agent walks you through building a real project together, explaining concepts as they come up naturally.

The book is the agent. The agent is the book.

## What You'll Learn

- **The Agent Loop** — how agents read, reason, act, and iterate
- **CLAUDE.md** — teaching your agent about your project and preferences
- **Prompting for Agency** — how to communicate with agents effectively
- **Skills** — creating reusable codified workflows
- **Sub-Agents** — delegation, parallelism, and orchestration
- **MCP Servers** — extending the agent with external tools and services
- **Hooks** — event-driven automation and guardrails
- **Debugging** — systematic agentic debugging with evidence gathering
- **Test-Driven Development** — writing tests first, letting the agent implement
- **Code Review** — automated quality pipelines with review agents
- **Agent Pipelines** — chaining skills into end-to-end workflows
- **Memory & Persistence** — cross-session context and learning
- **Scaling** — bringing agentic workflows to your team

## How It Works

### 1. Install the skills

Copy the chapter skills from `.claude/skills/` into your own project's `.claude/skills/` directory.

### 2. Start Claude Code

```bash
claude
```

### 3. Run a chapter

```
/ch1
```

The agent starts teaching you immediately — creating files, building a project with you, explaining concepts as they happen. No reading required. Just do.

## Chapters

| # | Command | What You Learn |
|---|---------|---------------|
| 1 | `/ch1` | What is agentic coding? The agent loop in action |
| 2 | `/ch2` | CLAUDE.md — persistent context for your agent |
| 3 | `/ch3` | Prompting for agency — specs to working code |
| 4 | `/ch4` | Skills — your first custom skill |
| 5 | `/ch5` | Sub-agents — delegation and parallelism |
| 6 | `/ch6` | MCP servers — external tool integration |
| 7 | `/ch7` | Hooks — event-driven automation |
| 8 | `/ch8` | Debugging with agents |
| 9 | `/ch9` | Test-driven agentic development |
| 10 | `/ch10` | Code review and quality pipelines |
| 11 | `/ch11` | Building agent pipelines |
| 12 | `/ch12` | Memory and persistence |
| 13 | `/ch13` | Scaling agentic development |

## Requirements

- [Node.js](https://nodejs.org) v18+
- [Claude Code](https://docs.anthropic.com/en/docs/claude-code) (`npm install -g @anthropic-ai/claude-code`)
- An Anthropic account

## Philosophy

You don't learn agentic coding by reading about it — you learn by doing it with an agent. Every concept in this book is experienced before it's named. The teaching medium IS the subject matter: a skill teaching about skills, an agent teaching about agents.

## License

MIT
