Free hosting providers:
- [Cloudflare](https://www.cloudflare.com/) - our pick, for serving web and mcp, we can also serve smartcard json.
- [Vercel](https://vercel.com/)
- [Render](https://render.com/)

Source code repositories, version controlled open source code and AI instructions; as well as obsidian-like md data trees with main readme files:
- [Github](https://github.com/)

Static html, js, css hosting which can be used for custom content, design and layout with manual administration and verification:
- [NeoCities](https://neocities.org/)

> can cloudflare serve two mcps, one web server, web interface and json flashcard stream from one github repo, in one deployment, with all links, connection types correct, and same python framework sharing common parts and data and users?

**Yes, Cloudflare can serve all of those components from a single GitHub repository and one deployment using a Python Worker.** With [Python Workers](https://cloudflare.com), you can mount multiple ASGI sub-applications inside one unified [FastAPI](https://cloudflare.com) application, sharing the same core Python modules, database bindings, and user authentication layer.

### Architecture Breakdown
A single `wrangler.jsonc` deployment handles routing, static assets, and backend protocols through one entry point:

*   **Shared Core & Users.** Your repository holds common Python modules for business logic, database queries, and auth middleware. You can bind Cloudflare **D1** (SQL), **KV**, or **Hyperdrive** (external Postgres/MySQL) directly to the Worker so every route reads and writes to the exact same user and flashcard data.
*   **Two MCP Servers.** Using the official Python `mcp` SDK or `FastMCP` (with Streamable HTTP transport), you create two separate MCP server instances. You mount them onto distinct sub-paths inside your main FastAPI app, such as `/mcp/alpha` and `/mcp/beta`, so both endpoints remain isolated yet share your core Python functions.
*   **Web Server & JSON Stream.** Standard FastAPI routes handle your REST API endpoints and JSON flashcard streaming (`StreamingResponse` using NDJSON or Server-Sent Events). Because they live in the same ASGI app, all internal URLs and CORS rules stay aligned.
*   **Web Interface.** Build your frontend (React, Vue, or vanilla HTML/JS) during the GitHub CI/CD build step and serve it through Cloudflare's `ASSETS` binding. Cloudflare serves static UI files from its global edge cache while passing `/api/*` and `/mcp/*` traffic directly to your Python Worker.

### Important Constraints to Plan For
While this unified setup works cleanly, running a full Python stack on Workers has a few platform limits:

*   **Workers Paid Plan Required.** Bundling FastAPI, Pydantic, and MCP libraries exceeds the 3 MB compressed size limit of the Cloudflare Free tier. You will need the \$5/month Workers Paid plan to deploy the bundle.
*   **Stateless Connections.** Standard Workers are stateless across requests. Use **Streamable HTTP** rather than legacy long-lived SSE sessions for your MCP servers. If you need persistent state or WebSockets across connections, route stateful sessions to a Cloudflare **Durable Object**.
*   **CPU Execution Limits.** Paid Workers allow up to 30 seconds of CPU time per HTTP request by default (configurable up to 5 minutes). Keep individual flashcard stream chunks and MCP tool calls fast and async so you do not hit memory or timeout ceilings.

### Recommended Repository Layout
```text
├── frontend/               # Web interface source (built to dist/)
├── src/
│   ├── core/               # Shared DB models, auth, and flashcard logic
│   ├── mcp_one.py          # First MCP server instance
│   ├── mcp_two.py          # Second MCP server instance
│   └── main.py             # Main FastAPI app mounting everything
├── pyproject.toml          # Python dependencies (fastapi, mcp, etc.)
└── wrangler.jsonc          # Single deployment & GitHub integration config
```
