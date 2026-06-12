---
type: concept
title: "Mecánicas Core Daggerheart"
created: 2026-06-07
updated: 2026-06-07
address: c-000007
tags: [daggerheart, ttrpg, mecanicas, reglas, referencia]
status: evergreen
related:
  - "[[Daggerheart]]"
  - "[[Clases Daggerheart]]"
  - "[[Guia GM Daggerheart]]"
  - "[[daggerheart-core-parte1]]"
---

# Mecánicas Core Daggerheart

Referencia rápida de todas las mecánicas de juego base. Para el contexto narrativo de estas reglas, ver [[daggerheart-core-parte1]].

---

## Dados de Dualidad

- Dos d12 de colores distintos: **Dado de Esperanza** (Hope Die) + **Dado de Miedo** (Fear Die).
- El total (dados + Rasgo + modificadores) determina éxito/fallo.
- El dado más alto determina **sabor**: Esperanza o Miedo.
- **Crítico**: ambos dados muestran el mismo número → éxito automático (aunque el total no alcance la DIF) + gana 1 Hope + limpia 1 Estrés.

| Resultado | ≥ DIF | Dado mayor | Consecuencia |
|-----------|-------|-----------|-------------|
| Éxito con Esperanza | ✓ | Esperanza | Jugador gana 1 Hope |
| Éxito con Miedo | ✓ | Miedo | GM gana 1 Fear; complicación |
| Fallo con Esperanza | ✗ | Esperanza | Jugador gana 1 Hope; consecuencias suaves |
| Fallo con Miedo | ✗ | Miedo | GM gana 1 Fear; consecuencias severas |
| Crítico | Automático | Empate | +Hope +Limpiar Estrés; en ataque: daño máximo + tirada |

---

## Tirada de Acción — 4 pasos

```
1. Rasgo: el GM indica qué rasgo aplica (y fija la DIF, abierta o en secreto).
2. Modificadores: ¿aplica alguna Experiencia? ¿ventaja/desventaja? ¿tokens de ayuda?
3. Tira: 2d12 + valor del Rasgo + modificadores. Anuncia total y dado mayor ("17 con Miedo").
4. Resuelve: GM y jugador describen juntos el resultado.
```

**Dificultades de referencia**: Fácil 8 · Normal 12 · Difícil 15 · Muy difícil 18+

---

## Los 6 Rasgos

| Rasgo | Usos típicos |
|-------|-------------|
| **Agility** | Correr, saltar, maniobrar, escalar, esquivar |
| **Strength** | Levantar, aplastar, apresar, carga física |
| **Finesse** | Control, esconder, manipular, sigilo, trampas |
| **Instinct** | Percibir, sentir, navegar, rastrear |
| **Presence** | Encantar, actuar, intimidar, engañar, liderar |
| **Knowledge** | Recordar, analizar, comprender, magia arcana |

---

## Hope

- Máximo 6 Hope por PJ. Se lleva entre sesiones.
- **Formas de gastar Hope:**

| Uso | Coste |
|-----|-------|
| Ayudar a un aliado (Help an Ally) | 1 Hope → rola d6 de ventaja para el aliado |
| Utilizar una Experiencia (Utilize an Experience) | 1 Hope → suma el modificador de Experiencia a la tirada |
| Experiencias adicionales | +1 Hope por cada Experiencia extra |
| Tag Team Roll | 3 Hope → combina esfuerzos con otro PJ en un momento épico |
| Hope Feature de clase | 3 Hope → activa la feature especial de la clase |

---

## Fear (GM)

- El GM empieza con Fear = número de PJs en la mesa.
- Gana Fear: cuando un PJ tira con Miedo; en descanso corto (+1d4); en descanso largo (+1d4+nPJs).
- **Formas de gastar Fear:**

| Uso | Coste |
|-----|-------|
| Destacar un adversario (activar su acción/movimiento) | 1–2 Fear |
| Activar un Fear Move de entorno | Varía (indicado en el stat block) |
| Hacer que un adversario actúe antes de lo esperado | 1 Fear |
| Activar Relentless (adversario destaca X veces por turno de GM) | 1 Fear por destaque extra |

---

## Evasión

- Número base fijado por la clase. Los ataques de adversarios deben igualar o superar la EVA del PJ para impactar.
- Puede modificarse: cartas de dominio, equipo, condiciones, features.
- Las tiradas del GM (d20 + modificador de ataque) se comparan contra la EVA del PJ.

---

## HP y Estrés

### HP (Hit Points)

- Se marcan cuando recibes daño suficiente para superar los umbrales.
- Cuántos HP se marcan: Minor = 1, Major = 2, Severe = 3.
- **Último HP marcado** → elige un Movimiento de Muerte.

### Estrés

- Se marca para activar features ("Marca un Estrés para…").
- El GM puede pedirte marcar Estrés como consecuencia narrativa.
- **Último Estrés marcado** → te vuelves *Vulnerable* hasta limpiar al menos 1.
- Si debes marcar Estrés con los slots llenos → marca 1 HP en su lugar.
- Si debes marcar 2+ Estrés y solo te queda 1 slot → marca el Estrés restante + los HP equivalentes.

### Umbrales de Daño de PC

```
Umbral Mayor  = base de armadura + nivel
Umbral Severe = base de armadura + nivel
Sin armadura: Mayor = nivel, Severe = 2×nivel
```

---

## Armadura

| Concepto | Descripción |
|----------|-------------|
| **Armor Score** | Número de slots disponibles para marcar (máx. 12 total con bonos) |
| **Marcar un slot** | Reduce la severidad del daño en un umbral (Severe→Major→Minor→Nada) |
| **Límite** | 1 slot por golpe recibido |
| **Reparar** | Durante downtime: 1d4+Tier slots por acción de reparación (corto); todos los slots en largo |

**Efecto de armaduras especiales**: algunas protegen solo contra daño físico o solo mágico; revisa el feature.

---

## Tipos de Daño

| Tipo | Descripción |
|------|-------------|
| **Físico (phy)** | Golpes mundanos (espadas, hachas, flechas) |
| **Mágico (mag)** | Hechizos y efectos mágicos |
| **Directo** | Físico o mágico que NO puede reducirse con slots de armadura |

**Resistencia**: halva el daño antes de comparar con umbrales. Múltiples fuentes de resistencia del mismo tipo no se acumulan.

**Inmunidad**: no recibe daño de ese tipo.

---

## Tiradas de Reacción

- Se hacen en respuesta a un ataque o peligro.
- Funciona igual que tirada de acción pero **NO genera Hope, Fear ni movimientos de GM extra**.
- Ningún aliado puede ayudarte en una reacción (cada segundo cuenta).
- Crítico en reacción: ignoras todos los efectos que de otro modo aún te afectarían en un éxito (no limpias Estrés ni ganas Hope).

---

## Rangos

| Rango | Distancia aprox. | En mapa (1 inch = 5 ft) |
|-------|-----------------|------------------------|
| **Melee** | Contacto | Adyacente |
| **Very Close** | 1,5–3 m | ~2–3 pulgadas |
| **Close** | 3–9 m | ~5–6 pulgadas |
| **Far** | 9–30 m | ~11–12 pulgadas |
| **Very Far** | 30–90 m | Más allá de Far dentro de la escena |

**Movimiento en peligro**:
- Melee → sin tirada.
- Very Close → sin tirada si se mueve a Melee.
- Close → sin tirada si se mueve a Melee.
- Far → Agility Roll para llegar a Melee.
- Very Far → Agility Roll para llegar a Melee.

---

## Condiciones

| Condición | Efecto | Cómo se elimina |
|-----------|--------|----------------|
| **Oculto** (*Hidden*) | Desventaja en tiradas contra ti | Atacas, te ven, o el adversario se mueve donde te vería |
| **Cloaked** (Pícaro) | Como Hidden + invisible si estás inmóvil | Atacas o acabas dentro del campo visual |
| **Restringido** (*Restrained*) | No puedes moverte | Tirada de acción (DIF según GM) o feature específica |
| **Vulnerable** | Ventaja en tiradas contra ti | Tirada de acción para librarte (o feature) |
| **Envenenado** (*Poisoned*) | 1d10 daño físico directo al actuar | Tirada de acción o item |
| **En Llamas** (*On Fire*) | 2d6 daño mágico extra al final de tu acción | Tirada de acción (apagarlo) |

**Condiciones temporales**: la frase "temporalmente X" indica que se puede eliminar con una tirada de acción (DIF fijada por el GM).

---

## Movimiento y Posicionamiento

- **Cobertura parcial**: desventaja en ataques contra ti (parapeto, árbol, barricada).
- **Cobertura total**: detrás de un muro sólido → normalmente no puedes ser objetivo.
- **Línea de visión**: necesaria para habilidades que digan "un objetivo que puedas ver".
- **Oscuridad**: el GM puede aumentar la DIF o imponer desventaja.
- **Grupos**: usa una tirada de ataque contra todos los objetivos; daño se aplica igual a cada uno.

---

## Downtime y Descansos

Ver tabla completa en [[daggerheart-core-parte1#Descansos]].

### Reglas clave:
- Máximo **3 descansos cortos** antes de que el próximo deba ser largo.
- Si el descanso largo es interrumpido → los PJ reciben los beneficios de un descanso corto.
- Features "por descanso" se recargan en cualquier tipo de descanso.
- Features "por descanso largo" solo en largo.
- Features "por sesión" se recargan al inicio de la siguiente sesión (el GM puede recargarlas en un descanso en sesiones muy largas).

---

## Muerte y Cicatrices

### Movimiento de Muerte (elige uno al marcar el último HP):

| Opción | Efecto |
|--------|--------|
| **Llamarada de Gloria** | Una acción final que crítica automáticamente. Luego, muerte. |
| **Evitar la Muerte** | Cae inconsciente. La situación empeora. Tira dado de Esperanza → si resultado ≤ nivel, gana una cicatriz (pierde 1 slot de Esperanza permanente). Revive cuando aliado cura al menos 1 HP, o en descanso largo. |
| **Todo o Nada** | Tira los Duality Dice. Dado de Esperanza mayor → sobrevives, recuperas HP/Estrés por el valor del dado de Esperanza (distribuye como quieras). Dado de Miedo mayor → muerte. Crítico → sobrevives, limpias todos los HP y Estrés. |

### Cicatrices:
- Cada cicatriz elimina 1 slot de Hope permanentemente.
- Si se eliminan todos los slots de Hope → fin del viaje del personaje (escena de despedida + nuevo PJ).
- Se pueden curar narrativamente (proyecto de downtime, recompensa de misión).

### Resurrección:
- Posible pero costosa. El GM describe los pasos necesarios.
- El hechizo *Resurrection* de Splendor dominio existe en nivel 10.

---

## Oro

- Tres denominaciones: **puñados (handfuls) → bolsas (bags) → cofres (chests)** (10:1).
- Sin precios fijos en el manual; el GM calibra según el ritmo de la campaña.
- Opcional: monedas como denominación mínima (10 monedas = 1 puñado).

---

## Mecánicas Adicionales

| Regla | Cómo funciona |
|-------|--------------|
| **Redondeo** | Siempre hacia arriba (a menos que se indique lo contrario) |
| **Relanzar dados** | Siempre tomas el nuevo resultado (no eliges entre los dos) |
| **Daño entrante** (*incoming damage*) | Es el total que estás recibiendo; se puede modificar antes de aplicarlo |
| **Efectos simultáneos** | El controlador elige el orden de aplicación |
| **Efectos de hechizos activos** | Duran hasta que se eliminen o la ficción lo cambie, incluso si cambias la carta |
| **Gastar un recurso** | Se pierde al gastarlo (limpiar el token/slot) |

*Fuente: [[daggerheart-core-parte1]] · Capítulo 2: Core Mechanics*
