# RnCBgateway

Gateway estático desplegado vía GitHub Pages para el proyecto **caribeMonitor**.

## Propósito

Muestra un selector de tipo de cuenta Google que redirige a la GAS Web App
`caribeMonitorGaS` (deployment `RnCBmonitor`) con la URL correcta según el mecanismo de
rewriting que GAIA (sistema de sesiones de Google) aplica a esa cuenta:

- **Cuenta institucional PNNC** (`@parquesnacionales.gov.co`) → URL de dominio Workspace
  (`/a/macros/[dominio]/s/[ID]/exec`).
- **Otra cuenta Google** (personal Gmail o institucional externa) → URL con el workaround
  `/a/~/` que neutraliza el rewriting de multicuenta personal.

No existe una URL única que funcione para ambos tipos de cuenta — GAIA antepone el dominio
organizacional de forma incompatible con el comodín `/a/~/`. La selección manual reemplazó
el redirect automático original. Detalle técnico completo en
`sources/gas-webapp-workspace-dominio-investigacion.md` del repo raíz.

Produce una URL pública estable e institucional — `https://PvcRnCBanalyst.github.io/monitor/` —
que desacopla la URL recordable del Deployment ID técnico de Google Apps Script. Si el
Deployment ID cambia en el futuro, solo se actualiza `index.html` en este repo; ningún
colaborador necesita un link nuevo.

## Archivos

| Archivo | Función |
|:---|:---|
| `index.html` | Gateway — pantalla de selección de cuenta, 2 botones `<a href>` puros (sin JS), estilo del tema visual PNN core |
| `.nojekyll` | Evita que GitHub Pages procese el sitio con Jekyll |
| `README.md` | Este archivo |

## Mantenimiento

Si se crea un **nuevo deployment** en GAS (en vez de actualizar el existente), el Deployment ID
cambia. En ese caso:

1. Copiar el nuevo Deployment ID desde GAS (Deploy → Manage deployments → URL `/exec`)
2. Reemplazar el valor de `DEPLOYMENT_ID` en `index.html` (2 ocurrencias: `href` del botón
   institucional y `href` del botón "Otra cuenta Google")
3. Commit + push — GitHub Pages redespliega en ~30 segundos
4. La URL pública `https://PvcRnCBanalyst.github.io/monitor/` no cambia

Si solo se actualiza el deployment existente (recomendado), este gateway no requiere ningún cambio.

Si cambia el dominio Workspace institucional (`parquesnacionales.gov.co`), actualizar también
la variable de comentario `WORKSPACE_DOMAIN` referenciada en el encabezado de `index.html` y el
`href` del botón institucional.

## Proyecto

Parte de **caribeMonitor** — herramienta de monitoreo ambiental para la Reserva Natural
Cordillera Beata (RnCB), Parques Nacionales Naturales de Colombia (PNNC).
