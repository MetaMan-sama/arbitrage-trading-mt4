# Arbitrage Trading — MQL4 Script

A MetaTrader 4 script that monitors two instruments in real time for **bid/ask price discrepancies** and automatically executes simultaneous hedge trades when an arbitrage opportunity exceeds the configured threshold.

---

## Overview

This script compares the live bid and ask prices of two correlated instruments (default: EURUSD and GBPUSD) every 100ms. When the spread between one instrument's ask and the other's bid exceeds `Threshold`, it identifies a potential arbitrage opportunity and optionally executes offsetting buy/sell orders across both instruments simultaneously.

---

## Features

- **Real-time price discrepancy monitoring** using `MarketInfo()` bid/ask feeds
- **Dual-direction arbitrage detection** — checks both instrument combinations each cycle
- **Automatic hedge execution** — simultaneous `OP_BUY` and `OP_SELL` via `OrderSend()`
- **Instrument validation** on startup — confirms both symbols are available before running
- **High-frequency loop** — polls every 100ms (`Sleep(100)`) for low-latency detection
- **Normalized price precision** via `NormalizeDouble()` using `MODE_DIGITS`
- Logs all opportunities and trade results to the MT4 **Experts** tab

---

## How It Works

1. On start, `CheckInstrument()` validates both symbols are available in Market Watch
2. Every 100ms, live bid/ask prices are fetched for both instruments via `MarketInfo()`
3. Two spread comparisons are evaluated:
   - `(ask1 − bid2) > Threshold` → Buy Instrument2, Sell Instrument1
   - `(ask2 − bid1) > Threshold` → Buy Instrument1, Sell Instrument2
4. If `EnableHedge = true`, `ExecuteTrade()` fires `OrderSend()` for both legs simultaneously with normalized price and configurable slippage

---

## Input Parameters

| Parameter     | Type   | Default   | Description                                        |
|---------------|--------|-----------|----------------------------------------------------|
| `Instrument1` | string | `EURUSD`  | First instrument symbol                            |
| `Instrument2` | string | `GBPUSD`  | Second instrument symbol                           |
| `Threshold`   | double | `0.0002`  | Minimum bid/ask spread difference to trigger trade |
| `LotSize`     | double | `0.1`     | Lot size for each leg of the trade                 |
| `Slippage`    | double | `3.0`     | Maximum allowed slippage in points                 |
| `EnableHedge` | bool   | `true`    | Enable automatic hedge trade execution             |

---

## Installation

1. Copy `Arbitrage_001.mq4` to `MQL4/Scripts/` in your MT4 data folder
2. Compile in MetaEditor (F7)
3. Drag onto any chart from Navigator → Scripts
4. Configure inputs and click **OK**

> **Warning:** This script places real trades. Always test on a **demo account** first.

> **Note:** True statistical arbitrage requires a broker with direct market access and minimal execution latency. Slippage and requotes can erode or eliminate the opportunity window.

---

## Requirements

- MetaTrader 4 (`#property strict` compatible build)
- MQL4 compiler (MetaEditor)
- Both instruments available and streaming in Market Watch

---

## License

MIT License

Copyright (c) 2026

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
