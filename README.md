# GexDash

**Live gamma-exposure (GEX) and order-flow terminal for US index futures.**

🌐 **Live: [gexdash.app](https://gexdash.app)**


## What it does

GexDash visualises how dealer options positioning shapes intraday price action in
**NQ, ES, SPX** and 26 instruments in total:

- **Gamma exposure (GEX) levels** — call wall, put wall, gamma flip and max-pain style levels derived from the complete option chain
- **Dealer positioning** — long/short gamma regimes and what they imply for volatility (pinning vs. acceleration)
- **Options flow** — notable prints and positioning changes through the session
- **Futures order flow** — aggressor flow, absorption and liquidity context around key gamma levels

## Why I built it

After ~5 years trading US futures as an order-flow trader, I wanted one terminal
that fuses complete option-chain data (gamma exposure, dealer hedging flows) with
futures order flow — because the levels that matter intraday are usually where
dealer hedging and aggressive flow meet. GexDash is that terminal, built and
published end-to-end.

## Built by

**Rehan Waris** — CS undergraduate, IIIT Bangalore · order-flow trader (US futures) ·
Jane Street course certified · [github.com/re4an](https://github.com/re4an)

> This repository is the public showcase for GexDash. The live application runs at
> [gexdash.app](https://gexdash.app).
