---
type: source
title: "Daggerheart — FVTT Statblock Importer (dh-statblock-importer)"
source_files:
  - ".raw/DaggerHeart/FVTT-statblock-importer-instructions.json"
ingested: 2026-06-05
created: 2026-06-05
updated: 2026-06-05
tags: [daggerheart, foundry, herramientas, importacion, referencia]
status: evergreen
related:
  - "[[Daggerheart]]"
  - "[[daggerheart-adversarios-oficiales]]"
  - "[[daggerheart-adversarios-inventados]]"
  - "[[daggerheart-equipamiento]]"
  - "[[daggerheart-encuentros]]"
  - "[[domains/daggerheart/_index|Daggerheart Domain]]"
---

# Daggerheart FVTT Statblock Importer

Módulo de FoundryVTT por **brunocalado** (`dh-statblock-importer`) que importa statblocks de Daggerheart desde texto plano formateado. Compatible con sistema Daggerheart v2.2.5+.

- GitHub: `brunocalado/dh-statblock-importer`
- Discord soporte: canal del servidor del módulo

---

## Formatos de Importación

> [!tip] Nota de IA
> Si el texto crudo no sigue el formato exacto, usar el [[#Prompt Mágico de Formato]] de esta página para que Claude lo convierta automáticamente.

---

### Adversario (Adversary)

```
[NOMBRE]
Tier [X] [Tipo]
[Descripción]
Motives & Tactics: [Motivo 1, Motivo 2...]
Difficulty: [X] | HP: [X] | Stress: [X] | Thresholds: [Major]/[Severe]
ATK: [+/-X] | [Nombre Arma]: [Alcance] | [Fórmula Daño] [Tipo]
Experience: [Nombre] [+X]
FEATURES
[Nombre Feature] - [Passive/Action/Reaction]: [Descripción]
```

**Reglas clave:**
- El nombre debe ser la **primera línea exacta**
- `Tier X Tipo` en la **segunda línea** (ej. `Tier 1 Solo`, `Tier 2 Horde (5/HP)`)
- Hordas: el módulo extrae el HP automáticamente del paréntesis
- Stats separables por `|` o en líneas separadas
- `Difficulty:` acepta erratas como "Diffi culty"
- Alcances válidos: `Very Close`, `Close`, `Far`, `Melee`, `Very Far`
- Tipos de daño: `phy` (physical), `mag` (magical)

**Ejemplo:**
```
CAVE OGRE
Tier 1 Solo
A massive humanoid who sees all sapient life as food.
Motives & Tactics: Bite off heads, feast, rip limbs, stomp, throw enemies
Difficulty: 13 | Thresholds: 8/15 | HP: 8 | Stress: 3
ATK: +1 | Club: Very Close | 1d10+2 phy
Experience: Throw +2
FEATURES
Bone Breaker - Passive: The Ogre's attacks deal direct damage.
Hail of Boulders - Action: Mark a Stress to throw at all targets in Far range. 1d10+2 physical damage.
```

---

### Ambiente (Environment)

```
[NOMBRE]
Tier [X] [Tipo de Ambiente]
[Descripción]
Impulses: [Impulso 1, Impulso 2...]
Difficulty: [X]
Potential Adversaries: [Grupo] ([Actor1], [Actor2])
FEATURES
[Nombre] - [Passive/Action/Reaction]: [Descripción]
```

**Reglas clave:**
- Usar para escenas de exploración, sociales, travesía, eventos
- `Impulses:` reemplaza a `Motives & Tactics`
- `Potential Adversaries:` el módulo busca los actores en los compendios configurados (ej. `daggerheart.adversaries`)
- Viñetas (`•` o `-`) en descripciones se convierten automáticamente a listas HTML

**Ejemplo:**
```
ABANDONED GROVE
Tier 1 Exploration
A former druidic grove lying fallow and fully reclaimed by nature.
Impulses: Draw in the curious, echo the past
Difficulty: 11
Potential Adversaries: Beasts (Bear, Dire Wolf), Guardians (Treant, Dryad)
FEATURES
Overgrown Battlefield - Passive: A PC can make an Instinct Roll to investigate.
• Traces of a battle litter the ground.
• A moss-covered tree is actually a corpse.
```

---

### Arma (Weapon)

```
Tier [X] [NOMBRE] [Rasgo] [Alcance] [Daño] [Carga] [Feature opcional]
[Descripción]
```

**Orden obligatorio en la primera línea:**
1. `Tier X` (opcional — defecto Tier 1)
2. Nombre (todo antes del Rasgo)
3. Rasgo: `Agility`, `Finesse`, `Strength`, `Knowledge`, `Presence`, `Instinct`
4. Alcance: `Melee`, `Very Close`, `Close`, `Far`, `Very Far`
5. Daño: `d8 phy`, `1d10+2 mag`, `d6 phy/mag` (dados: d4/d6/d8/d10/d12/d20)
6. Carga: `One-Handed`, `Two-Handed`
7. Feature (opcional): texto restante = nombre/descripción corta del rasgo especial

**Ejemplos:**
```
Tier 1 Broadsword Strength Melee d10 phy Two-Handed
A heavy blade favored by knights.

Tier 2 Nightblade Finesse Close d8+2 mag One-Handed Shadowstep: Teleport to target on hit.
This blade seems to be made of solidified shadow.
```

---

### Armadura (Armor)

```
Tier [X] [NOMBRE] [Umbral Mayor] / [Umbral Severo] [Puntuación] [Feature opcional]
[Descripción]
```

**Orden obligatorio en la primera línea:**
1. `Tier X` (opcional — defecto Tier 1)
2. Nombre (todo antes de los números de umbral)
3. Umbrales: dos enteros separados por `/` (ej. `7 / 16`)
4. Puntuación Base: entero único (ej. `4`)
5. Feature (opcional): texto restante (formato: `Nombre: Descripción`)

**Ejemplos:**
```
Improved Gambeson Armor 7 / 16 4 Flexible: +1 to Evasion
A sturdy padded jacket reinforced with rivets.

Tier 2 Improved Chainmail Armor 11 / 24 5 Heavy: -1 to Evasion
Interlocking metal rings form this protective mesh.
```

---

### Saqueo / Consumible (Loot / Consumable)

Ambos usan el mismo formato simple. Separar múltiples items con **una línea en blanco**.

```
[NOMBRE]
[Descripción...]
[Más descripción...]
```

**Ejemplos:**
```
Ancient Golden Chalice
A heavy goblet encrusted with rubies, likely from the Old Era.
It hums slightly when touched.

Potion of Minor Healing
Restores 2 Hit Points or clears 1 Stress when consumed.
Tastes like strawberries.
```

---

### Feature

```
[NOMBRE] - [Action/Reaction/Passive]
[Descripción]
```

Si se omite el tipo, se crea sin forma específica.

**Ejemplos:**
```
True Attack - Action
You attack with advantage.

Iron Will - Passive
You have resistance to Fear effects.
```

---

### Carta de Dominio (Domain Card)

```
[NOMBRE]
Level [X] [DOMINIO] [TIPO]
Recall Cost: [Y]
[Descripción]
```

- Nivel: 1–10
- Tipo: `spell`, `ability`, `grimoire`
- Recall Cost: 0–20

**Ejemplo:**
```
Fireball
Level 3 Codex Spell
Recall Cost: 2
Deal 3d8 magic damage to all enemies in Close range.
```

---

## Toggle "+Features"

Al activar este toggle al importar un adversario o ambiente, el módulo **también crea las features como items independientes** en las carpetas:
- `✨ Adversary Features`
- `✨ Environment Features`

Útil para reutilizar features en múltiples adversarios.

---

## Detección Automática de Acciones

Al importar features, el módulo detecta patrones y crea botones de acción automáticamente:

| Patrón detectado | Acción creada |
|-----------------|---------------|
| `mark stress` / `mark X stress` | Coste Stress (por defecto 1) |
| `spend fear` / `spend X fear` | Coste Fear (por defecto 1) |
| `{Trait} Reaction Roll` | Tirada de Reacción por Rasgo (Strength/Agility/Finesse/Instinct/Presence/Knowledge) |
| `make an attack` / `make a standard attack` | Tirada de Ataque |
| `XdY` / `XdY+Z` en cualquier texto | Envuelto en `[[/r XdY+Z]]` (clic para tirar) |
| Daño + fórmula de dados | Botón de daño (physical/magical, direct/indirect) |

**Prioridad detección de daño** (en orden):
1. `direct magic damage` → mágico, directo
2. `direct physical damage` → físico, directo
3. `direct damage` → físico, directo
4. `magic damage` → mágico, no directo
5. `physical damage` → físico, no directo
6. `damage` (defecto) → físico, no directo

---

## Prompt Mágico de Formato

Cuando el texto crudo (PDF, notas) no sigue el formato exacto, usar este prompt con Claude u otro LLM:

```
Role: You are a Daggerheart Statblock Formatter.
Task: Convert the provided "Raw Text" into the strict format required by the Importer module.
Constraint: Output ONLY the formatted text block. Do not add conversational text.

Formatting Rules:
1. Name: First line MUST be the name.
2. Meta: Second line MUST be "Tier X Type" (e.g., Tier 1 Solo).
3. Line Breaks: Force a new line after Name, Meta, Description, and before/after each Feature.
4. Blocks: Use Environment Format for Exploration, Social, Traversal, or Event. Otherwise, use Adversary Format.
5. Stats: Keep stats on separate lines or separated by "|".
6. Features: List under header FEATURES. Format: Name - Type: Description.
7. Damage: Use "Dice+Mod Type" or "Value Type". Use "phy" for physical or "mag" for magical.

[ADVERSARY]
{Name}
Tier {X} {Type}
{Description}
Motives & Tactics: {Motive 1, Motive 2...}
Difficulty: {X} | HP: {X} | Stress: {X} | Thresholds: {Major}/{Severe}
ATK: {Signed Bonus} | {Weapon}: {Range} | {Damage Formula} {Type}
Experience: {Name} {Bonus}
FEATURES
{Feature Name} - {Type}: {Description}

[ENVIRONMENT]
{Name}
Tier {X} {Type}
{Description}
Impulses: {Impulse 1...}
Difficulty: {X}
Potential Adversaries: {Group} ({Actor1}, {Actor2})
FEATURES
{Feature Name} - {Type}: {Description}

Raw Text to Convert:
[PEGAR TEXTO AQUÍ]
```

**Si el output de IA falla:** decirle *"You forgot the line breaks. Put Name, Tier, Description, and Motives on separate lines."*

---

## Troubleshooting

- **Line Breaks**: Nombre, Tier y Motives/Impulses NO deben mezclarse en la descripción
- **Damage Types**: deben ser `phy` o `mag` (no "physical", "magical")
- **Horde HP**: escribir exactamente `Tier X Horde (N/HP)` para que extraiga el HP

---

## Auto Add Features (módulo plantilla)

Para que features se añadan automáticamente a actores al crear mundos, el módulo ofrece una plantilla:

1. Descargar `my-daggerheart-features.zip` desde el repo
2. Extraer en `Data/modules/my-daggerheart-features/`
3. Generar el código de features desde el importer
4. Pegar en `features.js`
5. Activar el módulo "My Daggerheart Features" y reiniciar Foundry
