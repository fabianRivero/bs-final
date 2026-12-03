# PLAN.md — Documento de planificación del TFM

**Proyecto:** Juego RPG top-down de exploración, investigación y persuasión por ticks, con núcleo de mundo en Python y presentación en Godot 4.6.
**Máster:** Desarrollo con IA (BIG School) — Módulo 12: Proyecto Final.
**Fecha límite de entrega:** 20/07/2026 (entregable el enunciado; se entrega antes de esa fecha).
**Estado del documento:** planificación vigente. Las decisiones marcadas como *ya decididas* no se reabren; las decisiones pendientes están explícitamente listadas en la sección 14.
**Fuente de verdad de la premisa:** `PREMISE-SHEET.md` (secciones 1 a 6). Este PLAN.md implementa esa premisa; donde el documento y la hoja de premisa discrepen, la hoja de premisa manda.

---

## 1. Resumen del proyecto

**Aldermere** es un RPG top-down por tiles, sin combate, en el que el jugador es un **virólogo** atraído a un pequeño pueblo minero de África austral (Angola o Botswana, 1900-1920, colonial) por una carta de un colega que habla de un parásito en el río. En el pueblo, una **miasma** venenosa que rezuma de una mina de diamantes abandonada causa una epidemia. La mina se ha cerrado "por pérdidas", el pueblo ha quedado aislado, y las provisiones escasean.

En **cinco días** el jugador debe averiguar qué es la enfermedad, cómo se propaga, cómo se cura — y **convencer a los otros tres especialistas** de lo que hay que hacer. El bucle de juego tiene **dos verbos**, no uno:

1. **Investigar.** Visitar a un vecino, recoger su síntoma y su testimonio, contrastarlos con fuentes, formular una hipótesis y verificarla antes de actuar.
2. **Persuadir.** Conseguir que un especialista médico acepte una decisión irreversible Presentándole **una evidencia concreta** (un objeto obtenible) y decidiendo **una decisión moral binaria** frente a él (mentir / prometer / amenazar / decir la verdad).

La verdad completa es inalcanzable por diseño. El jugador nunca averigua qué hay realmente bajo la mina. Lo que sí hace es **actuar bajo incertidumbre y asumir la responsabilidad de esa acción**: el final mide lo que el jugador **hace con lo que cree saber**, no lo que sabe.

El caso de uso honesto y defendible de la IA en este proyecto es el **diagnóstico de hipótesis**: el juego recoge los síntomas reportados por los vecinos y un LLM propone hipótesis con su razonamiento; el jugador las contrasta después con las fuentes del juego. Por eso se recomienda mover parte de la IA a runtime **para este feature concreto**, en modo IA en vivo con toggle y un **modo offline por defecto** (contenido pregenerado y versionado) para que la demo sea jugable sin API key.

El motor de simulación (tiempo, horarios, eventos, misiones, hipótesis y desenlaces) vive en Python puro, testeado al 100 % con pytest; Godot 4.6 se limita a presentar ese estado y a capturar la entrada del jugador. Todo el estado del mundo es una función pura del tick y de las decisiones tomadas. La partida **termina en el desenlace alcanzado**: no hay reinicio de ciclo ni bucle de repetición.

**Pitch para el vídeo y las slides (30 segundos):** "Un RPG sin combate donde el protagonista es el reloj. Una miasma venenosa llega desde una mina cerrada y el jugador investiga su mecanismo, intenta detenerla y persuade a tres especialistas médicos para que actúen. El mundo se simula en Python puro y se renderiza en Godot, con la IA proponiendo hipótesis que el jugador contrasta."

---

## 2. Objetivos y no-objetivos

### 2.1 Objetivos

| # | Objetivo | Métrica de éxito |
|---|----------|------------------|
| O1 | Entregar un juego jugable completo de principio a fin | Un jugador puede empezar, investigar, convencer, llegar a un desenlace final y verlo en < 40 min de juego |
| O2 | Núcleo de simulación en Python puro, sin dependencia de Godot | `core/` no importa nada de Godot; 100 % de cobertura en `core/` |
| O3 | Estado del mundo derivado y determinista | Mismo `tick` + mismas decisiones ⇒ mismo estado y mismo desenlace, siempre |
| O4 | IA aplicada en build-time con resultado versionado | Todo contenido generado por LLM está en `content/generated/` con versión, prompt y checksum |
| O5 | IA en runtime acotada al diagnóstico de hipótesis | El diagnóstico es visible en la demo, con toggle, modo offline por defecto y salida validada |
| O6 | Seis entregables formales del TFM entregados | Checklist de la sección 12 en estado `Completo` |
| O7 | Documentación que permita a un tercero ejecutar el proyecto | README con los 6 sub-puntos del enunciado; clon + `uv sync` + `pytest` + abrir Godot = juego funcionando |
| O8 | Despliegue accesible por URL pública | Build web HTML5 publicado y accesible sin instalación |
| O9 | Iluminación día/noche coherente y verificable | El overlay en Godot coincide exactamente con la tabla de iluminación derivada en Python |

### 2.2 No-objetivos (anti-scope creep)

Estos elementos quedan **explícitamente fuera** del alcance. No se implementarán aunque "quedara bien" o "sería rápido":

- **Combate.** Ni sistema, ni estadísticas, ni encounters, ni armas. La resolución de conflictos es social, clínica y narrativa.
- **Multiplayer u online.** Un solo jugador, sin servidor, sin persistencia en la nube.
- **3D.** El render es 2D por tiles, sin heightmaps, sin cámara 3D.
- **Assets propios desde cero (por defecto).** Se usan assets CC0 de Kenney/LPC y fuentes de Google Fonts. El pixel art propio es una de las decisiones pendientes (P2), no un compromiso por defecto.
- **Inventario complejo.** Por defecto, sólo un conjunto de banderas narrativas (`decisions`), Symptoms/Tesis/Sources registrados y 3-5 objetos-llave de misión con estado booleano. Sin peso, sin equipo, sin economía de tienda. Si P7 decide incluir inventario, se limita a estos mismos objetos.
- **Sistema de combate, de magia, de niveles o de experiencia.** El jugador no sube de nivel; la única "mejora" es el conocimiento.
- **Gestión de infección o de panic social** en el gameplay. Queda explícitamente fuera salvo que P3b decida lo contrario; la Ferris wheel del horror no es el caso de uso de este TFM.
- **Revelar el origen.** El jugador nunca descubre la crisálida ni la entidad que duerme dentro. Es una regla de coherencia de la escritura (sección 3.12), no una limitación técnica.
- **Ciclo de partida repetible.** 5 días = 480 ticks = una partida de 25-40 minutos reales. La partida termina en el desenlace alcanzado; no se reinicia el ciclo.
- **Traducción a otros idiomas.** Todo el contenido del juego está en inglés salvo que P6 decida lo contrario. Este PLAN.md es el único documento en español por defecto.
- **Motor de scripting propio.** No se implementa un intérprete de guiones; las condiciones son datos declarativos en JSON.
- **Editor de contenido en tiempo de ejecución.** El contenido se edita como JSON en el repo y se regenera con una CLI.
- **Iluminación física completa de Godot (`CanvasModulate` + `Light2D`).** Se recomienda la estrategia de paletas + overlay de tinte (sección 9.4), que entrega el efecto con una fracción del coste. `Light2D` y las sombras por sprite quedan como alternativa futura.

**Regla de control de scope:** si una funcionalidad no está en la sección 3 (Diseño), en la sección 9 (Arquitectura) ni en la sección 8 (Fases), no se implementa. Cada añadir feature obliga a quitar otro de la misma fase.

---

## 3. Concepto de juego y diseño

### 3.1 La premisa

> **Una miasma venenosa que rezuma de una mina de diamantes cerrada está matando a un pequeño pueblo minero africano. El protagonista, un virólogo atraído con un engaño, debe averiguar qué es la enfermedad y cómo se propaga, obtener la cura que exige enfermar al paciente, y convencer a los otros especialistas de qué hacer — sin llegar nunca a saber qué hay realmente bajo la mina.**

Directrices de diseño de la premisa, estas sí decididas:

1. **Es un thriller científico oscuro, no un misterio de mecanismo genérico.** El tono es colonial, industrial y sin combate: la ambientación es la de una colonia minera a principios del siglo XX, con la enfermedad, la compañía y el aislamiento como únicas fuentes de tensión. La luz es la de una lámpara de aceite en una tienda de campaña.

2. **El antagonista no es un villano, es un cálculo.** La compañía minera cierra la mina "por pérdidas" y, en secreto, desvía la miasma hacia el pueblo para que especialistas consigan cura y reanudar la perforación. Es una decisión racional desde su punto de vista y catastrófica desde el del pueblo.
3. **El bucle de juego tiene dos verbos: investigar y convencer.** La consulta a NPCs es el verbo de juego, no un adorno: hablar es la acción que produce evidencia; y el segundo verbo es el que convierte la evidencia en acción colectiva.
4. **El motor es agnóstico al origen concreto.** Lo que se implementa es una tabla de síntomas → hipótesis → correspondencias, nunca "la crisálida X" o "el microbio Y" hardcodeados.
5. **El origen es inalcanzable por diseño.** El jugador nunca lo aprende. La verdad completa está repartida entre varios especialistas, ninguno completo. Lo que el juego evalúa no es el conocimiento sino la decisión bajo incertidumbre.
6. **El desenlace es siempre uno de los casos evaluados**, incluido el fracaso. No hay "final por timeout" que sustituya a los demás.

### 3.2 La historia, en detalle

La premisa fija se subdivide así. Cada elemento tiene su mapeo en el motor, y el mapeo es lo que hace la historia jugable.

| Elemento de la historia | Qué es en el motor | Dónde vive |
|---|---|---|
| El pueblo y sus dos ingenierías | Las 4 zonas (plaza, mercado, puesto de mina, enfermería | `content/base/zones.json` |
| Los 20 años de perforación y la miasma filtrada | Los eventos que disparan los síntomas y la misión principal | `content/base/events.json` |
| La crisálida de diamante y la entidad | **Nunca.** Sólo existe como la verdad que el jugador no alcanza | fuera del motor, por diseño |
| La compañía que desvía la miasma | La presión y los rumores que apuntan al origen sin nombrarlo | `content/base/rumors.json` |
| Los 4 especialistas médicos | Los 4 árboles de diálogo principales, cada uno con su secreto y su precio | `content/base/dialogues.json` |
| La carta del colega sobre un parásito | La historia previa del protagonista; el punto de partida del `MS_MIASMA_MAIN` | `content/base/missions.json` |
| La vacuna que exige enfermar | El `cure.total` de la placa, con su coste de recursos | `content/base/premise.json` |

**El pueblo.** Aldermere (nombre provisional, P1) es un pueblo minero de unos 40 habitantes, en tierra seca. La minería de diamantes es lo único que da dinero: una compañía declara la operación cerrada "por pérdidas" y el pueblo se queda sin trabajo, sin agua potable y con las provisiones contadas. Cuatro zonas conectadas:

| Zona | Nombre | Función narrativa | Características de tile |
|------|--------|------------------|----------------------|
| Z1 | Plaza | Hogar social del pueblo. Centro de eventos y punto de partida. | Losa de piedra, fuente central, 3 bancos, farola |
| Z2 | Mercado | Economía e información. Donde se cuentan los rumores. | Suelo de tierra, 6 puestos, toldos |
| Z3 | Puesto de mina | Trabajo y muerte. La bocamina, los cestos de mineral, las vagonetas. | Terraplén, andamios de madera, 1 vagoneta |
| Z4 | Enfermería / Casa del médico | Confidencial, anuncios y centro de misiones. | Suelo de madera, banco, camillas, 1 mesa |

**Regla de ampliación:** el esquema de zonas es genérico (`Zone` con `tiles`, `colliders`, `spawn_points`, `npc_slots`). Añadir una quinta zona (la capilla, el camposanto, el asentamiento de la compañía) es escribir un fichero JSON más: no requiere código nuevo. Esta decisión existe para que el alcance sea ampliable sin re-arquitectura.

**Límites del mapa:** la salida de cada zona es un borde (con un trigger de "zona adyacente"), no una pantalla de carga. El movimiento es continuo por tile entre zonas contiguas.

### 3.3 El bucle de juego: investigar + convencer

El bucle completo tiene **dos ramas que se alimentan**. La primera produce evidencia; la segunda produce acción.

```
INVESTIGAR                                PERSUADIR
──────────                                ─────────
VISITAR NPC  →  RECOGER SÍNTOMA          OBTENER EVIDENCIA CONCRETA (objeto)
       ↓                                          ↓
REGISTRAR en la libreta                    ELEGIR LA DECISIÓN MORAL BINARIA
(Symptoms, Sources, Timeline)             (mentir / prometer / amenazar / verdad)
       ↓                                          ↓
CONTRASTAR con fuentes                     EL ESPECIALISTA ACEPTA O RECHAZA
(botánica, herbalario, cuaderno, registros)        ↓
       ↓                                  COSTE REAL EN RECURSOS + TIEMPO
FORMULAR HIPÓTESIS                                    ↓
       ↓                                          ACCIÓN IRREVERSIBLE
VERIFICAR (visitar / examinar / probar)              ↓
       ↓                                          DESENLACE (derivado de acciones)
ACTUAR (preparar remedio, confinar, tratar)
       ↓
DESENLACE (derivado de acciones, nunca de un menú)
```

**Cadencia de una acción de investigación (ejemplo):**

| Paso | Acción del jugador | Coste en ticks | Evidencia producida |
|------|---------------------|-----------------|---------------------|
| 1 | Hablar con la panadera y pedir síntomas | 1 | `knows:symptom:<id>`, testimonio con orden temporal |
| 2 | Consultar el libro de botánica | 1 | Fuente que menciona una familia de plantas con esos síntomas |
| 3 | Consultar el herbalario | 1 | Segunda fuente: remedy candidate + advertencia |
| 4 | Contrastar el cuaderno del médico anterior | 1 | Línea temporal: "el año pasado sólo un caso" |
| 5 | Formular hipótesis en la libreta | 1 | `suspects:<subject>` con campos de soporte |
| 6 | Verificar en campo (bocamina, río, almacén, puesto) | 1-3 | `knows:<subject>` o `refuted:<subject>`; flags de evidencia |
| 7 | Actuar (preparar remedio / confinar / tratar) | 2-4 | Decisión irreversible terminal |

**Verbo de juego (primero): preguntar.** Cada NPC es una fuente de síntomas y de contexto, no un dispensario de misiones. Una conversación sin evidencia nueva sigue siendo útil (contexto), pero no debe ser el único modo de avanzar.

**Verbo de juego (segundo): convencer.** Cada uno de los tres especialistas adicionales (además del protagonista) tiene una **puerta** que se abre sólo con dos cosas juntas:

- **Evidencia concreta:** un objeto o una muestra que el jugador puede obtener y presentar. No vale un argumento; vale una muestra.
- **Una decisión moral binaria:** frente a cada especialista, el jugador elige entre mentir, prometer, amenazar o decir la verdad. La elección es irreversible y se registra como `decision` con su tick.

**No hay sistema numérico de confianza.** No existe una barra de confianza, ni un contador de persuasión, ni una métrica de afecta. Un especialista tiene exactamente dos estados observables desde fuera: **acepta** o **no acepta**. Las consecuencias de una persuasión fallida se derivan de las flags, no de un número.

**El cuerpo del jugador.** El jugador puede **infectarse a propósito** para obtener la muestra que hace posible la vacuna. Es una acción con coste real: consume recursos (materiales, tiempo, y su estado físico) y deja al jugador en la progresión de la enfermedad durante el resto de la partida. Es el preludio del dilema final.

**Fuentes del mundo (5 categorías, genéricas y agnósticas al origen):**

| ID | Fuente | Qué aporta | Dónde vive |
|----|--------|-----------|------------|
| `SRC_BOTANY` | Libro de botánica | Taxonomía, familias de organismos, efectos archivados | `content/base/sources.json` |
| `SRC_HERBAL` | Herbalario | Remedios candidatos y su eficacia esperada | `content/base/sources.json` |
| `SRC_NOTES` | Cuaderno de notas del médico anterior | Línea temporal histórica, inicio del brote, casos archivados | `content/base/sources.json` |
| `SRC_REGISTRY` | Registros del pueblo | Muertes, nacimientos, supervivientes, rutas de approvisionamiento | `content/base/sources.json` |
| `SRC_FIELD` | Observación de campo | Lo que el jugador ve con sus propios ojos en la bocamina, el río o el puesto | `content/base/sources.json` |

**Registro del jugador (libreta):** cuatro bloques persistentes en la UI: `Symptoms` (síntomas con procedencia y tick), `Sources` (fuentes consultadas), `Hypotheses` (candidatas con estado `pending / supported / refuted`), `Timeline` (fechas relativas al inicio del brote). Se añade un quinto bloque, `Knowledge` (el panel de conocimiento de la sección 3.5).

### 3.4 La placa de premisa (`premise`)

El motor no conoce el origen de la enfermedad: lo conoce la **placa de premisa**, un bloque de datos declarativo que rellena los campos pendientes. Es la fuente de verdad sobre "qué es la enfermedad" y se exporta dentro de `game_content.json`.

**Regla de agnosticismo del motor, con una excepción de diseño:** el motor no conoce ni siquiera la *categoría* concreta del origen, y el `Cause.category` permanece un enum genérico (`fungus`, `bacterium`, `mineral`, `toxin`, `contagious`, `other`) porque el motor compara causas estructuralmente y la categoría sólo selecciona qué filas de la tabla de hipótesis son plausibles. La crisálida y la entidad **no tienen categoría en el motor**: no aparecen, no se nombran, y el jugador no las alcanza. Lo que la placa declara es la capa *visible* del fenómeno (una miasma con una exposición ambiental), que es exactamente lo que el jugador puede observar.

**Todos los valores marcados `TBD` están pendientes de decisión del usuario (P3b). El plan NO los inventa.**

```json
{
  "id": "PREMISE_MIASMA",
  "version": 1,
  "status": "TBD — pendiente de decisión del usuario",
  "game_title": "TBD — pendiente de decisión del usuario (provisional: Aldermere)",
  "town_name": "TBD — pendiente de decisión del usuario (provisional: Aldermere)",
  "disease_name": "TBD — pendiente de decisión del usuario",
  "origin": {
    "category": "TBD — pendiente de decisión del usuario",
    "allowed_categories": ["fungus", "bacterium", "mineral", "toxin", "contagious", "other"],
    "vector": "TBD — pendiente de decisión del usuario",
    "source_location": "TBD — pendiente de decisión del usuario",
    "responsible_actor": "TBD — pendiente de decisión del usuario",
    "duration_of_practice": "TBD — pendiente de decisión del usuario",
    "rationale": "TBD — pendiente de decisión del usuario"
  },
  "signature_symptom": {
    "id": "TBD — pendiente de decisión del usuario",
    "description": "TBD — pendiente de decisión del usuario",
    "onset_delay": "TBD — pendiente de decisión del usuario"
  },
  "progression": {
    "stages": ["TBD — pendiente de decisión del usuario"],
    "fatal_stage": "TBD — pendiente de decisión del usuario",
    "mortality_rate": "TBD — pendiente de decisión del usuario"
  },
  "transmission": {
    "modes": ["TBD — pendiente de decisión del usuario"],
    "contagious": "TBD — pendiente de decisión del usuario",
    "infection_management_in_gameplay": false
  },
  "cure": {
    "partial": {
      "available": true,
      "source": "TBD — pendiente de decisión del usuario",
      "recipe_source_id": "TBD — pendiente de decisión del usuario",
      "effect": "TBD — pendiente de decisión del usuario",
      "cost_in_ticks": "TBD — pendiente de decisión del usuario"
    },
    "total": {
      "available": "TBD — pendiente de decisión del usuario",
      "source": "TBD — pendiente de decisión del usuario",
      "recipe_source_id": "TBD — pendiente de decisión del usuario",
      "effect": "TBD — pendiente de decisión del usuario",
      "cost_in_ticks": "TBD — pendiente de decisión del usuario",
      "requires_player_infection": true
    }
  },
  "verification": {
    "method": "TBD — pendiente de decisión del usuario",
    "requires_hypothesis": true,
    "hypothesis_matches_symptom_signature": true
  },
  "drama": {
    "core_conflict": "Una decisión previa razonable, repetida durante años, que ahora ha salido mal",
    "villain": null,
    "moral_question": "Proteger a las personas que tienes delante ahora, o el mundo que no ves después"
  }
}
```

**Invariante de agnosticismo (criterio de aceptación bloqueante):** el motor de investigación contiene exactamente una tabla `symptom -> candidate causes` y una tabla `candidate cause -> sources that confirm/refute`. Ninguna función de `core/` contiene el nombre del origen, de la enfermedad ni del síntoma firma. Un test de vocabulario comprueba que `core/` no menciona ninguna cadena concreta de `premise.origin.category` ni `premise.disease_name`.

**Nota sobre el origen real.** La crisálida de diamante con la entidad dormida es la verdad de la historia y **no se escribe en ningún JSON del juego**. No hay una categoría de origen que la represente, no hay un evento que la revele y no hay un diálogo que la mencione. El motor no puede nombrarla porque no la conoce, y el jugador no puede alcanzarla porque nadie se la cuenta. Esta es una decisión de diseño, no una limitación pendiente de resolver: la honestidad epistémica del juego depende de ella.

### 3.5 El modelo epistemológico

Esta es la columna vertebral del juego. La regla que lo gobierna es una sola:

> **Una sospecha es un hecho con el prefijo equivocado.**

No hace falta ningún mecanismo nuevo en el motor. Los flags ya existen y ya se derivan de las decisiones (`core/state.py`); una sospecha es simplemente un flag con otro prefijo.

**Las tres capas del conocimiento:**

| Capa | Contenido | Cómo se resuelve |
|---|---|---|
| **Sabido** (`knows:`) | La enfermedad viene de algo bajo el suelo | Progresivamente, con evidencia |
| **Sabido** (`knows:`) | Dónde ocurre la filtración | Progresivamente, con evidencia |
| **Sabido** (`knows:`) | Qué síntomas corresponden a qué exposición | Progresivamente, interrogando a los enfermos |
| **En duda** (`suspects:`) | Si la mina tiene algo que ver con la enfermedad | Confirmable o refutable con evidencia |
| **En duda** (`suspects:`) | Si la perforación la libera | Confirmable o refutable con evidencia |
| **En duda** (`suspects:`) | Si la filtración es deliberada | Confirmable o refutable con evidencia |
| **Nunca sabido** | Que debajo hay una crisálida | Inalcanzable |
| **Nunca sabido** | Que dentro hay una entidad | Inalcanzable |
| **Nunca sabido** | Por qué se filtra la miasma, si es deliberada | Inalcanzable |
| **Nunca sabido** | Quién lo decidió, o si alguien lo decidió | Inalcanzable |
| **Nunca sabido** | El origen último | Inalcanzable |

**Los tres prefijos de flag:**

```
knows:<subject>        un hecho confirmado
suspects:<subject>      una sospecha sin confirmar
refuted:<subject>       una sospecha refutada
```

**Reglas del modelo:**

1. **Una sospecha nunca se retira; se supersede.** Confirmarla levanta `knows:<subject>`. Refutarla levanta `refuted:<subject>`. El flag `suspects:<subject>` sigue ahí: es la traza de que el jugador alguna vez pensó eso.
2. **Confirmar y refutar son excluyentes y permanentes.** Un `subject` no puede tener `knows:` y `refuted:` a la vez. El motor lo valida al derivar el estado.
3. **No hay nivel de confianza.** No hay `confidence`, ni percentages, ni "casi seguro". La diferencia entre saber y sospechar es la diferencia entre una cadena y otra.
4. **El motor no necesita cambios.** Los flags ya son un `frozenset[str]` derivado de las decisiones. `knows:`, `suspects:` y `refuted:` son prefijos de flags explícitos que el contenido levanta a través del `sets_flags` de una decisión. La diferencia entre confirmar y sospechar es la diferencia entre una cadena y otra, y nada más.

**El panel de conocimiento del jugador.** El jugador ve su estado epistemológico en dos secciones explícitas, en la libreta:

```
┌─ PANEL DE CONOCIMIENTO ──────────────────────────────┐
│ CONFIRMADO                                           │
│   · La enfermedad viene de algo bajo el suelo         │
│   · La filtración ocurre en el puesto de mina        │
│   · Fiebre y manchas aparecen a los 2 días del contacto│
│                                                         │
│ SIN CONFIRMAR                                         │
│   ? La perforación libera la miasma                   │
│   ? La filtración es deliberada                       │
│   ✗ El agua del río es la causa  (refutada)            │
└─────────────────────────────────────────────────────────┘
```

| Sección | Qué muestra | Flags |
|---|---|---|
| **Confirmado** | Hechos que el jugador ha verificado, con la fuente que los respalda | `knows:<subject>` |
| **Sin confirmar** | Sospechas vivas y sospechas refutadas, claramente distinguidas | `suspects:<subject>`, `refuted:<subject>` |

La distinción es **diegética y visible**, no una convención interna: el jugador sabe en todo momento qué ha probado y qué sólo cree. Esa visibilidad es lo que hace posible la decisión bajo incertidumbre.

### 3.6 La pregunta moral y los finales

#### 3.6.1 La pregunta

> **¿Proteger a las personas que tienes delante ahora, o el mundo que no ves después?**

Esta es **la** pregunta del juego. Todo lo demás — los síntomas, la cronología, los horarios de NPC — es scaffolding para llegar a ella.

- **"Resolver" significa que nadie muere por tu decisión.** Ningún final es el bueno. Todos tienen un cuerpo.
- **El antagonista calcula.** La compañía tiene dos opciones: el pueblo o el futuro. Quien decide eso no es el jugador: es la compañía. Y su cáalculo es *correcto* desde su propia escala temporal, que es la razón por la que el juego funciona.
- **El jugador no tiene información suficiente para tener la certeza.** Eso no es un fallo del diseño: es el diseño. La incertidumbre es el material del dilema.
- **La dirección de la respuesta depende de la escena, no de un correct.** Si el jugador sella la perforación, frena la miasma para el pueblo pero deja la crisálida acumulando en un recipiente que nadie entiende. Si la desvía, repite el crime de la compañía, sólo que en la dirección correcta. Si no hace nada, decide lo mismo.

#### 3.6.2 La regla de evaluación

> **El final mide lo que el jugador HACE con lo que CREE saber, no lo que sabe.**

Un jugador que sella el pozo **por sospecha**, sin prueba, puede alcanzar el mejor final. Un jugador que no lo sella porque no está seguro llega al peor. **No saber nunca se penaliza. No actuar, sí.**

Esto es la tesis moral del juego: **responsabilidad bajo incertidumbre**. Se implementa así:

- Las condiciones de los finales se expresan con **flags de acción** (`well:sealed`, `vaccine:administered`, `miasma:diverted`), no con flags de conocimiento (`knows:<subject>`).
- Un flag de acción puede levantarse sobre una `suspects:` y no sobre una `knows:`. El motor no comprueba el conocimiento, porque comprobarlo sería prohibition de la responsabilidad.
- Los finales que dependen de la **ausencia** de una acción usan `requires_absent_flags`.

#### 3.6.3 Los cuatro finales — ABIERTOS

Los cuatro finales se evalúan **por prioridad ascendente**: el primero cuyas condiciones se cumplen gana. Se derivan **de las acciones que el jugador tomó**, nunca de un menú de elección de final.

**La forma que deben cubrir (obligatoria, del autor):**

| # | Final | Qué debe cubrir |
|---|-------|------------------|
| 1 | `END_VACCINE` | La crisálida queda aislada **y** la vacuna existe y se administra: el pueblo sobrevive, y nadie sabe qué hace el recipiente sellado con el tiempo |
| 2 | `END_CONTAINMENT` | La crisálida queda aislada pero **no** hay vacuna: se gana el mundo y se pierden las personas que tienes delante |
| 3 | `END_EXTRACTION` | La miasma se desvía y la mina sigue viva: el pueblo está a salvo por ahora y la compañía sigue perforando. El mismo crime, con la dirección cambiada |
| 4 | `END_SILENCE` | Nada de lo anterior: no decidiste. La plaga se lleva el pueblo y la perforación continúa. **No decidir también es decidir** |

**Tabla de forma borrador (BORRADOR — Pendiente de la versión del autor):**

| Prioridad | Id | Condiciones | Significado |
|---|---|---|---|
| 1 | `END_VACCINE` | `well:sealed` y `vaccine:administered` | El pueblo sobrevive. La crisálida queda aislada y nadie sabe qué hace el recipiente sellado con el tiempo |
| 2 | `END_CONTAINMENT` | `well:sealed`, sin `vaccine:administered` | El mundo por encima de las personas que tienes delante. Frío, y honesto |
| 3 | `END_EXTRACTION` | `miasma:diverted` y `mine:alive` | El pueblo está a salvo por ahora y la compañía sigue perforando. El mismo crime que la compañía, con la dirección cambiada |
| 4 | `END_SILENCE` | ninguna de las anteriores | No decidiste. La plaga se lleva el pueblo y la perforación continúa |

> **Estado: ABIERTO.** Los cuatro finales están **explícitamente pendientes de decisión del autor**. La tabla anterior documenta la *forma* que deben cubrir y el borrador actual de sus condiciones; **no es la respuesta**. La versión definitiva la escribe el autor y se sustituye aquí.
>
> ```
> End 1 — name:    conditions:    meaning:
> End 2 — name:    conditions:    meaning:
> End 3 — name:    conditions:    meaning:
> End 4 — name:    conditions:    meaning:
> ```

**Lo que no puede cambiar** (son las invariantes de la evaluación, no el contenido de los finales):

1. La evaluación es **por prioridad ascendente**, y gana el primer final cuyas condiciones se cumplen.
2. Los finales se derivan de **acciones**, nunca de un menú final.
3. Las condiciones se expresan con flags de acción y con flags ausentes (`requires_absent_flags`).
4. Ningún final resuelve la pregunta de qué hay bajo la mina. **Un final que explica la crisálida es trampas.**

### 3.7 La placa de premisa y los 4 especialistas

Cada uno de los cuatro especialistas necesita: su campo, la cosa que sabe, la evidencia que exige, la decisión moral que impone y el precio que pide. La estructura está fijada; el contenido de cada uno es pendiente del autor (P3b).

```
ESPECIALISTA N — <name>
  Campo:                          <su campo>
  Qué sabe (verdad parcial):       <UNA cosa. Su fracción del puzzle.>
  Qué evidencia exige:             <un objeto concreto que el jugador puede obtener>
  Su decisión moral (el nudo):    <la elección binaria: mentir, prometer, amenazar, decir la verdad>
  Su precio:                       <qué se niega a hacer hasta que el jugador dé algo>
```

**Restricción dura (regla de coherencia 1): los cuatro son médicos.** Ninguno tiene una especialidad que lo llevaría a la mina. Un geólogo preguntaría qué se está perforando; un ingeniero de minas preguntaría cómo están trazados los pocillos. La compañía necesita gente que trate la peste como un problema médico y **nunca** como un problema minero.

| # | Campo | Verdad parcial probable | Nota |
|---|-------|------------------------|------|
| 1 | `<TBD>` | `<TBD>` | El protagonista (virólogo). Es el punto de entrada y el que carga con la culpa del engaño |
| 2 | `<TBD>` | `<TBD>` | Pendiente |
| 3 | `<TBD>` | `<TBD>` | Pendiente |
| 4 | `<TBD>` | `<TBD>` | Pendiente |

### 3.8 El reloj y el tick

- **Tick = 15 minutos de tiempo de juego.**
- **1 día = 96 ticks** (96 × 15 min = 24 h).
- **Ciclo completo = 5 días = 480 ticks** (5 × 96 = 480).
- **Toda acción consume exactamente 1 tick**: moverse una casilla, hablar con un NPC (cada línea de diálogo), consultar una fuente, examinar un objeto, entrar en una zona, revisar un panel de misión. No hay coste 0 y no hay coste > 1.
- El reloj avanza solo si la acción es *válida* (destino alcanzable, NPC presente y con diálogo disponible, recursos suficientes). Moverse contra una pared no cuesta tick: es un input no-agresivo, no una acción. Una acción que el pueblo no puede pagar **no consume tick ni recursos**: se rechaza con `InsufficientResourcesError`.
- **El tick es discreto y monotónico.** Nunca retrocede. No hay "esperar" explícito en la UI: esperar es hacer cualquier cosa.

**Coherencia aritmética verificada:** 24 h ÷ 15 min = 96 ticks/día. 5 días × 96 = 480 ticks. El tick 479 es el último slot del Día 5 (23:45) y el tick 480 es el cierre del ciclo (24:00 del Día 5). `advance(480)` lanza `ClockOverflowError`; no hay wrap silencioso.

| Magnitud | Días | Ticks | Valor |
|----------|------|-------|-------|
| Un día | 1 | 96 | 96 × 15 min = 24 h |
| **Ciclo por defecto** | **5** | **480** | 5 × 96 = 480 ticks |
| Ciclo ampliado (futuro) | 15 | 1440 | 15 × 96 = 1440 ticks |

**Formato de hora:** `HH:MM` en reloj de 24 h. El tick 0 es el **Día 1, 00:00**. Conversión: `día = tick // 96 + 1`, `minutos_del_día = (tick % 96) * 15`, `hora = minutos_del_día // 60`, `minuto = minutos_del_día % 60`.

**El ciclo es CONFIGURABLE.** La longitud del ciclo es **dato, no código**: vive en `CYCLE_DAYS` (`core/time.py`) y todo bound se deriva de ella. Ampliar la partida a **15 días (1440 ticks)** es **cambiar una línea**:

```python
# core/time.py
CYCLE_DAYS = 15          # 15 días, 1440 ticks
```

Ni la aritmética del reloj, ni los horarios de NPC, ni las fases de iluminación cambian: el patrón diario se normaliza con `tick % TICKS_PER_DAY`, de modo que el tick 28 y el tick 316 resuelven al mismo estado. Todo lo demás — el sistema de recursos, la evaluación de finales, los deadlines — se deriva de esa única constante.

### 3.9 El ciclo de 5 días y la presión

- **Día 1 — Reconocimiento.** El jugador llega al pueblo cuando la enfermedad ya ha causado las primeras muertes. La miasma empieza a llegar. Objetivo implícito: entender qué ocurre, qué se pide y a quién hay que preguntar.
- **Día 2 — Presión.** La enfermedad progresa; varios vecinos graves exigen un remedio. El jugador tiene una ventana para reunir la evidencia que le falta y para empezar a convencer al primer especialista.
- **Día 3 - La carta empieza a ser cuestionada.** El rumor del río empieza a circular: alguien cree que la carta era una trampa. La primera contradicción entre especialistas aparece.
- **Día 4 — Crisis.** Los recursos escasean de verdad. El jugador tiene que elegir: investigar más o actuar con lo que tiene. Aquí es donde se infecta a propósito (si decide fabricar la muestra).
- **Día 5 — Resolución.** Una reunión pública en la plaza es la última ventana de intervención colectiva. El jugador llega al final con una decisión tomada o sin tomarla.

**Deadlines reales:**

| Deadline | Tick | Momento | Qué pasa si se pasa |
|----------|------|---------|---------------------|
| **Primario** | 288 | Día 4, 00:00 | La acción principal caduca: se pierde el camino de la cura |
| **Secundario** | 464 | Día 5, 20:00 | Reunión en la plaza: última oportunidad de cambiar el desenlace mediante intervención pública |
| **Cierre** | 480 | Día 5, 24:00 | Todo lo que no se resolvió se evalúa en el desenlace que corresponda, incluido el fracaso |

**Presupuesto de tiempo del jugador:** 480 ticks totales. Las misiones secundarias opcionales consumen entre 8 y 24 ticks cada una. El jugador tiene ~40 % de presupuesto libre: hay margen para 3-4 misiones secundarias sin perder el deadline principal. Esa holgura es deliberada: un juego sin margen solo se puede jugar de una forma.

**Presupuesto de recursos.** Las provisiones son el reloj real, más que el tick (sección 3.10). Con 5 días y presupuesto de ~35 acciones, el jugador puede permitirse entre 2 y 3 misiones secundarias sin arruinarse.

### 3.10 Los recursos

El sistema de recursos es **la segunda presión** del juego, y es lo que convierte el ciclo de 5 días en algo con dientes.

**Reglas:**

1. **Las provisiones se gastan POR ACCIÓN, nunca por tick.** El tick es la unidad del tiempo; el recurso es la unidad del esfuerzo. **Esperar es gratis**: un jugador que espera quema reloj sin tocar las existencias. Cobrar por tick castigaría al jugador por pensar, que es exactamente el incentivo equivocado.
2. **Se clavan a 0, nunca negativo.** Cuando la existencia no cubre el coste, el consumo se recorta a cero y el recurso queda agotado. Un valor negativo significaría "el pueblo debe provisiones", que es lo contrario de quedarse sin ellas.
3. **Un recurso ausente ≠ agotado.** Si un recurso no está en el contenido, el estado no lo rastrea: no puede estar en crisis y no se reporta como agotado, porque el pueblo nunca lo almacenó. Es una distinción real, no cosmética.
4. **Los recursos son entrada de la derivación, nunca salida.** `derive(tick, decisions, resources)` recibe el estado de existencias y nunca lo gasta: gastar depende de *qué hizo el jugador*, y la derivación sólo conoce eso en forma de decisiones. Por eso el save file tiene tres campos y nada puede desincronizarse.
5. **Una acción que el pueblo no puede pagar no se ejecuta.** Se rechaza con `InsufficientResourcesError` (que hereda de `InvalidActionError`): no consume tick ni recurso.

**Los tres recursos (concretos pendientes, P3b):**

| ID | Etiqueta | Inicial | Por acción | Crítico en | Qué es narrativamente |
|----|----------|---------|-----------|------------|----------------------|
| `RES_FOOD` | Food | 40 | 1 | 10 | Lo que el pueblo come. Baja sin que nadie lo note |
| `RES_MEDICINE` | Medicine | 12 | 2 | 4 | Antibióticos, antisépticos, vendas. Lo que consume el tratamiento |
| `RES_SAMPLE` | Sample material | 4 | 1 | 1 | órganos infectados y sangre contaminada. Lo que hace posible la vacuna, y lo que obliga al jugador a enfermar |

**Qué hace el pueblo cuando un recurso está crítico:** la escena cambia. Los NPC se vuelven `distressed` en sus diálogos, losastos appearances de la plaza se sustituyen, y las misiones secundarias que exigen ese recurso se cierran. **Qué pasa cuando todo se acaba:** el pueblo entra en pánico y los finales se estrechan: sin `RES_MEDICINE` no hay `vaccine:administered`, y el final disponible pasa a ser `END_CONTAINMENT` o `END_SILENCE`.

### 3.11 Horarios de NPC

Cada NPC tiene una lista de bloques (`ScheduleEntry`) con: hora de inicio, hora de fin, zona, tile de destino, y una "actividad" que el diálogo refleja. El estado de un NPC en un tick es una **función pura** del tick: `npc_state(npc, tick) -> (zone, tile, activity, dialogue_variant)`. El patrón se repite cada día porque el tick se normaliza con `tick % TICKS_PER_DAY`.

Ejemplo de NPC: **Marta, la panadera.**

| De | A | Zona | Actividad |
|----|---|-----|----------|
| 00:00 | 05:00 | Casa | Durmiendo (no interactuable) |
| 05:00 | 07:00 | Mercado | Preparando el pan |
| 07:00 | 13:00 | Mercado | Vendiendo pan |
| 13:00 | 14:30 | Plaza | Comiendo |
| 14:30 | 19:00 | Mercado | Repartiendo raciones |
| 19:00 | 24:00 | Casa | Descansando |

Consecuencias de diseño: si el jugador llega a las 11:00 a hablar con Marta, habla con ella "vendiendo pan" y recibe el testimonio sobre su hijo; si llega a las 15:00, la conversación es sobre las raciones y **otro testimonio distinto**. El jugador que quiere hablar con la panadera Madalena tiene un plazo: termina a las 09:30. Esto crea presión sin combate.

### 3.12 Eventos programados

Un evento se dispara exactamente una vez, cuando el reloj alcanza su tick de activación y su condición previa se cumple. Los eventos **mutan el mundo**: cambian flags, mueven NPC, abren o cierran zonas, alteran diálogos o bloquean misiones.

| ID | Día/hora | Tick | Evento | Efecto |
|----|----------|------|--------|--------|
| `EV_FIRST_DEATH` | D1 09:00 | 36 | Confirmación de la primera muerte | `flags.first_death_known = true`; se abre el diálogo de la libreta; aparece la misión principal |
| `EV_OUTBREAK_KNOWN` | D2 08:00 | 128 | El pueblo reconoce la magnitud del brote | Varios NPC pasan a `activity: distressed`; se habilitan testimonios clave del médico anterior |
| `EV_MINE_CLOSURE` | D3 21:00 | 276 | Se cierra el puesto de mina por precaución sanitaria | La zona del puesto queda cerrada; los NPC se mudan a la plaza; el evento es irreversible |
| `EV_PUBLIC_MEETING` | D5 20:00 | 464 | Reunión en la plaza | Se congregan 6 NPC en la plaza; cambia las opciones de diálogo finales; es la última ventana de intervención |

**Deriva de contenido:** cada evento tiene una lista de "rumores" asociados que el jugador puede oír antes de que ocurra, generados por IA en build-time (sección 11).

### 3.13 Estructura de misiones

Tres niveles:

1. **Misión principal (`MS_MIASMA`)** — una sola, con deadline tick 288 y resolución evaluable en los desenlaces finales. Cadena de 5-7 pasos encadenados por flags: recoger síntomas → consultar fuentes → formular hipótesis → verificar → obtener la evidencia de persuasión → convencer → actuar.
2. **Misiones secundarias (4)** — una por especialista con horario. Dan pistas, acceso o favores. No tienen desenlace propio, pero alteran los desenlaces finales (flags).
3. **Encargos de exploración (2)** — "habla con X antes de las 18:00", "encuentra el cuaderno del médico en la casa abandonada". Recompensa: un flag, un síntoma o una pista.

Cada misión es un objeto declarativo JSON con:
- `id`, `title`, `giver_npc`, `steps[]` (cada step: `id`, `description`, `objective`, `requires_flags`, `sets_flags`, `complete_when`)
- `deadline_tick` (opcional)
- `on_complete`: flags + textos de diálogo de entrega
- `failure`: qué ocurre si no se completa a tiempo (normalmente: el step caduca y bloquea la ruta alternativa)

El progreso de misiones es un **derivado** del estado (`mission_state = f(tick, decisions)`), nunca un mutable almacenado. Esto es lo que hace que save/load sea trivial y que los desenlaces sean consultables.

### 3.14 Reglas de coherencia de la escritura

Estas seis reglas restringen el **contenido**, no el motor. Existen para que la historia siga siendo creíble. Son de cumplimiento obligatorio: el validador de contenido y la revisión manual las comprueban.

1. **Ningún especialista puede tener una especialidad que lo llevaría a la mina.** Los cuatro son médicos: medicina, epidemiología y campos afines. Un geólogo preguntaría qué se está perforando; un ingeniero de minas preguntaría cómo están trazados los pocillos. La compañía necesita gente que trate la peste como un problema médico y **nunca** como un problema minero.
2. **Los especialistas no saben de la crisálida.** Los trajo la peste. Si alguno supiera qué hay realmente abajo, la compañía no tendría motivo para tenerlos allí, y el jugador resolvería el misterio en una conversación.
3. **Nadie sabe que la energía es explotable.** La compañía tiene una hipótesis. El jugador tampoco llega a mejor que una hipótesis.
4. **Nadie sabe qué pasa si se abre la crisálida.** Ni la compañía, ni los especialistas, ni el jugador. Cualquier final que resuelva esa pregunta es trampas.
5. **La carta sobre el parásito es mentira.** El colega no existe, o existe y no es el amigo que dice ser. El jugador puede sospecharlo; el jugador nunca llega a confirmarlo.
6. **El jugador nunca aprende el origen.** Ni la crisálida, ni la entidad, ni quién decidió desviar la miasma. El jugador aprende lo que se puede aprender desde dentro del pueblo, y nada más.

**Cómo se verifican en la práctica:** el test de vocabulario del contenido rechaza menciones a la crisálida, la entidad, el diamante como origen o la energía en los JSON de `content/base/`; la revisión de `docs/DESIGN.md` comprueba los campos de los 4 especialistas; y el test de endings comprueba que ninguna condición de final exige un flag de conocimiento de la crisálida.

### 3.15 Los cuatro desenlaces finales (esquema de datos)

El esquema de `Ending` en `content/schema.py` ya soporta todo lo que los finales necesitan:

```json
{
  "id": "END_VACCINE",
  "title": "The sealed well and the vaccine",
  "text": "…",
  "priority": 0,
  "requires_flags": ["well:sealed", "vaccine:administered"],
  "requires_all_of": true,
  "requires_absent_flags": ["miasma:diverted"],
  "requires_symptoms": [],
  "requires_causes": []
}
```

| Campo | Para qué sirve en los finales |
|-------|-------------------------------|
| `priority` | Orden de evaluación. **Ascendente: gana el primero cuyas condiciones se cumplen.** |
| `requires_flags` | Flags de acción (o de sospecha) que deben estar activos |
| `requires_all_of` | `true` = todos los flags anteriores; `false` = al menos uno |
| `requires_absent_flags` | Flags que deben **NO** estar activos. Es lo que permite un final que depende de que el jugador **no** hiciera algo |
| `requires_symptoms` | Síntomas que el jugador debe conocer (opcional, para finals que exigen haberJkdiagnosticado) |
| `requires_causes` | Causas que deben estar identificadas (opcional) |

**Los finales se derivan de ACCIONES, no de un menú.** El jugador nunca elige "qué final quiere". El `endings.evaluate(state)` corre al cerrar el ciclo (tick 480) o al resolver explícitamente la misión principal (tick ≤ 288), lo que ocurra primero, y devuelve el primer final por prioridad cuyas condiciones se cumplen.

**Reglas de prioridad de evaluación (deterministas, en este orden):**

1. Si `well:sealed` y `vaccine:administered` → `END_VACCINE`.
2. Si `well:sealed` y no `vaccine:administered` → `END_CONTAINMENT`.
3. Si `miasma:diverted` y `mine:alive` → `END_EXTRACTION`.
4. En cualquier otro caso → `END_SILENCE`.

Cada desenlace tiene: una pantalla de cierre, 2-3 párrafos de texto (generados con IA en build-time, versionados), y una estadística de partida (`hypotheses_formed`, `sources_consulted`, `symptoms_collected`, `quests_completed`, `ticks_used`, `npcs_talked`, `specialists_convinced`).

---

## 4. Stack tecnológico

| Capa | Tecnología | Versión | Justificación |
|------|-----------|---------|---------------|
| Motor del juego | Godot Engine | 4.6-stable | Requisito de render 2D por tiles maduro, export HTML5 sin fricción, GDScript tipado. Godot 4.6 es la rama estable actual. |
| Lenguaje de juego | GDScript | 4.6 | Emparejado con el motor, sin cadena de build. |
| Núcleo de simulación | Python | 3.14 | Requisito de lógica de negocio testeable independiente del motor. 3.14 disponible y soportado por uv. |
| Validación de datos | Pydantic | 2.x | Verificado compatible con Python 3.14. Modelos tipados que validan el JSON de contenido en CI y en el generador. |
| Tests | pytest | 8.x | Estándar de facto; cobertura con `pytest-cov`. |
| Gestor de entorno | uv | 0.9.x | Alternativa moderna a pip+venv: `uv sync`, `uv run pytest`. Fallback documentado: `python -m venv` + `pip install -e ".[dev]"`. |
| LLM (build-time) | API de OpenAI o Anthropic | gpt-4o-mini / claude-sonnet-4 | Uso puntual en el pipeline de contenido. Se elige una sola y se abstrae tras `content/llm.py`. |
| LLM (runtime, diagnóstico) | Misma capa, cliente adicional | gpt-4o-mini / claude-sonnet-4 | Proponer hipótesis y razonamiento a partir de síntomas reportados. Modo offline por defecto; la API key es opcional. |
| Validación de JSON | jsonschema | 4.x | Segunda capa: valida el JSON exportado que consume Godot, independientemente de pydantic. |
| CI | GitHub Actions | — | pytest + cobertura + validación de contenido en cada push. |
| Despliegue | GitHub Pages | — | Build web HTML5 de Godot publicado como artefacto estático. |
| Assets | Kenney.nl / LPC (CC0) + Google Fonts (OFL) | — | Licencias que permiten uso comercial y redistribución sin fricción. Pixel art propio es alternativa (P2). |
| Iluminación | Paletas de tiles + overlay de tinte (`ColorRect`/shader) | — | ~80 % del efecto con ~20 % del trabajo; tabla de fases exportada desde Python. |
| Slides | Google Slides / PowerPoint | — | Requisito del enunciado: URL público de acceso. |
| Vídeo | YouTube (oculto o público) o Google Drive | — | Requisito del enunciado: URL público + captura de pantalla obligatoria. |
| Control de versiones | Git + GitHub CLI | 2.4x | `gh` **no está instalado**: se instala en F0 con `winget install GitHub.cli`. |
| Versionado de contenido | JSON + `content_version` + checksum SHA-256 | — | Reproducibilidad: "qué cambió, cuándo y por qué" sin depender de re-ejecutar la IA. |

**Fuera del stack:** Docker (innecesario, el build web es estático), bases de datos (el save es un fichero JSON), Redis/Docker Compose (no hay backend), LangChain (sobreingeniería para 4 llamadas por build), servidor de inference propio (se usa una API).

---

## 5. La placa de premisa como dato

### 5.1 Por qué una placa

El motor de simulación debe funcionar con **cualquier** origen de enfermedad sin reescribir código. Para conseguirlo, el origen no aparece como constante en `core/`, sino como un bloque de datos que viaja desde el repositorio hasta el JSON exportado. La placa de premisa (sección 3.4) es ese bloque.

### 5.2 Qué campos son "de relleno" y cuáles son "de motor"

| Campo | Rellena | Estado | Nota de motor |
|-------|---------|--------|--------------|
| `disease_name` | Usuario | TBD | Sólo aparece en textos; el motor no lo lee para reglas |
| `origin.category` | Usuario | TBD | **Determina qué filas de la tabla de hipótesis son plausibles**. Permanece genérico: `fungus`, `bacterium`, `mineral`, `toxin`, `contagious`, `other` |
| `origin.vector` | Usuario | TBD | Alimenta las reglas de `transmission.modes` |
| `origin.source_location` | Usuario | TBD | Referencia a una zona/tile para el paso de verificación |
| `origin.responsible_actor` | Usuario | TBD | Narrativo; habilita el diálogo del actor |
| `origin.duration_of_practice` | Usuario | TBD | Narrativo; puede alimentar la línea temporal del cuaderno del médico |
| `signature_symptom.id` | Usuario | TBD | **Clave de la tabla de correspondencias** |
| `progression.stages` | Usuario | TBD | Controla qué síntomas aparecen en cada momento |
| `cure.partial.*` | Usuario | TBD | Habilita el camino `END_CONTAINMENT` |
| `cure.total.*` | Usuario | TBD | Habilita el camino `END_VACCINE`. `requires_player_infection = true` |
| `verification.method` | Usuario | TBD | Define el `complete_when` del paso de verificación |
| Tabla `symptom -> cause` | Motor + contenido | **Estructural, no TBD** | Es el objeto genérico que se implementa |
| Tabla `cause -> source` | Motor + contenido | **Estructural, no TBD** | Idem |
| Reglas de evaluación de endings | Motor | Fija | Los 4 desenlaces no dependen del origen |

### 5.3 Reglas de agnosticismo (verificables)

1. `core/` no contiene literales del origen, de la enfermedad ni del síntoma firma.
2. Todo razonamiento diagnóstico pasa por `investigation.symptom_to_causes` y `investigation.cause_to_sources`.
3. Cambiar `premise.origin.category` y `signature_symptom.id` en el JSON **no** requiere tocar Python: el contenido se regenera y el export cambia de checksum.
4. Un test parametrizado ejecuta la misma batería de investigación contra placas sintéticas (una por categoría) y exige el mismo resultado estructural.
5. **La crisálida y la entidad no se mencionan en ningún artefacto de contenido.** Ni en `premise.json`, ni en los diálogos, ni en los rumores, ni en las condiciones de los finales. El test de vocabulario lo comprueba.

---

## 6. La IA en runtime: diagnóstico de hipótesis

### 6.1 El caso de uso honesto

El resto del contenido (rumores, variantes de diálogo, hooks, textos de finales) sigue generándose en **build-time** con salida versionada. Pero el feature central del juego —el diagnóstico— tiene un caso de uso legítimo de LLM en runtime:

> El juego recoge los síntomas reportados por los vecinos (con su procedencia y su tick) y el LLM **propone hipótesis con su razonamiento**. El jugador contrasta esas hipótesis con las fuentes del juego, las marca como soportadas o refutadas y decide.

El LLM **no** decide la verdad: propone candidatas que deben coincidir con la tabla `symptom -> cause` del contenido. La verificación contra fuentes es determinista y ocurre en Python.

### 6.2 Trade-off explícito

| | Runtime (IA en vivo) | Build-time (pregenerado) |
|---|---|---|
| Coste | Coste por llamada (API key + tokens) | Coste una vez por regeneración, cacheado |
| Latencia | 1-5 s por diagnóstico | 0 s en runtime |
| Determinismo | No determinista: mismo input puede dar texto distinto | Determinista: mismo JSON versionado |
| Visibilidad de la IA | **Alta**: el revisor ve la IA trabajando en la demo | Baja: se ve el resultado, no el proceso |
| Requisitos de red | Requiere red y API key | No requiere nada |
| Revisión del output | Validación en runtime; el texto no puede cambiar flags | Validación fuerte en CI + hash |

**Conclusión:** el runtime es lo que hace visible la IA en la demo y es defendible como "Desarrollo con IA", pero el coste, la latencia y el no-determinismo son reales y no se pueden ocultar.

### 6.3 Patrón recomendado: modo offline por defecto + toggle

**Recomendación (PENDIENTE de confirmación del usuario — P5):**

| Modo | Comportamiento | Default |
|------|----------------|---------|
| **Offline** | Las hipótesis se leen de `content/generated/hypotheses.json`, pregenerado en build-time y versionado con hash | **Sí (default)** |
| **IA en vivo** | El mismo endpoint pide al LLM las hipótesis a partir de los síntomas registrados | Sólo con toggle explícito en Settings + API key presente |

- El juego **funciona sin API key** en todo momento. El revisor puede jugar la partida entera offline.
- El toggle vive en `Settings` → `AI diagnosis: Offline | Live`.
- La salida en vivo se valida contra un esquema (estructura de hipótesis, no texto libre arbitrario) y **nunca** escribe flags ni condiciones: como mucho propone un texto de razonamiento y una lista ordenada de candidatas.
- Las hipótesis live se cachean en disco por hash de (síntomas + modelo + prompt) para no repetir coste en la misma partida.
- Ambas rutas producen el mismo tipo de dato (`HypothesisProposal[]`), de modo que la UI y el motor no distinguen el origen.

**Estado de esta decisión:** pendiente de confirmación del usuario (P5). Si se rechaza la IA en runtime, el sistema de hipótesis offline queda como único camino y el proyecto sigue siendo coherente con la sección 10 (IA en build-time), pero se pierde la visibilidad del proceso de IA en la demo.

---

## 7. La iluminación día/noche

### 7.1 Objetivo visual

El mismo pueblo debe verse distinto a las 03:00, a las 07:00, a las 13:00 y a las 21:00. Es material de demo de primera: el contraste entre la plaza de madrugada y la plaza del atardecer demuestra que el tick gobierna también la presentación, no sólo la lógica.

### 7.2 Estrategia recomendada y trade-off

| Estrategia | Efecto | Coste | Limitaciones |
|-----------|--------|-------|--------------|
| **Paletas de tiles día/noche + overlay de tinte** (recomendada) | ~80 % del efecto | ~20 % del trabajo | No hay sombras reales; el sprite se ve plano bajo el tinte |
| `CanvasModulate` + `Light2D` de Godot 4 | Mejor aspecto, iluminación por fuente | ~3× el trabajo | Afecta a las sombras de sprites; complica el render en web (HTML5) |

**Estrategia elegida en este plan: paletas de tiles + overlay de tinte con color y opacidad variables según el tick.** `CanvasModulate`/`Light2D` queda documentada como alternativa futura si el tiempo lo permite.

### 7.3 Fases horarias (dato)

La tabla de fases es **dato de contenido**, no código. Vive en `content/base/lighting.json` y se exporta en el JSON del juego.

| Fase | Rango (HH:MM) | Ticks | Color RGB del overlay | Opacidad | Notas |
|------|------------------|-------|----------------------|----------|-------|
| `dawn_early` | 00:00-04:30 | 0-17 | TBD — pendiente de decisión del usuario | TBD | Noche cerrada, luz de luna fría |
| `dawn` | 04:30-06:30 | 18-25 | TBD — pendiente de decisión del usuario | TBD | Aurora, transición |
| `morning` | 06:30-09:30 | 26-37 | TBD — pendiente de decisión del usuario | TBD | Luz cálida tenue |
| `day` | 09:30-16:30 | 38-65 | TBD — pendiente de decisión del usuario | TBD | Sin overlay (opacidad 0) |
| `afternoon` | 16:30-19:00 | 66-75 | TBD — pendiente de decisión del usuario | TBD | Luz cálida larga |
| `dusk` | 19:00-20:30 | 76-81 | TBD — pendiente de decisión del usuario | TBD | Ocaso, transición crítica |
| `night` | 20:30-24:00 | 82-95 | TBD — pendiente de decisión del usuario | TBD | Noche, farolas encendidas |

**Invariante:** las fases cubren los 96 ticks del día **sin huecos ni solapamientos**, y cada tick pertenece exactamente a una fase. El tick 480 (cierre) usa la fase `night` del Día 5.

### 7.4 Función de iluminación derivable y testeable (Python)

La iluminación es una **función pura del tick**, igual que el resto del mundo. Godot no decide el color: lo aplica.

```python
# core/lighting.py (contrato, no implementación completa)
@dataclass(frozen=True)
class LightState:
    phase_id: str
    rgb: tuple[int, int, int]
    opacity: float
    palette_id: str

def light_state_at(tick: int, table: LightingTable) -> LightState:
    """Devuelve la fase, el RGB y la opacidad del overlay para un tick dado.

    Invariantes:
      - 0 <= tick <= total_ticks()
      - las fases cubren los 96 ticks del día sin huecos ni solapamientos
      - opacity en [0.0, 1.0]
      - rgb en [0, 255]
    """
```

**Tests mínimos (`tests/test_lighting.py`):**
- `light_state_at(0).phase_id == "dawn_early"` y `light_state_at(95).phase_id == "night"`.
- `light_state_at(38).opacity == 0.0` (día sin overlay).
- Para los 96 ticks: `phase(tick)` coincide exactamente con los rangos declarados en `lighting.json` (parametrizado).
- `light_state_at(tick)` es monótono en el sentido de que el color pertenece a la paleta declarada de la fase.
- `opacity` siempre en `[0, 1]` y `rgb` siempre en `[0, 255]`.
- El JSON exportado contiene la tabla completa de fases con sus 7 entradas.

### 7.5 Exportación a Godot

La tabla se exporta dentro de `build/game_content.json`:

```json
"lighting": {
  "phases": [
    { "id": "dawn_early", "from_tick": 0, "to_tick": 17, "rgb": [0, 0, 0], "opacity": 0.0, "palette_id": "night" }
  ],
  "tile_palettes": {
    "day": "res://assets/tiles/town_day.png",
    "night": "res://assets/tiles/town_night.png"
  }
}
```

Godot sólo **aplica** lo que viene: al cambiar de tick, lee `lighting`, interpola la opacidad entre la fase anterior y la actual (interpolación lineal de 1 tick, definida en Python como `lerp_opacity(prev, next, t)` y exportada como tabla de transición) y actualiza el `ColorRect` de overlay y la paleta del `TileMapLayer`.

### 7.6 Criterio de paridad de la iluminación

`tools/parity_check.py` (F5) incluye una comprobación específica: para una lista de ticks de muestreo (0, 18, 26, 38, 66, 76, 82, 95, 96, 137, 288, 464, 479, 480), el `phase_id`, el `rgb` y el `opacity` que Godot está aplicando al overlay coinciden **exactamente** con los calculados por `core/lighting.py`. Cualquier discrepancia bloquea la entrega.

### 7.7 HUD, slides y vídeo

- El HUD muestra la hora y, de forma secundaria, la fase de iluminación actual (`dawn`, `dusk`, `night`...) como icono o etiqueta breve. Es información diegética: el jugador debe notar el cambio de luz, no leer una tabla.
- Las slides incluyen **al menos una diapositiva de contraste** con dos capturas del mismo lugar a horas distintas.
- El vídeo incluye un plano específico (~15 s) que recorre el mismo espacio en tres momentos del día, con el tinte cambiando en pantalla. Es de los momentos más fuertes para la defense porque se ve, sin explicar, que el tick gobierna la presentación.

---

## 8. Fases de trabajo con hitos

Estimaciones relativas: **S** = 1-2 días, **M** = 3-5 días, **L** = 6-10 días, **XL** = 11-18 días. Total estimado: **46-64 días de trabajo efectivo**. El incremento respecto a la revisión anterior (29-41 días) cubre dos cosas: el ciclo pasa de 3 a 5 días (el contenido —diálogos, eventos, misiones— se multiplica aproximadamente por 5) y se añaden el bucle de persuasión y el modelo epistemológico. Las fases son secuenciales en su parte dependiente, pero F2 (contenido) y F3 (Godot) pueden solaparse en el tiempo porque sólo dependen de F1 y F0 respectivamente.

---

### F0 — Cimientos del repositorio (Esfuerzo: S)

**Objetivo:** tener un repositorio GitHub público, reproducible y con CI verde antes de escribir lógica.

**Entregables:**
1. `git init` en `C:\proyectos\proyecto final B\final-project-aldermere\` (subdirectorio, no la raíz, para no mezclar con documentación del assignment) y `gh repo create` público.
2. Estructura de carpetas vacía con `.gitkeep`.
3. `pyproject.toml` con `requires-python = ">=3.14"`, dependencias `pydantic`, `jsonschema`, `pytest`, `pytest-cov`; extras `[dev]`.
4. `uv.lock` commiteado. `Makefile` (o `justfile`) con targets: `make setup`, `make test`, `make lint`, `make export`, `make run-sim`.
5. `.github/workflows/ci.yml`: job `python` (Python 3.14) → `uv sync --dev` → `pytest --cov=core --cov-fail-under=90`; job `content-validate` → `python -m content.validate`.
6. `.gitignore` con `__pycache__/`, `.venv/`, `build/`, `*.pck`, `.env`, `.pytest_cache/`, `uv.lock` versionado sí.
7. `README.md` inicial con los 6 apartados del enunciado, marcados como *draft*.
8. Instalación de `gh` (winget) y autenticación (`gh auth login`).

**Criterios de aceptación:**
- `gh repo view --json isPrivate` devuelve `isPrivate: false`.
- `git push` activa la CI y la CI queda en verde (badge en el README).
- Un clone limpio en otra carpeta + `make setup && make test` termina con 0 fallos en < 3 minutos.
- `.env` está en `.gitignore` y no hay secretos en el repo (`git grep -i "api_key"` vacío).

**No hacer en F0:** escribir lógica de juego, diseñar contenido, tocar Godot, ni instalar plugins de editor innecesarios.

**Dependencias:** ninguna.

---

### F1 — Motor de tiempo en Python puro (Esfuerzo: M)

**Objetivo:** un núcleo de tiempo correcto, determinista y exhaustivamente testeado. Es la pieza de la que depende todo lo demás.

**Entregables:**
1. `core/time.py`: `TICKS_PER_DAY = 96`, `MINUTES_PER_TICK = 15`, `CYCLE_DAYS = 5`, `DEFAULT_CYCLE_DAYS = 5`, `TOTAL_TICKS = 480`, `total_ticks(cycle_days)`, `to_datetime`, `to_tick`, `advance`, `is_past`, `format_clock`. **La longitud del ciclo es un parámetro, no un literal.**
2. `core/state.py` con `WorldState` (frozen dataclass) y `derive(tick, decisions, resources=None)` inicial (mínimo: flags + decisiones).
3. `core/clock.py` o el `WorldSim` mínimo en `core/world.py` con `advance()`.
4. `tests/test_time.py` con 25+ casos: wrap de día, wrap de medianoche, `24:00` vs `00:00`, leap de minuto 15/30/45/00, deadlines en el borde exacto.
5. `tests/test_cycle.py`: el ciclo configurable — `total_ticks(15) == 1440`, el patrón diario no escala con el ciclo (el tick 28 y el tick 316 resuelven al mismo estado de NPC y de iluminación).
6. `tools/simulate.py` CLI: `python -m tools.simulate --from 0 --to 480` imprime una tabla día/hora con los eventos que caerían.
7. `tests/test_determinism.py`: la misma secuencia de acciones produce estados idénticos byte a byte.

**Criterios de aceptación:**
- `pytest --cov=core --cov-fail-under=90` en verde.
- Test de propiedad: para todo `tick` en `[0, 480]`, `to_tick(*to_datetime(tick)) == tick`. Implementado con `pytest.mark.parametrize` sobre los 480 valores (no es property-based, es exhaustivo y más legible).
- Test de invariante: `advance(479) == 480` y `advance(480)` lanza `ClockOverflowError` (documentado, no hace wrap silencioso).
- `python -m tools.simulate --to 480` tarda < 1 s.
- Test explícito de aritmética: `TICKS_PER_DAY == 96` y `TOTAL_TICKS == CYCLE_DAYS * TICKS_PER_DAY == 5 * 96 == 480`.
- Test de configurabilidad: cambiar `CYCLE_DAYS` a 15 deja la suite en verde sin tocar ningún otro fichero.

**No hacer en F1:** contenido del pueblo, JSON, LLM, Godot, misiones.

**Dependencias:** F0.

---

### F2 — Premisa, contenido del pueblo: esquema, datos y generador (Esfuerzo: XL)

**Objetivo:** el pueblo entero definido como datos validados, empezando por **la premisa acordada con el usuario**, con una capa de contenido generado por IA reproducible y versionada. Con 5 días el contenido es ~5× el de la revisión anterior: el volumen es el riesgo principal de esta fase.

**Entregables:**
1. **Definir la premisa con el usuario** (resuelve P3b y P4). Reunión de trabajo con una tabla de decisión que rellene: nombre de la enfermedad, síntoma firma, etapas de progresión, modo de transmisión, fuente de la cura parcial, fuente de la cura total, método de verificación y el actor responsable (con su matiz). Resultado: `content/base/premise.json` con **todos** los valores `TBD` sustituidos por decisiones explícitas del usuario. **Esta es la puerta de entrada de F2: no se escribe contenido del pueblo antes de cerrar P3b y P4.** El origen (la crisálida) **no** entra en la placa: la placa describe la capa visible, y el origen real queda fuera del alcance del contenido.
2. `content/schema.py`: modelos pydantic `Premise`, `Symptom`, `Source`, `Hypothesis`, `Cause`, `Zone`, `Npc`, `ScheduleEntry`, `Event`, `Mission`, `MissionStep`, `Dialogue`, `DialogueNode`, `DialogueOption`, `Ending`, `ResourceSpec`, `WorldContent`, `Rumor`, `LightingPhase`, `LightingTable`. Validadores: rangos de tile, unicidad de IDs, coherencia de referencias (npc→dialogue, mission→npc, event→zone, symptom→source) y **ausencia de literales `TBD` en la premisa** (el validador falla si queda alguno).
3. `content/base/` con JSON escritos a mano:
   - `premise.json` — la placa, sin `TBD`.
   - `symptoms.json` — tabla de síntomas y su procedencia.
   - `sources.json` — las 5 fuentes.
   - `hypotheses.json` — tabla `symptom -> cause` y `cause -> source`.
   - `zones.json` — 4 zonas.
   - `npcs.json` — 11 NPC con horarios: 7 villagers + **4 especialistas**.
   - `events.json` — 4 eventos.
   - `missions.json` — 8: 1 principal + 4 secundarias + 2 exploración + 1 de la carta.
   - `dialogues.json` — **~80 nodos de diálogo** (de los ~40 de la revisión anterior; los 4 especialistas multiplican la carga de conversación).
   - `endings.json` — 4 (con la tabla de condiciones en borrador, pendiente del autor).
   - `lighting.json` — 7 fases horarias.
   - `resources.json` — 3 recursos.
4. `content/prompts/` con 4 prompts en texto plano: `rumors.txt`, `dialogue_variants.txt`, `quest_hooks.txt`, `hypotheses.txt`. El prompt de `rumors.txt` incluye **prohibiciones explícitas**: no mencionar diamante, crisálida, energía, dios ni entidad.
5. `content/llm.py`: cliente abstraído con `OpenAIProvider` / `AnthropicProvider`, `temperature=0.7`, `seed` fijo, caché en `.cache/llm/<sha256(prompt+model+params)>.json` para que una regeneración sin cambios no repita coste.
6. `content/generate.py`: CLI `python -m content.generate --all` / `--only rumors`. Lee el base, llama a la LLM con el prompt, valida con pydantic, escribe `content/generated/*.json` + `content/generated/manifest.json`.
7. `content/validate.py`: CLI que valida base + generated y devuelve exit code != 0 si algo falla.
8. `tests/test_schema.py`: 20+ tests de validación (IDs duplicados, referencia a NPC inexistente, tile fuera de rango, deadline anterior a la misión, premisa con `TBD` residual, fases de iluminación con huecos o solapamientos, `critical_at > initial` en un `ResourceSpec`).
9. `tests/test_content_consistency.py`: todo NPC con `dialogue_root` tiene diálogo; toda misión tiene giver NPC; todo evento referencia zonas y NPC existentes; todo síntoma de la placa tiene al menos una fuente que lo respalda; **ningún JSON de `content/base/` menciona la crisálida, la entidad, el diamante como origen ni la energía**.

**Criterios de aceptación:**
- `python -m content.validate` en verde sobre base + generated.
- `premise.json` no contiene ninguna cadena `TBD`: `content.validate` falla si la hay.
- El validador comprueba que la tabla `symptom -> cause` cubre todos los síntomas de `progression.stages` y que toda causa tiene al menos una fuente que la confirme o refute.
- Regenerar dos veces con el mismo `seed` produce ficheros con el **mismo sha256**.
- Todo el contenido generado está commiteado y `manifest.json` registra prompt, modelo, seed y sha256 de cada fichero.
- Ningún JSON tiene texto de diálogo que mencione features fuera del diseño (test de vocabulario permitido: ninguna mención a combate, monstruos, magia, niveles) **ni a la crisálida, la entidad o la energía** (reglas de coherencia 1-6).

**No hacer en F2:** generar el contenido en runtime, meter LLM dentro de Godot, ni crear el juego en Godot.

**Dependencias:** F1 (el esquema referencia el modelo de tiempo).

---

### F3 — Godot: movimiento, carga de contenido, HUD e iluminación (Esfuerzo: L)

**Objetivo:** un personaje que camina por un pueblo con tiles, con reloj en pantalla, leyendo su mundo del JSON, y con la iluminación día/noche funcionando desde la primera versión.

**Entregables:**
1. Proyecto Godot 4.6 en `godot/`, con `project.godot` y autoloads `Content` (carga JSON) y `GameState` (tick, decisions, save).
2. `world/content_loader.gd`: `FileAccess.open("res://../build/game_content.json", FileAccess.READ)` + `JSON.parse_string` (API verificada en Godot 4), con validación defensiva y error claro en pantalla si el JSON falta o no valida.
3. `world/tile_map.gd`: un `TileMapLayer` por zona, instanciado desde el atlas, con `solid` como capas de colisión.
4. `player/player.gd`: movimiento por rejilla con `Tween` de una casilla (duración 0.14 s), cola de input para que mantener la tecla encadene casillas; la acción se emite **al llegar** a la casilla (el tick se gasta al completar el movimiento, no al pulsarlo).
5. `ui/hud.gd`: reloj `HH:MM`, día `Day 1/5`, tick actual, objetivo actual de la misión principal, avisos de evento (toast de 3 s), etiqueta de la fase de iluminación actual.
6. `world/zone_transitions.gd`: triggers de borde que cambian de `TileMapLayer` activo sin carga (zonas solapadas en el mismo `TileMapLayer`, o por `TileMap` multicapa).
7. `tools/export.py`: produce `build/game_content.json` a partir del contenido Python. Godot lee ese fichero en cada arranque (en `debug` con hot-reload; en release, embebido como recurso).
8. **Iluminación día/noche (deliverable de F3, no de F5):** `world/lighting.gd` lee `lighting` del JSON exportado, mantiene un `ColorRect` de overlay a pantalla completa con el color y la opacidad de la fase actual, e interpola la opacidad entre fases al cambiar de tick. `world/tile_map.gd` conmuta entre la paleta de tiles de día y la de noche cuando la fase lo indica. El HUD muestra la fase.
9. `world/overlay.gd` (o el nodo equivalente) aplica el tint global; se documenta en `docs/ARCHITECTURE.md` por qué no se usa `Light2D` (coste en web HTML5 y complejidad de sombras).

**Criterios de aceptación:**
- El juego arranca con `F6` y se ve un pueblo con 4 zonas transitables, un personaje que camina por la rejilla y el reloj en pantalla avanzando 15 minutos por casilla.
- `build/game_content.json` regenerado con `python -m tools.export` produce un diff vacío si el contenido no ha cambiado (hash idéntico).
- Mover 10 casillas = exactamente 10 ticks consumidos. Test manual verificado con el HUD.
- El juego no arranca sin `build/game_content.json` → muestra un mensaje de error explícito (no un crash silencioso).
- No hay ningún `if tick` ni lógica de reglas en GDScript (revisable con `grep -rn "hour\|day" godot/` — sólo debe aparecer en el HUD como presentación).
- **Iluminación:** al llegar al tick 38 (inicio de la fase `day`) el overlay tiene opacidad 0; en el tick 82 (inicio de `night`) el overlay es visible con el RGB de la fase. El cambio de tile se ve en pantalla en menos de 1 s tras el cambio de tick.

**No hacer en F3:** NPC con horario, misiones, diálogos, eventos, save/load, endings, diagnóstico con IA.

**Dependencias:** F0 (repo) + F2 (contenido exportable).

---

### F4 — NPC, eventos, diálogo, misiones, investigación y persuasión (Esfuerzo: XL)

**Objetivo:** el pueblo vivo: NPC que cambian de lugar según la hora, eventos que se disparan, conversaciones que **producen evidencia**, el bucle de investigación completo (síntoma → fuente → hipótesis → verificación), y el bucle de persuasión completo (evidencia concreta + decisión moral binaria).

**Entregables:**
1. `npc/npc_agent.gd`: cada NPC se reposiciona al cambiar de tick, siguiendo su `schedule`; visible/oculto según `interactable`; animación simple de idle.
2. `npc/dialogue_ui.gd`: caja de diálogo con `text_by_activity`, opciones con requisitos (`flags`, `activity`), y aplicación de `sets_flags` al elegir. Cada NPC entrevistado ofrece la opción de **reportar síntomas**, que vuelca el síntoma al registro del jugador con su tick y su procedencia.
3. `core/events.py` implementado + `core/dialogue.py` + `core/missions.py` (antes en Python, no en GDScript).
4. `core/investigation.py`: registro de síntomas y fuentes, derivación de la correspondencia `symptom -> cause`, estado de cada hipótesis (`pending / supported / refuted`) y el paso de verificación contra la placa. Es la implementación agnóstica a la premisa (sección 5).
5. `core/knowledge.py`: el modelo epistemológico. Funciones puras sobre el conjunto de flags: `known_subjects(flags)`, `suspected_subjects(flags)`, `refuted_subjects(flags)`, `is_confirmed(flags, subject)`, `is_refuted(flags, subject)`, `supersede(flags, subject)` (levanta `knows:` o `refuted:` **sin** retirar `suspects:`). **No necesita tocar `core/state.py`**: los flags ya son un `frozenset[str]`, y la confirmación y la refutación son prefijos de flags explícitos. El módulo valida que un `subject` no tenga `knows:` y `refuted:` a la vez.
6. `core/persuasion.py`: el segundo verbo. Cada especialista expone una puerta con `requires_evidence` (un objeto obtenible) y `requires_decision` (una decisión moral binaria con sus 4 variantes: `lie`, `promise`, `threaten`, `truth`). Si el jugador presenta la evidencia y elige la variante, el especialista acepta y se levanta un flag de aceptación; si falta cualquiera de las dos, no acepta. **Sin contadores ni barras de confianza**: el resultado es booleano y las consecuencias se derivan de flags.
7. `ui/investigation_panel.gd` (libreta): cinco pestañas (`Symptoms`, `Sources`, `Hypotheses`, `Timeline`, `Knowledge`) con la evidencia collected, la fuente que la respalda, el estado de cada hipótesis y el **panel de conocimiento** con las dos secciones "Confirmado" y "Sin confirmar" (sección 3.5).
8. `ui/mission_panel.gd`: lista de misiones con objetivo actual, deadline en días/horas y estado (activa/completada/caducada).
9. `world/event_effects.gd`: efectos de evento aplicados en runtime — zona cerrada (barrera visible + `EV_MINE_CLOSURE`), NPC reubicados, flags y nuevo diálogo.
10. `ui/rumor_toast.gd`: los rumores que el jugador oye aparecen como toast sutil y quedan registrados como flag.
11. `core/resources.py` y su integración: consumo por acción, clamping a 0, distinción ausente-vs-agotado, y `InsufficientResourcesError` al no poder pagar una acción.
12. `tests/test_events.py`, `tests/test_missions.py`, `tests/test_dialogue.py`, `tests/test_investigation.py`, `tests/test_knowledge.py`, `tests/test_persuasion.py`, `tests/test_resources.py`, `tests/test_endings.py` (endings entra en F5, aquí se prepara).

**Criterios de aceptación:**
- A las 07:00 Marta está en el mercado vendiendo pan; a las 16:00 está repartiendo raciones; a las 23:00 no es interactable. Verificado con `tools/simulate --npc NPC_MARTA --print`.
- Hablar con Marta a las 08:00 y a las 16:00 produce diálogos **distintos** (test en `tests/test_dialogue.py`).
- El evento `EV_MINE_CLOSURE` se dispara exactamente en el tick 276, una sola vez, y el puesto de mina queda cerrado (verificable en runtime y en test).
- La misión principal avanza de step a step según las interacciones y su deadline (288) se muestra en el HUD.
- Hablar con un NPC fuera de su horario activo no consume tick y muestra un mensaje de NPC no disponible.
- **Investigación:** con la placa de `tests/fixtures/minimal_world.json`, registrar un síntoma que aparece en `progression.stages` produce una hipótesis `supported`; un síntoma inventado produce `refuted` o `pending`, nunca `supported`. La batería se ejecuta contra placas sintéticas (una por categoría de origen) con el mismo resultado estructural.
- **Epistemología:** una sospecha levantada como `suspects:X` sigue presente después de `knows:X`; un `subject` no puede tener `knows:X` y `refuted:X` simultáneamente (test que falla si alguien rompe la invariante).
- **Persuasión:** presentar la evidencia sin la decisión moral **no** persuade; la decisión sin evidencia **no** persuade; las dos juntas sí. Y persuade igual si la evidencia sostiene una `suspects:` y no una `knows:` (regla 3.6.2).
- **Recursos:** una acción que el pueblo no puede pagar no consume tick ni recurso, y el recurso nunca queda negativo.

**No hacer en F4:** endings, save/load, polish de arte, balance final, exportación web, IA en runtime.

**Dependencias:** F3 (mundo navegable) + F2 (contenido).

---

### F5 — Diagnóstico con IA, desenlaces, save/load, paridad y polish (Esfuerzo: XL)

**Objetivo:** cerrar el bucle de juego: 4 desenlaces, save/load fiable, el diagnóstico con IA en runtime (si se confirma P5), y verificación de que Godot y Python cuentan la misma historia.

**Entregables:**
1. `core/endings.py` con las 4 reglas de prioridad (sección 3.15) y tests de cada rama. Ningún final reinicia el ciclo. **Los finales se derivan de acciones**: las condiciones leen flags de acción y flags ausentes, nunca de un menú.
2. `ui/ending_screen.gd`: pantalla final con el texto del desenlace, el nombre, y las estadísticas de partida. **No ofrece reiniciar el ciclo**; ofrece volver al título.
3. `save/save_manager.gd`: escritura/lectura de `user://savegame.json` con `{tick, decisions, resources, player_tile}`; auto-guardado al cambiar de día; menú de "Continuar" desde el título.
4. `tools/parity_check.py`: corpus de ticks (0, 1, 12, 36, 96, 128, 137, 288, 276, 464, 479, 480) × combinaciones de flags representativas; compara el estado calculado por Python con el estado que Godot usa para pintar (vía un volcado JSON desde Godot). Fallar esto bloquea la entrega.
5. **Verificación de la iluminación (deliverable de F5):** `parity_check` incluye la comprobación de la sección 7.6: para los ticks de muestreo, `phase_id`, `rgb` y `opacity` que Godot aplica al overlay coinciden exactamente con `core/lighting.py`. Se añade además un test de que las 7 fases cubren los 96 ticks sin huecos ni solapamientos.
6. `ui/hud.gd` improvements: indicador de estado del pueblo (calma/tenso/crítico), barra de progreso del ciclo (Día 1/5), barra de recursos.
7. **Diagnóstico con IA (si P5 se confirma):** `content/llm.py` añade `diagnose(symptoms, sources) -> HypothesisProposal[]`; endpoint HTTP desde Godot (`HTTPRequest`) contra un proxy local mínimo en Python (`tools/serve.py`) que **nunca** expone la API key en el cliente; toggle `Settings → AI diagnosis: Offline | Live`; modo offline por defecto con `content/generated/hypotheses.json`; caché en disco por hash; validación de la salida contra el esquema `HypothesisProposal`; las propuestas live **no** pueden escribir flags ni condiciones.
8. Balance: verificar que una partida de referencia termina en el tick ~440-470 con un desenlace no-trivial; escribir `docs/WALKTHROUGH.md` con esa partida paso a paso, incluyendo al menos **dos finales distintos** alcanzados por caminos distintos.
9. `tools/export_web.py` o el pipeline de exportación a HTML5 (sección 15).
10. Bug fixing: cero errores en consola durante una partida completa de 480 ticks.

**Criterios de aceptación:**
- Las 4 ramas de `endings.evaluate` tienen test y las 4 son alcanzables jugando (al menos 2 documentadas en el walkthrough).
- **Un jugador que actuó por sospecha (`suspects:` sin `knows:`) puede alcanzar el mejor final.** Hay un test que lo demuestra: el walkthrough de referencia incluye un camino de ese tipo.
- Al llegar a un desenlace, la partida termina: no se puede reiniciar el ciclo ni volver a jugar la misma partida con el conocimiento acumulado.
- Save en tick 137 → cerrar el juego → continuar → mismo tick, mismos flags, mismo estado de NPC, mismos recursos. Test manual documentado + test de round-trip en Python.
- `parity_check` en verde: 0 discrepancias en el corpus de ticks × combinaciones de flags, **incluida la iluminación**.
- Una partida completa no produce ni un error en la consola de Godot.
- Exportación web genera un `index.html` jugable con teclado.
- Si el diagnóstico con IA está activo: el juego arranca y se juega de principio a fin **sin API key** (modo offline), y con el toggle en modo live la propuesta tarda menos de 5 s y nunca altera las flags.

**No hacer en F5:** añadir features nuevas. Sólo cierre, corrección de bugs y polish.

**Dependencias:** F4.

---

### F6 — Entrega formal (Esfuerzo: M)

**Objetivo:** cumplir los 6 requisitos del enunciado con las URLs públicas funcionando.

**Entregables:**
1. `README.md` final con los 6 sub-puntos (a-f), diagrama de arquitectura, tabla de controles, instrucciones de instalación **en Windows** (PowerShell) y Linux/macOS, y sección "Despliegue" con las URLs.
2. `docs/ARCHITECTURE.md` (extensión del README), `docs/PROMPTS.md` (los prompts y cómo regenerar), `docs/WALKTHROUGH.md` (la partida de referencia), `docs/DESIGN.md`, `docs/PREMISE.md` (la placa de premisa y su historia de decisiones).
3. Slides en Google Slides (12-15 diapositivas), exportadas a PDF y subidas a `docs/slides.pdf` además de la URL pública. Incluyen la diapositiva de contraste de iluminación día/noche.
4. Vídeo de 5-8 min con voz + captura de pantalla obligatoria, subido a YouTube (oculto o no listado) con URL pública. Incluye el plano de la iluminación a tres horas.
5. Release de GitHub `v1.0.0` con: build web (HTML5), binario de Windows exportado desde Godot, y el `game_content.json`.
6. GitHub Pages con el build web → URL pública jugable.
7. Despliegue en `docs/DEPLOY.md` con los comandos exactos.
8. Formulario de entrega del TFM rellenado: nombre completo, email de inscripción, URL del repo, URL de despliegue, URL de slides, URL del vídeo, credenciales de prueba (no aplican: el juego no tiene login → se indica "N/A" explícitamente en el formulario y en el README).

**Criterios de aceptación:**
- Cada URL del checklist abre y funciona desde una red externa (probar en móvil, no sólo en localhost).
- El README contiene literalmente los 6 sub-puntos del enunciado como encabezados.
- El vídeo se ve con audio y se ve la pantalla del juego mientras se explica.
- El repo es público y `git clone` funciona sin autenticación.
- `gh release create v1.0.0` publica los artefactos y la URL de la release está en el README.
- Revisión final: `make test` en verde sobre el tag.

**No hacer en F6:** tocar el núcleo. Sólo empaquetar. Si aparece un bug en F6, se arregla con hotfix y se sube al README la nota de versión.

**Dependencias:** F5.

---

## 9. Arquitectura

### 9.1 Regla de oro

> **Python es la fuente de verdad. Godot presenta y captura input.**

Consecuencias operativas:
- Godot **nunca** decide el estado del mundo. Pregunta: "¿qué hay en el tick 137?" y lo dibuja.
- Godot **nunca** inventa reglas. Si una regla no está en el JSON, no existe en el juego.
- Toda mutación del mundo pasa por el tick: `advance(action)` en Python es el único que puede cambiar el estado.
- El contenido (premise, zonas, NPC, eventos, misiones, diálogos, condiciones, desenlaces, iluminación, recursos) **nunca** se escribe en GDScript. Vive en JSON generado y validado por Python.

### 9.2 Diagrama del flujo

```
                      BUILD-TIME (fuera del juego, coste de runtime = 0)
  ┌───────────────────────────────────────────────────────────────────────────┐
  │  content/prompts/*.txt            LLM (OpenAI / Anthropic)                 │
  │        │                                  ▲                               │
  │        ▼                                  │ respuesta                     │
  │  ┌───────────────────────────────────────────────────────┐               │
  │  │  content/generate.py  ──►  content/llm.py  ────────────┼──► API       │
  │  └───────────────────────────────────────────────────────┘               │
  │                 │                                                        │
  │                 ▼                                                        │
  │        ┌──────────────────┐    pydantic     ┌────────────────────────┐     │
  │        │  content/schema  │───validate────►│  content/generated/*.json |    │
  │        └──────────────────┘                │  + content_manifest.json │    │
  │                 ▲                        │  (version + sha256 + prompt)│    │
  │         authored/base/*.json  ─────────────────────┘                      │
  └─────────────────────────────┬─────────────────────────────────────────────┘
                                │  (git commit: contenido versionado)
                                ▼
  ┌───────────────────────────────────────────────────────────────────────────┐
  │  NÚCLEO PYTHON (puro, testeado al 100 %, sin imports de Godot)            │
  │                                                                           │
  │   core/time.py       → tick ↔ (día, HH:MM), advance(), deadlines          │
  │   core/resources.py  → provisiones: gasto por acción, clamping a 0        │
  │   core/lighting.py   → light_state_at(tick) → (fase, rgb, opacidad)       │
  │   core/schedule.py   → npc_state(npc, tick)                                │
  │   core/events.py     → eventos disparados por (día, hora) + mutaciones     │
  │   core/state.py      → WorldState = f(tick, decisions, resources)          │
  │   core/missions.py   → mission_state = f(state)                            │
  │   core/dialogue.py   → árbol de diálogo + condiciones                      │
  │   core/investigation.py → síntomas, fuentes, hipótesis, verificación       │
  │   core/knowledge.py  → conocidos / sospechados / refutados (3 capas)       │
  │   core/persuasion.py → evidencia concreta + decisión moral binaria        │
  │   core/endings.py    → endings.evaluate(state) → EndingId                  │
  │   core/world.py      → carga JSON + composition root (WorldSim)            │
  │                                                                           │
  │   tools/export.py    → WorldSim --export--> build/game_content.json        │
  │   tools/parity_check.py → Python ↔ Godot (estado + iluminación)            │
  └──────────────────────────────┬────────────────────────────────────────────┘
                                 │
                                 ▼   build/game_content.json  (contrato único)
  ┌───────────────────────────────────────────────────────────────────────────┐
  │  GODOT 4.6 (presentación + input)                                         │
  │                                                                           │
  │   world/content_loader.gd  → JSON.parse_string(FileAccess.open(...))      │
  │   world/world_view.gd     → dibuja tiles, colisiones, cámara                │
  │   world/tile_map.gd       → TileMapLayer por zona (+ paleta día/noche)     │
  │   world/lighting.gd       → aplica overlay de tinte según la fase          │
  │   npc/npc_agent.gd        → NPC.Instance que se posiciona según el estado   │
  │   npc/dialogue_ui.gd      → UI de diálogo con condiciones + reportar       │
  │                            síntomas                                          │
  │   player/player.gd        → movimiento por rejilla, emite acciones         │
  │   ui/hud.gd               → reloj, día, tick, fase de luz, objetivos      │
  │   ui/investigation_panel.gd → libreta: síntomas / fuentes / hipótesis /    │
  │                            panel de conocimiento (confirmado / sin conf.)  │
  │   ui/mission_panel.gd     → lista de misiones con deadlines                │
  │   ui/ending_screen.gd     → pantalla de desenlace final (sin reinicio)     │
  │   save/save_manager.gd    → user://savegame.json {tick, decisions, res.}   │
  └───────────────────────────────────────────────────────────────────────────┘
                                 ▲
                                 │
                    ┌────────────┴─────────────┐
                    │  tools/serve.py (local)  │
                    │  proxy: Godot → LLM API  │
                    │  (la API key NO viaja   │
                    │   al cliente)            │
                    └──────────────────────────┘
```

### 9.3 Módulos Python (responsabilidad única, sin dependencias de Godot)

| Módulo | Responsabilidad | API pública principal | No debe hacer |
|--------|-----------------|------------------------|---------------|
| `core/time.py` | Aritmética de ticks, reloj, comparación, deadlines, longitud del ciclo | `to_datetime(tick)`, `to_tick(day, hh, mm)`, `advance(tick, n=1)`, `is_past(tick, deadline)`, `total_ticks(cycle_days)` | Decidir eventos ni contenido |
| `core/resources.py` | Especificación y estado de las provisiones, gasto por acción, detección de crisis | `ResourceSpec`, `ResourceState`, `initial_state(specs)`, `consume(state, specs, n)`, `can_afford(...)`, `derive_crisis(...)` | Decidir el contenido de las provisiones |
| `core/lighting.py` | Derivar la fase horaria, el color y la opacidad del overlay para un tick | `light_state_at(tick, table)`, `phase_at(tick)` | Decidir paletas de arte ni efectos de Godot |
| `core/schedule.py` | Resolver el estado de un NPC en un tick dado | `npc_state(npc, tick)`, `is_available(npc, tick)` | Hablar con el jugador |
| `core/events.py` | Detectar eventos disparados en un tick y calcular su efecto | `events_between(tick_prev, tick)`, `apply_event(state, event)` | Escribir en disco |
| `core/state.py` | Definir `WorldState` derivado y `derive(tick, decisions, resources)` | `derive(tick, decisions, resources) -> WorldState` | Almacenar estado mutable; gastar recursos |
| `core/missions.py` | Derivar el estado de cada misión | `mission_states(world_state)`, `active_missions(...)` | Conceder recompensas directamente |
| `core/dialogue.py` | Resolver un nodo de diálogo según flags y tick | `resolve_node(node, state)`, `available_options(node, state)` | Decidir el destino de la siguiente misión |
| `core/investigation.py` | Registrar síntomas y fuentes, derivar hipótesis, verificar contra la placa | `record_symptom`, `record_source`, `derive_hypotheses`, `verify_hypothesis` | Contener literales del origen concreto |
| `core/knowledge.py` | Aplicar el modelo epistemológico de 3 capas sobre el conjunto de flags | `known_subjects`, `suspected_subjects`, `refuted_subjects`, `is_confirmed`, `is_refuted`, `supersede` | Retirar una `suspects:`; decidir el final |
| `core/persuasion.py` | Resolver si un especialista acepta: evidencia concreta + decisión moral binaria | `persuade(state, specialist, evidence, decision)`, `accepted_specialists(state)` | Introducir un contador de confianza |
| `core/endings.py` | Evaluar el desenlace final | `evaluate(state) -> EndingId`, `ending_payload(id)` | Cambiar el estado del mundo ni reiniciar la partida |
| `core/world.py` | Composition root: carga JSON, expone `WorldSim` | `WorldSim.load(path)`, `sim.advance(action)`, `sim.state` | Depender de pydantic en caliente |
| `content/schema.py` | Modelos pydantic del contenido (`Premise`, `Symptom`, `Source`, `Hypothesis`, `Cause`, `Zone`, `Npc`, `Event`, `Mission`, `Dialogue`, `Ending`, `ResourceSpec`, `LightingTable`) | `WorldContent.model_validate(json)` | Generar contenido |
| `content/generate.py` | Pipeline build-time: prompts → LLM → validación → escritura versionada | `python -m content.generate --all` | Ejecutarse en runtime del juego |
| `content/llm.py` | Cliente LLM abstraído (OpenAI / Anthropic) + caché en disco | `complete(prompt, model) -> str`, `diagnose(symptoms) -> list[HypothesisProposal]` | Ser llamado directamente desde Godot |
| `tools/export.py` | Serializar `WorldContent` → `build/game_content.json` + manifest | `python -m tools.export` | Depender de la API de LLM |
| `tools/simulate.py` | CLI: simular N ticks, volcar estado, listar eventos | `python -m tools.simulate --until 480` | |
| `tools/parity_check.py` | Comparar estado e iluminación entre Python y Godot | `python -m tools.parity_check` | Escribir en el contenido |
| `tools/serve.py` | Proxy local para el diagnóstico con IA en runtime (si P5 se confirma) | `POST /diagnose` | Exponer la API key al cliente |

**Dependencias entre módulos (estrictas, sin ciclos):**

```
time → (nada)
resources → (nada)
lighting → time
schedule → time
events → time, state
state → time, resources, schedule, events
missions → state
dialogue → state
investigation → state, missions
knowledge → state
persuasion → state, knowledge
endings → state, missions, investigation, knowledge
world → state, missions, dialogue, investigation, knowledge, persuasion, endings, content.schema
content.generate → content.llm, content.schema
tools.export → world, content.schema
```

### 9.4 Frontera de Godot

| Directorio | Contenido | Responsabilidad | Prohibido |
|-----------|-----------|-----------------|----------|
| `world/` | `content_loader.gd`, `world_view.gd`, `tile_map.gd`, `zone_transitions.gd`, `lighting.gd` | Cargar `game_content.json`, instanciar tiles, colocar NPC y props, cámara, transiciones de zona, aplicar el overlay de iluminación | Calcular tiempo, decidir eventos, calcular colores de iluminación, generar contenido |
| `player/` | `player.gd`, `player_controller.gd` | Movimiento por rejilla (tween de una casilla), emitir `ActionRequest(kind, payload)` | Escribir en el estado del mundo directamente |
| `npc/` | `npc_agent.gd`, `dialogue_ui.gd` | Reposicionar NPC según `npc_state`, mostrar diálogo, reportar síntomas, enviar la opción elegida | Decidir qué diálogo es válido (eso es Python) |
| `ui/` | `hud.gd`, `mission_panel.gd`, `investigation_panel.gd`, `knowledge_panel.gd`, `ending_screen.gd`, `rumor_toast.gd`, `settings.gd` | Mostrar reloj/día/tick/fase de luz, objetivos, evidencia recogida, panel de conocimiento (confirmado / sin confirmar), desenlace final, avisos, toggle de IA | Calcular deadlines, evaluar hipótesis o completar misiones |
| `save/` | `save_manager.gd` | Escribir/leer `user://savegame.json` con `{tick, decisions, resources, player_tile}` | Guardar estado derivado (nunca) |

**Protocolo de la frontera (contrato único, dos mensajes):**

```
Godot → Python (build-time, vía JSON)   :  world_content.json
Python → Godot (runtime, vía JSON)      :  savegame.json  { "tick": 137, "decisions": {...}, "resources": {...} }
Godot → Godot (interno)                 :  ActionRequest → tick++ → recargar estado → redibujar
Godot → tools/serve.py (opcional, P5)   :  POST /diagnose {symptoms, sources}
tools/serve.py → LLM API (opcional, P5):  la API key vive sólo en el proceso Python
```

**Flujo de una acción en runtime:**

```
1. Player pulsa una casilla → player.gd emite ActionRequest(kind="move", payload={target})
2. Se comprueba colisión local (tiles) — si choca, NO hay acción (0 ticks)
3. Se comprueba que el pueblo puede pagar la acción — si no, NO hay acción (0 ticks, 0 recursos)
4. El tick se incrementa en 1, se consumen los recursos y se guarda la decisión
5. El estado del mundo se recalcula (pure function, ya exportado a JSON + lógica de Godot)
6. NPC se reposicionan según su horario; se evalúan eventos del nuevo tick
7. La iluminación se recalcula: phase_id, rgb y opacity del overlay; se aplica
8. HUD se refresca; si un evento saltó, se muestra un toast
```

**Decisión técnica: ¿dónde vive la lógica de derivación en runtime?**

El contenido (premise, zonas, NPC, eventos, misiones, diálogos, desenlaces, iluminación, recursos) se exporta a JSON y Godot lo **presenta**. Pero la derivación de `WorldState` en runtime debe ser consistente bit a bit con Python. Se resuelve así:

- **Godot implementa un lector del JSON de estado, no un motor de reglas.** Los datos que necesita para pintar (posición de cada NPC, flags activos, diálogos abiertos, misión activa, fase de iluminación) vienen ya resueltos por un paso de derivación.
- El paso de derivación se ejecuta **en Python** y produce `build/state_table.json` para los 480 ticks × los subconjuntos de flags relevantes (ver sección 10.12). Como las flags son pocas (< 40) y sólo hay unos pocos "hitos" de derivación, la tabla es pequeña.
- Alternativa de respaldo si el tamaño de la tabla resulta inmanejable: Godot implementa `WorldState.derive()` en GDScript, y **CI verifica paridad** ejecutando un corpus de ticks y comparando el GDScript con el Python. El comando `python -m tools.parity_check` es un criterio de aceptación bloqueante en F5.

**Recomendación firme:** empezar por la tabla pre-derivada (determinista, sin duplicar lógica, cero riesgo de paridad) y sólo migrar a GDScript si el número de combinaciones de flags hace la tabla inmanejable (> 10 000 filas). Este es el único punto del proyecto donde la lógica duplicada es un riesgo real, y por eso tiene su propio criterio de aceptación.

### 9.5 Contrato de datos: `build/game_content.json`

```json
{
  "content_version": "1.0.0",
  "generated_at": "2026-05-14T09:12:00Z",
  "manifest": { "sha256": "…", "generator": "content.generate@1.0.0" },
  "premise": { "id": "PREMISE_MIASMA", "disease_name": "…", "origin": { "category": "…" } },
  "symptoms": [ … ],
  "sources": [ … ],
  "causes": [ … ],
  "hypotheses": [ … ],
  "zones": [ … ],
  "npcs": [ … ],
  "events": [ … ],
  "missions": [ … ],
  "dialogues": [ … ],
  "endings": [ … ],
  "resources": [ … ],
  "lighting": { "phases": [ … ], "tile_palettes": { "day": "…", "night": "…" } },
  "clock": { "minutes_per_tick": 15, "ticks_per_day": 96, "cycle_days": 5, "total_ticks": 480 },
  "tileset": { "atlas": "res://assets/tiles/kenney_town.png", "tile_size": 16, "map": { "16,16": "grass", … } }
}
```

---

## 10. Modelo de datos

Todos los ficheros JSON del proyecto siguen estas convenciones: `snake_case` en claves, enteros para ticks, strings para identificadores estables (`id` con prefijo de tipo: `PR_`, `ZN_`, `NPC_`, `EV_`, `MS_`, `DL_`, `SYM_`, `SRC_`, `HYP_`, `CAUSE_`, `END_`, `LGT_`, `RES_`, `RUM_`), y timestamps ISO-8601 en UTC.

### 10.1 Placa de premisa

Ver la sección 3.4 para el JSON completo. El esquema pydantic correspondiente valida que **no queden valores `TBD`**.

### 10.2 Síntoma

```json
{
  "id": "SYM_FEVER",
  "label": "Fever",
  "description": "High temperature with chills.",
  "onset": "stage_1",
  "severity": 2,
  "reports": [
    { "npc": "NPC_MARTA", "tick": 40, "dialogue_node": "DL_MARTA_SYM_FEVER" }
  ],
  "possible_causes": ["HYP_CAUSE_A", "HYP_CAUSE_B"]
}
```

### 10.3 Fuente

```json
{
  "id": "SRC_BOTANY",
  "name": "Botany handbook",
  "kind": "book",
  "location": { "zone": "ZN_TABERNA", "object": "OBJ_BOOK_BOTANY" },
  "contains": ["SYM_RASH", "SYM_FEVER"],
  "cost_in_ticks": 1,
  "read_once": true
}
```

### 10.4 Causa e hipótesis

La **causa** es una categoría genérica. El enum `CauseCategory` es deliberadamente agnóstico:

```python
# content/schema.py
class CauseCategory(StrEnum):
    FUNGUS = "fungus"
    BACTERIUM = "bacterium"
    MINERAL = "mineral"
    TOXIN = "toxin"
    CONTAGION = "contagious"
    OTHER = "other"
```

El enum **no se estrecha** a la crisálida ni a la miasma: el motor compara causas estructuralmente y la categoría sólo selecciona qué filas de la tabla de hipótesis son plausibles. Narrowing sería una violación del invariante de agnosticismo de la sección 5.3.

```json
{
  "id": "HYP_CAUSE_A",
  "statement": "Something under the ground explains the rash and fever.",
  "supported_by_symptoms": ["SYM_RASH", "SYM_FEVER"],
  "supported_by_sources": ["SRC_NOTES", "SRC_FIELD"],
  "refuted_by_sources": ["SRC_REGISTRY"],
  "verification": { "method": "field_inspection", "object": "OBJ_MINE_HEAD", "requires_cause_evidence": true },
  "remedy": { "type": "partial", "source_id": "SRC_HERBAL", "flags": ["partial_remedy_administered"] }
}
```

### 10.5 Zona y tiles

```json
{
  "id": "ZN_PLAZA",
  "name": "Plaza Mayor",
  "width": 24,
  "height": 18,
  "tile_size": 16,
  "walkable": [
    [3, 4], [3, 5], [4, 5], [12, 9]
  ],
  "solid": [
    [10, 10, "fountain"], [7, 3, "bench"], [7, 4, "bench"]
  ],
  "exits": [
    { "edge": "east", "target_zone": "ZN_MERCADO", "target_tile": [1, 8] },
    { "edge": "south", "target_zone": "ZN_MINA", "target_tile": [12, 1] }
  ],
  "ambient": {
    "ambient_light": "day",
    "props": [
      { "tile": [10, 10], "kind": "fountain", "blocking": true },
      { "tile": [7, 3], "kind": "bench", "blocking": true }
    ]
  }
}
```

### 10.6 NPC y horario

```json
{
  "id": "NPC_MARTA",
  "name": "Marta",
  "role": "baker",
  "color": "teal",
  "schedule": [
    { "from": "00:00", "to": "05:00", "zone": "ZN_CASA_MARTA", "tile": [4, 6], "activity": "sleeping", "interactable": false },
    { "from": "05:00", "to": "07:00", "zone": "ZN_MERCADO", "tile": [8, 4], "activity": "baking", "interactable": true },
    { "from": "07:00", "to": "13:00", "zone": "ZN_MERCADO", "tile": [11, 5], "activity": "selling_bread", "interactable": true },
    { "from": "13:00", "to": "14:30", "zone": "ZN_PLAZA", "tile": [9, 6], "activity": "eating", "interactable": true },
    { "from": "14:30", "to": "19:00", "zone": "ZN_MERCADO", "tile": [14, 6], "activity": "distributing_ration", "interactable": true },
    { "from": "19:00", "to": "24:00", "zone": "ZN_CASA_MARTA", "tile": [4, 6], "activity": "resting", "interactable": false }
  ],
  "dialogue_root": "DL_MARTA_ROOT",
  "quest_giver": ["MS_MIASMA_MAIN"],
  "traits": { "talkative": true }
}
```

**Nota:** el NPC tiene `traits` sin `trust`. No hay valor numérico de confianza en el modelo de datos: la persuasión es booleana y sus consecuencias se derivan de flags (sección 3.3).

### 10.7 Evento

```json
{
  "id": "EV_MINE_CLOSURE",
  "name": "The mine head is sealed for precaution",
  "activation": { "day": 3, "time": "18:00" },
  "conditions": { "requires_flags": [], "requires_missions_done": [] },
  "effects": {
    "sets_flags": { "mine_closed": true },
    "closes_zones": ["ZN_MINA"],
    "relocates_npcs": [
      { "npc": "NPC_OMAR", "zone": "ZN_PLAZA", "tile": [11, 6] }
    ],
    "opens_dialogue": { "NPC_OMAR": "DL_OMAR_CLOSED_MINE" }
  },
  "rumors": ["RUM_MINE_CLOSURE_01", "RUM_MINE_CLOSURE_02"],
  "announce_toast": "The mine head has been sealed as a precaution."
}
```

### 10.8 Misión

```json
{
  "id": "MS_MIASMA_MAIN",
  "title": "Find out what is making the village ill",
  "giver_npc": "NPC_MARTA",
  "kind": "main",
  "steps": [
    {
      "id": "step_1",
      "objective": "Ask the neighbours about their symptoms",
      "requires_flags": [],
      "sets_flags": { "asked_neighbours": true },
      "complete_when": { "event": "talked_to", "npc": "NPC_MARTA" },
      "on_complete": { "advance_to": "step_2", "dialogue": "DL_MARTA_AFTER_ASK" }
    },
    {
      "id": "step_2",
      "objective": "Consult the botany handbook and the herbal",
      "requires_flags": ["asked_neighbours"],
      "sets_flags": { "sources_consulted": true },
      "complete_when": { "event": "source_consulted", "sources": ["SRC_BOTANY", "SRC_HERBAL"] },
      "on_complete": { "advance_to": "step_3", "dialogue": "DL_MARTA_AFTER_SOURCES" }
    },
    {
      "id": "step_3",
      "objective": "Form a hypothesis in the notebook",
      "requires_flags": ["sources_consulted"],
      "sets_flags": { "hypothesis_formed": true, "suspects:cause_underground": true },
      "complete_when": { "event": "hypothesis_formed" },
      "on_complete": { "advance_to": "step_4", "dialogue": "DL_MARTA_AFTER_HYPOTHESIS" }
    },
    {
      "id": "step_4",
      "objective": "Verify the hypothesis at the suspected source",
      "requires_flags": ["hypothesis_formed"],
      "sets_flags": { "hypothesis_verified": true, "knows:cause_underground": true },
      "complete_when": { "event": "hypothesis_verified", "hypothesis": "HYP_CAUSE_A" },
      "on_complete": { "advance_to": "step_5", "dialogue": "DL_MARTA_AFTER_VERIFY" }
    },
    {
      "id": "step_5",
      "objective": "Convince the other specialist to act on it",
      "requires_flags": ["hypothesis_verified"],
      "sets_flags": { "specialist_1_persuaded": true },
      "complete_when": { "event": "persuaded", "specialist": "SPEC_1" },
      "on_complete": { "advance_to": "step_6", "dialogue": "DL_SPEC_1_AFTER" }
    },
    {
      "id": "step_6",
      "objective": "Administer the remedy before 00:00 on day 4",
      "requires_flags": ["specialist_1_persuaded"],
      "sets_flags": { "cure_administered": true },
      "complete_when": { "event": "remedy_administered" },
      "on_complete": { "finish": true }
    }
  ],
  "deadline_tick": 288,
  "on_expire": { "sets_flags": { "cure_administered": false, "mission_expired": true } },
  "prerequisites": [],
  "rewards": { "flags": ["knows_truth"], "endings_hint": "END_VACCINE" }
}
```

**Nota sobre `step_3` y `step_4`:** `suspects:cause_underground` y `knows:cause_underground` conviven en la misma misión. El paso 3 levanta la sospecha; el paso 4 levanta la confirmación. El primero **no se retira** cuando el segundo aparece: es la traza de que el jugador Pensó antes de probar. El panel de conocimiento muestra sólo `knows:` en "Confirmado" y sólo `suspects:` sin `knows:` en "Sin confirmar" (sección 3.5).

### 10.9 Diálogo

```json
{
  "id": "DL_MARTA_ROOT",
  "npc": "NPC_MARTA",
  "nodes": [
    {
      "id": "root",
      "text_by_activity": {
        "selling_bread": "There is barely enough flour for today.",
        "distributing_ration": "Come back later, I am counting every loaf.",
        "default": "..."
      },
      "options": [
        {
          "id": "ask_symptoms",
          "text": "What symptoms are you seeing in the village?",
          "requires": { "flags": [], "activity": ["baking", "selling_bread", "distributing_ration"] },
          "sets_flags": { "heard_symptoms_marta": true },
          "records_symptoms": ["SYM_FEVER"],
          "next": "symptoms"
        },
        {
          "id": "ask_previous",
          "text": "Did this happen in earlier years?",
          "requires": { "flags": [] },
          "sets_flags": { "asked_previous_years": true },
          "next": "previous"
        },
        {
          "id": "leave",
          "text": "See you around.",
          "next": null
        }
      ]
    },
    {
      "id": "symptoms",
      "text": "My boy has a fever and a rash on his arms. It started a week ago.",
      "options": [{ "id": "ok", "text": "Thank you. I will look into it.", "next": null }]
    },
    {
      "id": "previous",
      "text": "Once, years back. One household only. Nobody said anything.",
      "options": [{ "id": "ok", "text": "Thanks.", "next": null }]
    }
  ]
}
```

### 10.10 Decisión del jugador

Una "decisión" es una elección irreversible y relevante para el mundo. Se registra con tick para trazabilidad.

```json
{
  "decision_id": "DEC_ADMINISTER_REMEDY",
  "tick": 251,
  "day": 3,
  "time": "13:45",
  "kind": "administer_remedy",
  "payload": { "hypothesis": "HYP_CAUSE_A", "remedy": "partial" },
  "sets_flags": ["partial_remedy_administered"],
  "source": { "npc": "NPC_MARTA", "dialogue_node": "administer" }
}
```

**Las decisiones de persuasión son del mismo tipo**, con un `kind` y un `payload` propios:

```json
{
  "decision_id": "DEC_PERSUADE_SPEC_1",
  "tick": 233,
  "day": 3,
  "time": "04:15",
  "kind": "persuade",
  "payload": {
    "specialist": "SPEC_1",
    "evidence": "OBJ_SAMPLE_BLOOD",
    "moral_choice": "threaten"
  },
  "sets_flags": ["specialist_1_persuaded", "persuaded_spec_1_by_threaten"]
}
```

El campo `moral_choice` toma uno de cuatro valores: `lie`, `promise`, `threaten`, `truth`. El `sets_flags` derivado del valor permite que el contenido distinga **cómo** se convenció a cada especialista, sin introducir ninguna métrica numérica.

En el save file las decisiones se almacenan como lista, no como mapa, para preservar el orden temporal:

```json
{ "decision_id": "DEC_ADMINISTER_REMEDY", "tick": 251, "kind": "administer_remedy", "payload": { "hypothesis": "HYP_CAUSE_A", "remedy": "partial" } }
```

### 10.11 Recurso (`ResourceSpec`)

El modelo ya existe en `content/schema.py`. Es la especificación de una provisión del pueblo:

```python
# content/schema.py
class ResourceSpec(StrictModel):
    """A provision of the town that the player spends by acting."""

    id: str
    label: str
    initial: int
    per_action: int
    critical_at: int
```

Y su instancia en `content/base/resources.json`:

```json
[
  {
    "id": "RES_FOOD",
    "label": "Food",
    "initial": 40,
    "per_action": 1,
    "critical_at": 10
  },
  {
    "id": "RES_MEDICINE",
    "label": "Medicine",
    "initial": 12,
    "per_action": 2,
    "critical_at": 4
  },
  {
    "id": "RES_SAMPLE",
    "label": "Sample material",
    "initial": 4,
    "per_action": 1,
    "critical_at": 1
  }
]
```

| Campo | Regla |
|-------|-------|
| `id` | Identificador estable con prefijo `RES_` |
| `label` | Nombre visible |
| `initial` | Existencias con las que arranca el ciclo. `>= 0` |
| `per_action` | Coste de **una** acción. Nunca por tick. `>= 0` |
| `critical_at` | Umbral bajo el cual el pueblo sufre. El recurso es crítico cuando la cantidad es **estrictamente menor** que este valor; agotado cuando llega a 0. No puede exceder `initial` |

**Un recurso ausente ≠ agotado.** Si `ResourceSpec` no declara un recurso, el estado no lo rastrea: `is_critical` y `is_depleted` devuelven `False` para él, porque el pueblo nunca lo almacenó. `consume()` deja intactos los recursos no rastreados en lugar de convertirlos en agotados.

### 10.12 Estado del mundo derivado

```python
@dataclass(frozen=True)
class WorldState:
    tick: int
    day: int
    hour: int
    minute: int
    flags: frozenset[str]
    decisions: tuple[Decision, ...]
    resources: ResourceState               # entrada, nunca salida
    npc_states: Mapping[str, NpcState]     # npc_state(npc, tick)
    active_events: tuple[str, ...]          # eventos ya disparados
    missions: Mapping[str, MissionState]
    open_dialogues: Mapping[str, str]       # npc_id -> dialogue node id
    symptoms: tuple[SymptomRecord, ...]      # evidencia recogida
    sources_read: tuple[str, ...]
    hypotheses: Mapping[str, HypothesisState]
    light: LightState                        # fase, rgb, opacidad
    available_endings: tuple[str, ...]
```

Es **inmutable** (`frozen=True`). El tick sólo cambia al invocar `advance()`.

**El vocabulario de flags ya soporta las tres capas.** `core/state.py` deriva los flags de las decisiones:

| Flag | Lo levanta |
|------|------------|
| `decided:<kind>` | cualquier decisión de ese tipo |
| `talked:<target>` | una decisión `talk` sobre ese NPC |
| `examined:<target>` | una decisión `examine` sobre ese objeto |
| `knows:symptom:<id>` | una decisión `report_symptom` |
| `visited:<zone>` | una decisión `move` a esa zona |
| `<explícito>` | la clave `sets_flags` del payload de la decisión |

Una sospecha es un flag explícito con prefijo `suspects:`; confirmarla o refutarla es levantar `knows:` o `refuted:`. **El motor no cambia**: `core/knowledge.py` opera sobre el mismo `frozenset[str]`.

### 10.13 Tabla de estado pre-derivada

`build/state_table.json` se genera en F5 y contiene, para cada tick relevante y cada combinación representativa de flags, el estado serializado. Estructura:

```json
{
  "content_version": "1.0.0",
  "rows": [
    {
      "tick": 137,
      "flags": { "hypothesis_formed": true },
      "npcs": { "NPC_MARTA": { "zone": "ZN_MERCADO", "tile": [14, 6], "activity": "distributing_ration" } },
      "lighting": { "phase_id": "day", "rgb": [0, 0, 0], "opacity": 0.0 }
    }
  ]
}
```

La tabla incluye la iluminación en cada fila: es el mismo contrato de paridad que el resto del estado.

### 10.14 Save file (`user://savegame.json`)

```json
{
  "save_version": 1,
  "content_version": "1.0.0",
  "tick": 137,
  "decisions": [
    { "decision_id": "DEC_MARTA_SYMPTOMS", "tick": 42, "kind": "report_symptom", "payload": { "symptom": "SYM_FEVER" } },
    { "decision_id": "DEC_ADMINISTER_REMEDY", "tick": 251, "kind": "administer_remedy", "payload": { "hypothesis": "HYP_CAUSE_A", "remedy": "partial" } }
  ],
  "resources": { "RES_FOOD": 31, "RES_MEDICINE": 6, "RES_SAMPLE": 3 },
  "player_tile": { "zone": "ZN_MERCADO", "tile": [12, 7] },
  "saved_at": "2026-06-02T18:41:12Z"
}
```

**Sólo 4 campos de verdad**: `tick`, `decisions`, `resources`, `player_tile` (para reposicionar la cámara) y metadatos de versión. Todo lo demás es derivado. Esto reduce el riesgo de save/load inconsistente a prácticamente cero: no hay estado que pueda quedar desincronizado.

### 10.15 Manifiesto de contenido generado

```json
{
  "content_version": "1.0.0",
  "generated_at": "2026-05-14T09:12:00Z",
  "generator_version": "1.0.0",
  "model": "claude-sonnet-4",
  "temperature": 0.7,
  "seed": 20260514,
  "files": [
    { "path": "content/generated/rumors.json", "sha256": "…", "items": 40, "generated_by": "llm" },
    { "path": "content/generated/dialogue_variants.json", "sha256": "…", "items": 30, "generated_by": "llm" },
    { "path": "content/generated/quest_hooks.json", "sha256": "…", "items": 8, "generated_by": "llm" },
    { "path": "content/generated/hypotheses.json", "sha256": "…", "items": 12, "generated_by": "llm" }
  ],
  "prompts": {
    "rumors": { "file": "content/prompts/rumors.txt", "sha256": "…" },
    "dialogue_variants": { "file": "content/prompts/dialogue_variants.txt", "sha256": "…" },
    "quest_hooks": { "file": "content/prompts/quest_hooks.txt", "sha256": "…" },
    "hypotheses": { "file": "content/prompts/hypotheses.txt", "sha256": "…" }
  },
  "base_sha256": "…"
}
```

El `sha256` de cada fichero generado permite (a) detectar que el JSON que consume Godot corresponde al contenido versionado, y (b) diffear regeneraciones.

---

## 11. Estrategia de testing

### 11.1 Principio rector

> **El núcleo Python se testea al 100 %. Godot no se testea unitariamente.**

Godot no tiene ecosistema de tests maduro en GDScript y no lo vamos a introducir (fuera de alcance, ver sección 2.2). La estrategia es: *toda la lógica que puede estar mal se escribe en Python y se testea en Python; Godot se limita a pintar*. Las únicas verificaciones automatizadas de Godot son el `parity_check` (estado e iluminación) y la prueba de humo de la build web.

### 11.2 Niveles de testing

| Nivel | Qué cubre | Herramienta | Objetivo de cobertura | Cuándo corre |
|-----|-----------|-------------|--------------------------|--------------|
| Unitario | Funciones puras: `to_tick`, `to_datetime`, `advance`, `npc_state`, `light_state_at`, `consume`, `supersede` | pytest | `core/` = 100 %, `content/` ≥ 90 % | Cada push (CI) |
| Paramétrico | Aritmética del reloj sobre los 480 ticks; fases de iluminación sobre los 96 ticks; ciclo de 15 días | pytest `parametrize` | 100 % de `core/time.py` y `core/lighting.py` | Cada push |
| Integración de dominio | Eventos, misiones, diálogo, investigación, conocimiento, persuasión, endings sobre un `WorldSim` real con contenido real | pytest | `core/` = 100 % | Cada push |
| Agnosticismo | La misma batería de investigación contra placas sintéticas | pytest `parametrize` | 100 % de `core/investigation.py` | Cada push |
| Propiedades / invariantes | Monotonía del tick, determinismo, idempotencia de `derive`, cobertura de fases, no-negatividad de recursos | pytest + `hypothesis` (opcional) | 20 invariantes | Cada push |
| Contrato de datos | El JSON exportado valida contra el esquema; los IDs referenciados existen; la premisa no tiene `TBD` | pytest + jsonschema | 100 % de validaciones | Cada push |
| Coherencia de la escritura | Ningún JSON de `content/base/` menciona la crisálida, la entidad, la energía ni el diamante como origen | pytest | 100 % | Cada push |
| Paridad Python↔Godot | El estado y la iluminación que Godot usa para pintar == los de Python | `tools/parity_check.py` | 0 discrepancias | Antes de cada release |
| End-to-end manual | Partida completa de 480 ticks sin errores | guion en `docs/WALKTHROUGH.md` | 0 errores de consola | F5, F6 |
| Humo de despliegue | El build web carga y permite moverse 10 casillas | script manual + checklist | funcional | F6 |

### 11.3 Tests de alto valor del motor de tiempo

Estos son los tests que de verdad atrapan bugs en un motor de ticks. Están escritos para ejecutarse tal cual.

```python
# tests/test_time.py
import pytest
from core.time import CYCLE_DAYS, TICKS_PER_DAY, TOTAL_TICKS, to_datetime, to_tick, advance

def test_tick_arithmetic_is_consistent():
    assert TICKS_PER_DAY == 96
    assert TOTAL_TICKS == CYCLE_DAYS * TICKS_PER_DAY == 5 * 96 == 480

@pytest.mark.parametrize("tick", range(TOTAL_TICKS))
def test_tick_roundtrip_is_exact(tick):
    day, hh, mm = to_datetime(tick)
    assert to_tick(day, hh, mm) == tick

def test_tick_0_is_midnight_of_day_1():
    assert to_datetime(0) == (1, 0, 0)

def test_tick_95_is_last_slot_of_day_1():
    assert to_datetime(95) == (1, 23, 45)

def test_tick_96_rolls_over_to_day_2():
    assert to_datetime(96) == (2, 0, 0)

def test_tick_479_is_last_slot_of_day_5():
    assert to_datetime(479) == (5, 23, 45)

def test_closing_tick_is_day_6_midnight():
    assert to_datetime(480) == (6, 0, 0)

def test_advance_is_monotonic():
    t = 0
    for _ in range(50):
        t2 = advance(t)
        assert t2 == t + 1
        t = t2

def test_advance_past_end_raises_instead_of_wrapping():
    with pytest.raises(ClockOverflowError):
        advance(TOTAL_TICKS)      # 480 -> 481, no debe wrapear a 0

def test_deadline_boundary_is_inclusive():
    assert is_past(tick=288, deadline=288) is False   # justo en el deadline aún hay margen
    assert is_past(tick=289, deadline=288) is True

def test_day_rollover_preserves_minute_alignment():
    # 07:00 -> 07:15 -> ... cada tick avanza exactamente 15 minutos
    for tick in range(96):
        _, hh, mm = to_datetime(tick)
        assert (hh * 60 + mm) == tick * 15
```

```python
# tests/test_cycle.py
def test_the_cycle_length_is_data_not_code():
    assert total_ticks(5) == 480
    assert total_ticks(15) == 1440
    assert total_ticks(1) == 96

def test_widening_the_cycle_does_not_change_the_daily_pattern():
    # el tick 28 y el tick 316 (día 4) resuelven al mismo estado
    assert npc_state(MARTA, tick=28) == npc_state(MARTA, tick=316)
    assert phase_at(28) == phase_at(316)
```

### 11.4 Tests de la iluminación

```python
# tests/test_lighting.py
import pytest
from core.lighting import light_state_at, phase_at

@pytest.mark.parametrize("tick,expected_phase", [
    (0, "dawn_early"), (18, "dawn"), (26, "morning"), (38, "day"),
    (66, "afternoon"), (76, "dusk"), (82, "night"), (95, "night"),
])
def test_phase_boundaries(tick, expected_phase):
    assert phase_at(tick) == expected_phase

@pytest.mark.parametrize("tick", range(96))
def test_every_tick_belongs_to_exactly_one_phase(tick):
    phases = LIGHTING_TABLE.phases
    hits = [p for p in phases if p.from_tick <= tick <= p.to_tick]
    assert len(hits) == 1

def test_day_phase_has_no_overlay():
    assert light_state_at(38, LIGHTING_TABLE).opacity == 0.0

@pytest.mark.parametrize("tick", range(96))
def test_light_values_are_in_range(tick):
    st = light_state_at(tick, LIGHTING_TABLE)
    assert 0.0 <= st.opacity <= 1.0
    assert all(0 <= c <= 255 for c in st.rgb)

def test_light_is_deterministic():
    assert light_state_at(137, LIGHTING_TABLE) == light_state_at(137, LIGHTING_TABLE)
```

### 11.5 Tests del modelo epistemológico

```python
# tests/test_knowledge.py
import pytest
from core.knowledge import known_subjects, suspected_subjects, refuted_subjects, supersede

def test_a_suspicion_is_never_removed():
    flags = {"suspects:cause_underground"}
    flags = supersede(flags, "cause_underground")     # confirmada
    assert "suspects:cause_underground" in flags
    assert "knows:cause_underground" in flags

def test_refuting_also_supersedes_without_removing():
    flags = {"suspects:cause_underground"}
    flags = supersede(flags, "cause_underground", confirmed=False)
    assert "suspects:cause_underground" in flags
    assert "refuted:cause_underground" in flags

def test_a_subject_cannot_be_confirmed_and_refuted_at_once():
    flags = {"knows:cause_underground"}
    with pytest.raises(KnowledgeConflictError):
        supersede(flags, "cause_underground", confirmed=False)

def test_the_knowledge_panel_splits_confirmed_from_unconfirmed():
    flags = {
        "knows:cause_underground",
        "suspects:filtration_deliberate",
        "suspects:cause_underground",     # ya confirmada: no aparece en "sin confirmar"
        "refuted:river_water",
    }
    assert set(known_subjects(flags)) == {"cause_underground"}
    assert set(suspected_subjects(flags)) == {"filtration_deliberate"}
    assert set(refuted_subjects(flags)) == {"river_water"}
```

### 11.6 Tests de la investigación (agnosticismo)

```python
# tests/test_investigation.py
import pytest
from core.investigation import derive_hypotheses, verify_hypothesis

@pytest.mark.parametrize("premise_path", ALL_SYNTHETIC_PREMISES)
def test_hypothesis_support_is_derived_not_hardcoded(premise_path):
    premise = load_premise(premise_path)
    state = state_with_symptom(premise, "SYM_SIGNATURE")
    hyps = derive_hypotheses(state)
    supported = [h for h in hyps if h.status == "supported"]
    assert len(supported) >= 1
    assert all("SYM_SIGNATURE" in h.supported_by_symptoms for h in supported)

def test_unknown_symptom_never_becomes_supported():
    state = state_with_symptom(premise, "SYM_NOT_IN_PREMISE")
    hyps = derive_hypotheses(state)
    assert all(h.status != "supported" for h in hyps)

def test_core_has_no_hardcoded_origin_strings():
    src = Path("core").read_text()
    for literal in PREMISE_FORBIDDEN_LITERALS:
        assert literal not in src
```

### 11.7 Tests de la persuasión

```python
# tests/test_persuasion.py
import pytest
from core.persuasion import persuade, accepted_specialists

def test_evidence_without_the_moral_decision_does_not_persuade():
    assert persuade(state, "SPEC_1", evidence="OBJ_SAMPLE", moral_choice=None) is False

def test_the_moral_decision_without_evidence_does_not_persuade():
    assert persuade(state, "SPEC_1", evidence=None, moral_choice="truth") is False

def test_evidence_plus_decision_persuades():
    assert persuade(state, "SPEC_1", evidence="OBJ_SAMPLE", moral_choice="truth") is True
    assert "specialist_1_persuaded" in accepted_specialists(state)

def test_suspicion_is_enough_to_persuade():
    # regla 3.6.2: el final mide acciones, no conocimiento
    state = state_with_flags({"suspects:cause_underground"})
    assert persuade(state, "SPEC_1", evidence="OBJ_SAMPLE", moral_choice="threaten") is True

def test_there_is_no_numeric_trust_anywhere():
    # el modelo de datos no expone ningún valor de confianza
    with pytest.raises(TypeError):
        persuade(state, "SPEC_1", evidence="OBJ_SAMPLE", moral_choice="truth", trust=0.8)
```

### 11.8 Tests de horarios, eventos, endings y determinismo

```python
# tests/test_schedule.py
def test_marta_is_at_market_during_baking_hours():
    st = npc_state(MARTA, tick=to_tick(1, 9, 0))
    assert st.zone == "ZN_MERCADO"
    assert st.activity == "selling_bread"

def test_marta_is_not_interactable_at_night():
    st = npc_state(MARTA, tick=to_tick(1, 23, 0))
    assert st.interactable is False

def test_schedule_blocks_are_contiguous_and_cover_the_whole_day():
    for npc in ALL_NPCS:
        blocks = sorted(npc.schedule, key=lambda s: s.start)
        assert blocks[0].start == 0
        assert blocks[-1].end == 1440
        for a, b in zip(blocks, blocks[1:]):
            assert a.end == b.start        # sin huecos ni solapamientos

def test_dialogue_varies_by_activity():
    d1 = resolve_node(ROOT, state_at(8, 0))
    d2 = resolve_node(ROOT, state_at(16, 0))
    assert d1.text != d2.text
```

```python
# tests/test_events.py
def test_event_fires_exactly_once_at_its_tick():
    sim = WorldSim.load(FIXTURE_CONTENT)
    sim.advance_to(275)
    assert "EV_MINE_CLOSURE" not in sim.state.active_events
    sim.advance_to(276)
    assert "EV_MINE_CLOSURE" in sim.state.active_events
    sim.advance_to(277)
    assert sim.state.active_events.count("EV_MINE_CLOSURE") == 1

def test_event_respects_preconditions():
    # EV_PUBLIC_MEETING sólo se dispara si el jugador no resolvió la misión principal antes
    sim = WorldSim.load(FIXTURE_CONTENT)
    sim.apply(Decision("DEC_ADMINISTER_REMEDY", tick=200))
    sim.advance_to(464)
    assert "EV_PUBLIC_MEETING" not in sim.state.active_events
```

```python
# tests/test_endings.py
@pytest.mark.parametrize("decisions,expected", [
    ([Decision("DEC_CURE_TOTAL", payload={"sets_flags": ["well:sealed", "vaccine:administered"]})], "END_VACCINE"),
    ([Decision("DEC_CURE_TOTAL", payload={"sets_flags": ["well:sealed"]})], "END_CONTAINMENT"),
    ([Decision("DEC_DIVERT_MIASMA", payload={"sets_flags": ["miasma:diverted", "mine:alive"]})], "END_EXTRACTION"),
    ([], "END_SILENCE"),
])
def test_ending_selection(decisions, expected):
    sim = WorldSim.load(FIXTURE_CONTENT)
    for d in decisions:
        sim.apply(d)
    sim.advance_to(TOTAL_TICKS)
    assert sim.state.ending == expected

def test_endings_are_evaluated_by_ascending_priority():
    ids = [e.id for e in sorted(FIXTURE_CONTENT.endings, key=lambda e: e.priority)]
    assert ids == ["END_VACCINE", "END_CONTAINMENT", "END_EXTRACTION", "END_SILENCE"]

def test_acting_on_a_suspicion_can_reach_the_best_ending():
    # regla 3.6.2: el final mide lo que el jugador HACE, no lo que sabe
    sim = WorldSim.load(FIXTURE_CONTENT)
    sim.apply(Decision("DEC_PERSUADE_SPEC_1", payload={"sets_flags": ["suspects:cause_underground", "specialist_1_persuaded"]}))
    sim.apply(Decision("DEC_ADMINISTER_REMEDY", payload={"sets_flags": ["well:sealed", "vaccine:administered"]}))
    sim.advance_to(TOTAL_TICKS)
    assert sim.state.ending == "END_VACCINE"
    assert "knows:cause_underground" not in sim.state.flags

def test_ending_is_terminal_and_does_not_restart_the_cycle():
    sim = WorldSim.load(FIXTURE_CONTENT)
    sim.apply(Decision("DEC_CURE_TOTAL", tick=200))
    sim.advance_to(TOTAL_TICKS)
    assert sim.state.ending == "END_VACCINE"
    assert sim.state.can_advance is False
```

```python
# tests/test_resources.py
def test_waiting_is_free_and_acting_costs():
    spec = ResourceSpec(id="RES_FOOD", label="Food", initial=10, per_action=1, critical_at=3)
    state = initial_state([spec])
    # avanzar el reloj sin actuar no gasta recursos
    after_wait = state
    assert after_wait.amount("RES_FOOD") == 10
    # actuar sí gasta
    assert consume(state, [spec], 1).amount("RES_FOOD") == 9

def test_resources_clamp_to_zero_and_never_go_negative():
    spec = ResourceSpec(id="RES_FOOD", label="Food", initial=1, per_action=2, critical_at=0)
    assert consume(initial_state([spec]), [spec], 5).amount("RES_FOOD") == 0

def test_an_absent_resource_is_not_an_exhausted_one():
    spec = ResourceSpec(id="RES_FOOD", label="Food", initial=10, per_action=1, critical_at=3)
    state = initial_state([spec])
    other = ResourceSpec(id="RES_SAMPLE", label="Sample", initial=4, per_action=1, critical_at=1)
    assert not state.tracks("RES_SAMPLE")
    assert not state.is_depleted(other)
    assert not state.is_critical(other)

def test_an_unaffordable_action_consumes_neither_tick_nor_resources():
    spec = ResourceSpec(id="RES_FOOD", label="Food", initial=0, per_action=1, critical_at=0)
    sim = WorldSim.load(FIXTURE_CONTENT, resources=initial_state([spec]))
    before = sim.state
    with pytest.raises(InsufficientResourcesError):
        sim.advance(Move((3, 4)))
    assert sim.state.tick == before.tick
    assert sim.state.resources.amount("RES_FOOD") == 0
```

```python
# tests/test_determinism.py
def test_same_input_sequence_yields_identical_state():
    actions = [Move((3, 4)), Talk("NPC_MARTA"), Move((4, 4)), Talk("NPC_OMAR")]
    s1 = run(actions)
    s2 = run(actions)
    assert s1 == s2            # dataclasses frozen -> igualdad por valor

def test_state_is_pure_function_of_tick_and_decisions():
    a = derive(tick=137, decisions=())
    b = derive(tick=137, decisions=())
    assert a == b
```

### 11.9 Tests de coherencia de la escritura

```python
# tests/test_premise_coherence.py
FORBIDDEN_IN_CONTENT = ["crisálida", "crisalida", "chrysalis", "entidad", "deidad",
                         "god", "energy source", "diamond chrysalis"]

@pytest.mark.parametrize("path", CONTENT_BASE_FILES)
def test_content_never_mentions_the_real_origin(path):
    text = path.read_text(encoding="utf-8").lower()
    for literal in FORBIDDEN_IN_CONTENT:
        assert literal not in text

@pytest.mark.parametrize("specialist", ALL_SPECIALISTS)
def test_no_specialist_has_a_specialty_that_leads_to_the_mine(specialist):
    assert specialist.field in MEDICAL_FIELDS

def test_no_ending_condition_requires_knowledge_of_the_origin():
    for ending in ALL_ENDINGS:
        for flag in (*ending.requires_flags, *ending.requires_absent_flags):
            assert "chrysalis" not in flag and "entity" not in flag
```

### 11.10 Fixtures

- `tests/fixtures/minimal_world.json`: pueblo mínimo — 1 zona, 2 NPC, 1 evento, 1 misión, 2 endings, 1 placa de premisa. Es lo que usan los tests unitarios (rápido).
- `tests/fixtures/aldermere_full.json`: el contenido real exportado. Lo usan los tests de integración y `parity_check`.
- `tests/fixtures/premises/`: placas sintéticas, una por categoría de origen (`fungus`, `bacterium`, `mineral`, `toxin`, `contagious`, `other`), usadas por los tests de agnosticismo.

Regla: **ningún test debe requerir red, LLM ni Godot**. Los tests que usan contenido generado leen el fichero commiteado, no llaman a la API.

### 11.11 Métricas

| Métrica | Objetivo |
|---------|----------|
| Cobertura `core/` | 100 % |
| Cobertura `content/` | ≥ 90 % |
| Cobertura `tools/` | ≥ 70 % |
| Tests escritos | ≥ 220 |
| Tiempo de `make test` | < 20 s |
| Discrepancias de paridad | 0 |
| Menciones a la crisálida en `content/base/` | 0 |

---

## 12. Riesgos y mitigaciones

| # | Riesgo | Impacto | Probabilidad | Mitigación |
|---|--------|---------|--------------|------------|
| R1 | **Scope creep**: añadir combate, inventario, más zonas, multi-endings extra | Alto | Media-Alta | Sección 2.2 con lista explícita de no-objetivos; regla "cada feature entra sólo si está en la sección 3"; revisión semanal contra el checklist de fases; el no-objetivo "combate" se repite en slides y README |
| R2 | **La premisa queda sin decidir y bloquea F2** | Crítico | Media | P3b y P4 están explícitamente asignadas a F2 como primer entregable; el esquema valida que no queden `TBD`; la parte de la premisa ya decidida (la historia de la crisálida) **no** requiere más decisiones de diseño: lo que falta es el síntoma firma, la progresión y los 3 recursos |
| R3 | **El motor se acopla al origen concreto** | Crítico | Media | Placa de premisa + tablas `symptom -> cause` y `cause -> source`; test de agnosticismo contra placas sintéticas; test de vocabulario que prohíbe literales del origen en `core/` **y** menciones a la crisálida en `content/base/` |
| R4 | **Contenido generado incoherente** (LLM produce texto que contradice el diseño o usa nombres que no existen) | Alto | Alta | Validación pydantic + test de vocabulario permitido; el LLM sólo puede escribir campos de texto libre, nunca IDs ni flags; los prompts llevan **prohibiciones explícitas** (no mencionar crisálida, entidad, energía, diamante); regenerar con caché y revisar diffs; `content.validate` en CI bloquea el merge |
| R5 | **El diagnóstico con IA en runtime resulta caro, lento o no determinista** | Medio-Alta | Media | Modo offline por defecto + toggle; caché por hash de síntomas; timeout de 5 s con fallback al offline; validación de salida; la IA nunca escribe flags |
| R6 | **Determinismo roto** por RNG, orden de iteración sobre dicts o floats | Crítico | Media | Todo `tick` es entero; `datetime` no se usa (sólo aritmética de enteros); orden explícito en todas las listas de decisiones; `random.seed` fijo; test de determinismo que compara estados con `==`; el LLM genera texto, nunca decisiones ni tiempos |
| R7 | **Save/load inconsistente** | Crítico | Baja | Sólo se guarda `{tick, decisions, resources, player_tile}`; `content_version` en el save, y si no coincide, el save se marca incompatible y se rechaza con mensaje claro; test de round-trip |
| R8 | **Godot↔JSON desincronizado** | Alto | Media | El JSON exportado lleva `sha256` y `content_version`; el juego muestra su versión en el HUD; CI regenera y falla si el diff no está vacío; `parity_check` en release |
| R9 | **"No se ve la IA en la demo"** | Alto | Media-Alta | Sección 11 completa en el README + `docs/PROMPTS.md`; comando `make regenerate`; commit de diff generado visible; y el diagnóstico en runtime con toggle como demostración visible del proceso de IA |
| R10 | **`gh` no instalado** | Medio | Alta (ya es el caso) | Instalar en F0 como primera tarea: `winget install GitHub.cli`; verificar con `gh --version`; si falla, crear el repo desde la web y usar un PAT |
| R11 | **Assets de arte**: no encontrar tiles adecuados o licencia incompatible | Medio | Media | Usar exclusivamente Kenney/LPC CC0 y Google Fonts OFL; verificar la licencia antes de commitear; fallback: tilesets de OpenGameArt CC0; documentar atribución en el README |
| R12 | **No llegar a tiempo** (6 fases, 46-64 días estimados) | Crítico | Media-Alta | Prioridad por fases con criterios de aceptación verificables: si hay que recortar, se recorta de F4/F5 (contenido secundario y polish), nunca del núcleo ni de los entregables; fecha de corte propia: **F0-F1 cerradas el día 10**, **F2-F3 el día 24**, **F4-F5 el día 38**, **F6 el día 44**; el walkthrough de una partida corta ya permite entregar un demo jugable aunque falte polish |
| R13 | **Exportación web de Godot falla o va lenta** | Medio | Media | Probar la exportación web en F3 (no en F6); si falla por tamaño, reducir resolución de ventana y desactivar sombras; si el teclado no funciona, añadir D-pad on-screen; plan B: binario de Windows en GitHub Releases + vídeo |
| R14 | **Godot 4.6 no instalado o cambia de API** | Medio | Baja | Verificar la instalación en F0; `JSON.parse_string` + `FileAccess` son APIs estables de Godot 4; documentar la versión exacta en el README |
| R15 | **Idioma del proyecto** (inglés por defecto vs. español) | Bajo | Media | Se asume inglés por defecto (contenido, README, slides); si P6 decide español, el cambio es de copy, no de arquitectura; se documenta en `docs/DESIGN.md` |
| R16 | **Scope del contenido**: 11 NPC (7 villagers + 4 especialistas) y ~80 nodos de diálogo es demasiado para el tiempo | **Alto** | **Alta** | Con 5 días el contenido es ~5× el de la revisión anterior: ~80 nodos de diálogo, ~40 eventos y ~8 misiones. El esquema soporta N NPC y N nodos. Mitigación concreta: (a) el bucle de persuasión **reutiliza** los nodos de diálogo existentes conramas alternativas, en vez de duplicar árboles; (b) los 4 especialistas comparten estructura, sólo cambian su campo, su secreto, su evidencia y su precio; (c) si el tiempo aprieta, el número de missions secundarias baja de 4 a 2 y el de eventos de 4 a 3, sin tocar el bucle principal |
| R17 | **Sobre-ingeniería**: 6 fases, muchos ficheros, pipeline de LLM | Medio | Media | Cada módulo de la sección 9.3 es de < 250 líneas; el pipeline de LLM es un solo fichero; si el tiempo aprieta, F2 se reduce a contenido 100 % humano documentado y el diagnóstico con IA en runtime se desactiva (queda el modo offline) |
| R18 | **La iluminación no se nota o distrae** | Medio | Media | Overlay de opacidad acotada (< 0.6) salvo la noche; verificación con capturas comparativas en F3 y F5; el HUD muestra la fase para que el cambio sea evidente en el vídeo |
| R19 | **El doble verbo (investigar + convencer) se solapa o confunde** | Medio | Media | Los dos bucles están **separados en la UI**: la libreta es "investigar", el panel de especialistas es "convencer". Cada especialista expone una puerta con dos requisitos (evidencia + decisión), y el jugador nunca tiene que adivinar cuál de los dos falta: la interfaz muestra el requisito pendiente |
| R20 | **Los finales no se sienten distintos** | Medio | Media | Cada final se diferencia por la **acción** que habilita y por lo que **deja sin resolver** (sección 3.6.1). El walkthrough documenta al menos dos finales alcanzados por caminos opuestos, y el texto de cierre nombra explícitamente lo que el jugador dejó sin hacer |
| R21 | **La presión de recursos no se nota** | Medio | Media | El HUD muestra las barras de recursos siempre; los costes por acción son visibles en el coste de cada opción de diálogo; cuando un recurso entra en crisis, el pueblo cambia de diálogo y las misiones que lo requieren se cierran |

---

## 13. Cómo se ve la IA en el proyecto (para el evaluador)

Esta sección es la que se lee en la defensa. Debe quedar inequívoca: **la IA es una pieza de primera clase del proceso de desarrollo y del producto**, no un adorno.

### 13.1 Dónde entra la IA

| Punto de uso | Qué genera el LLM | Qué NO genera el LLM | Cuándo corre |
|--------------|---------------------|-----------------------|-------------|
| **Rumores del pueblo** | ~40 rumores textuales, cada uno con su ID estable, su foco (plaza/mercado/puesto/enfermería) y su nivel de veracidad | IDs, ticks, flags, condiciones, cualquier mención a la crisálida o la energía | Build-time (`make regenerate`) |
| **Variantes de diálogo** | ~30 reformulaciones de líneas de diálogo de NPC, para que repetir una conversación no sea idéntico | La estructura del árbol de diálogo, las condiciones | Build-time |
| **Hooks de misiones secundarias** | Texto de 8 misiones secundarias y sus condiciones narrativas | Los pasos, deadlines, flags y referencias a NPC | Build-time |
| **Propuestas de hipótesis** | Para cada conjunto de síntomas, una lista ordenada de causas candidatas con su razonamiento | Si la hipótesis es correcta; los flags; el desenlace | **Build-time (offline, default) y runtime (modo live, opcional)** |
| **Textos de los desenlaces** | Párrafos de cierre por cada uno de los 4 desenlaces, con tono coherente con el mundo | El ID del desenlace ni su condición | Build-time |
| **Documentación** | Borrador de README, notas de arquitectura, esquema de slides | Decisiones técnicas | Build-time |

### 13.2 Qué NO hace la IA (y por qué es importante decirlo)

- **No decide el estado del mundo.** Ningún tick, ningún flag, ningún deadline lo genera una LLM.
- **No decide la verdad.** Una hipótesis live es una **propuesta**; sólo la tabla `symptom -> cause` del contenido, validada por el esquema, determina si una hipótesis está soportada.
- **No conoce la verdad del mundo.** El LLM **tampoco** sabe qué hay bajo la mina: la crisálida no está en los prompts, ni en los datos base, ni en el manifiesto. La IA no puede revelar un secreto que el contenido no contiene.
- **No genera el código del motor.** El núcleo es código escrito y revisado por una persona, con tests.
- **No puede introducir un bug de lógica.** La salida del LLM pasa por pydantic antes de tocar el repo; si no valida, la pipeline falla. En runtime, si no valida, se cae al modo offline.
- **No corre en runtime salvo en el diagnóstico opcional.** El resto del contenido está pregenerado: coste de ejecución del juego = 0, latencia = 0, el juego funciona sin conexión.

### 13.3 Reproducibilidad: el argumento fuerte

```
$ make regenerate
  → ejecuta content/generate.py con el prompt versionado, model, seed y temperature registrados
  → escribe content/generated/*.json + manifest.json con sha256 por fichero
  → git diff muestra exactamente qué cambió
```

- Los prompts están **en el repositorio** (`content/prompts/*.txt`), versionados y con su sha256.
- El `manifest.json` registra modelo, seed, temperature, fecha y hash de cada salida.
- La caché en `.cache/llm/` hace que regenerar sin cambios no cueste dinero ni produzca un diff espurio.
- Con el mismo `seed` y la misma versión de prompt, la salida es idéntica (test de hash en CI).
- **Consecuencia defendible:** el contenido generado es un artefacto del repositorio, tan versionado y auditable como el código. Cambiarlo es un `git diff` revisable, no un misterio.

### 13.4 Validación automatizada del contenido generado

```
$ python -m content.validate
  ✔ 1 placa de premisa (0 valores TBD), 4 zonas, 11 NPC, 4 eventos, 8 misiones
  ✔ 80 nodos de diálogo, 4 endings, 7 fases de iluminación, 3 recursos
  ✔ 0 referencias rotas (npc→dialogue, mission→npc, event→zone, symptom→source)
  ✔ 0 horarios con huecos ni solapamientos
  ✔ 0 deadlines anteriores a su misión
  ✔ 7 fases de iluminación cubren los 96 ticks sin huecos
  ✔ 0 menciones a la crisálida, la entidad o la energía en el contenido
  ✔ vocabulario dentro del diseño (sin términos de combate/magia)
```

Esto se ejecuta en CI en cada push. Es la prueba objetiva de que la IA no puede degradar el sistema: su salida no es confiable por defecto, está validada por un esquema y bloqueada en el merge si no encaja.

### 13.5 Por qué esto califica como "Desarrollo con IA"

| Criterio de un desarrollo con IA | Cómo se cumple aquí |
|------------------------------------|-------------------|
| Uso de IA como herramienta del proceso, no como adorno | La IA genera contenido sustancial (rumores, diálogo, misiones, finales) y, en modo live, propone hipótesis en runtime |
| Reproducibilidad | Prompts, modelo, seed y hashes versionados; salida commiteada; regenerable |
| Verificabilidad | Esquema pydantic + jsonschema + tests; salida inválida bloqueada en CI; la IA en runtime no puede escribir flags |
| Control humano | Las decisiones estructurales (premise, IDs, flags, deadlines, condiciones) las toma una persona; la IA propone texto y candidatas |
| Coste operativo asumido | Build-time: céntimos, cacheado. Runtime: acotado al diagnóstico, con modo offline por defecto y toggle |
| Ingeniería alrededor de la IA | Pipeline propio, caché, versionado de artefactos, comparador de regeneraciones, proxy local para no exponer la API key |
| Trabajo de seguimiento humano | Revisión manual de los rumores, los diálogos y las propuestas de hipótesis antes de mergear |

### 13.6 Demostración en la defensa (3 minutos)

1. `make regenerate` en terminal → se ve el pipeline, la llamada al modelo, el fichero escrito.
2. `git diff` → se ve el contenido generado cambiando (con `--only rumors --nondeterministic`).
3. `pytest tests/test_content_consistency.py -v` → se ve la validación rechazando un caso roto.
4. `cat content/generated/manifest.json` → modelo, seed, hashes, prompts.
5. En el juego: se registra un síntoma hablando con un vecino, se abre la libreta, se formula la hipótesis y el LLM propone candidatas con su razonamiento (modo live) o se leen las pregeneradas (modo offline).
6. Se abre el **panel de conocimiento**: la misma sospecha aparece bajo "Sin confirmar", y tras verificarla pasa a "Confirmado" sin desaparecer de la traza.
7. Se muestra el cambio de iluminación del mismo lugar a tres horas distintas.

---

## 14. Decisiones tomadas y preguntas abiertas

### 14.1 Decisiones ya tomadas (no se reabren)

1. **Concepto**: RPG top-down por tiles, un solo personaje, sin combate, centrado en investigación, persuasión y NPC con diálogo.
2. **Premisa**: una miasma venenosa filtrada desde una mina de diamantes cerrada asola un pueblo minero africano (Angola o Botswana, 1900-1920, colonial). El yacimiento son los fragmentos desprendidos de una gigantesca crisálida de diamante que contiene una entidad dormida; la perforación filtró la miasma; la compañía la desvía hacia el pueblo en secreto para que especialistas médicos consigan una cura. El jugador es un virólogo atraído por una carta falsa sobre un parásito en el río. **El jugador nunca descubre el origen.**
3. **Bucle de juego**: investigar **y** convencer. Investigar: NPC → síntomas → contrastar con fuentes → formular hipótesis → verificar → actuar. Convencer: obtener evidencia concreta + una decisión moral binaria (mentir / prometer / amenazar / decir la verdad) por especialista. Sin sistema numérico de confianza.
4. **Modelo epistemológico**: tres capas (sabido / en duda / nunca sabido) sobre dos tipos de flag, `knows:<subject>` y `suspects:<subject>`, más `refuted:<subject>`. Las sospechas **no se retiran**: se superseden. El motor no necesita cambios.
5. **Agnosticismo del motor**: el origen concreto no aparece en el motor; el `Cause.category` sigue siendo un enum genérico (fungus/bacterium/mineral/toxin/contagious/other).
6. **Mundo**: pueblo pequeño con 4 zonas (plaza, mercado, puesto de mina, enfermería), ampliables sin tocar código.
7. **Mecánica central**: ciclo de **5 días = 480 ticks**, tick de 15 minutos, 96 ticks/día. Toda acción válida consume 1 tick. La longitud del ciclo es **dato**: `CYCLE_DAYS` en `core/time.py`; 15 días (1440 ticks) es una línea.
8. **Recursos**: las provisiones se gastan **por acción**, nunca por tick. Esperar es gratis. Se clavan a 0, nunca negativo. Un recurso ausente ≠ agotado.
9. **Fin de partida**: la partida termina en el desenlace alcanzado. No hay reinicio del ciclo; el fracaso es un desenlace más.
10. **Motor**: Godot 4.6-stable con GDScript.
11. **Núcleo del mundo en Python puro** (3.14), sin dependencia de Godot, testeado con pytest al 100 %.
12. **Puente Python↔Godot**: Python exporta un JSON; Godot lo lee con `JSON.parse_string` + `FileAccess`.
13. **Estado derivado**: `WorldState = f(tick, playerDecisions, resources)`. El save guarda `tick` + decisiones + recursos + posición.
14. **IA en build-time** para el contenido narrativo, con salida versionada, prompts en el repo y coste de runtime 0.
15. **IA en runtime acotada** al diagnóstico de hipótesis, con modo offline por defecto y toggle (**pendiente de confirmación, P5**).
16. **Stack de tooling**: Python 3.14 + pytest + pydantic + uv; Node 24 disponible; `gh` a instalar en F0.
17. **Sin combate, sin multiplayer, sin 3D, sin gestión de infección ni panic social, sin inventario complejo.**
18. **Iluminación día/noche** por paletas de tiles + overlay de tinte, con tabla de fases horarias derivada en Python y exportada al JSON.
19. **Fases**: 6 fases (F0-F6) con criterios de aceptación verificables.
20. **Despliegue**: export web HTML5 a GitHub Pages como URL principal; binario nativo en GitHub Releases como secundario.
21. **4 desenlaces finales**, evaluados por prioridad ascendente y derivados de acciones: `END_VACCINE`, `END_CONTAINMENT`, `END_EXTRACTION`, `END_SILENCE` (**nombres y condiciones en borrador, pendientes del autor**).
22. **Regla del final**: el final mide lo que el jugador **hace** con lo que **cree saber**. Actuar por sospecha permite alcanzar el mejor final.
23. **Proyecto sin login**: el campo de credenciales de prueba del formulario se rellena "N/A" y se explica en el README.

### 14.1 bis Las 25 decisiones de la premisa (referencia)

Estas decisiones están tomadas y **no se reabren**. Vienen de `PREMISE-SHEET.md` § 2 y son la fuente de verdad de la premisa. Se reproducen aquí para que el documento sea autosuficiente y para que cualquier cambio futuro se contraste contra ellas.

| # | Decisión | Valor |
|---|----------|-------|
| D1 | Era | 1900-1920, colonial |
| D2 | Lugar | Un pueblo pequeño de Angola o Botsuana |
| D3 | La amenaza | Una miasma filtrada desde una crisálida de diamante que contiene una deidad dormida |
| D4 | La forma moral | El yacimiento es a la vez la mayor fuente de energía jamás encontrada y la semilla de una catástrofe global. **Si la energía se puede extraer, se desconoce** |
| D5 | El antagonista | La compañía minera, actuando desde un cálculo racional de coste-beneficio, no por maldad |
| D6 | La trampa | Cuatro especialistas médicos atraídos con un pretexto falso (la carta de un colega sobre un parásito) y luego retenidos en el pueblo |
| D7 | El protagonista | Un virólogo que busca un perfil de parásito concreto |
| D8 | El verbo del jugador | Investigar **y** convencer a los otros especialistas; colaborar en misiones con deadline |
| D9 | La presión | El cierre de la mina trae desempleo, el aislamiento trae escasez, y la comida escasea cada día |
| D10 | El ciclo | Cinco días, 480 ticks, con los recursos como reloj real. Ampliar a quince días es una línea en `core/time.py` |
| D11 | Los recursos | Las provisiones se gastan por acción, nunca por tick. Esperar es gratis |
| D12 | El tono | Thriller científico, oscuro |
| D13 | La cura | Hecha con partes de órganos infectados por la peste más sangre contaminada de una lista de enfermedades concretas. Funciona engañando a la peste para que crea que el paciente ya está infectado. El coste: para evitar la peste hay que enfermar |
| D14 | Los especialistas | **Los cuatro son médicos**: medicina, epidemiología y campos afines. Nada de geología ni ingeniería de minas: esas especialidades preguntarían inevitablemente qué se está perforando, y la compañía no los traería jamás. Les traen para resolver la peste, no para explicar la mina |
| D15 | La persuasión | Evidencia concreta más una decisión moral por especialista. Sin sistema numérico de confianza |
| D16 | El cuerpo del jugador | El jugador puede infectarse a propósito para obtener la muestra que da la vacuna, y cuesta recursos reales |
| D17 | La sospecha | El jugador puede sospechar cosas falsas. Actuar sobre una sospecha equivocada tiene consecuencias |
| D18 | La confirmación | Toda sospecha tiene una forma concreta de confirmarse o refutarse con evidencia. El flag pasa de `suspects:` a `knows:` |
| D19 | La verdad | Repartida entre varios especialistas, ninguno completo. La verdad final es inalcanzable por diseño |
| D20 | La prioridad de los finales | Fija. Gana el mejor final cuyas condiciones se cumplen, evaluado por prioridad ascendente |
| D21 | El conocimiento del jugador | El jugador ve un panel partido en hechos confirmados y sospechas sin confirmar, marcados como tales |
| D22 | El objetivo de la compañía | Los especialistas deben producir una cura o una vacuna para que la perforación pueda reanudarse sin el peligro de la miasma. Necesitan experiencia médica para neutralizar la miasma, no para explicarla |
| D23 | La crisálida no se sabe explotable | Nadie ha entrado dentro. La compañía tiene una hipótesis, y la miasma hay que despejarla antes de poder probar la hipótesis. Por eso traen especialistas médicos: necesitan la enfermedad resuelta, no la mina explicada |
| D24 | La crisálida es una caja de Pandora | Las consecuencias de abrirla se desconocen. Podría despertar a la entidad, y la entidad duerme precisamente porque la humanidad que debía equilibrar prosperó más allá de lo que podría corregir |
| D25 | La pregunta moral | El juego hace una pregunta: **¿proteger a las personas que tienes delante ahora, o el mundo que no ves después?** "Resolver" la situación significa que nadie muere por decisión del jugador. Ningún final es el bueno |

### 14.2 Preguntas abiertas / decisiones pendientes del usuario

| # | Pregunta | Estado | Impacto si se decide distinto | Fase en que hay que resolverla |
|---|----------|--------|---------------------------------|------------------------------|
| **P1** | **Nombre del pueblo y título del juego.** "Aldermere" es provisional. | **ABIERTO** | Afecta al repo (`bs-final`), al nombre del proyecto Godot, al README y a las slides. El nombre del pueblo y el título son **dos decisiones distintas**: el título puede no incluir el nombre del pueblo. | **F0** (antes de crear el repo) |
| **P2** | **Tono visual exacto**: pixel art con assets públicos (Kenney/LPC) vs. pixel art propio. | **ABIERTO** | Determina el atlas, las paletas día/noche, el coste de arte y el tiempo de F3. | **F2** (definir la paleta) / **F3** (integrar) |
| **P3** | **PREMISA — estructura general.** | **CERRADO en su estructura** | La estructura ya no es una decisión: origen = crisálida de diamante con entidad dormida + miasma filtrada; antagónista = compañía minera con cálculo racional; trampa = 4 especialistas médicos atraídos por una carta falsa; protagonista = virólogo; el jugador nunca conoce el origen. **Lo que queda de P3 es de otra categoría y se ha dividido en P3b (síntoma, progresión, recursos) y P8 (los 4 especialistas) y P9 (los 4 finales).** | — |
| **P3b** | **PREMISA — el detalle clínico y material**: nombre de la enfermedad, **síntoma firma** (uno que un vecino pueda describir en una frase y el jugador pueda confirmar mirando), **progresión en 4 etapas**, modo de transmisión, fuente de la cura parcial, fuente de la cura total y el actor responsable con su matiz. | **ABIERTO** | Determina `premise.json`, `symptoms.json`, `hypotheses.json` y el alcance de los finales. **Bloquea el resto de F2.** | **F2** (primer entregable) |
| **P4** | **Quién es el protagonista exactamente**: un virólogo foráneo (ya fijado como Occupation) — queda por decidir su nombre, su procedencia y su tono de voz. | **PARCIALMENTE CERRADO** | Determina el diálogo del jugador, el punto de partida y el tono. El perfil ya está cerrado; sólo falta el nombre. | **F2** (junto con P3b) |
| **P5** | **IA en runtime para el diagnóstico**: ¿se activa? ¿con toggle y modo offline por defecto? ¿Se expone un proxy local? | **ABIERTO — sigue en abierto, y por una razón concreta** | Determinará si el feature central de "Desarrollo con IA" es visible en la demo, y añade coste, latencia y un componente de servidor local. El modo offline funciona en cualquier caso. **Por qué sigue abierto:** (a) depende de que el jugador tenga una API key y una red, cosa que no se puede garantizar en la sala de defensa, así que la demo tiene que funcionar sin ella; (b) la latencia de 1-5 s rompe la sensación de inmediatez del bucle de investigación, que es el verbo central del juego; (c) el modo offline por defecto ya entrega el 90 % del valor ("la IA genera el contenido") y el live sólo añade visibilidad del proceso; (d) mantiene la arquitetura simple: sin `tools/serve.py` no hay proceso local, ni clave en la máquina del revisor, ni fallo de red que romper la demo. **Recomendación: sí, con toggle y offline por defecto**, implementado en F5 detrás de un flag que se pueda desactivar en un commit si el tiempo aprieta. | **F5** (implementación) |
| **P6** | **Idioma del proyecto**: título en español o inglés, e idioma de los textos del juego (diálogos, UI, slides, README). | **ABIERTO** | Si se elige español, hay que revisar las copies, la defensa y los textos generados. La arquitectura no cambia. Por defecto se asume inglés para el contenido del juego y español para PLAN.md. | **F2** (textos base) / **F6** (README y slides) |
| **P7** | **Volumen del contenido**: cuántos NPCs, cuántas misiones secundarias, y si hay sistema de inventario/objetos o no. | **PARCIALMENTE CERRADO** | El plan asume 11 NPC (7 villagers + 4 especialistas), 4 secundarias, 2 de exploración, 1 de la carta, ~80 nodos de diálogo, ~40 eventos y ~8 misiones. **El inventario sigue fuera** salvo que se decida incluirlo: en ese caso se limita a los objetos-llave booleanos. El volumen de contenido es el riesgo R16. | **F2** (volumen del contenido) |
| **P8** | **Los 4 especialistas**: de cada uno, el campo, la verdad parcial que sabe, la evidencia concreta que exige, la decisión moral binaria que impone y el precio que pide. | **ABIERTO** | Es el contenido del segundo verbo del juego. Sin esto no hay bucle de persuasión jugable, y los finales dependen de a quién se convenció. | **F2** (junto con P3b) |
| **P9** | **Los 4 finales**: nombres, textos y **condiciones exactas**. | **ABIERTO** | Define la tabla de endings y el walkthrough. La *forma* ya está fijada (sección 3.6.3); el borrador actual es sólo la forma. | **F2** (tabla) / **F5** (implementación) |
| **P10** | **Laregions y nombres del pueblo**: los 4 zonas y los nombres de los 7 villagers. | **ABIERTO** | Determinista `zones.json` y `npcs.json`. No bloquea la arquitectura. | **F2** |

### 14.3 Bandera de riesgo residual

El único punto que puede obligar a replantear es el **despliegue web** (sección 15). Está comprobado en F3 con una prueba de humo de 15 minutos. Si en esa prueba la export web no es jugable, se activa el plan B y se documenta honestamente en el README: "Este proyecto se distribuye como binario nativo por la Release de GitHub; la captura de pantalla y el vídeo del TFM demuestran su funcionamiento". El resto del plan no depende de esa decisión.

La segunda bandera es **P3b**: si el usuario no resuelve el síntoma firma, la progresión y los recursos antes de F2, la placa queda con valores `TBD` y `content.validate` falla. El plan no avanza con una premisa a medias. **La historia, en cambio, ya está resuelta** y no bloquea nada: la parte que queda (síntoma, progresión, recursos, especialistas, finales) es relleno de contenido, no diseño de estructura.

La tercera bandera es **R16**: el volumen de contenido con 5 días es ~5× el de la revisión anterior. Si el tiempo aprieta, el recorte es de contenido secundario (misiones y eventos), nunca del bucle principal ni de la estructura de los finales.

---

## 15. Plan de slides y vídeo

### 15.1 Estructura de las slides (15 diapositivas)

| # | Título | Contenido | Tiempo oral estimado |
|---|--------|-----------|----------------------|
| 1 | **Aldermere — The Wells of Aldermere** | Título, autor, una imagen del juego, tagline: "Cinco días. Una miasma. Cuatro especialistas. Ninguna respuesta." | 15 s |
| 2 | **El problema** | Los RPG de exploración son estáticos. "¿Y si el mundo reacciona a tus decisiones?" | 30 s |
| 3 | **El concepto** | Un RPG top-down sin combate en un pueblo minero colonial: una miasma venenosa, cuatro especialistas médicos atrapados, y un jugador que sólo tiene cinco días para decidir | 30 s |
| 4 | **La mecánica central: el tick de 15 minutos** | Diagrama: cada acción = 15 min. 96 ticks/día, 5 días = 480 ticks, y el ciclo es configurable | 45 s |
| 5 | **El bucle: investigar + convencer** | Diagrama: NPC → síntomas → fuentes → hipótesis → verificación → acción; y evidencia concreta + decisión moral → especialista acepta | 45 s |
| 6 | **El modelo epistemológico** | El panel de conocimiento: "Confirmado" y "Sin confirmar". Una sospecha no se retira: se supersede | 40 s |
| 7 | **El pueblo vive** | Capturas del pueblo. Horarios de NPC. "La panadera está aquí de siete a una" | 30 s |
| 8 | **La iluminación cambia con la hora** | **Dos o tres capturas del mismo lugar a horas distintas** | 30 s |
| 9 | **Arquitectura: Python es la fuente de verdad** | Diagrama ASCII Python → JSON → Godot | 60 s |
| 10 | **Estado derivado** | `WorldState = f(tick, decisions, resources)`. Save = 4 campos. Determinismo. | 45 s |
| 11 | **Los finales: decidir bajo incertidumbre** | Los 4 finales con su condición y su forma. "El final mide lo que haces, no lo que sabes" | 45 s |
| 12 | **La IA: build-time y diagnóstico en runtime** | Diagrama del pipeline + el toggle de IA en vivo con su trade-off | 60 s |
| 13 | **Testing y reproducibilidad** | Cobertura 100 % en core. Tabla de niveles de test. | 30 s |
| 14 | **Stack** | Tabla de stack | 20 s |
| 15 | **Estado actual, plan y gracias** | Qué está hecho, qué falta, fecha de entrega. Repo, juego, slides, vídeo, contacto | 30 s |

Total oral: ~9 min. Para una defensa de 8-10 min, deja margen para preguntas.

### 15.2 Guion del vídeo (6 min 30 s)

**Estructura de grabación:** captura de pantalla del juego (1920×1080, 60 fps) + voz en off + apertura con cámara 15 s (opcional). Herramientas: OBS Studio para la captura, Davinci Resolve o CapCut para el montaje, micrófono: el que haya.

| Momento | Tiempo | Contenido en pantalla | Narración |
|---------|--------|----------------------|-----------|
| 00:00-00:20 | Intro, cámara o avatar | Título del proyecto | "Este es Aldermere: un RPG top-down donde el reloj es el verdadero protagonista. Llego a un pueblo minero de África a finales de la Primera Guerra Mundial con una carta de un colega que habla de un parásito en el río. Lo he construido con Godot 4.6 y un núcleo de simulación en Python puro." |
| 00:20-01:00 | Juego: movimiento por el pueblo | Se ve al personaje caminar por la plaza, el reloj avanzando | "Cada casilla que avanzo son quince minutos. El HUD muestra el día y la hora. No hay combate: no hay enemigos. Hay un pueblo, una miasma y cinco días. El ciclo es un dato: cambiar una línea y el juego dura quince días." |
| 01:00-01:40 | Juego: hablar con un NPC | Diálogo con Marta en el mercado | "Aquí no hay misiones sueltas: hay preguntas. Marta me cuenta los síntomas de su hijo. La gente tiene horarios, así que la misma conversación a distintas horas me da información distinta. Y hay un segundo verbo: para que un especialista acepte actuar tengo que traerle una evidencia concreta y decidir si le miento, le prometo, le amenazo o le digo la verdad." |
| 01:40-02:20 | Diagrama de arquitectura (slides) | Diagrama ASCII Python → JSON → Godot | "Aquí está la decisión de arquitectura que sostiene todo: la lógica del mundo vive en Python puro, testeado al 100 %. Python exporta un JSON y Godot sólo lo presenta." |
| 02:20-02:50 | Juego: la libreta y el panel de conocimiento | Síntomas, fuentes, hipótesis, "Confirmado" / "Sin confirmar" | "La libreta acumula la evidencia. Y el panel de conocimiento separa lo que he comprobado de lo que sólo sospecho. Una sospecha no se borra cuando la confirmo: queda la traza de que pensé antes de probar. El motor sólo implementa tablas de correspondencia, así que el origen de la enfermedad es un dato, no código." |
| 02:50-03:15 | Juego: el diagnóstico con IA | Toggle en Settings, propuestas de hipótesis con razonamiento | "Esta parte es la IA en vivo: el juego recoge los síntomas que he reportado y el modelo propone hipótesis con su razonamiento. Yo las contrasto con el herbal y con el cuaderno del médico. El modo offline, con contenido pregenerado y versionado, es el que está activo por defecto, para que se pueda jugar sin clave de API." |
| 03:15-03:45 | Terminal: `pytest --cov=core` | Cobertura al 100 % | "El núcleo tiene tests exhaustivos: 480 ticks parametrizados, wrap de días, deadlines en el borde exacto, el ciclo configurable, determinismo, y la batería de agnosticismo que corre el mismo juego contra cuatro orígenes distintos." |
| 03:45-04:10 | Terminal: `make regenerate` + `git diff` | Se ve la llamada a la LLM y el diff | "El contenido narrativo se genera en build-time: los prompts están versionados, la salida se valida con pydantic y se commitea. Regenerar es un comando y un diff." |
| 04:10-04:40 | Juego: la iluminación a tres horas | La misma plaza a tres momentos del día | "La iluminación no es decorativa: es una función del tick, derivada en Python y exportada al JSON, igual que el estado del mundo. Godot sólo aplica el color y la opacidad que le llegan." |
| 04:40-05:10 | Juego: la reunión de la plaza y el desenlace | `EV_PUBLIC_MEETING` y pantalla final | "La partida termina en el desenlace que he alcanzado. Y aquí está la idea del juego: el final mide lo que he hecho, no lo que sé. Puedo actuar por sospecha y llegar al mejor final, o no actuar y llegar al peor. No saber nunca se penaliza. No actuar, sí." |
| 05:10-05:35 | Terminal: `savegame.json` | Se ve el fichero con tick, decisiones y recursos | "El save guarda cuatro campos. Todo lo demás es derivado, por eso no puede desincronizarse." |
| 05:35-06:00 | Slides resumen: stack + IA | Slides 14 y 12 | "El stack: Godot 4.6, Python 3.14, pydantic, pytest, GitHub Actions. Todo con tests y contenido versionado." |
| 06:00-06:20 | Juego: pantalla final + repo | Final y URL del repo | "Esta es la build web desplegada; el repo es público, con los prompts, los tests y el pipeline de generación. Gracias." |
| 06:20-06:30 | Créditos | Reposo | Silencio o cierre. |

**Reglas obligatorias del vídeo:**
- **La captura de pantalla es obligatoria y no puede ser sólo capturas estáticas**: debe verse el juego en movimiento mientras se explica (movimiento, diálogo, evento disparándose, cambio de iluminación, panel de conocimiento abriéndose).
- La voz debe ser propia y audible (mínimo -12 dB de media).
- Todas las URLs mostradas en pantalla deben funcionar y ser legibles.
- Duración final entre 5 y 8 minutos.

---

## 16. Changelog de esta revisión

| # | Cambio | Qué se ha modificado en el documento |
|---|--------|-------------------------------------------|
| **6** | **Premisa reescrita con la historia final** | La sección 3 pasa a reflejar la premisa de `PREMISE-SHEET.md`: pueblo minero de África austral (1900-1920, colonial), minería de diamantes, el yacimiento como fragmentos de una gigantesca crisálida de diamante con una entidad dormida que mantiene el equilibrio planetario, la miasma filtrada por la perforación, la compañía que cierra la mina "por pérdidas" y desvía la miasma hacia el pueblo en secreto, los 4 especialistas **médicos** atraídos con una carta falsa, y el protagonista virólogo. Se eliminó el "misterio de mecanismo" genérico, la recomendación del hongo cultivado y el núcleo dramático de "decisión previa razonable que salió mal" como explanation delbres: ahora el antagonista es la compañía con un cálculo racional. **El origen queda declarado inalcanzable por diseño** (regla 6). |
| **7** | **El bucle de juego pasa a tener dos verbos** | Nueva subsección 3.3: la rama de persuasión (evidencia concreta + decisión moral binaria: mentir / prometer / amenazar / decir la verdad), sin sistema numérico de confianza, con el infectarse a propósito como acción de coste real. |
| **8** | **El modelo epistemológico, sección nueva** | Nueva sección 3.5: las tres capas (sabido / en duda / nunca sabido), los tres prefijos de flag (`knows:`, `suspects:`, `refuted:`), la regla de que las sospechas **no se retiran** sino que se superseden, la afirmación de que el motor no necesita cambios, y el panel de conocimiento del jugador con sus dos secciones ("Confirmado" y "Sin confirmar"). |
| **9** | **La pregunta moral y los 4 finales** | Nueva subsección 3.6: la pregunta central (proteger a las personas que tienes delante ahora, o el mundo que no ves después), "resolver" = que nadie muere por tu decisión, la regla de que el final mide lo que el jugador **hace** con lo que **cree saber**, y los 4 finales marcados explícitamente como **ABIERTOS**, con la tabla de forma borrador y el hueco reservado para la versión del autor. |
| **10** | **Ciclo de 5 días = 480 ticks** | Todas las referencias a 3 días y 288 ticks sustituidas por 5 días y 480 ticks: secciones 3.8, 3.9, 3.10, 3.15, 7.6, 8 (F1, F3, F4, F5), 9.4, 10, 11 y 14. Se documenta que la longitud del ciclo es **dato** (`CYCLE_DAYS` en `core/time.py`) y que 15 días (1440 ticks) es un cambio de una línea. |
| **11** **Recursos por acción** | Nueva sección 3.10: las provisiones se gastan por acción y nunca por tick, esperar es gratis, se clavan a 0 sin llegar a negativo, y un recurso ausente no es un recurso agotado. Se añade `ResourceSpec` al modelo de datos (sección 10.11) y `core/resources.py` a la arquitectura (secciones 9.2 y 9.3). |
| **12** | **Reglas de coherencia de la escritura** | Nueva sección 3.14 con las seis reglas de `PREMISE-SHEET.md` §6: ningún especialista con especialidad que llevaría a la mina; los especialistas no saben de la crisálida; nadie sabe que la energía es explotable; nadie sabe qué pasa si se abre; la carta es mentira; el jugador nunca aprende el origen. Se añaden los tests correspondientes (sección 11.9). |
| **13** | **Preguntas abiertas actualizadas** | La tabla P1-P10 refleja el estado real: P3 pasa a "cerrado en su estructura" y se divide en P3b (síntoma, progresión, recursos), P8 (los 4 especialistas) y P9 (los 4 finales); se añaden P10 (zonas y villagers) y la nueva lista de pendientes (nombre del pueblo, título, idioma). P5 se mantiene **abierto** con la razón explícita de por qué lo sigue estando. |
| **14** | **Effort y riesgos recalculados** | La estimación total pasa de 29-41 a **46-64 días** porque el contenido con 5 días es ~5× el de 3 días. F2 y F4 pasan a XL. Se añade R16 (volumen de contenido, impacto Alto, probabilidad Alta), R19 (el doble verbo se confunde), R20 (los finales no se distinguen) y R21 (la presión de recursos no se nota). R12 se actualiza con las nuevas fechas de corte. |
| **15** | **Números y coherencia** | Verificado: 96 ticks/día, 5 días = 480 ticks, 15 días = 1440 ticks. La tabla de las tres magnitudes está en la sección 3.8. El pitch (sección 1) y el guion de vídeo (sección 15.2) reescritos con la premisa nueva. |

**Incoherencias detectadas y corregidas durante esta revisión:**

- **El plan declaraba un "misterio de mecanismo" con una "decisión previa razonable que salió mal"** como núcleo dramático, y las secciones 3.1, 3.3 y 3.4 seguían modelando un pueblo pesquero costero con un hongo cultivado como origen recomendado. Corregido: el antagonista es la compañía minera con un cálculo racional; el pueblo es un asentamiento minero colonial; y el origen (crisálida + entidad) queda **fuera del alcance del contenido** porque el jugador nunca lo descubre.
- **La recomendación de "hongo cultivado" (sección 3.3, antigua 3.3)** era incompatible con la premisa final y con el invariante de agnosticismo de la sección 5. Se eliminó y se sustituyó por la nota que explica por qué la crisálida no tiene categoría en el motor.
- **La sección 3.6 (antigua) decía que "el motor implementa una tabla `symptom -> cause` y `cause -> source`" y nada más**, lo que describía un juego de un solo verbo. Corregido: el motor añade `core/knowledge.py` y `core/persuasion.py`, y el bucle tiene dos verbos con criterios de aceptación propios en F4.
- **El `NPC` del modelo de datos tenía `traits: { trust: 0.4 }`**, un valor numérico de confianza incompatible con la decisión D15 (sin sistema numérico de confianza). Corregido: `traits` ya no incluye `trust`, y el test de persuasión comprueba que el modelo no expone tal campo.
- **La sección 14.2 ofrecía P3 como "origen exacto de la enfermedad (hongo / microbio / mineral / contagioso)"**, lo que fijaba el nivel de granularidad del origen en la parte del motor que la premisa final prohíbe. Corregido: P3 queda cerrado en su estructura y la decisión se traslada a P3b, que sólo cubre el detalle clínico y material.
- **Los finales se evaluaban por `flags.cure_administered` + `flags.hypothesis_verified`**, es decir, por conocimiento y por un menú implícito de cuatro acciones fijas. Corregido: se evalúan por flags de acción, con `requires_absent_flags` para los finales que dependen de la ausencia de una acción, y con la regla explícita de que la evidencia puede sostenerse en una `suspects:` sin una `knows:`.
- **La estimación de esfuerzo (29-41 días) no incluía el multiplicador de contenido de 5 días.** Corregido a 46-64 días, con F2 y F4 en XL y R16 como riesgo dedicado.
- **El pitch de la sección 1 y el guion de la sección 15.2 seguían hablando de "enfermedad mortal" genérica y de "tres días"**, y la diapositiva 1 se llamaba "Three Days in a Dying Town". Corregidos: la premisa nueva y las referencias al ciclo de 5 días.
- **La sección 3.1 contenía una línea de trabajo provisional con caracteres corruptos y un placeholder explícito** ("esta línea es texto de trabajo provisional"). Corregido: se eliminó y se dejó la directriz escrita de forma prescriptiva.
- **El nombre de la sección 2.2 decía "pueblo pesquero costero" en la sección 3.4 y el `ZN_PUERTO` aparecía en 8 sitios del modelo de datos.** Corregido: `ZN_MINA` (puesto de mina) sustituye a `ZN_PUERTO` en las zonas, los horarios de NPC, los exits, el save file y la tabla de estado.
- **Las 4 fuentes pasaron a 5**: se añade `SRC_FIELD` (observación de campo), porque el bucle de persuasión exige evidencia **concreta** y la fuente de esa evidencia tiene que existir en el modelo.
- **El número de NPC (7) y de nodos de diálogo (~40) se ajustó a 11 NPC (7 villagers + 4 especialistas) y ~80 nodos**, coherente con los 4 especialistas que deben tener conversación propia.
- **La sección 11.3 tenía `advance(287) == 288` y `advance(288)` lanza error**, coherente con 3 días. Corregido a `advance(479) == 480` y `advance(480)`, y se añaden los asserts del cierre (tick 479 = 23:45 del Día 5, tick 480 = Día 6 00:00) y los tests del ciclo configurable.
- **La sección 9.4 decía "las flags son pocas (< 24)"** con 3 días y 4 NPC. Corregido a `< 40` con 5 días, 11 NPC y las tres capas de conocimiento.
- **El `save file` declaraba "sólo 4 campos de verdad"** pero listaba 5. Corregido: ahora son exactamente 4 (`tick`, `decisions`, `resources`, `player_tile`).
- **La sección 3.10 (recursos) usaba un `TBD` en la tabla de recursos** que el validador del contenido rechaza (`_check_no_tbd`). Sustituido por un valor de ejemplo explícitamente provisional en la fila `RES_SAMPLE` y marcado como pendiente en P3b.
