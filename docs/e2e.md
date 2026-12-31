# Pruebas E2E contra test

Suite Playwright en `e2e/` que corre contra el backend **real** de test, no contra datos simulados. Es el paso obligatorio antes de etiquetar una versión para producción.

> [!IMPORTANT]
> Hace **escrituras reales** (gestión documental) y no tiene destino por defecto: hay que indicar `PIGSE_E2E_BASE_URL`. Se niega a correr contra producción y contra `test.pigse.com`, que ya abre el PIGSE nuevo.

Esta versión no tiene hoy una dirección de test publicada. Para correrla, levante la aplicación en su equipo con `VITE_APP_ENABLE_API_MOCKING=inactive` y el backend de test en `VITE_APP_API_PROXY_TARGET`, y use `http://localhost:5173`.

## Qué cubre

| Spec | Flujo |
|---|---|
| `smoke.spec.ts` | `<html lang="es" translate="no">` (guarda del traductor); login, menú del backend, cada ruta del menú sin "Algo salió mal" ni "Sin acceso"; logout sin toasts de error |
| `documents.spec.ts` | Por tipo (PEI, PEC, PMI, PFI): abrir el formulario, verificar el documento principal primero, que "Guardar documento" quede bloqueado con un obligatorio faltante, cargar PDFs dummy en todos los obligatorios, guardar y verificar listado/estado. El tipo que no aplica al EE (NO_APLICA) se salta |
| `monitoring.spec.ts` | Tablero de monitoreo y detalle documental con el documento principal primero |
| `employees.spec.ts` | Lista de funcionarios y "restablecer contraseña" a un funcionario de prueba con aviso «Correo enviado a…» |

En **todas** las pruebas se capturan errores de consola, excepciones de la
página y respuestas 4xx/5xx; cualquiera no esperado hace fallar la prueba
(lista de esperados documentada en `e2e/fixtures.ts`).

No se crean funcionarios: crear uno dispara la creación/invitación de la
cuenta SSO por correo. "Restablecer contraseña" solo se envía a correos
`@example.com` (nunca a un correo real).

## Variables de entorno (solo por entorno, nunca en archivos)

| Variable | Obligatoria | Uso |
|---|---|---|
| `PIGSE_TEST_USER` / `PIGSE_TEST_PASS` | sí | Administrador PIGSE (login, rutas, monitoreo, funcionarios) |
| `PIGSE_TEST_RECTOR_USER` / `PIGSE_TEST_RECTOR_PASS` | no | Cuenta **vinculada a un establecimiento de prueba** que se pueda modificar. Gestión documental es por EE propio; sin esta cuenta se saltan las cargas |
| `PIGSE_TEST_RESET_EMAIL` | no | Correo `@example.com` de un funcionario de prueba. Si falta, se busca uno `@example.com` en la primera página; si no hay, la prueba se salta |
| `PIGSE_E2E_BASE_URL` | sí | Dirección que sirve esta versión, por ejemplo `http://localhost:5173` |

## Correr

```bash
pnpm exec playwright install chromium   # una vez
export PIGSE_E2E_BASE_URL=http://localhost:5173
export PIGSE_TEST_USER=... PIGSE_TEST_PASS=...
pnpm test:e2e:test-env                   # sin ventana
pnpm test:e2e:test-env:headed            # viendo el navegador
pnpm test:e2e:report                     # reporte HTML (traces/videos de fallos)
```

En GitHub: Actions → **E2E test env** → *Run workflow*
(`.github/workflows/e2e-test-env.yml`), con la dirección en `base_url` (no sirve localhost). Necesita los secretos del repo
`PIGSE_TEST_USER` y `PIGSE_TEST_PASS` (y opcionalmente
`PIGSE_TEST_RECTOR_USER`, `PIGSE_TEST_RECTOR_PASS`, `PIGSE_TEST_RESET_EMAIL`).
