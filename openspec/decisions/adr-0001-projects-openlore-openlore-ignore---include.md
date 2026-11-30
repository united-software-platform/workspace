# ADR-0001: Впуск projects в индекс OpenLore через .openlore-ignore, не через --include

## Status

accepted (auto-accepted, unreviewed)

**Domains**: 

## Context

trusted --include (и config includePatterns) по контракту include-override перекрывает ВСЕ exclusion-слои, включая excludePatterns: venv вложенных клонов попадал в индекс. Негации в .openlore-ignore грузятся после .gitignore, впускают projects и оставляют все барьеры (.venv built-in skip, excludes, filePolicies) действующими

## Decision

Впуск projects в индекс OpenLore через .openlore-ignore, не через --include

## Consequences



> Recorded by openlore decisions on 2026-11-30
> Decision ID: a9a5dda0


