---
type: meta
title: "Hot Cache"
updated: 2026-06-04T00:00:00
tags:
  - meta
  - hot-cache
status: evergreen
related:
  - "[[index]]"
  - "[[log]]"
  - "[[Wiki Map]]"
---

# Recent Context

Navigation: [[index]] | [[log]] | [[overview]]

## Last Updated

2026-06-05: **FVTT Statblock Importer ingestado** — módulo `dh-statblock-importer` de brunocalado. Formatos de importación para 8 tipos de items (adversarios, ambientes, armas, armaduras, features, domain cards, loot, consumibles). Incluye prompt mágico de IA y reglas de detección automática de acciones. Ver [[daggerheart-fvtt-statblock-importer]].

## Key Recent Facts

- **FVTT Statblock Importer**: módulo `dh-statblock-importer` documentado. Para importar a Foundry, usar los formatos en [[daggerheart-fvtt-statblock-importer]] o el "Prompt Mágico" para que Claude formatee el texto crudo. La detección automática de acciones incluye: mark stress, spend fear, tiradas de reacción, ataques, y dados como inline rolls `[[/r XdY]]`.
- **Set de Morva** creado: 6 piezas T3–T4 + 2 consumibles + set bonuses. Loop central: dolor dado/recibido como recurso. Ver [[daggerheart-set-morva]].
- El vault tiene un dominio completo de **Daggerheart** (TTRPG de Critical Role). Hub en `wiki/domains/daggerheart/_index.md`.
- 21 archivos fuente en `.raw/DaggerHeart/`: bestiario T1–T4, 3 campañas, armas/armaduras T1–T4, ambientes oficiales + homebrew, 3 mecánicas caseras.
- La campaña **El Fin de Branneth** es el recurso más rico: 15 salas de mazmorra, 5 finales posibles, contexto grimdark con la Reina Encadenada.
- CoreDagger.md (1.2MB) no pudo leerse completo — contiene el reglamento base completo.

## Recent Changes

- Created: [[daggerheart-fvtt-statblock-importer]] (FVTT Statblock Importer reference)
- Updated: [[domains/daggerheart/_index]] (nueva entrada), [[index]] (47 pages), [[log]] (nueva entrada)
- Previo: [[daggerheart-set-morva]] (Set de Morva, T3–T4 homebrew)
- Previo: [[daggerheart-adversarios-oficiales]], [[daggerheart-adversarios-inventados]], [[daggerheart-campañas]], [[daggerheart-equipamiento]], [[daggerheart-encuentros]], [[daggerheart-mecanicas-nuevas]]

## Active Threads

- El usuario juega Daggerheart como GM. El vault es su biblioteca de referencia durante sesiones.
- `CoreDagger.md` (1.2MB) pendiente de ingestión parcial — demasiado grande para leer completo. Considerar ingesta por secciones.
- Adversarios custom (Velk, Avelin Khoras) sugieren campaña propia en desarrollo.

## Plugin State

- **Version**: 1.9.2
- **Skills registrados**: 11 (configurados esta sesión en `.claude/commands/`)
- **Wiki pages**: 45 total (34 previas + 11 nuevas de Daggerheart)
- **Fuentes ingestadas**: 23 (1 previas de claude-obsidian ecosystem + 21 de DaggerHeart + 1 original)

---

*Entradas anteriores (resumidas):*

2026-05-17: v1.7.1 patch completo; todos los findings del audit cerrados (BLOCKER + 6 HIGH). Branch `v1.7.0-compound-vault` local, sin push. Score 100/100 verifier. Ver hot.md anterior para detalle completo del ciclo de release v1.6.0–v1.7.1 y DragonScale mechanisms 1–4.
