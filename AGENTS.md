# AGENTS.md

Инструкция для AI-агентов при работе с репозиторием. Подробности — в `README.md`. Память проекта — в `MEMORY.md` (читать при начале работы).

## Проект

**oleg_commander** — локальный Linux MCP-сервер (рабочий прототип): файловая система, SSH/SFTP, Git, терминал, Docker, systemd, просмотр процессов, локальные подтверждения и аудит действий.

## Структура

- `src/oleg_commander/` — `server.py`, `cli.py` (точка входа `oleg-commander = oleg_commander.cli:main`), `config.py`, `security.py`, `audit.py`, `tool_result.py`.
- `src/oleg_commander/services/` — `approval_service.py`, `command_service.py`, `https_transport.py`, `path_service.py`, `secure_filesystem.py`.
- `src/oleg_commander/tools/` — сами инструменты.
- `tests/` — pytest; `config.example.yaml` — шаблон конфигурации.

## Команды

```bash
python3 -m venv .venv
.venv/bin/python -m pip install -e '.[dev]'
cp config.example.yaml config.yaml   # отредактировать под пути/хосты
.venv/bin/oleg-commander doctor
.venv/bin/python -m pytest -q
```

## Архитектура: ключевые факты

- Удалённый доступ — только HTTPS со статическим Bearer-токеном; OAuth не реализован. Режим чтения включён по умолчанию.
- Сервисы Docker/systemd, доступ к каталогам и SSH-хостам — только по явным разрешённым спискам. Не запускать сервер с правами root.
- `config.yaml` не коммитится; при запуске в другом каталоге задавать `OLEG_COMMANDER_CONFIG=/полный/путь/config.yaml` — явное указание отсутствующего файла прекращает загрузку.

## Правила

- Python 3.11+, PEP 8, существующий стиль проекта. Подтверждения и аудит действий — обязательная часть контракта, не отключать ради удобства.
- Безопасность — приоритет: тесты безопасности и регрессий (`test_security_regressions.py`, `test_filesystem_boundaries.py`, `test_approval_audit.py`, `test_terminal_git_hardening.py`) не ослаблять и не отключать ради зелёного результата.
- Секреты и пароли SSH-хостов — только в локальном `config.yaml`, не в коде, тестах и документации.
- Работать в отдельной ветке от `main`, оформлять PR. Проект требует проверки на реальных хостах.
