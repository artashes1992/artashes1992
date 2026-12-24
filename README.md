# Artashes — AI developer

I build AI features and web apps end to end, from the idea to a working product: LLM agents, RAG and search, integrations and automation. My main tool is Claude Code. I read every diff myself and check the agent's work with tests and evals.

Remote, UTC+4 (MSK+1).

**Stack:** Python (FastAPI, Pytest) · TypeScript (Node.js, React, Next.js, React Native / Expo) · Claude API, Gemini API, MCP · BM25, embeddings, Qdrant · PostgreSQL, Supabase · Docker, GitHub Actions, Vercel

## Open source

<a href="https://github.com/artashes1992/slop-atlas"><img src="assets/slop-atlas.jpg" width="60%" alt="slop-atlas: the browser checker highlights phrases that give away AI-written text"></a>

### [slop-atlas](https://github.com/artashes1992/slop-atlas) · [check your text](https://artashes1992.github.io/slop-atlas/)

Which phrases and punctuation give away AI-written text, in Russian and English. Measured on a corpus, not guessed.

- 500 Russian and 300 English web pages written by people before 2022 (FineWeb-2, FineWeb), against pages that Claude Sonnet 5.5, Gemini 3.5 Flash-Lite, Gemma 4 and Qwen 3.5 wrote for the same titles and length.
- A phrase is listed only if it is at least 4 times more common on model pages and passes a z-test. Topic words are removed after reading their contexts. 161 Russian and 368 English tells, the top ones with a hint on how to rewrite.
- AUC 0.92 on held-out titles in both languages, 0.80–0.99 for a model left out of the search. It is not an AI detector: it shows where a text sounds generated.
- One finding: models use about as many dashes as people, but 95% of their dashes in Russian are «—», against 31% for people.
- A browser checker, a CLI and Python library, a pre-commit hook and a Claude Code / Codex skill. Python, pytest, GitHub Actions, GitHub Pages.

## AI projects

<p>
  <a href="https://github.com/artashes1992/tk-rf-rag"><img src="assets/tk-rf-rag.jpg" width="32%" alt="tk-rf-rag: hybrid search over the Russian Labor Code, MCP server, retrieval eval"></a>
  <a href="https://github.com/artashes1992/mp-review-agent"><img src="assets/mp-review-agent.jpg" width="32%" alt="mp-review-agent: an agent that answers Wildberries and Ozon reviews"></a>
  <a href="https://github.com/artashes1992/tg-ai-intake"><img src="assets/tg-ai-intake.jpg" width="32%" alt="tg-ai-intake: a Telegram bot that writes requests to Google Sheets"></a>
</p>

### [tk-rf-rag](https://github.com/artashes1992/tk-rf-rag) · [live](https://tk-rf-rag.vercel.app)

A question in plain Russian → the right articles of the Russian Labor Code.

- Hybrid search: BM25 + multilingual-e5 embeddings on ONNX Runtime, merged with RRF. Vectors are stored in Qdrant or NumPy.
- An MCP server with 5 tools (search, article text, three calculators) at `tk-rf-rag.vercel.app/mcp`.
- A Claude agent cites articles, and the code checks every quote against the article text.
- A Docker image and docker-compose with Qdrant. CI builds them and smoke-tests search and MCP.
- A retrieval eval on 128 questions runs in CI. On the 86 questions never used for tuning, the right article is in the top 5 for 92% of questions (BM25 alone: 77%).

### [tg-ai-intake](https://github.com/artashes1992/tg-ai-intake) · [live](https://tg-ai-intake.vercel.app)

A Telegram bot takes requests by text and voice and writes them to Google Sheets.

- Gemini splits a message into fields. The bot asks up to two follow-up questions and shows a card to confirm.
- A manager changes the status with buttons, and the client gets notifications.
- If the model is down, the bot switches to a fallback model and still saves the request.
- It can also run on your own model through an OpenAI-compatible API (Ollama, vLLM), text only. `qwen3.5:9b` on a laptop GPU: request type 88 of 95, request fields 119 of 124 on the same set.
- TypeScript, Vercel Functions, zod, Google Sheets API.
- Checked on 95 hand-labeled messages:
  - request type right in 93;
  - request fields 124 of 124;
  - one invented value per 627 empty fields.

### [mp-review-agent](https://github.com/artashes1992/mp-review-agent) · [live](https://mp-review-agent.vercel.app)

An agent for Wildberries and Ozon sellers that answers customer reviews.

- Gemini function calling: the model opens the product card and searches the shop policy (BM25) on its own, decides whether a manager is needed and drafts the reply.
- Guardrails in code check every reply before it can be posted: no money promises, no contacts, no numbers missing from the review or the tool data. A failed check gets one retry, then the reply is blocked and goes to a manager.
- WB and Ozon review API clients, tested on mocks; sync is a dry run by default.
- A second engine on LangGraph and a local-model mode (Qwen 3.5 9B in Ollama). On the same 150 reviews the local model sent 50 of 51 (loop) and 49 of 51 (LangGraph) manager reviews to a manager; no rule-breaking reply reached a buyer in any run.
- Python, FastAPI, Docker, GitHub Actions.
- Live run on 150 real reviews, labelled before the first run:
  - all 51 reviews that need a manager were sent to one;
  - 0 of 150 replies broke a check rule.

### Agent infrastructure on Claude Code (private)

Several Claude Code sessions run around the clock on a dedicated laptop server. They monitor sites and work chats, do routine work in the browser and desktop apps, and write reports.

- Scheduling: cron inside the sessions and Windows Task Scheduler.
- Reliability: recovery after reboots and limits, a lock file for coordination, hooks that save context.
- Captchas, money and contracts go only through a human.

## Trading

### [binance-trend-bot](https://github.com/artashes1992/binance-trend-bot)

A spot trading bot for Binance (BTC and ETH, SMA 20/200 on 4-hour candles), running on real money since October 2026.

- Live, 4 Oct → 23 Dec 2026: −5.5%, while holding BTC lost 45.4%. On 8 Oct the stop orders on the exchange closed both positions between two hourly runs, and the bot has stayed in USDT since.
- Backtest on data never used for any choice (2024 → Dec 2026): +176% with a −28% max drawdown. Holding BTC made +9% with −67%.
- Its own ledger, so other funds on the account are never touched. On network errors an order is never sent twice. Idle cash goes to Simple Earn. A health check raises alerts.
- Python, Binance REST API, pandas. 24 tests run on an in-memory exchange in CI.

## Web, mobile and integrations

- [expim-analytics](https://github.com/artashes1992/expim-analytics) · [live](https://expim-analytics.vercel.app) — management analytics prototype for an Ozon / Wildberries seller (test task).
  - FIFO cost, profit and margin by product and marketplace.
  - Every number drills down to the operations behind it.
  - React, TypeScript, SQL in the browser (sql.js), 13 Vitest tests of the business logic.
- [bs-crm-erp-merge](https://github.com/artashes1992/bs-crm-erp-merge) — merges clients from a CRM and 1C without duplicates (test task).
  - Normalizes phones and emails and drops spam.
  - Detects shared service contacts and joins the rest with union-find.
- **LikaMetis** (private) — an app for ordering fasteners and building materials (iOS and Android) with a backend and an admin panel.
  - React Native, Expo, TypeScript, Supabase (PostgreSQL, RLS, Edge Functions), Node.js.
  - 45 screens, a catalog of 1000+ items, B2B + B2C.
  - Stock reservation in atomic Postgres functions; Jest, Maestro, Sentry.
- **FeaturePulse** (private) · [live](https://featurepulse-brown.vercel.app) — a SaaS widget for a changelog and feature voting: Next.js, Supabase, Paddle, Resend, Vercel.
- [mini-crm-objects](https://github.com/artashes1992/mini-crm-objects) — a mini CRM for objects and tasks: React, TypeScript, Supabase with RLS, statuses and history in the database (test task).

---

**По-русски.** AI-разработчик: агенты на LLM, RAG и поиск по документам, интеграции и автоматизация на Python и TypeScript. Выше — проекты с открытым кодом, у AI-проектов есть проверка качества на размеченных данных. Работаю удалённо, МСК+1.
