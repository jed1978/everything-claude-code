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

Hooks receive tool data via stdin as JSON. Use `node -e` or a shell script to parse and act on it.

```json
{
  "hooks": {
    "PostToolUse": [
      {
        "matcher": "Edit|Write",
        "hooks": [
          {
            "type": "command",
            "description": "Run dotnet format on edited .cs files",
            "command": "node -e \"let d='';process.stdin.on('data',c=>d+=c);process.stdin.on('end',()=>{try{const i=JSON.parse(d);const f=i.tool_input?.file_path||'';if(f.endsWith('.cs')){const {execSync}=require('child_process');try{execSync('dotnet format --include \"'+f+'\" 2>/dev/null',{stdio:'inherit'})}catch{}}}catch{}console.log(d)})\""
          },
          {
            "type": "command",
            "description": "Run dotnet build for type-checking after .cs edits",
            "command": "node -e \"let d='';process.stdin.on('data',c=>d+=c);process.stdin.on('end',()=>{try{const i=JSON.parse(d);const f=i.tool_input?.file_path||'';if(f.endsWith('.cs')){const {execSync}=require('child_process');try{execSync('dotnet build --no-restore -v quiet 2>&1 | grep -E \"error|warning\" || true',{stdio:'inherit'})}catch{}}}catch{}console.log(d)})\""
          }
        ]
      }
    ],
    "Stop": [
      {
        "hooks": [
          {
            "type": "command",
            "description": "Scan for vulnerable NuGet packages before session ends",
            "command": "dotnet list package --vulnerable 2>&1 | grep -i 'vulnerable' && echo '⚠️ Vulnerable packages detected' || echo '✅ No vulnerable packages'"
          }
        ]
      }
    ]
  }
}
```
