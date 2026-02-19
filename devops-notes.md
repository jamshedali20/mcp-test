# MCP Servers - DevOps Notes

## What is MCP?

**Model Context Protocol (MCP)** is an open protocol developed by Anthropic that enables AI assistants like Claude to connect with external tools, data sources, and services in a standardized way.

---

## Key MCP Servers

### 1. GitHub MCP
- Interact with GitHub repositories directly from Claude
- Create repos, files, issues, pull requests, and branches
- Search code and manage PRs without leaving your AI session

### 2. Context7 MCP
- Fetch up-to-date documentation for any library or framework
- Resolves library IDs and queries live docs with code examples
- Helps avoid outdated or hallucinated API usage

### 3. SSH MCP
- Run remote commands on SSH hosts
- Upload/download files to/from remote servers
- Manage infrastructure without switching terminals

### 4. Sequential Thinking MCP
- Enables structured, step-by-step reasoning for complex problems
- Breaks down multi-step tasks into traceable thought chains
- Supports revision, branching, and backtracking through problem-solving steps
- Useful for debugging, architectural planning, and root cause analysis
- Each thought can build on, question, or revise previous insights
- Generates and verifies solution hypotheses before committing to an answer

**Example use cases in DevOps:**
- Diagnosing a multi-layer infrastructure failure step by step
- Planning a zero-downtime migration with branching decision logic
- Evaluating trade-offs between deployment strategies systematically

```json
{
  "mcpServers": {
    "sequential-thinking": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-sequential-thinking"]
    }
  }
}
```

---

## Benefits for DevOps

- **Automation** — Trigger workflows, create issues, and manage repos via natural language
- **Integration** — Connect AI to your existing toolchain (GitHub, servers, docs)
- **Speed** — Reduce context switching between tools
- **Auditability** — Every action is visible and confirmable before execution

---

## Configuration

MCP servers are configured in `~/.claude/claude_desktop_config.json` or via Claude Code settings.

```json
{
  "mcpServers": {
    "github": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-github"],
      "env": {
        "GITHUB_PERSONAL_ACCESS_TOKEN": "<your-token>"
      }
    }
  }
}
```

---

*Created via GitHub MCP using Claude Code*
