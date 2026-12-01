# UC-context_agents_progressive_disclosure: Optimizacion de Contexto en AGENTS.md con Progressive Disclosure

> **Trazabilidad SDD:** Derivado de la spec `specs/019_skill_agents_md_spec.md` (Requisitos: `019-RF-01`, `019-RF-04` a `019-RF-15`, `019-RNF-01` a `019-RNF-03`, `019-CL-01` a `019-CL-06`).

## 1. Ficha de Intencion
- **ID:** UC-context_agents_progressive_disclosure
- **Actor Principal:** `Developer`, `AIAgent` (`seb-agents-context`)
- **Disparador:** Invocacion explicita bajo demanda del skill `seb-agents-context` (`.agents/skills/seb-agents-context/SKILL.md`), por fuera de la maquina de estados SDD, y posterior commit documental evaluado por `git-pre-commit`.
- **Precondiciones:**
  - Repositorio local existente (con o sin `seb-harness` instalado).
  - Si `seb-harness` esta instalado, ausencia de un rol de sesion restrictivo en `.seb/ACTIVE_ROLE` (debe estar en `implementador` o limpio).
- **Invariantes de Negocio:**
  - Opera por fuera del ciclo SDD sin exigir reserva de spec, sellado ni verificacion en el proyecto destino, y sin requerir cambios en el motor Go (`019-RF-01`).
  - Cuando existe un par valido de marcadores `<!-- BEGIN seb-harness:managed -->` y `<!-- END seb-harness:managed -->` en `AGENTS.md`, el bloque gestionado permanece byte a byte intacto (`019-RF-04`, `019-CL-03`).
  - La seccion propia generada o actualizada en `AGENTS.md` (fuera del bloque gestionado) no supera `50` lineas, incluye comandos esenciales, mapa macro de maximo `5` puntos, directiva negativa explicita y tabla condicional `Cuando leer -> Ruta` (`019-RF-07`, `019-RNF-01`).
  - Se proscriben entidades o endpoints volatiles del dominio en `AGENTS.md`, reglas ya impuestas por linters/compiladores y duplicacion de `docs/constitution.md` o `MEMORY.md` (`019-RF-08`, `019-RF-09`).
  - Las guias tecnicas nuevas o actualizadas residen exclusivamente en `docs/<area>/*.md` (distintos de `docs/use-cases/`) o como archivos transversales `docs/*.md` no reservados, con un limite maximo duro de `150` lineas (directriz editorial `30` a `120` lineas), en espanol formal y sin emojis (`019-RF-10`, `019-RF-12`, `019-RNF-02`, `019-CL-05`).
  - Nunca se modifican `docs/constitution.md`, `docs/constitution.pre-seb.md`, `MEMORY.md`, `docs/use-cases/`, `specs/`, respaldos `*.pre-seb.md` ni codigo fuente (`019-RF-09`, `019-RF-11`).
  - El hook `git-pre-commit` permite commits puramente documentales bajo `docs/` aunque exista `.seb/ACTIVE_TASK`, pero exige `seb verify` ante commits mixtos con codigo fuente (`019-RF-15`, `019-CL-06`).

## 2. Diagrama de Interaccion del Sistema (SSD)
```mermaid
sequenceDiagram
    autonumber
    actor Operator as "Developer"
    participant Skill as "ContextSkill (seb-agents-context)"
    participant Hook as "GitPreCommit (git-pre-commit)"

    Operator->>Skill: "InvokeSkill(seb-agents-context)"
    Skill-->>Operator: "ValidateSessionRoleAndManagedMarkers()"
    Skill-->>Operator: "InspectProjectAndFilterAntiSlop(AGENTS.md, docs/constitution.md, manifests, *.pre-seb.md)"
    Skill-->>Operator: "WriteProgressiveContext(AGENTS.md <= 50 lines, docs/<area>/*.md <= 150 lines)"
    Skill-->>Operator: "SelfVerifyAndReport(paths, commands, markers, budgets, prunedItems)"

    Operator->>Hook: "git commit (staged: docs/**, AGENTS.md)"
    Hook-->>Operator: "AllowDocsOnlyCommit(exit code 0)"
```

## 3. Arbol de Decisiones
```mermaid
flowchart TD
    Start["Invoke seb-agents-context"] --> CheckRole{"Is restrictive seb role active?"}
    CheckRole -- "Yes" --> StopRole["Stop & instruct: .seb/bin/seb role clear"]
    CheckRole -- "No" --> CheckMarkers{"Validate seb-harness:managed markers in AGENTS.md"}
    CheckMarkers -- "Malformed" --> AbortMarkers["Do not modify AGENTS.md & emit diagnostic"]
    CheckMarkers -- "Valid or Absent" --> Scan["Surgical scan (manifests, constitution, MEMORY, *.pre-seb.md read-only, code samples)"]
    Scan --> Filter["Apply 4 Anti-AI-Slop pruning gates"]
    Filter --> HasPatterns{"Non-trivial technical patterns outside linters?"}
    HasPatterns -- "Yes" --> WriteDocs["Create/update cohesive guides in docs/<area>/*.md or docs/*.md (<= 150 lines)"]
    HasPatterns -- "No" --> SkipDocs["Do not create empty or generic docs/ files"]
    WriteDocs --> WriteAgents["Update project section in AGENTS.md (<= 50 lines) preserving managed block"]
    SkipDocs --> WriteAgents
    WriteAgents --> Verify["Self-verify paths, commands, markers & budgets -> Emit summary"]
```

## 4. Caminos Alternativos y Catalogo de Errores
| Error Code | Causa Raiz | Respuesta / Efecto |
| :--- | :--- | :--- |
| `RESTRICTIVE_ACTIVE_ROLE` | Existe un rol activo en `.seb/ACTIVE_ROLE` distinto de `implementador` (ej. `seb-iniciador`, `seb-verificador`) | Detencion previa a cualquier escritura indicando ejecutar `.seb/bin/seb role clear` (`019-RF-14`) |
| `MALFORMED_MANAGED_MARKERS` | `AGENTS.md` contiene marcadores `BEGIN`/`END` incompletos, invertidos o duplicados | Preservacion intacta de `AGENTS.md` y emision de diagnostico explicito (`019-RF-05`) |
| `MISSING_CONSTITUTION_OR_USE_CASES` | Proyecto con `seb-harness` recien instalado sin `docs/constitution.md` ni `docs/use-cases/README.md` | Omision de rutas inexistentes en el mapa de `AGENTS.md` (cero enlaces rotos) y aviso en el resumen final (`019-CL-02`) |
| `NO_SEB_HARNESS_PRESENT` | Repositorio sin `seb-harness` ni marcadores gestionados | Generacion de `AGENTS.md` y guias `docs/` sin inyectar marcadores del arnes ni referenciar artefactos inexistentes (`019-CL-01`) |
| `MIXED_DOCS_AND_CODE_COMMIT` | Commit staged combina archivos en `docs/` con codigo fuente estando activa una tarea en `.seb/ACTIVE_TASK` | `git-pre-commit` no exime el commit y exige validacion determinista via `seb verify` (`019-CL-06`) |

## 5. Postcondiciones y Efectos Secundarios
- **Estado Persistido:** Seccion propia optimizada en `AGENTS.md` (`<= 50` lineas, bloque `seb-harness:managed` intacto si existia) y guias tecnicas cohesivas en `docs/<area>/*.md` o `docs/*.md` (`<= 150` lineas) cuando existan patrones reales verificables. Los respaldos `*.pre-seb.md`, `docs/constitution.md`, `MEMORY.md`, `docs/use-cases/` y `specs/` permanecen intactos.
- **Eventos Emitidos:** Resumen final conciso con archivos creados/modificados, contenido podado o migrado y resultado de la auto-verificacion.
- **Auditoria:** Sin modificacion obligatoria de `.seb/seb.lock` ni `.seb/seb-audit.db` por operar fuera de la maquina de estados SDD.
