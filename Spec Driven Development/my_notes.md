# FOUNDATIONS
## Chapter 1: The Problem Nobody Talks About
Aquí básicamente menciona que ya todos los LLMs van a toda hostia, lo que hace falta es poner control a ese cohete, y menciona el coste que conlleva pues hacer rework, o varias iteraciones de trabajo, por no hacerse bien a la primera.

La memoria del agente es corta, no se mantiene entre sesiones, así que para eso están los specs, se planifican para que un agente pueda acceder a ellos entre sesiones, y recordar lo que se planeó en una reunion.

## Chapter 2: What Is Spec-Driven Development
Construir software pero con una estrcutura y planificacion previamente acordada.
El SSD organiza la tarea en 7 fases.
IDEA y PLAN le dan forma a la tarea antes de empezarla. (estos son opcionales)
REQUIREMENTS, DESIGN y TASKS escriben esa spec, y cada uno de ellos debe acabar siendo aprobado por humano
IMPLEMENTATION y REVIEW hacen que la spec aprobada, se convierta en código verificado.

Idea y plan son opcionales, para una pequeña y sencilla feature no hacen falta. 
En Requirements se especifica que es lo que significa "Done", en frases que alguien no techy podría entender, lo tech va a la siguiente fase
Design es para los techy nerds, explica por qué usar una tech u otra, un tipo de import u otro, lo que sea, esto es para que en dos sesiones en otra semana el agente no se olvide de que usamos un tipo de import o de libraría de iconos por un motivo, no simplemente porque si.
en Tasks es donde se desgrana la tarea para ir poco a poco y verificando que todo va bien.

El libro menciona las "gates" que son como puertas que estan bloqueadas hasta que un humano lo valide, osea no puedes cruzar puerta y empezar a implementar sin que el humano valide el plan antes, algo así.

Cuando no usar SDD? cuando lo que se vaya a añadir se puede explicar en una línea, no hace falta.

## Chapter 3: The Anatomy of a Specification
structure de carpetas: 
.ai/
  steering/               # reusable project context
    product.md            # vision, users, what it is NOT
    tech-stack.md         # stack, versions, why each
    conventions.md        # code style, naming, errors
    principles.md         # non-negotiable rules
  sdd/
    INDEX.md              # spec dashboard (not truth)
    PLAN.md               # product plan (optional)
    ideas/
      001-explored-idea.md
    specs/
      001-feature-name/
        .status           # the gate: single source
        requirements.md   # WHAT: product contract
        design.md         # HOW: technical contract
        tasks.md          # HOW MUCH: the plan
        review.md         # verification with evidence
        decisions.md      # decision log (optional)

Y fuera de .ai debe haber un agents.md 

"Steering" es donde se meten cosas de memoria que sobreviven a la session.
product.md que hace el producto, para quien es, y que deliberadamente NO hace.
tech-stack.md pues el tech stack, y los motivos detrás de las decisiones, racionalmente.
conventions.md como las api routes son estructuradas, authentication, etc
principles.md cosas clave a tener en cuenta, como, no acceder.a otros worspace ni importar de ellos, cosas así.

lo de .status, es algo que sugiere el autor de esta documentación, que es lo que controla los "gates", por ejemplo un fichero .status se vería como:
idea:exploring        idea:captured
plan:draft            plan:approved
requirements:draft    requirements:approved
design:draft          design:approved
tasks:draft           tasks:approved
implementation:in-progress
implementation:done
review:done

algo así indicando en que punto está cada paso de la spec.

tb recomienda usar IDs estabels para escribir docu dentro de los ficheros de cada spec:
US-001	User story
FR-001	Functional requirement
NFR-001	Non-functional requirement
TD-001	Technical decision
D-001	Product decision
Q-001	Implementation FAQ question
T1, T1.1	Task

## Chapter 4: Writing Effective Specs
Una spec es buena si un agente o humano sin contexto puede leerlo, y hacerlo correctamente.
Debes ser especifico, no vale decir, que la api sea rapida, debes especificar tiempos concretos, y eso llevará a otras concreciones, no vale con decir, handle errors, debes ser especifico.
Hay que usar el negative scope, para evitar que un agente en caso de dudas tome esos caminos, decir que NO debe hacer.

# PART II: IN PRACTICE — TASKFLOW PRO
## Chapter 5: The TaskFlow Pro Project

Aqui el libro pone un ejemplo practico de un producto siendo construido con sdd el cual no voy a copiar simplemente voy a leer.

# PART III: EXECUTING WITH AGENTS

## Chapter 11: SDD with Claude Code
Recomienda crear una skill, que sea una encargada de create or update requirements.md para una feature.
La description será muy importante para indicar cuando debe usar la skill el agente.

Por la opinión del escritor, en su experiencia los mejores resultados vienen cuando usa 3 agentes
Arquitect, lee todo el steering y el producto que se quiere, crea requirements.md y design.md. nunca escribe codigo, solo planea
Implementer: lee tasks.md y .status y si está tasks:approved implementa las tareas. Hay que indicarle que pare cuando haya ambigüedad
Reviewer: lee los requirements, design y tasks y el codigo generado, y avisa si encuentra algún gap.

# Ready To Use Templates:
requirements.md:
# [Feature], Requirements

**Status:** draft
**Version:** 1.0
**Author:** [name]
**Date:** [YYYY-MM-DD]

## Overview
[One paragraph: what the feature does, why now, who it's for.]

## Goals
- [Measurable goal 1]
- [Measurable goal 2]

## Non-Goals (v1)
- [What you will NOT build — be explicit]
- [An item that might look like an oversight + a one-line reason]

## User Stories

### US-001: [Title]
**As a** [persona],
**I want to** [action],
**so that** [benefit].

**Acceptance criteria:**
- [ ] [Observable, testable criterion]
- [ ] [Edge-case criterion]

## Functional Requirements

### FR-001: [Name] (Must Have) — US-001
THE SYSTEM SHALL [specific, unambiguous behavior].

### FR-002: [Name] (Must Have) — US-001
WHEN [trigger], THE SYSTEM SHALL [response].

### FR-003: [Name] (Should Have) — US-002
WHILE [state], THE SYSTEM SHALL NOT [prohibited action].

### FR-004: [Name] (Must Have) — US-001
IF [unwanted condition], THE SYSTEM SHALL [mitigation].

## Non-Functional Requirements

### NFR-001: Performance
THE SYSTEM SHALL respond to [operation] in under [X]ms at p95
for [load condition].

### NFR-002: Security
THE SYSTEM SHALL [specific behavior, e.g. "validate a signed JWT on every mutation before any business logic"].

### NFR-003: Accessibility
THE SYSTEM SHALL meet WCAG 2.1 AA for all new components.

## Constraints
- **Technology:** [e.g. "use the existing PostgreSQL instance"]
- **Timeline:** [e.g. "ship before [date], for [event]"]
- **Compliance:** [e.g. "PII encrypted at rest"]

## Decisions

### D-001: [Title]
**Decision:** [what was decided]
**Rationale:** [why; what problem it solves]
**Alternatives considered:** [what was evaluated and rejected]

## Questions

### Q-001 (open|answered): [question that blocks approval]

## Implementation FAQ

**Q: [Anticipated ambiguity — cascades, conflicting states]**
A: [Explicit answer, no "it depends"]

**Q: [Access/visibility edge case]**
A: [Who sees what, under which conditions]

## Success Metrics
- [ ] [Verifiable metric]

## Risks

| Risk    | Likelihood   | Impact       | Mitigation |
| ------- | ------------ | ------------ | ---------- |
| [R-001] | Low/Med/High | Low/Med/High | [action]   |

## Confirm before building
Do not advance to design until you restate the FRs in your own words. If any criterion is ambiguous, ask first.

design.md:
# [Feature], Design

**Status:** draft
**Requirements:** @requirements.md

## Executive Summary
[The architecture in two sentences.]

## Requirements Mapping

| Requirement | Decision / design section       |
| ----------- | ------------------------------- |
| FR-001      | [where and how it is satisfied] |
| FR-002      | [...]                           |

## Architecture
[Components/modules and responsibilities. A diagram if it helps.]

## Data Model
[Schema with constraints. A business rule that fits in the database goes in the database.]

## API Contract
[Endpoints, inputs, outputs, error codes.]

## Security and Permissions
[Who can do what; where the check happens.]

## Edge Cases
- [Concurrency, invalid states, removed resources...]

## Technical Decisions

### TD-001: [Title]
**Decision:** [what]
**Rationale:** [why]
**Alternatives:** [what was rejected and why]

## Verification Strategy
[How each FR becomes a test; commands.]

## Risks and Mitigations
[What could go wrong with this approach.]


tasks.md:
# [Feature], Tasks

**Status:** draft
**Total estimate:** [X days]

## Readiness Check
- [ ] requirements:approved and design:approved in .status
- [ ] Every Must Have covered by at least one task
- [ ] Critical questions (Q-*) answered
- [ ] Every task has dependencies, criteria, and verification

## Coverage

| Requirement | Tasks |
| ----------- | ----- |
| FR-001      | T1.1  |

## Phase 1: [Name] ([time])

### T1.1: [Title]
**Requirement:** FR-001 · **Priority:** P0
**Estimate:** [2-4h] · **Dependencies:** [—|T…]
- [ ] [Work checklist item]
- [ ] [Tests alongside — not a separate task]

**Acceptance criteria:**
- [Observable, independently testable]

**Likely files:**
- `path/file.ts`

**Verification:** `[exact command]` (or manual/N-A, stated)

## Phase dependencies
[Diagram or list.]