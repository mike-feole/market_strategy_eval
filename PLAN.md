# Market Strategy Lab — Project Plan

## Goal

Experiment with trading strategies against actual market data via simulated
(paper) trading, observed through a containerized web UI.

## How It Works

1. User describes a strategy in English.
2. A coding agent reads this plan plus user input, implements the strategy
   and app, then presents the implementation for review.
3. After chat confirmation, the agent builds a Docker container running the app.
4. The app fetches market data from Finnhub at fixed times on trading days,
   evaluates the strategy, and simulates trades in a paper portfolio.
5. A web UI on a user-specified port shows positions, trades, charts, and P&L.

## Requirements

### Market Data

- Source: `finnhub-python` (Finnhub API). API token provided by the user
  later; must never be committed (env var or git-ignored config file).
- Universe: US equities, 1–5 symbols (list TBD — see Open Questions).
- Fetch times (America/New_York, DST-safe): **9:45 AM**, **12:00 noon**,
  **3:45 PM** ET — 15 min after open, midday, 15 min before close.
- Skip Saturdays, Sundays, and US market holidays.
- Finnhub free tier offers daily candles (intraday candles are paid):
  bootstrap price history with daily candles where available, then accumulate
  the app's own snapshots over time for charts.

### Strategy

- Defined in English by the user; the coding agent implements it in code.
- The agent must present the implemented strategy for review and receive chat
  confirmation **before** building the container.
- Long-only: sell signals with no open position are ignored.

### Simulation (Paper Trading)

- Live mode: each scheduled fetch evaluates the strategy against current data;
  trades are simulated immediately against the paper portfolio.
- Starting capital and position sizing: TBD (see Open Questions); must be
  configurable with sensible defaults.
- All state (snapshots, positions, trades, equity) persists in SQLite so the
  portfolio survives restarts.

### Web UI

- Stack: FastAPI + lightweight frontend (server-rendered or minimal JS;
  charts via a lightweight library such as lightweight-charts).
- Port: baked into a config file, provided by the user.
- Must display:
  - Current positions and cash
  - Trade history (timestamped buys/sells with prices)
  - Price charts with buy/sell markers, built from accumulated snapshots
  - Portfolio P&L summary / equity curve
  - Active strategy description and last-run status/errors
  - Latest raw market data snapshots

### Container

- Single Docker image, built only after strategy review is confirmed.
- Scheduler, API, and UI run together in the container.
- SQLite database stored on a mounted volume.

## Constraints

- Python; dependencies managed via `requirements.txt`.
- Finnhub API limits: don't over-engineer (small symbol count, few calls/day).
- Repo layout: agent's choice at build time, but PLAN.md, config, and app
  code must stay discoverable.
- **No real-money trading, ever.** Simulation only.

## Workflow (Agent Contract)

1. Read `PLAN.md` and the user's strategy description.
2. Implement the strategy and app per this plan.
3. Present a strategy implementation summary; wait for user confirmation.
4. Build the Docker image, run it on the user-specified port, verify the UI.

## Open Questions

- **Capital & sizing**: starting cash and per-trade sizing rule
  (suggested default: $10,000 cash, each buy uses a configurable % of cash).
- **Symbols**: which 1–5 tickers to track.
- **Holiday calendar**: static US market-holiday list vs. a library — agent
  proposes at review time.
- **Finnhub token**: how it will be delivered (env var vs. git-ignored config).
