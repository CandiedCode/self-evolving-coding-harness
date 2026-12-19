# MCP: Model Context Protocol

> Back to [plan.md](plan.md)

## 1. What it is
MCP is an open protocol (introduced by Anthropic, now broadly adopted) that standardizes how AI applications connect to **external tools, data and prompts**. One server can be used by any MCP-capable client (Claude Code, Cursor, Copilot, Hermes, …), so you no longer need a custom integration per agent per tool.

**How the professor described it** in the intro call: harnesses integrate with *"different APIs, MCPs, different endpoints"*. They'll send material on *"Cordis and APM and MCP"*.

## 2. Role in a self-evolving harness
**Layer: tools / integrations.** The harness's hands. MCP servers can be declared and pinned through APM (`dependencies.mcp`). A self-evolving harness may **evolve tool descriptions**, which Hermes self-evolution does, or decide which servers to enable.

## 3. Key concepts
| Term | Meaning |
|---|---|
| **Host** | The AI app (e.g. Claude Code) |
| **Client** | A connector inside the host, one per server |
| **Server** | Exposes capabilities |
| **Tools** | Functions the model can call (JSON-schema input) |
| **Resources** | Readable data (files, DB rows) by URI |
| **Prompts** | Reusable prompt templates exposed by the server |
| **Transports** | `stdio` (local subprocess) and Streamable HTTP (remote) |
| **JSON-RPC 2.0** | Wire format. Lifecycle: `initialize` → capability negotiation → requests/notifications |
| Client features | sampling (server asks the host's LLM), roots, elicitation |

## 4. How it works
```
Host (agent) ── client ──JSON-RPC over stdio/HTTP──> MCP server ──> GitHub / DB / filesystem / ...
   tools/list → model picks tool → tools/call {name, args} → result → back into context
```

## 5. Quickstart / reference
Python server (official SDK, FastMCP style):
```python
# pip install "mcp[cli]"
from mcp.server.fastmcp import FastMCP
mcp = FastMCP("demo")

@mcp.tool()
def run_tests(path: str) -> str:
    """Run pytest on a path and return the summary."""
    import subprocess
    return subprocess.run(["pytest", "-q", path], capture_output=True, text=True).stdout[-2000:]

if __name__ == "__main__":
    mcp.run()   # stdio
```
Add it to Claude Code: `claude mcp add demo -- python server.py`
Debug with the Inspector: `npx @modelcontextprotocol/inspector python server.py`

Useful servers for a coding harness: GitHub (`github/github-mcp-server`), filesystem, git.

## 6. Links
- Site & docs: https://modelcontextprotocol.io
- Specification: https://modelcontextprotocol.io/specification
- GitHub org (SDKs, servers, inspector): https://github.com/modelcontextprotocol
- Python SDK: https://github.com/modelcontextprotocol/python-sdk
- TypeScript SDK: https://github.com/modelcontextprotocol/typescript-sdk
- Reference servers: https://github.com/modelcontextprotocol/servers
- GitHub MCP server: https://github.com/github/github-mcp-server

## 7. Open questions
- [ ] Which MCP servers come with the professor's package?
- [ ] Are tools registered as Cordis plugins (`ctx.tools.register`) that wrap MCP servers?
