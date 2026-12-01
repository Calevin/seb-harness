## Instrucciones Propias del Proyecto

### Comandos Esenciales

```bash
<comando_build>   # Compilacion
<comando_test>    # Suite de tests
<comando_lint>    # Linter / analisis estatico
```

### Arquitectura (Vista Macro)

- **Stack:** `<lenguaje_y_runtime>`, `<framework_principal>`.
- **Estructura raiz:** `<carpeta_1>/` (`<rol>`), `<carpeta_2>/` (`<rol>`).
- **Estilo arquitectonico:** `<patron_macro_sin_entidades_volatiles>`.

### Documentacion (Progressive Disclosure)

- **No leas toda la documentacion por adelantado.**
- Consulta unicamente el archivo que corresponda a tu tarea actual segun este mapa:

| Cuándo leer | Ruta |
| :--- | :--- |
| Antes de disenar cambios, tocar arquitectura o agregar dependencias | `docs/constitution.md` |
| Ante errores de entorno o antes de proponer enfoques tecnicos | `MEMORY.md` |
| Al consultar o modificar comportamiento funcional del sistema | `docs/use-cases/README.md` |
| Al trabajar en `<area_o_tarea_especifica>` | `docs/<area>/<guia>.md` |
