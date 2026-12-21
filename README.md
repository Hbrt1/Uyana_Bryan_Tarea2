# Tarea Semana 2

## Modo de mantenimiento

La aplicación lee la variable de entorno `MAINTENANCE_MODE`. Su valor determina la respuesta de `/salud`:

| Valor | Respuesta HTTP | Campo `estado` |
|---|---:|---|
| `false` o variable no definida | 200 | `activo` |
| `true` | 503 | `mantenimiento` |

El modo de mantenimiento solo cambia la ruta `/salud`. La ruta `/` continúa respondiendo HTTP 200 con estado `activo`.

### Configurar la variable en PowerShell

Ejecuta estos comandos desde la carpeta del proyecto. La variable debe establecerse antes de iniciar la aplicación y solo se hereda en procesos iniciados desde esa misma sesión de PowerShell.

Para iniciar con el servicio activo:

```powershell
$env:MAINTENANCE_MODE = "false"
python -m app.main
```

Para iniciar en mantenimiento, detén la instancia anterior con `Ctrl+C` y vuelve a iniciar la aplicación:

```powershell
$env:MAINTENANCE_MODE = "true"
python -m app.main
```

Para quitar la variable de la sesión y usar el valor predeterminado:

```powershell
Remove-Item Env:MAINTENANCE_MODE
```

La aplicación queda disponible en `http://localhost:8080`. Puedes consultar `/salud` desde otra ventana de PowerShell:

```powershell
Invoke-RestMethod http://localhost:8080/salud
```

### Pruebas automatizadas

Desde la carpeta del proyecto, ejecuta:

```powershell
python -m unittest discover -s tests -v
```

Se conservan las pruebas existentes de `estado_por_tiempo` y se prueban ambos resultados HTTP de `/salud`: activo con `false` o variable no definida, y mantenimiento con `true`. También se comprueba que `/` siga activo durante el mantenimiento.

## Flujo de GitHub Actions

El workflow [`.github/workflows/ci.yml`](.github/workflows/ci.yml):

1. Compila la aplicación y ejecuta las pruebas unitarias.
2. Si las pruebas pasan, publica la aplicación comprobada como `aplicacion-validada`, junto con su checksum y el identificador del commit.
3. Un job posterior descarga y ejecuta ese mismo artefacto, verifica su checksum y commit, y comprueba que `/salud` responda HTTP 200 con `estado: activo`. No vuelve a empaquetar la aplicación.
4. La preparación de la entrega y la comprobación de la imagen dependen del resultado satisfactorio de esa comprobación.

En la configuración actual, ese job usa `MAINTENANCE_MODE=false` para que la entrega pase. Para reproducir el escenario de mantenimiento activado con pruebas unitarias satisfactorias pero comprobación de entrega fallida, establece ese valor como `'true'` únicamente en el entorno del job que ejecuta el artefacto. Las pruebas unitarias no se ven afectadas; la verificación de `/salud` recibe HTTP 503 y falla porque espera HTTP 200 y `activo`. Los jobs dependientes no se ejecutan.
