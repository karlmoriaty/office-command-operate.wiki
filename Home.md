# cmd_op wiki

**The Office suite built for AI agents.** Create, read, and edit `.docx`, `.xlsx`, and `.pptx` from one self-contained binary — deterministic JSON, built-in HTML/PNG rendering, no Microsoft Office required.

## Start here

| If you want to... | Read |
|---|---|
| Install and make your first document | [Getting Started](Getting-Started) |
| Wire cmd_op into Claude, Cursor, or VS Code | [Getting Started](Getting-Started#mcp) |
| Understand the design | [Architecture](Architecture) |
| Check a behavior or limitation | [FAQ](FAQ) |
| Help maintain the project | [Contributing](Contributing) |

## What it is

- One binary for Word, Excel, and PowerPoint.
- Runs headless on Linux and Windows; no Office, Python, or COM.
- Every command answers with deterministic JSON and stable DOM paths.
- `view html`, `view screenshot`, and `watch` render the real layout, so an agent can close the render → look → fix loop.
- 350+ Excel functions evaluate on write.
- Apache-2.0.

## Links

- Repository: https://github.com/karlmoriaty/office-command-operate
- Documentation (canonical): https://github.com/karlmoriaty/office-command-operate/tree/main/docs
- Website: https://karlmoriaty.github.io/office-command-operate/
- npm: https://www.npmjs.com/package/cmd_op
- PyPI: https://pypi.org/project/cmd-op-sdk/
- MCP registry: https://registry.modelcontextprotocol.io/v0/servers?search=cmd_op&version=latest
- Glama: https://glama.ai/mcp/servers/karlmoriaty/office-command-operate

## Wiki scope

The canonical reference lives in [`docs/`](https://github.com/karlmoriaty/office-command-operate/tree/main/docs) and changes through pull requests. This wiki is a curated entry point: quick starts, common questions, and pointers. If a wiki page and `docs/` disagree, `docs/` wins.
