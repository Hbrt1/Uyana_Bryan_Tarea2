# Tarea Semana 2

## Modo de mantenimiento

La aplicación permite activar el modo de mantenimiento mediante la variable de entorno `MAINTENANCE_MODE`. La ruta `/salud` consulta su valor y responde con un estado HTTP y un campo `estado` en el JSON:

| `MAINTENANCE_MODE` | HTTP | `estado` |
|---|---:|---|
| No definida o `false` | 200 | `activo` |
| `true` | 503 | `mantenimiento` |

El modo de mantenimiento afecta únicamente a `/salud`. La ruta `/` continúa respondiendo HTTP 200 con estado `activo`.

### Ejecutar la aplicación

Desde la carpeta del proyecto, en PowerShell:

```powershell
$env:MAINTENANCE_MODE = "true"
python -m app.main
```

Para volver al comportamiento normal, establece `$env:MAINTENANCE_MODE = "false"` o elimina la variable de la sesión.

### Ejecutar las pruebas

```powershell
python -m unittest discover -s tests -v
```

Las pruebas existentes se conservan y se agregaron pruebas automatizadas para el modo activo (variable `false` o no definida) y el modo de mantenimiento (`true`).
