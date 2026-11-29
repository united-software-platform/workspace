# Spec Delta

## MODIFIED Requirements

### Requirement: Носитель навыка

Навык SHALL ставиться установкой openspec (project-скоуп) в `.claude/skills/solution-extract/`
и `.zcode/skills/solution-extract` на машине получателя с тем же содержанием; каталоги
харнеса не отслеживаются в git. Шаблон пакета `package-template.md` SHALL лежать в каталоге
навыка. Навык SHALL открываться объявлением предмета «продукт».

#### Scenario: Навык доступен в двух точках входа

- **WHEN** сравнивают навык в `.claude/skills/solution-extract/` и в `.zcode/skills/solution-extract`
- **THEN** содержание одинаково

#### Scenario: Шаблон рядом с навыком

- **WHEN** навык собирает черновик пакета
- **THEN** он берёт состав частей из шаблона в своём каталоге

#### Scenario: Установка воспроизводит носитель

- **WHEN** openspec init с project-скоупом выполнен на машине получателя
- **THEN** навык доступен харнесу, а `git status --porcelain` не называет его файлы
