# Plan y Verificador (FAST) — fix_infer_rol_transcript (Spec 021)

> **Contrato Inmutable (`seb-harness`):** Sellado por `seb plan-lock` y ejecutado por `.seb/bin/seb verify fix_infer_rol_transcript` y `pre-commit`. Prohibido editar durante la implementación.

## 1. Resumen de Cambios y Archivos

- `engine/cmd/seb/main.go`: Eliminar en `inferActiveSkill` el escaneo genérico sobre líneas no-`PLANNER_RESPONSE` y restringir la detección dentro de `PLANNER_RESPONSE` a llamadas de lectura de archivo (`read_file`, `view_file`, `read`) y sus parámetros de ruta.
- `engine/cmd/seb/role_session_test.go`: Agregar la prueba unitaria `TestInferActiveSkillIgnoresTranscriptContentMentions` cubriendo `021-RF-01` y `021-RF-02` (menciones en `TOOL_RESPONSE` con `AGENTS.md`, `USER_INPUT`, `write_file`/`edit_file` y lectura real en `PLANNER_RESPONSE`).

## 2. Matriz de Verificación Determinista

| Check ID | Requisito | Descripción | Comando Determinista |
| :--- | :--- | :--- | :--- |
| 021-CHK-01 | 021-RF-01,021-RF-02 | Inferencia restringida a lecturas en `PLANNER_RESPONSE` sin falsos positivos por contenido de `AGENTS.md` ni llamadas de escritura | `direnv exec . bash -c "cd engine && go test -v -run TestInferActiveSkillIgnoresTranscriptContentMentions ./cmd/seb"` |
| 021-CHK-98 | GLOBAL | Análisis estático oficial de Go (`docs/constitution.md`) | `direnv exec . bash -c "cd engine && go vet ./..."` |
| 021-CHK-99 | GLOBAL | Compilación limpia (`CGO_ENABLED=0`) y suite oficial completa de tests (`docs/constitution.md`) | `direnv exec . bash -c "cd engine && CGO_ENABLED=0 go build -ldflags=\"-s -w\" -o ../.seb/bin/seb ./cmd/seb && go test -v ./..."` |
