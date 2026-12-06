# Muse iPhone Agent

A self-hosted remote [MCP](https://modelcontextprotocol.io) (Model Context Protocol) server that lets an AI agent securely interact with my iPhone — with narrow, explicitly scoped permissions and a human approval step for anything that touches the device.

The server runs on **Cloudflare Workers** and is **its own OAuth 2.0 authorization server**: I sign in with GitHub on its authorize page, clients register dynamically, and every token carries a small set of scopes. Read-only tools work with a read-only token; anything that changes state on the phone sits behind a separate write scope that I have deliberately **not** granted.

> **What is in this repository:** the MCP client (`src/mcp_client.py`), example tool-call payloads, and a full description of the server's design.
> **What is not:** the Cloudflare Worker server source. The server is a personal deployment; its architecture, tool surface, and security model are documented here, but the server code is not published at this time. Nothing in this repo contains a live endpoint or credential — the client is configured entirely through environment variables.

## Why

Personal AI agents are most useful when they can act on your own devices, but "give an agent access to my phone" is exactly the kind of thing that should be built with least-privilege scopes, an audit trail, and a human in the loop. This project is my working prototype of that pattern: an agent can *check* things freely, *request* a device read through a local approval window, and *cannot* send commands unless I explicitly widen its token.

## Architecture

```mermaid
flowchart LR
    A["AI agent / MCP host"] -->|"JSON-RPC over<br/>Streamable HTTP"| C["mcp_client.py<br/>(this repo)"]
    C -->|"HTTPS + OAuth 2.0<br/>Bearer token"| S["MCP server<br/>Cloudflare Worker"]
    S -->|"authorize / token /<br/>dynamic registration"| O["OAuth 2.0 server<br/>(same Worker,<br/>GitHub sign-in)"]
    S -->|"queued read request"| P["Pinky<br/>local gateway on Mac"]
    P -->|"local approval window<br/>must be open"| I["iPhone"]
    S -.->|"write commands<br/>(agent:write, not granted)"| P
```

- **Client** — a dependency-free Python 3 CLI (standard library only) that negotiates the MCP protocol version, lists tools, and calls them. Tool names are allow-listed client-side: a tool the server adds later stays blocked until its schema has been reviewed and its name added to `ALLOWED_TOOLS`.
- **Server** — a Cloudflare Worker exposing the MCP endpoint over Streamable HTTP. It verifies the bearer token and the scopes each tool requires before doing anything.
- **OAuth** — the Worker doubles as the authorization server (authorization-code flow with dynamic client registration, no client secret). Sign-in is delegated to GitHub.
- **Pinky** — a local gateway on my Mac. Device-touching reads are queued by the server and only executed while I keep a local approval window open on the Mac; the result is a completion state, not screenshots or raw on-screen text.

## Tools

| Tool | Scope | Status |
| --- | --- | --- |
| `get_agent_status` | `agent:read` | ✅ Implemented — read-only liveness/state probe, no arguments |
| `get_iphone_command_status` | `agent:read` | ✅ Implemented — status of a queued command, by ID |
| `request_pinky_clock` | `agent:read` + `pinky:clock:submit` | ✅ Implemented — one-time iPhone clock read via the Mac gateway; requires the local approval window to be open |
| `get_pinky_clock_status` | `agent:read` | ✅ Implemented — completion state of a clock request, by ID |
| `send_iphone_command` | `agent:write` | 🔒 Implemented server-side, **not enabled** — queues a notification or media-volume change; the write scope has not been granted to any client |

## Implemented vs. roadmap

**Implemented and verified in real use**

- MCP over Streamable HTTP with protocol-version negotiation (2025-11-25 / 2025-06-18 / 2025-03-26) and SSE result streaming
- OAuth 2.0 authorization server with GitHub sign-in and dynamic client registration
- Scoped tokens (`agent:read`, `pinky:clock:submit`); write scope exists but is ungranted
- End-to-end device read: server queue → Mac gateway claim → local approval → completion status
- Client-side tool allow-listing, redirect refusal on authenticated requests, and no automatic replay of failed writes

**Roadmap**

- Publish the Worker server source as a separate, cleaned-up repository
- Additional read-only device tools behind the same approval pattern
- A small status dashboard for queued requests

## Tech stack

- **Client:** Python 3 (standard library only — `urllib`, `json`, `argparse`)
- **Server:** Cloudflare Workers (workerd runtime), MCP over Streamable HTTP
- **Auth:** OAuth 2.0 (authorization code + dynamic client registration), GitHub as the identity provider
- **Local gateway:** a desktop app ("Pinky") on macOS that polls/claims queued requests

## Running the client

Requirements: Python 3.10+ and an MCP server deployment of your own (the server source is not included; see the architecture notes above to build an equivalent).

```bash
export MCP_SERVER_URL="https://your-worker.<your-subdomain>.workers.dev/mcp"
export MCP_ACCESS_TOKEN="<token issued by your server>"

# List the tools the server offers
python3 src/mcp_client.py list-tools

# Call a read-only tool (takes no arguments)
python3 src/mcp_client.py call-tool --name get_agent_status \
    --arguments-file examples/get_agent_status.args.json
```

Example payloads for the other tools live in `examples/`. Note that `send_iphone_command` will fail with a scope error unless your token carries `agent:write` — that is by design.

### One deployment gotcha

The server's Cloudflare zone blocks the default Python `urllib` browser signature with **Error 1010**, which looks like an auth failure but is not one. The client therefore sends an explicit `User-Agent` header. If you adapt this client and see unexplained 403s, check that header before you check your token.

## Security model

- **Least privilege by scope.** Reading status needs `agent:read`; submitting a clock read additionally needs `pinky:clock:submit`; changing anything on the device needs `agent:write`, which no deployed client currently holds.
- **Human approval for device access.** Clock reads only execute while a local approval window is open on the Mac. Queued requests expire unexecuted otherwise.
- **Minimal data return.** The clock flow returns a completion state — no screenshots, no raw screen text.
- **No replay of ambiguous writes.** Transport failures raise an error instead of retrying, so a command is never silently sent twice; state is re-read before any retry decision.
- **No secrets in this repo.** The endpoint and token come from environment variables; the published client contains no live URL, account identifier, or credential.

## License

MIT — see [LICENSE](LICENSE).
