# AGENTS.md — 06-nest-heroes

Backend NestJS de héroes para `05-heroes-app`.

## Stack

- NestJS 11.0.1
- TypeScript 5.7.3
- RxJS 7.8.1
- Jest 29.7.0

## Comandos

Gestor de paquetes: `pnpm`.

| Comando | Ejecuta |
|---|---|
| `pnpm run build` | `nest build` |
| `pnpm run format` | `prettier --write "src/**/*.ts" "test/**/*.ts"` |
| `pnpm start` | `nest start` |
| `pnpm run start:dev` | `nest start --watch` |
| `pnpm run start:debug` | `nest start --debug --watch` |
| `pnpm run start:prod` | `node dist/main` |
| `pnpm run lint` | `eslint "{src,apps,libs,test}/**/*.ts" --fix` |
| `pnpm test` | `jest` |
| `pnpm run test:watch` | `jest --watch` |
| `pnpm run test:cov` | `jest --coverage` |
| `pnpm run test:debug` | `node --inspect-brk -r tsconfig-paths/register -r ts-node/register node_modules/.bin/jest --runInBand` |
| `pnpm run test:e2e` | `jest --config ./test/jest-e2e.json` |

## Estructura

| Ruta | Contenido |
|---|---|
| `src/heroes/` | Controller, service, DTOs, entity |
| `src/data/` | Datos en memoria |
| `src/common/` | Paginación |

## Arquitectura

- Prefijo `api`, CORS, estáticos desde `public/`; sin base de datos.

## Convenciones

- Módulo por dominio, DTOs con `class-validator`.

## Precauciones

- Variables de entorno: `PORT`. No versionar valores reales.

Más detalle en [README.md](./README.md).
