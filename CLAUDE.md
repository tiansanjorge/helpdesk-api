# helpdesk-api — Backend

Se carga junto con el CLAUDE.md global y el de la carpeta padre (`HelpDesk/CLAUDE.md`), que tiene el objetivo del proyecto, el stack y la estructura de repos. Acá va solo lo específico de la API.

## Estado

**Fase 0 completada. Fase 1, bloque H1.1 (setup): construido, falta la mini-clase.** Ya hay scaffold de NestJS 12, Prisma 7.10 instalado, `schema.prisma` validado, la migración `init` aplicada en la rama `dev` de Neon (10 tablas), `PrismaModule` global + `PrismaService` y `GET /health` que hace un `SELECT 1`. Falta repasar los conceptos del bloque (mini-clase) y comparar contra este código.

**Neon:** proyecto `helpdesk` (aws-sa-east-1, Postgres 18), en una cuenta propia del proyecto. Rama `production` (raíz, reservada para el despliegue) y rama `dev` (desarrollo y migraciones). El `.env` local apunta a `dev` y no se commitea; `.env.example` es la plantilla.

**Dos URLs de conexión:** `DATABASE_URL` (host `-pooler`, PgBouncer) es la que usa la app; `DIRECT_URL` (sin `-pooler`) la usa el CLI de Prisma vía `prisma.config.ts`, porque las migraciones no deben pasar por el pooler.

**Cliente generado:** `src/generated/` está en `.gitignore`. En Prisma 7 `migrate dev` no corre `generate` solo: hay que correr `npx prisma generate` después de clonar o cambiar el schema. Pendiente resolverlo para Docker/CI (que `generate` no dependa de un `.env`).

**Scripts de instalación (npm 11):** npm bloquea por defecto los scripts de dependencias. Están aprobados en `allowScripts` de `package.json`, **fijados a 7.10.0** (`prisma`: chequea la versión de Node; `@prisma/engines`: deja listo el motor). Al subir la versión de Prisma hay que volver a aprobarlos con `npm approve-scripts`.

**`npm audit` limpio gracias a `overrides` temporales** en `package.json`. `prisma@7.10.0` (la última 7.x) fija versiones exactas vulnerables de dos dependencias internas: `mysql2` 3.15.3 y, vía `@prisma/config`, `deepmerge-ts` 7.1.5. Se fuerzan `mysql2` 3.24.4 (mismo major) y `deepmerge-ts` 8.0.2 (major nuevo; solo se usa como *merger* al cargar `prisma.config.ts`). Verificado: `prisma validate/generate/migrate status`, tests y una instalación limpia con `npm ci`. `mysql2` no se ejercita (no usamos MySQL). **Quitar los overrides cuando Prisma publique una versión que ya traiga las corregidas** (y volver a auditar al subir de versión). No usar `npm audit fix --force`: instala prisma 6, una versión anterior. Al armar el Dockerfile, probar además `npm ci --omit=dev --omit=peer`: el CLI de `prisma` entra al árbol de producción como peer opcional de `@prisma/client`.

## Documentación de diseño (`docs/`)

- `docs/modelo-de-datos.html`: diagrama entidad-relación del schema, con reglas de borrado, índices y enums.
- `docs/arquitectura-backend.html`: módulos de NestJS, camino de un request, login y cookie, filtro por organización, transacciones, migraciones, adjuntos en S3, cola con SQS y Lambda, despliegue en AWS y testing. Cada sección trae preguntas de estudio.

Se abren en el navegador (necesitan internet para las fuentes). Son diseño propuesto, no código: si contradicen al código o al schema, manda el código.

**Mantenerlos al día:** si un cambio modifica el schema (tabla, campo, índice, regla de borrado, enum), actualizar `docs/modelo-de-datos.html` en el mismo commit y avisarlo. Lo mismo con `docs/arquitectura-backend.html` si se cambia una decisión que allí aparece (por ejemplo dónde vive el filtro por organización). Los diagramas tienen las coordenadas escritas a mano en un script al final del archivo: al editarlos, revisar que no queden solapamientos.

## Stack

- NestJS 12 + TypeScript 6. El scaffold vigente es **ESM** (`"type": "module"`, `module: nodenext`): los imports relativos llevan extensión `.js`. Lint con **oxlint**. Node 24 LTS.
- Prisma ORM **7.10.0, versión fijada** sobre PostgreSQL en Neon (branching por feature; no Prisma Postgres). Prisma 7: el generator `prisma-client` exige `output`, y la URL de conexión va en `prisma.config.ts`, no en el schema.
- Auth: JWT en cookie httpOnly/secure/sameSite. El guard extrae el token de `req.cookies`, no del header `Authorization` (ver resolución en el CLAUDE.md global).
- Testing: **Vitest** (`npm test` unitarios, `npm run test:e2e` integración). Es el default del scaffold de Nest 12 y el mismo runner que el frontend. Reemplaza la decisión original de Jest; la skill `vitest` aplica, no `javascript-typescript-jest`. Verificado que la DI de Nest funciona en los tests con inyección por constructor.
- Cloud (Fase 8): imagen Docker en ECR corriendo en ECS Fargate, S3 para adjuntos, SQS + Lambda para trabajo asíncrono (emails), Secrets Manager, CloudWatch. La base sigue en Neon; RDS solo como experimento opcional al final. Verificar costos antes de crear recursos.

## Decisiones tomadas

El detalle de tablas, índices y borrados está en `prisma/schema.prisma`; acá solo lo que no se deduce de leerlo.

- **Multi-tenancy:** tablas compartidas, con `organizationId` en cada tabla de negocio. El `organizationId` sale **siempre** del JWT (`req.user`), nunca del body, params ni query, y toda query filtra por él.
- **IDs:** UUID v7 (`uuid(7)`).
- **Email de `User`:** único global, guardado en minúsculas (normalizar en el service).
- **Customer** es un contacto que abre tickets, no inicia sesión. Roles de usuario: `ADMIN`, `AGENT`.
- **Estado y prioridad** son enums. **Category** es una tabla por organización.
- **Etiquetas (`Tag`):** relación N a N con `Ticket` mediante la tabla intermedia **explícita** `TicketTag` (no la implícita de Prisma, para que lleve `organizationId`), con PK compuesta `(ticketId, tagId)` y `CASCADE` en ambas FKs. Se agregó al alcance a propósito, para ejercitar el patrón N a N. Las tablas se crean en la primera migración (H1.1); el CRUD y la UI van en el H3. Que ticket y etiqueta sean de la misma organización se valida en el service.
- Los usuarios no se borran: se desactivan (`isActive`), porque comentarios e historial los referencian.
- **Número de ticket** legible por organización: `Organization.ticketSeq` + `Ticket.number`, incrementado de forma atómica dentro de la transacción que crea el ticket (el `UPDATE` bloquea la fila). Único por `(organizationId, number)`.
- **Transacciones que ya están identificadas:** el registro crea `Organization` + primer `User` ADMIN; crear un ticket toca contador + ticket + log; cambiar el estado escribe `Ticket` + `ActivityLog`.
- **Versión de Prisma: 7.10.0 fijada** (decidido en H1.1). Prisma 8 (`latest` en npm, 8.0.0-rc.17) es un release candidate con otra API (contract-first, `db.orm...`, `db.transaction`) y puede leer un `schema.prisma` de la 7 como contrato; se reevalúa cuando salga estable. Hay guía oficial de migración por fases.
- **Adjuntos:** van directo del navegador a S3 con URL prefirmada. En Postgres queda solo la metadata y `storageKey`; la key lleva el `organizationId` como prefijo.

## Decisiones abiertas (no asumir: resolver con el usuario cuando toque)

- Dónde vive el filtro por organización: explícito en cada query o centralizado (p. ej. una extensión del cliente de Prisma). Se decide en la Fase 2 con casos reales.
- Qué base usan los tests de integración: rama de Neon o Postgres en Docker.
- Cookie entre el front (Vercel) y la API (AWS): si quedan en sitios distintos, el navegador la trata como de terceros. Lo más limpio es un dominio común (`app.` y `api.`). Verificar al integrar el front; afecta CORS y `SameSite`.
- Qué pasa con un JWT ya emitido cuando se desactiva al usuario (vencimiento corto, chequeo en cada request, etc.).

## Alcance y orden de trabajo

Acordado:
- **Cortes verticales** con el front: primero auth de punta a punta, después tickets; no todo el back y después todo el front.
- **Tests desde el primer corte.** Prioridad: integración (auth, permisos, aislamiento entre organizaciones, transacciones); unit solo donde haya lógica real.
- **Despliegue mínimo después del H1.**
- Hitos y bloques de trabajo: `../estudio/GUIA.md` y `../estudio/H1.md` (leer solo el bloque que se indique). Las decisiones a resolver en cada bloque están marcadas ahí.

**Fuera del MVP:** Knowledge Base, SLA, integraciones, realtime, IA, Row-Level Security de Postgres, foreign key compuesta para garantizar consistencia entre tenants (por ahora se valida en el service) y el patrón outbox.

## Cómo trabajar acá

El usuario viene de frontend. Al introducir un concepto de backend (transacciones, guards, inyección de dependencias, migraciones, etc.), explicarlo antes de aplicarlo: el objetivo es entender y poder defender cada decisión, no solo que funcione.

## Convenciones

- Git: ramas cortas desde `develop`, conventional commits. `main` solo se actualiza con un release explícito.
- Skills a usar según la tarea: `nestjs-best-practices`, `prisma-cli`, `prisma-client-api`, `postgresql-table-design`, `vitest`, `auth-implementation-patterns`.
- Los cambios de contrato (DTOs, endpoints, errores, cookies) se avisan explícitamente: `helpdesk-web` es otro repo y se actualiza aparte.
