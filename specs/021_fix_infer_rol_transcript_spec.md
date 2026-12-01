# Spec 021 (FAST) — Evitar Falsos Positivos de Rol en `transcript.jsonl`

- **Tarea ID:** `021`
- **Identificador:** `fix_infer_rol_transcript`
- **Modo:** `FAST`
- **Estado:** `APROBADA`
- **Afecta-UC:** `UC-session_role_management`

## 1. Objetivo y Alcance

Corregir el falso positivo en la inferencia de rol activo desde `transcript.jsonl` (`inferActiveSkill`, Nivel 3) cuando no existen `SEB_SKILL` ni `.seb/ACTIVE_ROLE`. Actualmente el escaneo de respaldo sobre líneas arbitrarias captura menciones a `.agents/skills/seb-fast-task/SKILL.md` dentro del contenido de `AGENTS.md` (respuestas `TOOL_RESPONSE`, prompts o argumentos de escritura), bloqueando falsamente skills utilitarios como `seb-agents-context` o sesiones tras `seb role clear`.

## 2. Criterios de Aceptación (EARS)

- **021-RF-01 (Event-Driven):** CUANDO `inferActiveSkill` evalúe `transcript.jsonl` en Nivel 3, EL SISTEMA DEBE actualizar el rol candidato únicamente a partir de pasos `PLANNER_RESPONSE` con llamadas de lectura de archivo (`read_file`, `view_file`, `read`) cuyo argumento de ruta (`path`, `file_path`, `filepath`, `absolutepath`, `targetfile`) coincida con `.agents/skills/<rol>/SKILL.md` para un rol canónico `seb-*`.
- **021-RF-02 (Unwanted Behavior):** SI una línea de `transcript.jsonl` no corresponde a `PLANNER_RESPONSE` (por ejemplo `TOOL_RESPONSE` con contenido de `AGENTS.md`, `USER_INPUT` o texto plano) o corresponde a una herramienta de escritura/ejecución cuyo contenido mencione `.agents/skills/seb-*/SKILL.md`, ENTONCES EL SISTEMA DEBE ignorarla y conservar el rol previo o el fallback `implementador`.

## 3. Fuera de Alcance

- Cambios en la semántica de `seb role clear` (`008-RF-04`), en `canonicalRoles`, en `checkPermission` o en la jerarquía de precedencia de 4 niveles (`008-RF-05`).
- Cambios de arquitectura, nuevas dependencias o modificaciones de esquemas de datos.
