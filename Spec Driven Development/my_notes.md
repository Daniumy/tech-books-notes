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