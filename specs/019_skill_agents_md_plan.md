# Plan Técnico — skill_agents_md (Spec 019)

- **Spec Origen:** `specs/019_skill_agents_md_spec.md`
- **Verificador Asociado:** `specs/019_skill_agents_md_verificador.md`
- **Estado:** `PLANIFICADO`

## 1. Resumen Arquitectónico y Aislamiento de Lógica

La solución incorpora el skill utilitario **`seb-agents-context`** directamente dentro del payload distribuible (`payload/.agents/skills/seb-agents-context/`) sin modificar el motor Go (`engine/`) ni el bloque gestionado de `AGENTS.md`:

1. **Skill autocontenido y agnóstico (`payload/.agents/skills/seb-agents-context/SKILL.md`):** Ejecutable bajo demanda por fuera de la máquina de estados SDD. Al residir bajo `payload/.agents/skills/`, hereda automáticamente el despliegue y actualización idempotente de `install.sh` (incluyendo modo `--self` vía symlink `.agents -> payload/.agents`) y la remoción limpia de `uninstall.sh` (incluyendo `--dry-run`) sin tocar `install.sh`, `uninstall.sh` ni `engine/`.
2. **Plantillas acotadas de referencia (`template/agents_section.md` y `template/doc_guide.md`):** Proveen la estructura canónica en español (cero emojis) para la sección propia de `AGENTS.md` (`<= 50` líneas, con comandos esenciales, mapa macro `<= 5` puntos, directiva negativa y tabla `"Cuándo leer -> Ruta"`) y para guías técnicas cohesivas en `docs/<area>/*.md` o `docs/*.md` transversales (directriz `30-120` líneas, límite duro `<= 150` líneas).
3. **Convivencia segura con `seb-harness` y modo solo lectura sobre contratos/respaldos:** El protocolo del skill valida primero el rol activo de sesión (indicando `.seb/bin/seb role clear` si hay un rol restrictivo activo) y la integridad de los marcadores `<!-- BEGIN seb-harness:managed -->` / `<!-- END seb-harness:managed -->`. Opera con prohibición estricta de escritura sobre `docs/constitution.md`, `docs/constitution.pre-seb.md`, `MEMORY.md`, `docs/use-cases/`, `specs/` y respaldos `*.pre-seb.md` (solo lectura).
4. **Exención documental en `payload/.agents/hooks/git-pre-commit`:** Se amplía la expresión regular de archivos exentos de `docs/constitution\.md` a `docs/` para permitir commits puramente documentales sin exigir `seb verify` cuando exista `.seb/ACTIVE_TASK`, manteniendo el bloqueo obligatorio ante commits mixtos que incluyan código fuente o configuración.
5. **Sugerencia opcional en `payload/.agents/skills/seb-iniciador/SKILL.md`:** Al concluir la generación de `docs/constitution.md` y stubs, `seb-iniciador` sugiere opcionalmente ejecutar `seb-agents-context` para optimizar la sección propia de `AGENTS.md`.

## 2. Mapa de Archivos a Crear o Modificar

| Archivo / Ruta | Acción (`CREAR` / `MODIFICAR`) | Responsabilidad Técnica | Requisitos Cubiertos (`019-RF-XX`) |
| :------------- | :----------------------------- | :---------------------- | :--------------------------------- |
| `payload/.agents/skills/seb-agents-context/SKILL.md` | `CREAR` | Definición completa del skill utilitario en ejecución directa: pre-chequeo de rol/marcadores, reconocimiento quirúrgico, filtros anti-AI-Slop, escritura con Progressive Disclosure en español y auto-verificación previa al cierre. | `019-RF-01`, `019-RF-04`..`019-RF-14`, `019-RNF-01`..`019-RNF-03`, `019-CL-01`..`019-CL-05` |
| `payload/.agents/skills/seb-agents-context/template/agents_section.md` | `CREAR` | Plantilla compacta (`<= 50` líneas, español, sin emojis) para la sección propia de `AGENTS.md` con enrutador condicional `"Cuándo leer -> Ruta"`. | `019-RF-01`, `019-RF-07`, `019-RF-12`, `019-RNF-01` |
| `payload/.agents/skills/seb-agents-context/template/doc_guide.md` | `CREAR` | Plantilla cohesiva (`<= 150` líneas, español, sin emojis) para guías técnicas bajo `docs/<area>/*.md` y `docs/*.md` transversales. | `019-RF-01`, `019-RF-10`, `019-RF-12`, `019-RNF-02` |
| `payload/.agents/hooks/git-pre-commit` | `MODIFICAR` | Ampliar el patrón de exención de commits documentales de `docs/constitution\.md` a `docs/` manteniendo intacta la validación de commits mixtos. | `019-RF-15`, `019-RNF-04`, `019-CL-06` |
| `payload/.agents/skills/seb-iniciador/SKILL.md` | `MODIFICAR` | Añadir sugerencia opcional de ejecutar `seb-agents-context` al finalizar el protocolo de `seb-iniciador`. | `019-RF-16` |

## 3. Contratos, Firmas y Estructura de Artefactos

### Contrato del Skill (`payload/.agents/skills/seb-agents-context/SKILL.md`)
- **Frontmatter YAML:**
  - `name: seb-agents-context`
  - `description`: explica explícitamente que opera bajo demanda por fuera del ciclo SDD para crear/actualizar `AGENTS.md` y guías bajo `docs/` aplicando Progressive Disclosure en español.
- **Pre-chequeos obligatorios antes de escribir:**
  1. Si existe `.seb/bin/seb` (o `.seb/ACTIVE_ROLE`), comprobar el rol activo; si restringe escritura sobre `AGENTS.md` o `docs/` (cualquier rol distinto de `implementador`), detenerse e indicar `.seb/bin/seb role clear`.
  2. Si `AGENTS.md` existe, validar que los marcadores `<!-- BEGIN seb-harness:managed -->` y `<!-- END seb-harness:managed -->` estén ausentes o formen un único par válido (`BEGIN` antes de `END`); ante marcadores malformados, abortar sin modificar `AGENTS.md` y emitir diagnóstico.
- **Fases de ejecución directa (sin pausas de confirmación):**
  1. Reconocimiento quirúrgico (solo lectura sobre `AGENTS.md`, `docs/constitution.md`, `MEMORY.md`, `docs/use-cases/README.md`, `*.pre-seb.md`, manifiestos y 1-2 muestras por capa).
  2. Filtrado anti-AI-Slop (4 puertas de poda: derivable de manifiesto, cubierto por linter, volátil de dominio, transversal vs específico).
  3. Escritura directa preservando byte a byte el bloque gestionado (`<= 50` líneas en sección propia de `AGENTS.md`, guías cohesivas en `docs/<area>/*.md` o `docs/*.md` con directriz `30-120` y tope duro `<= 150` líneas, nunca tocando `docs/constitution.md`, `docs/constitution.pre-seb.md`, `MEMORY.md`, `docs/use-cases/`, `specs/` ni `*.pre-seb.md`).
  4. Auto-verificación previa al cierre (rutas reales en disco, comandos reales en manifiestos, integridad de marcadores gestionados, límites de líneas, ausencia de emojis) y resumen final de cambios y podas.

### Contrato de `payload/.agents/hooks/git-pre-commit`
- Línea de filtrado documental:
  `NON_SDD_FILES="$(echo "${STAGED_FILES}" | grep -Ev '^(docs/|specs/|MEMORY\.md|AGENTS\.md|\.agents/|\.seb/)' || true)"`
- Si `NON_SDD_FILES` está vacío: permite commit documental con `exit 0` sin invocar `seb verify`.
- Si `NON_SDD_FILES` contiene cualquier archivo fuera de esas rutas (commit mixto con código/configuración) y existe `.seb/ACTIVE_TASK`: invoca `.seb/bin/seb verify "${ACTIVE_TASK}"` y rechaza si falla.

## 4. Decisiones Técnicas Justificadas

- **Decisión 1: Reutilización del bucle dinámico de `install.sh` y `uninstall.sh` sin editarlos.**
  - _Justificación:_ Tanto `install.sh` como `uninstall.sh` recorren dinámicamente `payload/.agents/*/*`, por lo que incorporar `payload/.agents/skills/seb-agents-context/` garantiza despliegue, actualización idempotente, modo `--self` y desinstalación (incluyendo `--dry-run`) sin duplicar lógica en los scripts de aprovisionamiento.
- **Decisión 2: Verificación determinista basada en pruebas de integración POSIX autocontenidas sin modificar `engine/`.**
  - _Justificación:_ La Spec 019 prohíbe explícitamente modificar el motor Go (`engine/`). Ejecutar pruebas de integración aisladas con `mktemp -d` directamente en `specs/019_skill_agents_md_verificador.md` valida el comportamiento real de `install.sh`, `uninstall.sh`, `git-pre-commit` y los contratos del skill manteniendo `engine/` intacto y pasando igualmente `go vet ./...` y `go test ./...`.
- **Decisión 3: Exención de `docs/` completo en `git-pre-commit`.**
  - _Justificación:_ Eximir `^docs/` cubre de forma uniforme `docs/constitution.md`, `docs/use-cases/`, `docs/<area>/*.md` y guías transversales `docs/*.md` sin acoplar el hook a nombres específicos de áreas, mientras cualquier modificación de código en el mismo commit sigue activando `seb verify` (`019-CL-06`).

## 5. Secuencia de Tareas Atómicas

_Regla para el Agente Implementador: Ejecuta UNA tarea a la vez en orden de dependencia y verifica cada control en `specs/019_skill_agents_md_verificador.md` al concluir._

- [ ] **T1. Crear el skill `seb-agents-context` y sus plantillas acotadas** (`019-RF-01`, `019-RF-04`..`019-RF-14`, `019-RNF-01`..`019-RNF-03`, `019-CL-01`..`019-CL-05`)
  - _Archivos:_ `payload/.agents/skills/seb-agents-context/SKILL.md`, `payload/.agents/skills/seb-agents-context/template/agents_section.md`, `payload/.agents/skills/seb-agents-context/template/doc_guide.md`
  - _Hecho cuando:_ Los controles `019-CHK-01`, `019-CHK-02` y `019-CHK-03` devuelven exit code `0`.
- [ ] **T2. Actualizar la exención documental de `docs/` en `git-pre-commit`** (`019-RF-15`, `019-RNF-04`, `019-CL-06`)
  - _Archivos:_ `payload/.agents/hooks/git-pre-commit`
  - _Hecho cuando:_ El control `019-CHK-04` devuelve exit code `0`.
- [ ] **T3. Añadir sugerencia opcional de `seb-agents-context` al cierre de `seb-iniciador`** (`019-RF-16`)
  - _Archivos:_ `payload/.agents/skills/seb-iniciador/SKILL.md`
  - _Hecho cuando:_ El control `019-CHK-05` devuelve exit code `0`.
- [ ] **T4. Verificación integral y ausencia de regresiones** (`019-RF-01`, `GLOBAL`)
  - _Archivos:_ Ninguno (validación final).
  - _Hecho cuando:_ Todos los controles (`019-CHK-01` a `019-CHK-99`) pasan vía `.seb/bin/seb verify skill_agents_md`.
