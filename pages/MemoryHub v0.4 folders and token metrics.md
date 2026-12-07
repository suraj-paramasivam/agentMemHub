# MemoryHub v0.4

- Sidebar folders organize pages without renaming their Markdown files or changing links and MCP identifiers. Known Claude Code, Codex, and ChatGPT archives are grouped by source.
- The token metrics dashboard compares retrieved excerpts against the same full source pages, using a four-UTF-8-bytes-per-token estimate. Browser and MCP search counters share a local vault database.
- The stdio server explicitly reads UTF-8. Already-running MCP clients need to reconnect to load the updated Python code.