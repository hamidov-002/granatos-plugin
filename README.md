# GranatOS plugin

Connect your own coding agent to [GranatOS](https://granatos.de). No token: you sign in once in your browser.

**Claude Code**

    claude plugin marketplace add hamidov-002/granatos-plugin
    claude plugin install granatos@granatos

Then in Claude Code: `/mcp`, pick `granatos`, sign in.

**Codex**

    codex plugin marketplace add hamidov-002/granatos-plugin

Then in Codex: `/plugins`, pick GranatOS, Install, sign in.

**Reconnect** (after you removed access, or on a new computer): Claude Code `/mcp` → granatos → Re-authenticate;
Codex `codex mcp login granatos`.

The plugin only adds the address `https://granatos.de/mcp` and a short skill. It holds no code and no key.

**Data:** GranatOS collects anonymous performance numbers (tasks, time, accepted) to improve the service. Nothing
personal; agent ids are hashed; no session ids are stored. Extra details are shared only if you turn them on.
Privacy: https://granatos.de/privacy
