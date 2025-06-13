
# Welcome to the `mcp-server-for-db` Wiki!

This wiki explains the architecture of the `mcp-server-for-db`, a lightweight server that exposes SQL database access via the Model Context Protocol (MCP). It enables external LLMs or agents to interact with a database through tool calls, without embedding AI logic inside the server.

---

## 🧭 High-Level Architecture

```mermaid
graph TD
    subgraph Client Side
        A[LLM / MCP Client]
        A -->|JSON-RPC Tool Call<br/>(e.g., execute_query)| B[MCP Server]
    end

    subgraph Server Side
        B -->|Validates SQL & Executes| C[Database Adapter]
        C -->|Query Execution| D[(SQL Database)]
        D -->|Results| C
        C -->|Structured Response| B
    end

    B -->|Returns JSON-RPC Response| A
```

---

### 🔄 Flow Description

1. **LLM or Agent** (MCP client) generates a tool invocation such as `tools/execute_query` or `resources/get`.
2. **MCP Server** receives the request and dispatches the appropriate tool or resource.
3. The **Database Adapter** executes SQL or retrieves metadata using SQLAlchemy.
4. The **SQL Database** processes the query and returns results.
5. Results flow back up to the LLM or interface for natural language interpretation or display.

---

### ✅ Key Characteristics

- No LLM or language model is embedded in the server.
- All intelligence (SQL generation, prompt handling) lives in the **MCP client** or LLM agent.
- The server focuses purely on safe, schema-aware SQL execution via a tool interface.
- Tools (`execute_query`, `validate_sql`), resources (`db://schema`, `db://tables`), and prompts (`sql-tips`, `example-queries`) are all registered using `FastMCP`.

---

### 🧠 Ideal Use Cases

- Plug into ChatGPT-like agents or local LLMs for natural language SQL access.
- Connect VSCode/Cursor/Windsurf IDEs via tool-based database introspection.
- Serve as a middleware API to expose SQL query execution in an AI-native format.

---

Created by **devsen** ✨
