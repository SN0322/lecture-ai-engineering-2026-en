# Lecture 06 answers

## Exercises

<!-- Paste the original [tool call] lines. Leave unfinished steps blank. -->

- Tool name in STEP 1 — `glossary_search_glossary`
- STEP 2 [tool call] — `glossary_search_glossary({'query': 'homework'})`
- STEP 3 [tool call] — `fetch_fetch({'url': 'https://modelcontextprotocol.io/', 'max_length': 5000})`
- STEP 4 [tool call] — `aws_aws___search_documentation({'search_phrase': 'Amazon S3 versioning overview', 'topics': ['general']})`
- Visible tool counts: 1 (`glossary`) → 2 (`+ fetch`) → 7 (`+ aws`)
- Observations and questions —
  - Unlike Lecture 05 (direct tool registration in the agent), Lecture 06 discovers tools from external MCP servers (`<server>_<tool>`), executing them on the server side while exposing the same name, description, and arguments to the model.
  - Both local command-started servers (`glossary`, `fetch`) and remote URL-connected servers (`aws`) attach seamlessly via `app/mcp_servers.json` without changing agent code.

## Homework

<!-- Complete one of the Basic, Implementation, or Advanced levels. -->

- Level attempted — Advanced
- What you did — Researched MCP server configuration in Gemini CLI and compared it with `app/mcp_servers.json`.
  - Date checked: 2026-11-30
  - References: `https://geminicli.com/docs/tools/mcp-server/`, `https://geminicli.com/docs/cli/tutorials/mcp-setup/`, `https://github.com/google-gemini/gemini-cli`

- Results —
(`app/mcp_servers.json` vs. Gemini CLI):

| Item | Lecture 06 (`app/mcp_servers.json`) | Gemini CLI |
|---|---|---|
| Config file | `app/mcp_servers.json` (`"mcpServers"`) | `~/.gemini/settings.json` or `.gemini/settings.json` (`"mcpServers"`), or `gemini mcp add` |
| Local server | `"command"` + `"args"` | `"command"` + `"args"` (stdio, plus optional `"env"`, `"cwd"`) |
| Remote server | `"url"` | `"url"` (SSE) and `"httpUrl"` (Streamable HTTP) |
| Scope | Project only | User-level (all projects) and project-level |

- Observations and questions —
  - Separating tool logic (`app/tools.py`) from MCP server publication (`app/mcp_server.py`) lets multiple agents and clients reuse the same tools.
  - The model only sees prefixed tool names, descriptions, and arguments—not whether execution happens locally or remotely.
  - Gemini CLI mirrors the `"mcpServers"` structure of `app/mcp_servers.json` while adding user/project scopes and separating SSE (`"url"`) from Streamable HTTP (`"httpUrl"`).
  - **Question:** How do MCP clients like Gemini CLI expose tool execution traces and debugging logs compared to this course's `--trace` flag?