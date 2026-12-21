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

## Verificación en GitHub Actions

El workflow ejecuta las pruebas automatizadas y, si pasan, publica la aplicación comprobada como el artefacto `aplicacion-validada`. Un job posterior descarga y reutiliza ese mismo artefacto —sin volver a empaquetarlo—, comprueba su checksum y que corresponda al commit actual, y ejecuta la aplicación con `MAINTENANCE_MODE=true`.

Este escenario es intencional: las pruebas unitarias deben pasar, pero `/salud` responde HTTP `503` con estado `mantenimiento`. Como la comprobación de entrega espera HTTP `200` y `activo`, falla y los jobs posteriores de preparación de entrega e imagen no se ejecutan.
