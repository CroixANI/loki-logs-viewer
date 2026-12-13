# loki-logs-viewer

Просмотрщик выгрузок Grafana Loki (JSON) на Python + Streamlit.

## Проверки перед pull request
- Python: версия из `.python-version` (3.11, как в CI).
- Окружение: `uv venv .venv && uv pip install --python .venv -r requirements.txt`.
- Тесты: `PYTHONPATH=. .venv/bin/pytest tests/ -q`.
- Сборка Windows EXE (PyInstaller, `requirements-desktop.txt`) — только в CI при релизе.

## Правила для агентов
- Изменения только через отдельную ветку и pull request.
- Не сливать pull request, не включать auto-merge, не использовать --admin.
- Не коммитить секреты, токены и .env.
