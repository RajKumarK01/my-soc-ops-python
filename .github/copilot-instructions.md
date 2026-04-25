# Copilot Workspace Instructions

## Mandatory Development Checklist

Complete all three before marking work done:

- [ ] Lint: uv run ruff check .
- [ ] Build: uv sync
- [ ] Test: uv run pytest

If uv is not on PATH (Windows), use:
- py -m uv run ruff check .
- py -m uv sync
- py -m uv run pytest

## Project Summary

Soc Ops is a Python FastAPI + Jinja2 + HTMX Social Bingo app.

## Working Rules

- Keep changes minimal and behavior-preserving unless redesign is requested.
- Prefer editing existing modules over creating new abstractions.
- Use snake_case and type hints where practical.
- Do not use VS Code Simple Browser for preview; use an external browser.

## Key Files

- app/main.py: routes and HTMX endpoints
- app/game_logic.py: board generation and bingo detection
- app/game_service.py: game session and persistence
- app/models.py: Pydantic models
- app/data.py: question bank
- app/templates/: Jinja2 pages/components
- app/static/css/app.css: utility CSS classes
- tests/test_api.py: API tests
- tests/test_game_logic.py: logic tests

## Common Commands

- uv run uvicorn app.main:app --reload --host 0.0.0.0 --port 8000
- uv run ruff check .
- uv run pytest

## Testing Guidance

- Logic changes: update tests/test_game_logic.py.
- Route/HTMX changes: update tests/test_api.py.
- Prefer deterministic tests.

## Change Summary Format

Include:
- what changed and why
- files touched
- lint/test results
- risks or TODOs
