# INFORME TÉCNICO INTEGRAL DE REINGENIERÍA ARQUITECTÓNICA Y ESPECIFICACIÓN DEL STACK TECNOLÓGICO: SIGEPAT 2.0
**Modernización Pre-Producción: De Monolito PHP/jQuery (CodeIgniter 4) a Arquitectura Basada en Estados (Laravel 11 + Inertia.js v2 + React 19 + Tailwind CSS v4)**

---

## 1. Resumen Ejecutivo y Contexto Pre-Producción

El sistema **SIGEPAT** (*Sistema de Gestión Patrimonial* de la Secretaría de Educación del Gobierno del Estado de Yucatán - SEGEY) tiene como objetivo administrar el ciclo de vida integral de los bienes patrimoniales, el control de almacenes y bodegas (entradas por recolecta/traspaso/préstamo, salidas por reasignación, existencias y kardex 360°), así como la ingesta y conciliación masiva de activos mediante hojas de cálculo Excel y expedientes documentales de evidencias polimórficas.

### 1.1 Premisa Estratégica: Sistema Aún No Desplegado en Producción
A diferencia de un proyecto legado con usuarios activos en producción que exigiría mantener dos sistemas funcionando en paralelo, **SIGEPAT se encuentra en etapa previa al lanzamiento (pre-producción)**. 

Esta condición representa una ventaja arquitectónica crítica:
1. **Eliminación del sobrecosto de coexistencia:** Se descarta la necesidad de implementar el *Patrón Estrangulador* (Strangler Fig), pasarelas complejas de ruteo inverso en Nginx o sincronización híbrida de cookies/sesiones entre dos frameworks distintos.
2. **Desarrollo directo y limpio (*Clean Direct Cutover*):** El prototipo actual en CodeIgniter 4 se utiliza como el **modelo funcional y blueprint de reglas de negocio vivas**, trasladando la lógica probada directamente hacia una base de código moderna en **Laravel 11 + React 19**.
3. **Aceleración sustancial del cronograma:** El esfuerzo total de reingeniería se reduce entre un **40% y 50%** (de 5–6 meses a **2.5–3 meses**), garantizando que el sistema salga por primera vez a producción con un estándar tecnológico de última generación.

---

## 2. Diagnóstico del Estado Actual (As-Is): Deuda Técnica y Cuellos de Botella

### 2.1 Ficha Técnica del Prototipo Actual
* **Backend:** PHP 8.2 sobre **CodeIgniter 4.7** (`codeigniter4/framework`).
* **Bases de Datos:** Conexión dual MySQL/MariaDB:
  * Conexión principal (`default`): Estructura operativa de SIGEPAT (usuarios, almacenes, catálogos, tablas de staging de cargas masivas, evidencias).
  * Conexión histórica (`cpatrimonial2014`): Base de datos patrimonial institucional donde se asientan los bienes definitivos (`cp_bienes`).
* **Autenticación:** Autenticación externa delegada al portal central **SIGE** vía llamadas REST con autenticación Digest y tokens cruzados de sesión (`ses`), con bypass de desarrollo en `AuthDevService`.
* **Capa de Presentación:** Plantillas HTML generadas en servidor con PHP puro (`layout/plantilla.php`) mediante directivas `$this->extend` y `$this->renderSection`.
* **Capa Cliente (Frontend):** **jQuery 3.7.1** con manipulación imperativa y directa del árbol DOM, apoyado por plugins acoplados:
  * DataTables (procesamiento tanto del lado del cliente como del servidor).
  * Select2 (búsqueda AJAX de Centros de Trabajo / CCT y proveedores).
  * SweetAlert2 (ventanas modales y confirmaciones).
  * HTMX (introducido incipiente para recarga parcial de selectores con `CellController`).
* **Estilizado:** Bootstrap 5.3.8 (`bootstrap538.css`), tema institucional (`segey-theme.css`) e inserción masiva de estilos en bloques `<style>` locales por vista.

```mermaid
graph TD
    subgraph "Arquitectura Actual Prototipo (Acoplada al DOM)"
        Browser[Navegador del Usuario]
        CI4[CodeIgniter 4 Controller]
        Views[PHP Views / Layout Monolítico]
        JQ[jQuery 3.7.1 + DataTables + Select2]
        DOM[(DOM Mutable como Almacén de Estado)]
        DB1[(MySQL: sigepat)]
        DB2[(MySQL: cpatrimonial2014)]
        SIGE[SSO SIGE Digest API]

        Browser -->|Petición HTTP| CI4
        CI4 -->|Consulta SQL| DB1
        CI4 -->|Consulta SQL| DB2
        CI4 -->|Valida Token| SIGE
        CI4 -->|Genera HTML Completo| Views
        Views --> Browser
        Browser -->|Carga Scripts| JQ
        JQ <-->|Lee y Escribe directamente| DOM
        JQ -->|Peticiones AJAX dispersas con CSRF manual| CI4
    end
```

### 2.2 Puntos Críticos y Deuda Técnica Detectada

#### A. Dispersión y Fragilidad del Estado de la Interfaz (*State Spaghetti*)
* **El DOM se utiliza como almacén de datos:** El estado no se encuentra centralizado en estructuras de datos reactivas, sino disperso en atributos HTML (`data-id`, `data-cct`), campos `<input type="hidden">`, clases CSS transitorias (`table-warning-light`) y variables globales no encapsuladas (`catalogosCache`, `seleccionadosSet`, `solicitudActual`).
* **Sobreacumulación masiva de scripts en vistas (*Script Bloat*):**
  * En [index.php (cargas_masivas)](file:///Users/mac/proy/php8/app/sigepat/app/Views/cargas_masivas/index.php#L228-L1649), **más de 1,420 líneas de código JavaScript en línea** conviven dentro del archivo de la vista mezclando llamadas AJAX, listeners de teclado, plantillas de HTML como cadenas de texto y control de modales.
  * En [entradas.js](file:///Users/mac/proy/php8/app/sigepat/public/assets/js/modulos/entradas.js), **1,165 líneas** orquestan manualmente eventos DOM, validaciones, recarga imperativa de selects dependientes y renderizado dinámico de tablas mediante concatenación de cadenas HTML (`$selectMasivo.append(...)`).
* **Riesgo severo de desincronización:** Los escuchadores de eventos delegados (`$(document).on('click', ...)`) sobre elementos re-renderizados por DataTables o respuestas AJAX acumulan referencias circulares y dificultan la depuración y auditoría.

#### B. Transporte y Manejo Frágil del Token CSRF
En [plantilla.php](file:///Users/mac/proy/php8/app/sigepat/app/Views/layout/plantilla.php#L143-L180), el token de seguridad CSRF requiere ser interceptado manualmente en `ajaxComplete` y en eventos de HTMX (`htmx:configRequest`, `htmx:afterRequest`) para sobrescribir `<meta name="csrf-token">`. Cualquier petición AJAX concurrente que reciba un token desfasado invalida inmediatamente las peticiones subsecuentes del usuario.

#### C. Mezcla de Responsabilidades en el Backend (*Fat Controllers & Dual DB*)
* Controladores como [CargasMasivasController.php](file:///Users/mac/proy/php8/app/sigepat/app/Controllers/ControlPatrimonial/CargasMasivasController.php) y [EntradasController.php](file:///Users/mac/proy/php8/app/sigepat/app/Controllers/Bodegas/EntradasController.php) mezclan la renderización de vistas con validaciones HTTP, lógica de negocio transaccional y consultas de paginación manual para DataTables.
* El procesamiento de cargas masivas en [CargasMasivasService.php](file:///Users/mac/proy/php8/app/sigepat/app/Services/CargasMasivasService.php#L39-L70) ejecuta transacciones independientes (`$dbDefault->transStart()` y `$dbPatrimonial->transStart()`). Si la segunda falla, la primera no se revierte automáticamente, arriesgando inconsistencias entre la tabla de control y la base patrimonial histórica.
* La importación de hojas de cálculo con `PhpSpreadsheet` se ejecuta de forma síncrona en el hilo HTTP, lo cual bloquea el servidor web y causa *timeouts* o desbordamientos de memoria (`memory_limit`) al subir archivos con miles de bienes.

---

## 3. Arquitectura Objetivo Propuesta (To-Be)

La arquitectura de **SIGEPAT 2.0** se fundamenta en la separación de responsabilidades, componentes de interfaz basados en estados declarativos con tipado estricto, un sistema de diseño institucional desacoplado y un backend empresarial robusto.

```mermaid
graph TD
    subgraph "Frontend Declarativo (React 19 + TypeScript)"
        UI["Componentes React 19 (Modulares / Tipados)"]
        Tailwind["Tailwind CSS v4 (Tokens Institucionales SEGEY)"]
        TQuery["TanStack Query v5 (Caché y Estado del Servidor)"]
        Zustand["Zustand (Estado Global del Cliente / Filtros)"]
        TTable["TanStack Table v8 (DataGrids y Columnas Fijas)"]
        RHF["React Hook Form + Zod (Validaciones en Tiempo Real)"]
        Headless["Headless UI / Radix (Combobox CCT, Modales Accesibles)"]
    end

    subgraph "Capa de Integración y Enlace"
        Inertia["Inertia.js v2 (Protocolo SPA Monolítico)"]
        Vite["Vite 6 + HMR"]
    end

    subgraph "Backend Empresarial (Laravel 11+)"
        Controllers["Controladores Delgados (Inertia Responses)"]
        Requests["Form Requests (Validación Estricta de Entrada)"]
        Services["Domain Services (Lógica de Negocio y Transacciones)"]
        Jobs["Laravel Queues (Procesamiento Asíncrono de Excel)"]
        Eloquent["Eloquent ORM (Multi-Conexión y Modelos Polimórficos)"]
        SSO["SIGE SSO Service (Digest Auth Bridge)"]
        Policies["Gates & Policies (RBAC Spatie)"]
    end

    subgraph "Persistencia e Infraestructura"
        DB_Main[("MySQL: sigepat")]
        DB_Pat[("MySQL: cpatrimonial2014")]
        Redis[("Redis: Cache & Queue Broker")]
        Storage[("Flysystem: Evidencias e Importaciones")]
    end

    UI --- Tailwind
    UI --- TQuery
    UI --- Zustand
    UI --- TTable
    UI --- RHF
    UI --- Headless

    UI <-->|Inertia Protocol / JSON Props| Inertia
    Inertia <--> Controllers
    Vite -.->|Compila| UI

    Controllers --> Requests
    Requests --> Policies
    Policies --> Services
    Services --> Jobs
    Services --> SSO
    Services --> Eloquent

    Eloquent --> DB_Main
    Eloquent --> DB_Pat
    Jobs --> Redis
    Services --> Storage
```

### 3.1 Elección del Paradigma de Integración: ¿Por qué Inertia.js v2?

Para modernizar SIGEPAT se evaluaron dos paradigmas:

| Criterio de Decisión | Enfoque A: Laravel 11 + Inertia.js v2 + React | Enfoque B: Laravel API REST pura + React SPA (Vite) |
| :--- | :--- | :--- |
| **Paradigma** | Monolito moderno híbrido | Completamente desacoplado (Frontend/Backend independientes) |
| **Desarrollo de Endpoints** | **Cero duplicidad**: El controller retorna datos a la vista | Requiere diseñar, documentar y versionar API (`/api/v1`) |
| **Gestión de Autenticación** | Sesión basada en cookies segura (SameSite/HttpOnly) | Gestión de Bearer Tokens, refresh tokens, almacenamiento en cliente |
| **Protección CSRF** | Nativa y transparente (manejada por Inertia y Laravel) | Requiere configuración manual de headers CORS y Sanctum SPA |
| **Velocidad de Entrega** | **3x más rápida**: Máxima productividad para el equipo | Media: Mucho código de pegado (*glue code*) |
| **Capacidad Multi-cliente** | Excelente para sistemas web administrativos internos | Necesaria si existiera app móvil para iOS/Android |

> [!IMPORTANT]
> **Decisión de Arquitectura:**
> Se selecciona **Laravel 11 + Inertia.js v2 + React 19 + Tailwind CSS v4**.
> Permite obtener la agilidad y reactividad de React sin la fricción de construir y mantener una API REST redundante. Para casos especiales que requieran alta frecuencia de peticiones en segundo plano (como el autocompletado en tiempo real de Centros de Trabajo / CCT), se complementa con endpoints JSON ligeros consumidos mediante **TanStack Query**.

---

## 4. Especificación Exhaustiva del Stack Tecnológico

### 4.1 Matriz Comparativa General (As-Is vs. To-Be)

| Capa / Módulo | Tecnología Actual (Legado) | Tecnología Objetivo (SIGEPAT 2.0) | Justificación Técnica |
| :--- | :--- | :--- | :--- |
| **Backend Core** | CodeIgniter 4.7 (PHP 8.2) | **Laravel 11+ (PHP 8.2+)** | Ecosistema robusto, inyección de dependencias, Services, Jobs y Actions. |
| **ORM / Persistencia** | CI4 Model / Query Builder disperso | **Eloquent ORM (Multi-DB nativo)** | Declaración explícita de conexiones y transacciones atómicas seguras. |
| **Evidencias Adjuntas** | Query manual (`tabla`, `id_registro`) | **Polymorphic Relations (`morphTo`)** | Limpieza y reutilización nativa de archivos para bienes, entradas y almacenes. |
| **Integración Web** | PHP Views monolíticas + HTMX | **Inertia.js v2** | Experiencia fluida SPA manteniendo routing y seguridad en el servidor. |
| **Frontend Core** | jQuery 3.7.1 | **React 19 + TypeScript** | Estado predecible, inmutabilidad, tipado estricto y componentes reusables. |
| **Estado de Servidor** | Caché global manual (`catalogosCache`)| **TanStack Query (React Query v5)** | Deduplicación de peticiones, revalidación en foco y caché automática. |
| **Estado de Cliente** | DOM / Selectores (`let seleccionadosSet`)| **Zustand** | Store ultra-liviano para selección de folios entre páginas de reportes. |
| **Formularios / Valid.** | Scripts jQuery dispersos (`entradas.js`)| **React Hook Form + Zod** | Validación reactiva, esquemas compartidos y cero re-renders innecesarios. |
| **Tablas de Datos** | jQuery DataTables Plugin | **TanStack Table v8** | Columnas fijas (*sticky*), filtros multicriterio y ordenamiento sin tocar el DOM. |
| **Autocompletado** | jQuery Select2 Plugin | **Headless UI / Radix Combobox** | Autocompletado accesible con debounce nativo para Centros de Trabajo (CCT). |
| **Estilizado** | Bootstrap 5.3.8 + CSS en línea | **Tailwind CSS v4** | Utilidades CSS compiladas, sin conflictos de especificidad y diseño atómico. |
| **Importación Excel** | PhpSpreadsheet síncrono | **Laravel-Excel (Queued Imports)** | Ingesta por lotes (*chunk reading*) sin agotar la memoria del servidor. |
| **Tareas en Background**| No disponible (peticiones bloqueantes) | **Laravel Queues + Redis** | Desacopla validaciones masivas pesadas del hilo HTTP del usuario. |
| **Generación de PDFs** | mPDF acoplado a vistas CI4 | **Spatie Laravel-Pdf / mPDF moderno** | Renderizado gráfico impecable basado en plantillas Tailwind exactas. |

---

### 4.2 Capa de Backend: Laravel 11 Robusto y Modular

1. **Lenguaje y Ecosistema:**
   * **PHP 8.2+ / 8.3:** Clases `readonly`, Enums nativos para tipos de movimiento de almacén y estatus de folios, constructores promovidos y tipos estrictos (`declare(strict_types=1);`).
2. **Estructura de Servicios y Acciones (Clean Architecture):**
   * Controladores delgados cuya única labor es delegar al servicio correspondiente y retornar la respuesta Inertia.
   * **Form Requests:** Validación centralizada por petición (`GuardarEntradaRequest`, `ValidarCargaMasivaRequest`), desacoplando la validación del controlador.
   * **Action Classes:** Operaciones unitarias reutilizables como `ProcesarFolioCargaAction`, `ReubicarBienBodegaAction`, `RegistrarTrazabilidadKardexAction`.
3. **Autenticación e Integración con SIGE (SSO Institucional):**
   * **Laravel Sanctum:** Sesiones basadas en cookies cifradas (`HttpOnly`, `SameSite=Lax`).
   * **Adaptador SSO SIGE:** Middleware y servicio HTTP que intercepta las credenciales en producción mediante llamadas REST Digest hacia el servidor de autenticación de la SEGEY, extrayendo CCT, turno y rol del usuario.
   * **Bypass de Desarrollo:** Configuración mediante variables de entorno (`APP_ENV=local`) para emular inicios de sesión instantáneos sin requerir conexión a la red de producción.
4. **Control de Acceso Granular (RBAC):**
   * **Spatie Laravel-Permission:** Sustitución de las consultas manuales a las tablas `usuarios_roles` y `roles_permisos` mediante directivas estándar `@can`, middleware de rutas (`role_or_permission:bodegas.crear`) y verificación transparente en componentes React.

---

### 4.3 Capa de Frontend: React 19 + TypeScript

1. **Arquitectura de Estado Declarativo:**
   * **Server State (TanStack Query):** Los catálogos auxiliares (proveedores, tipos de bienes, objetos de gasto, motivos de movimiento) se gestionan con hooks personalizados (`useCatalogosCarga()`). Se evita la recarga innecesaria gracias a políticas de `staleTime: Infinity` para catálogos estáticos.
   * **Client State (Zustand):** Sustituye variables dispersas en memoria. El selector de folios de reporte ([reporte_cargas.php](file:///Users/mac/proy/php8/app/sigepat/app/Views/cargas_masivas/reporte_cargas.php#L155)) utiliza un store global para recordar selecciones de tarjetas aunque el usuario cambie de página.
   * **Form State (React Hook Form + Zod):** Manejo de formularios complejos con validaciones asíncronas y tipado estricto en tiempo de compilación.
2. **Reemplazo de Plugins jQuery:**
   * **TanStack Table v8:** Motor agnóstico para DataGrids. Permite mantener la columna derecha de "Acciones" fija de forma nativa mediante clases de Tailwind, implementar filtros por estado (Con Errores / Válidos / Todos) y edición inline con actualización optimista.
   * **Combobox Accesible (Headless UI):** Autocompletado con retardo (*debounce*) de 300ms para la búsqueda predictiva de Centros de Trabajo (CCT), eliminando por completo la pesadez de Select2.
   * **Sonner:** Sistema de notificaciones toast flotantes no bloqueantes con soporte para acciones de deshacer (*undo*).

---

### 4.4 Sistema de Diseño y Tokens Institucionales (Tailwind CSS v4)

Se reemplaza [segey-theme.css](file:///Users/mac/proy/php8/app/sigepat/public/assets/css/segey-theme.css) por la definición de tokens semánticos corporativos en el nuevo estándar de Tailwind CSS v4:

```css
@theme {
  /* Paleta Institucional SEGEY */
  --color-segey-primary-50:  #fdf2f4;
  --color-segey-primary-100: #fbe5e9;
  --color-segey-primary-500: #8c1143; /* Guinda Institucional Principal */
  --color-segey-primary-600: #7b0f3b;
  --color-segey-primary-700: #6a0d33;
  --color-segey-primary-900: #4a0923;

  /* Dorado Institucional */
  --color-segey-gold-100:    #f7f4ec;
  --color-segey-gold-300:    #e8dcc3;
  --color-segey-gold-500:    #ddc9a3; /* Dorado Institucional de Acento */
  --color-segey-gold-700:    #b59f74;

  /* Escala Neutral y Superficies */
  --color-segey-surface:     #ffffff;
  --color-segey-background:  #f8fafc;
  --color-segey-text-dark:   #1e293b;
  --color-segey-text-muted:  #64748b;
}
```

---

### 4.5 Plantillas de Manifiestos de Dependencias

#### A. `composer.json` (Backend Laravel 11)
```json
{
  "name": "segey/sigepat",
  "type": "project",
  "description": "SIGEPAT 2.0 - Sistema de Gestión Patrimonial (SEGEY)",
  "require": {
    "php": "^8.2",
    "inertiajs/inertia-laravel": "^2.0",
    "laravel/framework": "^11.0",
    "laravel/sanctum": "^4.0",
    "maatwebsite/excel": "^3.1",
    "predis/predis": "^2.2",
    "spatie/laravel-pdf": "^1.5",
    "spatie/laravel-permission": "^6.0"
  },
  "require-dev": {
    "fakerphp/faker": "^1.23",
    "laravel/pint": "^1.13",
    "mockery/mockery": "^1.6",
    "nunomaduro/collision": "^8.0",
    "pestphp/pest": "^2.0",
    "pestphp/pest-plugin-laravel": "^2.0"
  },
  "autoload": {
    "psr-4": {
      "App\\": "app/",
      "Database\\Factories\\": "database/factories/",
      "Database\\Seeders\\": "database/seeders/"
    }
  },
  "config": {
    "optimize-autoloader": true,
    "preferred-install": "dist",
    "sort-packages": true
  }
}
```

#### B. `package.json` (Frontend React 19 + Tailwind v4)
```json
{
  "private": true,
  "type": "module",
  "scripts": {
    "dev": "vite",
    "build": "tsc && vite build",
    "lint": "eslint resources/js --ext .ts,.tsx"
  },
  "dependencies": {
    "@headlessui/react": "^2.0.0",
    "@inertiajs/react": "^2.0.0",
    "@tanstack/react-query": "^5.28.0",
    "@tanstack/react-table": "^8.15.0",
    "clsx": "^2.1.0",
    "lucide-react": "^0.360.0",
    "react": "^19.0.0",
    "react-dom": "^19.0.0",
    "react-hook-form": "^7.51.0",
    "sonner": "^1.4.0",
    "tailwind-merge": "^2.2.0",
    "zod": "^3.22.0",
    "zustand": "^4.5.0"
  },
  "devDependencies": {
    "@tailwindcss/vite": "^4.0.0",
    "@types/react": "^19.0.0",
    "@types/react-dom": "^19.0.0",
    "@vitejs/plugin-react": "^4.2.0",
    "tailwindcss": "^4.0.0",
    "typescript": "^5.4.0",
    "vite": "^6.0.0"
  }
}
```

---

## 5. Diseño de Soluciones para los Retos Centrales de SIGEPAT

### 5.1 Coordinación Transaccional Multi-Base de Datos

En SIGEPAT, validar una carga masiva requiere persistir en la tabla temporal de `sigepat`, pero la autorización definitiva debe insertar los bienes en la tabla `cp_bienes` de la base de datos `cpatrimonial2014`.

En Laravel se implementa una transacción coordinada atómica:

```php
// app/Services/Patrimonio/ProcesarCargaMasivaService.php
namespace App\Services\Patrimonio;

use Illuminate\Support\Facades\DB;
use App\Models\CargaMasivaFolio;
use App\Models\Patrimonial\BienPatrimonial;
use Exception;

class ProcesarCargaMasivaService
{
    public function ejecutar(int $folioId, int $usuarioId): ResultadoCargaDTO
    {
        // Transacción coordinada de dos niveles: si una falla, ambas ejecutan rollback
        return DB::connection('mysql')->transaction(function () use ($folioId, $usuarioId) {
            return DB::connection('patrimonial')->transaction(function () use ($folioId, $usuarioId) {
                
                $folio = CargaMasivaFolio::with('registrosValidos')->findOrFail($folioId);

                foreach ($folio->registrosValidos as $item) {
                    // Inserción en base de datos patrimonial histórica
                    $bien = BienPatrimonial::create([
                        'CCTRecibe'       => $item->CCTRecibe,
                        'DescripcionBien' => $item->DescripcionBien,
                        'NoSerie'         => $item->NoSerie,
                        'MARCA'           => $item->MARCA,
                        'MODELO'          => $item->MODELO,
                        'Precio'          => $item->Precio,
                    ]);

                    // Registro de trazabilidad y actualización de estado en SIGEPAT
                    $item->update([
                        'CargaAgregada' => 1,
                        'IdBienCreado'  => $bien->IdBien
                    ]);
                }

                $folio->update(['estatus' => 'PROCESADO']);

                return new ResultadoCargaDTO(exitoso: true, totalProcesados: $folio->registrosValidos->count());
            });
        });
    }
}
```

### 5.2 Módulo Polimórfico de Evidencias Adjuntas

En el esquema legado, [EvidenciasController.php](file:///Users/mac/proy/php8/app/sigepat/app/Controllers/EvidenciasController.php) guarda cadenas con el nombre de la tabla y el ID numérico mediante SQL manual. Con Eloquent se utiliza el patrón polimórfico estándar:

```php
// app/Models/Evidencia.php
namespace App\Models;

use Illuminate\Database\Eloquent\Model;
use Illuminate\Database\Eloquent\Relations\MorphTo;

class Evidencia extends Model
{
    protected $table = 'evidencias';
    protected $guarded = ['id'];

    public function evidenciable(): MorphTo
    {
        return $this->morphTo(__FUNCTION__, 'tabla', 'id_registro');
    }
}

// app/Models/BodegaEntrada.php
public function evidencias()
{
    return $this->morphMany(Evidencia::class, 'evidenciable', 'tabla', 'id_registro');
}
```

### 5.3 Optimización Asíncrona de Cargas Masivas de Excel

1. El usuario sube el archivo Excel desde el componente React `<ModalCargaExcel />`.
2. El Form Request valida tamaño y extensión MIME en menos de 100ms y almacena temporalmente el archivo.
3. Se despacha el Job `ProcesarExcelJob` implementando `ShouldQueue` con `Maatwebsite/Laravel-Excel`:
   ```php
   Excel::queueImport(new BienesImport($cargaId), $rutaArchivo);
   ```
4. El procesamiento se ejecuta por lotes de 500 filas en segundo plano mediante trabajadores de colas (`php artisan queue:work`), evitando caídas de memoria y reportando el progreso a la interfaz sin bloquear al usuario.

### 5.4 Caso de Estudio: Comparativa de Código (jQuery Imperativo vs. React Hook Declarativo)

Para ilustrar el cambio de paradigma, se compara la gestión de áreas dependientes de una bodega:

```diff
- // ENFOQUE LEGADO: jQuery en entradas.js (Imperativo, manual, mutación directa)
- function cargarAreasPorBodega(idBodega) {
-     $.ajax({
-         url: `${baseUrl}/bodegas/entradas/obtener-areas/${idBodega}`,
-         type: 'GET',
-         success: function (res) {
-             const $select = $('#selectAreaMasiva');
-             $select.empty().append('<option value="">(Seleccione área)</option>');
-             res.data.forEach(function (area) {
-                 $select.append(`<option value="${area.id}">${area.descripcion}</option>`);
-             });
-         }
-     });
- }

+ // ENFOQUE SIGEPAT 2.0: React Hook + Componente Tailwind (Declarativo con caché)
+ export function useBodegaAreas(idBodega: number | null) {
+   return useQuery({
+     queryKey: ['bodegas', idBodega, 'areas'],
+     queryFn: () => axios.get(`/api/bodegas/${idBodega}/areas`).then(res => res.data),
+     enabled: Boolean(idBodega),
+     staleTime: 1000 * 60 * 5, // 5 minutos de caché en memoria
+   });
+ }
+ 
+ export function SelectAreaBodega({ idBodega, value, onChange }: SelectAreaProps) {
+   const { data: areas, isLoading } = useBodegaAreas(idBodega);
+   return (
+     <select
+       value={value ?? ''}
+       disabled={isLoading || !idBodega}
+       onChange={(e) => onChange(Number(e.target.value))}
+       className="w-full rounded-lg border-slate-300 bg-white py-2 px-3 text-sm focus:border-segey-primary-500 focus:ring-1 focus:ring-segey-primary-500"
+     >
+       <option value="">{isLoading ? 'Cargando áreas...' : '(Seleccione área)'}</option>
+       {areas?.map((area) => (
+         <option key={area.id} value={area.id}>{area.descripcion}</option>
+       ))}
+     </select>
+   );
+ }
```

---

## 6. Estrategia de Ejecución Pre-Producción: Clean Direct Cutover

Al confirmarse que el sistema **aún no se encuentra en producción**, se sustituye por completo la estrategia de coexistencia por una transición directa y limpia:

```mermaid
graph LR
    subgraph "Fase de Análisis y Blueprint"
        CI4_Repo["Prototipo CodeIgniter 4 (Especificación de Reglas de Negocio)"]
    end

    subgraph "Construcción Directa SIGEPAT 2.0"
        Laravel_Repo["Proyecto Nuevo y Limpio (Laravel 11 + Inertia + React 19)"]
        Migraciones["Migraciones Nativas de BD (php artisan migrate)"]
        Services_Clean["Servicios y Actions de Dominio"]
        React_UI["Componentes React + Tailwind SEGEY"]
    end

    subgraph "Lanzamiento Único"
        UAT["Pruebas de Aceptación (UAT / QA)"]
        GoLive["DESPLIEGUE A PRODUCCIÓN DEFINITIVO"]
    end

    CI4_Repo -->|Extrae Reglas y Esquemas| Laravel_Repo
    Laravel_Repo --> Migraciones
    Laravel_Repo --> Services_Clean
    Laravel_Repo --> React_UI
    Migraciones --> UAT
    Services_Clean --> UAT
    React_UI --> UAT
    UAT --> GoLive
```

### 6.1 Ventajas del Escenario Pre-Producción
1. **Sin Proxy Inverso Nginx de bifurcación:** No se requiere programar reglas de reescritura de URLs para alternar dinámicamente entre CI4 y Laravel.
2. **Sin mantención dual:** Todo el esfuerzo del equipo de desarrollo se concentra en la arquitectura moderna.
3. **Migraciones Nativas desde el Día 1:** Las 25 migraciones de [app/Database/Migrations](file:///Users/mac/proy/php8/app/sigepat/app/Database/Migrations) de CI4 se transcriben limpiamente a migraciones de Laravel con índices y restricciones de llave foránea (`foreignId()->constrained()`), permitiendo levantar la base de datos con `php artisan migrate:fresh --seed`.

---

### 6.2 Cronograma y Fases del Plan de Trabajo (2.5 a 3 Meses)

```mermaid
gantt
    title Cronograma de Modernización Pre-Producción SIGEPAT 2.0
    dateFormat  YYYY-MM-DD
    section Fase 1: Setup y Cimientos
    Setup Laravel 11 + Inertia + React 19 + Tailwind v4 : 2026-11-01, 10d
    Migraciones de BD nativas y Conexión Dual            : 2026-11-08, 7d
    Auth SSO SIGE y Middleware RBAC                     : 2026-11-12, 7d
    section Fase 2: Cargas Masivas
    Importación Asíncrona Excel (Laravel-Excel + Colas) : 2026-11-20, 12d
    Rejilla React Editable (TanStack Table)             : 2026-11-28, 14d
    Módulo de Reportes de Folios y PDF                  : 2026-12-10, 8d
    section Fase 3: Almacenes y Kardex
    Entradas, Salidas y Reubicación de Bienes           : 2026-12-18, 15d
    Kardex 360° y Trazabilidad Cronológica             : 2027-01-05, 10d
    Módulo Polimórfico de Evidencias Adjuntas           : 2027-01-12, 8d
    section Fase 4: Cierre y Go-Live
    Usuarios, Roles, Permisos y Auditoría               : 2027-01-20, 10d
    Pruebas Integrales de Usuario (UAT) y Performance   : 2027-01-28, 10d
    Despliegue Único a Producción                       : 2027-02-08, 3d
```

#### Descripción de Fases:

* **Fase 1: Setup y Cimientos Arquitectónicos (Semanas 1 y 2):**
  * Inicialización del repositorio Laravel 11 con Vite 6, Inertia v2, React 19 y Tailwind CSS v4.
  * Configuración del tema institucional de la SEGEY (Guinda y Dorado).
  * Conversión de las migraciones de CI4 a Laravel y configuración de la conexión dual (`sigepat` y `cpatrimonial2014`).
  * Integración del cliente HTTP para el SSO de SIGE con bypass de desarrollo.
* **Fase 2: Cargas Masivas de Activos (Semanas 3 a 5):**
  * Desacoplamiento del procesamiento de hojas de cálculo con `Laravel-Excel` y colas en segundo plano.
  * Construcción de la rejilla de validación y edición inline de bienes con `TanStack Table v8`.
  * Migración del catálogo de folios procesados ([reporte_cargas.php](file:///Users/mac/proy/php8/app/sigepat/app/Views/cargas_masivas/reporte_cargas.php)) con selección múltiple en Zustand y generación de PDF institucional.
* **Fase 3: Almacenes, Bodegas y Kardex 360° (Semanas 6 a 8):**
  * Reemplazo de [entradas.js](file:///Users/mac/proy/php8/app/sigepat/public/assets/js/modulos/entradas.js) y [salidas.js](file:///Users/mac/proy/php8/app/sigepat/public/assets/js/modulos/modulos/salidas.js) por formularios tipados con React Hook Form.
  * Reubicación de bienes entre bodegas y áreas.
  * Línea de tiempo interactiva de trazabilidad histórica en Kardex 360°.
  * Integración del componente polimórfico de subida y previsualización de evidencias.
* **Fase 4: Catálogos, RBAC, Pruebas y Despliegue (Semanas 9 y 10):**
  * Módulos de administración de usuarios, roles, permisos y bitácora de auditoría con `spatie/laravel-permission`.
  * Ejecución de pruebas integrales de extremo a extremo (E2E).
  * Configuración de ambiente de producción y **lanzamiento oficial definitivo de SIGEPAT 2.0**.

---

## 7. Plan de Aseguramiento de Calidad y Pruebas (QA)

1. **Pruebas Unitarias y de Integración (Pest PHP / PHPUnit):**
   * Verificación de la atomicidad de transacciones en la base de datos doble.
   * Pruebas del parser y validador de hojas de cálculo contra archivos muestra con errores estructurales.
   * Validación matemática estricta de saldos y existencias de almacén.
2. **Pruebas de Componentes Frontend (Vitest + React Testing Library):**
   * Validación del cálculo y resaltado visual de celdas con error en la tabla de cargas masivas.
   * Verificación de debounce en el selector predictivo de Centros de Trabajo (CCT).
   * Verificación de persistencia de folios seleccionados en Zustand.
3. **Pruebas End-to-End (Playwright):**
   * Flujo completo: Subida de archivo Excel $\rightarrow$ corrección de filas con error en la rejilla React $\rightarrow$ autorización y pase definitivo a la base patrimonial histórica.
   * Flujo de almacén: Registro de entrada por recolecta $\rightarrow$ subida de evidencia fotográfica $\rightarrow$ verificación de existencia en bodega y reflejo en Kardex.

---

## 8. Conclusiones y Próximos Pasos

La decisión de ejecutar la reingeniería **antes de salir a producción** es la más acertada técnica y financieramente:
* Elimina el riesgo operativo de alterar datos en vivo.
* Ahorra semanas de trabajo que se habrían consumido en parches de compatibilidad e infraestructura de coexistencia.
* Garantiza que los usuarios finales de la Secretaría de Educación reciban desde el primer día una herramienta rápida, estable, responsiva y con una experiencia visual moderna y confiable.

El siguiente paso consiste en la **inicialización del nuevo repositorio base** configurando Laravel 11, Inertia.js v2, React 19 y los tokens de diseño de la SEGEY para comenzar la **Fase 1**.
