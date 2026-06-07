# Multi-Platform Quick-Commerce Orchestrator & AI Expense Agent

Author: Ashwini VM <ashwinivm.031@gmail.com>

## Project Overview

Modern quick-commerce and e-commerce apps are closed ecosystems: no open APIs, dynamic hyper-local pricing, and strong anti-bot defenses. This project builds a local AI agent that lets users compare real-time prices across Blinkit, BigBasket, and Amazon India and consolidates cross-platform spending into a queryable analytics database.

Key capabilities:
- Real-Time Price Arbitrage: concurrent, stealth browser automation to fetch local product prices and recommend the cheapest option.
- Consolidated Expense Analytics: structured SQLite ledger with a Text-to-SQL gateway and LLM-powered categorization for natural-language expense queries.

## High-Level Architecture

The system follows a decoupled, tool-based agent design separating volatile external adapters (storefront scrapers) from core orchestration and analytics logic. See the architecture diagram referenced in project notes.

## Components

- **Agent Core & Intent Router**: central orchestrator and state tracker. Classifies user intent (SHOPPING_SEARCH, EXPENSE_LOG, EXPENSE_QUERY), extracts and normalizes entities (e.g., converting "half kilo sugar" to {item: sugar, quantity: 0.5, unit: kg}), and routes tasks to adapters and the analytics layer.

- **Stealth Browser Automation Layer**: provider/adapter pattern for each storefront (Blinkit, BigBasket, Amazon). Handles session persistence (encrypted JSON profiles), anti-fingerprinting middleware (Playwright contexts with residential headers/stealth), and concurrent search execution.

- **Relational Expense & Analytics DB**: SQLite-backed ledger with `orders` and `order_items` tables. A zero-shot LLM categorizer maps product names to transaction types (Groceries, Dairy, Home Products, Electronics, Others). A Text-to-SQL gateway turns natural language queries into validated SQLite queries against a whitelist.

## Technology Stack

- Language: Python 3.11+
- Agent orchestration: LangChain / LangGraph
- LLMs: OpenAI GPT-4o or Anthropic Claude (e.g., Claude 3.5 Sonnet)
- Browser automation: Playwright (+ stealth extensions)
- Database: SQLite 3
- Security: python-dotenv, cryptography (for encrypting session cookies/local storage)

## Security & Privacy

- All persistent browser session data is encrypted locally.
- The Text-to-SQL gateway validates generated SQL against a safe whitelist to prevent destructive commands.
- No external user data is sent except to chosen LLM or API providers per configured credentials.

## Quickstart (developer preview)

1. Create a virtual environment and install core dependencies:

```bash
python -m venv .venv
source .venv/Scripts/activate   # Windows: .venv\Scripts\activate
pip install -r requirements.txt
```

2. Environment: create a `.env` containing API keys and encryption passphrase:

```env
OPENAI_API_KEY=sk-...
CLAUDE_API_KEY=...
SESSION_ENCRYPTION_KEY=your-local-passphrase
```

3. Configure provider adapters with delivery pincodes and optional account/session profiles.

4. Run the agent entrypoint (example):

```bash
python -m orchestrator.main --mode interactive
```

## Files of Interest
- Main orchestrator entry: `orchestrator/main.py`
- Adapters: `adapters/` (Blinkit, BigBasket, Amazon)
- Database schema and migrations: `db/`

(Update paths above once the codebase layout is added.)

## Contact

Ashwini VM — ashwinivm.031@gmail.com

---
Created from the Capstone Project Proposal: Multi-Platform Quick-Commerce Orchestrator & AI Expense Agent.