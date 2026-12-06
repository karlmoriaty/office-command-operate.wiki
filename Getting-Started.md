# Getting started

## Install

Linux:

```bash
curl -fsSL https://raw.githubusercontent.com/karlmoriaty/office-command-operate/main/install.sh | bash
```

Windows PowerShell:

```powershell
irm https://raw.githubusercontent.com/karlmoriaty/office-command-operate/main/install.ps1 | iex
```

Package managers:

```bash
npm install -g cmd_op
scoop install cmd_op
```

Verify:

```bash
cmd_op --version
```

## First document

```bash
cmd_op create deck.pptx
cmd_op add deck.pptx / --type slide --prop title="Hello, World!"
cmd_op view deck.pptx screenshot -o deck.png
```

Open `deck.png`. No PowerPoint or Office installation is involved.

Live preview:

```bash
cmd_op watch deck.pptx
```

Then open <http://localhost:26315>; every edit refreshes the preview.

## MCP

Auto-register for a known client:

```bash
cmd_op mcp cursor
```

Also supported: `claude`, `vscode`, `lmstudio`, `opencode`.

Generic configuration:

```json
{
  "mcpServers": {
    "cmd_op": {
      "command": "cmd_op",
      "args": ["mcp"]
    }
  }
}
```

Without the binary installed:

```json
{
  "mcpServers": {
    "cmd_op": {
      "command": "npx",
      "args": ["-y", "cmd_op", "mcp"]
    }
  }
}
```

## SDKs

Python:

```bash
pip install cmd-op-sdk
```

Node:

```bash
npm install cmd-op-sdk
```

Both use a resident pipe, so repeated edits do not spawn a process per call. See the repository README for the API and examples.

## Next

- [Architecture](Architecture)
- [FAQ](FAQ)
- [Command reference](https://github.com/karlmoriaty/office-command-operate/blob/main/docs/commands/README.md)
