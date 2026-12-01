# Guia Tecnica: Convenciones del Motor Go (`engine/`)

> **Alcance:** Patrones de diseno, persistencia y testing del CLI `seb` en `engine/cmd/seb/` que no impone `go vet` ni detalla `docs/constitution.md`.

## 1. Cuando Aplica

- Al agregar o modificar subcomandos, parsers, acceso a SQLite o pruebas unitarias dentro de `engine/cmd/seb/`.

## 2. Reglas y Convenciones

- **Subcomandos testeables sin subprocesos:** Inyectar `stdout` y `stderr` como `io.Writer` y retornar el codigo de salida `int` desde funciones `run*Command(...)`, reservando `os.Exit(...)` para `main()`.
- **Introspeccion en lectura pura:** Los subcomandos de consulta (`help`, `--help`, `-h`, `status`) deben resolverse antes de `openDB()` para no crear `.seb/seb-audit.db` en clones limpios. Si `status` necesita telemetria, abrir SQLite solo cuando el archivo exista con `?_pragma=query_only(ON)&_pragma=busy_timeout(5000)`.
- **Escritura atomica en disco:** Al actualizar artefactos criticos o archivos sellados, escribir en un archivo temporal en el mismo directorio (`os.CreateTemp(filepath.Dir(path), ...)`), preservar permisos con `os.Chmod` y confirmar mediante `os.Rename`.
- **Aislamiento de tests con SQLite en memoria:** Inicializar cada prueba que toque base de datos mediante `setupTestDB(t)` (`sql.Open("sqlite", ":memory:")` + `initDBSchema(db)`) y cerrar con `defer db.Close()`.
- **Trazabilidad en comentarios, no en simbolos:** Referenciar controles y requisitos con formato `<NNN>-CHK-XX` / `<NNN>-RF-XX` unicamente en comentarios sobre los tests; nunca incrustar IDs en nombres de funciones, tipos o variables Go.
- **Proteccion de ventana de contexto:** Truncar salidas extensas de subprocesos respetando `maxSnippetLen` antes de emitirlas o registrarlas.

## 3. Patron de Referencia (Ejemplo Real)

```go
// Lectura pura en main.go antes de inicializar SQLite
if cmd == "status" {
	var statusDB *sql.DB
	if _, statErr := os.Stat(dbPath); statErr == nil {
		if roDB, err := sql.Open("sqlite", dbPath+"?_pragma=query_only(ON)&_pragma=busy_timeout(5000)"); err == nil {
			statusDB = roDB
			defer statusDB.Close()
		}
	}
	os.Exit(runStatusCommand(statusDB, args, os.Stdout, os.Stderr))
}
```

```go
// Prueba aislada en main_test.go con SQLite en memoria
func TestAuditLogDuration(t *testing.T) {
	db := setupTestDB(t)
	defer db.Close()
	// ... insercion y aserciones sobre db
}
```

## 4. Errores Frecuentes a Evitar

- Evitar llamar a `openDB()` antes de despachar subcomandos de solo lectura -> resolverlos al inicio de `main()` para mantener clones limpios sin DB.
- Evitar sobrescribir archivos criticos con `os.WriteFile` directo -> usar escritura temporal + `os.Rename` para prevenir truncamientos parciales.
- Evitar usar la base local `.seb/seb-audit.db` en pruebas unitarias -> usar siempre `setupTestDB(t)` en memoria.
