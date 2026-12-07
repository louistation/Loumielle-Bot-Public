# Loumielle Bot

![Python](https://img.shields.io/badge/Python-3.10+-3776AB?style=flat-square&logo=python&logoColor=white)
![Role](https://img.shields.io/badge/Role-Quant%20Account%20Analyst-10B981?style=flat-square)
![Interface](https://img.shields.io/badge/Telegram-AI%20%26%20PDF%20Reports-26A5E4?style=flat-square&logo=telegram&logoColor=white)
![Access](https://img.shields.io/badge/Exchange%20API-Read--Only-success?style=flat-square)

An automated trading analyst for crypto accounts via Telegram: it synchronises exchange history, audits execution quality, generates PDF reviews, and answers natural-language questions backed by deterministic math.

Powered by [louistation.xyz](https://louistation.xyz)

> **Architecture Showcase Only:** The source code is private; the `.py` files in this repository expose the project structure without code.

---

## Core Capabilities

- **Zero-Hallucination Math:** All PnL, fee, funding, and drawdown metrics are computed deterministically in Python — the AI model only interprets verified numbers.
- **Full Account Ledger & Reconciliation:** Tracks balances, deposits, withdrawals, transfers, P2P, and futures history, cross-checking local records against exchange income logs.
- **Post-Trade Alerts:** Dispatches a concise breakdown upon every position close with net PnL (after fees & funding) and Return on Margin (ROM).
- **Deep Trade Diagnostics:** Evaluates exit efficiency (`exit_lab`), stop/entry placement quality, intra-trade excursion (MFE/MAE), and macro regime context at entry.
- **Automated PDF & Periodic Reports:** Delivers weekly and monthly performance teardowns directly to Telegram.
- **Conversational Account Q&A:** Query historical performance, symbol win-rates, or drawdown periods in plain language.

---

## System Architecture

| Layer | Modules | Responsibility |
| :--- | :--- | :--- |
| **Core & Storage** | `loumielle.py`, `config.py`, `database.py` | Webhook/scheduler orchestration, configuration, and local persistence |
| **Sync & Audit** | `account_sync.py`, `futures_history.py`, `reconcile.py` | Exchange data ingestion and balance/income reconciliation |
| **Quant Diagnostics** | `analyst.py`, `diagnostics.py`, `exit_lab.py`, `market_context.py` | Statistical breakdowns, exit quality studies, entry context, and PDF generation |
| **Reporting & AI** | `position_alerts.py`, `report.py`, `qa.py`, `llm.py` | Closed-trade alerts, scheduled summaries, and natural-language Q&A |
| **Delivery & Ops** | `telegram_bot.py`, `messenger.py`, `lifecycle.py`, `usage_report.py` | Messaging transport, uptime lifecycle notices, and LLM token cost tracking |

---

## Deployment & Security

- **Dedicated Service:** Runs continuously on an isolated server with per-instance configuration.
- **Strict Read-Only API:** Exchange keys require **read permission only** — trading and withdrawals remain completely disabled.
- **Credential Isolation:** API keys and tokens live in server-side config files, never in source code.
- **Access Whitelisting:** Restricted strictly to authorised Telegram user and chat IDs.

---

## Disclaimer

Figures rely on data returned by the exchange API and may occasionally reflect upstream delays or omissions. Loumielle is a record-keeping and analytical tool, not financial advice.
