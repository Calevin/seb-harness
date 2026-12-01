<!-- BEGIN seb-harness:managed -->
<!-- BLOQUE GESTIONADO POR seb-harness. NO EDITAR: se actualiza en cada install.sh -->
# Gobernanza del Proyecto (`seb-harness`)

Este repositorio opera bajo **`seb-harness`** (SDD + Verificación Determinista).

## Fuentes de Verdad Base
1. **`docs/constitution.md`**: Ley suprema de arquitectura, stack, dominio y estilo (si no existe, ejecuta `seb-iniciador`).
2. **`MEMORY.md`**: Callejones sin salida, restricciones técnicas y decisiones históricas.

## Enrutamiento Operativo
- **Flujo SDD completo** (features, cambios de arquitectura, contratos públicos, nuevas dependencias o riesgo medio/alto): **lee `.agents/SEB-HARNESS.md` antes de actuar** y delega el control al binario `.seb/bin/seb` (`status`, `help`, `spec-next`, `plan-lock`, `verify`, `oneoff`).
- **Flujo Rápido (`FAST`)** (solo cambios menores de bajo riesgo, `<= 4` archivos y `<= 100` líneas por defecto, sin cambios de arquitectura/contratos/dependencias): **se inicia únicamente invocando el skill `seb-fast-task`** (`.agents/skills/seb-fast-task/SKILL.md`), que genera 2 artefactos acotados sellados y verificados con `.seb/bin/seb`.
<!-- END seb-harness:managed -->

## Instrucciones Propias del Proyecto

### Comandos Esenciales

```bash
direnv exec . bash -c "cd engine && CGO_ENABLED=0 go build -ldflags=\"-s -w\" -o ../.seb/bin/seb ./cmd/seb"  # Compilar motor
direnv exec . bash -c "cd engine && go test -v ./..."                                                       # Suite de tests
direnv exec . bash -c "cd engine && go vet ./..."                                                           # Analisis estatico
./install.sh --self                                                                                         # Refrescar dogfooding
```

### Arquitectura (Vista Macro)

- **Stack:** Go 1.26+ puro (`CGO_ENABLED=0`, `modernc.org/sqlite`), entorno NixOS (`flake.nix` + `.envrc`) y Bash para aprovisionamiento y hooks.
- **Estructura raiz:** `engine/` (CLI Go `seb`), `payload/` (plantillas, skills, reglas y hooks distribuibles), `.agents/` (symlink a `payload/.agents/`), `docs/` (constitucion, casos de uso y guias), `specs/` (artefactos SDD/FAST), `install.sh` y `uninstall.sh`.
- **Persistencia:** `.seb/seb.lock` y `.seb/ACTIVE_TASK` versionados en Git; `.seb/seb-audit.db` (SQLite) solo para telemetria local ignorada en Git.
- **Estilo arquitectonico:** CLI modular en Go sin dependencias externas innecesarias, ejecucion determinista offline y distribucion por copia idempotente sin submodulos Git.

### Documentacion (Progressive Disclosure)

- **No leas toda la documentacion por adelantado.**
- Consulta unicamente el archivo que corresponda a tu tarea actual segun este mapa:

| Cuándo leer | Ruta |
| :--- | :--- |
| Antes de disenar cambios, tocar arquitectura, contratos o agregar dependencias | `docs/constitution.md` |
| Ante errores de entorno (NixOS/CGO), riesgos activos o antes de proponer enfoques tecnicos | `MEMORY.md` |
| Al consultar o modificar comportamiento funcional en caja negra del arnes | `docs/use-cases/README.md` |
| Al implementar o testear subcomandos en el motor Go (`engine/`) | `docs/engine/go-conventions.md` |
| Al modificar `install.sh`, `uninstall.sh`, hooks o plantillas en `payload/` | `docs/provisioning/scripts-and-payload.md` |
