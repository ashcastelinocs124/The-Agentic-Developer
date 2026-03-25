---
name: mcp-scaffolder
description: Scaffolds a working MCP server in TypeScript with tool definitions, test harness, and Claude Code configuration for Chapter 6 mini-projects.
---

# MCP Scaffolder

Generate a complete, working Model Context Protocol (MCP) server from a high-level specification. This skill is the engine behind Chapter 6 (MCP Servers), where readers learn to extend Claude Code's capabilities by building custom servers that expose tools and resources. Every generated server is runnable out of the box, includes a test harness, and is annotated with educational comments explaining MCP protocol concepts.

## Trigger Conditions

Activate this skill when:
- The user says "scaffold an MCP server", "create an MCP server", or "generate MCP boilerplate"
- The user is working on Chapter 6 exercises or the ch06-mcp-server example project
- The user asks "how do I build a tool for Claude Code?"
- The user wants to expose an API, database, or service to Claude Code via MCP
- The user says "add a tool to my MCP server" (incremental mode)

## Required Inputs

| Input | Required | Type | Default | Description |
|-------|----------|------|---------|-------------|
| `server_name` | Yes | string | -- | Kebab-case name for the MCP server (e.g., `github-issues`) |
| `tools` | Yes | array | -- | List of tools to expose, each with name and brief purpose |
| `resources` | No | array | `[]` | List of resources to expose (URI patterns and descriptions) |
| `transport` | No | string | `stdio` | Transport type: `stdio` (default for Claude Code) or `sse` |
| `output_dir` | No | string | `.` | Directory to write generated files into |
| `include_tests` | No | boolean | `true` | Whether to generate the test harness |

### Tool Definition Format

For each tool in the `tools` array, collect:

```
- name: string          -- Tool name (e.g., "search_issues")
- description: string   -- What the tool does (shown to the LLM)
- parameters: array     -- Each parameter: { name, type, required, description }
- returns: string       -- Description of what the tool returns
```

### Resource Definition Format

For each resource in the `resources` array, collect:

```
- uri_pattern: string   -- URI template (e.g., "github://repo/{owner}/{name}")
- name: string          -- Human-readable name
- description: string   -- What this resource provides
- mime_type: string     -- Content type (e.g., "application/json")
```

## Pre-Conditions

Before generating, verify:
- [ ] Node.js >= 18 is available (required for MCP SDK)
- [ ] The output directory exists or can be created
- [ ] No existing `src/index.ts` in the output directory (or user confirms overwrite)
- [ ] The server name does not conflict with existing MCP servers in the project

If Node.js is not available, inform the user and provide installation instructions.

## Process

### Phase 1: Project Setup

1. **Create the project directory structure:**
   ```
   {{server_name}}/
     src/
       index.ts          -- Server entry point and transport setup
       tools/
         index.ts         -- Tool registry (exports all tools)
         {{tool_name}}.ts -- One file per tool
       resources/
         index.ts         -- Resource registry (if resources defined)
         {{resource}}.ts  -- One file per resource
     test/
       server.test.ts     -- Integration tests for the server
       tools/
         {{tool_name}}.test.ts -- Unit tests per tool
     package.json
     tsconfig.json
     README.md
   ```

2. **Generate `package.json`** with these dependencies:
   ```json
   {
     "name": "{{server_name}}-mcp-server",
     "version": "0.1.0",
     "type": "module",
     "main": "dist/index.js",
     "scripts": {
       "build": "tsc",
       "start": "node dist/index.js",
       "dev": "tsx src/index.ts",
       "test": "vitest run"
     },
     "dependencies": {
       "@modelcontextprotocol/sdk": "^1.0.0"
     },
     "devDependencies": {
       "typescript": "^5.4.0",
       "tsx": "^4.7.0",
       "vitest": "^1.6.0",
       "@types/node": "^20.0.0"
     }
   }
   ```

3. **Generate `tsconfig.json`** targeting ES2022, NodeNext module resolution, strict mode enabled.

### Phase 2: Server Core

4. **Generate `src/index.ts`** -- the server entry point:

   ```typescript
   #!/usr/bin/env node

   // =============================================================================
   // MCP SERVER: {{server_name}}
   // =============================================================================
   //
   // EDUCATIONAL NOTE -- What is MCP?
   // The Model Context Protocol (MCP) is a standard that lets AI assistants like
   // Claude communicate with external systems. Think of it as a "USB port" for AI:
   // any service that speaks MCP can plug into Claude Code and give it new abilities.
   //
   // This file sets up the MCP server, registers all tools and resources, and
   // starts listening on the chosen transport (stdio or SSE).
   // =============================================================================

   import { McpServer } from "@modelcontextprotocol/sdk/server/mcp.js";
   import { StdioServerTransport } from "@modelcontextprotocol/sdk/server/stdio.js";
   import { registerTools } from "./tools/index.js";
   import { registerResources } from "./resources/index.js";

   // EDUCATIONAL NOTE -- Server Metadata
   // The name and version identify your server to the client (Claude Code).
   // The capabilities object declares what your server supports. Claude Code
   // uses this to know which protocol features it can use with your server.
   const server = new McpServer({
     name: "{{server_name}}",
     version: "0.1.0",
   });

   // Register all tools and resources with the server
   registerTools(server);
   registerResources(server);

   // EDUCATIONAL NOTE -- Transports
   // MCP supports multiple transports:
   //   - stdio: Communication over stdin/stdout. This is what Claude Code uses
   //     locally. It's simple, fast, and requires no network setup.
   //   - SSE (Server-Sent Events): HTTP-based transport for remote servers.
   //     Use this when your MCP server runs on a different machine.
   //
   // For Claude Code integration, stdio is almost always the right choice.
   async function main() {
     const transport = new StdioServerTransport();
     await server.connect(transport);
     console.error("{{server_name}} MCP server running on stdio");
   }

   main().catch((error) => {
     console.error("Fatal error starting server:", error);
     process.exit(1);
   });
   ```

### Phase 3: Tool Generation

5. **For each tool**, generate a dedicated file at `src/tools/{{tool_name}}.ts`:

   ```typescript
   // =============================================================================
   // TOOL: {{tool_name}}
   // =============================================================================
   //
   // EDUCATIONAL NOTE -- Tool Anatomy
   // Every MCP tool has three parts:
   //   1. A NAME that the LLM uses to identify the tool (keep it short, snake_case)
   //   2. A DESCRIPTION that tells the LLM what the tool does and when to use it
   //   3. A PARAMETER SCHEMA (JSON Schema) that defines the tool's inputs
   //
   // When Claude decides to use this tool, MCP handles:
   //   - Serializing the parameters from Claude to your code
   //   - Calling your handler function
   //   - Serializing your return value back to Claude
   // =============================================================================

   import { McpServer } from "@modelcontextprotocol/sdk/server/mcp.js";
   import { z } from "zod";

   // EDUCATIONAL NOTE -- Zod Schemas
   // The MCP SDK uses Zod for parameter validation. Define your parameters
   // as a Zod schema, and the SDK automatically:
   //   1. Generates the JSON Schema that Claude sees
   //   2. Validates incoming parameters before your handler runs
   //   3. Provides TypeScript types for your handler function
   export function register{{ToolNamePascal}}(server: McpServer): void {
     server.tool(
       "{{tool_name}}",
       "{{tool_description}}",
       {
         // Parameter schema defined with Zod
         {{#each parameters}}
         {{name}}: z.{{zodType}}().describe("{{description}}"),
         {{/each}}
       },
       async (params) => {
         // EDUCATIONAL NOTE -- Tool Handlers
         // Your handler receives validated parameters and must return a result
         // object. The `content` array can include text, images, or other types.
         // The `isError` flag tells Claude whether the tool call succeeded.
         try {
           // TODO: Implement {{tool_name}} logic here
           const result = `{{tool_name}} executed with params: ${JSON.stringify(params)}`;

           return {
             content: [{ type: "text", text: result }],
           };
         } catch (error) {
           // EDUCATIONAL NOTE -- Error Handling in Tools
           // Return errors as content with isError: true rather than throwing.
           // This lets Claude see the error and decide how to recover, rather
           // than crashing the entire server.
           return {
             content: [{ type: "text", text: `Error: ${error instanceof Error ? error.message : String(error)}` }],
             isError: true,
           };
         }
       }
     );
   }
   ```

6. **Generate `src/tools/index.ts`** -- the tool registry:

   ```typescript
   // EDUCATIONAL NOTE -- Tool Registry
   // This file imports and registers all tools with the server.
   // When you add a new tool, add its registration call here.
   // This pattern keeps tool implementations isolated and the server
   // entry point clean.

   import { McpServer } from "@modelcontextprotocol/sdk/server/mcp.js";
   {{#each tools}}
   import { register{{PascalName}} } from "./{{kebab_name}}.js";
   {{/each}}

   export function registerTools(server: McpServer): void {
     {{#each tools}}
     register{{PascalName}}(server);
     {{/each}}
   }
   ```

### Phase 4: Resource Generation (if resources are defined)

7. **For each resource**, generate a dedicated file at `src/resources/{{resource_name}}.ts`:

   ```typescript
   // EDUCATIONAL NOTE -- Resources vs Tools
   // Tools are ACTIONS -- they do something when called (search, create, delete).
   // Resources are DATA -- they expose information that Claude can read.
   //
   // Think of it like a REST API:
   //   - Tools are like POST/PUT/DELETE endpoints (they change state)
   //   - Resources are like GET endpoints (they return data)
   //
   // Resources use URI templates (RFC 6570) so Claude can construct
   // valid URIs to request specific data.

   import { McpServer } from "@modelcontextprotocol/sdk/server/mcp.js";

   export function register{{ResourceNamePascal}}(server: McpServer): void {
     server.resource(
       "{{resource_name}}",
       "{{uri_pattern}}",
       async (uri) => {
         // TODO: Implement resource retrieval logic
         return {
           contents: [{
             uri: uri.href,
             mimeType: "{{mime_type}}",
             text: JSON.stringify({ placeholder: "Implement {{resource_name}} data retrieval" }),
           }],
         };
       }
     );
   }
   ```

8. **Generate `src/resources/index.ts`** -- the resource registry, following the same pattern as the tool registry.

### Phase 5: Test Harness

9. **Generate `test/server.test.ts`** -- integration tests:

   ```typescript
   // =============================================================================
   // MCP SERVER INTEGRATION TESTS
   // =============================================================================
   //
   // EDUCATIONAL NOTE -- Testing MCP Servers
   // You can test MCP servers without Claude Code by using the MCP SDK's
   // in-memory transport. This creates a direct client-server connection
   // in your test process, so you can call tools and read resources
   // programmatically.
   // =============================================================================

   import { describe, it, expect, beforeAll, afterAll } from "vitest";
   import { McpServer } from "@modelcontextprotocol/sdk/server/mcp.js";
   import { InMemoryTransport } from "@modelcontextprotocol/sdk/inMemory.js";
   import { Client } from "@modelcontextprotocol/sdk/client/index.js";
   import { registerTools } from "../src/tools/index.js";
   import { registerResources } from "../src/resources/index.js";

   describe("{{server_name}} MCP Server", () => {
     let server: McpServer;
     let client: Client;
     let transport: InMemoryTransport;

     beforeAll(async () => {
       server = new McpServer({ name: "test-server", version: "0.0.1" });
       registerTools(server);
       registerResources(server);

       // EDUCATIONAL NOTE -- In-Memory Transport
       // InMemoryTransport creates a linked pair of transports that
       // communicate directly in memory. No stdio, no HTTP -- just
       // function calls. Perfect for testing.
       const [clientTransport, serverTransport] = InMemoryTransport.createLinkedPair();

       client = new Client({ name: "test-client", version: "0.0.1" });
       await Promise.all([
         server.connect(serverTransport),
         client.connect(clientTransport),
       ]);
     });

     afterAll(async () => {
       // Clean shutdown
       await client.close();
       await server.close();
     });

     it("should list all registered tools", async () => {
       const { tools } = await client.listTools();
       const toolNames = tools.map((t) => t.name);
       {{#each tools}}
       expect(toolNames).toContain("{{tool_name}}");
       {{/each}}
     });

     {{#each tools}}
     it("should execute {{tool_name}} tool", async () => {
       const result = await client.callTool({
         name: "{{tool_name}}",
         arguments: {
           // TODO: Provide valid test arguments
         },
       });
       expect(result.isError).toBeFalsy();
       expect(result.content).toBeDefined();
       expect(result.content.length).toBeGreaterThan(0);
     });
     {{/each}}

     {{#if resources}}
     it("should list all registered resources", async () => {
       const { resources } = await client.listResources();
       expect(resources.length).toBeGreaterThan(0);
     });
     {{/if}}
   });
   ```

10. **For each tool**, generate a unit test file at `test/tools/{{tool_name}}.test.ts` with:
    - Valid input tests (happy path)
    - Missing required parameter tests
    - Invalid parameter type tests
    - Error handling tests (simulated failures)

### Phase 6: Claude Code Configuration

11. **Generate the Claude Code MCP configuration** that the reader adds to their project's `.claude/settings.json` (or `~/.claude/settings.json` for global):

    ```json
    {
      "mcpServers": {
        "{{server_name}}": {
          "command": "node",
          "args": ["{{path_to_server}}/dist/index.js"],
          "env": {}
        }
      }
    }
    ```

    Include educational comments (in a separate README section) explaining:
    - Where this configuration goes (project vs global settings)
    - What each field means (command, args, env)
    - How to use `tsx` during development for faster iteration
    - How to verify the server is connected (`/mcp` command in Claude Code)

12. **Generate `README.md`** for the server project with:
    - What the server does
    - How to build and run it
    - How to connect it to Claude Code
    - How to run the tests
    - How to add new tools

### Phase 7: Verification

13. Verify all generated files are syntactically valid TypeScript (check for unclosed brackets, missing imports).
14. Confirm `package.json` has all required dependencies.
15. Present a summary listing every file created with a one-line description.

## Output Specification

### Files Created

| File | Purpose |
|------|---------|
| `package.json` | Project manifest with MCP SDK dependency |
| `tsconfig.json` | TypeScript configuration (strict, ES2022) |
| `src/index.ts` | Server entry point and transport setup |
| `src/tools/index.ts` | Tool registry -- imports and registers all tools |
| `src/tools/{{tool}}.ts` | One file per tool with handler implementation |
| `src/resources/index.ts` | Resource registry (if resources defined) |
| `src/resources/{{resource}}.ts` | One file per resource (if resources defined) |
| `test/server.test.ts` | Integration tests using in-memory transport |
| `test/tools/{{tool}}.test.ts` | Unit tests per tool |
| `README.md` | Setup, usage, and extension instructions |

### Success Criteria

- [ ] `npm run build` completes without errors
- [ ] `npm test` passes all generated tests
- [ ] Server starts successfully with `npm run dev`
- [ ] Claude Code can discover and list all tools when server is connected
- [ ] Every generated file contains educational comments explaining MCP concepts

## Error Handling

| Error Condition | Response |
|----------------|----------|
| Node.js not installed | Provide installation link, halt generation |
| MCP SDK version conflict | Pin to known working version, explain in comments |
| Tool name contains spaces/uppercase | Auto-convert to snake_case, warn the user |
| Duplicate tool names | Reject and ask user to rename |
| Output directory has existing server | Ask user: overwrite, merge, or choose new directory |

## Examples

### Example 1: Simple GitHub Issues Server

**User says:** "Scaffold an MCP server called github-issues with two tools: search_issues (searches by query string) and create_issue (creates an issue with title and body)."

**Skill produces:**
- `github-issues/src/index.ts` -- Server with stdio transport
- `github-issues/src/tools/search-issues.ts` -- Search tool with `query` parameter
- `github-issues/src/tools/create-issue.ts` -- Create tool with `title`, `body`, `labels` parameters
- `github-issues/src/tools/index.ts` -- Registry importing both tools
- `github-issues/test/server.test.ts` -- Integration tests
- `github-issues/test/tools/search-issues.test.ts` -- Unit tests for search
- `github-issues/test/tools/create-issue.test.ts` -- Unit tests for create
- `github-issues/package.json`, `tsconfig.json`, `README.md`

### Example 2: Database Explorer with Resources

**User says:** "Create an MCP server called db-explorer that has tools for run_query and list_tables, plus a resource that exposes table schemas at db://schema/{table_name}."

**Skill produces:** All tool files plus `src/resources/table-schema.ts` with the URI template handler and corresponding tests.

### Example 3: Incremental -- Adding a Tool to an Existing Server

**User says:** "Add a delete_issue tool to my github-issues MCP server."

**Skill produces:**
- `src/tools/delete-issue.ts` -- New tool file
- `test/tools/delete-issue.test.ts` -- Unit tests for the new tool
- Updated `src/tools/index.ts` -- Adds the new import and registration
- Updated `test/server.test.ts` -- Adds integration test for the new tool

## MCP Concepts Reference

This skill embeds explanations of these MCP concepts into the generated code:

| Concept | Where Explained | Key Point |
|---------|----------------|-----------|
| Protocol overview | `src/index.ts` header | MCP is a standard interface between AI and external systems |
| Transports | `src/index.ts` main() | stdio for local, SSE for remote |
| Server capabilities | `src/index.ts` constructor | Declares what the server supports |
| Tools vs Resources | `src/resources/*.ts` | Tools are actions, resources are data |
| Parameter schemas | `src/tools/*.ts` | Zod schemas define, validate, and type parameters |
| Error handling | `src/tools/*.ts` catch block | Return errors as content, do not throw |
| In-memory testing | `test/server.test.ts` | Test without Claude Code using linked transports |
| Configuration | `README.md` | How to register the server with Claude Code |
