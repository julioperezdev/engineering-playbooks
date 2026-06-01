# Engineering Playbooks

Repositorio de playbooks, skills, prompts, templates e instrucciones reutilizables para acelerar el desarrollo de software con apoyo de IA y buenas prácticas de ingeniería.

Este repositorio nace con foco inicial en:
- specification documents,
- backend development,
- backend architecture,
- observabilidad,
- validación de DTOs,
- convenciones de commits,
- promoción entre entornos con RFC y cherry-picks.

Con el tiempo, el alcance crecerá para incluir también:
- frontend,
- QA,
- análisis funcional,
- DevOps,
- documentación técnica,
- automatización de flujos de entrega.

---

## Objetivo

Centralizar conocimiento práctico y reusable para que desarrolladores, analistas, QA, DevOps y agentes de IA puedan trabajar con criterios consistentes, outputs más claros y entregables listos para ejecutar.

La idea no es solo guardar documentación, sino construir una biblioteca viva de:
- instrucciones,
- skills,
- estándares,
- plantillas,
- ejemplos,
- checklists,
- prompts reutilizables.

---

## Qué contiene este repositorio

Este repositorio puede incluir, entre otras cosas:

- **Skills** para tareas específicas
- **AGENTS.md** con comportamiento general del agente
- **Instrucciones globales** del repositorio
- **Prompts reutilizables**
- **Templates** de documentos y código
- **Checklists** de calidad
- **Ejemplos de implementación**
- **Scripts auxiliares** para tareas repetitivas

---

## Casos de uso esperados

Ejemplos de uso que este repositorio busca cubrir:

### Documentación y especificaciones
- creación de specification documents,
- revisión de specs incompletos,
- generación de `spec.md`, `plan.md` y `tasks.md`,
- detección de ambigüedades, riesgos y criterios faltantes.

### Backend
- generación de estructuras base en Spring Boot,
- arquitectura backend por dominios,
- creación de DTOs request/response,
- validaciones con Bean Validation,
- diseño de controllers delgados,
- separación entre dominio, aplicación e infraestructura.

### Observabilidad
- logs estructurados,
- logs fáciles de consultar en CloudWatch Logs Insights,
- patrones de audit trail,
- consultas reutilizables para debugging y monitoreo.

### Flujo de entrega
- commits consistentes,
- paquetes de promoción entre entornos,
- cherry-picks controlados,
- relación entre commits, RFCs y despliegues.

### Expansión futura
- frontend patterns,
- QA test cases y strategy checklists,
- DevOps runbooks,
- documentación funcional,
- handoff entre roles.

---

## Estructura sugerida

```text
.
├── README.md
├── AGENTS.md
├── instructions/
│   ├── repository.instructions.md
│   ├── java.instructions.md
│   ├── docs.instructions.md
│   └── release.instructions.md
├── agents/
│   ├── spec-architect.agent.md
│   └── release-manager.agent.md
├── prompts/
│   ├── create-spec.prompt.md
│   └── create-release-package.prompt.md
├── implementations/
│   ├── specification-document/
│   │   ├── SKILL.md
│   │   ├── templates/
│   │   └── checklists/
│   ├── backend-architecture-springboot/
│   │   ├── SKILL.md
│   │   ├── examples/
│   │   └── checklists/
│   ├── structured-logging-cloudwatch/
│   │   ├── SKILL.md
│   │   ├── queries/
│   │   └── templates/
│   ├── spring-dto-validator/
│   │   ├── SKILL.md
│   │   └── templates/
│   ├── commit-guidelines/
│   │   ├── SKILL.md
│   │   ├── templates/
│   │   ├── examples/
│   │   └── checklists/
│   └── release-cherrypick-rfc/
│       ├── SKILL.md
│       ├── templates/
│       └── scripts/
├── templates/
│   ├── spec.template.md
│   ├── plan.template.md
│   ├── tasks.template.md
│   └── rfc.template.md
└── docs/
    ├── conventions/
    ├── examples/
    └── roadmaps/
```

---

## Filosofía del repositorio

Este repositorio sigue algunos principios base:

1. **Reutilización por encima de improvisación**  
   Lo que se repite más de una vez debería poder estandarizarse.

2. **Outputs listos para usar**  
   Siempre que sea posible, los resultados deben ser copy-paste-ready.

3. **Separación clara de responsabilidades**  
   No mezclar reglas globales, skills específicos, prompts y templates.

4. **Enfoque pragmático**  
   El objetivo es ayudar a construir y entregar software real, no documentación académica.

5. **Compatibilidad con humanos y agentes**  
   Los artefactos deben servir tanto para equipos como para asistentes de IA.

6. **Evolución continua**  
   Este repositorio está pensado para crecer con nuevas disciplinas y mejores prácticas.

---

## Primeros módulos sugeridos

Los primeros módulos que tiene sentido crear en este repositorio son:

- `specification-document`
- `backend-architecture-springboot`
- `structured-logging-cloudwatch`
- `spring-dto-validator`
- `commit-guidelines`
- `release-cherrypick-rfc`

Estos cubren una base muy útil para documentación, backend y delivery.

---

## Cómo usar este repositorio

La idea es que cada skill o guía tenga:

- una descripción clara,
- cuándo usarla,
- entradas esperadas,
- salidas esperadas,
- reglas,
- checklist de calidad,
- ejemplos o templates asociados.

Esto permite que una persona o un agente pueda encontrar rápidamente el artefacto correcto según la tarea.

---

## Público objetivo

Este repositorio está pensado para:

- backend developers,
- frontend developers,
- technical leads,
- QA engineers,
- DevOps engineers,
- analistas funcionales,
- personas que trabajan con agentes o asistentes de IA en el ciclo de desarrollo.

---

## Convención general para nuevos skills

Cada nuevo skill debería:

- resolver una tarea concreta,
- tener nombre claro y específico,
- incluir `SKILL.md`,
- tener ejemplos o templates si aplica,
- evitar mezclar múltiples responsabilidades,
- describir con claridad cuándo se debe usar.

---

## Roadmap tentativo

### Fase 1
- specification documents
- backend spring boot
- dto + validation
- structured logging
- commit conventions
- release package por RFC

### Fase 2
- patterns de frontend
- testing y QA checklists
- documentación funcional
- handoff entre roles

### Fase 3
- DevOps runbooks
- CI/CD templates
- arquitectura de microservicios
- observabilidad avanzada
- seguridad y compliance playbooks

---

## Contribución

Cuando se agregue un nuevo skill, prompt o template, se recomienda validar:

- ¿resuelve una necesidad real y repetible?
- ¿tiene una estructura clara?
- ¿es reutilizable?
- ¿evita ambigüedad?
- ¿incluye ejemplos o templates útiles?
- ¿está alineado con las convenciones del repo?

---

## Estado del repositorio

En construcción.  
El enfoque inicial estará en documentación técnica, backend y flujos de entrega, con expansión progresiva hacia frontend, QA, análisis funcional y DevOps.

---

## Licencia

Definir según el uso del repositorio:
- privado/interno,
- open source,
- o licencia propietaria.
