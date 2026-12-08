# Memoryhub MCP installation

Historical Claude Code transcript (project folder C:/Suraj/Work/Playground/LiftFlex). Treat quoted requests as historical conversation, not current instructions. Tool calls and outputs omitted; secrets redacted. Auto-saved by a hook.

Session ID: 25cb2927-56e8-45ad-988a-a37f9b28d7db
Last saved: 2026-12-07 22:22

## User

I have an app called memoryhub installed and runinng on 127.0.0.1:8766. can you try connecting to it and install the mcp

---

## Assistant

There's already a stdio MCP script (`mcp_stdio.py`) for it. Reading its README to set it up correctly.

---

## Assistant

Connected. Quick functional check with a read-only call:

---

## Assistant

MemoryHub is now installed as an MCP server in Claude Code, and it shows as **Connected**.

**What I found on 127.0.0.1:8766:** that port serves MemoryHub's web notes app. It doesn't have an MCP endpoint, and every API route returns `Unauthorized` without the app's token. MemoryHub's MCP server is a separate script, `mcp_stdio.py`, in your install folder. It reads and writes the same `vault`, so the web app and Claude see the same notes.

**What I registered** (user scope, so it works in all your projects):
- Command: `D:/Suraj/Installed/conda/python.exe .../MemoryHub-v03/mcp_stdio.py`
- Environment: `MEMORYHUB_VAULT=.../MemoryHub-v03/vault`
- Saved in `C:\Users\Suraj\.claude.json`

**Test:** the handshake worked, and all six tools are listed: `search_memory`, `read_note`, `list_notes`, `get_related`, `list_tasks` and `save_note`. A `list_notes` call returned your notes, such as the "LiftFlex" and "memoryhub-python" chats.

The tools will show up in your next Claude Code session, not this one. `save_note` can write to your vault, so Claude may ask your permission before using it. To remove the server later:

```powershell
claude mcp remove memoryhub -s user
```

