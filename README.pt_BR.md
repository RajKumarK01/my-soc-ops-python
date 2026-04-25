<!-- l10n-sync: source-file="README.md" -->
<div align="center">

🌐 [Português (BR)](README.pt_BR.md) | [Español](README.es.md)

# 🎉 Soc Ops

**Bingo Social para encontros presenciais — conheça pessoas, marque seu cartão, ganhe.**

*O jogo de quebra-gelo que realmente faz as pessoas conversarem.*

[![Python 3.13+](https://img.shields.io/badge/Python-3.13+-3776AB?logo=python&logoColor=white)](https://python.org)
[![FastAPI](https://img.shields.io/badge/FastAPI-0.115+-009688?logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com)
[![HTMX](https://img.shields.io/badge/HTMX-powered-3D72D7)](https://htmx.org)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

</div>

---

## O que é Soc Ops?

> *Encontre alguém que vá de bicicleta para o trabalho. Encontre alguém que fale três idiomas. Encontre alguém que já fez paraquedismo.*

Soc Ops transforma apresentações constrangedoras em um jogo. Os jogadores recebem um cartão de bingo 5×5 único com perguntas sobre as pessoas ao redor. Aproxime-se, faça a pergunta, marque o quadrado — o primeiro a conseguir **cinco em linha vence**.

Sem aplicativo para baixar. Sem conta para criar. Apenas pessoas conversando com pessoas.

---

## Como Funciona

```
Anfitrião cria o jogo  →  Jogadores entram  →  Cada um recebe um cartão único
        ↓
  Converse com pessoas        Marque seus quadros       Primeiro no BINGO ganha 🏆
  ao seu redor            (detecção em tempo real)
```

1. **O anfitrião cria um jogo** e compartilha o link da sessão
2. **Os jogadores entram** — cada um recebe um cartão 5×5 único e aleatório
3. **Encontre seus pares** — aproxime-se e pergunte se o enunciado se aplica
4. **Marque seus quadrados** — o cartão atualiza em tempo real
5. **Grite BINGO** quando conseguir cinco em linha!

---

## Exemplos de Perguntas

| 🎵 Toca um instrumento | ✈️ Já viajou para a Ásia | 🤹 Sabe fazer malabarismo |
|---|---|---|
| 🌶️ Adora comida apimentada | 📚 Leu um livro este mês | 🌍 Já viveu em outro país |
| 🐾 Tem um animal de estimação | 🎮 Joga videogame | 🏃 Já correu uma maratona |

*Todas as perguntas são totalmente personalizáveis para o seu evento.*

---

## Stack Tecnológico

| Camada | Tecnologia |
|--------|-----------|
| Backend | [FastAPI](https://fastapi.tiangolo.com) + [Uvicorn](https://www.uvicorn.org) |
| Templating | [Jinja2](https://jinja.palletsprojects.com) |
| Interatividade | [HTMX](https://htmx.org) — sem frameworks JS pesados |
| Sessões | Baseado em cookies com [itsdangerous](https://itsdangerous.palletsprojects.com) |
| Runtime | Python 3.13+ |

---

## 📚 Guia do Lab

| Parte | Título | O Que Você Vai Fazer |
|:----:|-------|----------------|
| [**00**](https://copilot-dev-days.github.io/agent-lab-python/docs/step.html?step=00-overview) | Visão Geral & Lista de Verificação | Entenda o app, prepare seu ambiente |
| [**01**](https://copilot-dev-days.github.io/agent-lab-python/docs/step.html?step=01-setup) | Configuração & Engenharia de Contexto | Configure o Copilot com contexto do projeto |
| [**02**](https://copilot-dev-days.github.io/agent-lab-python/docs/step.html?step=02-design) | Frontend Design-First | Construa UI com design assistido por IA |
| [**03**](https://copilot-dev-days.github.io/agent-lab-python/docs/step.html?step=03-quiz-master) | Quiz Master Personalizado | Crie um agente Copilot especializado |
| [**04**](https://copilot-dev-days.github.io/agent-lab-python/docs/step.html?step=04-multi-agent) | Desenvolvimento Multi-Agente | Orquestre múltiplos agentes de IA |

> 📝 Os guias do lab também estão disponíveis na pasta [`workshop/`](workshop/) para leitura offline.

---

## 🚀 Início Rápido

**Pré-requisitos:** Python 3.13+, [uv](https://docs.astral.sh/uv/)

```bash
# Instalar dependências
uv sync

# Executar o app
uv run uvicorn app.main:app --reload --host 0.0.0.0 --port 8000
```

Depois abra [http://localhost:8000](http://localhost:8000) e inicie um jogo.

Para instruções completas, acesse **[Parte 00: Visão Geral](https://copilot-dev-days.github.io/agent-lab-python/docs/step.html?step=00-overview)**.
