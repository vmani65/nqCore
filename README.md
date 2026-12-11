# nqCore — Automated Options Execution Engine

[![Build](https://github.com/vmani65/nqCore/actions/workflows/build.yml/badge.svg?branch=master)](https://github.com/vmani65/nqCore/actions/workflows/build.yml)
![Java](https://img.shields.io/badge/Java-25%20LTS-blue)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-4.2.0-green)

A production trading system that executes NIFTY weekly synthetic option positions on Zerodha Kite Connect. It receives strategy signals over HTTP, manages the full order lifecycle — execution, hedging, rollover, reconciliation, PnL attribution — and runs live in production with real capital.

The emphasis throughout is **execution quality and failure-mode correctness**: every path is designed around the question "what happens when the exchange, the broker, or the network doesn't cooperate?"

<!-- TODO: add dashboard screenshot here (mock profile, no real account data)
![Operator dashboard](docs/images/dashboard.png) -->

## Technical highlights

**Execution algorithms & market microstructure**
- **Graduated LIMIT walk** — orders start as LIMIT at mid-price (tick-rounded to ₹0.05), then walk toward the far side in 3 timed steps (`{500ms, 1.5s, 2.5s}` at `{25%, 50%, 100%}` of spread), modifying the resting order each step. Unfilled quantity falls back to MARKET — **a leg can never end up un-hedged**.
- **Pre-flight spread guard** — if the bid/ask spread exceeds a threshold or quotes are stale, the walk is skipped entirely and the order goes straight to MARKET, so the algorithm can't be adversely selected by a one-sided book.
- **Exchange-constraint-aware slicing** — orders above NSE's freeze-quantity ceiling (3,510 for NIFTY) are auto-sliced; slice-level fills are persisted with their index so average fill price is exactly reconstructable, including partial-LIMIT + MARKET-fallback hybrids.

**Risk controls & reliability**
- **Broker position reconciliation** — a scheduled reconciler diffs app-believed positions against broker net positions and flags untracked or mismatched quantities, with a two-sighting rule to suppress transient noise.
- **Signal validation** — stale signals (age > 45 min) are rejected to guard against replayed/undelivered webhooks; an action-sequence state machine rejects invalid transitions (e.g. `longExit` after `shortEntry`); duplicate signals are idempotent.
- **Orphan-trade recovery** — any position left open by a partial failure is detected and closed on the next flip or entry.
- **Deployment guardrails** — never deploy during market hours (09:15–15:30 IST) or while a position is LIVE; single-command rollback to the previous jar.

**Concurrency (Java 25 virtual threads)**
- All legs of a trade fan out concurrently on a shared `Executors.newVirtualThreadPerTaskExecutor()` — blocking broker calls park a virtual thread instead of holding a platform thread. The same executor backs parallel margin calculations via `CompletableFuture`.
- The async post-trade pipeline runs on a deliberately **single-threaded** executor: post-trade tasks submit margin futures onto the shared virtual-thread executor, and keeping the two pools separate prevents a recursion deadlock. (A design decision with a story behind it — ask me.)

**PnL attribution**
- Per-leg **expected vs. actual PnL**: each leg is measured against the full spot move available to its own market segment, giving a per-leg *capture percentage* — CE+PE legs of a pair sum to ≈100% minus slippage, making execution quality directly measurable per trade.
- Positions held across weekly expiry **bank the closed segment's points** and re-baseline, so multi-week PnL attribution survives rollovers and profit-recenters.

**Engineering discipline**
- 215 unit tests + a 43-test cross-repo integration suite exercising the full HTTP → execution → persistence contract against a mock broker.
- CI on every push/PR (GitHub Actions, JDK 25, full `mvn verify`).
- Swappable broker gateway (`KiteGateway` interface) — the entire system runs locally with zero broker credentials.

## Stack

| Layer | Technology |
|---|---|
| Runtime | Java 25 LTS (Eclipse Temurin, G1GC) + virtual threads |
| Framework | Spring Boot 4.2.0 (JAR packaging, embedded Tomcat 11) |
| Persistence | SQLite via Hibernate ORM 7.4 (community dialect) |
| UI | Thymeleaf operator dashboard + trade log |
| Broker API | Zerodha Kite Connect 4.0.1 (behind `KiteGateway` — mockable) |
| Build | Maven 3.9 (spring-boot-maven-plugin repackages a single fat jar) |

## System context

nqCore is the decision + execution engine in a three-app production system:

```
┌─────────────────────────────────────────────────────────────────────┐
│ amibroker-automator (Python + PyInstaller)                          │
│  - Windows scheduled task does daily forced reboot                  │
│  - On startup: launches AmiBroker → nqCore → nqTicker               │
│  - Handles Zerodha Kite 2FA login + OTP fetch                       │
└──────────────────────────────────┬──────────────────────────────────┘
                                   │ spawns
                ┌──────────────────┴──────────────────┐
                ▼                                     ▼
   ┌──────────────────────┐               ┌────────────────────────────┐
   │ AmiBroker (Velocity) │               │ nqTicker (sibling repo)    │
   │  - AFL strategies    │               │                            │
   │  - Sends signals →   │──── HTTP ────▶│  Multi-process JVM:        │
   │    /api/longEntry,   │               │  - GatewayMain (AccelPix   │
   │    /api/shortEntry,  │               │    poller → Chronicle Q)   │
   │    /api/flip,        │               │  - SqliteTickWriter        │
   │    /api/longExit,    │               │  - ProfitRecenterConsumer  │
   │    /api/shortExit    │               │  - OpenBufferConsumer      │
   └──────────┬───────────┘               │  - RolloverTrigger         │
              │                           │  - LogAggregatorService    │
              │                           │                            │
              ▼                           │  Reads signals.db, calls   │
   ┌──────────────────────┐               │  nqCore /arm-buffer at     │
   │ nqCore (this repo)   │◀──── HTTP ────│  09:15 IST                 │
   │                      │     :9192     └────────────────────────────┘
   │  Receives signal     │
   │  → ComputeUtil       │
   │  → Position*Service  │
   │  → KiteGateway       │
   │  → SQLite + Kite     │
   └──────────────────────┘
```

The three apps share `signals.db` and `nifty_ticks.db` (SQLite) on the production host.

## Quick start

Runs locally with **no broker account and no production data** — the mock profile serves synthetic quotes and fills:

```bash
mvn clean package
java -jar target/nqCore-2026.06.jar --spring.profiles.active=mock,test
```

Open [http://localhost:8080/signalHome](http://localhost:8080/signalHome), then fire a signal:

```bash
curl "http://localhost:8080/api/longEntry?currentPrice=24500&signalType=CE&strategyName=SwingMaster&time=$(date '+%d-%b-%Y %I.%M.%S %p' | sed 's/ /%20/g')"
```

On startup, JDK 25 logs Tomcat's request handlers as `tomcat-handler-N` (virtual threads) instead of `http-nio-N` (platform threads).

### Profiles

| Profile | DB | Broker | Use case |
|---|---|---|---|
| `live` (default) | `signals.db` | Real Kite | Production |
| `mock` | `signals.db` | `MockKiteGateway` (synthetic LTP/quotes/orders) | Local dev without Kite credentials |
| `mock,test` | `signals_test.db` | `MockKiteGateway` | Integration suite |
| `production` (Maven profile) | — | — | Excludes mock classes from the jar |

## Architecture

### Signal flow (synchronous critical path)

```
AmiBroker HTTP → SignalController → SignalService
  ├── handleTradeOpen   → PositionOpeningService.openTrade()
  ├── handleTradeClose  → PositionClosingService.closeTrade()
  │                       └── WeeklySymbolService.checkAndPromoteRolloverSymbol()
  ├── handleFlip        → PositionClosingService.closeTrade() +
  │                       PositionOpeningService.openTrade()
  └── handleRollOver    → PositionRolloverService.rollOver()
```

All position legs of a trade fan out concurrently on `PositionUtil.LEG_EXEC` (shared virtual-thread-per-task executor).

### Order execution — graduated LIMIT walk

`PositionUtil.placeAggressiveOrder` routes via flag `order.execution.use-limit-walk` (default `true`):

1. **Pre-flight quote** (`KiteGateway.getQuote`) — if bid/ask spread is wider than `MAX_SPREAD_PCT` or quotes are stale, fall straight through to MARKET.
2. **Place LIMIT at mid**, rounded to `NIFTY_OPT_TICK` (0.05).
3. **Walk** the LIMIT price 3 steps toward the opposite side (`{500ms, 1500ms, 2500ms}` with aggression `{0.25, 0.50, 1.00}` of spread), modifying the open order each step.
4. **MARKET fallback** for any unfilled quantity once the walk is exhausted, or on any exception path.

Orders above `MAX_SIZE_PER_ORDER` (NSE freeze-quantity ceiling) are auto-sliced into multiple MARKET orders by `placeMarketCore`. Slice-level fills are recorded in `leg_fill` with `slice_index`; comma-separated order IDs in `weekly_leg.close_order_id` indicate a partial-LIMIT + MARKET-fallback hybrid.

### Per-leg PnL accounting

`ComputeUtil.calcPnL` populates both per-leg and position-level fields on every close:

| Field | Where | Formula |
|---|---|---|
| `weekly_leg.actual_pnl` | per leg | `quantity × (sell_fill_price − buy_fill_price)` |
| `weekly_leg.expected_pnl` | per leg | `quantity × segment spot points` — the full spot move available to the leg's own segment |
| `weekly_leg.pnl_capture_pct` | per leg | `actual_pnl / expected_pnl × 100` — the leg's share of its segment's spot move; CE+PE legs of a pair sum to ≈100% minus slippage |
| `position.actual_pnl` | trade | `Σ(leg.actual_pnl) − total_charges` |
| `position.expected_pnl` | trade | `qty × position.pointsPnl` (NIFTY-spot based, counted once per CE+PE pair) |

`buy_intended_price` / `sell_intended_price` (quote LTP snapshotted at order placement) are recorded on every leg for slippage reference.

### Rollover (weekly Tuesday expiry)

Two trigger paths, so the rollover cannot be missed:

1. **`RollOverTriggerController`** — nqTicker calls `/api/rollover-trigger?currentPrice=<close>` at 14:47 IST. Server-side guards: rollover day configured, today matches it, `rolloverComplete = false`.
2. **Synchronous promotion on next close** — `WeeklySymbolService.checkAndPromoteRolloverSymbol()` runs after every `closeTrade()`; if today is rollover day and the trigger was missed, the new week's symbol is promoted before the next open.

Positions held across rollover bank the closed segment's points (`baseline_spot` → rollover spot) into `banked_points` and re-baseline; `entrySpot`/`exitSpot` stay untouched as the original-entry / final-exit reference.

### Profit recenter (liquidity-aware exit)

`ProfitRecenterService.realizeProfits` (triggered by nqTicker after two gate conditions pass): closes all live legs at current LTP, banks the closed segment's points, then opens new ATM legs at the new spot.

### Async post-trade hooks

`PostTradeService` runs on a dedicated single-threaded executor (`postTradeExecutor` — see `AsyncConfig`):

- **`afterOpen`** — fetches actual execution prices → margin + brokerage calculation → save
- **`afterClose`** — fetches execution prices → `ComputeUtil.calcPnL` → save

Margin calls parallel-fetch real-vs-opposite margins via `CompletableFuture.supplyAsync(..., PositionUtil.LEG_EXEC)`. The single-threaded post-trade pool is intentional: it prevents recursion deadlock with the LEG_EXEC margin futures.

### Broker gateway abstraction

| Class | Profile | Behavior |
|---|---|---|
| `KiteConnectGateway` | `live` | Wraps the real Kite Connect SDK |
| `MockKiteGateway` | `mock` | Synthetic LTP/quote/order data; `MOCK-NNNN` order IDs |

The `KiteConnect` session is cached daily by `KiteAuthService` and invalidated when new auth is saved.

### Persistence

Hibernate `ddl-auto=update` — schema evolves with the entities:

- `position` — one row per trade (status, direction, entry/exit spot, PnL, charges)
- `weekly_leg` — one row per CE/PE leg of a position
- `leg_fill` — slice-level fills (supports partial LIMIT + MARKET fallback)
- `weekly_symbol_config` — current + next-week NIFTY symbol, rollover state
- `leg_template` — strike-offset matrix for position sizing (per direction × tranche)
- `trade_capital` — running capital + possible-lots config
- `kite_auth_details` — daily Kite session tokens

### Position sizing

Configured via the Position Size Matrix UI. Up to 4 tranches per direction in `leg_template` at strike offsets 0 / ±50 / ±100 / ±150 from ATM. LONG: BUY CE at ATM − offset (ITM), SELL PE at ATM + offset. SHORT: mirror.

All Spring beans use constructor injection (`private final` fields, single constructor); `@Value` properties are injected via constructor parameters.

## Testing

- **Unit tests (this repo):** 215 tests covering signal validation, execution slicing, flip/rollover state machines, PnL math, reconciliation, and the mock gateway. Run with `mvn verify`; CI runs them on every push.
- **Integration suite (cross-repo):** 43 tests in the sibling `nqTicker` repo's `test_runner.py`, intentionally cross-repo since it tests the HTTP contract end-to-end against a mock instance:

| Group | What it covers |
|---|---|
| 1 — Trade Lifecycle | LONG/SHORT entry, normal exit, flip, 09:15 long-exit delegation |
| 2 — Signal Validation | duplicates, idempotency, multi-strategy isolation |
| 3 — Profit Recenter | gate conditions, multi-recenter accumulation, post-rollover |
| 4 — Execute-Close | admin force-close endpoint |
| 5 — Rollover | symbol promotion, rolloverComplete guard, price accumulation |
| 6 — Per-leg PnL Fields | `expected_pnl`, `pnl_capture_pct`, `actual_pnl` populated on every leg |
| 7 — signal_at Normalization | all rows in `DD-MM-YYYY HH:MM:SS.SSS` |
| 8 — LIMIT Walk Execution | flip with LIMIT walk enabled completes, order IDs captured |

## Configuration

- `application.properties` — base config (DB path, ticker URL, execution flags)
- `application-mock.properties` — mock-profile overrides (dummy Kite credentials)
- `application-test.properties` — test-profile overrides (separate test DB)
- `application-credentials.properties` — gitignored; copy from `.template` and fill in real Kite API keys

Key flags:

```properties
order.execution.use-limit-walk=true    # graduated LIMIT walk vs pure MARKET
spring.threads.virtual.enabled=true    # Tomcat + @Async on virtual threads
nq.ticker.url=http://localhost:9192    # OpenBufferConsumer endpoint
```

## Code map

```
src/main/java/path/to/_40c/nqCore/
  NQCore.java                      — Spring Boot main
  AsyncConfig.java                 — single-threaded postTradeExecutor

  controller/
    SignalController.java          — GET /api/{longEntry,shortEntry,flip,longExit,shortExit}
    RollOverTriggerController.java — GET /api/rollover-trigger (called by nqTicker)
    KiteAuthController.java        — auth UI + symbol/position-size CRUD
    EquityCurveController.java     — equity curve + capital API
    PositionLogController.java     — Trade Log dashboard page

  service/
    SignalService.java             — signal routing + rollover promotion
    PositionOpeningService.java    — open-leg fan-out
    PositionClosingService.java    — close-leg fan-out
    PositionRolloverService.java   — weekly rollover
    ProfitRecenterService.java     — liquidity-aware recenter
    PostTradeService.java          — async hooks (afterOpen/afterClose)
    BrokerPositionReconciler.java  — app-vs-broker position diff
    KiteAuthService.java           — Kite session caching
    WeeklySymbolService.java       — symbol promotion, rollover state
    TradeCapitalService.java       — capital CRUD + lot calcs
    EquityCurveService.java        — equity curve aggregation

  util/
    PositionUtil.java              — LEG_EXEC executor, placeAggressiveOrder, LIMIT walk, slicing
    ComputeUtil.java               — PnL, margin, brokerage, outcome
    Constants.java                 — NIFTY_OPT_TICK, MAX_SIZE_PER_ORDER, etc.

  gateway/
    KiteGateway.java               — broker interface
    KiteConnectGateway.java        — real impl (live profile)
    MockKiteGateway.java           — synthetic impl (mock profile)

  entity/ · pojo/ · repo/          — JPA entities, DTOs, Spring Data repositories

src/main/resources/
  templates/signalHome.html        — operator dashboard
  templates/tradeLog.html          — historical trade log
  logback-spring.xml               — async appender, daily rolling file
```

## Production operations

Deployment is a jar swap with a hard operational rule: **never during market hours (09:15–15:30 IST Mon–Fri), never while a position is LIVE** without explicit operator override.

```bash
mvn -DskipTests -Pproduction clean package   # mock classes excluded from the jar
# stop → backup current jar as .prev → swap → restart → health-check /api/trades
```

Rollback is restoring the `.prev` jar and restarting. The production host also runs a daily forced reboot + automated Kite 2FA re-auth (handled by the automator app), so the system is designed to cold-start cleanly every trading day.
