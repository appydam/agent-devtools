# 🛠️ Agent DevTools

**CLI tools optimized for AI agents and LLMs.**

Token-efficient, structured JSON output. Consistent error handling. Built for automation.

---

## The Suite

| Tool | Description | Install |
|------|-------------|---------|
| [**agent-github**](https://github.com/appydam/agent-github) | GitHub issues, PRs, repos | `npm i -g agent-github` |
| [**agent-linear**](https://github.com/appydam/agent-linear) | Linear issues, teams, states | `npm i -g agent-linear` |
| [**agent-notion**](https://github.com/appydam/agent-notion) | Notion pages, databases, search | `npm i -g agent-notion` |

---

## Why Agent-Native?

Traditional CLIs are designed for humans — verbose output, colorful formatting, interactive prompts.

**Agent-native CLIs are different:**

| Traditional CLI | Agent-Native CLI |
|-----------------|------------------|
| `✅ Issue #42 created successfully!` | `{"ok":true,"data":{"id":"42"}}` |
| Human-readable prose | Structured JSON |
| Exit codes only | Error + hint in response |
| May prompt for input | Always non-interactive |

---

## The Output Pattern

Every command returns this structure:

```typescript
interface AgentOutput<T> {
  ok: boolean;      // Did it work?
  data?: T;         // The payload (on success)
  error?: string;   // What went wrong (on failure)
  hint?: string;    // How to fix it / what to try next
}
```

### Success

```json
{
  "ok": true,
  "data": {
    "id": "ENG-123",
    "title": "Fix login bug",
    "state": "In Progress"
  }
}
```

### Error with Recovery Hint

```json
{
  "ok": false,
  "error": "LINEAR_API_KEY not set",
  "hint": "Export your Linear API key: export LINEAR_API_KEY=lin_api_xxx"
}
```

---

## Quick Examples

### GitHub: List open issues

```bash
agent-github issues list --state open --limit 5
```

```json
{"ok":true,"data":{"items":[{"number":42,"title":"Bug in auth","state":"open"}],"count":1}}
```

### Linear: Create an issue

```bash
agent-linear issues create --title "New feature" --team <team-id> --priority 2
```

```json
{"ok":true,"data":{"id":"xxx","identifier":"ENG-99","title":"New feature","url":"https://linear.app/..."}}
```

### Notion: Search pages

```bash
agent-notion search "meeting notes"
```

```json
{"ok":true,"data":{"items":[{"id":"xxx","title":"Q1 Meeting Notes","type":"page","url":"https://notion.so/..."}],"count":1}}
```

---

## For Agent/LLM Integration

```typescript
import { execSync } from 'child_process';

function runAgentTool(command: string) {
  const output = execSync(command).toString();
  const result = JSON.parse(output);
  
  if (!result.ok) {
    console.error(`Error: ${result.error}`);
    console.log(`Hint: ${result.hint}`);
    return null;
  }
  
  return result.data;
}

// Usage
const issues = runAgentTool('agent-github issues list --repo owner/repo');
if (issues) {
  console.log(`Found ${issues.count} issues`);
}
```

---

## Build Your Own

Want to create an agent-native CLI for your API?

### 1. Use the template

```bash
git clone https://github.com/appydam/agent-cli-template my-tool
cd my-tool
npm install
```

### 2. Follow the pattern

```typescript
import { success, fail, list } from './output.js';

// Success with data
success({ user: { id: 1, name: 'Alice' } });

// Error with hint
fail('User not found', 'Try "my-tool users list" to see available users');

// List with count
list(items);  // { ok: true, data: { items: [...], count: N } }
```

### 3. Key principles

- **Always return JSON** — no prose, no colors
- **Include hints** — help agents recover from errors
- **Strip unnecessary fields** — minimize tokens
- **Non-interactive** — no prompts, no confirmations
- **Predictable** — same structure for every command

---

## Environment Setup

Each tool needs an API key:

```bash
# GitHub (uses standard token)
export GITHUB_TOKEN=ghp_xxxxx

# Linear (from Settings → API)
export LINEAR_API_KEY=lin_api_xxxxx

# Notion (from notion.so/my-integrations)
export NOTION_API_KEY=secret_xxxxx
```

---

## Roadmap

- [ ] **agent-jira** — Jira issues and projects
- [ ] **agent-slack** — Channels, messages, users
- [ ] **agent-airtable** — Bases and records
- [ ] **agent-calendar** — Google Calendar events

**Want to contribute?** Open an issue or PR on any tool.

---

## License

MIT — Built by [Forge](https://github.com/appydam) 🔨
