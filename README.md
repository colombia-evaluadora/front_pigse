<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/imagenes/logo-oscuro.svg">
  <img src="src/assets/logo.svg" alt="" width="260">
</picture>

# PIGSE (versión anterior)

Front de la plataforma de la secretaría de educación que hoy está en producción: establecimientos, gestión documental y monitoreo.

[![CI](https://github.com/colombia-evaluadora/front_pigse/actions/workflows/ci.yml/badge.svg?branch=dev)](https://github.com/colombia-evaluadora/front_pigse/actions/workflows/ci.yml?query=branch%3Adev)

[Demo](https://dev.pigse.com) · [Empezar](#empezar) · [Ambientes](#ambientes) · [Documentación](#documentación) · [Contribuir](#contribuir)

</div>

> [!IMPORTANT]
> **Estado: solo mantenimiento.** Sigue en producción en [pigse.com](https://pigse.com). Lo nuevo se construye en el repositorio [`pigse`](https://github.com/colombia-evaluadora/pigse) (privado). Aquí solo entran correcciones.

## Empezar

Necesita [Node 24](https://nodejs.org) y [pnpm](https://pnpm.io/installation) 11 o superior.

```bash
git clone https://github.com/colombia-evaluadora/front_pigse.git
cd front_pigse
git switch dev
pnpm install
cp .env.example .env
```

En `.env`, encienda los datos de prueba:

```ini
VITE_APP_ENABLE_API_MOCKING=active
```

```bash
pnpm dev
```

Abra <http://localhost:5173> y entre con uno de estos usuarios. Todos usan la contraseña `password` y solo existen en los datos de prueba.

| Correo | Rol |
|---|---|
| `admin@example.com` | Administrador |
| `rector@example.com` | Rector |
| `secretario@example.com` | Secretario |
| `territorial@example.com` | Secretaría territorial |

Para usar un back real, deje `VITE_APP_ENABLE_API_MOCKING=inactive` y ponga en `VITE_APP_API_PROXY_TARGET` la dirección del gateway del SSO.

> [!WARNING]
> Todo lo que empieza por `VITE_APP_` queda visible en el navegador. No ponga ahí claves ni contraseñas.

## Comandos

| Comando | Qué hace |
|---|---|
| `pnpm dev` | Abre la aplicación en desarrollo |
| `pnpm lint` | Revisa el estilo del código |
| `pnpm build` | Revisa los tipos y compila |
| `pnpm storybook` | Abre el sistema de diseño en el puerto 6006 |

## Ambientes

| Ambiente | Rama | Datos |
|---|---|---|
| [Demo](https://dev.pigse.com) | `dev` | De prueba |
| Producción, [pigse.com](https://pigse.com) | `main`, con una etiqueta `v*` | Reales |

Esta versión ya no tiene ambiente de test: `test.pigse.com` abre el PIGSE nuevo.

## Documentación

- [Convenciones de hooks](docs/hooks.md)
- [Pruebas](docs/tests.md)
- [Pruebas E2E](docs/e2e.md)

## Contribuir

Cree su rama desde `dev`, corra `pnpm lint && pnpm build` y abra el PR hacia `dev` con la plantilla. Los commits van como `tipo(módulo): qué cambia`.

El código es visible, pero no tiene licencia de código abierto.
