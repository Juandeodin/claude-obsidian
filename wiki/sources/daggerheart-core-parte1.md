---
type: source
title: "Daggerheart Core Rulebook — Parte 1: Jugadores"
created: 2026-06-07
updated: 2026-06-07
address: c-000003
tags: [daggerheart, ttrpg, core-rules, character-creation, mechanics]
status: evergreen
source_file: ".raw/DaggerHeart/CoreDagger.md"
source_chapters: "Introducción + Capítulo 1 (Creación de Personaje) + Capítulo 2 (Mecánicas Core)"
related:
  - "[[Daggerheart]]"
  - "[[Clases Daggerheart]]"
  - "[[Ancestrias y Comunidades Daggerheart]]"
  - "[[Mecanicas Core Daggerheart]]"
  - "[[daggerheart-core-parte2]]"
---

# Daggerheart Core — Parte 1: Jugadores

Resumen de los Capítulos 1 y 2 del manual base de Daggerheart (CoreDagger.md, ~19.000 líneas). Cubre todo lo que el jugador necesita saber: creación de personaje y mecánicas de juego.

> [!key-insight] Filosofía del juego
> Daggerheart es un juego narrativo primero. El combate no tiene orden de turnos fijo ni rejilla obligatoria. Los dados solo entran en juego cuando el resultado es incierto **y** dramáticamente interesante. Si el personaje tiene una Experiencia relevante, el GM puede omitir la tirada.

---

## Introducción

- **Dados de dualidad**: dos d12 de colores distintos (Dado de Esperanza / Dado de Miedo). El total determina éxito/fallo; el dado más alto determina si la tirada es "con Esperanza" o "con Miedo".
- **Diseño asimétrico**: los jugadores tiran 2d12. El GM tira 1d20 para adversarios.
- **3–6 jugadores**: un GM + 2–5 jugadores cada uno con un PJ.
- **No hay victoria/derrota**: el objetivo es construir una historia colaborativa emocionante.

---

## Creación de Personaje

El personaje se construye con cuatro pilares:

| Pilar | Qué define |
|-------|------------|
| **Clase** | Estadísticas base (EVA, HP), dominios disponibles, rasgos y Hope Feature |
| **Subclase** | Rasgo Spellcast, Feature Foundation/Specialization/Mastery |
| **Ancestría** | Apariencia, dos rasgos de ancestría |
| **Comunidad** | Origen cultural, un rasgo de comunidad |

Además:
- **Dominios y Cartas**: elige cartas de los dos dominios de tu clase para construir tu loadout.
- **Experiencias**: bonificadores narrativos que se gastan con Esperanza para mejorar tiradas relevantes.
- **Rasgos** (Traits): Agility, Strength, Finesse, Instinct, Presence, Knowledge.
- **Arma primaria** (Tier 1 a elección).
- **Armadura** (base score + umbrales de daño).

Ver detalles: [[Clases Daggerheart]] · [[Ancestrias y Comunidades Daggerheart]]

---

## Mecánicas Core (Capítulo 2)

Para referencia rápida de reglas, ver: [[Mecanicas Core Daggerheart]]

### Resumen de Tiradas de Acción

```
1. Elige el Rasgo que aplica.
2. El GM fija la Dificultad (abierta o en secreto).
3. Tira 2d12 + Rasgo (+ modificadores de Experiencia / ventaja).
4. Si el total ≥ DIF → éxito. Si el dado de Esperanza es mayor → con Esperanza. Si el de Miedo → con Miedo.
5. Si ambos dados son iguales → Crítico (éxito automático + limpiar 1 Estrés + Hope).
```

### Economía Hope / Fear

| Recurso | Quién lo tiene | Cómo se gana | Cómo se gasta |
|---------|---------------|--------------|--------------|
| Esperanza | Jugadores (máx. 6) | Tirada con Esperanza | Ayudar aliado, usar Experiencia, Tag Team, Hope Feature (3 Hope) |
| Miedo | GM | PJ tira con Miedo | Destacar adversario, activar Fear Move de entorno, movimientos especiales |

### Condiciones

| Condición | Efecto |
|-----------|--------|
| **Oculto** (*Hidden*) | Todas las tiradas contra ti tienen desventaja. Se pierde al atacar o ser visto. |
| **Restringido** (*Restrained*) | No puedes moverte. Sí puedes actuar. |
| **Vulnerable** | Todas las tiradas contra ti tienen ventaja. |
| **Envenenado** (*Poisoned*) | 1d10 daño físico directo cada vez que actúas. |
| **En Llamas** (*On Fire*) | 2d6 daño mágico adicional al final de cada acción. |

Las condiciones "temporales" se eliminan con una tirada de acción (DIF según el GM). Las "especiales" tienen requisitos propios.

### Rangos

| Rango | Distancia aprox. |
|-------|-----------------|
| Cuerpo a Cuerpo (Melee) | Contacto físico |
| Muy Cerca (Very Close) | 1,5–3 m |
| Cerca (Close) | 3–9 m |
| Lejos (Far) | 9–30 m |
| Muy Lejos (Very Far) | 30–90 m |

### HP, Estrés y Muerte

- **HP**: cuando marcas el último HP → Movimiento de Muerte (elige uno):
  - *Llamarada de Gloria*: una acción que crítica automáticamente, luego mueres.
  - *Evitar la Muerte*: caes inconsciente, la situación empeora. Revives cuando un aliado te cura o en descanso largo.
  - *Todo o Nada*: tira Duality Dice. Si gana Esperanza → te quedas en pie y recuperas HP/Estrés. Si gana Miedo → mueres.
- **Estrés**: al marcar el último Estrés → te vuelves *Vulnerable* hasta limpiar al menos 1. Si debes marcar Estrés pero ya estás lleno → marca 1 HP en su lugar.
- **Cicatrices**: si eliges Evitar la Muerte, tira el dado de Esperanza. Si el resultado ≤ nivel → ganas una cicatriz (pierde 1 slot de Esperanza permanentemente).

### Descansos

| Descanso | Duración | Movimientos disponibles | GM gana |
|----------|----------|------------------------|---------|
| Corto | ~1 hora | Elige 2: Curar heridas (1d4+tier HP), Limpiar Estrés (1d4+tier), Reparar armadura (1d4+tier slots), Prepararse (1 Hope; 2 si con aliados) | 1d4 Fear |
| Largo | ~varios horas | Elige 2: Curar todo, Limpiar todo, Reparar todo, Prepararse, Trabajar en Proyecto | 1d4 + nº de PJs Fear + avanzar countdown largo |

- Máximo 3 descansos cortos antes de un descanso largo obligatorio.
- Las features "por descanso" se recargan en cualquier descanso; "por descanso largo" solo en largo; "por sesión" no se recargan con descanso.

### Armadura

- **Puntuación de Armadura** (máx. 12): número de slots que puedes marcar.
- **Umbrales** (Mayor/Severe): al recibir daño, compara con umbrales para determinar cuántos HP se marcan (Minor=1HP, Major=2HP, Severe=3HP). Tu nivel se suma a los umbrales base.
- Marcar 1 slot de armadura **reduce la severidad del daño en un umbral** (Severe→Major→Minor→Nada). Solo 1 slot por golpe.
- Sin armadura: Armadura 0, umbral Major = nivel, umbral Severe = 2×nivel.

### Daño

- Tirada de daño: número de dados = tu Proficiencia (empieza en 1).
- Crítico: daño máximo posible + tirada de daño normal.
- Tipos: Físico (phy) / Mágico (mag). Directo = no puede reducirse con slots de armadura.
- Resistencia: halva el daño antes de comparar con umbrales.

### Oro

Tres denominaciones: **puñados → bolsas → cofres** (10:1 cada nivel). No hay precios fijos; el GM determina valores según la campaña.

---

## Cartas de Dominio

Cada personaje lleva un **loadout** de cartas activas y un **vault** de cartas en reserva. En cada descanso puedes intercambiar cartas entre el vault y el loadout. Las cartas tienen:
- **Recall Cost**: coste en Esperanza para recuperar la carta al vault si fue gastada/usada.
- Niveles 1–9 (los PJ acceden a niveles según su Tier).

---

## Niveles y Tiers

| Tier | Niveles | Proficiencia |
|------|---------|--------------|
| 1 | Nivel 1 | 1 |
| 2 | Niveles 2–4 | 2 |
| 3 | Niveles 5–7 | 3 |
| 4 | Niveles 8–10 | 4 |

Al subir de nivel: elige entre aumentar un Rasgo, añadir un slot de HP o Estrés, tomar una nueva carta de dominio, o elegir una feature de subclase (Specialization/Mastery).

---

> [!note] Fuente
> `.raw/DaggerHeart/CoreDagger.md` líneas 1–12816 (Introducción + Capítulo 1 + Capítulo 2).
> Capítulo 3 en adelante → [[daggerheart-core-parte2]]
