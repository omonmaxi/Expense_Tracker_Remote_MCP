# Expense Tracker MCP Server

A Python server that lets an MCP-compatible assistant record, list, and summarize expenses. You can ask an assistant to log a purchase or total your spending for a date range. The assistant calls a tool exposed through the Model Context Protocol (MCP), and the server runs the corresponding SQLite operation.

## What you can do

| Tool or resource | What it does |
| --- | --- |
| `add_expense` | Saves a date, amount, and category, with an optional subcategory and note. Returns the new expense ID. |
| `list_expenses` | Lists transactions in an inclusive date range, newest first. |
| `summarize` | Returns total spending and transaction counts by category for an inclusive date range. Accepts an optional category filter. |
| `expense:///categories` | Provides suggested categories from `categories.json`. The server accepts category names as supplied. |

Use `YYYY-MM-DD` for dates so SQLite can compare them consistently. Amounts are stored as numbers without a currency field.

## Run the server locally

Prerequisites include Python 3.11 or later, [uv](https://docs.astral.sh/uv/), and an MCP client that supports Streamable HTTP.

From the repository root, install the locked dependencies and start the server.

```bash
uv sync --locked
uv run python main.py
```

Configure your MCP client to connect to `http://localhost:8000/mcp`. Try these prompts with sample data.

- “Log 18.50 under Food & Dining for 2026-01-15. Add a note that says lunch.”
- “List my expenses from January 1 through January 31, 2026.”
- “Summarize my January 2026 expenses by category.”

## Connect a local client to a remote server

`proxy.py` is a bridge for clients configured to launch a local MCP process over standard input and output (stdio), such as a Claude Desktop local MCP configuration. The client starts the proxy, which forwards tool calls to the remote server over HTTP. The remote server performs the database operations.

1. Host the MCP server and obtain its Streamable HTTP endpoint.
2. Replace the example deployment URL in `proxy.py` with your endpoint.
3. Configure the client to run `uv --directory /absolute/path/to/repository run python proxy.py` as a local stdio server.

## Storage and deployment

The server creates its own `expenses.db` in the operating system's temporary directory. Files there may be cleared on restart or redeployment, depending on the host. Use sample data for demos. Durable storage would require configuring the database path and placing it on persistent storage.

The HTTP server listens on all interfaces and the application does not implement authentication. Use a trusted local environment for demos. Protect any hosted deployment with authentication before storing real expenses or exposing the endpoint.

## Repository layout

| File | Purpose |
| --- | --- |
| `main.py` | FastMCP server, expense tools, and asynchronous SQLite queries |
| `proxy.py` | Local stdio bridge to a remote MCP server |
| `categories.json` | Suggested expense categories |
| `pyproject.toml`, `uv.lock` | Project dependencies and lockfile |

See [LICENSE](LICENSE) for license terms.
