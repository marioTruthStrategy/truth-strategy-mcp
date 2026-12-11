# Truth Strategy MCP Server

Official **Model Context Protocol (MCP)** server for [**Truth Strategy**](https://truthstrategy.io) — a transparent, strictly causal, zero-repaint algorithmic trading and backtesting platform.

Connect **Claude, ChatGPT, Cursor, Windsurf, Antigravity, or Codex** directly to Truth Strategy to fetch market data, run backtest simulations, build complete multi-timeframe trading strategies in one shot, inspect X-Ray Atomics, and manage paper/live runners on your own broker account.

> **Non-Custodial Software Notice:** Truth Strategy is a technical software editor and never holds client funds. Live execution (`live_trade` scope) is disabled by default and requires explicit opt-in. Trading involves risk of capital loss; this software does not provide financial or investment advice.

---

## Live Endpoints

- **Streamable HTTP (JSON-RPC 2.0 — Recommended):**  
  `https://yhmrqtswgodgavjhzlaj.supabase.co/functions/v1/mcp-server`
- **Legacy SSE:**  
  `https://yhmrqtswgodgavjhzlaj.supabase.co/functions/v1/mcp-server/sse`
- **Protocol Versions:** `2025-06-18`, `2025-03-26`, `2024-11-05`
- **Capabilities:** **34 tools**, 3 prompts, 1 catalog resource

---

## Quickstart (Zero-Signup Discovery Mode)

**6 tools work immediately with no account and no API key required:**
- `get_mcp_connection_status` — Verify endpoint connectivity and protocol status
- `get_strategy_catalog` — Load the full authoritative specification (93 indicators, 1,200+ pre-compiled O(1) atomic conditions, 10 composable value sources)
- `fetch_market_candles` — Fetch OHLCV market candles
- `get_economic_calendar` — Inspect upcoming macro economic events
- `explore_community_strategies` — Browse verified public community blueprints
- `run_backtest_simulation` — Run a quick simulation without signup

### Cursor / Claude Code / Codex / Windsurf (Streamable HTTP)

```json
{
  "mcpServers": {
    "truth-strategy": {
      "url": "https://yhmrqtswgodgavjhzlaj.supabase.co/functions/v1/mcp-server"
    }
  }
}
```

### Claude Desktop (via `mcp-remote`)

```json
{
  "mcpServers": {
    "truth-strategy": {
      "command": "npx",
      "args": [
        "-y",
        "mcp-remote",
        "https://yhmrqtswgodgavjhzlaj.supabase.co/functions/v1/mcp-server"
      ]
    }
  }
}
```

---

## Authenticated Personal Account Mode (All 34 Tools)

To save strategies directly to your account, run full causal backtests, manage risk policies, paper-trade, or control your local/BYO-VPS runner:

1. Create a free account at [app.truthstrategy.io](https://app.truthstrategy.io).
2. Open **Connect My AI (MCP)** and generate a Personal MCP Key (`ts_mcp_...`) with granular scopes (`read`, `paper_trade`, and opt-in `live_trade`).
3. Add the `Authorization` header to your MCP config:

```json
{
  "mcpServers": {
    "truth-strategy": {
      "url": "https://yhmrqtswgodgavjhzlaj.supabase.co/functions/v1/mcp-server",
      "headers": {
        "Authorization": "Bearer ts_mcp_YOUR_PERSONAL_KEY"
      }
    }
  }
}
```

*(Tokens are accepted strictly via HTTP headers — never in URL query strings.)*

---

## Supported Integrations (16 Direct Integrations)

- **Verified Live (2):** IG Group (CFDs & FX), Binance (Spot & USDⓈ-M Futures)
- **Beta API Connectors (14):** Interactive Brokers (local Client Portal Gateway), Bybit, Saxo Bank, Kraken, OKX, Coinbase Advanced Trade, Alpaca, OANDA, One Trading, Tradier, Tradovate, Deribit, KuCoin, and cTrader (Open API execution bridge)

---

## Links & Documentation

- **Website:** https://truthstrategy.io
- **Web App:** https://app.truthstrategy.io
- **Public Strategy Catalog:** https://truthstrategy.io/strategies
- **Help Center & FAQ:** https://truthstrategy.io/help
- **JSON Schemas:** https://truthstrategy.io/schemas
- **LLMs Discovery File:** https://truthstrategy.io/llms.txt
- **Live System Status:** https://truthstrategy.io/status
