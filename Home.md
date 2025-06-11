Welcome to the mcp-server-for-db wiki!

# High Level Architecture

```mermaid
graph TD
    MCP-Client -->|natural language| MCP-Server
    MCP-Server -->|SQL generation| Local-LLM 
    MCP-Server -->|executes SQL| Database
    Database -->|results| MCP-Server
    MCP-Server -->|response| User
