# openlore-integration Specification

## Purpose
TBD - created by archiving change add-openlore-integration. Update Purpose after archive.

## Requirements

### Requirement: Зависимость через mise

OpenLore SHALL закрепляться в `mise.toml` пином npm-бэкенда (`npm:openlore`, точная свежая
стабильная версия) и ставиться командой `mise install` вместе с прочим инструментарием
окружения. Рантайм Node.js SHALL удовлетворять требованию версии OpenLore текущим пином
`node` без отдельной правки.

#### Scenario: Установка на новом клоне

- **WHEN** выполнен `mise install` в клоне репозитория
- **THEN** `mise exec -- openlore --version` отвечает установленной версией

### Requirement: Интеграция репозитория единственной поверхностью

Интеграция OpenLore в репозиторий SHALL выполняться задачей mise `init-openlore`
(`openlore install --repo-only --agent agents-md`): поверхность одна — блок в `AGENTS.md`;
пользовательские (user-scope) записи не создаются. Повторное исполнение задачи MUST быть
идемпотентным.

#### Scenario: Повторный прогон задачи

- **WHEN** `mise run init-openlore` исполнен повторно
- **THEN** файлы поверхностей харнесов (`CLAUDE.md`, `.mcp.json`, `.clinerules`,
  `.windsurf/` и прочие) не создаются и не изменяются

### Requirement: Поверхности харнесов вне git

Файлы поверхностей харнесов и их регистрация (корневой `.mcp.json`, `CLAUDE.md`,
`.clinerules`, `.github/copilot-instructions.md`, `.vibe/`, `.windsurf/`) MUST NOT
коммититься: точка входа агентов в репозитории одна — `AGENTS.md`.

#### Scenario: Чистота статуса после интеграции

- **WHEN** задача `init-openlore` исполнена
- **THEN** `git status --porcelain` не называет файлов поверхностей харнесов

### Requirement: Регистрация MCP — локальный выбор машины

MCP-сервер OpenLore SHALL регистрироваться в конфигурации харнесса на машине пользователя
(для ZCode — `.zcode/config.json`, ключ `mcp.servers`) командой `mise x -- openlore mcp
--preset substrate`. Репозиторий регистрацию NOT несёт: конфигурации харнесов — локальный
выбор сессии, не общий контракт.

#### Scenario: Инструменты после рестарта сессии

- **WHEN** регистрация выполнена и сессия харнесса перезапущена в корне репозитория
- **THEN** инструменты OpenLore доступны и отвечают (например, `orient`)

### Requirement: Индекс вне git

Каталог `.openlore/` (граф, векторный индекс, журнал решений) MUST быть исключён из git:
это состояние машины, не воспроизводимое из репозитория.

#### Scenario: Статус чист после перестройки индекса

- **WHEN** корпус перестроен командой анализа в полную силу
- **THEN** `git status --porcelain` не называет `.openlore/`

### Requirement: Корпус поиска без окружений зависимостей

Корпус поиска (BM25, векторный и спека-слои) SHALL покрывать репозиторий и клоны
`projects/**` и MUST исключать окружения зависимостей: `.venv/`, `node_modules/`,
`__pycache__/`. Включение gitignored-клонов выполняется флагом `--include` команды
анализа: настройки `includePatterns` конфигурации gitignore-фильтр не пробивают.

#### Scenario: Поиск по функциям клона

- **WHEN** корпус перестроен с включением клонов и исключением окружений
- **THEN** запрос по латинским идентификаторам находит функции скриптов клона
  (например, `ensure_sources` в `scripts/setup.sh` tessera)
- **AND** символы site-packages не попадают в выдачу поиска

### Requirement: Внешние провайдеры через .env

Координаты и ключи внешних LLM/embedding-провайдеров OpenLore (openai-compat эндпоинт,
ключ, модель; embedding-эндпоинт, ключ, модель; журнал генерации) SHALL лежать в `.env`
(git-ignored), имена переменных — в `.env.example` без значений. Смена embedding-модели
MUST сопровождаться полной перестройкой векторного индекса: размерность векторов меняется.

#### Scenario: Шаблон имён переменных

- **WHEN** поставка добавляет или переименовывает переменную окружения
- **THEN** `.env.example` перечисляет её имя с пустым значением той же правкой

### Requirement: Границы генерации спек

Автоматическая генерация спек (`openlore generate`) SHALL требовать настроенного
LLM-провайдера; без него доступен путь доказательств (`prepare_spec_generation`) — сбор
evidence по домену с авторством спеки за хостом. Сгенерированные или собранные по evidence
спеки MUST проходить `openspec validate` и приёмку владельца до вхождения в
`openspec/specs/`.

#### Scenario: Генерация без ключа

- **WHEN** LLM-провайдер не настроен
- **THEN** `openlore generate --dry-run` выполняется без вызовов провайдера,
  а полная генерация сообщает об отсутствии подключения
