<!-- l10n-sync: source-file="README.md" -->
<div align="center">

🌐 [Português (BR)](README.pt_BR.md) | [Español](README.es.md)

# 🎉 Soc Ops

**Bingo Social para encuentros presenciales — conoce personas, marca tu cartón, gana.**

*El juego de presentación que realmente hace que la gente hable.*

[![Python 3.13+](https://img.shields.io/badge/Python-3.13+-3776AB?logo=python&logoColor=white)](https://python.org)
[![FastAPI](https://img.shields.io/badge/FastAPI-0.115+-009688?logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com)
[![HTMX](https://img.shields.io/badge/HTMX-powered-3D72D7)](https://htmx.org)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

</div>

---

## ¿Qué es Soc Ops?

> *Encuentra a alguien que vaya al trabajo en bici. Encuentra a alguien que hable tres idiomas. Encuentra a alguien que haya hecho paracaidismo.*

Soc Ops convierte las presentaciones incómodas en un juego. Los jugadores reciben un cartón de bingo 5×5 único lleno de preguntas sobre las personas a su alrededor. Acércate, haz la pregunta, marca el cuadro — el primero en conseguir **cinco en fila gana**.

Sin aplicaciones que descargar. Sin cuentas que crear. Solo personas hablando con personas.

---

## Cómo Funciona

```
El anfitrión crea el juego  →  Los jugadores se unen  →  Cada uno recibe un cartón único
        ↓
  Habla con personas           Marca tus cuadros          El primero en BINGO gana 🏆
  a tu alrededor           (detección en tiempo real)
```

1. **El anfitrión crea un juego** y comparte el enlace de sesión
2. **Los jugadores se unen** — cada uno recibe un cartón 5×5 único y aleatorio
3. **Encuentra tus coincidencias** — acércate y pregunta si el enunciado aplica
4. **Marca tus cuadros** — el cartón se actualiza en tiempo real
5. **¡Grita BINGO** cuando consigas cinco en fila!

---

## Ejemplos de Preguntas

| 🎵 Toca un instrumento | ✈️ Ha viajado a Asia | 🤹 Sabe hacer malabares |
|---|---|---|
| 🌶️ Le encanta la comida picante | 📚 Ha leído un libro este mes | 🌍 Ha vivido en otro país |
| 🐾 Tiene una mascota | 🎮 Juega videojuegos | 🏃 Ha corrido una maratón |

*Todas las preguntas son totalmente personalizables para tu evento.*

---

## Stack Tecnológico

| Capa | Tecnología |
|------|-----------|
| Backend | [FastAPI](https://fastapi.tiangolo.com) + [Uvicorn](https://www.uvicorn.org) |
| Plantillas | [Jinja2](https://jinja.palletsprojects.com) |
| Interactividad | [HTMX](https://htmx.org) — sin frameworks JS pesados |
| Sesiones | Basado en cookies con [itsdangerous](https://itsdangerous.palletsprojects.com) |
| Entorno | Python 3.13+ |

---

## 📚 Guía del Laboratorio

| Parte | Título | Qué Harás |
|:----:|-------|----------------|
| [**00**](https://copilot-dev-days.github.io/agent-lab-python/docs/step.html?step=00-overview) | Visión General y Lista de Verificación | Entiende la app, prepara tu entorno |
| [**01**](https://copilot-dev-days.github.io/agent-lab-python/docs/step.html?step=01-setup) | Configuración y Context Engineering | Configura Copilot con contexto del proyecto |
| [**02**](https://copilot-dev-days.github.io/agent-lab-python/docs/step.html?step=02-design) | Desarrollo Frontend Orientado al Diseño | Construye UI con diseño asistido por IA |
| [**03**](https://copilot-dev-days.github.io/agent-lab-python/docs/step.html?step=03-quiz-master) | Quiz Master Personalizado | Crea un agente Copilot especializado |
| [**04**](https://copilot-dev-days.github.io/agent-lab-python/docs/step.html?step=04-multi-agent) | Desarrollo Multi-Agente | Orquesta múltiples agentes de IA |

> 📝 Las guías del laboratorio también están disponibles en la carpeta [`workshop/`](workshop/) para lectura sin conexión.

---

## 🚀 Inicio Rápido

**Requisitos:** Python 3.13+, [uv](https://docs.astral.sh/uv/)

```bash
# Instalar dependencias
uv sync

# Ejecutar la aplicación
uv run uvicorn app.main:app --reload --host 0.0.0.0 --port 8000
```

Luego abre [http://localhost:8000](http://localhost:8000) e inicia un juego.

Para instrucciones completas, dirígete a **[Parte 00: Visión General](https://copilot-dev-days.github.io/agent-lab-python/docs/step.html?step=00-overview)**.
