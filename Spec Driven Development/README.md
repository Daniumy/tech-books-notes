# Spec-Driven Development — Felipe Fontoura

<p align="center">
  <img src="cover.png" alt="Portada de Spec-Driven Development: Shipping Production Software with AI Agents, de Felipe Fontoura" width="250">
</p>

> **Antes de nada:** esto es una versión "bonita" de mis notas reales. El texto original,
> con las prisas, las faltas y las ideas a medio cocinar, está en [`my_notes.md`](my_notes.md).
> Aquí he pasado todo por AI para ordenarlo y que se lea bien en GitHub, pero las opiniones,
> los ejemplos y los _"esto es muy nicho, me lo salto"_ son míos. Si algo suena demasiado
> pulido, desconfía: probablemente no lo escribí así la primera vez.

Notas de *Spec-Driven Development: Shipping Production Software with AI Agents* de
**Felipe Fontoura**, en español y en mis propias palabras, mientras lo iba leyendo.

Un aviso sobre el libro: no es un libro que haya comprado. Es un libro abierto publicado en
GitHub, así que estas notas son sobre la versión online y pueden quedarse desfasadas si el
autor la actualiza. Se lee más como documentación que como un libro al uso: capítulos cortos,
mucho ejemplo y plantillas que puedes copiar tal cual. Aun así me lo he apuntado casi entero,
porque la idea central es de las que cambian cómo trabajas con un agente; lo único que he
pasado por encima es la parte práctica (TaskFlow Pro), que sin el proyecto delante no me
aportaba nada.

He apuntado los capítulos 1–5 y el 11, más las plantillas del apéndice A. De los capítulos
6–10 (el ejemplo de TaskFlow Pro, spec a spec) y 12–16 (comandos y sub-agentes, escala,
equipos y ecosistema) no tengo notas.

| Cap. | Tema |
| --- | --- |
| [1](#capítulo-1--el-problema-del-que-nadie-habla) | El problema del que nadie habla |
| [2](#capítulo-2--qué-es-spec-driven-development) | Qué es Spec-Driven Development |
| [3](#capítulo-3--anatomía-de-una-spec) | Anatomía de una spec |
| [4](#capítulo-4--escribir-specs-que-funcionen) | Escribir specs que funcionen |
| [5](#capítulo-5--taskflow-pro-leído-por-encima) | TaskFlow Pro |
| [11](#capítulo-11--sdd-con-claude-code) | SDD con Claude Code |
| [A](#apéndice-a--plantillas-listas-para-usar) | Plantillas listas para usar |

---

## Capítulo 1 — El problema del que nadie habla

- Los LLMs ya van a toda hostia. Lo que hace falta no es más velocidad, es ponerle **control
  al cohete**. El cuello de botella dejó de ser escribir código y pasó a ser decir *qué*
  escribir.
- Lo que cuesta caro no es la primera versión, es el **rework**: iteraciones y más
  iteraciones de trabajo porque no se hizo bien a la primera.
- La causa de fondo es que **la memoria del agente es corta**. No se mantiene entre sesiones,
  así que mañana el agente no recuerda lo que se decidió en la reunión de ayer.
- Para eso están los **specs**: se escriben y se planifican para que un agente pueda leerlos
  entre sesiones y recuperar lo que se planeó. En la práctica, el spec no es documentación
  para humanos: es memoria externa para el agente.

## Capítulo 2 — Qué es Spec-Driven Development

Construir software, pero con una **estructura y una planificación acordadas de antemano**. La
spec manda y el código es la consecuencia, no al revés.

SDD organiza el trabajo en **7 fases**:

| Fase | Para qué sirve | ¿Opcional? |
| --- | --- | --- |
| **Idea** | darle forma a la tarea antes de empezarla | sí |
| **Plan** | lo mismo, un paso más concreto | sí |
| **Requirements** | definir qué significa "done" | no |
| **Design** | decidir el cómo y por qué | no |
| **Tasks** | desglosar el trabajo | no |
| **Implementation** | convertir la spec aprobada en código | no |
| **Review** | verificar el código contra la spec | no |

```mermaid
flowchart LR
    IDEA["Idea<br/><i>opcional</i>"] --> PLAN["Plan<br/><i>opcional</i>"]
    PLAN --> REQ["Requirements"]
    REQ -->|aprobación humana| DESIGN["Design"]
    DESIGN -->|aprobación humana| TASKS["Tasks"]
    TASKS -->|aprobación humana| IMPL["Implementation"]
    IMPL --> REVIEW["Review"]
```

- **Idea y Plan** son opcionales: para una feature pequeña y sencilla no hacen falta.
- **Requirements** es donde se escribe qué significa "done", en frases que alguien **no
  técnico** podría entender. Lo técnico va en la fase siguiente, a propósito.
- **Design** es para los *techy nerds*: por qué esta tecnología y no otra, por qué este tipo
  de import, por qué esta librería de iconos. No es burocracia: es para que en dos sesiones,
  la semana que viene, el agente no haya olvidado el motivo y elija "porque sí".
- **Tasks** es donde se desgrana la tarea para ir poco a poco, verificando que todo va bien
  en cada paso.
- Las **gates** son puertas que están bloqueadas hasta que un humano valida. No puedes
  cruzarlas y empezar a implementar sin que alguien haya aprobado el plan antes.
- **¿Cuándo NO usar SDD?** Cuando lo que vas a añadir se explica en una línea. Ahí el
  proceso cuesta más de lo que aporta.

## Capítulo 3 — Anatomía de una spec

Así se organiza todo en disco:

```
.ai/
  steering/               # contexto de proyecto reutilizable
    product.md            # visión, usuarios, y lo que el producto NO hace
    tech-stack.md         # stack, versiones y por qué cada una
    conventions.md        # estilo de código, naming, errores
    principles.md         # reglas no negociables
  sdd/
    INDEX.md              # dashboard de specs (no es la verdad)
    PLAN.md               # plan de producto (opcional)
    ideas/
      001-explored-idea.md
    specs/
      001-feature-name/
        .status           # la gate: única fuente de verdad
        requirements.md   # QUÉ: contrato de producto
        design.md         # CÓMO: contrato técnico
        tasks.md          # CUÁNTO: el plan
        review.md         # verificación con evidencias
        decisions.md      # registro de decisiones (opcional)
```

Y fuera de `.ai/` va un fichero de agentes (`agents.md` / `CLAUDE.md`), que es el punto de
entrada que lee la herramienta.

**Steering** es donde se mete la memoria que sobrevive a la sesión:

- **`product.md`** — qué hace el producto, para quién es y qué **deliberadamente no** hace.
- **`tech-stack.md`** — el stack y, sobre todo, los motivos detrás de cada decisión.
- **`conventions.md`** — cómo se estructuran las rutas de API, cómo va la autenticación, etc.
- **`principles.md`** — las cosas que no se negocian: por ejemplo, no acceder a otros
  workspaces ni importar cosas de ellos.

**.status** es lo que controla las gates, y es el autor quien lo sugiere. Un `.status` se ve
más o menos así, con cada fase avanzando de `draft` a `approved`:

```
idea:exploring          idea:captured
plan:draft              plan:approved
requirements:draft      requirements:approved
design:draft            design:approved
tasks:draft             tasks:approved
implementation:in-progress
implementation:done
review:done
```

Detalle importante: `INDEX.md` es solo un **dashboard**, no la verdad. La verdad de en qué
punto está una spec es el `.status`.

También recomienda **IDs estables** para poder referenciar cosas dentro de los ficheros de
cada spec sin ambigüedad:

| ID | Qué es |
| --- | --- |
| `US-001` | User story |
| `FR-001` | Functional requirement |
| `NFR-001` | Non-functional requirement |
| `TD-001` | Technical decision |
| `D-001` | Product decision |
| `Q-001` | Pregunta del FAQ de implementación |
| `T1`, `T1.1` | Task |

Esto es lo que permite que el design diga "esto satisface `FR-001`" y que las tasks se
puedan trazar hacia atrás hasta el requisito que las justifica.

## Capítulo 4 — Escribir specs que funcionen

- La prueba de fuego: una spec es buena si **un agente o un humano sin contexto** puede
  leerla y hacerlo correctamente. Si hace falta el contexto de la reunión, no vale.
- **Sé específico.** No vale "que la API sea rápida": hay que dar tiempos concretos, y esa
  concreción arrastra las siguientes. Tampoco vale "gestiona los errores": hay que decir
  qué errores y qué se responde a cada uno.
- **Negative scope.** Hay que decir explícitamente lo que **NO** se debe hacer, para que el
  agente, cuando tenga dudas, no se invente el camino. Es el mismo `principles.md` del
  capítulo anterior llevado a cada spec: "no acceder a otros workspaces" es negative scope.

## Capítulo 5 — TaskFlow Pro (leído por encima)

Aquí el libro pone el ejemplo práctico: un producto entero construido con SDD, con las specs
escritas delante de ti. **No lo he copiado.** Lo he leído, pero reproducir el ejemplo sin el
proyecto delante no aporta: lo que vale del capítulo es ver el ritmo (spec aprobada → tarea
implementada → verificación), no el código.

Los capítulos 6–10 son ese mismo ejemplo desmenuzado por feature (autenticación, workspaces,
tasks, automatizaciones, notificaciones). De ahí no tengo notas.

## Capítulo 11 — SDD con Claude Code

- Empieza recomendando una **skill** dedicada a crear o actualizar el `requirements.md` de
  una feature. Y un detalle que me pareció importante: la *description* de la skill es lo que
  decide cuándo la usa el agente. Si la description es vaga, la skill no se dispara.
- Su opinión, por experiencia: los mejores resultados salen con **tres agentes**:

| Agente | Qué hace | Qué NO hace |
| --- | --- | --- |
| **Architect** | Lee todo el steering y el producto que se quiere; escribe `requirements.md` y `design.md`. | Nunca escribe código. Solo planea. |
| **Implementer** | Lee `tasks.md` y `.status`; si está en `tasks:approved`, implementa las tareas. | Si encuentra ambigüedad, tiene que **parar**. |
| **Reviewer** | Lee requirements, design, tasks y el código generado. | No implementa: solo avisa de los gaps que encuentra. |

- El libro está escrito para Claude Code, pero el patrón (steering + specs + skills +
  sub-agentes) no depende de la herramienta: es el mismo trío de contexto persistente,
  contrato aprobado y roles separados.

## Apéndice A — Plantillas listas para usar

El libro trae tres plantillas para copiar. No las pego enteras aquí (están en
[`my_notes.md`](my_notes.md), tal cual las apunté); lo que sí merece la pena es entender qué
bloque resuelve qué problema.

**`requirements.md`** — el contrato de producto.

- `Overview`, `Goals` y, sobre todo, **`Non-Goals (v1)`**: lo que no vas a construir, con el
  motivo en una línea para que no parezca un olvido.
- **User stories** (`US-xxx`) con criterios de aceptación observables y testeables.
- **Requisitos funcionales** (`FR-xxx`) escritos en un patrón fijo, que es lo que quita la
  ambigüedad:

  ```
  THE SYSTEM SHALL [comportamiento concreto]
  WHEN [disparador], THE SYSTEM SHALL [respuesta]
  WHILE [estado], THE SYSTEM SHALL NOT [acción prohibida]
  IF [condición no deseada], THE SYSTEM SHALL [mitigación]
  ```

- **NFRs** (`NFR-xxx`) con números: p95 por debajo de X ms bajo tal carga, validar un JWT en
  cada mutación, WCAG 2.1 AA…
- `Constraints`, `Decisions` (`D-xxx` con alternativas descartadas), `Questions` (`Q-xxx`
  abiertas o respondidas), un **Implementation FAQ** con las ambigüedades previsibles
  respondidas sin "depende", `Success Metrics` y una tabla de `Risks`.
- Cierra con un recordatorio: no pasar a design sin **reformular los FRs con tus palabras**;
  si algo es ambiguo, preguntar antes.

**`design.md`** — el contrato técnico.

- `Executive Summary` (la arquitectura en dos frases) y una tabla de **Requirements Mapping**
  que dice dónde se satisface cada `FR`.
- `Architecture`, `Data Model` (con la idea de que una regla de negocio que cabe en la base
  de datos va en la base de datos), `API Contract`, `Security and Permissions`, `Edge Cases`.
- `Technical Decisions` (`TD-xxx`) con la alternativa rechazada y por qué.
- `Verification Strategy`: cómo cada FR se convierte en un test.

**`tasks.md`** — el plan.

- Un **Readiness Check** antes de nada: `requirements:approved` y `design:approved` en
  `.status`, todos los Must Have cubiertos, las `Q-*` críticas respondidas, y cada tarea con
  dependencias, criterios y verificación.
- Una tabla de **Coverage** requisito → tareas, para ver de un vistazo lo que falta.
- Fases con tareas que llevan requisito, prioridad, estimación, dependencias, checklist,
  criterios de aceptación, ficheros probables y un comando de verificación **exacto**.

---

## Aviso

No tengo relación con el autor. Son notas personales sobre una versión concreta del libro y
pueden contener malentendidos. El libro es abierto y está en
<https://github.com/felipefontoura/spec-driven-development-book>; si te interesa el método,
léelo ahí.
