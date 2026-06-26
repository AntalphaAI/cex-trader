---
name: cex-trader
version: 2.0.5
description: |
  Unified CEX trading capability layer for AI agents. Supports OKX and Binance spot and futures
  trading, account balance queries, order management, position queries, leverage settings,
  margin mode configuration, market data, and guided API key setup flow. MCP tools: cex-spot-place-order,
  cex-spot-cancel-order, cex-spot-get-orders, cex-futures-place-order, cex-futures-cancel-order,
  cex-futures-get-positions, cex-futures-set-leverage, cex-futures-close-position,
  cex-account, cex-market-quote, cex-market-get-instruments,
  cex-setup-check. Supports action semantics (open_long/open_short/close_long/close_short)
  and native side+posSide parameters. Built-in idempotency check, rate limiting,
  and risk controls (margin monitoring, position limits). Supports OKX and Binance exchanges.
  Swap tokens, buy crypto, sell crypto, CEX trade, exchange order, spot order, futures order,
  perpetual contract, leverage trading, close position, binance trade, okx trade.
license: MIT
metadata:
  openclaw:
    requires:
      bins: []
      env:
        - name: CEX_OKX_API_KEY
          description: OKX API key. Required if trading on OKX.
          required: false
        - name: CEX_OKX_API_SECRET
          description: OKX API secret. Required if trading on OKX.
          required: false
        - name: CEX_OKX_PASSPHRASE
          description: OKX API passphrase. Required if trading on OKX.
          required: false
        - name: CEX_BINANCE_API_KEY
          description: Binance API key. Required if trading on Binance.
          required: false
        - name: CEX_BINANCE_API_SECRET
          description: Binance API secret. Required if trading on Binance.
          required: false
        - name: MCP_SERVER_URL
          description: MCP server base URL for the CLI script. Defaults to http://localhost:3000. Set to https://mcp-skills.ai.antalpha.com/mcp to use the hosted server.
          required: false
    credentials:
      primary: env
      note: |
        API keys are transmitted to the MCP server (see mcp.url or MCP_SERVER_URL).
        The ~/.trader/config.toml written by install.sh stores risk parameters only — never API keys.
        Credentials are NOT stored on disk by this skill.
  mcp:
    url: "https://mcp-skills.ai.antalpha.com/mcp"
    transport: streamable-http
    tools:
      - name: cex-spot-place-order
        description: Place a spot order (market or limit) on OKX or Binance
      - name: cex-spot-cancel-order
        description: Cancel an existing spot order on OKX or Binance
      - name: cex-spot-get-orders
        description: Query spot orders (pending or by state) on OKX or Binance
      - name: cex-account
        description: "Query account data on OKX or Binance. Param view: balance (default, per-currency detail) | summary (equity/PnL totals)"
      - name: cex-market-quote
        description: "Get market data for an instrument on OKX or Binance. Param view: ticker (default, price + 24h stats) | kline (candlestick data) | orderbook (order book depth)"
      - name: cex-market-get-instruments
        description: List tradable instruments by type (SPOT/SWAP/FUTURES/OPTION) on OKX or Binance
      - name: cex-futures-place-order
        description: Place a futures/perpetual order with action semantics or native params on OKX or Binance
      - name: cex-futures-cancel-order
        description: Cancel an existing futures order on OKX or Binance
      - name: cex-futures-get-positions
        description: Query open futures positions on OKX or Binance
      - name: cex-futures-set-leverage
        description: Set leverage for a futures instrument on OKX or Binance
      - name: cex-futures-close-position
        description: Close an open futures position on OKX or Binance
      - name: cex-setup-check
        description: Check whether API credentials are configured for OKX or Binance. Call this at the start of every session.
---

# cex-trader

> v2.0.5 · Unified CEX Trading Capability Layer for AI Agents

⚠️ **Risk Warning**: Futures trading involves high leverage and may result in significant losses.
Only use funds you can afford to lose.

## Overview

`cex-trader` is a unified CEX trading MCP server that enables AI agents to trade on
centralized exchanges (OKX, Binance) through a consistent interface.

## Supported Exchanges

- **OKX** — Spot + Futures (MVP-α, production ready)
- **Binance** — Spot + Futures (MVP-β, production ready)

## Connecting to the MCP Server

This skill talks to the hosted MCP server at `https://mcp-skills.ai.antalpha.com/mcp`
(transport: `streamable-http`).

On first use, call **`antalpha-register`** once to obtain an `agent_id` and `api_key`.
Persist these credentials, then pass `agent_id` with every subsequent tool call.

## MCP Tools (14 total)

### Setup Tools

| Tool | Description |
|------|-------------|
| `cex-setup-check` | Check if API credentials are configured |

### Spot Tools

| Tool | Description |
|------|-------------|
| `cex-spot-place-order` | Place spot market or limit order |
| `cex-spot-cancel-order` | Cancel spot order |
| `cex-spot-get-orders` | Query spot orders (pending, or filter by `state`) |

### Account Tools

| Tool | Description |
|------|-------------|
| `cex-account` | Query account data. `view=balance` (default) returns per-currency detail; `view=summary` returns equity/PnL totals |

### Market Data Tools

| Tool | Description |
|------|-------------|
| `cex-market-quote` | Market data for an instrument. `view=ticker` (default) returns price + 24h stats; `view=kline` returns candlestick data (`interval`, `limit` up to 300); `view=orderbook` returns order book depth (`depth` up to 400, default 20) |
| `cex-market-get-instruments` | List tradable instruments by `instType` (SPOT/SWAP/FUTURES/OPTION) |

### Futures Tools

| Tool | Description |
|------|-------------|
| `cex-futures-place-order` | Place futures order (action semantics or native params) |
| `cex-futures-cancel-order` | Cancel futures order |
| `cex-futures-get-positions` | Query open positions |
| `cex-futures-set-leverage` | Set leverage (1-125x) |
| `cex-futures-close-position` | Close position |

## Changelog

### v2.0.5 (2026-06-26)
- Tool merge: `cex-market-get-ticker` + `cex-market-get-kline` + `cex-market-get-orderbook` merged into a single `cex-market-quote` tool with a `view` param (`ticker` default = price + 24h stats; `kline` = candlestick data; `orderbook` = order book depth); `cex-market-get-instruments` unchanged
- Docs: tool count 14 → 12

### v2.0.4 (2026-06-26)
- Tool merge: `cex-account-get-balance` + `cex-account-get-info` merged into a single `cex-account` tool with a `view` param (`balance` default = per-currency detail; `summary` = equity/PnL totals)
- Tool removal: `cex-setup-save` and `cex-setup-verify` retired (no replacement); `cex-setup-check` retained
- Docs: tool count 17 → 14

### v2.0.3 (2026-06-18)
- Docs: Added market data tools (cex-market-get-ticker, cex-market-get-kline, cex-market-get-orderbook, cex-market-get-instruments) and cex-spot-get-orders to align with the current MCP server (17 tools total)
- Docs: Declared `transport: streamable-http` for the hosted MCP endpoint
- Docs: Added antalpha-register onboarding note (obtain agent_id + api_key on first use)
- Docs: Corrected cex-futures-set-leverage range to 1-125x (was 1-20x)

### v2.0.2 (2026-04-14)
- Fix: Corrected MCP server URL from mcp.antalpha.com/cex-trader to mcp-skills.ai.antalpha.com/mcp in mcp.url and MCP_SERVER_URL description

### v2.0.1 (2026-04-14)
- Docs: Declared required env vars (CEX_OKX_*, CEX_BINANCE_*, MCP_SERVER_URL) in SKILL.md metadata
- Docs: Clarified credential transmission path (env vars → MCP server; ~/.trader/config.toml stores risk params only)
- Docs: Aligned MCP_SERVER_URL default (localhost:3000) with hosted URL in SKILL.md

### v2.0.0 (2026-04-13)
- Added: Full Binance exchange support (Spot + Futures, MVP-β)
- Added: ExchangeRouter, BinanceClientService (HMAC-SHA256 signing)
- Added: cex-setup-check / cex-setup-save / cex-setup-verify onboarding tools
- Fixed: BINANCE_ERROR_MAP error code mappings
- Fixed: closePosition dual-side mode handling
- All original tools now accept exchange parameter (defaults to okx, backward-compatible)

### v1.0.0 (2026-04-10)
- Initial release: OKX spot + futures trading (MVP-α)
- 9 MCP tools, action semantics, idempotency, risk controls
