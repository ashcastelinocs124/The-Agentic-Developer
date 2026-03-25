---
name: hook-scaffolder
description: Generates Claude Code hook scripts and configurations for Chapter 7 mini-projects, with safety checks, error handling, and test scenarios.
---

# Hook Scaffolder

Generate hook configurations and scripts for Claude Code's event-driven automation system. This skill powers Chapter 7 (Hooks), where readers learn to intercept events in their development workflow -- pre-commit, post-save, pre-push, and custom triggers -- and run automated checks, transformations, or notifications. Every generated hook includes safety checks, error handling, and test scenarios.

## Trigger Conditions

Activate this skill when:
- The user says "scaffold a hook", "create a hook", or "generate a hook for X"
- The user is working on Chapter 7 exercises or the ch07-hooks example project
- The user asks "how do I run something before every commit?" or similar workflow automation questions
- The user wants to add linting, secret detection, formatting, or notification hooks
- The user says "add a hook to my project"

## Required Inputs

| Input | Required | Type | Default | Description |
|-------|----------|------|---------|-------------|
| `hook_type` | Yes | string | -- | The event to hook into (see Hook Types below) |
| `purpose` | Yes | string | -- | What the hook should accomplish |
| `language` | No | string | `bash` | Script language: `bash`, `python`, or `node` |
| `pattern` | No | string | -- | Predefined pattern to use (see Common Patterns below) |
| `fail_action` | No | string | `block` | What to do on failure: `block` (prevent action) or `warn` (log and continue) |

### Hook Types

| Hook Type | Event | Typical Use |
|-----------|-------|-------------|
| `PreToolUse` | Before Claude calls any tool | Validate, filter, or modify tool calls |
| `PostToolUse` | After Claude calls any tool | Log, audit, or post-process tool results |
| `Notification` | When Claude produces output | Alerts, logging, dashboard updates |
| `Stop` | When Claude finishes a task | Cleanup, summary generation, notifications |

### Common Patterns

| Pattern | Hook Type | Description |
|---------|-----------|-------------|
| `lint-on-write` | PostToolUse (Write/Edit) | Run linter after any file is written or edited |
| `secret-detection` | PreToolUse (Write/Edit) | Scan for secrets/credentials before writing files |
| `format-on-save` | PostToolUse (Write/Edit) | Auto-format files after they are written |
| `test-on-change` | PostToolUse (Write/Edit) | Run relevant tests after source files change |
| `no-main-push` | PreToolUse (Bash) | Block direct pushes to main/master branch |
| `commit-message-lint` | PreToolUse (Bash) | Validate commit messages follow conventions |
| `notify-slack` | Stop | Send a Slack notification when a task completes |
| `audit-log` | PostToolUse | Log all tool invocations to a file |
| `file-guard` | PreToolUse (Write/Edit) | Prevent modifications to protected files |

## Pre-Conditions

Before generating, verify:
- [ ] The project has a `.claude/` directory (create if missing)
- [ ] No conflicting hook exists for the same event and purpose
- [ ] If using `python` or `node` language, the runtime is available

## Process

### Phase 1: Determine Hook Configuration

1. **Identify the hook event type** from the user's request. Map natural language to the Claude Code hook type:
   - "before commit" / "before push" / "before writing" -> `PreToolUse`
   - "after saving" / "after editing" / "after writing" -> `PostToolUse`
   - "when Claude finishes" / "on completion" -> `Stop`
   - "notify me" / "send alert" -> `Notification`

2. **Determine the tool matcher** -- which specific tool(s) this hook applies to:
   - File operations: `Write`, `Edit`
   - Shell commands: `Bash`
   - All tools: (omit matcher for universal hooks)
   - Specific tools by name pattern

3. **Select the fail behavior:**
   - `block` -- The hook can prevent the action (return non-zero exit code). Only available for `PreToolUse`.
   - `warn` -- The hook logs a warning but the action proceeds.

### Phase 2: Generate Hook Configuration

4. **Generate the Claude Code hook configuration** to be added to `.claude/settings.json`:

   ```json
   {
     "hooks": {
       "{{hook_type}}": [
         {
           "matcher": "{{tool_name_or_pattern}}",
           "command": "{{path_to_hook_script}}",
           "description": "{{purpose}}"
         }
       ]
     }
   }
   ```

   Include educational comments (in a companion document) explaining:

   ```
   // EDUCATIONAL NOTE -- Hook Configuration Anatomy
   //
   // hooks.{{hook_type}} -- WHEN this hook fires. Claude Code supports:
   //   PreToolUse:   Before Claude executes a tool (can block it)
   //   PostToolUse:  After Claude executes a tool (can react to it)
   //   Notification: When Claude generates output (for logging/alerts)
   //   Stop:         When Claude finishes a turn (for cleanup/summary)
   //
   // matcher -- WHICH tool triggers this hook. Can be:
   //   A specific tool name: "Write", "Bash", "Edit"
   //   Omitted: Hook fires for ALL tools of that event type
   //
   // command -- WHAT to run. The hook script receives context via
   //   environment variables and stdin (JSON payload).
   ```

### Phase 3: Generate Hook Script

5. **Generate the hook script** based on the selected language and pattern.

   **For bash hooks** (the most common):

   ```bash
   #!/usr/bin/env bash
   # =============================================================================
   # HOOK: {{purpose}}
   # Type: {{hook_type}} | Matcher: {{matcher}}
   # =============================================================================
   #
   # EDUCATIONAL NOTE -- How Hook Scripts Work
   #
   # Claude Code invokes this script when the hook event fires. The script
   # receives context through:
   #
   #   STDIN:  A JSON object with details about the event. For PreToolUse,
   #           this includes the tool name and its arguments. For PostToolUse,
   #           it also includes the tool's output.
   #
   #   EXIT CODE:
   #     0  = Success. For PreToolUse, the tool call proceeds.
   #     1+ = Failure. For PreToolUse with "block" behavior, the tool call
   #          is prevented and your stderr output is shown to Claude.
   #
   #   STDOUT: Sent back to Claude as context (use sparingly).
   #   STDERR: Shown to the user as a diagnostic message.
   #
   # =============================================================================

   set -euo pipefail

   # --- Safety: Validate we received input ---
   INPUT=$(cat)
   if [ -z "$INPUT" ]; then
     echo "ERROR: No input received from Claude Code" >&2
     exit 1
   fi

   # --- Parse the hook payload ---
   # EDUCATIONAL NOTE: The payload structure depends on the hook type.
   # For PreToolUse, it looks like:
   #   { "tool_name": "Write", "tool_input": { "file_path": "...", "content": "..." } }
   TOOL_NAME=$(echo "$INPUT" | jq -r '.tool_name // empty')
   TOOL_INPUT=$(echo "$INPUT" | jq -r '.tool_input // empty')

   # --- Guard: Only act on relevant events ---
   {{guard_clause}}

   # --- Core Logic ---
   {{core_logic}}

   # --- Result ---
   # Exit 0 = allow the action to proceed
   # Exit 1 = block the action (PreToolUse only) and show error to Claude
   exit 0
   ```

   **For Python hooks:**

   ```python
   #!/usr/bin/env python3
   """
   Hook: {{purpose}}
   Type: {{hook_type}} | Matcher: {{matcher}}

   EDUCATIONAL NOTE -- Python Hooks
   Python hooks follow the same stdin/stdout/stderr/exit-code contract as bash hooks.
   Python is useful when your hook logic requires complex parsing, regex, or
   calling Python libraries (e.g., detect-secrets, pylint).
   """

   import sys
   import json

   def main():
       # Read the hook payload from stdin
       try:
           payload = json.load(sys.stdin)
       except json.JSONDecodeError:
           print("ERROR: Invalid JSON payload", file=sys.stderr)
           sys.exit(1)

       tool_name = payload.get("tool_name", "")
       tool_input = payload.get("tool_input", {})

       # --- Core Logic ---
       # TODO: Implement {{purpose}}

       # Exit 0 = success (allow), Exit 1 = failure (block for PreToolUse)
       sys.exit(0)

   if __name__ == "__main__":
       main()
   ```

### Phase 4: Generate Pattern-Specific Logic

6. **If a common pattern was selected**, inject the pattern-specific logic into the core logic section:

   **`secret-detection` pattern:**
   ```bash
   # Scan file content for potential secrets
   FILE_PATH=$(echo "$TOOL_INPUT" | jq -r '.file_path // empty')
   CONTENT=$(echo "$TOOL_INPUT" | jq -r '.content // empty')

   # Check for common secret patterns
   PATTERNS=(
     'AKIA[0-9A-Z]{16}'                    # AWS Access Key
     'sk-[a-zA-Z0-9]{48}'                  # OpenAI API Key
     'ghp_[a-zA-Z0-9]{36}'                 # GitHub Personal Access Token
     'xoxb-[0-9]{11,13}-[a-zA-Z0-9-]+'    # Slack Bot Token
     'password\s*=\s*["\x27][^"\x27]+'     # Hardcoded passwords
     'secret\s*=\s*["\x27][^"\x27]+'       # Hardcoded secrets
   )

   for PATTERN in "${PATTERNS[@]}"; do
     if echo "$CONTENT" | grep -qE "$PATTERN"; then
       echo "BLOCKED: Potential secret detected matching pattern: $PATTERN" >&2
       echo "File: $FILE_PATH" >&2
       echo "Please use environment variables or a secrets manager instead." >&2
       exit 1
     fi
   done

   echo "No secrets detected in $FILE_PATH" >&2
   ```

   **`lint-on-write` pattern:**
   ```bash
   FILE_PATH=$(echo "$TOOL_INPUT" | jq -r '.file_path // empty')
   EXTENSION="${FILE_PATH##*.}"

   case "$EXTENSION" in
     ts|tsx)
       npx eslint --fix "$FILE_PATH" 2>&1 || echo "Lint warnings found" >&2
       ;;
     py)
       python3 -m ruff check --fix "$FILE_PATH" 2>&1 || echo "Lint warnings found" >&2
       ;;
     js|jsx)
       npx eslint --fix "$FILE_PATH" 2>&1 || echo "Lint warnings found" >&2
       ;;
     *)
       echo "No linter configured for .$EXTENSION files" >&2
       ;;
   esac
   ```

   **`format-on-save` pattern:**
   ```bash
   FILE_PATH=$(echo "$TOOL_INPUT" | jq -r '.file_path // empty')
   EXTENSION="${FILE_PATH##*.}"

   case "$EXTENSION" in
     ts|tsx|js|jsx|json|css|md)
       npx prettier --write "$FILE_PATH" 2>&1 >&2
       ;;
     py)
       python3 -m black "$FILE_PATH" 2>&1 >&2
       ;;
     go)
       gofmt -w "$FILE_PATH" 2>&1 >&2
       ;;
     rs)
       rustfmt "$FILE_PATH" 2>&1 >&2
       ;;
   esac
   ```

   **`no-main-push` pattern:**
   ```bash
   # Extract the bash command being run
   COMMAND=$(echo "$TOOL_INPUT" | jq -r '.command // empty')

   # Check if this is a push to main or master
   if echo "$COMMAND" | grep -qE 'git\s+push\s+.*\b(main|master)\b'; then
     echo "BLOCKED: Direct push to main/master is not allowed." >&2
     echo "Please create a feature branch and open a pull request." >&2
     exit 1
   fi

   # Also check force pushes to any branch
   if echo "$COMMAND" | grep -qE 'git\s+push\s+.*--force'; then
     echo "WARNING: Force push detected. Proceeding with caution." >&2
   fi
   ```

   **`file-guard` pattern:**
   ```bash
   FILE_PATH=$(echo "$TOOL_INPUT" | jq -r '.file_path // empty')

   # Define protected file patterns (customize for your project)
   PROTECTED_PATTERNS=(
     ".env"
     ".env.*"
     "*.pem"
     "*.key"
     "credentials.*"
     "secrets.*"
     "*/migrations/*"
   )

   for PATTERN in "${PROTECTED_PATTERNS[@]}"; do
     if [[ "$FILE_PATH" == $PATTERN ]]; then
       echo "BLOCKED: $FILE_PATH matches protected pattern '$PATTERN'" >&2
       echo "This file cannot be modified by the agent without explicit approval." >&2
       exit 1
     fi
   done
   ```

   **`audit-log` pattern:**
   ```bash
   TIMESTAMP=$(date -u +"%Y-%m-%dT%H:%M:%SZ")
   LOG_FILE=".claude/audit.log"

   # Create log directory if needed
   mkdir -p "$(dirname "$LOG_FILE")"

   # Append the event to the audit log
   echo "$INPUT" | jq -c --arg ts "$TIMESTAMP" '{
     timestamp: $ts,
     tool: .tool_name,
     input_summary: (.tool_input | keys),
     output_length: (.tool_output | length // 0)
   }' >> "$LOG_FILE"

   echo "Logged to $LOG_FILE" >&2
   ```

   **`notify-slack` pattern:**
   ```bash
   # Requires SLACK_WEBHOOK_URL environment variable
   if [ -z "${SLACK_WEBHOOK_URL:-}" ]; then
     echo "WARNING: SLACK_WEBHOOK_URL not set, skipping notification" >&2
     exit 0
   fi

   # Build the notification message
   STOP_REASON=$(echo "$INPUT" | jq -r '.stop_reason // "unknown"')
   MESSAGE="Claude Code task completed. Reason: $STOP_REASON"

   curl -s -X POST "$SLACK_WEBHOOK_URL" \
     -H "Content-Type: application/json" \
     -d "{\"text\": \"$MESSAGE\"}" >/dev/null 2>&1

   echo "Slack notification sent" >&2
   ```

### Phase 5: Generate Test Scenarios

7. **Generate test scenarios** for the hook. Create a test script at `.claude/hooks/test-{{hook_name}}.sh`:

   ```bash
   #!/usr/bin/env bash
   # =============================================================================
   # TEST HARNESS for: {{purpose}}
   # =============================================================================
   #
   # EDUCATIONAL NOTE -- Testing Hooks
   # You can test hooks without Claude Code by feeding them JSON payloads
   # that simulate the events they respond to. Each test case below pipes
   # a mock payload into the hook script and checks the exit code.
   # =============================================================================

   HOOK_SCRIPT="{{path_to_hook_script}}"
   PASS=0
   FAIL=0

   run_test() {
     local test_name="$1"
     local input="$2"
     local expected_exit="$3"

     actual_exit=0
     echo "$input" | bash "$HOOK_SCRIPT" >/dev/null 2>&1 || actual_exit=$?

     if [ "$actual_exit" -eq "$expected_exit" ]; then
       echo "  PASS: $test_name (exit=$actual_exit)"
       PASS=$((PASS + 1))
     else
       echo "  FAIL: $test_name (expected exit=$expected_exit, got exit=$actual_exit)"
       FAIL=$((FAIL + 1))
     fi
   }

   echo "Running tests for: {{purpose}}"
   echo "---"

   # --- Test Cases ---

   # Test 1: Normal operation (should pass)
   run_test "Normal operation" \
     '{{normal_payload_json}}' \
     0

   # Test 2: Trigger condition met (should block/warn as configured)
   run_test "Trigger condition" \
     '{{trigger_payload_json}}' \
     {{expected_trigger_exit}}

   # Test 3: Empty input (should fail gracefully)
   run_test "Empty input" \
     '' \
     1

   # Test 4: Malformed JSON (should fail gracefully)
   run_test "Malformed JSON" \
     'not valid json' \
     1

   # Test 5: Irrelevant tool (should pass through)
   run_test "Irrelevant tool" \
     '{"tool_name": "Read", "tool_input": {"file_path": "/tmp/safe.txt"}}' \
     0

   echo "---"
   echo "Results: $PASS passed, $FAIL failed"

   if [ "$FAIL" -gt 0 ]; then
     exit 1
   fi
   ```

### Phase 6: Write Files and Configure

8. **Write the hook script** to `.claude/hooks/{{hook_name}}.sh` (or `.py` / `.js`).

9. **Make the hook script executable:**
   ```bash
   chmod +x .claude/hooks/{{hook_name}}.sh
   ```

10. **Update `.claude/settings.json`** to register the hook. If the file exists, merge the new hook into the existing configuration. If it does not exist, create it.

11. **Write the test script** and make it executable.

### Phase 7: Verification

12. Run the test harness to confirm the hook works correctly.
13. Present a summary of:
    - What was created
    - How the hook is triggered
    - How to test it
    - How to disable it (remove the entry from settings.json)

## Output Specification

### Files Created

| File | Purpose |
|------|---------|
| `.claude/hooks/{{hook_name}}.sh` | The hook script |
| `.claude/hooks/test-{{hook_name}}.sh` | Test harness with mock payloads |
| `.claude/settings.json` (updated) | Hook registration |

### Success Criteria

- [ ] Hook script is executable and runs without syntax errors
- [ ] All test scenarios pass (normal, trigger, empty, malformed, irrelevant)
- [ ] Hook is properly registered in `.claude/settings.json`
- [ ] Script includes safety checks (validates input, handles errors)
- [ ] Educational comments explain hook concepts and the payload contract

## Error Handling

| Error Condition | Response |
|----------------|----------|
| `jq` not installed | Warn user, provide install command (`brew install jq` / `apt-get install jq`) |
| Hook script fails on valid input | Debug by running test harness, show stdout/stderr |
| Settings file has invalid JSON | Back up existing file, fix or recreate |
| Conflicting hook exists | Show existing hook config, ask user to merge or replace |
| Permission denied on script | Run `chmod +x` explicitly, explain why hooks must be executable |

## Examples

### Example 1: Secret Detection Hook

**User says:** "Create a hook that blocks Claude from writing files containing API keys or passwords."

**Skill produces:**
- `.claude/hooks/secret-detection.sh` -- PreToolUse hook matching Write and Edit tools, scans content for secret patterns
- `.claude/hooks/test-secret-detection.sh` -- Tests with clean files, files containing AWS keys, GitHub tokens, and hardcoded passwords
- `.claude/settings.json` updated with the hook registration

### Example 2: Auto-Format on Save

**User says:** "Add a hook that runs Prettier on any TypeScript file Claude writes."

**Skill produces:**
- `.claude/hooks/format-on-save.sh` -- PostToolUse hook matching Write, runs Prettier on .ts/.tsx files
- `.claude/hooks/test-format-on-save.sh` -- Tests with TypeScript files, non-TypeScript files, and missing Prettier
- `.claude/settings.json` updated

### Example 3: Branch Protection

**User says:** "Prevent Claude from pushing directly to main."

**Skill produces:**
- `.claude/hooks/no-main-push.sh` -- PreToolUse hook matching Bash, intercepts `git push` commands targeting main/master
- `.claude/hooks/test-no-main-push.sh` -- Tests with push to main, push to feature branch, force push, and non-git commands
- `.claude/settings.json` updated

### Example 4: Task Completion Notification

**User says:** "Send me a Slack message when Claude finishes a task."

**Skill produces:**
- `.claude/hooks/notify-slack.sh` -- Stop hook that sends a webhook notification with task summary
- `.claude/hooks/test-notify-slack.sh` -- Tests with and without SLACK_WEBHOOK_URL set
- `.claude/settings.json` updated

## Hook Safety Guidelines

Embed these guidelines into every generated hook:

1. **Always validate input.** Never assume stdin contains valid JSON. Parse defensively.
2. **Fail open unless explicitly blocking.** A crashing hook should not silently prevent the user's work. Use `set -euo pipefail` but catch errors at the top level.
3. **Keep hooks fast.** Hooks run synchronously. A slow hook blocks the entire workflow. Target < 1 second execution time.
4. **Log to stderr, not stdout.** Stdout goes back to Claude as context. Use stderr for human-readable diagnostics.
5. **Make hooks idempotent.** A hook may fire multiple times for the same event. Do not duplicate side effects.
6. **Never hardcode secrets in hook scripts.** Use environment variables for API keys, tokens, and webhook URLs.
7. **Test with the harness, not with Claude Code.** The test harness provides faster iteration. Only test with Claude Code for final integration verification.
