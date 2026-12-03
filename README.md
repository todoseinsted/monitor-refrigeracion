# Monitor de Refrigeración — ESP32 + GitHub Pages

## Qué hace

- Sensor 1: temperatura de entrada al radiador.
- Sensor 2: temperatura de salida del radiador.
- El ESP32 mide ambos sensores cada 1 segundo.
- Conserva las últimas 20 mediciones.
- Cada 20 segundos reemplaza `data.json` en GitHub.
- La página muestra:
  - Entrada grande y centrada.
  - Salida grande y centrada.
  - Verde cuando la temperatura es normal.
  - Rojo cuando supera el límite.
  - Gráfico de las últimas 20 muestras.

## Archivos

- `MonitorRefrigeracion_GitHub.ino`
- `index.html`
- `data.json`
- `.nojekyll`

## Rama main

Usar para:

- `index.html`
- `.nojekyll`
- opcionalmente README.md

## Rama data

Usar para:

- `data.json`

## Importante

La medición física es cada 1 segundo.

GitHub no es una base de datos de tiempo real, así que el ESP32 sube un bloque con las últimas 20 muestras cada 20 segundos. Eso conserva la resolución de 1 segundo pero evita un commit por cada lectura.

No subir a un repositorio público el sketch después de colocar el token de GitHub.
