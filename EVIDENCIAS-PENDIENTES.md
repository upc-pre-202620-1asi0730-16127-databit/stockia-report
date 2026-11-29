# Evidencias pendientes: despliegue en Render y Sprints 3 y 4

Lista de capturas que el equipo debe entregar para completar el informe. Solo incluye las relacionadas con el despliegue en Render y con la evidencia de los Sprints 3 y 4. Cada captura se guarda en `assets/chapter-5/` con el nombre indicado y se enlaza en el lugar señalado de `docs/09-chapter-5.md`.

**Antes de capturar:** ocultar o recortar las claves secretas y los secretos de webhook de Stripe, los identificadores de precios, las contraseñas, el host de la base de datos y la URL completa del Deploy Hook. En los paneles de variables de entorno deben verse solo los nombres.

## 1. Despliegue en Render y GitHub (§5.1.4)

Dependen de que `fix/render-deploy-scalar-docs` (TS10) esté integrada en `main` y de que se hayan configurado el secreto `RENDER_DEPLOY_HOOK_URL`, la variable `RENDER_SERVICE_URL` y la desactivación del Auto-Deploy.

| # | Captura | Nombre sugerido | Dónde va |
|---|---|---|---|
| D1 | Panel *Deployments* de `stockia-platform-api`, con el entorno `production` y el enlace a Scalar | `s4-deploy-github-deployments.png` | §5.1.4, flujo de despliegue del API |
| D2 | Pestaña *Actions* de `stockia-platform-api` con una ejecución exitosa de `deploy-render.yml` | `s4-deploy-github-actions-render.png` | §5.1.4, flujo de despliegue del API |
| D3 | Servicio de Render: *Settings → Build & Deploy* con el Auto-Deploy desactivado y el Deploy Hook (sin la URL completa) | `s4-deploy-render-service.png` | §5.1.4, flujo de despliegue del API |
| D4 | Pestaña *Actions* de `stockia-platform-api` con una ejecución exitosa de `ci.yml` | `s4-deploy-github-actions-ci.png` | §5.1.4, Integración continua |
| D5 | Panel de Vercel de `stockia-webapp` con el *Production Deployment* en estado `Ready` | `s4-deploy-vercel-webapp.png` | §5.1.4, Web Application → Vercel |

## 2. Evidencia del Sprint 3

| # | Captura | Nombre sugerido | Dónde va |
|---|---|---|---|
| S3-1 | Tablero de Jira con el Sprint 3 priorizado | `s3-jira-sprint3-planning.png` | §5.2.3.1 / §5.2.3.3 |
| S3-2 | Tablero de Jira con el Sprint 3 terminado (todas las US en *Done*) | `s3-jira-sprint3-done.png` | §5.2.3.3 y §5.2.3.8 |
| S3-3 | Pantalla de pronóstico de demanda (*Demand Forecast*) | `s3-exec-12-ml-forecast.png` | §5.2.3.5, ejecución 12 |

## 3. Evidencia del Sprint 4 y pruebas de Stripe

La tabla de §5.2.4.5 ya enumera estas capturas por nombre, pero los archivos aún no están en `assets/chapter-5/`. Las pruebas de Stripe se hicieron en modo de prueba, con la tarjeta de prueba de Stripe.

| # | Captura | Nombre de archivo | Historia |
|---|---|---|---|
| 4 | Stripe Checkout para guardar la tarjeta después del registro | `s4-exec-04-stripe-setup.png` | US42 |
| 5 | Página de planes con intervalo mensual o anual y medidores de uso | `s4-exec-05-plans-usage.png` | US43, US44 |
| 6 | Stripe Checkout pagando Starter con la tarjeta de prueba | `s4-exec-06-stripe-checkout.png` | US42 |
| 7 | Plan activado al volver de Stripe | `s4-exec-07-plan-activated.png` | US42 |
| 8 | Portal de facturación de Stripe | `s4-exec-08-billing-portal.png` | US42 |
| 9 | Diálogo de mejora de plan al alcanzar un límite | `s4-exec-09-upgrade-dialog.png` | US43 |
| 10 | Tarjeta de ahorro semanal bloqueada en Essential | `s4-exec-10-locked-savings.png` | US43 |
| 11 | Inicio de sesión rechazado a un usuario suspendido | `s4-exec-11-suspended-user.png` | US45 |
| 12 | Pagos de prueba en el panel de Stripe (sin claves visibles) | `s4-exec-12-stripe-dashboard.png` | TS09 |
| 13–20 | Antes y después de cada corrección heurística (P1 a P8) | `s4-exec-13…20-heuristic-pN.png` | US23, US25, US26, RNF14, RNF16 |
| 21 | Páginas de términos y privacidad, y la casilla del registro | `s4-exec-21-terms.png` | RNF17 |

Cuando las capturas 4 a 12 estén disponibles, se añadirá en §5.2.4.7 una breve sección de evidencia de las pruebas de Stripe que las enlace.
