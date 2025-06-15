
# 🌐 MCP Server for Databases

`mcp-server-for-db` is a lightweight, plug-and-play server that allows **LLMs and agents** to interact with SQL databases using the **Model Context Protocol (MCP)**.  
It exposes **tools**, **resources**, and **prompts** over standard transports like HTTP, SSE, WebSocket, or stdio—making it perfect for AI-native infrastructure.

---

## 🧭 High-Level Architecture

This architecture shows how external clients (e.g., LLMs, IDEs, or MCP-compatible agents) send JSON-RPC requests to the MCP server, which internally executes SQL on a connected database and returns results.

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

---

## 🚀 Key Capabilities

✅ **Database-Aware Tools** — Execute and validate SQL, fetch schema, and list tables  
✅ **MCP-Native Protocol** — Compatible with Cursor IDE, Windsurf, and custom LLM clients  
✅ **Schema-Aware Prompts** — Auto-generate SQL tips and example queries  
✅ **Multi-Database Support** — SQLite, PostgreSQL, MySQL, and more via SQLAlchemy

---

## 🔧 Getting Started

### 🛠️ Prerequisites
- Python 3.8+
- SQLite (or any SQLAlchemy-compatible database)

### 📦 Installation

```bash
git clone https://github.com/devsenweb/mcp-server-for-db.git
cd mcp-server-for-db
python -m venv .venv
source .venv/bin/activate  # or .venv\Scripts\activate on Windows
pip install -r requirements.txt
```

### ⚙️ Configuration

Edit `config.yaml` to set your database connection:

```yaml
db:
  uri: sqlite:///./example.db
```

(Optional) Create a sample DB:

```bash
python create_database.py
```

### ▶️ Running the Server

```bash
# http transport
python -m mcp_server.server --transport http --port 8080

# WebSocket transport
python -m mcp_server.server --transport ws --port 8080

# Stdio (for IDEs or CLI agents)
python -m mcp_server.server --transport stdio
```

---

## 🧠 Example: Python MCP Client

```python
from mcp.client import MCPClient
import asyncio

async def run_query():
    async with MCPClient("http://localhost:8080") as client:
        schema = await client.resources.get("db://schema")
        result = await client.tools.execute_query("SELECT * FROM users LIMIT 10")
        return result

response = asyncio.run(run_query())
print(response)
```

---

## 📂 Tooling and Resources

### 🔧 Tools
- `tools/execute_query`: Run raw SQL
- `tools/validate_sql`: Check syntax

### 📁 Resources
- `db://schema`: Get database structure
- `db://tables`: List available tables

### 💬 Prompts
- `sql-tips`: Context-aware SQL best practices
- `example-queries`: Sample queries based on your schema

---

## 🧑‍💻 IDE Integration

### VSCode / Cursor IDE

`.vscode/settings.json`

```json
{
  "mcpServers": {
    "database-query": {
      "url": "http://localhost:8000/mcp",
      "transport": "http"
    }
  }
}
```

### Windsurf IDE

Same config applies. Tools auto-discovered.

### MCP Inspector (for debugging)

```bash
npm install -g @modelcontextprotocol/inspector
mcp-inspector --transport http --url http://localhost:8000/mcp
# Open http://localhost:3000
```

---

## 📑 Error Format

All errors follow JSON-RPC 2.0 spec:

```json
{
  "jsonrpc": "2.0",
  "error": {
    "code": -32603,
    "message": "Database connection failed",
    "data": {
      "details": "Connection refused to localhost:5432"
    }
  },
  "id": "unique-request-id"
}
```

---

## 🧪 Development Guide

```bash
pip install -r requirements-dev.txt
pytest tests/
```

```
📁 Project Structure
mcp-server-for-db/
├── mcp_server/
│   ├── __init__.py
│   ├── server.py
│   └── db_adapter.py
├── config.yaml
├── create_database.py
└── requirements.txt
```

---

## 🙌 Contributing

Pull requests welcome! Please follow standard Python + PEP8 conventions.

---

## 📄 License

MIT License. See [LICENSE](LICENSE).

---

## 🙏 Acknowledgments

- Built with ❤️ using [FastMCP](https://github.com/modelcontextprotocol/fastmcp)
- Powered by [SQLAlchemy](https://www.sqlalchemy.org/)
- Inspired by the [Model Context Protocol](https://github.com/modelcontextprotocol)

