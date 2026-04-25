<div align="center">

🌐 [Português (BR)](README.pt_BR.md) | [Español](README.es.md)

# 🎉 Soc Ops

**Social Bingo for in-person mixers — meet people, mark your card, win.**

*The icebreaker game that actually gets people talking.*

[![Python 3.13+](https://img.shields.io/badge/Python-3.13+-3776AB?logo=python&logoColor=white)](https://python.org)
[![FastAPI](https://img.shields.io/badge/FastAPI-0.115+-009688?logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com)
[![HTMX](https://img.shields.io/badge/HTMX-powered-3D72D7)](https://htmx.org)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

</div>

---

## What is Soc Ops?

> *Find someone who bikes to work. Find someone who speaks three languages. Find someone who's been skydiving.*

Soc Ops turns awkward introductions into a game. Players get a unique 5×5 bingo board packed with prompts about the people around them. Walk up, ask the question, mark the square — first to get **five in a row wins**.

No app to download. No accounts to create. Just people talking to people.

---

## How It Works

```
Host creates a game  →  Players join on their devices  →  Everyone gets a unique board
        ↓
  Talk to people              Mark your squares             First to BINGO wins 🏆
  around the room         (real-time detection)
```

1. **Host creates a game** and shares the session link
2. **Players join** — each receives a unique, randomized 5×5 board
3. **Find your matches** — walk up and ask someone if the prompt fits them
4. **Mark your squares** — the board updates live as you play
5. **Call BINGO** when you get five in a row!

---

## Sample Prompts

The board is filled with 24 fun, social prompts (plus a FREE space):

| 🎵 Plays an instrument | ✈️ Has traveled to Asia | 🤹 Can juggle |
|---|---|---|
| 🌶️ Loves spicy food | 📚 Read a book this month | 🌍 Has lived abroad |
| 🐾 Has a pet | 🎮 Plays video games | 🏃 Has run a marathon |

*All prompts are fully customizable for your event.*

---

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Backend | [FastAPI](https://fastapi.tiangolo.com) + [Uvicorn](https://www.uvicorn.org) |
| Templating | [Jinja2](https://jinja.palletsprojects.com) |
| Interactivity | [HTMX](https://htmx.org) — no heavy JS framework |
| Sessions | Cookie-based via [itsdangerous](https://itsdangerous.palletsprojects.com) |
| Runtime | Python 3.13+ |

Server-side rendering with hypermedia. Real interactivity, minimal JavaScript.

---

## 📚 Workshop Lab Guide

This project is the foundation for a hands-on **GitHub Copilot** lab. You'll build features, extend the game, and explore AI-assisted development across four guided parts:

| Part | Title | What You'll Do |
|:----:|-------|----------------|
| [**00**](https://copilot-dev-days.github.io/agent-lab-python/docs/step.html?step=00-overview) | Overview & Checklist | Understand the app, set up your environment |
| [**01**](https://copilot-dev-days.github.io/agent-lab-python/docs/step.html?step=01-setup) | Setup & Context Engineering | Configure Copilot with project context |
| [**02**](https://copilot-dev-days.github.io/agent-lab-python/docs/step.html?step=02-design) | Design-First Frontend | Build UI with AI-assisted design |
| [**03**](https://copilot-dev-days.github.io/agent-lab-python/docs/step.html?step=03-quiz-master) | Custom Quiz Master | Create a specialized Copilot agent |
| [**04**](https://copilot-dev-days.github.io/agent-lab-python/docs/step.html?step=04-multi-agent) | Multi-Agent Development | Orchestrate multiple AI agents |

> 📝 Lab guides are also available in the [`workshop/`](workshop/) folder for offline reading.

---

## 🚀 Quick Start

**Prerequisites:** Python 3.13+, [uv](https://docs.astral.sh/uv/)

```bash
# Install dependencies
uv sync

# Run the app
uv run uvicorn app.main:app --reload --host 0.0.0.0 --port 8000
```

Then open [http://localhost:8000](http://localhost:8000) and start a game.

For full setup instructions, head to **[Part 00: Overview & Checklist](https://copilot-dev-days.github.io/agent-lab-python/docs/step.html?step=00-overview)**.

---

## 🤝 Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines. Please review our [Code of Conduct](CODE_OF_CONDUCT.md) before contributing.
