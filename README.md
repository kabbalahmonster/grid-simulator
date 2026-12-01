# Grid Trading Strategy Dashboard

A single-file, dependency-free web tool for exploring **grid trading** strategies:
*buy every time the price falls x %, sell each position once it has risen y %.*
Define up to six parameter sets ("scenarios"), compare them side by side and
see instantly how drawdown coverage, fees, banking and compounding interact.

Open `grid-dashboard.html` in any modern browser. No build step, no server,
no network access required.

The hosted DoomDash copy runs at `https://doomdash.ca/simulator/`. Its
dependency-free Node static server and persistent Caddy route are defined in
`deploy/`; both bind or proxy locally so Caddy remains the only public server.

---

## Contents

1. [What the dashboard shows](#what-the-dashboard-shows)
2. [Parameters](#parameters)
3. [Working with scenarios](#working-with-scenarios)
4. [Live simulator](#live-simulator)
5. [Sharing, saving, exporting](#sharing-saving-exporting)
6. [Keyboard & mouse reference](#keyboard--mouse-reference)
7. [The model](#the-model)
8. [Performance design](#performance-design)
9. [Project structure](#project-structure)
10. [Changelog](#changelog)
11. [Ideas for further work](#ideas-for-further-work)

---

## What the dashboard shows

| Panel | What it tells you |
|---|---|
| **Key figures** | One card per scenario: position size, drawdown the grid can absorb, bounce needed to clear positions, fees per round trip, net/kept profit per trade, growth per cycle, trades to target, final capital, banked profit, fees paid. Hover any label for its definition and formula. |
| **Price ladder & drawdown coverage** | Price indexed to 100 at grid start. Red ticks = buy levels, green ticks = the sell level of that same position, shaded band = drawdown covered before the grid runs out of positions. |
| **Compounding simulation** | Trading capital (solid) and capital + banked profit (dotted) after every executed trade, with the target as a dashed line. Toggle **Log scale** (equal height = equal % growth) and **Normalise X** (stretch each run to 100 % so shapes can be compared). Hover for exact values. |
| **Speed of compounding** | Bar chart of trades needed until the target is hit. Red bars = not reached within 20 000 trades. |
| **Sensitivity sweep** | Pick a scenario (or all), a parameter to vary and an outcome to plot. Every other parameter is held fixed; the dashed vertical line marks the current setting. Hollow red markers at the top = target not reached for that value. |

## Parameters

| Parameter | Range | Slider scale | Meaning |
|---|---|---|---|
| Sell trigger (% rise) | 0.1 – 50 % | log | A position is sold when the price is y % above its buy level. The gross profit of a round trip is assumed to equal y. |
| Buy trigger (% drop) | 0.1 – 50 % | log | The next position is bought when the price has fallen x % below the previous buy level. |
| Max number of positions | 1 – 200 | linear | Size of the grid. Each buy uses *free cash ÷ free slots*. |
| % of profit to bank | 0 – 100 % | linear | Share of each positive net profit that is taken out of the trading capital. |
| Starting liquidity ($) | 100 – 1 000 000 | log | Cash at the start. |
| Target liquidity ($) | 100 – 5 000 000 | log | The simulation stops when trading capital (optionally plus banked profit) reaches this. |
| Cycle depth | 1 – max positions | linear | How many ladder steps the price falls (buys triggered) before it bounces and everything is sold. See the sketch under the scenario list. |
| Fee + slippage per side (%) | 0 – 2 % | linear | Charged on the buy (on cost) and on the sell (on proceeds). Default 0.10 %. |
| Count banked profit towards target | on/off | – | Whether banked money counts when checking the target. |

Logarithmic sliders are used where the useful range spans several orders of
magnitude, so that e.g. $10 000 sits in the middle of the track instead of
2 px from the left edge. Type an exact value in the number box if you prefer.

## Working with scenarios

* **+ Add scenario** creates a new card (max 6, one colour each).
* **⧉ Duplicate** copies a card so you can change a single parameter and compare.
* **✕ Remove** deletes a card (the last one cannot be removed).
* **▼ / ▶** collapses a card to a one-line summary; **Collapse all / Expand all** in the panel header does it for every card.
* Click the name to rename it.
* **↶ / ↷** or `Ctrl+Z` / `Ctrl+Y` undo and redo any finished change (slider release, typed value, checkbox, add/remove/duplicate, reset). Up to 100 steps.
* **Reset** restores the two default scenarios.

## Live simulator

The full-width section at the bottom of the page (header link **▶ Live
simulator**) plays a randomised market tick by tick and lets every scenario
trade it simultaneously, so you can *watch* the strategies compete instead of
reading closed-form numbers.

### Running it

| Control | Effect |
|---|---|
| **▶ Run / ❚❚ Pause** (`Space`) | Start, pause and resume. When the run is over the button becomes *Run again*. |
| **⏭ Step** (`.`) | Advance exactly one tick while paused. |
| **↺ Reset** | Start over with the current scenarios and settings. The simulator also resets itself automatically when you edit scenarios while it is idle; during a run a notice reminds you to reset. |
| **Speed** | 5 – 3 000 ticks per second on a log slider. One tick is treated as one minute of market time, so 60 ticks/s ≈ 3 600× real time. |
| Progress bar / clock | Tick count, simulated day & time, current price, number of trades so far. |

### Market & run settings

| Setting | Meaning |
|---|---|
| Volatility per tick (%) | Standard deviation of the log price change per tick. 0.5 % with a 2 % buy trigger gives a trade every few dozen ticks. |
| Drift (% per 1 000 ticks) | Trend: positive = bull market, negative = bear market. |
| Mean reversion (%/tick) | Share of the log-distance to the starting price removed every tick (0 = pure random walk). |
| Seed + 🎲 | The price path is fully determined by the seed. Keep it to compare scenario changes on the *same* market; roll the dice for a new one. |
| Run length | 1 000 – 50 000 ticks, or **Unlimited** – the run continues until every scenario has reached its target (history arrays grow as needed; the progress bar then shows the average progress towards the targets). |
| When flat | After a scenario has sold its last position: **buy again immediately** (the grid follows the price – default) or **wait for an x % dip** below the last sell. |
| Stop when all targets are reached | Ends the run early once every scenario hit its target liquidity. |

Price model: `p(t+1) = p(t) · exp(drift + meanRev · ln(100 / p(t)) + vol · z)` with `z ~ N(0, 1)`.

### Trading rules (identical for every scenario)

1. Every scenario buys at tick 0 at the starting price (100).
2. Each buy spends `free cash ÷ free slots` (equal share), minus the buy-side fee.
3. The next buy level is always `lowest open buy × (1 − x)`; a sell level is `that position's buy × (1 + y)`. Fills use limit-order semantics (exactly at the level), and several levels can fill in one tick if the price gaps.
4. Positions are sold last-in-first-out as the price rises through their levels; the banked share of any positive net profit leaves the trading capital.
5. When the grid is full (max positions) the scenario stops buying until something sells.
6. Equity is marked to market (cash + positions at the current price + banked). The target check uses trading capital **at cost**, as in the dashboard model.

### What you see

* **Price chart** – the market with ▲ buys and ▼ sells in each scenario's colour, a fading pulse on fresh trades, ★ where a scenario hit its target, the current price tag, and for the *focused* scenario (click a legend chip) its pending buy level (red) and every open position's sell level (green) as dashed lines with axis tags; levels outside the visible range are summarised by "▲ n sell levels above / ▼ buy level below" tags. Hovering shows a crosshair with price and tick/clock tags plus every scenario's equity at that tick, or the details of the nearest marker. **Clicking a marker opens a callout box anchored to that marker** (one at a time; click another marker to switch, `Esc` or ✕ to close) and draws the round trip (buy → sell) on the chart; the same trade is highlighted in the tables without scrolling the page.
* **Navigation** – everything is animated with an ease-out so it feels fluid: mouse wheel or trackpad zooms around the cursor, pinch zooms on touch, drag pans (with a little inertia when you let go), double-click zooms in on that spot, `←` `→` pan (`Shift` for big steps), `+` `−` zoom, `F` fits the whole run, `L` re-enables live follow; the ＋ − Fit Live buttons sit in the chart corner. The **minimap** under the chart shows the whole run with the visible window highlighted – drag the window to move, drag its edges to resize, click anywhere to jump, wheel to zoom. The viewport can never be dragged beyond the data, and zooming out stops at the full run. The equity chart shares the same window and crosshair.
* **Hover help** – every setting, toolbar button, chart button and the minimap shows a detailed explanation when you hover (or focus) it.
* **Equity curves** – every scenario's total return in % against a grey dotted buy & hold line, with end-of-line value tags; double-click legend chips to hide scenarios, click *buy & hold* to hide the benchmark.
* **Scenario status cards** – live return, points vs buy & hold, cash / positions / unrealised / realised / banked / fees, trades and win rate, next buy and next sell with distance from the current price, max drawdown, a slot bar showing open positions, target progress bar and a status badge (*flat*, *n open*, *grid full*, *★ target @ tick*).
* **Leaderboard** – ranked by return: return, vs B&H, equity, realised, unrealised, banked, fees, trades, win rate, average P&L per sell, average holding time, max drawdown, time in market, time with a full grid, target tick. Click a row to focus that scenario everywhere.
* **Transactions** – a global feed (newest first) and a per-scenario tab, both with price, quantity, value, fee, P&L, banked amount, cash and open positions after the trade. Click a row to select the trade on the chart. While running at high speed the feed shows the newest rows; it is rebuilt exactly whenever the run pauses.
* **Trade callout** – for a buy: position number, sell target, next grid buy, status, unrealised P&L and distance to the sell level (or the realised result if already closed). For a sell: where and when it was bought, holding time, gross profit, fees on both sides, net profit and return, banked and reinvested amounts. Always followed by cash and open positions after the trade.
* **End-of-run summary** – winner, how many scenarios beat buy & hold and reached their target, and the seed to reproduce the run.
* **Exports** – ⤓ Trades CSV (every transaction with all fields), ⤓ PNG of either chart.

## Sharing, saving, exporting

* **Auto-save** – scenarios and view options are written to `localStorage` and restored on the next visit.
* **URL** – the page URL's hash always encodes the current scenarios (`#s=…`). Bookmark it, or press **🔗 Copy link** in the header to copy it. A link always wins over `localStorage` when it is opened, and pasting a new link into the address bar of an open page applies it immediately.
* **⤓ CSV** on *Key figures* – all parameters and key figures of every scenario, one row per scenario.
* **⤓ CSV** on *Compounding simulation* – capital, banked and total after every trade for every scenario (long format).
* **⤓ PNG** on every chart – downloads the chart as an opaque dark-background image.

## Keyboard & mouse reference

| Action | Effect |
|---|---|
| Drag slider | Live update of every chart (one render per animation frame) |
| `←` `→` / `↑` `↓` on a slider | One step (0.1 %, 1 position, $100 …) |
| `PageUp` / `PageDown` on a slider | Ten steps |
| `Home` / `End` on a slider | Minimum / maximum |
| Double-click a slider | Reset that parameter to its default |
| Type in the number box | Applied live while valid; red border = out of range; clamped and snapped to the step on blur or `Enter` |
| `Ctrl+Z` / `Ctrl+Y` (`⌘` on Mac) | Undo / redo |
| Hover charts | Tooltip with exact values (compounding, sweep & simulator charts) |
| `Space` / `.` | Simulator: run-pause / step one tick |
| Wheel, pinch, double-click, drag on simulator charts | Zoom / zoom / zoom in / pan (with inertia) |
| `←` `→` `+` `−` `F` `L` `Esc` (chart focused) | Pan, zoom, fit, live, close callout |
| Hover a key-figure label | Definition and formula |

## The model

Price is indexed to 100 when the grid starts; `x`, `y`, `f` are the buy
trigger, sell trigger and per-side fee as fractions, `N` the max positions,
`d` the cycle depth, `b` the banked share.

**Ladder**

```
buyLevel_k  = 100 · (1 − x)^k                 k = 1 … N
sellLevel_k = buyLevel_k · (1 + y)
drawdown covered          = 1 − (1 − x)^N
bounce to clear all       = (1 + y) / (1 − x)^(N−1) − 1
net price move per cycle  = (1 − x)(1 + y) − 1
```

**Per round trip (as a fraction of the position's cost)**

```
gross profit   = y
fees           = f · (2 + y)          (buy side on cost, sell side on proceeds)
net profit     = y − f · (2 + y)
kept           = net · (1 − b)        (if net > 0; losses are never banked)
growth / cycle = (d / N) · kept
```

**Simulation** – repeats market cycles until the target is reached or
20 000 trades have been executed:

1. The price steps down `d` times; each step buys one position using
   `free cash ÷ free slots`.
2. The price bounces; every open position is sold last-in-first-out. Each
   sell returns `cost + net profit`, the banked share leaves the system and
   the rest is reinvested.

Assumptions worth knowing: the realised profit of a round trip equals the
sell trigger exactly; the market always bounces after `d` steps (no
scenario where the grid is left holding positions); no interest, taxes or
partial fills.

## Performance design

The dashboard is meant to be dragged, so every slider event must finish
well inside one 60 Hz frame even with six scenarios of 20 000 trades on a
high-DPI screen. The pieces that make that work:

* **One render per animation frame** – slider events only mark the page
  dirty; `requestAnimationFrame` coalesces them.
* **Canvas buffers are reused** – `prepCanvas()` only re-allocates a canvas
  when its size or the pixel ratio changes. Re-assigning `canvas.width` on
  every frame (the original behaviour) discards the backing store each time,
  which on 2× screens was by far the biggest cost.
* **Interactive resolution** – while a pointer drag is in progress the charts
  draw at 1× (a quarter of the pixels on a retina display); releasing the
  pointer triggers one crisp full-resolution render.
* **Flat simulation history** – two `Float64Array`s instead of one object per
  trade; a 20 000-trade run costs well under a millisecond.
* **Decimated curves** – at most ~2 points per pixel are drawn.
* **The slider being dragged is never written to** – its attributes and value
  are left to the browser until the pointer is released; only the model and
  the other widgets update.
* **Adaptive sweep** – the sensitivity sweep re-runs live when its last run
  was cheap (< 6 ms) and otherwise catches up 150 ms after the last change.
* **Debounced persistence** – localStorage and the URL hash are written
  300 ms after the last change, never during a drag.
* **Simulator** – the tick engine is plain arithmetic on typed arrays (a
  400-tick batch for six scenarios costs ~2 ms); its two charts draw every
  frame at 1× while running (full resolution on pause); DOM parts (tables,
  cards, leaderboard, status) refresh a few times per second with a cadence
  that adapts to the measured frame cost and never on consecutive frames;
  the live transaction feed materialises at most 40 new rows per refresh and
  is rebuilt exactly on pause; a pending auto-reset is cancelled when a run
  starts.

Measured in headless Chromium at 2× DPI (software rendering, i.e. a
pessimistic machine): a real mouse drag of *Max number of positions* went
from ~360 ms per frame (max 4 s) to ~4 ms per frame with the default
scenarios, and ~15 ms with six scenarios four of which run the full
20 000 trades.

## Project structure

Everything lives in `grid-dashboard.html`:

| Section | Contents |
|---|---|
| `<style>` | Dark theme, layout, controls, cards |
| `<body>` | Static markup: header, scenario panel, chart panels, sweep controls |
| JS §1 | Palette, formatting helpers, "nice" tick helpers, CSV/PNG download helpers |
| JS §2 | Scenario state, `CONTROLS` table (one entry per parameter), log/linear slider mapping, card builder |
| JS §3 | `localStorage` persistence, URL hash encode/decode, undo/redo, copy link |
| JS §4 | `analyse()` – closed-form maths |
| JS §5 | `simulate()` – the compounding engine |
| JS §6 | Canvas charts: ladder, compounding (log/normalised), speed bars, sensitivity sweep |
| JS §7 | `STAT_ROWS` (labels, tooltips, formatting, CSV values), exports |
| JS §8 | Render loop (`requestAnimationFrame`-coalesced), debounced sweep, event wiring, start-up |
| JS §9 | Live simulator: seeded PRNG & settings, trader (grid bot) logic, run loop, price/equity chart drawing, tables/cards/leaderboard/detail panel, interaction |

To add a parameter: append an entry to `CONTROLS`, a default to
`makeScenario()`, and use it in `analyse()` / `simulate()`. Sliders, number
boxes, URL encoding, CSV export and the sweep drop-down pick it up
automatically.

## Changelog

### UX fixes
* "Max positions" slider could not be dragged – the handler rebuilt every card on each event and destroyed the slider mid-drag. Values now update in place.
* Number boxes rewrote themselves on every keystroke, so `5000` turned into `100000` and `0.5` into `0.15`. Typed values are now applied live when valid and only clamped/snapped on blur or Enter.
* $ and % sliders were linear over four orders of magnitude; they are now logarithmic with keyboard stepping in real units.
* Every slider event recomputed and redrew everything (up to ~460 ms), and every frame re-allocated all canvases, which made dragging unusable on high-DPI screens. See [Performance design](#performance-design) for the fixes (frame coalescing, buffer reuse, 1× drawing during drags, typed-array history, decimation, debounced saving).
* Colours could collide after removing and re-adding scenarios; axis labels were clipped for large values; absurd figures (e.g. `5.7e16 %`) broke cards; position numbers overlapped in squashed ladders; scenario names were not HTML-escaped; a CSS typo was removed.

### New features
* Fee + slippage per side, with fees per round trip, share of gross profit lost and a warning when fees exceed profit.
* Log-scale and normalised-X views of the compounding chart.
* Sensitivity sweep panel (any parameter × any outcome, one or all scenarios).
* Share via URL (hash always up to date, Copy-link button), auto-save.
* CSV export of key figures and of the simulation history; PNG export of every chart.
* Undo / redo with buttons and shortcuts.
* Collapsible scenario cards with one-line summaries, collapse/expand all.
* Duplicate scenario, double-click-to-reset, reset button.
* Definitions with formulas as tooltips on every key-figure row; a sketch explaining cycle depth.
* Round axis ticks, text-sized tooltips, touch-friendly sliders, accessible labels.
* **Live simulator** (see above): animated, seeded random market traded by all scenarios at once, with marked and clickable trades, pending-level overlays, equity curves vs buy & hold, live status cards, leaderboard, global and per-scenario transaction tables, trade detail panel, zoom/pan, speed control, keyboard control, CSV/PNG export and an end-of-run summary.

## Ideas for further work

* Replay a real price series (CSV upload) in the live simulator.
* Monte-Carlo mode: run many seeds head-less and show the distribution of outcomes per scenario.
* Candlestick rendering and volume for the simulator market; regime switches (calm → crash → recovery).
* Per-position sizing rules (fixed $ per level, martingale) and a "grid left holding positions" stop condition.
* Time-based metrics (trades per day → days to target).
* Dark/light theme toggle and print stylesheet.
