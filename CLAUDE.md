# CLAUDE.md — Inventario Kilker (empresa de pinturas)

> Manual operativo para agentes (Claude Code) y desarrolladores que trabajen este repo.
> **Idioma de toda la documentación del proyecto: español.**
> Última actualización: 2026-08-04 · Estado: **app funcional end-to-end contra Supabase**
> (inventario, ventas, transferencias, gastos, cortes y reportes). Sin specs formales:
> los requisitos se han ido definiendo por QA con el cliente.
>
> ⚠️ **La fuente de verdad es el código**, no estos documentos. Ante cualquier duda:
> `kilker-inventario/server/db/schema.ts` (esquema), `server/api/` (reglas de negocio)
> y `app/` (UI).

---

## 1. Resumen del proyecto

Sistema de **inventario web** para una empresa de pinturas con **varias sucursales**.

- **Solo navegador.** Los equipos de las sucursales tienen **bloqueo de instalación**, así
  que no se puede instalar software de escritorio ni desplegar app por app en cada lugar.
  Por eso es una aplicación web centralizada a la que se accede vía navegador.
- **Multi-sucursal.** El stock se controla por sucursal; debe soportar varios usuarios y
  roles trabajando en paralelo.

> ⚠️ **No hay documento formal de especificaciones.** Los requisitos se han ido
> definiendo en rondas de QA con el cliente y quedaron plasmados **en el código**.
> No inventes requisitos: cuando falte un dato, márcalo como **supuesto** y regístralo en
> [`docs/CONTEXTO.md`](docs/CONTEXTO.md) → "Preguntas abiertas".

---

## 2. Stack tecnológico

| Capa             | Tecnología                                                       |
|------------------|------------------------------------------------------------------|
| App (front+back) | **Nuxt 4 (Vue 3 + TypeScript)** — UI + servidor Nitro            |
| Estado UI        | **Pinia** (`@pinia/nuxt`), Vue Router (incluido en Nuxt)         |
| UI               | **Nuxt UI v4** (Tailwind v4) + iconos `@iconify-json/lucide`     |
| ORM              | **Drizzle ORM** + `drizzle-kit` (migraciones)                    |
| Base de datos    | **Supabase (PostgreSQL gestionado)**                             |
| Auth             | **Supabase Auth** (módulo `@nuxtjs/supabase`) + roles propios    |
| Exportación      | **SheetJS (`xlsx`)** a Excel y **pdfmake** a PDF, desde el cliente |
| Hosting          | **Vercel** (despliegue del Nuxt)                                 |

> `pdfmake` sí se usa (ticket de venta y libro de dinero en PDF), siempre con
> **import dinámico**: el bundle con las fuentes embebidas pesa ~2 MB y sólo corre
> en el navegador. `@canvasjs/charts` está instalado pero **hoy no se usa** en
> `app/` (candidato a limpiar o a usar cuando entren gráficas).

### Historia de la decisión (por qué este stack)

La idea original era **Nuxt + TS + Drizzle**. Como el único hosting era **cPanel solo-PHP**,
se pivotó a un backend PHP/Laravel… pero el cPanel **no tiene SSH ni Composer**, lo que hace
**inviable operar Laravel** ahí (no se pueden instalar dependencias ni correr migraciones de
forma razonable). La empresa autorizó **Vercel**, una plataforma Node/serverless, lo que
**devuelve la viabilidad del stack original**: **Nuxt + Drizzle**, con **Supabase**
(Postgres + Auth) como base de datos gestionada. Decisión completa con alternativas en
[`docs/CONTEXTO.md`](docs/CONTEXTO.md).

---

## 3. Arquitectura y despliegue 

```
Equipo en sucursal (navegador)
        │  HTTPS
        ▼
Vercel  ── Nuxt 4 (Vue SPA + servidor Nitro) ──────────────┐
 ├── pages/ + components/        → interfaz (Vue)           │
 └── server/api/                 → API + lógica de negocio  │  (Drizzle)
                                                            ▼
Supabase
 ├── Auth      → login, sesiones, JWT
 └── Postgres  → datos del inventario  ◄── Drizzle se conecta aquí
```

- **Vercel** hospeda toda la app Nuxt (UI + servidor). Despliegue automático por cada push
  al conectar el repositorio.
- **Lógica de negocio** (movimientos de stock, transferencias) vive en `server/api/` y usa
  **Drizzle** contra el Postgres de Supabase, con **transacciones** para mantener
  consistencia entre sucursales/usuarios concurrentes.
- **Auth:** Supabase Auth gestiona login/sesiones; `@nuxtjs/supabase` aporta middleware de
  rutas y clientes (servidor/cliente).
- **Conexión a Postgres en serverless:** usar el **pooler de Supabase (Supavisor)** en
  runtime y la **conexión directa** para migraciones (ver §8).

---

## 4. Estructura de carpetas (real)

La app Nuxt vive en el subdirectorio **`kilker-inventario/`** (no en la raíz del repo).
Nuxt 4 usa `app/` como `srcDir`.

```
Kilker_Inventory/
├── CLAUDE.md                    ← este archivo
├── docs/
│   ├── CONTEXTO.md              ← negocio, decisiones (ADR), preguntas abiertas
│   ├── MODELO-DATOS.md          ← modelo de datos real (resumen de schema.ts)
│   ├── ROADMAP.md               ← fases del proyecto
│   └── CONVENCIONES-AGENTE.md   ← acuerdos de trabajo agente ↔ usuario
└── kilker-inventario/
    ├── nuxt.config.ts  ·  drizzle.config.ts  ·  eslint.config.mjs
    ├── app/
    │   ├── pages/               ← rutas (productos, ventas, movimientos, transferencias,
    │   │                          gastos, clientes, cortes, tickets, tiendas, empleados…)
    │   ├── layouts/default.vue  ← sidebar + header (nav por rol, badge de sucursal)
    │   ├── components/          ← FiltroPeriodo.vue, FiltroCortePeriodo.vue
    │   ├── composables/         ← useInventoryApi.ts, usePages.ts, useExpenses.ts…
    │   ├── middleware/auth.global.ts  ← guard de sesión/rol (solo cliente)
    │   ├── types/               ← inventario.ts (contratos de la API), route.d.ts
    │   └── assets/css/main.css
    ├── server/
    │   ├── api/                 ← endpoints REST (lógica de negocio + Drizzle)
    │   ├── db/
    │   │   ├── schema.ts        ← schema Drizzle (FUENTE DE VERDAD del esquema)
    │   │   ├── index.ts         ← cliente Drizzle (useDb)
    │   │   ├── migrations/      ← SQL generado por drizzle-kit (0000–0022)
    │   │   └── seed.ts · seed-auth.ts
    │   └── utils/               ← auth.ts, corrections.ts, inventoryFifo.ts,
    │                              supabaseAdmin.ts
    └── scripts/                 ← utilidades puntuales (fix-transfer-costs.ts)
```

> ⚠️ No hay `stores/` de Pinia en uso: el estado compartido se resuelve con `useState`
> dentro de los composables. `@pinia/nuxt` sigue instalado pero sin stores propios.
> Las migraciones **no** están en `drizzle/` sino en **`server/db/migrations/`**
> (ver `drizzle.config.ts`).

---

## 5. Comandos de desarrollo

> Ejecutar **dentro de `kilker-inventario/`** (es donde vive la app Nuxt).

```bash
cd kilker-inventario
npm install
npm run dev                  # servidor de desarrollo Nuxt (http://localhost:3000)
npm run build                # build de producción
npx eslint .                 # lint (config en eslint.config.mjs vía @nuxt/eslint)
npm run typecheck            # chequeo de tipos (vue-tsc); eslint y dev NO chequean tipos

npm run db:generate          # genera SQL de migración desde server/db/schema.ts
npm run db:migrate           # aplica migraciones a Supabase (usa DIRECT_URL, puerto 5432)
npm run db:seed              # datos de prueba          (server/db/seed.ts)
npm run db:seed:auth         # usuarios de prueba en Auth (server/db/seed-auth.ts)
```

**Despliegue:** conectar el repo a **Vercel** → deploy automático en cada push. Configurar
variables de entorno (Supabase + `DATABASE_URL`) en el panel de Vercel (ver §8).

---

## 6. Convenciones

- **TypeScript strict**. **ESLint + Prettier**.
- **Esquema y datos:** se modifican **solo** vía **Drizzle** (`schema.ts` + migraciones de
  `drizzle-kit`). **Nunca** alterar el esquema a mano en el panel de Supabase (se
  desincroniza del `schema.ts`).
- **Secretos** (service_role key de Supabase, `DATABASE_URL`) **solo en el servidor**
  (`server/`), nunca en código cliente. Usar `runtimeConfig` de Nuxt.
- **Ramas:** `main` (estable) ← `Development` (integración). Feature branches → PR a
  `Development`.
- **Commits:** imperativo, Conventional Commits (`feat:`, `fix:`, `docs:`…).
- **Convención de trabajo del agente (acuse al usuario):** cada vez que el agente
  **termina de implementar un componente o una función**, debe cerrar ese mensaje con el
  nombre del usuario y una carita feliz, exactamente: **`Fernando 😊`**. Se aplica **una
  vez por componente/función completada**. Detalle y futuros acuerdos de trabajo en
  [`docs/CONVENCIONES-AGENTE.md`](docs/CONVENCIONES-AGENTE.md).

---

## 7. Auth y roles

- **Supabase Auth** vía `@nuxtjs/supabase` (email/contraseña; roles
  `admin | empleado | observador | admin_tienda`).
- Tabla **`profiles`** (1:1 con `auth.users`) guarda datos de aplicación + **rol** + `store_id`.
- Roles/permisos se verifican en `server/utils/auth.ts` → `requireProfile(event,{role})`
  (en endpoints de escritura) y `getOptionalProfile(event)` (para `GET /api/me`); reforzado
  con **RLS** en Supabase (sin policies = acceso solo server-side, que bypassa RLS).
- ⚠️ **Auth en la UI se hace con Bearer, NO con cookie.** Con este setup
  (`@nuxtjs/supabase` v2 + Nuxt 4), `serverSupabaseUser(event)` **no resuelve el usuario
  desde la cookie** aunque ésta sea válida y no esté expirada (verificado). El path
  `Authorization: Bearer <access_token>` sí funciona. Por eso las llamadas autenticadas del
  cliente (`/api/me` y todas las escrituras) adjuntan el Bearer tomado de la sesión viva de
  Supabase (`supabase.auth.getSession()`), que siempre está fresca. `requireProfile` acepta
  ambos paths. Las lecturas públicas (`/api/products`, `/api/stores`, `/api/categories`) no
  requieren auth; el resto de endpoints sí (`requireProfile`).
- **Reparto de permisos vigente (lo que hace el código hoy):**
  - **Solo admin (de la EMPRESA):** borrado de productos, categorías y kits, **alta**
    de sucursales y su activación/desactivación, anulación de ventas
    (`POST /api/sales/:id/void`), resolución de tickets, anulación de entradas de stock
    (`POST /api/movements/:id/void`) y de gastos (`POST /api/expenses/:id/void`),
    **borrado del último corte de caja** (`DELETE /api/cortes/:id`), **borrado y edición
    de pagos** (los tres `payments/:paymentId` y `payments` PATCH de ventas, entradas y
    gastos), **corrección de entradas** (`PATCH /api/movements/:id`: revalúa el inventario
    hacia atrás, así que va con las anulaciones) y **el cambio de contraseña de un usuario
    existente** (`PATCH /api/users/:id`).
  - **Admin + empleado:** vender, registrar entradas, crear/recibir/cancelar
    transferencias, gastos y sus pagos, clientes, cortes de caja y abrir tickets.
  - **`admin_tienda` (administrador de sucursal):** es el encargado de UNA tienda,
    distinto del `admin` de la empresa. **Opera acotado a su sucursal igual que un
    empleado** (vende, captura entradas, transfiere, gastos, cortes, tickets),
    **gestiona el catálogo compartido** (alta y edición de productos, kits,
    **muestras** y categorías: `/productos/nuevo`, `/productos/:id/editar`,
    `/categorias`) y **entra a la sección de Administración** —`/tiendas`,
    `/empleados`, `/cuentas` y `/cuentas/movimientos`— con `ADMIN_AREA_ROLES`
    (`server/utils/auth.ts`; espejo en la UI: `ADMIN_AREA_ROLES` de
    `app/types/inventario.ts` y `canAdminister`/`isCompanyAdmin` de `useMe()`).
    **Entrar no es poder todo lo del admin.** Ahí queda acotado:
    - **Empleados:** `GET /api/users` solo le devuelve a la gente de SU sucursal (el
      recorte va en el `where`, no en el `map`, para que el `count()` de la paginación
      cuente lo mismo que la página). Da de alta y edita a los suyos, pero **no puede
      asignar roles globales** ni **cambiarles la contraseña**.
      ⚠️ La contraseña se le niega solo en el `PATCH`, no en el alta: la INICIAL la pone
      él —sin ella no podría dar de alta a nadie, y ahí todavía no hay sesión de nadie
      que suplantar—, pero cambiársela a un usuario existente es poder entrar como esa
      persona, y entonces `created_by`/`edited_by`/`voided_by` dejan de decir quién hizo
      cada venta, corte o gasto. Reponer una olvidada se le pide al admin.
      ⚠️ **Esa es la guarda anti-escalada y sin ella todo lo demás es decorativo:** con
      `/empleados` abierto podía crearse una cuenta `admin` —o ponerse el rol a sí mismo,
      porque la única guarda que había impedía que un admin se quitara el suyo, no que
      otro se lo pusiera— y con ella anular, borrar cortes y borrar pagos. La regla vive
      en `assertCanAssignRole` y se explica sola: **un rol acotado solo puede asignar
      roles acotados**, o sea `isStoreScopedRole` otra vez, sin lista nueva que mantener
      —un rol acotado futuro nace asignable y uno global nace prohibido—. `storeId` se
      resuelve con `resolveTargetStoreId`, que ignora el del body igual que en ventas y
      entradas, así que tampoco puede mover personal a otra tienda.
    - **Sucursales:** ve todas, edita **solo la suya** (`assertOwnStore`) y **no puede
      cambiarle el estado activo**. ⚠️ Desactivar una tienda desactiva EN CASCADA a todo
      su personal acotado, él incluido: se dejaría a sí mismo y a su equipo fuera del
      sistema y solo un admin de la empresa podría revertirlo. El alta de sucursales
      sigue siendo del admin. ⚠️ La guarda compara `isActive` **contra lo guardado**, no
      contra "vino en el body": la pantalla manda el cuerpo completo aunque solo se
      cambie el nombre, y rechazar por presencia lo dejaba sin poder editar nada (el
      mismo error que ya se había cometido en el `PATCH` de gastos).
    - **Cuentas bancarias:** alta y edición. Una cuenta es una **bolsa**: crearla no mueve
      un peso, así que no cae del lado de las anulaciones. No llevan `store_id` (son de la
      empresa), así que aquí no hay nada que acotar.
    - **Movimientos de banco:** lee el libro **y asienta movimientos manuales**. Es un
      permiso fuerte (mete o saca dinero sin documento que lo respalde), pero el libro es
      APPEND-ONLY y cada fila guarda quién la capturó: un error se compensa con otro
      movimiento y quedan los dos. Eso es lo que lo separa de una anulación, que sí borra
      —los abonos de la venta, la entrada o el gasto— y sigue siendo del admin.
      ⚠️ Su `store_id` (procedencia, **nullable**) no se le fuerza: puede capturar "sin
      sucursal" —un retiro general no es de ninguna tienda— y solo se le rechaza
      atribuirlo a OTRA. Forzarlo con `resolveTargetStoreId` habría vuelto cada retiro
      suyo un movimiento de su sucursal, que es un dato falso.
    **No puede:** borrar del catálogo, anular ventas, entradas o gastos **ni corregir
    entradas** (para las cuatro cosas abre ticket de corrección, como el empleado),
    resolver tickets, borrar cortes de caja, borrar ni editar pagos, dar de alta o
    desactivar sucursales, ni cambiarle la contraseña a un usuario ya creado. Lleva
    `store_id` obligatorio, igual que el empleado.
  - **Solo lectura (`observador`):** ve **todo** (todas las sucursales, todos los
    listados, tickets, cortes, gastos, sucursales y empleados) pero **no puede
    escribir nada**. El candado es central: `requireProfile` rechaza con 403
    cualquier método distinto de `GET` para los roles de `READ_ONLY_ROLES`
    (`server/utils/auth.ts`). Está ahí a propósito y no endpoint por endpoint —
    hay 14 rutas de escritura que llaman `requireProfile(event)` sin exigir rol,
    y así un endpoint nuevo nace protegido sin que nadie lo recuerde. En la UI el
    espejo es `canWrite` de `useMe()`, que **solo esconde botones**; la
    autorización real es la del servidor. Va sin sucursal (`store_id` null).
  - ⚠️ **Aislamiento por sucursal: el corte es `isStoreScopedRole(role)`, NO
    `role === 'empleado'`** (`server/utils/auth.ts`, espejo en la UI:
    `STORE_SCOPED_ROLES` de `app/types/inventario.ts` y `isStoreScoped`/
    `seesAllStores` de `useMe()`). Los roles acotados —hoy `empleado` y
    `admin_tienda`— solo operan y solo ven su tienda (el backend ignora el
    `storeId` del body y usa `profile.storeId`); `admin` y `observador` ven todas y
    pueden filtrar por `?storeId`. El literal `role === 'empleado'` estaba repetido
    en ~30 endpoints: cada copia era un sitio donde olvidar un rol acotado nuevo lo
    dejaba leyendo las ventas de las demás sucursales. **Un rol acotado nuevo se
    agrega en `STORE_SCOPED_ROLE_LIST` y nada más**; uno global no requiere tocar
    ningún `GET`. Los roles acotados exigen `store_id` (lo validan
    `POST /api/users` y `PATCH /api/users/:id`) y la baja de una sucursal los
    desactiva en cascada.
  - **Catálogo compartido:** `CATALOG_MANAGER_ROLES` (`admin`, `admin_tienda`) es lo
    que exigen los `POST`/`PATCH` de products (productos **y muestras**: es el mismo
    endpoint, con `sampleOfProductId`), kits y categories. Los `DELETE` siguen
    pidiendo `role: 'admin'` a secas. En la UI el espejo es `canManageCatalog` de
    `useMe()` (esconde botones; la autorización real es la del servidor).
- ⚠️ **`requireProfile` cachea el perfil** en dos niveles (`server/utils/auth.ts`):
  por request (`event.context`) y por token con **TTL de 60 s** a nivel de módulo.
  Sin esto, cada petición autenticada costaba un round-trip HTTP a
  `/auth/v1/user` de Supabase, y una sola carga del dashboard generaba ~50.
  **Consecuencia:** desactivar un usuario o cambiarle rol/sucursal tarda hasta 60 s
  en aplicar, salvo que se llame `invalidateProfileCache(userId)` — ya lo hacen
  `PATCH /api/users/:id` y `PATCH /api/stores/:id` (este último para la cascada a
  sus empleados). El caché es **por proceso**: en Vercel cada instancia tiene el suyo.

---

## 8. Despliegue a Vercel + Supabase — caveats

- ⚠️ **Plan de Vercel:** el plan **Hobby es solo para uso NO comercial**. Para producción de
  empresa se requiere **Vercel Pro (~$20 USD/mes por usuario)**.
- ⚠️ **Plan de Supabase:** el **Free** pausa el proyecto tras inactividad y tiene límites de
  tamaño; producción probablemente requiera **Pro (~$25 USD/mes)**.
- **Conexión a Postgres en serverless:** usar la cadena del **pooler de transacciones
  (Supavisor, puerto 6543)** en runtime (con `prepare: false` en postgres.js) para no agotar
  conexiones; usar la **conexión directa (5432)** para `drizzle-kit migrate`.
- **Región:** elegir región de Vercel y de Supabase **cercana a México** para menor latencia.
- **Variables de entorno** en Vercel (nunca commitear `.env`): `SUPABASE_URL`,
  `SUPABASE_KEY` (anon/pública), `SUPABASE_SERVICE_KEY` (solo servidor), `DATABASE_URL`
  (runtime, pooler 6543) y **`DIRECT_URL`** (5432, la que consume `drizzle.config.ts`
  para generar/aplicar migraciones).

---

## 9. Reglas para agentes

1. **No inventes specs.** Si falta un requisito, márcalo como supuesto en "Preguntas
   abiertas" de [`docs/CONTEXTO.md`](docs/CONTEXTO.md).
2. **Documentación en español**, alineada con el resto de los `.md`.
3. **Mantén los docs sincronizados:** si cambias stack, arquitectura o modelo de datos,
   actualiza `CLAUDE.md`, `CONTEXTO.md`, `MODELO-DATOS.md` y `ROADMAP.md`.
4. **No alteres el esquema fuera de Drizzle** (ni a mano en Supabase).
5. **Sin PHP/Laravel ni servidores aparte:** el backend son las rutas `server/` de Nuxt
   (Node/TypeScript). Todo el stack es TypeScript.
6. **Secretos solo en el servidor.** Nunca exponer la service_role key ni `DATABASE_URL` al
   cliente.

---

## 10. Estado actual (agosto 2026)

La app **funciona end-to-end contra Supabase**: catálogo, entradas, ventas, transferencias,
clientes, gastos, cortes de caja, tickets, administración y reportes. Ya no queda nada de
datos mock. **Base de datos:** 22 tablas + 11 enums, migraciones `0000`–`0040` en
`server/db/migrations/` (RLS habilitado sin policies → acceso solo server-side).
⚠️ `sale_payments` ya está en `schema.ts` pero **su migración está pendiente de generar**
(`npm run db:generate` + `npm run db:migrate`): sin ella, `GET /api/sales` truena.
El IVA de las entradas (**`stock_movements.iva` / `total_to_pay`**, ver §10.2) ya está
aplicado: migración **`0040`**.

> Este apartado es un **resumen**, no un changelog. La verdad está en el código:
> `server/db/schema.ts`, `server/api/**` y `app/**`.

### 10.1 Módulos implementados

| Módulo | Pantallas | Endpoints |
|--------|-----------|-----------|
| **Catálogo** | `productos/index`, `productos/nuevo` (pestañas Producto / Kit / **Muestras**; `?tipo=muestra\|kit` la preselecciona), **`productos/muestras`** (listado de muestras: SKU, nombre, base y precio $0 — sin existencias, porque son las del base), `productos/[id]/editar` | `GET/POST /api/products` (`?samples=exclude\|include\|only`), `GET/PATCH/DELETE /api/products/:id`, `GET /api/products/:id/inventory-value` |
| **Categorías** | `categorias/index` | `GET/POST /api/categories`, `PATCH/DELETE /api/categories/:id` |
| **Entradas de stock** | `movimientos/entrada`, `movimientos/index` (modal de pagos, panel de corrección, historial de correcciones) | `POST /api/movements/entrada`, `GET /api/movements`, **`PATCH /api/movements/:id`**, **`GET /api/movements/:id/edits`**, `POST /api/movements/:id/void`, `GET/POST /api/movements/:id/payments` |
| **Ventas** | `ventas/nueva`, `ventas/index` (modal de pagos) | `POST/GET /api/sales`, `GET /api/sales/:id`, `POST /api/sales/:id/void`, `GET/POST /api/sales/:id/payments` |
| **Transferencias** | `transferencias/nueva`, `transferencias/index` | `POST/GET /api/transfers`, `GET /api/transfers/:id`, `POST /api/transfers/:id/receive`, `POST /api/transfers/:id/cancel` |
| **Clientes** | `clientes/index` | `GET/POST /api/customers`, `PATCH/DELETE /api/customers/:id` |
| **Gastos** | `gastos/index` | `GET/POST /api/expenses` (filtros `?q`, `?paidBy`, `?type`, `?storeId`, `?hideVoided=true`, fechas), `PATCH /api/expenses/:id`, `GET/POST /api/expenses/:id/payments`, `POST /api/expenses/:id/void` |
| **Cortes de caja** | `cortes/index` | `GET/POST /api/cortes`, `GET /api/cortes/:id`, **`DELETE /api/cortes/:id`** |
| **Tickets de corrección** | `tickets/ventas`, `tickets/entradas`, `tickets/gastos` (las tres montan `components/TicketsPanel.vue`; `tickets/index` solo redirige a ventas) | `GET/POST /api/tickets` (filtro `?target=factura\|movimiento\|gasto`), `POST /api/tickets/:id/resolve` |
| **Administración** | `tiendas/index`, `empleados/index`, `cuentas/index`, `cuentas/movimientos` | `GET/POST /api/stores`, `PATCH /api/stores/:id`, `GET/POST /api/users`, `PATCH /api/users/:id`, `GET/POST /api/bank-accounts`, `PATCH /api/bank-accounts/:id`, `GET/POST /api/banks-movements`. Las cuatro pantallas las abre `ADMIN_AREA_ROLES` (`admin` + `admin_tienda`), pero el de sucursal va acotado — ver §7. |
| **Reportes / Dashboard** | `dashboard` | `GET /api/dashboard/summary` (agregado del dashboard), `GET /api/reports/monthly-inventory`, `/api/reports/top-products`, `/api/reports/inventory-value`, `/api/average-costs` |

- **Auth/UI:** login por Supabase Auth, guard global solo-cliente
  (`app/middleware/auth.global.ts`), nav en secciones plegables filtrada por rol y badge de
  sucursal en el header (`app/layouts/default.vue`). Layout responsivo (sidebar fija en
  desktop, drawer en móvil).
- **Paginación** (`?page&pageSize`, respuesta `{data,total,page,pageSize}`) en products,
  movements, sales, transfers, tickets, cortes, customers, expenses, users y
  **bank-accounts**. Sin `page` en la query, esos endpoints devuelven el arreglo completo
  (lo usan las exportaciones).
  ⚠️ En **bank-accounts** ese "sin `page`" es una dependencia dura, no una comodidad:
  `SelectorCuentaPago.vue` pide la lista COMPLETA para ofrecer las cuentas al capturar un
  pago. Por eso la pantalla `/cuentas` usa `useBankAccountsHistory()` (paginado, con `?q`)
  y el selector sigue con `useBankAccounts()` (completo) — son **dos estados distintos**,
  así que dar de alta o desactivar una cuenta refresca los dos (`refreshAll()` en la
  página). Paginar esa respuesta por omisión dejaría al selector sin la mitad de las
  cuentas, y no se notaría hasta que faltara una al cobrar.
  ⚠️ **Excepción: `GET /api/sales`.** Sin `?page` recorta a **200 filas** salvo que se
  mande `?all=true`, y lo hace en silencio (devuelve un arreglo que parece completo). Por
  eso las exportaciones de `/ventas` salían truncadas. Usar siempre `useAllSales()`
  (`useInventoryApi.ts`), que manda el flag, en vez de pegarle al endpoint a mano.
- ⚠️ **Sumatorias de los listados: las calcula el SERVIDOR, no la página.**
  `GET /api/sales`, `/api/movements` y `/api/expenses` devuelven, junto a la página,
  un `totals` agregado sobre **todo el filtro** (`count(*) filter (…)` en la misma
  pasada que el `count()` de paginación). Las pantallas lo pintan con
  `app/components/TarjetaTotal.vue`. **No sumes el arreglo que llega**: son listados
  paginados de 100 filas, así que eso daría el total de la página y cambiaría al pasar
  a la siguiente — es justo el `totalsSummary` muerto que se borró de `/gastos`.
  Tres reglas del agregado:
  - **Lo anulado no suma** (venta anulada, entrada revertida, gasto anulado) pero **se
    informa aparte** (`voided*`): la tarjeta dice cuánto quedó fuera, porque el listado
    de abajo sí muestra esas filas y si no cuadran a ojo parece un error.
  - En **entradas** "anulada" no es una columna: se deriva con un `not exists` sobre la
    `anulacion` que la revierte (kardex append-only), sobre todo el filtro y no solo
    sobre los ids de la página.
  - En **gastos y en ventas** el IVA sale de las columnas GENERADAS (`iva`,
    `total_to_pay`), nunca recalculado. `app/utils/iva.ts` (tasa única — estaba copiada
    en tres pantallas) solo sirve para **previsualizar** un formulario antes de guardar.
- **Filtros compartidos:** `app/components/FiltroPeriodo.vue` y `FiltroCortePeriodo.vue`
  (Todo/Día/Semana/Mes sobre el periodo concreto elegido + búsqueda `?q`).
- **Filtro por estado de pago** (`?paymentStatus=pendiente|parcial|pagado`) en
  `GET /api/sales`, `/api/movements` y `/api/expenses`, con su select en las tres
  pantallas. ⚠️ El estado se deriva en TS al mapear, pero para filtrar un listado
  paginado va **en SQL, en el `where`** (`server/utils/paymentStatus.ts`), así que la
  regla está escrita dos veces: si cambia en el `map` de un endpoint, cambia ahí también.
  Las anuladas nunca entran en ninguno de los tres estados.
- **Limpiar filtros:** `app/components/BotonLimpiarFiltros.vue`, en todos los listados y
  en los tres dashboards. El botón solo unifica cómo se ve y cuándo se habilita
  (`:active`); **qué se limpia lo decide cada pantalla** en su `@clear`, porque periodo y
  búsqueda son comunes pero sucursal, estado, producto o tipo viven en cada página.
  ⚠️ **No es cosmético:** los filtros de ventas, entradas, gastos, cortes, transferencias
  y tickets viven en `useState`, o sea que son COMPARTIDOS y sobreviven a la navegación —
  un periodo puesto hace dos días sigue aplicado al volver y parece que faltan datos.
  Dos detalles al agregar una pantalla nueva:
  - **Limpia todos los refs en la misma tick.** El watcher del composable agrupa los
    cambios síncronos, así que se dispara UNA recarga y no una por filtro.
  - **El componente de periodo se resincroniza solo** cuando `from`/`to` quedan en
    `undefined` (vuelve a «Todo»). Ese watcher existe en los DOS componentes; sin él,
    limpiar dejaba el chip «Mes» marcado mostrando todo el histórico, y volver a
    pulsarlo no reparaba nada porque `period` ya valía eso.
- **Exportación a Excel** (SheetJS, en el cliente) desde catálogo (valor de inventario),
  historial de entradas, historial de ventas (hoja resumen + hoja de líneas) y **gastos**
  (una sola hoja `Gastos`, una fila por factura; "con filtro" respeta también `?hideVoided`), con dos
  variantes: "Exportar todo" y "Exportar con filtro". El de ventas lleva **IVA (16%) y
  Total con IVA** en la hoja `Resumen` (por bucket) y en la hoja `Ventas` (por factura);
  el IVA del bucket se saca del total del bucket, **no** sumando el IVA factura por
  factura (redondear y luego sumar deja centavos contra "Total con IVA").
  ⚠️ **Exportar es una LECTURA: la ven todos los roles**, incluido el observador. El botón
  del catálogo vivía dentro del `v-if="canManageCatalog"` de "Nuevo producto" y por eso el
  empleado no podía bajar el Excel aunque el endpoint sí se lo permitía; son permisos
  distintos y van en `v-if` distintos. El aislamiento lo pone el servidor: para un rol
  acotado, `inventory-value` devuelve solo su sucursal, así que su Excel lleva únicamente
  su tienda y los productos con stock en otra caen en el grupo
  "Sin existencias en tu sucursal" (la etiqueta cambia según el rol, para no afirmar que
  no hay existencias en ningún lado).
- **Exportación a PDF** (pdfmake, en el cliente) del ticket de venta
  (`app/utils/ticketPdf.ts`) y del **libro de dinero filtrado**
  (`app/utils/banksMovementsPdf.ts`, botón en `/cuentas/movimientos`). El del
  libro va **apaisado** y con las filas de la más VIEJA a la más nueva, al revés
  que la pantalla: la columna de saldo sólo se lee hacia abajo si el tiempo
  avanza hacia abajo. Pide las filas **sin `?page`** —el endpoint devuelve todo,
  sin recortes silenciosos— para que el PDF no salga con la página que se está
  viendo. La fecha la formatea `fmtLedgerDate`, exportada del mismo módulo y
  usada también por la pantalla: con dos copias, un arreglo en una dejaba al PDF
  diciendo un día distinto.

### 10.2 Reglas de negocio implementadas (lo no obvio)

- **Kardex append-only.** `stock_movements` nunca se actualiza ni se borra (trigger en la
  migración `0001`); toda corrección es una fila nueva `anulacion` ligada por
  `reverses_movement_id`. `inventory.quantity` es el saldo materializado que se mueve en la
  misma transacción.
- ⚠️ **Toda operación que valida un estado y luego actúa bloquea la fila primero**
  (`SELECT … FOR UPDATE` dentro de la transacción). En READ COMMITTED, leer
  `status` y decidir sin candado deja pasar dos peticiones simultáneas —basta un
  doble clic— y el efecto se aplica dos veces (stock duplicado, corte repetido).
  Ya lo hacen: `transfers/:id/receive`, `transfers/:id/cancel`, `tickets/:id/resolve`,
  `voidInvoiceTx`, `voidMovementTx`, `POST /api/sales` (folio **y existencias**) y
  `POST /api/cortes`. ⚠️ En ventas el candado de la tienda se toma **antes** de validar
  el stock: cuando se tomaba después (solo para el folio), dos ventas simultáneas del
  último artículo leían el mismo saldo, las dos pasaban y el stock quedaba en negativo
  — que es como nacen las ventas sin respaldo que descuadran el inventario.
  **Cualquier endpoint nuevo con el patrón "leer estado → actuar" debe hacer lo mismo.**
- **Fecha efectiva de un movimiento** (`server/utils/movementDates.ts`):
  `coalesce(supplier_invoice_date, created_at)` — la de la factura del proveedor si
  existe, si no la de captura. `supplier_invoice_date` es **nullable**, y compararla a
  secas hacía desaparecer del filtro por periodo toda entrada sin factura (`NULL >= …`
  es falso en SQL). El helper existe en las dos formas —`effectiveMovementDateSql()`
  para los filtros y `effectiveMovementDate()` para las reconstrucciones FIFO en TS—
  precisamente para que las dos no vuelvan a divergir. Úsalo siempre; no compares
  `supplier_invoice_date` directamente.
- **Costeo FIFO** — motor único en **`server/utils/fifoEngine.ts`**. Reconstruye capas de
  costo desde el histórico completo (entradas, transferencias, ajustes, anulaciones y
  ventas emitidas, ordenadas por fecha efectiva —`supplier_invoice_date` cuando existe—).
  Lo consumen `monthlyInventory.ts` (valuación), `topProducts.ts` (costo de lo vendido),
  `inventoryFifo.ts` (transferencias, vía `getFifoUnitCost`) y **los dos endpoints
  `inventory-value`** (`api/reports/inventory-value.get.ts` y
  `api/products/:id/inventory-value.get.ts`, que alimentan el catálogo: su exportación de
  valor de inventario, el desglose por sucursal al expandir un producto y el filtro
  "existencia a una fecha"). **Estaba triplicado y las
  tres copias divergían**, y de ahí salía el descuadre entre el inventario final y
  "inicial + compras − costo". ⚠️ Los dos `inventory-value` fueron la **cuarta y quinta
  copias**, unificadas después: valuaban las ventas sin existencia restando unidades pero
  **no valor**, así que la compra que cubría el faltante entraba entera al inventario y el
  catálogo valuaba 5 piezas al importe de 6. Contra la base real el catálogo salía
  **$440.81 por encima** del dashboard (3 productos con faltante). **Ninguna pantalla debe
  volver a costear a mano: si necesitas valor de inventario, llama al motor.**
  Dos reglas no obvias:
  - **Vender sin existencia deja una deuda explícita** (capa negativa), costeada con la
    compra que termina cubriéndola. Antes el faltante se cobraba a *precio de venta* en el
    costo y el inventario lo borraba de golpe cuando el saldo volvía a cero, sin dejar
    rastro. El valor al corte **puede ser negativo**: significa que se vendió lo que no
    había.
  - **Anular una entrada revierte su propia capa**, no la más antigua (por
    `reverses_movement_id`). Si no, anular una entrada capturada con costo $0 sacaba del
    almacén una pieza que valía miles.
  - `computeMonthlyInventory` devuelve `inflowsValue`, `soldCost`, `otherOutflowsCost` y
    `uncoveredSale*`: con ellos **cuadra exacto** `inicial + entradas − costo de lo vendido
    − otras salidas = final` (verificado a $0.00 en ene–ago 2026, global y por sucursal).
  **No hay costeo por lote en la captura**: la entrada toma `products.cost` salvo que se
  mande `unitValue` explícito. ⚠️ `products.cost` está en **NULL en 254 de 264 productos**,
  así que hoy ese respaldo no existe y hay 23 entradas capturadas con costo $0.
- **Valuación de inventario a un corte arbitrario** (`server/utils/monthlyInventory.ts`):
  pese al nombre, ya no es solo "por mes cerrado". Acepta `from`/`to` (`to` **exclusivo**) y
  valúa el inventario **al instante `to`**; sin ellos cae al mes completo de `month`. El
  dashboard le pasa el rango del filtro de periodo, así que con "Semana" (o "Día") el
  inventario queda cortado al último día del rango, no al fin de mes. Ojo: los flujos que
  devuelve (`entriesValue`, `exitsValue`, transferencias, anulaciones, ajustes) también se
  miden sobre esa ventana, no sobre el mes. `month` se sigue mandando y sirve de etiqueta y
  de default; el dashboard lo deriva del **último día** del rango (`derivedMonth`).
- **Folios.** Ventas: `<CODE_TIENDA>-0001`, correlativo por tienda (`count(*)+1` bajo
  `SELECT … FOR UPDATE` de la tienda). Entradas: `<CODE_TIENDA>-E-0001`, con contador
  dedicado `entry_folio_counters` (upsert atómico).
- **Ventas.** Método de pago (efectivo/débito/crédito/transferencia), canal (mostrador/en línea),
  cliente opcional, **descuento en % a nivel factura** (`discount_pct`/`discount_amount`).
  Admiten **fecha retroactiva**: si la fecha es pasada, además del stock actual se valida
  que **a esa fecha** el kardex ya tuviera existencia suficiente. La anulación revierte
  kardex e inventario y marca la factura `anulada`.
- **Cobro de la venta en parcialidades** (`sale_payments`), mismo patrón que las entradas
  (`entry_payments`) y los gastos (`expense_payments`): cada abono lleva monto, método,
  fecha y nota. **El estado no se guarda**: `GET /api/sales` deriva
  `totalToPay`/`totalPaid`/`balance`/`paymentStatus` por factura. Tres reglas no obvias:
  - ⚠️ **El cobrable es `invoices.total_to_pay`** = `total_amount` (subtotal, ya con el
    descuento) **+ IVA**, columna GENERADA por Postgres igual que en gastos. El 16% de
    las ventas **dejó de ser informativo**: se cobra. Nadie lo recalcula —ni el endpoint
    de abonos, ni el dashboard, ni el ticket—; multiplicar por 1.16 en la app sería la
    segunda definición del importe que en gastos dejó entrar pagos inflados. El servidor
    topa cada abono al saldo, no solo la UI.
  - ⚠️ **El INGRESO del negocio sigue siendo `total_amount`, sin IVA**, igual que el
    gasto es el subtotal en `expenses`: el IVA se entera al SAT, no es venta. Por eso
    utilidad, márgenes, costo de lo vendido y los reportes (`topProducts`,
    `topCustomers`, `monthlyInventory`) NO lo llevan, y `salesValue` del dashboard
    tampoco — pero `salesPaid`/`salesBalance` sí, porque se miden contra lo facturado.
  - ⚠️ **El corte de caja va SIN IVA** (`total_amount`), aunque al cliente se le cobre
    con él. Es decisión del negocio: el corte se usa como reporte de **venta neta**, no
    como arqueo del cajón. Consecuencia a conocer antes de "corregirlo": el corte reporta
    ~16% menos que el efectivo y las terminales que hay físicamente. `POST /api/cortes` y
    el detalle (`GET /api/cortes/:id`) tienen que leer **la misma** columna, o la lista de
    ventas no cuadra contra los totales del corte.
  - ⚠️ **Una venta de $0 sale como `pagado`, no como `pendiente`.** Es el caso de las
    entregas de **muestras** (su precio es 0 por constraint) y el del 100% de descuento:
    no hay nada que cobrar, y sin esa rama se quedarían pendientes para siempre. El
    `POST /api/sales/:id/payments` las rechaza por lo mismo.
  - **Anular la venta borra sus abonos** (`voidInvoiceTx`, igual que `voidMovementTx` con
    las entradas): la mercancía volvió al inventario, así que ese dinero deja de
    corresponder a esa factura. El endpoint devuelve `deletedPayments` para avisarlo.
  - **El ticket/PDF de la venta no muestra nada de esto**: los abonos son cobranza
    interna, no parte del comprobante.
- ⚠️ **El corte encadena su periodo solo, y el ADMIN elige la fecha de cierre.**
  `period_from` no se captura nunca: es el `period_to` del corte anterior de esa tienda
  (el máximo), y `null` la primera vez. Del corte solo se elige **hasta cuándo**
  (`periodTo` en el body de `POST /api/cortes`, opcional, por omisión ahora). Ese reparto
  es lo que hace imposible por construcción el hueco y el traslape: con los dos extremos
  libres, dos cortes solapados cuentan las mismas ventas dos veces y dos cortes separados
  dejan un periodo que ningún corte cubre — y nadie se entera, porque cada corte por
  separado cuadra. Reglas:
  - **El reparto de permisos del corte no cambia:** la fecha la pone cualquiera que ya
    podía cortar (`admin`, `empleado`, `admin_tienda`), y el aislamiento por sucursal lo
    sigue poniendo `storeId` (el rol acotado corta su tienda y nada más).
  - **Ni futura ni anterior al cierre previo** (400). Un cierre futuro deja "cortado" un
    periodo que aún no ocurre: lo que se venda ahí no entra en este corte ni en ninguno
    posterior. Uno anterior al último haría *retroceder* el inicio del siguiente,
    recontando ventas ya cortadas. La comparación contra el corte previo va **dentro de la
    transacción**, con la tienda ya bloqueada, porque es ahí donde se lee.
  - **Lo que quede después del cierre no se pierde:** entra en el siguiente corte.
  - En la UI la columna «Cierre» de `/cortes` muestra `period_to`, **no** `created_at`, y
    el listado ordena y filtra por él (`?from`/`?to`): desde que se puede elegir la fecha,
    los dos pueden ser días distintos y el que importa es el del periodo cortado. El
    detalle avisa "capturado el …" cuando difieren.
- ⚠️ **Borrar un corte: solo `admin` y solo el ÚLTIMO de esa sucursal**
  (`DELETE /api/cortes/:id`). Es el único borrado **duro** fuera del catálogo: el corte es
  un snapshot recalculable de las ventas del periodo —no mueve dinero ni stock y ninguna
  tabla lo referencia—, así que una baja suave solo dejaría cortes muertos en el listado
  y obligaría a excluirlos al calcular el `period_from` del siguiente. Cuatro cosas:
  - **En orden, del más reciente hacia atrás.** Borrar el último devuelve su periodo a
    "sin cortar" y el siguiente corte lo recoge íntegro, porque `period_from` se lee del
    corte que EXISTE. Borrar uno de en medio no: el que le sigue ya congeló su
    `period_from`, así que ese periodo queda huérfano —ningún corte lo cubre— y nadie se
    entera, porque cada corte por separado cuadra. Un corte con otro posterior devuelve
    **409** nombrando el que hay que borrar primero.
  - **Mismo candado que el POST** (`stores … FOR UPDATE`) y el corte se **relee dentro**:
    es el patrón "leer estado → actuar" de §10.2. Sin él, un corte nuevo que entre entre
    la lectura y el borrado deja de ser el último sin que el endpoint se entere, y el
    borrado abre justo el hueco que la regla evita.
  - **"El último corte" se decide en un solo sitio**: `latestCloseoutOrder` y
    `newerCloseoutThan` de **`server/utils/cortes.ts`**, que usan el POST (para el
    `period_from`), el DELETE (para el 409) y el `isLatest` del listado. El desempate por
    `id` importa desde que la fecha de cierre se escribe a mano: con dos cortes al mismo
    `period_to` y solo esa columna en el ORDER BY, cada consulta podía quedarse con uno
    distinto y se borraría un corte que no es el que la pantalla marcó.
  - **`isLatest` lo calcula el SERVIDOR** (`GET /api/cortes`), sobre todo el historial y
    no sobre la página: el listado viene paginado y filtrado, así que el primer corte de
    una tienda en la página 2 no es su último, y el botón saldría donde el servidor
    responde 409. En la UI el botón va con `isAdmin && c.isLatest`, pero eso **solo
    esconde**: la autorización es la del servidor.
- ⚠️ **Corregir una entrada: el kardex ya NO es 100% inmutable.** El trigger de la
  migración `0001` prohibía todo UPDATE, así que ajustar el costo real (la factura del
  proveedor llega DESPUÉS de la mercancía, y el flete o los cargos de envío la suben)
  obligaba a anular y recapturar: dos filas más por corrección y un historial ilegible.
  Desde la migración `0039` el trigger es una **lista blanca**: sigue prohibiendo DELETE
  y cualquier UPDATE sobre un movimiento que no sea `entrada`, y de la entrada solo deja
  tocar `unit_value`, `total_value`, `supplier_invoice_number` y `supplier_invoice_date`
  (además exige que `total_value = unit_value * quantity`). Producto, sucursal,
  cantidad, folio, ligas y `created_at`/`created_by` siguen congelados: **la cantidad no
  se corrige, se anula**. Cuatro cosas que hay que saber:
  - **Son DOS candados y hay que pasar los dos: el rol y el FIFO.**
    ⚠️ Corregir una entrada es **exclusivo del `admin` de la empresa**. Antes lo podía
    hacer cualquier rol con permiso de escritura y el único freno era el FIFO, pero
    corregir el costo **revalúa el inventario y la utilidad hacia atrás** —lo mismo que
    anular—, así que va del lado de las anulaciones: el `empleado` y el `admin_tienda`
    abren un **ticket de corrección** (`target = 'movimiento'`) y el admin lo resuelve.
    Además, `PATCH /api/movements/:id` solo acepta la
    corrección si la **capa de esa entrada sigue íntegra** (`isEntryLayerIntact` de
    `server/utils/inventoryFifo.ts`): ninguna de sus unidades salió por venta,
    transferencia, ajuste ni pagó una venta descubierta anterior. Da igual que haya
    existencia suficiente del producto —eso es lo que mira la anulación—: si el FIFO ya
    consumió esa capa, su costo ya valuó una salida. `GET /api/movements` devuelve el
    veredicto como `editable` para que la pantalla sepa si mostrar el botón, y lo
    calcula el motor, no una heurística. Medido contra la base real: de las 100 entradas
    más recientes, **30 editables y 70 bloqueadas** (capturas retroactivas cuyo material
    ya se vendió). En la UI el botón va con `isAdmin && m.editable`, pero eso **solo
    esconde**: la autorización es la del servidor. El chequeo de sucursal que hay dentro
    del endpoint queda hoy inalcanzable (solo entra `admin`, que es global) y se conserva
    a propósito, para que el aislamiento siga puesto si algún día se le devuelve la
    corrección a un rol acotado.
  - **⚠️ El caso "consumida por VENTAS" se bloquea por decisión del negocio, no porque
    rompa nada**: el costo de lo vendido se reconstruye del histórico en cada lectura, así
    que corregir la entrada también recostearía esas ventas. El único consumo que sí sería
    irreversible es la **transferencia**, porque el costo viaja materializado en el
    `unit_value` de la pata de destino y ese no se recalcula. Si algún día se quiere
    aflojar la regla, el corte correcto es "bloquear solo si hubo transferencia".
  - **Corregir cambia el pasado**, como anular: el costo nuevo revalúa el inventario y la
    utilidad desde la fecha efectiva de la entrada, así que un mes ya reportado puede
    moverse. Es la misma tensión de `voidEffectiveDate`, resuelta igual: gana la veracidad
    del costeo.
  - **Queda rastro**: cada corrección inserta una fila en **`stock_movement_edits`**
    (valor anterior y nuevo, motivo, quién y cuándo), que la pantalla muestra en el
    historial del folio. Sin eso se repetía el agujero del `PATCH` de gastos: un
    documento editado indistinguible de uno capturado así. El pagable de la entrada es
    `total_to_pay` (costo + IVA), de modo que el endpoint rechaza (409) dejar el costo
    por debajo de lo ya abonado, y **la tienda se bloquea (`FOR UPDATE`) antes de leer el FIFO**, para
    serializar contra las ventas de esa sucursal.
- ⚠️ **Muestras: producto propio, inventario del base.** Una muestra es una fila de
  `products` con `sample_of_product_id` → producto base: tiene SKU y nombre propios y
  se elige al vender como cualquier otro producto, pero **no tiene inventario ni
  kardex propios**. `POST /api/sales` la **resuelve al producto base antes de validar
  existencias** (`stockProductId()` de `server/utils/samples.ts`), y a partir de ahí
  todo —`inventory`, `stock_movements` e `invoice_items.product_id`— habla del base:
  es el mismo truco con el que un kit se "explota" en sus productos. De la muestra
  solo queda el marcador `invoice_items.sample_product_id` (+ snapshot sku/name) y el
  precio, que **siempre es 0** (constraint `products_sample_price_zero`; el servidor
  ignora el `unitPrice` que mande el cliente). Consecuencias no obvias:
  - **Resolver ANTES de validar el stock no es cosmético:** es lo que hace que
    `requiredByProduct` sume en el mismo cubo el producto vendido normal y el
    entregado como muestra en la misma venta. Al revés, cada uno validaría contra el
    saldo completo por separado y en conjunto podrían pasar de las existencias.
  - **Si la muestra moviera stock con su propio id**, tendría capas FIFO propias sin
    una sola entrada que las cubriera: cada muestra nacería como venta descubierta
    (deuda negativa) y el inventario del producto real nunca bajaría.
  - **No se compra, no se transfiere y no entra en kits** — `assertNotSample()` lo
    rechaza en entradas, transferencias y kits; eso va contra el producto base.
  - **`GET /api/products` NO devuelve muestras por omisión** (`?samples=exclude`). Es
    el fail-safe: ese endpoint alimenta el catálogo, el dashboard, las exportaciones
    de valor de inventario y los pickers de entradas/kits/transferencias, y una
    pantalla nueva no debe heredar muestras sin pedirlas. Las piden `?samples=include`
    (venta, vía `useSellableProducts()`) y `?samples=only`. En una muestra,
    `totalStock`/`byStore` vienen ya resueltos con los del producto base.
  - **Una muestra sale como venta de $0 con folio** y entra al corte de caja; su costo
    cae en *costo de lo vendido* con ingreso 0. Separarlo en un reporte propio no
    requiere migración: la marca ya está en la línea.
- ⚠️ **El SALDO CORRIDO del libro de dinero lo calcula el servidor, no la
  pantalla.** Cada fila de `GET /api/banks-movements` trae su `balance`: el saldo
  de la bolsa DESPUÉS de ese movimiento, acumulado sobre TODO el libro en orden
  `(occurred_at, id)` —una función de ventana recortada a los ids de la página—.
  Respeta el filtro de **bolsa** (`?account`) y ningún otro, por lo mismo que
  `balances`: un saldo es la historia completa, y uno recalculado sobre "agosto"
  sería `filteredNet` con otro nombre. **Consecuencia que hay que conocer antes de
  "corregirla":** con un filtro puesto, dos filas consecutivas NO se diferencian
  por su importe —entre ellas hay movimientos que el filtro escondió y el saldo sí
  los cuenta—, igual que en un estado de cuenta bancario filtrado. Por eso la
  pantalla y el PDF lo dicen por escrito. **No lo reconstruyas sumando los
  importes visibles**: eso da otro número en cuanto haya cualquier filtro, y sobre
  una lista paginada da el neto de la página.
- ⚠️ **El descuento es de la FACTURA, no de la línea.** `invoice_items.line_total` es
  **bruto**: no lleva descuento aplicado. Todo reporte que sume ingresos por línea tiene
  que prorratearlo (`line_total * (1 - discount_pct/100)`) o dará una cifra de ventas
  distinta a `sum(invoices.total_amount)`. Ya lo hacen `topProducts` (ingreso y
  `soldTotals`) y `monthlyInventory` (`exitsValue`). Si algún día hay descuento por
  línea, lo correcto será guardar el neto en la BD (`line_total_net`) en vez de seguir
  reconstruyéndolo.
- **IVA (16%): dinero real en los TRES documentos, y lo calcula POSTGRES** en columnas
  generadas — `expenses.iva`/`total_to_pay`, `invoices.iva`/`total_to_pay` y
  `stock_movements.iva`/`total_to_pay` (las entradas). La tasa está escrita en el DDL:
  **cambiarla es una migración, no un deploy**. Las ventas se siguen registrando sin
  desglose fiscal (no hay CFDI/SAT): el IVA se cobra, pero no se emite comprobante fiscal.
- ⚠️ **La ENTRADA se le paga al proveedor CON IVA, pero la COMPRA no lo lleva.** El
  pagable es `stock_movements.total_to_pay` = `round(total_value,2) + round(total_value*0.16,2)`,
  columna GENERADA sólo para `type='entrada'` (en el resto del kardex vale 0: ahí
  `total_value` es negativo y un IVA negativo sumado por error sería dinero inventado).
  Contra ella se topan `entry_payments`, el saldo, el estado de pago y las tarjetas de
  compras de **`/dashboardbanco`**. Es la misma asimetría de gastos y de ventas, por el
  lado del proveedor, y lo importante es el otro lado de la regla:
  - **El IVA no toca NADA del costeo.** `total_value` y `unit_value` siguen siendo el
    costo limpio, y son los únicos que ven el motor FIFO (`fifoEngine.ts`), la valuación
    de inventario (`monthlyInventory.ts`), el costo de lo vendido (`topProducts.ts`), los
    dos `inventory-value` y la tarjeta "Compras" de `/dashboard` y `/dashboardresultados`.
    El IVA acreditable se entera al SAT: no es compra, no es costo y no valúa inventario.
    **Si un cálculo de costo empieza a leer `total_to_pay`, está mal.**
  - **`entriesValue` (sin IVA) y `entriesTotalToPay` (con IVA) conviven a propósito** en
    `GET /api/dashboard/summary`; lo mismo `activeAmount`/`activeTotalToPay` en los
    `totals` de `GET /api/movements`. Ninguna se obtiene multiplicando la otra por 1.16 en
    la pantalla: las dos las manda la base, porque una segunda definición del importe es
    justo lo que en gastos dejó entrar abonos inflados.
  - ⚠️ **Consecuencia sobre el histórico:** al aplicar la migración, toda entrada ya
    liquidada contra su costo pelón pasa de `pagado` a `parcial` con un saldo del 16%.
    No es un error del cálculo: es que ese IVA nunca se registró como abonado.
  - El `PATCH /api/movements/:id` compara los abonos contra el pagable **con IVA**
    (helper `payableOf`, única copia en el servidor, con la tasa de `IVA_RATE`): contra el
    costo pelón un costo nuevo perfectamente válido rebotaba con 409.
- ⚠️ **`stock_movements.unit_value` lleva SEIS decimales (`numeric(18,6)`), no dos.**
  No es un precio: es un costo **calculado**, casi siempre un promedio ponderado de
  varias capas FIFO (`getFifoUnitCost` = costo total / unidades). Con dos decimales ese
  promedio se redondeaba al guardarlo y, como el motor valúa cada capa haciendo
  `quantity * unit_value`, la capa que nacía en la sucursal destino no valía lo mismo
  que el costo que salió del origen: la transferencia **creaba o destruía centavos de
  inventario** que no venían de ninguna compra. `total_value` sube con él para que
  `unit_value * quantity = total_value` siga siendo exacto — si no, la suma nominal de
  los reportes se vuelve a separar de la valuación FIFO por el otro lado.
- **Transferencias en dos fases.** Al crearlas descuentan el origen y quedan
  `en_transito`; el destino (o un admin) confirma la recepción y ahí se suma el inventario
  destino; cancelar repone el origen. Un empleado solo despacha desde su tienda y solo
  recibe en la suya.
  ⚠️ **La reversa de una cancelación es `anulacion`, no `ajuste`** (ligada por
  `reverses_movement_id` a la `transferencia_salida`). Con `ajuste` los reportes la leían
  como una **entrada nueva**: creaba una capa FIFO fechada el día de la cancelación en
  vez de restaurar la original, y contaminaba `adjustmentsValue` del dashboard.
  Y en todas las reconstrucciones FIFO (`inventoryFifo`, `monthlyInventory`,
  `topProducts`, ambos `inventory-value`) los movimientos de una transferencia
  `cancelada` **se ignoran por completo** —la salida *y* su reversa— con un
  `if (transfer.status === 'cancelada') continue`. Así el FIFO queda como si nunca
  hubiera salido, y una transferencia cancelada deja de inflar `transfersOut*`.
- **Gastos.** Cabecera + `expense_items` (conceptos) + `expense_payments` (parcialidades,
  con `paid_by` y método). Tipo `Fijo|Operativo`, retenciones IVA/ISR opcionales; el
  endpoint deriva `subtotal`, `iva`, `totalToPay`, `totalPaid`, `balance` y
  `paymentStatus` (pendiente/parcial/pagado/**anulada**).
- ⚠️ **Un gasto con abonos solo admite editar `note` y `type`.** Conceptos,
  retenciones, `paid_at`, sucursal, proveedor y número de factura se **congelan** en cuanto
  entra el primer pago (`PATCH /api/expenses/:id` → 409); para lo demás hay que ir por una
  corrección. El motivo no es solo que existan las correcciones: **este PATCH no deja
  rastro** —`expenses` no tiene `updated_at` ni bitácora y las líneas se borran y
  reinsertan enteras—, así que un gasto editado es indistinguible de uno capturado así.
  Una vez pagado eso sí hace daño: `banks_movements.note` guarda el snapshot
  `Pago gasto <proveedor> <factura>` (editar la cabecera lo deja nombrando otro
  documento), `paid_at` decide el periodo mientras el `occurred_at` de los pagos no se
  mueve, y `store_id` cambia de sucursal sin que sus movimientos de banco lo hagan.
  Cerraba mal, además, el hueco de siempre: la guarda del `totalPaid > totalToPay` solo
  impedía **bajar** el pagable, así que subirlo pasaba libre.
  **No se congela todo a propósito:** anular borra los abonos, así que forzar
  "anular y recapturar" por una errata cuesta fechas, métodos, cuentas y pagadores, y cada
  retecleo mete otra fila en `banks_movements` — el rastro queda peor, no mejor.
  ⚠️ El congelado compara **contra lo guardado**, no contra "el campo vino en el body":
  la pantalla manda el cuerpo completo aunque solo se toque la nota.
- ⚠️ **Anular un gasto BORRA sus pagos** (`voidExpenseTx`, mismo patrón que
  `voidInvoiceTx` con las ventas y `voidMovementTx` con las entradas): revierte primero el
  flujo de dinero (`banks_movements`, append-only) y luego borra `expense_payments`. El
  orden importa: la liga es `ON DELETE SET NULL`, así que borrando primero el abono el
  movimiento de banco queda huérfano y ese dinero se quedaría restado de la cuenta para
  siempre. El gasto **no se borra**: pasa a `status = 'anulado'` con `voided_at/by/reason`
  —un `DELETE` se llevaría por cascada sus líneas y sus pagos, y con ellos la explicación
  del movimiento bancario—. Un gasto anulado deja de contar en el dashboard
  (`eq(expenses.status,'emitido')`), no admite abonos y no se puede editar. Las dos vías
  son `POST /api/expenses/:id/void` (admin directo) y el ticket `target = 'gasto'` que
  levanta el empleado y resuelve el admin en `/tickets/gastos`.
- **Bajas suaves en todo:** productos, sucursales, clientes y empleados se **desactivan**
  (`is_active`), no se borran. El único `DELETE` duro es de productos sin historial y de
  categorías sin hijos ni productos (si no, 409). Desactivar una sucursal **propaga** el
  estado a sus empleados (y reactivarla los reactiva).

### 10.3 Pendiente / deuda técnica

- ⚠️ **Ventas retroactivas vs. cortes de caja — abierto, decisión del cliente.** El corte
  toma la ventana `[último periodTo, ahora)` sobre `invoices.issued_at`, pero una venta se
  puede capturar con fecha pasada: si esa fecha es anterior al último corte, la venta **no
  cae en ningún corte, nunca**. El doble conteo por cortes simultáneos ya está resuelto
  (el corte es transaccional, con la tienda bloqueada); esto no. Las dos salidas —cortar
  por `created_at`, o prohibir capturar ventas anteriores al último corte— están en
  [`docs/CONTEXTO.md`](docs/CONTEXTO.md) → "Preguntas abiertas".
- **Movimientos de `ajuste`:** el enum y el soporte en los cálculos FIFO existen, pero
  **no hay endpoint ni pantalla** para capturarlos. Ojo: hoy **ninguna** fila de la BD es
  un `ajuste` real, así que el tipo está libre para cuando se implemente.
- **Vista de kardex unificado:** `/movimientos` solo lista `type='entrada'`. Faltan
  ventas/anulaciones/transferencias/ajustes en una sola vista.
- **`GET /api/reports/unsold-products` es un stub** (devuelve `'Hello Nitro'`); la UI cubre
  el caso vía `?includeUnsold` de `top-products`.
- **Limpieza:** `@canvasjs/charts` instalado sin uso; `MODELO-DATOS.md` se
  mantiene como resumen del esquema real.
- **Caché de reportes:** `top-products` cachea 60 s **en memoria del proceso** (ahora en
  `server/utils/topProducts.ts`); con varias instancias en Vercel cada una tendrá la suya
  (mover a Redis si hace falta coherencia). Lo mismo aplica al caché de perfiles de §7.
- **Composables muertos:** tras mover el dashboard a `/api/dashboard/summary`, quedaron sin
  usar `useSales`, `useMovements` (ambos en `useInventoryApi.ts`) y `useAllExpenses` (en
  `useExpenses.ts`). Las páginas usan las variantes paginadas de `usePages.ts`
  (`useSalesHistory`, `useMovementsHistory`) y `useExpenses`. `useSales` además registra su
  `watch` y su listener de `visibilitychange` **sin guard** (cada montaje acumulaba otro);
  está inerte mientras nadie lo llame, pero conviene borrarlo antes de que alguien lo use.
- **Tickets:** cubren los tres `target`, con **una pantalla por tipo** —
  `/tickets/ventas`, `/tickets/entradas` y `/tickets/gastos`, las tres montando el mismo
  `components/TicketsPanel.vue` parametrizado por `target`. `factura` → aprobar anula la
  venta; `movimiento` → aprobar anula la entrada de stock; `gasto` → aprobar anula el
  gasto. Los tres comparten `voidInvoiceTx`/`voidMovementTx`/`voidExpenseTx` de
  `server/utils/corrections.ts` con los endpoints de anulación directa del admin.
  ⚠️ `useTicketsHistory(target)` **namespacea su `useState` por target**: con claves
  compartidas, una pantalla pisaba el listado y el filtro de la otra.
- **Hardening:** policies de RLS (hoy innecesarias: todo el acceso es server-side),
  migrar `SUPABASE_SERVICE_KEY` → `NUXT_SUPABASE_SECRET_KEY`, confirmar planes/regiones de
  Vercel y Supabase, backups.
- **Conocido:** en cargas SSR de una ruta protegida sin sesión hay *hydration mismatch* +
  flash breve (el guard es solo-cliente). Se elimina pasando la app a SPA (`ssr: false`).

- Ver el plan por fases en [`docs/ROADMAP.md`](docs/ROADMAP.md) y el modelo de datos en
  [`docs/MODELO-DATOS.md`](docs/MODELO-DATOS.md).
