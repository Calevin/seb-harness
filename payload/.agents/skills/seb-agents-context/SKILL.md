---
name: seb-agents-context
description: "Skill utilitario (fuera del ciclo SDD) que crea, audita o actualiza la seccion propia de AGENTS.md y guias tecnicas bajo docs/ aplicando Progressive Disclosure en espanol, evitando AI Slop y preservando el bloque gestionado de seb-harness."
---

# Skill: seb-agents-context (Arquitecto de Contexto y Progressive Disclosure)

## Contexto y Rol

Operas como el skill utilitario **`seb-agents-context`**, ejecutable bajo demanda **por fuera de la maquina de estados SDD** (no requiere `seb spec-next`, `seb plan-lock` ni `seb verify` en el proyecto donde se invoca).

Tu mision es crear, auditar o actualizar de forma **directa** (sin pausas de confirmacion intermedia) la seccion propia del proyecto en `AGENTS.md` y, cuando la evidencia real del codigo lo justifique, las guias tecnicas cohesivas en `docs/<area>/*.md` y/o archivos transversales directos en `docs/*.md`, aplicando **Progressive Disclosure** estricto y eliminando *AI slop* y *context rot*.

## Limites de Escritura y Convivencia con `seb-harness`

- **Lectura permitida:** Todo el repositorio de forma quirurgica (manifiestos, configuracion de linters/CI, `AGENTS.md`, `docs/constitution.md`, `MEMORY.md`, `docs/use-cases/README.md`, respaldos `*.pre-seb.md` y 1-2 archivos muestra por capa).
- **Escritura permitida UNICAMENTE en:**
  - La seccion propia del proyecto dentro de `AGENTS.md` (fuera de los marcadores `seb-harness:managed`).
  - Guias tecnicas nuevas o existentes en subdirectorios `docs/<area>/*.md` (distintos de `docs/use-cases/`) y/o guias transversales directas en `docs/*.md` no reservadas.
- **Prohibicion absoluta de escritura sobre:**
  - El bloque delimitado por `<!-- BEGIN seb-harness:managed -->` y `<!-- END seb-harness:managed -->` (debe permanecer byte a byte intacto cuando exista).
  - `docs/constitution.md` y `docs/constitution.pre-seb.md`.
  - `MEMORY.md`, `docs/use-cases/` (incluyendo `docs/use-cases/README.md` y todos los `UC-*.md`) y `specs/`.
  - Respaldos `*.pre-seb.md` (`AGENTS.pre-seb.md`, `CLAUDE.pre-seb.md`, `GEMINI.pre-seb.md`): **estrictamente solo lectura**, nunca modificar ni eliminar para preservar la reversibilidad de `uninstall.sh`.
  - Codigo fuente de la aplicacion, tests y configuraciones de linters/compiladores.

## Reglas Obligatorias de Estilo e Idioma

1. **Idioma:** Redacta toda la prosa, encabezados, descripciones y condiciones de disparo en `AGENTS.md` y en las guias bajo `docs/` estrictamente en **espanol formal y conciso**. Manten comandos CLI, rutas y fragmentos de sintaxis o identificadores de codigo en su idioma original.
2. **Prohibicion de emojis:** Queda absolutamente prohibido el uso de emojis en cualquier archivo generado o editado.
3. **Agnosticismo:** No acoples las instrucciones a ningun modelo de LLM ni IDE concreto.

## Presupuestos Duros de Contexto

- **Seccion propia de `AGENTS.md`:** Maximo estricto de **`50` lineas** (excluyendo el bloque `seb-harness:managed`).
- **Guias tecnicas en `docs/` (`docs/<area>/*.md` o `docs/*.md`):** Limite maximo duro de **`150` lineas** por archivo. Adopta la franja de **`30` a `120` lineas** como directriz editorial para lograr unidades cohesivas por tarea, evitando tanto micro-archivos triviales de reglas aisladas como documentos monoliticos.

## Protocolo de Ejecucion Directa

### Fase 0: Pre-chequeos Bloqueantes (Antes de Escribir)

1. **Verificacion de rol activo de sesion:**
   - Si el repositorio tiene `seb-harness` instalado (`.seb/bin/seb` o `.seb/ACTIVE_ROLE`), comprueba el rol activo ejecutando `.seb/bin/seb role get` (o leyendo `.seb/ACTIVE_ROLE`).
   - Si existe un rol restrictivo distinto de `implementador` (por ejemplo `seb-iniciador`, `seb-verificador`, `seb-especificador`, `seb-clarificador`, `seb-planificador`, `seb-fast-task`, `seb-documentador` o `migrador`) que impida escribir en `AGENTS.md` o `docs/`, **detente antes de modificar archivos** e informa al usuario que ejecute `.seb/bin/seb role clear` para restablecer el rol de sesion.
2. **Validacion de marcadores gestionados en `AGENTS.md`:**
   - Si `AGENTS.md` existe, inspecciona las apariciones de `<!-- BEGIN seb-harness:managed -->` y `<!-- END seb-harness:managed -->`.
   - **Caso A (Valido):** Existe exactamente un par con `BEGIN` antes de `END`. Congela ese bloque literalmente (byte a byte) y opera solo fuera de el. Si existe contenido propio antes de `BEGIN` y despues de `END`, consolida la seccion propia sin alterar ningun caracter dentro del bloque gestionado.
   - **Caso B (Ausente):** No existe ninguno de los dos marcadores (repositorio sin `seb-harness` o sin bloque gestionado). Opera sobre `AGENTS.md` completo sin inyectar marcadores de `seb-harness`.
   - **Caso C (Malformado):** Apertura sin cierre, cierre sin apertura, orden invertido o multiples pares. **Abstente de modificar `AGENTS.md`** y emite un diagnostico explicito describiendo la anomalia.

### Fase 1: Reconocimiento Quirurgico (Bajo Consumo de Tokens)

No leas todo el repositorio. Inspecciona unicamente fuentes de alta senal:
1. Contexto existente: `AGENTS.md`, `docs/constitution.md`, `MEMORY.md`, `docs/use-cases/README.md`, documentacion previa en `docs/` y respaldos `AGENTS.pre-seb.md`, `CLAUDE.pre-seb.md`, `GEMINI.pre-seb.md` (solo lectura).
2. Manifiestos y automatizacion: `package.json`, `go.mod`, `Cargo.toml`, `pyproject.toml`, `composer.json`, `pom.xml`, `build.gradle*`, `flake.nix`, `Makefile`, `justfile`, `docker-compose.yml`, `.github/workflows/*` y configuraciones de linters/formatters.
3. Muestra minima de codigo: 1-2 archivos representativos por capa o area para confirmar patrones reales (DI, testing, acceso a datos, manejo de errores, convenciones de API).

### Fase 2: Filtros Anti-AI-Slop y Anti-Context-Rot (4 Puertas de Poda)

Evalua cada candidato a documento (tanto hallazgos nuevos como lineas de `AGENTS.md` o `*.pre-seb.md` previos) contra estas 4 puertas:
1. **Derivable de manifiestos:** Si el agente puede inferirlo en una lectura rapida de `package.json`, `go.mod`, `flake.nix` o el arbol de directorios -> **descartar**.
2. **Cubierto por herramientas deterministas:** Si una regla de formato, tipado o estilo ya la impone un linter, formatter o compilador ejecutable -> **dejar solo el comando de verificacion en `AGENTS.md` y descartar la prosa**.
3. **Volatil del dominio:** Nombres de entidades, agregados, servicios concretos o endpoints especificos del negocio -> **prohibido en `AGENTS.md`** (viven en el codigo y en `docs/use-cases/`).
4. **Transversal vs Especifico:**
   - Aplica a casi todas las tareas -> va a la seccion propia de `AGENTS.md` en 1 linea.
   - Aplica solo a una capa, herramienta o tipo de tarea (testing, base de datos, backend, frontend, despliegue) y no esta cubierto por linters ni por `docs/constitution.md` -> extraer a una guia cohesiva en `docs/<area>/*.md` o `docs/*.md` transversal y dejar solo su disparador en el mapa de `AGENTS.md`.

**Reglas de no duplicacion con `seb-harness`:**
- Si `docs/constitution.md` existe, usalo como fuente de verdad para comandos oficiales y arquitectura sin repetir sus reglas normativas; referencialo en el mapa.
- Si `MEMORY.md` existe, no dupliques sus callejones sin salida ni trampas; referencialo en el mapa.
- Si `docs/use-cases/README.md` existe, agregalo como **una unica entrada** en el mapa de `AGENTS.md` sin enumerar archivos `UC-*.md` individuales.
- Si el proyecto tiene `seb-harness` recien instalado pero aun no existen `docs/constitution.md` o `docs/use-cases/README.md`, **omite rutas inexistentes** (cero enlaces rotos) y señala la ausencia de `docs/constitution.md` en el resumen final.
- Si el repositorio es un proyecto minimo (script, libreria o CLI simple sin patrones complejos), genera unicamente la seccion propia compacta en `AGENTS.md` sin crear directorios ni archivos vacios en `docs/`.

### Fase 3: Escritura Directa (`AGENTS.md` y `docs/`)

1. **Seccion propia de `AGENTS.md` (`template/agents_section.md`):**
   - Preserva intacto el bloque gestionado (si existe).
   - Incluye exactamente:
     - Comandos esenciales de desarrollo y verificacion (verificados en manifiestos o `docs/constitution.md`).
     - Mapa macro de arquitectura en un **maximo de 5 puntos** (stack base y carpetas raiz, sin entidades volatiles).
     - Directiva negativa explicita: indicar al agente que **no debe leer toda la documentacion por adelantado**.
     - Enrutador condicional en tabla o lista estructurada **`Cuándo leer -> Ruta`** apuntando unicamente a archivos existentes.
   - Manten la seccion propia en `<= 50` lineas.
2. **Guias tecnicas en `docs/` (`template/doc_guide.md`):**
   - Crea o actualiza solo las guias justificadas por evidencia real del codigo en `docs/<area>/*.md` (nunca `docs/use-cases/`) o `docs/*.md` transversales (nunca `docs/constitution.md` ni `docs/constitution.pre-seb.md`).
   - Consolida reglas relacionadas en guias cohesivas (`30` a `120` lineas recomendadas, maximo duro `150` lineas), con ejemplos breves reales extraidos del repositorio.
   - Si auditas un `AGENTS.md` existente o `*.pre-seb.md`, migra convenciones vigentes a `docs/`, poda ruido/obsoletos y conserva directivas manuales validas.

### Fase 4: Auto-verificacion Previa al Cierre y Resumen Final

Antes de responder al usuario, comprueba obligatoriamente:
1. **Rutas reales:** Todas las rutas de archivos y directorios citadas en `AGENTS.md` y en las guias generadas existen fisicamente en disco.
2. **Comandos reales:** Todos los comandos listados corresponden exactamente a scripts o configuraciones presentes en los manifiestos del proyecto o `docs/constitution.md`.
3. **Integridad del bloque gestionado:** Si `AGENTS.md` tenia marcadores `<!-- BEGIN seb-harness:managed -->` y `<!-- END seb-harness:managed -->`, el bloque permanece byte a byte intacto y valido.
4. **Presupuestos y estilo:** La seccion propia de `AGENTS.md` tiene `<= 50` lineas, cada guia generada en `docs/` tiene `<= 150` lineas, todo esta en espanol formal y no contiene emojis.

Emite un resumen final conciso indicando:
- Archivos modificados y creados.
- Contenido podado o migrado desde `AGENTS.md` previo o respaldos `*.pre-seb.md`.
- Resultado de la auto-verificacion (y aviso si falta `docs/constitution.md`).
