# RnCBgateway

Gateway estático desplegado vía GitHub Pages para el proyecto **caribeMonitor**.

## Propósito

Redirige de forma transparente a la GAS Web App `caribeMonitorGaS` (deployment `RnCBmonitor`),
aplicando el workaround `/a/~/` que evita el rewriting de URL que GAIA (sistema de sesiones de
Google) aplica en Chrome Android cuando el dispositivo tiene múltiples cuentas Google activas.

Produce una URL pública estable e institucional — `https://PvcRnCBanalyst.github.io/monitor/` —
que desacopla la URL recordable del Deployment ID técnico de Google Apps Script. Si el
Deployment ID cambia en el futuro, solo se actualiza `index.html` en este repo; ningún
colaborador necesita un link nuevo.

## Archivos

| Archivo | Función |
|:---|:---|
| `index.html` | Gateway — redirect en 3 capas (JS `location.replace` + meta-refresh + link `noscript`) |
| `.nojekyll` | Evita que GitHub Pages procese el sitio con Jekyll |
| `README.md` | Este archivo |

## Mantenimiento

Si se crea un **nuevo deployment** en GAS (en vez de actualizar el existente), el Deployment ID
cambia. En ese caso:

1. Copiar el nuevo Deployment ID desde GAS (Deploy → Manage deployments → URL `/exec`)
2. Reemplazar el valor de `DEPLOYMENT_ID` en `index.html` (3 ocurrencias: script, meta-refresh, noscript)
3. Commit + push — GitHub Pages redespliega en ~30 segundos
4. La URL pública `https://PvcRnCBanalyst.github.io/monitor/` no cambia

Si solo se actualiza el deployment existente (recomendado), este gateway no requiere ningún cambio.

## Proyecto

Parte de **caribeMonitor** — herramienta de monitoreo ambiental para la Reserva Natural
Cordillera Beata (RnCB), Parques Nacionales Naturales de Colombia (PNNC).
