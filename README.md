# Loumielle Bot

A Telegram analyst for a crypto trading account: it tracks what happened, reports it, and answers questions about it.

Powered by [louistation.xyz](https://louistation.xyz)

> **This repository only shows the project structure.** The source code is private; the `.py` files here contain no code.

## Features

- **Account tracking:** balances, deposits, withdrawals, transfers, P2P and futures history.
- **One alert per closed position**, with net PnL after fees and funding, and return on margin.
- **Weekly and monthly reports**, with PDF analysis of futures trading.
- **Trade diagnostics:** exit funnel, stop and entry quality, how far price moved for and against each position, and the market conditions at entry.
- **Balance reconciliation** against the exchange's own income records.
- **Ask in plain language** about trading results.
- **Numbers are computed by code**, not by the AI model.

## Structure

```
Loumielle-Bot/
├── loumielle.py         # entry point, webhook and schedules
├── config.py            # central configuration
├── database.py          # local storage
├── account_sync.py      # account synchronisation
├── futures_history.py   # position history
├── position_alerts.py   # closed-position alerts
├── reconcile.py         # balance reconciliation
├── report.py            # periodic reports
├── analyst.py           # statistics and PDF analysis
├── diagnostics.py       # position diagnostics
├── exit_lab.py          # exit quality study
├── market_context.py    # market conditions at entry
├── qa.py                # questions about trading results
├── llm.py               # AI model layer
├── telegram_bot.py      # Telegram messaging
├── messenger.py         # message delivery
├── lifecycle.py         # start and stop announcements
└── usage_report.py      # AI usage and cost
```

## Deployment and security

- Runs as a service on a dedicated server; everything that differs between installations is a setting.
- API keys are stored in a configuration file on the server, never in the source code.
- The exchange API key only needs **read permission**; keep trading and withdrawals disabled.
- Only allowed users and chats can talk to the bot.

## Risk warning

Figures depend on data returned by the exchange and may be incomplete. This is a record-keeping and analysis tool, not financial advice.
