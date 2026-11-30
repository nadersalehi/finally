# FinAlly — AI Trading Workstation

## Project Specification

## 1. Vision

FinAlly (Finance Ally) is a visually stunning AI-powered trading workstation that streams live market data, lets users trade a simulated portfolio, and integrates an LLM chat assistant that can analyze positions and execute trades on the user's behalf. It looks and feels like a modern Bloomberg terminal with an AI copilot.

This is the capstone project for an agentic AI coding course. It is built entirely by Coding Agents demonstrating how orchestrated AI agents can produce a production-quality full-stack application. Agents interact through files in `planning/`.

## 2. User Experience

### First Launch

The user runs a single Docker command (or a provided start script). A browser opens to `http://localhost:8000`. No login, no signup. They immediately see:

- A watchlist of 10 default tickers with live-updating prices in a grid
- $10,000 in virtual cash
- A dark, data-rich trading terminal aesthetic
- An AI chat panel ready to assist

### What the User Can Do

- **Watch prices stream** — prices flash green (uptick) or red (downtick) with subtle CSS animations that fade
- **View sparkline mini-charts** — price action beside each ticker in the watchlist, accumulated on the frontend from the SSE stream since page load (sparklines fill in progressively)
- **Click a ticker** to see a larger detailed chart in the main chart area
- **Buy and sell shares** — market orders only, instant fill at current price, no fees, no confirmation dialog
- **Monitor their portfolio** — a heatmap (treemap) showing positions sized by weight and colored by P&L, plus a P&L chart tracking total portfolio value over time
- **View a positions table** — ticker, quantity, average cost, current price, unrealized P&L, unrealized P&L % (vs average cost)
- **Chat with the AI assistant** — ask about their portfolio, get analysis, and have the AI execute trades and manage the watchlist through natural language
- **Manage the watchlist** — add/remove tickers manually or via the AI chat

### Visual Design

- **Dark theme**: backgrounds around `#0d1117` or `#1a1a2e`, muted gray borders, no pure black
- **Price flash animations**: brief green/red background highlight on price change, fading over ~500ms via CSS transitions
- **Connection status indicator**: a small colored dot visible in the header, driven by `EventSource.readyState`: OPEN = green (connected), CONNECTING = yellow (reconnecting), CLOSED = red (disconnected)
- **Professional, data-dense layout**: inspired by Bloomberg/trading terminals — every pixel earns its place
- **Desktop-only**: a fixed layout optimized for wide screens; no tablet or mobile layouts

### Color Scheme
- Accent Yellow: `#ecad0a`
- Blue Primary: `#209dd7`
- Purple Secondary: `#753991` (submit buttons)

## 3. Architecture Overview

### Single Container, Single Port

```
┌─────────────────────────────────────────────────┐
│  Docker Container (port 8000)                   │
│                                                 │
│  FastAPI (Python/uv)                            │
│  ├── /api/*          REST endpoints             │
│  ├── /api/stream/*   SSE streaming              │
│  └── /*              Static file serving        │
│                      (Next.js export)           │
│                                                 │
│  SQLite database (volume-mounted)               │
│  Background task: market data polling/sim       │
└─────────────────────────────────────────────────┘
```

- **Frontend**: Next.js with TypeScript, built as a static export (`output: 'export'`), served by FastAPI as static files
- **Backend**: FastAPI (Python), managed as a `uv` project
- **Database**: SQLite, single file at `db/finally.db`, volume-mounted for persistence
- **Real-time data**: Server-Sent Events (SSE) — simpler than WebSockets, one-way server→client push, works everywhere
- **AI integration**: LiteLLM → OpenRouter (Cerebras for fast inference), with structured outputs for trade execution
- **Market data**: Environment-variable driven — simulator by default, real data via Massive API if key provided

### Why These Choices

| Decision | Rationale |
|---|---|
| SSE over WebSockets | One-way push is all we need; simpler, no bidirectional complexity, universal browser support |
| Static Next.js export | Single origin, no CORS issues, one port, one container, simple deployment |
| SQLite over Postgres | No auth = no multi-user = no need for a database server; self-contained, zero config |
| Single Docker container | Students run one command; no docker-compose for production, no service orchestration |
| uv for Python | Fast, modern Python project management; reproducible lockfile; what students should learn |
| Market orders only | Eliminates order book, limit order logic, partial fills — dramatically simpler portfolio math |

---

## 4. Directory Structure

```
finally/
├── frontend/                 # Next.js TypeScript project (static export)
├── backend/                  # FastAPI uv project (Python)
│   └── app/
│       ├── market/           # Market data subsystem (complete)
│       └── db/               # Schema definitions, seed data, init logic
├── planning/                 # Project-wide documentation for agents
│   ├── PLAN.md               # This document
│   └── ...                   # Additional agent reference docs
├── scripts/
│   ├── start.sh              # Launch Docker container (macOS/Linux)
│   ├── stop.sh               # Stop Docker container (macOS/Linux)
│   ├── start_windows.ps1     # Launch Docker container (Windows PowerShell)
│   └── stop_windows.ps1      # Stop Docker container (Windows PowerShell)
├── test/                     # Playwright E2E tests + docker-compose.test.yml
├── db/                       # SQLite file location (db/finally.db; a named volume in Docker)
│   └── .gitkeep              # Directory exists in repo; finally.db is gitignored
├── Dockerfile                # Multi-stage build (Node → Python)
├── .env                      # Environment variables (gitignored, .env.example committed)
└── .gitignore
```

### Key Boundaries

- **`frontend/`** is a self-contained Next.js project. It knows nothing about Python. It talks to the backend via `/api/*` endpoints and `/api/stream/*` SSE endpoints. Internal structure is up to the Frontend Engineer agent.
- **`backend/`** is a self-contained uv project with its own `pyproject.toml`. It owns all server logic including database initialization, schema, seed data, API routes, SSE streaming, market data, and LLM integration. Internal structure is up to the Backend/Market Data agents.
- **`backend/app/db/`** contains schema SQL definitions and seed logic. The backend initializes the database at startup (FastAPI lifespan) — creating tables and seeding default data if the SQLite file doesn't exist or is empty.
- **`db/`** at the top level holds the SQLite file (`db/finally.db`). The backend resolves this path relative to its own source, not the working directory. The Docker image mirrors the repo layout, so in the container the path is `/app/db/finally.db`, on a named volume (§11).
- **`planning/`** contains project-wide documentation, including this plan. All agents reference files here as the shared contract.
- **`test/`** contains Playwright E2E tests and supporting infrastructure (e.g., `docker-compose.test.yml`). Unit tests live within `frontend/` and `backend/` respectively, following each framework's conventions.
- **`scripts/`** contains start/stop scripts that wrap Docker commands.

---

## 5. Environment Variables

```bash
# Required unless LLM_MOCK=true: OpenRouter API key for LLM chat functionality
OPENROUTER_API_KEY=your-openrouter-api-key-here

# Optional: Massive (Polygon.io) API key for real market data
# If not set, the built-in market simulator is used (recommended for most users)
MASSIVE_API_KEY=

# Optional: Set to "true" for deterministic mock LLM responses (testing)
LLM_MOCK=false
```

### Behavior

- If `MASSIVE_API_KEY` is set and non-empty → backend uses Massive REST API for market data
- If `MASSIVE_API_KEY` is absent or empty → backend uses the built-in market simulator
- If `LLM_MOCK=true` → backend returns deterministic mock LLM responses (for E2E tests)
- Locally, the backend loads `.env` from the project root, resolving the path relative to the backend source rather than the working directory, so it works when run from `backend/`. In Docker, variables come from `--env-file`; the image contains no `.env`.

---

## 6. Market Data

### Two Implementations, One Interface

Both the simulator and the Massive client implement the same abstract interface. The backend selects which to use based on the environment variable. All downstream code (SSE streaming, price cache, frontend) is agnostic to the source.

### Simulator (Default)

- Generates prices using geometric Brownian motion (GBM) with configurable drift and volatility per ticker
- Updates at ~500ms intervals
- Correlated moves across tickers (e.g., tech stocks move together)
- Occasional random "events" — sudden 2-5% moves on a ticker for drama
- Starts from realistic seed prices (e.g., AAPL ~$190, GOOGL ~$175, etc.)
- Runs as an in-process background task — no external dependencies

### Massive API (Optional)

- REST API polling (not WebSocket) — simpler, works on all tiers
- Polls for all tracked tickers (see Tracked Tickers) on a configurable interval
- Free tier (5 calls/min): poll every 15 seconds
- Paid tiers: poll every 2-15 seconds depending on tier
- Parses REST response into the same format as the simulator
- A newly added ticker has no price until the next poll (up to 15s on the free tier), and trades on it return 400 until then. This is accepted; the simulator is the default.

### Shared Price Cache

- A single background task (simulator or Massive poller) writes to an in-memory price cache
- The cache holds the latest price, previous price, and timestamp for each ticker
- SSE streams read from this cache and push updates to connected clients
- This architecture supports future multi-user scenarios without changes to the data layer

### Tracked Tickers

The market data source tracks the union of the watchlist and held positions, so every held ticker always has a price.

- At startup, the source starts with watchlist ∪ positions loaded from the database
- Adding a ticker to the watchlist calls `source.add_ticker()`. The simulator seeds a price into the cache immediately; Massive prices it on the next poll.
- After a watchlist removal or a sell to zero, call `source.remove_ticker()` only if the ticker is in neither the watchlist nor positions (it also evicts the ticker from the cache)

### SSE Streaming

- Endpoint: `GET /api/stream/prices`
- Long-lived SSE connection; client uses native `EventSource` API
- Every ~500ms the server checks the cache and, if anything changed, sends one event containing all tracked tickers, keyed by symbol
- The stream opens with `retry: 1000`, so the browser reconnects 1s after a drop (EventSource built-in retry)

Event payload. `timestamp` is Unix seconds; `change` and `change_percent` are relative to the previous tick, not the day; `direction` is `"up"`, `"down"`, or `"flat"`:

```text
data: {"AAPL": {"ticker": "AAPL", "price": 190.52, "previous_price": 190.41, "timestamp": 1764000000.5, "change": 0.11, "change_percent": 0.0578, "direction": "up"}, "GOOGL": {...}}
```

---

## 7. Database

### SQLite, Initialized at Startup

At startup (FastAPI lifespan), the backend opens `db/finally.db` at the repo root (§4). If the file doesn't exist or tables are missing, it creates the schema and seeds default data. This means:

- No separate migration step
- No manual database setup
- Fresh Docker volumes start with a clean, seeded database automatically

### Schema

All tables include a `user_id` column defaulting to `"default"`. This is hardcoded for now (single-user) but enables future multi-user support without schema migration.

All timestamps are ISO 8601 UTC strings (e.g., `2026-11-24T15:04:05Z`). Append-only tables (`trades`, `portfolio_snapshots`, `chat_messages`) use `INTEGER PRIMARY KEY`, which SQLite assigns automatically in insertion order.

Money is stored as `REAL`. Float rounding noise is harmless in a simulation, so values are rounded to cents only for display; no `Decimal` handling.

**users_profile** — User state (cash balance)
- `id` TEXT PRIMARY KEY (default: `"default"`)
- `cash_balance` REAL (default: `10000.0`)
- `created_at` TEXT (ISO timestamp)

**watchlist** — Tickers the user is watching
- `id` TEXT PRIMARY KEY (UUID)
- `user_id` TEXT (default: `"default"`)
- `ticker` TEXT
- `added_at` TEXT (ISO timestamp)
- UNIQUE constraint on `(user_id, ticker)`

**positions** — Current holdings (one row per ticker per user; the row is deleted when quantity reaches zero)
- `id` TEXT PRIMARY KEY (UUID)
- `user_id` TEXT (default: `"default"`)
- `ticker` TEXT
- `quantity` REAL (fractional shares supported)
- `avg_cost` REAL (weighted average; recomputed on buy, unchanged on sell)
- `updated_at` TEXT (ISO timestamp)
- UNIQUE constraint on `(user_id, ticker)`

**trades** — Trade history (append-only log)
- `id` INTEGER PRIMARY KEY
- `user_id` TEXT (default: `"default"`)
- `ticker` TEXT
- `side` TEXT (`"buy"` or `"sell"`)
- `quantity` REAL (fractional shares supported)
- `price` REAL
- `executed_at` TEXT (ISO timestamp)

**portfolio_snapshots** — Portfolio value over time (for P&L chart). Recorded at startup, every 30 seconds by a background task, and immediately after each trade execution. No downsampling (~2,900 rows/day is fine for SQLite).
- `id` INTEGER PRIMARY KEY
- `user_id` TEXT (default: `"default"`)
- `total_value` REAL
- `recorded_at` TEXT (ISO timestamp)

**chat_messages** — Conversation history with LLM
- `id` INTEGER PRIMARY KEY
- `user_id` TEXT (default: `"default"`)
- `role` TEXT (`"user"` or `"assistant"`)
- `content` TEXT
- `actions` TEXT (JSON action results, same shape as `actions` in the `POST /api/chat` response (§8); null for user messages)
- `created_at` TEXT (ISO timestamp)

### Default Seed Data

- One user profile: `id="default"`, `cash_balance=10000.0`
- Ten watchlist entries: AAPL, GOOGL, MSFT, AMZN, TSLA, NVDA, META, JPM, V, NFLX

---

## 8. API Endpoints

All REST bodies are JSON. Timestamps are ISO 8601 UTC strings.

**Errors**: business-rule failures (invalid ticker, insufficient cash or shares, no price yet) return **400** with FastAPI's default shape, e.g. `{"detail": "Insufficient cash: need $1905.20, have $1000.00"}`. Malformed request bodies get FastAPI's default **422**.

**Tickers** in any request are uppercased and must match `^[A-Z.]{1,6}$` (400 otherwise). There is no existence check: the simulator invents a price for any symbol, and under Massive an unknown symbol simply never receives a price.

### Market Data
| Method | Path | Description |
|--------|------|-------------|
| GET | `/api/stream/prices` | SSE stream of live price updates (payload in §6) |

### Portfolio
| Method | Path | Description |
|--------|------|-------------|
| GET | `/api/portfolio` | Current positions, cash balance, total value, unrealized P&L |
| POST | `/api/portfolio/trade` | Execute a trade; returns the updated portfolio |
| GET | `/api/portfolio/history` | Portfolio value snapshots over time (for P&L chart) |

`GET /api/portfolio` response (also returned by `POST /api/portfolio/trade`):

```json
{
  "cash_balance": 8094.80,
  "total_value": 10017.60,
  "unrealized_pnl": 17.60,
  "positions": [
    {"ticker": "AAPL", "quantity": 10, "avg_cost": 190.52, "current_price": 192.28,
     "market_value": 1922.80, "unrealized_pnl": 17.60, "unrealized_pnl_percent": 0.92}
  ]
}
```

`POST /api/portfolio/trade` request: `{"ticker": "AAPL", "side": "buy", "quantity": 10}`

- `quantity` must be > 0; fractional quantities allowed; no rounding
- Fills at the current cached price; 400 if the ticker has no cached price yet
- Buy: a ticker not on the watchlist is added to it first (§6 Tracked Tickers); 400 if cost exceeds cash
- Sell: 400 if quantity exceeds shares held; the position row is deleted at zero
- Records a `trades` row and a portfolio snapshot

`GET /api/portfolio/history` response, oldest first:

```json
[{"total_value": 10000.00, "recorded_at": "2026-11-24T15:00:00Z"}, {"total_value": 10017.60, "recorded_at": "2026-11-24T15:00:30Z"}]
```

### Watchlist
| Method | Path | Description |
|--------|------|-------------|
| GET | `/api/watchlist` | Current watchlist tickers with latest prices |
| POST | `/api/watchlist` | Add a ticker: `{"ticker": "PYPL"}`; returns the updated watchlist |
| DELETE | `/api/watchlist/{ticker}` | Remove a ticker; returns the updated watchlist. A held ticker stays tracked for pricing (§6). |

Both writes are idempotent: adding a ticker already on the list, or removing one that isn't, returns 200 with the current watchlist. This keeps LLM-driven changes from producing spurious errors.

`GET /api/watchlist` response, in the order added. `price` is null until the ticker's first price arrives:

```json
[{"ticker": "AAPL", "price": 190.52}, {"ticker": "PYPL", "price": null}]
```

### Chat
| Method | Path | Description |
|--------|------|-------------|
| GET | `/api/chat` | Conversation history: the last 50 messages, oldest first |
| POST | `/api/chat` | Send a message; returns the assistant reply with per-action results |

`POST /api/chat` request: `{"message": "Buy 10 AAPL and 100 TSLA, and watch PYPL"}`. Response:

```json
{
  "message": "Buying 10 AAPL and 100 TSLA, and adding PYPL to your watchlist.",
  "actions": {
    "trades": [
      {"ticker": "AAPL", "side": "buy", "quantity": 10, "status": "executed", "price": 190.52, "error": null},
      {"ticker": "TSLA", "side": "buy", "quantity": 100, "status": "failed", "price": null, "error": "Insufficient cash: need $24510.00, have $8094.80"}
    ],
    "watchlist_changes": [
      {"ticker": "PYPL", "action": "add", "status": "executed", "error": null}
    ]
  }
}
```

`status` is `"executed"` or `"failed"`; `price` is the fill price (null on failure); `error` is null on success. The `actions` object is stored as-is in `chat_messages.actions`.

`GET /api/chat` response:

```json
[
  {"role": "user", "content": "Buy 10 AAPL", "actions": null, "created_at": "2026-11-24T15:00:00Z"},
  {"role": "assistant", "content": "Buying 10 shares of AAPL.", "actions": {"trades": [...], "watchlist_changes": []}, "created_at": "2026-11-24T15:00:01Z"}
]
```

### System
| Method | Path | Description |
|--------|------|-------------|
| GET | `/api/health` | Health check (for Docker/deployment): `{"status": "ok"}` |

---

## 9. LLM Integration

When writing code to make calls to LLMs, use cerebras-inference skill to use LiteLLM via OpenRouter to the `openrouter/openai/gpt-oss-120b` model with Cerebras as the inference provider. Structured Outputs should be used to interpret the results.

Use LiteLLM's async `acompletion()`, with the same arguments as the skill's `completion()` examples. A synchronous call inside an async route blocks the event loop, pausing the simulator and every SSE stream until the LLM responds.

There is an OPENROUTER_API_KEY in the .env file in the project root.

### How It Works

When the user sends a chat message, the backend:

1. Loads the user's current portfolio context (cash, positions with P&L, watchlist with live prices, total portfolio value)
2. Loads the last 20 messages from `chat_messages`, including each assistant message's action results
3. Constructs a prompt with a system message, portfolio context, conversation history, and the user's new message
4. Calls the LLM via LiteLLM → OpenRouter, requesting structured output, using the cerebras-inference skill
5. Parses the complete structured JSON response
6. Executes each trade and watchlist change in order, recording a result per action (`executed`, or `failed` with an error)
7. Stores the user message, and the assistant message with its action results, in `chat_messages`
8. Returns the message and action results to the frontend (§8); no token-by-token streaming, since Cerebras inference is fast enough that a loading indicator is sufficient

If the LLM call fails (timeout, API error, missing key, malformed JSON), the backend returns HTTP 200 with an assistant message describing the problem and no actions, so the chat UI flow is unchanged.

### Structured Output Schema

The LLM is instructed to respond with JSON matching this schema:

```json
{
  "message": "Your conversational response to the user",
  "trades": [
    {"ticker": "AAPL", "side": "buy", "quantity": 10}
  ],
  "watchlist_changes": [
    {"ticker": "PYPL", "action": "add"}
  ]
}
```

- `message` (required): The conversational text shown to the user
- `trades` (required; empty array when there are none): Array of trades to auto-execute. Each trade follows the same rules as manual trades (§8), including sufficient cash for buys, sufficient shares for sells, and auto-adding a bought ticker to the watchlist
- `watchlist_changes` (required; empty array when there are none): Array of watchlist modifications

All three fields are required because strict structured-output schemas generally expect every property to be listed as required, and it removes `None` handling.

### Auto-Execution

Trades specified by the LLM execute automatically — no confirmation dialog. This is a deliberate design choice:
- It's a simulated environment with fake money, so the stakes are zero
- It creates an impressive, fluid demo experience
- It demonstrates agentic AI capabilities — the core theme of the course

The LLM writes its message before its actions execute, so it cannot know whether they succeed, and there is no second LLM call. Instead, each action's result (`executed`, or `failed` with an error such as insufficient cash) is returned alongside the message, and the frontend shows failures inline. The results are stored in `chat_messages.actions`, so the LLM sees them in the conversation history on the next turn.

### System Prompt Guidance

The LLM should be prompted as "FinAlly, an AI trading assistant" with instructions to:
- Analyze portfolio composition, risk concentration, and P&L
- Suggest trades with reasoning
- Execute trades when the user asks or agrees
- Manage the watchlist proactively
- Be concise and data-driven in responses
- Always respond with valid structured JSON

### LLM Mock Mode

When `LLM_MOCK=true`, the backend returns deterministic mock responses instead of calling OpenRouter. This enables:
- Fast, free, reproducible E2E tests
- Development without an API key
- CI/CD pipelines

Mock behavior: if the user message contains "buy" (case-insensitive), return a fixed message plus a buy of 1 share of AAPL; otherwise return a fixed message with no actions. Mock responses go through the same execution and storage path as real ones.

---

## 10. Frontend Design

### Layout

The frontend is a single-page application with a dense, terminal-inspired layout. The specific component architecture and layout system is up to the Frontend Engineer, but the UI should include these elements:

- **Watchlist panel** — grid/table of watched tickers with: ticker symbol, current price (flashing green/red on change), change % since session start (computed on the frontend from the first SSE price received for each ticker), and a sparkline mini-chart (accumulated from SSE since page load)
- **Main chart area** — larger chart for the currently selected ticker, showing price over time from the same SSE-accumulated buffer as the sparklines (empty on page load, fills in; there is no historical price endpoint). Clicking a ticker in the watchlist selects it here.
- **Portfolio heatmap** — treemap visualization where each rectangle is a position, sized by portfolio weight, colored by P&L (green = profit, red = loss). With no positions, show a "No positions" placeholder; cash is not a tile.
- **P&L chart** — line chart showing total portfolio value over time, using data from `portfolio_snapshots`
- **Positions table** — tabular view of all positions: ticker, quantity, avg cost, current price, unrealized P&L, unrealized P&L % (`(current − avg_cost) / avg_cost`, the API's `unrealized_pnl_percent`). Current price and P&L update live from SSE.
- **Trade bar** — simple input area: ticker field, quantity field, buy button, sell button. Market orders, instant fill.
- **AI chat panel** — docked/collapsible sidebar. Message input, scrolling conversation history (loaded from `GET /api/chat` on page load), loading indicator while waiting for LLM response. Trade executions and watchlist changes shown inline as confirmations; failed actions shown inline with their error.
- **Header** — portfolio total value (updating live), connection status indicator, cash balance

### Technical Notes

- Use `EventSource` for SSE connection to `/api/stream/prices`
- Charts: Recharts for the main chart, P&L chart, and treemap. Sparklines are plain SVG `<polyline>` elements. Each ticker has one price buffer, capped at ~500 points, that feeds both its sparkline and the main chart.
- Live values are computed on the frontend: total value = cash + Σ quantity × latest SSE price, and position P&L likewise. Refetch `/api/portfolio` after any trade, or after any chat response with actions (plus `/api/watchlist` when watchlist changes occurred).
- Price flash effect: on receiving a new price, briefly apply a CSS class with background color transition, then remove it
- All API calls go to the same origin (`/api/*`); no CORS configuration and no `next dev` proxy
- Development runs against the built export served by FastAPI: run `npm run build` in `frontend/` (output in `frontend/out/`), start the backend from `backend/` with uvicorn, and open `http://localhost:8000`. Rebuild to see frontend changes.
- Tailwind CSS for styling with a custom dark theme

---

## 11. Docker & Deployment

### Multi-Stage Dockerfile

```
Stage 1: Node 26 slim (current LTS)
  - Copy frontend/
  - npm install && npm run build (static export to frontend/out/)

Stage 2: Python 3.14 slim
  - Install uv
  - Copy backend/ to /app/backend
  - uv sync --frozen --no-dev (dependencies from the lockfile, without the dev group)
  - Copy the export to /app/frontend/out (same relative layout as the repo)
  - Expose port 8000
  - CMD: uvicorn serving the FastAPI app from /app/backend
```

FastAPI serves the static frontend files and all API routes on port 8000. The backend finds the export at `<repo>/frontend/out`, resolved relative to its own source, so the same code works locally and in the container. It mounts the export at `/` with `StaticFiles(html=True)` after all `/api` routes. It mounts only if the directory exists, so the backend also runs without a frontend build (e.g., for backend tests).

### Docker Volume

The SQLite database persists via a named Docker volume:

```bash
docker run -v finally-data:/app/db -p 8000:8000 --env-file .env finally
```

The named volume `finally-data` is mounted at `/app/db`. Because the container mirrors the repo layout, the backend's database path (`<repo>/db/finally.db`) resolves to `/app/db/finally.db`, on the volume.

### Start/Stop Scripts

**`scripts/start.sh`** (macOS/Linux):
- Builds the Docker image if not already built (or if `--build` flag passed)
- Runs the container with the volume mount, port mapping, and `.env` file
- Prints the URL to access the app
- Optionally opens the browser

**`scripts/stop.sh`** (macOS/Linux):
- Stops and removes the running container
- Does NOT remove the volume (data persists)

**`scripts/start_windows.ps1`** / **`scripts/stop_windows.ps1`**: PowerShell equivalents for Windows.

All scripts should be idempotent — safe to run multiple times.

### Optional Cloud Deployment

The container is designed to deploy to AWS App Runner, Render, or any container platform. A Terraform configuration for App Runner may be provided in a `deploy/` directory as a stretch goal, but is not part of the core build.

There is no authentication, so anyone who finds a public URL can trade and chat, spending the OpenRouter key's credits. Deploy with `LLM_MOCK=true` or behind the platform's access controls. Localhost use is unaffected.

---

## 12. Testing Strategy

### Unit Tests (within `frontend/` and `backend/`)

**Backend (pytest)**:
- Market data: simulator generates valid prices, GBM math is correct, Massive API response parsing works, both implementations conform to the abstract interface
- Portfolio: trade execution logic, P&L calculations, edge cases (selling more than owned, buying with insufficient cash, selling at a loss)
- LLM: structured output parsing handles all valid schemas, graceful handling of malformed responses, trade validation within chat flow
- API routes: correct status codes, response shapes, error handling

**Frontend (React Testing Library or similar)**:
- Price flash animation triggers correctly on price changes
- Portfolio display calculations (live total value, P&L, change % since session start)
- Chat message rendering, loading state, and inline action results (including failures)
- Connection status indicator reflects `EventSource.readyState`

Watchlist CRUD is covered end to end by the E2E suite.

### E2E Tests (in `test/`)

**Infrastructure**: A separate `docker-compose.test.yml` in `test/` that spins up the app container plus a Playwright container. This keeps browser dependencies out of the production image.

**Environment**: Tests run with `LLM_MOCK=true` by default for speed and determinism.

**Key Scenarios**:
- Fresh start: default watchlist appears, $10k balance shown, prices are streaming
- Add and remove a ticker from the watchlist
- Buy shares: cash decreases, position appears, portfolio updates
- Sell shares: cash increases, position updates or disappears
- Portfolio visualization: each heatmap tile's color matches the sign of its displayed P&L (simulator prices are random, so the sign itself can't be predicted); P&L chart has data points
- AI chat (mocked): send a message, receive a response, trade execution appears inline
