# Biblia de historia y ambientación — Aldermere

> **Documento de trabajo del autor.** Reúne, en un solo sitio, todo lo que ya
> está decidido sobre la historia, el lugar, la época, la presión del mundo y
> los personajes, para poder planificar el contenido que falta.
>
> **Fuentes:** `docs/PREMISE.md` (fuente de verdad de la premisa),
> `docs/PLAN.md`, `README.md` y el código del núcleo. Cuando dos documentos
> discrepan, manda `docs/PREMISE.md`; cuando el código y un documento
> discrepan, manda el código.
>
> **Marcas:** `FIJADO` = cerrado, no se reabre. `ABIERTO` = decisión del autor.
>
> **Aviso:** el apartado 3 contiene la verdad de la historia. **Nunca se copia
> al contenido del juego.** El juego no puede nombrarla.

---

## 0. Ficha técnica

| Campo | Valor | Estado |
|---|---|---|
| Título del juego | "Aldermere" (provisional) | ABIERTO (P1) |
| Repo | `https://github.com/fabianRivero/bs-final` (público) | FIJADO |
| Época | 1900-1920, colonial | FIJADO (D1) |
| Lugar | Pueblo minero de África austral. Angola **o** Botswana | FIJADO el marco, ABIERTO cuál (D2) |
| Población | ~40 habitantes | FIJADO |
| Motor | Godot 4.7.2-stable + GDScript | FIJADO |
| Núcleo | Python 3.14 puro, sin dependencia del motor | FIJADO |
| Ciclo | 5 días = 480 ticks (tick = 15 min, 96 por día) | FIJADO (D10) |
| Tono | Thriller científico oscuro, industrial, colonial | FIJADO (D12) |
| Géneros | Sin combate, sin niveles, sin experiencia, sin magia | FIJADO |

---

## 1. El pitch (30 segundos)

> Un RPG sin combate donde el protagonista es el reloj. Una miasma venenosa
> llega desde una mina cerrada y el jugador investiga su mecanismo, intenta
> detenerla y persuade a tres especialistas médicos para que actúen. El mundo
> se simula en Python puro y se renderiza en Godot, con la IA proponiendo
> hipótesis que el jugador contrasta.

---

## 2. La premisa, en una página

**Aldermere** es un RPG top-down por tiles, sin combate, en el que el jugador
es un **virólogo** atraído a un pequeño pueblo minero de África austral por
una carta de un colega que habla de un parásito en el río. En el pueblo, una
**miasma** venenosa que rezuma de una mina de diamantes abandonada causa una
epidemia. La mina se ha cerrado "por pérdidas", el pueblo ha quedado aislado y
las provisiones escasean.

En **cinco días** el jugador debe averiguar qué es la enfermedad, cómo se
propaga, cómo se cura — y **convencer a los otros tres especialistas** de lo
que hay que hacer.

El bucle tiene **dos verbos**:

1. **Investigar.** Visitar a un vecino, recoger su síntoma y su testimonio,
   contrastarlos con fuentes, formular una hipótesis y verificarla antes de
   actuar.
2. **Persuadir.** Conseguir que un especialista médico acepte una decisión
   irreversible presentándole **una evidencia concreta** (un objeto obtenible)
   y decidiendo **una decisión moral binaria** (mentir / prometer / amenazar /
   decir la verdad).

**La verdad completa es inalcanzable por diseño.** El jugador nunca averigua
qué hay realmente bajo la mina. Lo que sí hace es **actuar bajo incertidumbre
y asumir la responsabilidad de esa acción**: el final mide lo que el jugador
**hace con lo que cree saber**, no lo que sabe.

---

## 3. La historia — el relato fiel

> ⚠️ **Este apartado nunca se copia al contenido del juego.**

### 3.1 El yacimiento

Un pequeño pueblo en África — Angola o Botswana — a principios del siglo XX.
La minería de diamantes domina la zona: un yacimiento enorme cerca del
pueblo impulsa una perforación intensa durante veinte años.

Durante esos veinte años, los mineros encuentran **grandes diamantes en
bruto** que no se parecían a nada conocido. El yacimiento, en realidad, son
**los fragmentos desprendidos de una crisálida gigantesca hecha enteramente de
diamante**.

### 3.2 La perforación

Al extraer el filón, los mineros descubren que el mineral no es sólo mineral:
es una **capa que contiene una miasma** con el aspecto de aire venenoso, y que
causa una enfermedad grave en quien entre en contacto con ella.

Dentro de la crisálida duerme una **entidad antigua**, un agente benigno
encargado de mantener el equilibrio de la vida en el planeta mediante la
enfermedad, de modo que ninguna especie se desmesure. Por razones
desconocidas quedó atrapada en la crisálida, y mientras estuvo atrapada la
humanidad creció y prosperó hasta dominar el planeta. La miasma que se
acumula dentro es el resultado de sus vanos intentos de restaurar el equilibrio
planetario. **Liberarla sería una catástrofe de una magnitud inimaginable
para cualquier ser vivo.**

La perforación abrió una **fuga ligera** que sigue impidiendo que la miasma
se libere por completo.

### 3.3 El cálculo de la compañía

Nadie sabe si la energía se puede extraer. Nadie ha entrado nunca dentro de la
crisálida. Lo que la compañía tiene es una **hipótesis**, y la única manera de
probarla es apartar la miasma del camino. Las consecuencias de abrir la
crisálida son igualmente desconocidas: podría despertarla, y está dormida
precisamente porque la humanidad que debía equilibrar prosperó más allá de
lo que podría corregir. Lo que pasaría si se despertara, nadie lo sabe.

La energía es el incentivo para **abrir la crisálida** en lugar de seguir
extrayendo diamante por fuera, donde la miasma sigue goteando.

Ante el problema, los responsables de la mina eligen una solución: **abandonar
la actividad minera** por tiempo indefinido, declarando que la operación
llevaba **pérdidas** desde hacía tiempo. En secreto preparan una **derivación**
que desvíe la miasma filtrante hacia el pueblo vecino.

**El objetivo de esa operación es doble:**

- Que los especialistas descubran la manera de combatir la peste, porque sin
  cura la perforación no puede reanudarse de forma segura.
- Que nadie pregunte qué se está perforando.

Y de ahí el detalle que lo sostiene todo: **en lugar de traer a geólogos o
ingenieros de minas —que inevitablemente preguntarían qué se está
perforando—, la compañía trae a especialistas médicos**. Gente cuya pericia
es la enfermedad y nada más. Gente que tratará la peste como un problema
médico y jamás como un problema minero. **Los cuatro son médicos.**

### 3.4 La trampa

Antes de filtrar, hay que atraer a médicos capaces al pueblo con un pretexto
distinto, para que se queden a resolver el problema una vez allí. Ahí entra
el protagonista: un **virólogo** que buscaba un perfil de parásito concreto y
recibe una carta de un colega hablándole de ese parásito en el río, y que lo
esperaría en el pueblo para ayudarle en la investigación.

**La carta es mentira.** El colega no existe, o existe y no es el amigo que
dice ser.

El protagonista y los otros tres especialistas son atraídos al pueblo con
manipulaciones y después **quedan atrapados** en él: forzados a concentrarse
en la solución de una peste que ya está siendo filtrada hacia el pueblo.

### 3.5 La verdad que el jugador no alcanza

- Los especialistas **no saben** de la crisálida. La compañía no tendría
  motivo para traerlos si lo supieran.
- **Nadie** sabe que la energía es explotable. La compañía tiene una
  hipótesis; el jugador tampoco llega mejor que una hipótesis.
- **Nadie** sabe qué pasa si se abre la crisálida.
- La miasma es **de escala planetaria**: no puede contenerse, desviarse ni
  destruirse. Lo único que puede hacerse es hacer que la gente pueda
  soportarla. **La vacuna es la única solución viable**, tanto para la
  compañía como para el pueblo.
- La compañía **no conoce la escala**. Sabe que es peligrosa para la operación
  y que podría unle plaga. No sabe lo grande que es la plaga. La escala solo
  le importa al lector, nunca al juego.

---

## 4. El lugar: Aldermere

### 4.1 Ubicación y época — ABIERTO en un detalle de alto impacto

África austral, 1900-1920, colonial. **Angola o Botswana** (D2). El marco está
fijado; el país concreto no, y no es un detalle menor: decide el idioma de la
compañía, la administración colonial, la religión, la moneda, el calendario
laboral, los apellidos de la población y hasta el nombre de la compañía
minera.

| | Angola (portugués) | Botswana (británico) |
|---|---|---|
| Autoridad | Portuguesa | Británica |
| Compañía | Portuguesa, más familiar | Británica, más distante |
| Religión | Mayormente católica | Anglicana, con presión de misiones |
| Registro | Colonos y trabajadores con nombres portugueses | Nombresingleses y locales |
| Nombre del pueblo | `Aldermere` suena a fonética inglesa | `Aldermere` encaja de forma natural |

**Recomendación para quien planifique:** decidir el país **antes** de los
nombres de los vecinos y de los especialistas. El nombre del pueblo es
provisional; el país decide la mitad de la superficie del juego.

### 4.2 La mina

- Veinte años de perforación en un yacimiento de diamantes que no tiene
  nombre propio en el juego.
- El filón es "puro, como una vena sin fin". Los mineros lo siguen.
- La compañía **declara la operación cerrada "por pérdidas"** desde el
  principio de la historia del juego. La razón es pública y falsa.
- En secreto, la mina está **sellada por precaución sanitaria** en algún
  momento del ciclo (evento `EV_MINE_CLOSURE`, día 3).
- El aire que sube por la bocamina es frío contra el calor del día. Ese
  detalle es la **evidencia de campo**: el jugador va allí y ve lo que hace
  el aire.

### 4.3 La economía y la sociedad

- El diamante era lo único que daba dinero. Al cerrarse la mina: **sin
  trabajo, sin dinero, sin agua potable y con las provisiones contadas**.
- El pueblo es pequeño y **todos se conocen**. La reputación no es una
  estadística: es quién te habla y quién deja de hacerlo.
- La compañía **pagaba** a los especialistas y los retiene. No es que estén
  encerrados con un candado; es que el aislamiento y el trabajo hacen el
  trabajo sucio.
- **El pueblo necesita la mina.** Ningún final puede hacer el pueblo próspero.
  Cerrar el pozo es el precio de la plaga y la causa del hambre al mismo
  tiempo, en la misma cuenta.

### 4.4 Las cuatro zonas

| Id | Nombre | Función narrativa | Ambiente |
|---|---|---|---|
| `ZN_PLAZA` | La Plaza | El hogar social. Fuente, tres bancos, una farola. Punto de partida y sede de la reunión del quinto día. | Exterior. Polvo caliente, moscas, el ruido de gente sin nada que hacer. |
| `ZN_MARKET` | El Mercado | La economía y la información. Donde se cuentan los rumores. | Exterior. Sombra de toldos, olor a humo y aceite viejo. |
| `ZN_MINE` | El Puesto de Mina | El trabajo y la muerte. La bocamina, los cestos de mineral, una vagoneta. | Exterior. **Aire frío que sube del pozo** contra el calor del día. |
| `ZN_INFIRMARY` | La Enfermería / Casa del médico | Confidencial. Anuncios, camillas, una mesa. | Interior. Luz de lámpara, olor a fenol, una sábana sobre una cama. |

**Regla de ampliación:** el esquema de zona es genérico. Una quinta zona es
escribir un JSON más, sin tocar código.

### 4.5 El clima y la luz

Tierra seca, **calor de día, frío de noche**. Sin electricidad: lámpara de
aceite y de gas. La niebla y el polvo son parte de la paleta visual.

La luz no es decorativa: es una **función pura del tick**. Siete fases cubren
los 96 ticks del día sin huecos ni solapamientos. El tinte se interpola entre
fases para que nunca dé un salto.

| Fase | Ticks | Reloj | RGB del overlay | Opacidad |
|---|---|---|---|---|
| `dawn_early` | 0-17 | 00:00 - 04:15 | (40, 50, 90) | 0.55 |
| `dawn` | 18-25 | 04:30 - 06:15 | (255, 170, 110) | 0.25 |
| `morning` | 26-37 | 06:30 - 09:15 | (255, 214, 170) | 0.08 |
| `day` | 38-65 | 09:30 - 16:15 | (255, 255, 255) | **0.00** |
| `afternoon` | 66-75 | 16:30 - 18:45 | (255, 226, 180) | 0.06 |
| `dusk` | 76-81 | 19:00 - 20:15 | (255, 150, 110) | 0.28 |
| `night` | 82-95 | 20:30 - 23:45 | (40, 50, 90) | 0.55 |

> Los rangos son semiabiertos: `start_tick` incluido, `end_tick` excluido. El
> tick 38 es el primero sin overlay; el tick 82 es el primero de noche.

---

## 5. El mundo en el tiempo

### 5.1 La aritmética

- **Tick = 15 minutos** de tiempo de juego.
- **1 día = 96 ticks** (96 × 15 min = 24 h).
- **Ciclo = 5 días = 480 ticks.** El tick 479 es la última casilla del Día 5
  (23:45); el tick 480 es el cierre (Día 6, 00:00).
- **Toda acción válida consume exactamente 1 tick.** Mover una casilla, hablar
  con un vecino, cada línea de diálogo, consultar una fuente, examinar un
  objeto, entrar en una zona, revisar un panel. Ni coste 0 ni coste > 1.
- **Una acción inválida no cuesta nada**: chocar con una pared, hablar con
  alguien que no está, o no poder pagar, no consumen tick ni recursos.
- **El tick nunca retrocede** y no hay botón de "esperar": esperar es hacer
  otra cosa.
- **La longitud del ciclo es un dato**: `CYCLE_DAYS` en `core/time.py`.
  Ampliarlo a 15 días (1440 ticks) es cambiar una línea, y el patrón diario no
  cambia porque se normaliza con `tick % 96`.

### 5.2 Los cinco días, acto a acto

| Día | Ticks | Qué ocurre | Qué se pierde si no se actúa |
|---|---|---|---|
| **1** | 0-95 | **Reconocimiento.** El jugador llega cuando la enfermedad ya ha causado las primeras muertes. Aprende el pueblo, sus rutinas, y recoge los primeros síntomas. | La ventana de cada vecino. Un testimonio perdido no vuelve a ofrecerse. |
| **2** | 96-191 | **Presión.** La enfermedad progresa; varios vecinos graves exigen un remedio. | Provisiones: cada frontera de día resta. |
| **3** | 192-287 | **La plaga se hace pública.** El rumor del río empieza a circular; alguien empieza a cuestionar la carta. **La primera muerte programada ocurre en el tick 192.** | La primera muerte es irreversible: el vecino que muere, se queda muerto, y **el testimonio que llevaba con él también**. |
| **4** | 288-383 | **Crisis.** Los recursos escasean de verdad. Hay que elegir: investigar más o actuar con lo que hay. **Aquí es donde el jugador se infecta a propósito** si decide fabricar la muestra. | **Deadline primario: tick 288 (Día 4, 00:00).** La acción principal caduca y se pierde el camino de la cura. |
| **5** | 384-479 | **Resolución.** Una reunión pública en la plaza es la última ventana de intervención colectiva. El jugador llega al final con una decisión tomada o sin tomarla. | **Deadline secundario: tick 464 (Día 5, 20:00).** Después, el desenlace ya no se puede cambiar. |

> **Cierre del ciclo: tick 480.** Todo lo que no se resolvió se evalúa en el
> desenlace que corresponda, incluido el fracaso.

### 5.3 Las provisiones — la segunda presión

Las provisiones se gastan **por acción, nunca por tick**. Esperar es gratis:
cobrar por tick castigaría al jugador por pensar, que es el incentivo
equivocado. El tick es la unidad del tiempo; el recurso es la unidad del
esfuerzo.

| Id | Etiqueta | Inicial | Por acción | Crítico en | Decaimiento diario | Bloquea |
|---|---|---|---|---|---|---|
| `RES_FOOD` | Food | 24 | 1 | 6 | 2 | — |
| `RES_MEDICINE` | Medicine | 10 | 1 | 3 | 1 | `treat_sick` |
| `RES_FUEL` | Fuel | 8 | 1 | 2 | 1 | `prepare_sample` |

**Reglas:**

1. Por debajo del umbral crítico, la acción que depende de ese recurso
   cuesta **el doble** (`CRITICAL_COST_MULTIPLIER = 2`).
2. En **0**, el recurso **rechaza** sus acciones: `InsufficientResourcesError`,
   y **no se consume ni tick ni recurso**.
3. Las cantidades se **clavan en 0**, nunca negativo.
4. Un recurso **ausente ≠ agotado**: si no está en el contenido, no se rastrea
   y no puede entrar en crisis.
5. El decaimiento se aplica al **cruzar una frontera de día** (ticks 96, 192,
   288, 384 y 480), nunca por tick. La comida pasa de 24 a 16 tras cuatro
   fronteras y a 14 al abrir el tick 480.
6. `RES_FUEL` no es un gasto genérico: el aceite de la mina alimenta **el
   horno de calcinación donde se prepara la muestra de la vacuna** y **la
   lámpara de gas de la enfermería**. Cerrar la bocamina no cierra sólo la
   comida: **cierra también la cura**.

### 5.4 Los eventos programados

Cada evento se dispara **exactamente una vez**, cuando el reloj alcanza su
tick y su precondición se cumple. Un evento muta el mundo.

| Id | Tick | Momento | Qué ocurre | Efecto |
|---|---|---|---|---|
| `EV_FIRST_DEATH` | **192** | Día 3, 00:00 | **Muere un vecino** (la panadera en el diseño actual). | El vecino queda muerto desde ese tick inclusive. `first_death_known`. La misión principal aparece. |
| `EV_OUTBREAK_KNOWN` | 128 | Día 2, 08:00 | El pueblo reconoce la magnitud del brote. | Varios vecinos pasan a `distressed`. Se habilitan testimonios clave. |
| `EV_MINE_CLOSURE` | 276 | Día 3, 21:00 | Se sella el puesto de mina por precaución sanitaria. | La zona se cierra, los vecinos se mudan a la plaza, el evento es **irreversible**. |
| `EV_PUBLIC_MEETING` | 464 | Día 5, 20:00 | Reunión pública en la plaza. | Se congregan 6 vecinos; cambian las opciones finales. Última ventana. |

> ⚠️ `PLAN.md` §3.12 sitúa `EV_FIRST_DEATH` en el tick 36. **Eso contradice
> D31, D35 y el fixture**, donde la primera muerte programada cae en el tick
> 192 (Día 3, 00:00). El tick 192 es el correcto: el tick de muerte es
> **inclusivo**.

---

## 6. Las 36 decisiones cerradas

De `docs/PREMISE.md` §2. **No se reabren sin razón.**

| # | Decisión | Valor |
|---|---|---|
| D1 | Era | 1900-1920, colonial |
| D2 | Lugar | Un pueblo pequeño de Angola o Botswana |
| D3 | La amenaza | Una miasma filtrada desde una crisálida de diamante que contiene una entidad dormida |
| D4 | La forma moral | El yacimiento es a la vez la mayor fuente de energía jamás encontrada y la semilla de una catástrofe global. **Si la energía se puede extraer, se desconoce** |
| D5 | El antagonista | La compañía minera, actuando desde un cálculo racional de coste-beneficio, no por maldad |
| D6 | La trampa | Cuatro especialistas médicos atraídos con un pretexto falso (la carta de un colega sobre un parásito) y luego retenidos en el pueblo |
| D7 | El protagonista | Un virólogo que busca un perfil de parásito concreto |
| D8 | El verbo del jugador | Investigar **y** convencer a los otros especialistas; colaborar en misiones con deadline |
| D9 | La presión | El cierre de la mina trae desempleo, el aislamiento trae escasez, y la comida escasea cada día |
| D10 | El ciclo | Cinco días, 480 ticks, con los recursos como reloj real. Ampliar a 15 días es una línea en `core/time.py` |
| D11 | Los recursos | Las provisiones se gastan por acción, nunca por tick. Esperar es gratis |
| D12 | Tono | Thriller científico, oscuro |
| D13 | La cura | Con partes de órganos infectados por la peste y sangre contaminada de una lista específica de enfermedades. Funciona engañando a la peste para que crea que el paciente ya está infectado. El coste: para evitar la peste hay que enfermar |
| D14 | Los especialistas | **Los cuatro son médicos**: medicina, epidemiología y campos afines. Nada de geología ni ingeniería de minas. Los traen para resolver la peste, no para explicar la mina |
| D15 | La persuasión | Evidencia concreta más una decisión moral por especialista. Sin sistema numérico de confianza |
| D16 | El cuerpo del jugador | El jugador puede infectarse a propósito para obtener la muestra que da la vacuna, y le cuesta recursos reales |
| D17 | La sospecha | El jugador puede sospechar cosas falsas. Actuar sobre una sospecha equivocada tiene consecuencias |
| D18 | La confirmación | Cada sospecha tiene una forma concreta de confirmarse o refutarse con evidencia. El flag pasa de `suspects:` a `knows:` |
| D19 | La verdad | Repartida entre varios especialistas, ninguno completo. La verdad final es inalcanzable por diseño |
| D20 | La prioridad de los finales | Fija. Gana el mejor final cuyas condiciones se cumplen, evaluado por prioridad ascendente |
| D21 | El conocimiento del jugador | El jugador ve un panel partido en hechos confirmados y sospechas sin confirmar, marcados como tales |
| D22 | El objetivo de la compañía | Obtener la vacuna porque la miasma no tiene otra solución y sin ella la operación no puede continuar. El pueblo es el laboratorio; si viven o mueren es irrelevante para la compañía, mientras el trabajo se haga |
| D23 | La crisálida no se sabe explotable | Nadie ha entrado dentro. La compañía tiene una hipótesis, y la miasma hay que despejarla antes de probar la hipótesis. Por eso traen médicos: necesitan la enfermedad resuelta, no la mina explicada |
| D24 | La crisálida es una caja de Pandora | Las consecuencias de abrirla se desconocen. Podría despertarla, y está dormida porque la humanidad que debía equilibrar prosperó más allá de lo que podría corregir |
| D25 | La pregunta moral | El juego hace una pregunta: **¿proteger a las personas que tienes delante ahora, o el mundo que no ves después?** "Resolver" la situación significa que nadie muere por decisión del jugador. No hay final bueno |
| D26 | La miasma es planetary | Lo acumulado en la crisálida es más que suficiente para matar a todo el mundo. No puede contenerse, desviarse ni destruirse. Lo único que puede hacerse es hacer que la gente pueda soportarla. **La vacuna es la única solución viable** |
| D27 | La compañía no conoce la escala | Sabe que es peligrosa y que podría unle plaga. No sabe lo grande que es la plaga. La escala solo le importa al lector |
| D28 | El pueblo depende de la mina | El pueblo vive de la mina. Sellar la bocamina significa sin trabajo, sin dinero y sin comida. **Sellar el pozo puede ser la decisión correcta y la que mata de hambre al pueblo** |
| D29 | El jugador nunca tiene certeza | Nunca descubre con certeza que la mina tiene algo que ver con la plaga. En el mejor caso acumula sospecha. Los especialistas, en principio, confían en que no es así |
| D30 | El statu quo no es el plan | El statu quo es lo que salió mal a la compañía, no lo que quería: sin vacuna la miasma no tiene solución y la operación no puede continuar de forma segura. La inacción es un fracaso para todos |
| D31 | La forma de los cinco días | Tres actos: días 1-2 reconocimiento, días 3-4 la enfermedad se hace pública, día 5 el clímax. **La primera muerte programada cae en el día 3** |
| D32 | Los dos motores | Las provisiones caen cada día porque la mina está cerrada, y la filtración sube cada día. Se cruzan: un enfermo no trabaja, así que la enfermedad produce menos comida. Sellar la bocamina baja la exposición pero cierra la única fuente de trabajo |
| D33 | Cómo se ve la illness | No hay contador. El jugador aprende lo grave que es por la gente: quién ya no está en su puesto, quién tose, quién no contesta, quién ha sido enterrado. Un especialista puede dar un número si se le pregunta |
| D34 | Los errores se recuperan, la muerte no | Se puede perder un testimonio, una muestra, la confianza de un especialista o un día de provisiones, y retomar las decisiones hasta el último día. **Un vecino que muere se queda muerto, y el testimonio que llevaba se va con él** |
| D35 | El tick de muerte es inclusivo | Un vecino que muere en el tick 192 **ya está muerto** en el tick 192. No resuelve su horario, no está en su puesto y no se le puede hablar |
| D36 | Un testimonio obtenido se conserva para siempre | Lo que se pierde es la **oportunidad**, no el conocimiento. Un testimonio ya oído sobrevive a la muerte del testigo, porque reescribirlo rompería la pureza del estado derivado. Lo que desaparece es la posibilidad de preguntar |

---

## 7. Los personajes

### 7.1 Los cuatro especialistas

**Estructura FIJADA:**

- El protagonista es uno de los cuatro y es el jugador: un **virólogo** que
  busca un perfil de parásito concreto.
- Los **otros tres** son los que hay que convencer. D6: *"the protagonist and
  three other specialists are lured to the village"*.
- Los cuatro son **médicos**. Sin excepción.
- Ninguno sabe de la crisálida, ni de la energía, ni de si la compañía lo hizo
  a propósito.
- **Sin sistema numérico de confianza.** El resultado de la persuasión es
  booleano: acepta o no acepta. Las consecuencias se derivan de flags.
- Cada uno expone una puerta con **dos** requisitos: **evidencia concreta** +
  **una decisión moral binaria** (mentir / prometer / amenazar / decir la
  verdad). La elección es irreversible y se registra con su tick.

**Plantilla de cada uno** (a rellenar por el autor):

```
ESPECIALISTA N
  Campo:                     <campo médico>
  Qué sabe:                  <UNA cosa. Su fracción del puzzle.>
  Evidencia que exige:       <un objeto concreto que el jugador puede obtener>
  Su decisión moral:          <lie | promise | threaten | truth>
  Su precio:                  <qué se niega a hacer hasta que el jugador dé eso>
```

**Estado:** ABIERTO. La estructura de "tres puertas, una vía moral cada una,
cuatro variantes disponibles" está fijada; los nombres, las verdades
parciales, las evidencias y los precios no.

> **Restricción dura:** la evidencia "concreta" **no tiene entidad en el
> esquema**. No existe un tipo de objeto ni de inventario: la evidencia
> tendrá que ser un **flag** o una **fuente** de tipo `observation`. Y
> `ObjectiveKind` **no tiene `persuade`**: el segundo verbo del juego todavía
> no tiene vocabulario propio. Es una decisión de diseño pendiente, no un
> descuido.

### 7.2 Los siete vecinos

Población total del pueblo: ~40. Los que llevan nombre: **siete vecinos** con
horario, diálogo y secreto, más los cuatro especialistas.

| Rol | Qué guarda | Por qué la historia lo necesita |
|---|---|---|
| La panadera | El testimonio firma | La primera muerte, y la forma de mostrar que llegar tarde cuesta algo. |
| El capataz de la mina | Los registros de exposición | Tiene la evidencia que exige el epidemiólogo, y tiene un secreto propio. |
| La viuda del médico anterior | El diario del difunto | Lleva `SRC_JOURNAL`, la única fuente de la cura total. |
| La enfermera de la enfermería | La cuenta de los muertos | D33: la plaga se ve en la gente, y un especialista puede dar un número si se le pregunta. |
| Un minero joven | La primera bajada | Carga la **oportunidad** que un jugador tardío pierde. |
| El escribiente de la compañía | El registro del pueblo | Lleva `SRC_REGISTRY`, y es la persona a la que se puede presionar para alterar un registro. |
| El capataz viejo | La línea temporal de veinte años | La capa histórica: qué pasó antes, y cuándo dejó de hablarse. |

**Estado:** roles FIJADOS por función narrativa; **nombres, horarios y
secretos ABIERTOS**. Decidir el país (§4.1) antes de los nombres.

### 7.3 La muerte, en el motor

`Npc.deceased_at_tick` — **inclusivo**: con valor `192`, el vecino está vivo
en 191 y muerto en 192. `death_cause` debe empezar por `plague_`, `exposure_`
o `accident_`.

---

## 8. Los cuatro desenlaces

**FIJADO**: la forma, las condiciones y el orden de prioridad.

| Prio | Id | Condiciones | Qué tiene que decir |
|---|---|---|---|
| 0 | `END_VACCINE` | `well:sealed` + `vaccine:administered` | El pueblo sobrevive y la crisálida queda aislada. Nadie sabe qué hace un recipiente sellado con el tiempo. Salvaste a las personas que tenías delante y cargaste algo que no puedes medir. |
| 1 | `END_CONTAINMENT` | `well:sealed` y **ausente** `vaccine:administered` | La crisálida queda aislada pero no hay vacuna: se gana el mundo y se pierden las personas que tienes delante. Frío, y honesto. |
| 2 | `END_EXTRACTION` | `well:open` + `vaccine:administered` | La miasma no se desvía: lo que sigue vivo es la mina. El pueblo está a salvo por ahora y la compañía sigue perforando. El mismo crimen, con la dirección cambiada. |
| 3 | `END_SILENCE` | ninguna de las anteriores | Nada de lo anterior: no decidiste. La plaga se lleva el pueblo y la perforación continúa. **No decidir también es decidir.** |

**Invariantes de evaluación:**

1. Se evalúan por **prioridad ascendente**; gana el primero que se cumple.
2. Se derivan de **acciones**, nunca de un menú final.
3. Las condiciones se expresan con **flags de acción** y con **flags ausentes**
   (`requires_absent_flags`).
4. **Ningún final resuelve la pregunta de qué hay bajo la mina.** Un final
   que explica la crisálida es trampa.

> ⚠️ `PLAN.md` §3.6.3 define el tercer final con `miasma:diverted` y
> `mine:alive`, y dice que desviar la miasma "repite el crime de la
> compañía". Eso **contradice D26**: la miasma es planetary y no puede
> desviarse. La tabla de arriba es la que sobrevive.

> **Regla de oro:** ningún final puede exigir un flag de **conocimiento**
> (`knows:`). El final mide lo que el jugador **hace** con lo que **cree
> saber**. Sellar el pozo **por sospecha**, sin prueba, permite alcanzar el
> mejor final. No saber nunca se penaliza; no actuar, sí.

**Estado:** condiciones FIJADAS. **Nombres y textos de cierre ABIERTOS.**

---

## 9. El modelo epistemológico

La columna vertebral del juego. Una sola regla:

> **Una sospecha es un hecho con el prefijo equivocado.**

**Tres capas de conocimiento:**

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
| **Nunca sabido** | Quién decidió, o si alguien decidió | Inalcanzable |
| **Nunca sabido** | El origen último | Inalcanzable |

**Los tres prefijos de flag:**

```
knows:<subject>        un hecho confirmado
suspects:<subject>      una sospecha sin confirmar
refuted:<subject>       una sospecha refutada
```

**Reglas:**

1. Una sospecha **nunca se retira**: se supersede. Confirmarla levanta
   `knows:`; refutarla levanta `refuted:`; el `suspects:` sigue ahí como
   traza de que el jugador alguna vez pensó eso.
2. Confirmar y refutar son **excluyentes y permanentes**: un `subject` no
   puede tener `knows:` y `refuted:` a la vez.
3. **No hay nivel de confianza.** Ni números, ni porcentajes, ni "casi
   seguro". La diferencia entre saber y sospechar es la diferencia entre una
   cadena y otra.
4. El motor no necesita un mecanismo nuevo: los flags ya son un
   `frozenset[str]`.

**El panel de conocimiento**, en la libreta del jugador:

```
PANEL DE CONOCIMIENTO
  CONFIRMADO
    · La enfermedad viene de algo bajo el suelo
    · La filtración ocurre en el puesto de mina
    · Fiebre y manchas aparecen a los 2 días del contacto
  SIN CONFIRMAR
    ? La perforación libera la miasma
    ? La filtración es deliberada
    ✗ El agua del río es la causa  (refutada)
```

La distinción es **diegética y visible**: el jugador sabe en todo momento qué
ha probado y qué sólo cree. **Esa visibilidad es lo que hace posible la
decisión bajo incertidumbre.**

---

## 10. Las nueve reglas de escritura

Restringen el **contenido**, no el motor. Son de cumplimiento obligatorio.

1. **Ningún especialista puede tener una especialidad que lo llevaría a la
   mina.** Los cuatro son médicos: medicina, epidemiología y campos afines.
2. **Los especialistas no saben de la crisálida.** La compañía no tendría
   motivo para traerlos si lo supieran.
3. **Nadie sabe que la energía es explotable.** La compañía tiene una
   hipótesis; el jugador tampoco llega mejor.
4. **Nadie sabe qué pasa si se abre la crisálida.**
5. **La carta sobre el parásito es mentira.** El jugador puede sospecharlo;
   nunca llega a confirmarlo.
6. **El jugador nunca aprende el origen.**
7. **La miasma nunca se contiene, se desvía ni se destruye.** Ningún final
   puede fingir que el problema está resuelto.
8. **El jugador nunca prueba que la mina es la causa.** La sospecha es el
   techo.
9. **El pueblo necesita la mina.** Ningún final puede hacer el pueblo
   próspero.

**Cómo se verifican:** hoy, el test de vocabulario comprueba la familia
"combate / monstruos / magia / niveles" sobre el contenido y los prompts. La
comprobación de las reglas 1-8 **todavía no tiene test automático**: es una
tarea pendiente (ver §13).

---

## 11. Lo que el motor permite, y lo que el contenido no puede decir

**Agnosticismo del motor.** `core/` no contiene el nombre del origen, ni el
de la enfermedad, ni el del síntoma firma. El motor conoce:

- una tabla `síntoma → causa candidata`,
- una tabla `causa → fuentes que la confirman o refutan`,
- una tabla `fuente → cuándo se puede leer`,
- el tick, las decisiones y las provisiones.

**Y nada más.** La verdad vive fuera del motor, y el jugador tampoco la
alcanza.

**La placa de premisa describe la capa *visible* del fenómeno**, que es
justo lo que el jugador puede observar. La crisálida y la entidad **no
aparecen** en ninguna pieza de contenido: ni en la placa, ni en los diálogos,
ni en los rumores, ni en las condiciones de los finales.

**Vocabulario prohibido por el validador** (`content.validate.FORBIDDEN_TERMS`):
combate, monstruos, magia y niveles. Ojo con palabras corrientes de la lista:
`level`, `damage`, `hit points`, `skill tree`, `experience points`, `spell`,
`mana`, `creature`, `boss`, `potion`, `dungeon`, `bow`, `shield`, `sword`.
Una frase como *"the level of the water in the shaft"* hace fallar el
validador.

**Vocabulario prohibido por diseño, todavía sin test:** la crisálida y sus
sinónimos, la entidad, la deidad, la energía, la afirmación de que la energía
es explotable, la afirmación de que la compañía desvió la miasma a propósito,
y el parásito de la carta como hecho y no como sospecha.

---

## 12. Todo lo que queda abierto

| # | Decisión | Estado | Dónde hay que resolverla |
|---|---|---|---|
| **P1** | Nombre del pueblo y título del juego. "Aldermere" es provisional | ABIERTO | Ya se pasó de F0; sigue pendiente |
| **P2** | Tono visual: pixel art con assets públicos (Kenney/LPC) vs. pixel art propio | ABIERTO | F2 (paleta) / F3 (integración) |
| **P3b** | **La enfermedad**: nombre, síntoma firma, progresión, transmisión, cura parcial, cura total, actor responsable | **ABIERTO — BLOQUEA F2** | F2, primer entregable |
| **P4** | Nombre, procedencia y tono del protagonista. El perfil (virólogo foráneo) está cerrado | PARCIAL | F2 |
| **P5** | IA en runtime para el diagnóstico: ¿con toggle y offline por defecto? | ABIERTO | F5 |
| **P6** | Idioma del proyecto (título y textos) | ABIERTO | F2 / F6 |
| **P7** | Volumen de contenido: cuántos vecinos, cuántas misiones, inventario sí o no | PARCIAL | F2 |
| **P8** | Los tres especialistas a convencer: campos, verdades parciales, evidencias, precios | ABIERTO | F2 |
| **P9** | Los cuatro finales: nombres y textos de cierre. **Las condiciones ya están fijadas** | ABIERTO (solo texto) | F2 (nombres) / F5 |
| **P10** | Las cuatro zonas y los nombres de los siete vecinos | ABIERTO | F2 |
| **D2** | ¿Angola o Botswana? | ABIERTO | Antes de los nombres |

**Sub-decisiones que no tienen número y conviene no dejar sueltas:**

- El **nombre de la compañía minera** y si es local o extranjera.
- El **nombre de la placa** de premisa (es un artefacto interno, no texto de
  juego).
- El **nombre del juego** y si lleva o no el nombre del pueblo.
- La **placa y la lista de enfermedades** cuya sangre contaminada entra en la
  cura (D13).
- Si el juego tiene o no **prólogo** y **epílogo**.
- La **existencia de un diario de partida** que el jugador escribe (la
  "libreta"), y si las entradas se generan o son fijas.

---

## 13. Discrepancias entre documentos

Verificadas contra el código. **No planear sobre arena**: cada fila es un
punto donde un documento antiguo puede inducirte a error.

| # | Dónde | Qué dice | Qué es verdad |
|---|---|---|---|
| 1 | `PLAN.md` §3.6.3 | El tercer final usa `miasma:diverted` + `mine:alive`; desviar la miasma "repite el crime" | **Contradice D26.** La miasma es planetary y no se desvía. El tercer final es "la mina sigue viva" |
| 2 | `PLAN.md` §3.12 | `EV_FIRST_DEATH` en el tick 36 | **Contradice D31, D35 y el fixture.** La primera muerte es en el tick **192** |
| 3 | `PLAN.md` §3.10 y §10.11 | Recursos 40 / 12 / 12, con `RES_SAMPLE` | El código, el README y la hoja de premisa: **24 / 10 / 8**, con `RES_FUEL` |
| 4 | `PLAN.md` §4 | Godot 4.6, uv 0.9 | El código y el README: **Godot 4.7.2**, uv **0.13** |
| 5 | `PLAN.md` §8 (F2) | Entrega `lighting.json` | **No debe existir.** La iluminación es de `core/lighting.py`, y el exportador la sobreescribe |
| 6 | `PLAN.md` §3.4 | Placa con bloques `origin`, `verification`, `cure` | El esquema real: **11 campos planos** |
| 7 | `PLAN.md` §9.3 y §11 | Lista `core/events.py`, `missions.py`, `dialogue.py`, `investigation.py`, `knowledge.py`, `persuasion.py`, `endings.py` y sus tests | **No existen.** Son trabajo pendiente, no decisiones tomadas |
| 8 | `PLAN.md` §3.9 vs §3.12 | "La enfermedad se hace pública en los días 3-4" pero `EV_OUTBREAK_KNOWN` está en el día 2 (tick 128) | Aclarar: "reconocer el brote" no es lo mismo que "hacerse público". Conviene fijar el tick |
| 9 | `README.md` | Llama a Marta "the fisher" | Es **la panadera**. Resto de la revisión del pueblo pesquero |
| 10 | `PLAN.md` §3.12 / `premise` | — | El esquema **no tiene** entidad de objeto/inventario (`OBJ_`) ni de especialista (`SPEC_`); y `ObjectiveKind` **no tiene** `persuade` |

---

## 14. Orden de trabajo

1. **P3b — la enfermedad.** Todo lo demás en `content/base/` se escribe
   contra ella. Es el único bloqueo duro.
2. **P9 — nombres y textos de los cuatro finales.** Las condiciones ya están
   fijadas, y los textos describen lo que el jugador *hizo*, no la verdad de
   la enfermedad. Se puede escribir en paralelo.
3. **P10 — las cuatro zonas, los nombres de los vecinos, sus horarios y sus
   secretos.** Precedido por decidir Angola o Botswana.
4. **P8 — los tres especialistas**, cuando ya haya un síntoma firma al que
   colgar sus verdades parciales.
5. **Los eventos y las misiones** (con el tick 192 corregido).
6. `content/base/*.json` completo → `content.generate --all` (necesita API
   key) → `tools/export_web.py` pasando del fixture al contenido mergeado.
7. El trabajo de motor: `core/events.py`, `missions.py`, `dialogue.py`,
   `investigation.py`, `knowledge.py`, `persuasion.py`, `endings.py`;
   `tools/parity_check.py` real; `test_premise_coherence.py`; la UI de Godot;
   los assets CC0.

---

*Documento generado a partir de `docs/PREMISE.md`, `docs/PLAN.md`,
`README.md`, `docs/DESIGN.md` y el código del núcleo, verificados el
2026-12-03. Cuando cambie una decisión, se actualiza aquí y en
`docs/PREMISE.md`, que sigue siendo la fuente de verdad.*

*Este markdown es la fuente. La versión imprimible es `docs/STORY-BIBLE.pdf`,
generada desde él con `python-markdown` + Chrome headless (impresión) y
numeración de páginas añadida con `pypdf`/`reportlab`. Las tres dependencias
son efímeras y no entran en `pyproject.toml` ni en `uv.lock`.*
