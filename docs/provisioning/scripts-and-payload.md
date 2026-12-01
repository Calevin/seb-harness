# Guia Tecnica: Aprovisionamiento, Hooks y Payload

> **Alcance:** Convenciones operativas para los scripts `install.sh`, `uninstall.sh` y los artefactos distribuibles bajo `payload/` que no cubre un linter automatico.

## 1. Cuando Aplica

- Al modificar `install.sh`, `uninstall.sh`, los hooks bajo `payload/.agents/hooks/`, las reglas, los skills o las plantillas en `payload/`.

## 2. Reglas y Convenciones

- **Dogfooding via symlink vs plantillas raiz:** En este repositorio `.agents/` es un symlink a `payload/.agents/` creado por `./install.sh --self`. Editar dentro de `.agents/` modifica directamente el payload distribuible; en cambio, `AGENTS.md` y `MEMORY.md` en la raiz son independientes de `payload/AGENTS.md` y `payload/MEMORY.md`.
- **Sincronizacion literal del bloque gestionado:** Toda manipulacion de `<!-- BEGIN seb-harness:managed -->` y `<!-- END seb-harness:managed -->` en `install.sh` y `uninstall.sh` debe validar el par con `validate_managed_markers` (`0` valido, `1` malformado, `2` ausente) y reemplazar linea por linea con `awk` (`replace_managed_block`), sin usar `sed` ni expansion de regex o shell sobre el contenido.
- **Reversibilidad brownfield:** Nunca sobrescribir ni borrar respaldos `*.pre-seb.*` ni `AGENTS.legacy-seb.md`. Todo cambio en `install.sh` que introduzca un artefacto gestionado debe tener su contraparte idempotente y limpia en `uninstall.sh` (incluyendo soporte para `--dry-run` y `--self`).
- **Resolucion de raiz en hooks:** Los hooks en `payload/.agents/hooks/` pueden ejecutarse con `CWD` en `.agents/`. Deben resolver `PROJECT_ROOT` desde `BASH_SOURCE[0]` (`pwd -P`) antes de invocar `.seb/bin/seb`.
- **Contrato dual y degradacion segura en hooks:** Los hooks de herramienta (`pre-tool.sh`, etc.) deben detectar el formato de salida (`--format claude` o `SEB_HOOK_FORMAT=claude` vs salida JSON `{"decision":"allow"}`) y degradar con `exit 0` si `.seb/bin/seb` no existe o no es ejecutable.
- **Exencion documental en `git-pre-commit`:** Los commits que modifican unicamente rutas de gobernanza o documentacion (`docs/`, `specs/`, `MEMORY.md`, `AGENTS.md`, `.agents/`, `.seb/`) pasan sin exigir `seb verify`.

## 3. Patron de Referencia (Ejemplo Real)

```bash
# Resolucion de raiz y delegacion segura en payload/.agents/hooks/pre-tool.sh
HOOK_DIR="$(cd "$(dirname "${BASH_SOURCE[0]}")" && pwd -P)"
PROJECT_ROOT="$(cd "${HOOK_DIR}/../.." && pwd -P)"
cd "${PROJECT_ROOT}" || exit 0

SEB_BIN="${PROJECT_ROOT}/.seb/bin/seb"
if [ -x "${SEB_BIN}" ]; then
  "${SEB_BIN}" hook pre-tool "$@"
  exit $?
fi
```

## 4. Errores Frecuentes a Evitar

- Evitar asumir que `pwd` es la raiz del repositorio dentro de un hook -> derivar siempre `PROJECT_ROOT` a partir de `BASH_SOURCE[0]`.
- Evitar actualizar `payload/AGENTS.md` esperando cambiar la seccion propia del repositorio raiz (o viceversa) -> mantener separados el bloque gestionado distribuible y la configuracion propia del proyecto.
- Evitar usar `sed` para inyectar bloques Markdown con caracteres especiales (`&`, `/`, `\`) -> usar lectura literal por lineas en `awk`.
