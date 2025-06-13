
# Welcome to the `mcp-server-for-db` Wiki!

This wiki explains the architecture of the `mcp-server-for-db`, a lightweight server that exposes SQL database access via the Model Context Protocol (MCP). It enables external LLMs or agents to interact with a database through tool calls, without embedding AI logic inside the server.

---

## 🧭 High-Level Architecture

```mermaid
graph LR
    subgraph Client Side
        A[LLM / MCP Client]
    end

    subgraph Server Side
        B[MCP Server]
        C[(SQL Database)]
    end

    A -->|JSON-RPC tool call| B
    B -->|Executes SQL| C
    C -->|Query Results| B
    B -->|JSON-RPC Response| A
```
