# shortwave

Event-driven shorting bot for Bybit (USDT perps + spot), written in Go.

> **Status: concept / design phase.** No trading code yet — see the worked-out
> concept in [`docs/CONCEPT.md`](docs/CONCEPT.md).

The idea: instead of "blindly short everything and hope volatility pays", build
an **event-driven shorter** with several independent engines, each on its own
risk budget, behind a single risk layer with a global kill-switch:

- **A. Delisting-short** — trade the predictable sell-off around Bybit delisting
  announcements, exit before force-settlement. (Primary edge.)
- **C. Funding-carry** — delta-neutral short perp / long spot when funding is
  richly positive.
- **D. Volatility market-making** — earn the spread + maker rebate as a liquidity
  provider on volatile pairs.
- **B. New-listing** — pre-market premium fade, kept in shadow mode until the
  mechanics are validated (naive "short the listing" is negative-EV — squeezes).

Read [`docs/CONCEPT.md`](docs/CONCEPT.md) for the full reasoning, Bybit API
mechanics, architecture, risk management, and roadmap.

> ⚠️ Leveraged derivatives trading can lose your entire capital. This is an
> engineering concept, not financial advice and not a proven profitable strategy.

---

<sub>This repo previously hosted `ruid`, a small Google-UUID generator (preserved at
tag `v1.0.0`). It is being repurposed into the project above.</sub>
