<h1 align="center">Worden Telechart 2026 - Charting and Scanning Platform for Windows 10/11</h1>

<p align="center"><i>Worden Telechart 2026 is a technical analysis workstation for Windows that combines multi-timeframe charting, a scripting language for custom indicators, historical backtesting, and scan-based alerts in one application. It is built for active traders and market analysts who spend their day reading price action and testing ideas against real data.</i></p>

<p align="center"><img src="https://img.shields.io/badge/Status-Stable-2b8a3e?style=flat" alt="Status Stable">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0969da?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-8957e5?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-3178c6?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-v1.0-dc2626?style=flat" alt="Release v1.0"></p>

<p align="center"><img src="./assets/cover.png" alt="Worden Telechart 2026 on Windows, reference page banner" width="100%"></p>

<p align="center">
  <a href="https://snowsmallfast.github.io/worden-telechart-2026/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About Worden Telechart 2026

Worden Telechart 2026 is a desktop charting and technical analysis platform from Worden, the company behind the TeleChart line of market software. Unlike broker-bundled charting that locks you into a single data feed, it pairs a flexible indicator scripting engine with multi-timeframe charts and a scanner that watches a list of symbols in the background, so analysis and alerting live in the same place.

The program was designed for people who keep a Windows workstation open during market hours: it imports historical price data, renders candlestick and bar charts, runs backtests over that history, and maintains watchlists that feed the scanner. It sits comfortably next to a broker terminal or spreadsheet, reading symbol lists and exporting results so you can move data between tools without re-typing anything.

## Requirements

| Spec | Minimum | Recommended |
|------|---------|-------------|
| OS | Windows 10 (64-bit), version 1903 or later | Windows 11 (64-bit), current release |
| CPU | Dual-core 2.0 GHz | Quad-core 3.0 GHz or faster |
| RAM | 4 GB | 8 GB or more |
| GPU or network | DirectX 11 capable graphics, broadband connection for data updates | Dedicated GPU, wired broadband |
| Storage | 2 GB free space | 10 GB free space on an SSD |
| Data feed | Worden data subscription active | Subscription plus a local archive of historical data |

## What It Does

* Renders candlestick, bar, and line charts across timeframes from one-minute to monthly in a single window.
* Compiles custom indicators written in the built-in scripting language and overlays them on any chart.
* Runs historical backtests over stored price data and reports win rate, drawdown, and trade counts.
* Scans watchlists on a schedule and raises desktop alerts when conditions you define are met.
* Imports symbol lists and historical price files from CSV and common export formats.
* Exports chart images and backtest summaries to PNG and CSV for reports or sharing.
* Saves chart layouts, indicator sets, and scan definitions as reusable workspace profiles.

## Why It's Useful

If you have ever tried to test an idea by eyeballing a chart, you know the problem: you can see the pattern, but you cannot count how often it worked last year. Worden Telechart 2026 turns that eyeball exercise into a backtest you can run in a few minutes, over the same historical data the chart is drawn from, so the number you get matches the picture you were looking at.

Scan-based alerts solve a different daily annoyance. Instead of opening dozens of charts each morning to see which symbols are setting up, you define the condition once and let the scanner watch the list while you do something else. When a symbol triggers, you get a desktop alert and can jump straight to its chart with your indicators already loaded.

The scripting engine matters for anyone whose methodology does not fit a preset indicator list. Writing a custom indicator in the built-in language keeps the calculation inside the platform, so it can be plotted, backtested, and scanned with the same code, rather than rebuilt by hand in a spreadsheet every time you want to check it.

## Getting Started

1. Run the installer from the download page, accept the default install path, and launch Worden Telechart 2026 from the Start menu.
2. On first launch, sign in with your Worden account credentials and let the platform download the current symbol database.
3. Open Tools > Data Settings and confirm the historical data folder points to a drive with at least 10 GB free, ideally an SSD.
4. Load a symbol from the symbol box, then right-click the chart and choose Timeframe to set your default interval, for example Daily.
5. Open the Indicators panel, add one indicator such as a moving average, and save the layout with File > Save Workspace.
6. Switch to the Scanner tab, add three or four symbols to a watchlist, and press Run Once to confirm data is arriving and alerts evaluate.

## Common Tasks

**Backtest a custom indicator.** Open the Script Editor from the Tools menu, write or paste your indicator, and press Compile to check for errors. Then open Backtest, select the compiled indicator and a date range, and run it to see the trade summary.

**Set up a scan alert.** Go to the Scanner tab, create a new scan, and add the condition you want watched, such as a price crossing a moving average. Assign it to a watchlist, enable desktop notifications under Scanner > Settings, and leave the scanner running.

**Compare timeframes side by side.** Right-click a chart tab and choose Split Layout, then set each pane to a different interval, for example weekly on the left and daily on the right. Save the arrangement as a workspace so it reopens the same way next session.

**Export a chart for a report.** With the chart active, choose File > Export Image, pick PNG, and select a resolution. The export captures the visible pane including overlays and any indicator values shown in the legend.

## FAQ

### Can I run my own indicator formulas in Worden Telechart 2026?

Yes. The platform includes a built-in scripting language for custom indicators, and scripts you compile can be plotted on charts, used in backtests, and referenced by scanner conditions.

### Does the scanner work when I am not actively watching a chart?

The scanner runs in the background as long as the application is open, evaluating your watchlists on the schedule you set and raising desktop alerts. Closing the program stops scanning until you launch it again.

### How much historical data can I keep locally?

That depends on your data subscription and disk space. The platform stores history in a local folder you choose under Data Settings, and the recommended 10 GB of free space covers several years of daily data across a large symbol list.

### Can I move my chart layouts and scans to another Windows machine?

Workspace profiles, including chart layouts, indicator sets, and scan definitions, are stored as files you can copy between installations. Use File > Export Workspace on one machine and File > Import Workspace on the other.

## Notes

Worden and TeleChart are trademarks of their respective owner. Worden Telechart 2026 is a commercial product requiring a valid data subscription, and this page is an independent description of the software for Windows users.