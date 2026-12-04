# BotSpot MCP: Security, Tools, OAuth Scopes, Data Storage & Licensing

This document provides public, verifiable reference facts for the hosted BotSpot Model Context Protocol (MCP) server operated by Lumiwealth, Inc.

## At a Glance

| Field | Details | Public Source |
| --- | --- | --- |
| **Publisher** | Lumiwealth, Inc. (official) | [botspot.trade](https://botspot.trade), [lumiwealth.com](https://lumiwealth.com) |
| **Transport & Endpoint** | Remote Streamable HTTP at `https://mcp.botspot.trade/mcp` | [server.json](../server.json), [README.md](../README.md) |
| **Authentication** | OAuth 2.1 (Authorization Code + PKCE `S256`) via Auth0 (`botspot.us.auth0.com`) | [Protected Resource Metadata](https://mcp.botspot.trade/.well-known/oauth-protected-resource), [Authorization Server Metadata](https://mcp.botspot.trade/.well-known/oauth-authorization-server) |
| **Order Placement / Money Movement** | Yes — explicit order-placing, order-management, live bot deployment, and billing tools exist, gated behind user approval | Live `tools/list` on `https://mcp.botspot.trade/mcp` and table below |
| **Data Storage** | AWS US East (`us-east-1`, United States) for application/trading data; Auth0 US (`botspot.us.auth0.com`) for identity; funds/positions custodied at user's connected broker | [Privacy Policy](https://botspot.trade/privacy) and section below |
| **Hosted MCP Server License** | Proprietary / Commercial (closed-source hosted service) | [LICENSE](../LICENSE), [Terms of Service](https://botspot.trade/terms) |
| **Package Repo License** | BotSpot Connection Configuration License (`Lumiwealth/botspot-mcp`) | [LICENSE](../LICENSE) |
| **Underlying Framework License** | GNU GPL-3.0 (`Lumiwealth/lumibot`) | [LumiBot LICENSE](https://github.com/Lumiwealth/lumibot/blob/dev/LICENSE) |

---

## Read-Only vs. Order-Placing & Write Tools

Every tool exposed by `https://mcp.botspot.trade/mcp` publishes standard MCP tool annotations (`readOnlyHint`, `destructiveHint`, `idempotentHint`, `openWorldHint`) in live `tools/list` responses.

As of December 2026, the live consolidated catalog exposes **115 tools**: **53 strictly read-only tools** (`readOnlyHint: true`, `destructiveHint: false`) and **62 write or mixed tools** (`readOnlyHint: false`).

### Tools That Place Orders, Manage Orders, or Run Live Trading Bots

The following tools can initiate, modify, cancel, or automate brokerage orders:

| Tool | Annotations | What It Does | Approval / Safeguard |
| --- | --- | --- | --- |
| `place_trade` | `readOnlyHint: false`, `destructiveHint: true` | Creates a single-trade order request for a connected paper or live broker account. | Requires explicit user approval on the BotSpot website, or an active owner-approved time-limited trading window scoped to that app and broker account. |
| `broker_orders` (`action: "manage"`, legacy `manage_order`) | `readOnlyHint: false`, `destructiveHint: true` | Requests cancellation or modification of one exact existing broker order. (`action: "list"`, legacy `get_broker_orders`, is read-only.) | Always requires a fresh website approval; never places a replacement trade. |
| `start_deployment` | `readOnlyHint: false`, `destructiveHint: true` | Starts a paper or live automated trading bot deployment on a connected broker account. | Requires owner approval; once enabled, the strategy can submit orders within its granted authority. |
| `run_deployment_once` | `readOnlyHint: false`, `destructiveHint: true` | Executes a single iteration of an existing scheduled trading bot. | Requires a fresh one-shot website approval. |
| `update_deployment_revision` | `readOnlyHint: false`, `destructiveHint: true` | Updates a running bot deployment to a new strategy revision, mode, or schedule. | Requires owner approval (or an active owner-approved revision window for that bot). |
| `stop_deployment` | `readOnlyHint: false`, `destructiveHint: true` | Stops a running trading deployment. | Stopping automation does not undo completed fills or automatically close open broker positions. |
| `get_deployment_action_status` | `readOnlyHint: false`, `destructiveHint: true` | Inspects an action authorization status or revokes an active trading permission window (`operation: "revoke_trade_window"`). | Owner-scoped; revocation stops further automated/windowed approvals. |

**Billing & commerce tools (non-brokerage payments):** `purchases` (`action: "confirm"`), `create_checkout_link`, and `create_billing_portal_link` can create Stripe checkout/billing links or confirm BotSpot plan/credit purchases with explicit user confirmation.

### Read-Only Tools (`readOnlyHint: true`)

All **53 read-only tools** (`readOnlyHint: true`, `destructiveHint: false`) on the live server:

- **Broker & Market Data (7):** `get_broker_quotes`, `get_broker_positions`, `get_broker_account_snapshot`, `broker_markets` (`action: "search"` / `"options"`), `list_broker_credentials`, `get_broker_token_refresh_status`, `get_single_trade_status`
- **Deployment & Portfolio Monitoring (10):** `list_deployments`, `get_bot_performance`, `get_deployment_logs`, `get_deployment_order_telemetry`, `get_deployment_position_telemetry`, `get_portfolio_series`, `list_deployment_runs`, `list_deployment_artifacts`, `get_deployment_artifact`, `query_deployment_artifact`
- **Backtest Inspection (7):** `list_backtests`, `backtest_status`, `get_backtest_logs`, `get_backtest_artifact`, `get_backtest_visuals`, `get_backtest_chart_series`, `query_csv`
- **Market Research & Public Data (4):** `search_data_catalog`, `query_data`, `search_documents`, `get_document`
- **Strategy & Revision Files (6):** `list_strategies`, `get_strategy`, `get_strategy_visuals`, `list_revisions`, `list_files`, `get_file`
- **Account & Visual Renderings (10):** `account` (`action: "status"` / `"models"`), `show_account_overview`, `show_holdings`, `show_position`, `show_option_payoff`, `show_trading_cards`, `show_backtest_dashboard`, `show_backtest_comparison`, `show_bot_activity`, `show_bot_reasoning`
- **Marketplace, Skills & Education (4):** `marketplace_accounts`, `marketplace_strategies`, `skills`, `get_education_offers`
- **History, Memory, Plans & Diagnostics (5):** `search_memory`, `search_conversation_history`, `get_active_plan`, `inspect_analysis_artifact`, `get_tool_call_metrics`

*(Note: `broker_orders` with `action: "list"` and `broker_snapshots` read operations are also read-only actions inside consolidated tools whose top-level annotation reflects their write actions.)*

### Other Non-Trading Write Tools (`readOnlyHint: false`)

The remaining write tools modify BotSpot workspace state rather than placing broker orders:

- **Strategy & file authoring:** `create_strategy`, `update_strategy`, `delete_strategy`, `clone_strategy`, `switch_active_strategy`, `set_strategy_revision`, `set_strategy_requirements`, `set_runtime_secret_requirements`, `create_file`, `replace_file`, `patch_file`, `delete_file`, `create_dashboard_file`, `file_history`, `generate_other_code`, `set_data_provider`
- **Backtesting & analysis:** `start_backtest`, `stop_backtest`, `start_parameter_experiment`, `commit_backtest_rules_review`, `run_data_analysis`, `resolve_analysis_reference`, `manage_schedule`
- **Broker connections & paper accounts:** `broker_connections`, `broker_snapshots`, `update_broker_credential`, `delete_broker_credential`, `test_schwab_broker_connection`
- **Secrets & API keys:** `saved_env_vars`, `env_var_sets`, `api_keys` (raw secret values are never returned to MCP clients)
- **Charts & custom indicators:** `live_chart`, `indicators`, `conversation_attachments`
- **Sharing, marketplace & community:** `strategy_share_link`, `private_share_link`, `publish_to_marketplace`, `save_marketplace_publication`, `my_marketplace_publications`, `community`, `competitions`
- **Plans, memory & feedback:** `create_plan`, `add_plan_item`, `update_plan_item`, `update_plan_items`, `replace_plan_items`, `record_external_wait_in_plan`, `remove_plan_item`, `complete_plan`, `remember`, `delete_memory`, `send_feedback`

---

## Authentication & OAuth Scopes

BotSpot MCP publishes standard RFC 9728 and RFC 8414 OAuth discovery metadata directly from the live server:

- **Protected Resource Metadata:** `https://mcp.botspot.trade/.well-known/oauth-protected-resource`
- **Authorization Server Metadata:** `https://mcp.botspot.trade/.well-known/oauth-authorization-server`
- **JWKS Endpoint:** `https://botspot.us.auth0.com/.well-known/jwks.json`

### OAuth Protocol Details

- **Authorization Endpoint:** `https://mcp.botspot.trade/oauth/authorize` (proxied to Auth0 at `botspot.us.auth0.com`)
- **Token Endpoint:** `https://mcp.botspot.trade/oauth/token`
- **Dynamic Client Registration:** `https://mcp.botspot.trade/register` (also supports Client ID Metadata Documents)
- **Grant Types:** `authorization_code`, `refresh_token`, `client_credentials`
- **PKCE:** `S256`
- **Bearer Method:** `Authorization: Bearer <token>` header

### OAuth Scopes

BotSpot uses OIDC identity scopes combined with **fine-grained, per-tool / per-capability OAuth scopes** enforced server-side on every tool call. The complete live list is always published in `scopes_supported` at both `.well-known` metadata URLs above.

- **Identity & session scopes:** `openid`, `profile`, `email`, `offline_access`
- **Trading & order-execution scopes:** `place_trade`, `start_deployment`, `stop_deployment`, `update_deployment_revision`, `get_deployment_action_status` (order cancellation/modification via `broker_orders` `action: "manage"` requires `manage_order` or `place_trade`; one-shot scheduled runs require `run_deployment_once` or `update_deployment_revision`)
- **Broker read scopes:** `get_broker_quotes`, `get_broker_markets`, `get_broker_option_chain`, `get_broker_positions`, `get_broker_orders`, `get_broker_account_snapshot`, `list_broker_credentials`, `list_broker_snapshots`, `get_broker_snapshot_portfolio`, `get_broker_snapshot_positions`, `get_broker_snapshot_diagnostics`, `get_broker_token_refresh_status`, `get_single_trade_status`
- **Deployment & backtest read scopes:** `list_deployments`, `get_bot_performance`, `get_deployment_logs`, `list_deployment_runs`, `list_deployment_artifacts`, `get_deployment_artifact`, `query_deployment_artifact`, `get_deployment_position_telemetry`, `get_deployment_order_telemetry`, `get_portfolio_series`, `list_backtests`, `backtest_status`, `get_backtest_logs`, `get_backtest_artifact`, `get_backtest_visuals`, `get_backtest_chart_series`, `query_csv`
- **Workspace, data, broker connection, billing & community scopes:** per-tool scopes matching the tool names (such as `list_strategies`, `create_strategy`, `start_backtest`, `create_broker_credential`, `create_paper_account`, `search_data_catalog`, `query_data`, `list_purchase_options`, `prepare_purchase`, `confirm_purchase`, `create_checkout_link`, `create_billing_portal_link`, `community:read`, `community:post`, `community:reply`, `competitions:read`, `competitions:enter`).

A small subset of public discovery tools (such as browsing public Marketplace strategies/accounts and loading LumiBot skills) can be called without sign-in. All account, broker, strategy, backtest, and trading tools require authenticated authorization.

---

## Where Account and Trading Data Is Stored

- **Primary cloud region:** BotSpot's backend API, MCP server, databases, artifact storage, and hosted backtest/bot runtimes run on **Amazon Web Services (AWS) in `us-east-1` (US East — N. Virginia, United States)**.
  - **Relational account & trading records:** Stored in PostgreSQL on Amazon RDS (`us-east-1`), including user profiles, strategies, revisions, deployment metadata, trade/order telemetry, and permission/agreement audit records.
  - **Backtest & deployment artifacts:** Stored in Amazon S3 (`us-east-1`).
  - **Hosted strategy & bot execution:** Runs in isolated containers on Amazon ECS (`us-east-1`).
- **Broker credentials & secrets:** Connected broker API keys, broker OAuth token families, and user environment variables are stored encrypted at rest (encrypted vault envelopes / AES-256-GCM) in BotSpot's AWS-hosted backend. Raw credential values are never returned to MCP clients.
- **Authentication & identity:** Managed by **Auth0** on BotSpot's US tenant (`botspot.us.auth0.com`, United States).
- **Broker custody:** Client funds, brokerage accounts, open orders, and official execution/settlement records remain at the user's connected third-party brokerage or exchange (for example Alpaca, Charles Schwab, Tradier, Interactive Brokers, Tradovate, TopstepX, Coinbase, or Kraken). BotSpot is software and does not custody funds.
- **Billing & subscriptions:** Payment processing and affiliate payouts are handled by **Stripe** (and Apple/Google plus RevenueCat for mobile app subscriptions).
- **AI model data flow:** When connecting through an external MCP host (Claude, ChatGPT, Cursor, Codex, VS Code, etc.), MCP tool responses are delivered to that host and its configured model provider under the user's own relationship with that client. BotSpot's built-in web/mobile Agent sends prompts to OpenAI or Google as described in the [Privacy Policy](https://botspot.trade/privacy).
- **Operator & international transfers:** Operated by **Lumiwealth, Inc.** (Delaware corporation, United States). For EEA, UK, and Switzerland users, transfers to the United States rely on Standard Contractual Clauses (SCCs) as stated in the [Privacy Policy](https://botspot.trade/privacy).

---

## Licensing

| Component | License | Public Source |
| --- | --- | --- |
| **Hosted BotSpot MCP Server** (`https://mcp.botspot.trade/mcp`) | **Proprietary / Commercial** (closed-source hosted service; no source-code license is granted) | [LICENSE](../LICENSE), [Terms of Service](https://botspot.trade/terms) |
| **BotSpot MCP Connection Package** (`Lumiwealth/botspot-mcp`) | **BotSpot Connection Configuration License** (permits copying and redistributing connection configs and docs unchanged with attribution) | [LICENSE](../LICENSE) |
| **LumiBot Framework** (`Lumiwealth/lumibot`) | **GNU GPL-3.0** (open-source Python backtesting & live trading engine used under the hood) | [LumiBot LICENSE](https://github.com/Lumiwealth/lumibot/blob/dev/LICENSE) |
| **LumiBot Trading Skills** (`Lumiwealth/lumibot-trading-skills`) | **MIT** (open-source agent skills) | [lumibot-trading-skills](https://github.com/Lumiwealth/lumibot-trading-skills) |
