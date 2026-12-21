# Tarea Semana 2

## Modo de mantenimiento

La aplicación lee la variable de entorno `MAINTENANCE_MODE`. Su valor determina la respuesta de `/salud`:

| Valor | Respuesta HTTP | Campo `estado` |
|---|---:|---|
| `false` o variable no definida | 200 | `activo` |
| `true` | 503 | `mantenimiento` |

El modo de mantenimiento solo cambia la ruta `/salud`. La ruta `/` continúa respondiendo HTTP 200 con estado `activo`.

### Pruebas automatizadas

Desde la carpeta del proyecto, ejecuta el conjunto de pruebas:

```text
python -m unittest discover -s tests -v
```

Se conservan las pruebas existentes de `estado_por_tiempo` y se prueban ambos resultados HTTP de `/salud`: activo con `false` o variable no definida, y mantenimiento con `true`. También se comprueba que `/` siga activo durante el mantenimiento.

## Flujo de GitHub Actions

El workflow [`.github/workflows/ci.yml`](.github/workflows/ci.yml):

1. Compila la aplicación y ejecuta las pruebas unitarias.
2. Si las pruebas pasan, publica la aplicación comprobada como `aplicacion-validada`, junto con su checksum y el identificador del commit.
3. Un job posterior descarga y ejecuta ese mismo artefacto, verifica su checksum y commit, y comprueba que `/salud` responda HTTP 200 con `estado: activo`. No vuelve a empaquetar la aplicación.
4. La preparación de la entrega y la comprobación de la imagen dependen del resultado satisfactorio de esa comprobación.

### Cambiar el modo para la comprobación de entrega

Para probar ambos resultados en GitHub Actions, cambia el valor de `MAINTENANCE_MODE` en el bloque `env` del paso **Ejecutar y comprobar aplicacion del artefacto** en [`.github/workflows/ci.yml`](.github/workflows/ci.yml):

```yaml
env:
  APP_ENV: test
  MAINTENANCE_MODE: 'false'
```

- Usa `'false'` para que `/salud` responda HTTP 200 con estado `activo` y la comprobación de entrega pase.
- Cambia únicamente `'false'` por `'true'` para activar mantenimiento. Las pruebas unitarias anteriores siguen pasando; el artefacto responde HTTP 503 con estado `mantenimiento`, por lo que la comprobación de entrega falla y sus jobs dependientes no se ejecutan.

Esta variable está configurada en el job que ejecuta el artefacto; no se cambia en el paso de pruebas unitarias.

### ¿Por qué pueden pasar las pruebas unitarias y fallar la entrega?

Las pruebas unitarias verifican que cada modo funcione como se espera: también consideran correcto que `/salud` devuelva HTTP 503 y `mantenimiento` cuando el modo está activado. La comprobación de entrega tiene otro objetivo: confirma que el artefacto está disponible para uso y exige HTTP 200 con estado `activo`. Por eso, con `MAINTENANCE_MODE: 'true'`, el comportamiento es correcto para la aplicación y las pruebas unitarias pasan, pero la comprobación de disponibilidad falla.
