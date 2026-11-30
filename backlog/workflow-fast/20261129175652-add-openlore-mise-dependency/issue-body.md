**Что сделать**

Добавить [OpenLore](https://github.com/clay-good/OpenLore) в проект как зависимость через mise: пин `npm:openlore` (свежая стабильная 3.8.0, Node.js 22.22+) в `mise.toml`. Начальная capability — зависимость через mise; набор capability не ограничен, уточняется в процессе разработки.

**Зачем**

OpenLore — локальный code intelligence и guardrails для AI-агентов (граф кода, контекст сессии, коммит-гейт `openlore enforce`); нужен в стандартном окружении проекта.

**Готово, когда**
- [ ] openlore закреплён в `mise.toml` (npm-бэкенд, свежая стабильная версия)
- [ ] `mise install` ставит openlore, `openlore --version` отвечает

**Зависимости / блокеры**

— (нет)
