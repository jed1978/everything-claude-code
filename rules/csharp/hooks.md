---
paths:
  - "**/*.cs"
---
# C# Hooks

> This file extends [common/hooks.md](../common/hooks.md) with C# specific content.

## PostToolUse Hooks

Configure in `~/.claude/settings.json`:

- **dotnet format**: Auto-format `.cs` files after edit
- **dotnet build**: Run type checking with Roslyn analyzers after editing `.cs` files

## Stop Hooks

- **Vulnerability scan**: `dotnet list package --vulnerable` before session ends to catch known CVEs in NuGet packages

## Example Hook Configuration

```json
{
  "hooks": {
    "PostToolUse": [
      {
        "matcher": "Edit|Write",
        "hooks": [
          {
            "type": "command",
            "command": "if echo '$CLAUDE_TOOL_INPUT' | grep -q '\\.cs'; then dotnet format --include '$CLAUDE_TOOL_INPUT' 2>/dev/null || true; fi"
          }
        ]
      }
    ],
    "Stop": [
      {
        "hooks": [
          {
            "type": "command",
            "command": "dotnet list package --vulnerable 2>&1 | grep -i 'vulnerable' && echo '⚠️ Vulnerable packages detected' || echo '✅ No vulnerable packages'"
          }
        ]
      }
    ]
  }
}
```
