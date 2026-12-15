# ADR-0002: Подпроекты projects/ не правят файлы зонтика

## Status

accepted (auto-accepted, unreviewed)

**Domains**: 

## Context

Агент из подпроекта forge добавил задачи init-tessera-rules и openspec-init-forge с dir= в корневой mise.toml вместо mise.toml самого подпроекта; граница должна быть явной для всех агентов

## Decision

Подпроекты projects/ не правят файлы зонтика

## Consequences

Задачи подпроектов живут только в их собственных mise.toml; изменения корневых mise.toml/AGENTS.md/openspec/docs из подпроектов запрещены; агент зонтика не правит подпроекты без поручения

> Recorded by openlore decisions on 2026-12-01
> Decision ID: df5dc26b


