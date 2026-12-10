# CLAUDE.md

Guía para Claude Code (claude.ai/code) al trabajar en este repositorio.

## Qué es

**SIGEPAT 2.0** — Sistema de Gestión Patrimonial de la SEGEY (Secretaría de Educación de Yucatán). Reingeniería en pre-producción de un prototipo CodeIgniter 4 + jQuery hacia **Laravel 12 + Inertia v2 + React 19 + TypeScript + Tailwind v4**. El prototipo CI4 (en `/Users/mac/proy/php8/app/sigepat`, con los planes por fase en su carpeta `Prompt/`: `FASE_01…FASE_04_*.md`) es el *blueprint* de reglas de negocio; al migrar un módulo, la lógica de referencia está ahí.

Todo el dominio, la UI, los comentarios y los mensajes están en **español**. Mantener ese idioma y la nomenclatura existente (tablas `bd_*`, `cp_*`, `a_ctba`; términos CCT, folio, NoInventario, kardex, desglose).

## Estructura de repositorios

- La raíz (`sigepat-v02/`) es el **entorno Docker**: `Dockerfile`, `docker-compose.yml`, `.env` (puertos y credenciales de contenedores), `.devcontainer/`, y documentos de análisis (`README.md` = informe de reingeniería, `ANALISIS_*.md`).
- `app/` es la **aplicación Laravel** y es un **repositorio git independiente** (la raíz lo registra como gitlink sin `.gitmodules`). Los commits de código se hacen dentro de `app/`; un commit en la raíz solo mueve el puntero.
- `mysql-data/` y `redis-data/` son volúmenes persistentes: no tocarlos.

## Entorno y comandos

Todo corre en contenedores; `./app` se monta en `/var/www/html` del contenedor `laravel-web` (Apache + PHP 8.4 + Node 22). La red `mi_red_desarrollo` es **externa** (debe existir: `docker network create mi_red_desarrollo`) y la comparte el contenedor `ci2-db` de la BD patrimonial heredada.

```bash
docker compose up -d --build                 # web, queue, db, redis, phpmyadmin, mailpit
docker exec -it laravel-web bash             # shell en el contenedor
docker exec laravel-web php artisan migrate --seed
docker exec laravel-web npm run dev          # Vite HMR (escucha 5174 dentro, publicado en VITE_PORT)
docker exec laravel-web npm run build        # tsc (type-check) + vite build
docker exec laravel-web php artisan test     # Pest
docker exec laravel-web php artisan test tests/Feature/Bodegas/EntradasAlmacenTest.php
docker exec laravel-web php artisan test --filter=nombreDelTest
docker exec laravel-web ./vendor/bin/pint    # formato PHP
docker restart laravel-queue                 # tras cambiar Jobs/Services usados por la cola
```

Puertos (raíz `.env`): app `8097`, Vite `5177`, MySQL `33087`, phpMyAdmin `8098`, Redis `63797`, Mailpit `8027`. El `clientPort` de HMR (`5177`) está fijo en `app/vite.config.js`; si cambia `VITE_PORT`, actualizarlo también.

El contenedor `laravel-queue` ejecuta `queue:work redis` con el mismo código montado; no recarga cambios por sí solo.

## Arquitectura

### Dos bases de datos (lo más importante)
- `mysql` (por defecto, BD `sigepat` en `laravel-db`): tablas operativas nuevas — usuarios, RBAC (Spatie), `modulos`, bodegas (`bd_*`), staging de cargas masivas (`cp_cargas_masivas*`), `evidencias`, `auditoria_logs`.
- `mysql_patrimonial` (BD heredada `cpatrimonial2014` en `ci2-db`): inventario oficial (`cp_bienes`, `cp_rel_bienes_*`), `cp_proveedores`, `a_ctba` (centros de trabajo). Modelos con `$connection = 'mysql_patrimonial'`: `CpBien`, `Proveedor`. Sus columnas son PascalCase (`IdBien`, `NoInventario`, `RfcProveedor`).
- Las escrituras que cruzan ambas usan **transacción dual manual** (`beginTransaction` en las dos conexiones, commit/rollback coordinado) — ver `CargaMasivaTraspasoService::traspasarFolio`. Respetar ese patrón; `DB::transaction()` solo cubre la conexión por defecto.
- Varias búsquedas consultan primero `mysql_patrimonial` y caen a tablas espejo locales en `mysql` si falla (CCTs, proveedores, tipos de bien). Mantener el *fallback* al modificar validadores o buscadores.
- Validaciones `unique` sobre la BD heredada usan el prefijo de conexión: `unique:mysql_patrimonial.cp_proveedores,RfcProveedor`.

### Backend
- Controladores delgados agrupados por módulo (`Http/Controllers/{Admin,Bodegas,Catalogos,Auth}`); la lógica de negocio va en `app/Services` (`Bodegas/EntradaService`, `SalidaService`, `KardexService`, `CargaMasivaValidatorService`, `CargaMasivaTraspasoService`, servicios PDF). Validación en `Http/Requests`.
- **Cargas masivas** (Fase 2): Excel (`maatwebsite/excel`, `Imports/CargaMasivaImport`) → `Jobs/ProcesarCargaMasivaJob` en Redis → staging → validación/corrección por fila → traspaso a `cp_bienes` con consecutivo de `NoInventario` por CCT. Estados en `Enums/CargaMasivaEstatus` (0 procesando, 1 en staging, 2 con observaciones, 3 consolidado).
- **Almacenes** (Fase 3): bodegas/áreas, entradas, salidas (acta de entrega-recepción PDF), inventario por desglose, kardex 360°. La bodega activa se guarda en sesión (`bodega_activa_id`).
- **Evidencias**: modelo polimórfico `Evidencia` (`morphTo`) compartido por folios, entradas y salidas.
- PDFs con `barryvdh/laravel-dompdf` y vistas Blade en `resources/views/pdf/`.
- **Auditoría**: `AuditoriaService::registrar(...)` para acciones relevantes; las denegaciones RBAC se registran automáticamente en el handler de excepciones de `bootstrap/app.php`.

### Autorización (Spatie Permission)
- Permisos con notación de puntos (`bodegas.entradas.crear`, `cargas.autorizar`, `catalogos.gestionar`…) definidos en `database/seeders/RolesAndPermissionsSeeder.php`; roles `SuperAdmin`, `Administrador`, `Capturista_Almacen`, `Auditor`.
- Las rutas se protegen con middleware `permission:a|b` en `routes/web.php` (no con policies).
- Al añadir un módulo de menú: registrar el permiso en el seeder, protegerlo en la ruta, **y** asignar sus permisos de visibilidad al elemento del menú. El menú y sus permisos viven en la tabla `modulos` (columna JSON `permisos`), administrada desde `/admin/menu` (`MenuController`, `MenuService`); `HandleInertiaRequests` filtra el Sidebar con ella (sin permisos = visible para todos). Para elementos nuevos del sistema, añadirlos en `RolesAndPermissionsSeeder`, que solo crea los faltantes.
- En React, usar el hook `usePermissions()` (`can`, `canAll`; `SuperAdmin` siempre pasa).

### Frontend
- Páginas Inertia en `resources/js/Pages/<Modulo>/...tsx`, layout principal `Layouts/AppLayout.tsx`, componentes en `Components/`. Alias `@/` → `resources/js/`. Rutas con Ziggy (`route('bodegas.entradas.index')`).
- Props compartidas (`auth.user` con roles/permisos, `bodegas`, `bodega_activa_id`, `menu`, `flash`, `institucion`) definidas en `HandleInertiaRequests::share`; tipos en `resources/js/types/index.d.ts`.
- Notificaciones vía mensajes flash `success|error|warning|info` → `ToastNotification`.
- TypeScript `strict`; `npm run build` falla si `tsc` falla.

### Autenticación
- SSO institucional SIGE: `SigeAuthService` + ruta `sige/callback`.
- Desarrollo: `/dev-login/{perfil}` (`superadmin`, `almacen`, `auditor`, `director`) vía `AuthDevService`, bloqueado en producción.

## Pruebas

- Pest 4 (también hay clases estilo PHPUnit en `tests/Feature/<Modulo>/`). `phpunit.xml` usa MySQL real: host `laravel-db`, BD **`sigepat_test`** (debe existir), por lo que las pruebas se ejecutan dentro del contenedor.
- `RefreshDatabase` solo reinicia la conexión `mysql`. Las pruebas que escriben en la BD patrimonial (`ci2-db`: traspaso, end-to-end, proveedores) usan además el trait `Tests\Concerns\AislaBasePatrimonial`, que envuelve `mysql_patrimonial` en la transacción de prueba y la revierte siempre (los AUTO_INCREMENT consumidos no se recuperan). Toda prueba nueva que escriba ahí debe usar `RefreshDatabase` + `AislaBasePatrimonial`; no limpiar a mano en `tearDown`.
- La mayoría de pruebas hacen `$this->seed()` y usan el usuario `admin@segey.gob.mx`.

## Estado

Fases 1–3 (base, cargas masivas, almacenes) implementadas; Fase 4 (RBAC, usuarios, roles, auditoría, proveedores) en curso y pendiente de validación.
