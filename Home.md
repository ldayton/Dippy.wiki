# Dippy

**Approval autopilot for AI coding assistants.**

Dippy auto-approves safe shell commands while prompting for destructive operations. It works as a permission hook for Claude Code, Cursor, Gemini CLI, and Codex CLI.

## How It Works

```
AI requests command → Dippy analyzes → allow/ask/deny → Response to AI
```

| Decision | Meaning |
|----------|---------|
| **allow** | Safe command, auto-approved |
| **ask** | Ambiguous, prompt user |
| **deny** | Dangerous, blocked with message |

## Quick Start

1. Install Dippy (requires Python 3.11+):
   ```bash
   pip install dippy  # or: uv tool install dippy
   ```

2. Add to your AI assistant's hooks config (e.g., `~/.claude/settings.json`):
   ```json
   {
     "hooks": {
       "PreToolUse": [
         {
           "matcher": "Bash",
           "hooks": [
             {
               "type": "command",
               "command": "dippy-hook"
             }
           ]
         }
       ]
     }
   }
   ```

3. Create a config file (optional):
   ```
   # ~/.dippy/config or .dippy in project root
   allow git *
   deny rm -rf * "Use trash instead"
   ```

## Key Features

- **Zero dependencies** — Pure Python, hand-written bash parser
- **Multi-platform** — Claude Code, Cursor, Gemini CLI, Codex CLI
- **Allowlist-based** — Approves known-safe commands, asks about unknowns
- **Project configs** — `.dippy` file in project root for per-project rules
- **Audit logging** — Optional JSON log of all decisions

## Philosophy

Dippy is **not adversarial** — it protects against AI mistakes, not malicious actors. It uses conservative allowlists: approve what we know is safe, ask about everything else.

## Documentation

**Core:**
- [[Configuration]] — Config file syntax and options

**Extensions:**
- [[File-Editing]] — Rules for file editing tools
- [[MCP]] — Rules for Model Context Protocol tools

## Links

- [GitHub Repository](https://github.com/ldayton/Dippy)
- [README](https://github.com/ldayton/Dippy#readme)
- [[Security-Model|Security Model]]
