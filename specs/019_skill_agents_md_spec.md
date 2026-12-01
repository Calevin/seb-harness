# Spec 019 — Skill `seb-agents-context` de Generación y Optimización de AGENTS.md con Progressive Disclosure

- **Tarea ID:** `019`
- **Identificador:** `skill_agents_md`
- **Origen:** Prosa (diseño colaborativo con el autor y ejemplos de referencia `tmp/AGENTS_BAD.md`, `tmp/AGENTS_GOOD.md`, `tmp/AGENTS_VERY_GOOD.md`)
- **Estado:** `APROBADA`
- **Afecta-UC:** `nuevo`, `UC-brownfield_context_assimilation`, `UC-provisioning_harness_uninstall`

## 1. Contexto y Objetivo (El POR QUÉ)

En proyectos asistidos por agentes de IA, los archivos `AGENTS.md` tienden a degradarse rápidamente en documentos extensos y monolíticos cargados de entidades volátiles del dominio, detalles redundantes con el código o reglas ya impuestas por linters (*AI slop* y *context rot*). Al cargarse en cada sesión, ese ruido desperdicia ventana de contexto, incrementa costos y reduce la precisión del agente en tareas acotadas.

Por otro lado, `seb-harness` ya gestiona un bloque delimitado dentro de `AGENTS.md` (`<!-- BEGIN seb-harness:managed -->` ... `<!-- END seb-harness:managed -->`) y una estructura documental propia (`docs/constitution.md`, `MEMORY.md` y `docs/use-cases/`), pero carece de un skill utilitario que ayude al desarrollador a construir y mantener la sección propia del proyecto en `AGENTS.md` junto con guías técnicas complementarias bajo `docs/` (`docs/<area>/*.md` y guías transversales `docs/*.md`) aplicando **Progressive Disclosure** sin generar duplicación ni conflictos (*split-brain*) con el arnés.

El objetivo de esta especificación es incorporar el skill **`seb-agents-context`** distribuido por `seb-harness`, ejecutable bajo demanda por fuera del ciclo de estados SDD y sin modificar el motor Go, que cree o actualice directamente la sección propia de `AGENTS.md` y los documentos técnicos cohesivos necesarios bajo `docs/` en español, respetando intacto el bloque gestionado del arnés, eximiendo esa documentación en el hook `pre-commit` y evitando tanto la sobrecarga de contexto como el *AI slop*.

## 2. Actores y Usuarios

- **Desarrollador / Mantenedor del Proyecto:** Invoca explícitamente el skill `seb-agents-context` fuera del ciclo SDD cuando inicia un proyecto, incorpora `seb-harness` sobre un repositorio existente o necesita auditar y podar su `AGENTS.md` y su documentación técnica en `docs/`.
- **Agente de IA (Ejecutor del Skill):** Inspecciona quirúrgicamente el repositorio, aplica los filtros anti-slop y de carga progresiva, escribe directamente los cambios en `AGENTS.md` y en guías técnicas bajo `docs/`, verifica la validez de rutas/marcadores y presenta un resumen conciso de lo realizado.
- **Agentes de IA Consumidores:** Leen el `AGENTS.md` resultante al inicio de futuras sesiones y cargan únicamente los documentos de `docs/` relevantes a la tarea en curso según el enrutador condicional.
- **Sistema de Aprovisionamiento del Arnés y Hook `pre-commit`:** Instalan, actualizan y desinstalan `seb-agents-context` junto con el resto del payload de `seb-harness` en proyectos destino y en modo dogfooding (`--self`), y permiten commits puramente documentales bajo `docs/`.

## 3. Historias de Usuario

- **019-HU-01:** Como desarrollador que usa `seb-harness` en múltiples proyectos, quiero invocar `seb-agents-context` bajo demanda fuera del ciclo SDD para generar o actualizar directamente mi `AGENTS.md` aplicando Progressive Disclosure y mantener un contexto mínimo, actualizado y libre de *AI slop*.
- **019-HU-02:** Como mantenedor de un repositorio gobernado por `seb-harness`, quiero que `seb-agents-context` conviva sin fricción con el bloque gestionado `seb-harness:managed`, `docs/constitution.md`, `MEMORY.md`, `docs/use-cases/` y el hook `pre-commit` para evitar fuentes de verdad duplicadas, bloqueos innecesarios o sobrescrituras destructivas.
- **019-HU-03:** Como desarrollador de proyectos con convenciones técnicas específicas por capa o transversales, quiero que `seb-agents-context` extraiga dichas convenciones a guías cohesivas en `docs/<area>/*.md` y `docs/*.md` referenciadas mediante condiciones de disparo desde `AGENTS.md` para que los agentes lean solo la documentación relevante a cada tarea.

## 4. Definiciones de Dominio (Opcional)

- **Progressive Disclosure (Carga Progresiva):** Estrategia de diseño de contexto donde `AGENTS.md` contiene únicamente directivas transversales mínimas y un mapa de enrutamiento condicional, delegando las convenciones detalladas y ejemplos de código a archivos temáticos que el agente solo lee cuando su tarea actual los requiere.
- **Bloque Gestionado (`seb-harness:managed`):** Segmento de `AGENTS.md` delimitado por `<!-- BEGIN seb-harness:managed -->` y `<!-- END seb-harness:managed -->`, propiedad exclusiva del instalador y desinstalador de `seb-harness`.
- **Sección Propia del Proyecto en `AGENTS.md`:** Todo contenido de `AGENTS.md` ubicado fuera de los marcadores del bloque gestionado, perteneciente al proyecto consumidor.
- **Documentación Técnica bajo `docs/`:** Conjunto de archivos Markdown cohesivos organizados en subdirectorios por dominio o capa técnica (`docs/<area>/*.md`, por ejemplo `docs/backend/`, `docs/database/`, `docs/testing/`) y/o guías transversales directas en `docs/*.md` (excluyendo siempre los archivos reservados del arnés: `docs/constitution.md`, `docs/constitution.pre-seb.md` y todo `docs/use-cases/`).
- **AI Slop / Context Rot:** Prosa genérica, información deducible trivialmente de manifiestos o linters, o listados de entidades y clases volátiles del negocio que inflan el contexto y se desactualizan con cada cambio del código.

## 5. Requisitos Funcionales (Criterios de Aceptación en EARS)

- **019-RF-01 (Ubiquitous):** EL SISTEMA DEBE proveer el skill dedicado **`seb-agents-context`** ubicado en `.agents/skills/seb-agents-context/SKILL.md` (junto con sus plantillas o guías de referencia si aplican), diseñado para ejecutarse bajo demanda por fuera de la máquina de estados SDD (sin requerir reserva de spec, sellado ni verificación en el proyecto donde se invoca) y sin requerir modificaciones en el motor Go.
- **019-RF-02 (Event-Driven):** CUANDO se ejecuta la instalación o actualización del arnés sobre un proyecto destino o en modo dogfooding (`--self`), EL SISTEMA DEBE instalar o sobrescribir íntegramente `.agents/skills/seb-agents-context/` con su versión vigente sin requerir intervención manual y sin alterar la documentación técnica propia existente en `docs/`.
- **019-RF-03 (Event-Driven):** CUANDO se ejecuta la desinstalación estándar (sin `--purge`) del arnés sobre un proyecto destino, EL SISTEMA DEBE remover `.agents/skills/seb-agents-context/` junto con los demás artefactos provistos por el arnés dentro de `.agents/` (respetando `--dry-run` sin modificar disco), conservando intactos la sección propia de `AGENTS.md` y toda la documentación técnica generada en `docs/`.
- **019-RF-04 (State-Driven):** MIENTRAS `AGENTS.md` contenga un par válido de marcadores `<!-- BEGIN seb-harness:managed -->` y `<!-- END seb-harness:managed -->`, EL SISTEMA DEBE preservar byte a byte intacto todo el bloque delimitado por ambos marcadores (inclusive), limitando sus modificaciones exclusivamente a la sección propia del proyecto.
- **019-RF-05 (Unwanted Behavior):** SI `AGENTS.md` presenta marcadores de bloque gestionado malformados (apertura sin cierre, cierre sin apertura, orden invertido o múltiples pares), ENTONCES EL SISTEMA DEBE abstenerse de modificar `AGENTS.md` y emitir un diagnóstico explícito indicando la anomalía detectada.
- **019-RF-06 (Event-Driven):** CUANDO el usuario invoca `seb-agents-context` sobre un repositorio, EL SISTEMA DEBE ejecutar de forma directa (sin pausas de confirmación intermedia) el reconocimiento quirúrgico del proyecto, la creación o actualización de la sección propia de `AGENTS.md` y de las guías técnicas necesarias en `docs/`, y entregar al finalizar un resumen conciso de archivos modificados, archivos creados y contenido podado o migrado.
- **019-RF-07 (Ubiquitous):** EL SISTEMA DEBE estructurar la sección propia de `AGENTS.md` siguiendo Progressive Disclosure estricto: comandos esenciales de desarrollo y verificación, mapa macro de arquitectura en un máximo de 5 puntos, una directiva negativa explícita indicando no leer toda la documentación por adelantado, y un enrutador condicional con condiciones de disparo ("Cuándo leer -> Ruta") hacia la documentación pertinente.
- **019-RF-08 (Ubiquitous):** EL SISTEMA DEBE aplicar filtros explícitos anti-AI-Slop y anti-context-rot al redactar `AGENTS.md` y las guías en `docs/`: prohibir referencias a nombres de entidades, clases o endpoints volátiles del negocio en `AGENTS.md`; omitir reglas de estilo o formato que ya impongan automáticamente linters, formatters o compiladores declarados en el proyecto; y omitir información trivialmente inferible de manifiestos estándar.
- **019-RF-09 (Ubiquitous):** EL SISTEMA DEBE integrarse sin duplicación con la documentación existente de `seb-harness`: utilizar `docs/constitution.md` y `MEMORY.md` como fuentes de verdad de solo lectura (sin repetir sus reglas normativas ni callejones sin salida), incluir en el enrutador de `AGENTS.md` una única entrada hacia `docs/use-cases/README.md` cuando exista documentación funcional (sin enumerar archivos `UC-*.md` individuales), y prohibir estrictamente toda escritura sobre `docs/constitution.md`, `docs/constitution.pre-seb.md`, `MEMORY.md`, `docs/use-cases/` y `specs/`.
- **019-RF-10 (Event-Driven):** CUANDO el reconocimiento del repositorio identifica convenciones técnicas o patrones no triviales verificables en el código real que no son cubiertos por linters ni pertenecen a `docs/constitution.md` o `docs/use-cases/`, EL SISTEMA DEBE generar o actualizar guías cohesivas por unidad de tarea en subdirectorios `docs/<area>/*.md` y/o archivos transversales directos en `docs/*.md` basados exclusivamente en evidencia existente del código; en ausencia de tales patrones, DEBE abstenerse de crear archivos o directorios vacíos o genéricos.
- **019-RF-11 (Event-Driven):** CUANDO el proyecto ya contiene un `AGENTS.md` con instrucciones previas o archivos de respaldo `*.pre-seb.md` (`AGENTS.pre-seb.md`, `CLAUDE.pre-seb.md`, `GEMINI.pre-seb.md`), EL SISTEMA DEBE auditar el contenido existente, leer los respaldos `*.pre-seb.md` estrictamente en solo lectura (sin modificarlos ni eliminarlos para preservar la reversibilidad de la desinstalación), podar entradas redundantes o volátiles, migrar las convenciones técnicas detalladas vigentes a guías cohesivas en `docs/` y conservar las directivas manuales válidas del proyecto.
- **019-RF-12 (Ubiquitous):** EL SISTEMA DEBE redactar toda la prosa, encabezados, descripciones y condiciones de disparo en `AGENTS.md` y en las guías generadas bajo `docs/` estrictamente en español formal y conciso, manteniendo comandos CLI, rutas y fragmentos de sintaxis o identificadores de código en su idioma original, con prohibición absoluta de emojis.
- **019-RF-13 (Event-Driven):** CUANDO concluye la escritura de `AGENTS.md` y las guías en `docs/`, EL SISTEMA DEBE ejecutar una auto-verificación previa al cierre que compruebe: (1) existencia física en disco de todas las rutas de archivos y directorios referenciados, (2) correspondencia real de todos los comandos listados con los manifiestos o configuración del proyecto, (3) integridad intacta de los marcadores `seb-harness:managed` cuando existan, y (4) cumplimiento estricto de los límites de longitud definidos.
- **019-RF-14 (Unwanted Behavior):** SI el repositorio cuenta con `seb-harness` instalado y existe un rol activo de sesión que restrinja la escritura sobre `AGENTS.md` o `docs/` (por ejemplo `seb-iniciador`, `seb-verificador` o `seb-especificador`), ENTONCES EL SISTEMA DEBE detectar la restricción antes de escribir e informar al usuario el comando `.seb/bin/seb role clear` para restablecer el rol de sesión.
- **019-RF-15 (Event-Driven):** CUANDO se realiza un commit de Git que incluye exclusivamente artefactos SDD/harness y/o archivos de documentación bajo `docs/` (sin cambios en código fuente ni configuración de aplicación), el hook `pre-commit` DEBE permitir el commit documental sin exigir la ejecución de `seb verify` aunque exista una tarea activa en `.seb/ACTIVE_TASK`.
- **019-RF-16 (Event-Driven):** CUANDO finaliza la ejecución del skill `seb-iniciador`, EL SISTEMA DEBE sugerir al usuario la ejecución opcional de `seb-agents-context` para construir u optimizar la sección propia de `AGENTS.md` con Progressive Disclosure, manteniendo sin cambios el bloque gestionado de `AGENTS.md`.

## 6. Requisitos No Funcionales (Verificables)

- **019-RNF-01 (Presupuesto de contexto en `AGENTS.md`):** La sección propia del proyecto en `AGENTS.md` generada o actualizada por `seb-agents-context` (excluyendo el bloque `seb-harness:managed`) DEBE tener un límite máximo estricto de `50` líneas.
- **019-RNF-02 (Cohesión y tope de guías en `docs/`):** Cada archivo técnico generado bajo `docs/` (`docs/<area>/*.md` o `docs/*.md` transversal) DEBE cubrir una unidad de tarea cohesiva con un límite máximo duro de `150` líneas, adoptando la franja de `30` a `120` líneas como directriz editorial para evitar tanto micro-archivos triviales de reglas aisladas como documentos monolíticos.
- **019-RNF-03 (Agnosticismo de modelo y entorno):** El skill `seb-agents-context` DEBE permanecer completamente desacoplado de cualquier modelo de LLM o IDE específico, utilizando únicamente instrucciones universales y herramientas estándar de inspección y edición local.
- **019-RNF-04 (Idempotencia de aprovisionamiento):** Ejecutar la instalación o actualización del arnés dos o más veces consecutivas sobre el mismo proyecto destino (o en modo `--self`) DEBE producir archivos idénticos en `.agents/skills/seb-agents-context/` y `.agents/hooks/git-pre-commit` sin efectos secundarios sobre los documentos del proyecto.

## 7. Casos Límite (Edge Cases)

- **019-CL-01 (Repositorio sin `seb-harness` o sin bloque gestionado):** Si `seb-agents-context` se ejecuta sobre un proyecto cuyo `AGENTS.md` carece de marcadores `seb-harness:managed` o que no posee `docs/constitution.md`, `MEMORY.md` ni `docs/use-cases/`, DEBE generar o actualizar `AGENTS.md` y las guías necesarias bajo `docs/` omitiendo referencias a artefactos inexistentes y sin inyectar marcadores del arnés.
- **019-CL-02 (Proyecto con `seb-harness` recién instalado sin `docs/constitution.md` ni `docs/use-cases/`):** Si existe el bloque gestionado pero aún no se ha ejecutado `seb-iniciador` ni `seb-documentador`, `seb-agents-context` NO DEBE incluir enlaces rotos a archivos inexistentes en el mapa de `AGENTS.md` y DEBE señalar en el resumen final la ausencia de `docs/constitution.md`.
- **019-CL-03 (Contenido propio antes y después del bloque gestionado):** Si `AGENTS.md` contiene texto del proyecto tanto encima de `<!-- BEGIN seb-harness:managed -->` como debajo de `<!-- END seb-harness:managed -->`, `seb-agents-context` DEBE preservar el bloque gestionado sin alteración alguna al reorganizar la sección propia.
- **019-CL-04 (Proyecto mínimo sin convenciones complejas):** Si el repositorio corresponde a un script, librería o CLI pequeño sin patrones arquitectónicos complejos, `seb-agents-context` DEBE generar únicamente la sección propia compacta en `AGENTS.md` sin crear subdirectorios ni archivos vacíos en `docs/`.
- **019-CL-05 (Protección de archivos y carpetas reservadas en `docs/`):** Ninguna guía generada por `seb-agents-context` DEBE escribirse dentro de `docs/use-cases/` ni modificar `docs/constitution.md` o `docs/constitution.pre-seb.md`; las guías nuevas solo se ubican en subdirectorios temáticos `docs/<area>/*.md` (distintos de `use-cases`) o como archivos transversales directos `docs/*.md` no reservados.
- **019-CL-06 (Commit mixto con documentación en `docs/` y código fuente):** Si un commit staged contiene archivos bajo `docs/` junto con modificaciones de código fuente mientras existe una tarea activa en `.seb/ACTIVE_TASK`, el hook `pre-commit` NO DEBE eximir el commit y DEBE exigir la verificación determinista mediante `seb verify`.

## 8. Fuera de Alcance (Out of Scope)

- Modificaciones al motor Go (`engine/`), incluyendo el registro de un nuevo rol canónico en `seb guard` o cambios en `seb role` / `seb status` / `seb help`.
- Modificaciones al contenido del bloque gestionado `<!-- BEGIN seb-harness:managed -->` ... `<!-- END seb-harness:managed -->` en `AGENTS.md`.
- Generación opcional de archivos `AGENTS.md` anidados por subdirectorio en monorepos multi-stack.
- Reemplazar a `seb-iniciador` en la generación o actualización de `docs/constitution.md`, o a `seb-documentador` en la gestión de `docs/use-cases/`.
- Ejecutar `seb-agents-context` como una fase obligatoria dentro de la máquina de estados SDD o de `seb-fast-task`.
- Modificar código fuente de la aplicación, tests, configuración de linters o eliminar respaldos `*.pre-seb.md` del proyecto analizado.

## 9. Criterios de Finalización (Definition of Done)

- Todos los requisitos (`019-RF-01` a `019-RF-16`), requisitos no funcionales (`019-RNF-01` a `019-RNF-04`) y casos límite (`019-CL-01` a `019-CL-06`) cuentan con verificación programática en `[PASA]` ejecutada mediante `.seb/bin/seb verify skill_agents_md`.
- La suite completa de tests Go (`go test ./...`) y `go vet ./...` pasan sin errores ni omisiones (`t.Skip`).
- Cero violaciones a `docs/constitution.md`.

## 10. Dudas Abiertas y Puntos por Clarificar

Ninguna duda pendiente.
