# EVALUACIÓN TÉCNICA DEL ENTORNO DOCKER (`sigepat-v02`)
**Idoneidad del Stack de Contenedores para la Reingeniería de SIGEPAT (Laravel 11 + Inertia.js v2 + React 19 + Tailwind CSS v4)**

---

## 1. Resumen Ejecutivo y Veredicto

Se realizó una auditoría profunda de la configuración del entorno Docker ubicado en `/Users/mac/proy/sigepat-v02` ([`docker-compose.yml`](file:///Users/mac/proy/sigepat-v02/docker-compose.yml), [`Dockerfile`](file:///Users/mac/proy/sigepat-v02/Dockerfile), [`.env`](file:///Users/mac/proy/sigepat-v02/.env), `.devcontainer` y documentación anexa).

### 🎯 Veredicto: **100% APTO Y ALTAMENTE RECOMENDADO**
El stack dockerizado en `sigepat-v02` **cumple con creces los requerimientos técnicos y arquitectónicos** necesarios para alojar la reingeniería de SIGEPAT a **Laravel 11 + React 19 + Tailwind CSS v4**. Está concebido como un entorno de desarrollo de alto nivel que incluye servidor web, motor de base de datos relacional, broker de colas en memoria, inspector de correos y soporte completo para Hot Module Replacement (HMR) con Vite.

Sin embargo, para garantizar una integración impecable con los requerimientos específicos de SIGEPAT (cargas masivas de Excel pesadas, doble base de datos y evitar errores de colisión de puertos), **se identificaron 4 ajustes de configuración menores y rápidos** detallados en la Sección 4.

---

## 2. Matriz de Compatibilidad: Stack Docker vs. Requerimientos de SIGEPAT 2.0

| Requerimiento SIGEPAT 2.0 | Provisto por `sigepat-v02` | Estado | Evaluación Técnica |
| :--- | :--- | :---: | :--- |
| **PHP 8.2+ / 8.3 / 8.4** | **PHP 8.4** (`php:8.4-apache-bookworm`) | ✅ **Excelente** | Versión de máximo rendimiento compatible con Laravel 11. |
| **Node.js para React & Vite**| **Node.js v22** (Multi-stage build) | ✅ **Excelente** | Versión LTS activa de Node.js con `npm`, `pnpm` y `yarn`. |
| **Compilador / HMR Frontend**| Puerto expuesto `5174` / `5177` (`VITE_PORT`) | ✅ **Excelente** | Permite recarga ultrarrápida de componentes React y Tailwind v4. |
| **Extensiones PHP Críticas** | `gd`, `zip`, `bcmath`, `pcntl`, `exif`, `redis` | ✅ **Excelente** | Ver detalle de extensiones en Sección 3.1. |
| **Gestor de Paquetes PHP** | **Composer 2.8.11** | ✅ **Excelente** | Integrado globalmente para gestión de paquetes Laravel. |
| **Base de Datos Relacional** | **MySQL 8.4 LTS** (`laravel-db`) | ✅ **Apto (con ajuste)** | Soporta ACID, JSON y conexión dual (requiere init script). |
| **Colas de Cargas Masivas** | **Redis 7 Alpine** (`laravel-redis`) | ✅ **Excelente** | Broker en memoria ideal para `Laravel-Excel` y Jobs asíncronos. |
| **Evidencias y Adjuntos** | Volúmenes persistentes en `./app/storage` | ✅ **Excelente** | Permite almacenamiento polimórfico de actas y fotos. |
| **Inspección de BD** | **phpMyAdmin** (`laravel-phpmyadmin`) | ✅ **Apto (con ajuste)** | Interfaz web lista (requiere corregir colisión de puerto). |
| **Pruebas de Correo SMTP** | **Mailpit** (`laravel-mailpit`) | ✅ **Excelente** | Captura e-mails de notificación sin riesgo de envíos reales. |
| **Desarrollo en Contenedor** | **VS Code Dev Containers** | ✅ **Excelente** | Permite programar dentro del contenedor con extensiones preinstaladas. |

---

## 3. Análisis Técnico Detallado por Componente

### 3.1 Contenedor Principal: `laravel-web` (Apache + PHP 8.4 + Node 22)

```mermaid
graph TD
    subgraph "Contenedor: laravel-web"
        Apache["Apache 2.4 (mod_rewrite + VirtualHost a /public)"]
        PHP["PHP 8.4 (Debian Bookworm)"]
        Node["Node.js v22 (npm, pnpm, yarn)"]
        Composer["Composer 2.8.11"]
        Ext["Extensiones: pdo_mysql, zip, bcmath, pcntl, gd, exif, redis"]
    end

    Ports["Puertos Host: 8097 (HTTP) y 5177 (Vite HMR)"] --> Apache
    Ports --> Node
    Apache --> PHP
    PHP --> Ext
```

#### A. Verificación de Extensiones PHP Requeridas para SIGEPAT:
1. **`zip` & `xml`:** Fundamentales para **`Maatwebsite/Laravel-Excel`** y **`PhpSpreadsheet`**. Permiten la lectura y escritura por bloques de archivos `.xlsx` de cargas masivas patrimoniales.
2. **`bcmath`:** Indispensable para cálculos contables, inventarios de almacén y precios unitarios con precisión arbitraria sin errores de redondeo de punto flotante.
3. **`pcntl`:** Esencial para que **`php artisan queue:work`** maneje señales de proceso del sistema operativo (terminación limpia de Jobs y reinicio controlado).
4. **`gd` (con freetype y jpeg) + `exif`:** Vital para el módulo polimórfico de evidencias adjuntas (captura y procesamiento de fotografías de bienes, sellos y actas administrativas).
5. **`redis` (PECL):** Habilita la comunicación a nivel de C/binario con el servidor de colas y caché.

#### B. Apache vs. Nginx en Desarrollo:
El contenedor utiliza **Apache 2.4 con `mod_php`**:
* **Ventaja para desarrollo:** Toda la configuración de Laravel (`public/.htaccess`) funciona automáticamente sin necesidad de separar la infraestructura en dos contenedores distintos (`nginx` + `php-fpm`).
* **DocumentRoot configurado correctamente:** Apunta a `/var/www/html/public` con directiva `AllowOverride All`.

---

### 3.2 Base de Datos: `laravel-db` (MySQL 8.4 LTS)

* **Versión:** MySQL 8.4 LTS con comprobación de estado de salud (`healthcheck` con `mysqladmin ping`).
* **Volumen:** `./mysql-data:/var/lib/mysql` garantiza que los datos no se pierdan al reiniciar contenedores.
* **Idoneidad para SIGEPAT:**
  * En SIGEPAT se requiere una **conexión dual**: la base de datos principal (`sigepat`) y la base histórica (`cpatrimonial2014`).
  * MySQL 8.4 permite hospedar ambas bases de datos dentro de la misma instancia sin consumir recursos adicionales.

---

### 3.3 Broker de Colas y Caché: `laravel-redis` (Redis 7 Alpine)

* **Versión:** `redis:7-alpine`.
* **Idoneidad para SIGEPAT:**
  * Permite desacoplar la validación de archivos de Excel de 2,000+ filas del hilo HTTP del usuario.
  * Facilita el almacenamiento en caché de catálogos estáticos (CCTs, objetos de gasto, motivos de movimiento) reduciendo consultas redundantes a la base de datos.

---

## 4. Hallazgos y Ajustes Críticos Requeridos (Checklist de Corrección)

Antes de desplegar SIGEPAT 2.0 en este entorno, deben aplicarse los siguientes 4 ajustes menores:

### ⚠️ Ajuste 1: Colisión de Puertos en `.env` (Severidad: Alta)
En el archivo `.env` actual de `sigepat-v02`, se configuró:
```ini
APP_PORT=8097
PHPMYADMIN_PORT=8097   <--- ¡COLISIÓN DE PUERTOS!
```
Tanto la aplicación web de Laravel como phpMyAdmin intentan ligarse al puerto `8097` del host. Esto causará que Docker aborte con el error: `Bind for 0.0.0.0:8097 failed: port is already allocated`.

**Solución Inmediata en `.env`:**
```ini
APP_PORT=8097
PHPMYADMIN_PORT=8098   # Cambiar a 8098 o 8094
```

---

### 🔗 Integración de Base de Datos Dual con el Contenedor `php56` (`ci2-db`)
La base de datos heredada **`cpatrimonial2014` ya se encuentra recreada localmente** en el contenedor `ci2-db` (`mysql:5.6`) ubicado en `/Users/mac/proy/php56`.

**Conexión entre Contenedores sin Configuración Extra:**
Ambos proyectos (`sigepat-v02` y `php56`) están configurados bajo la **misma red Docker bridge**:
```yaml
networks:
  - mi_red_desarrollo
```

Por lo tanto:
1. **NO se requiere duplicar ni crear `cpatrimonial2014` dentro de `mysql:8.4` de `sigepat-v02`**.
2. El contenedor `laravel-web` puede resolver y comunicarse directamente con `ci2-db` utilizando su nombre de contenedor como hostname en el puerto interno `3306`.
3. En el contenedor `laravel-db` de `sigepat-v02` únicamente se crea la base de datos operativa: **`sigepat`** (mediante phpMyAdmin o terminal interactiva).

---

### ⚠️ Ajuste 3: Aumento de Límites de Subida en PHP para Cargas Masivas (Severidad: Media)
Por defecto, PHP limita la subida de archivos a **2MB** (`upload_max_filesize = 2M`) y **8MB** de cuerpo POST (`post_max_size = 8M`). Las plantillas de Excel con miles de bienes patrimoniales y las evidencias fotográficas de alta resolución pueden superar fácilmente este límite.

**Solución Recomendada:**
Añadir al `Dockerfile` de `sigepat-v02` la directiva:
```dockerfile
# Ajustes de memoria y tamaño de carga para Cargas Masivas de SIGEPAT
RUN printf 'upload_max_filesize = 64M\n\
post_max_size = 64M\n\
memory_limit = 512M\n\
max_execution_time = 300\n' > /usr/local/etc/php/conf.d/sigepat-limits.ini
```

---

### 💡 Ajuste 4: Configuración de Vite para Desarrollo en Docker
Para que el Hot Module Replacement (HMR) de React funcione a través del puerto mapeado `5177`, el archivo `vite.config.ts` de Laravel dentro de `./app` debe configurarse de la siguiente manera:

```typescript
import { defineConfig } from 'vite';
import laravel from 'laravel-vite-plugin';
import react from '@vitejs/plugin-react';
import tailwindcss from '@tailwindcss/vite';

export default defineConfig({
    plugins: [
        laravel({
            input: 'resources/js/app.tsx',
            refresh: true,
        }),
        react(),
        tailwindcss(),
    ],
    server: {
        host: '0.0.0.0', // Obligatorio para escuchar dentro del contenedor Docker
        port: 5174,      // Puerto interno del contenedor
        strictPort: true,
        hmr: {
            host: 'localhost',
            clientPort: 5177, // Puerto externo mapeado en el .env (VITE_PORT)
        },
    },
});
```

---

## 5. Guía de Puesta en Marcha de SIGEPAT 2.0 en el Contenedor

Para comenzar a construir la reingeniería en este entorno:

1. **Aplicar corrección de puerto en `.env`:** Cambiar `PHPMYADMIN_PORT=8098`.
2. **Crear el proyecto Laravel limpio en `./app`:**
   ```bash
   cd /Users/mac/proy/sigepat-v02
   # Si la carpeta app no existe, crear el proyecto:
   composer create-project laravel/laravel app
   ```
3. **Instalar dependencias de frontend:**
   ```bash
   cd /Users/mac/proy/sigepat-v02/app
   npm install @inertiajs/react react react-dom @tanstack/react-query @tanstack/react-table zustand zod react-hook-form
   npm install -D tailwindcss @tailwindcss/vite typescript @types/react @types/react-dom
   ```
4. **Levantar los contenedores:**
   ```bash
   cd /Users/mac/proy/sigepat-v02
   docker compose up -d --build
   ```
5. **Configurar el `.env` de Laravel (`./app/.env`):**
   ```ini
   APP_NAME=SIGEPAT
   APP_URL=http://localhost:8097

   DB_CONNECTION=mysql
   DB_HOST=db
   DB_PORT=3306
   DB_DATABASE=sigepat
   DB_USERNAME=laravel_user
   DB_PASSWORD=laravel_pass

   # Conexión Secundaria Patrimonial (Contenedor ci2-db en /Users/mac/proy/php56)
   DB_PATRIMONIAL_CONNECTION=mysql_patrimonial
   DB_PATRIMONIAL_HOST=ci2-db
   DB_PATRIMONIAL_PORT=3306
   DB_PATRIMONIAL_DATABASE=cpatrimonial2014
   DB_PATRIMONIAL_USERNAME=root
   DB_PATRIMONIAL_PASSWORD=root

   # Configuración de Colas con Redis
   QUEUE_CONNECTION=redis
   REDIS_HOST=redis
   REDIS_PORT=6379

   # Capturador de Correos en Desarrollo
   MAIL_MAILER=smtp
   MAIL_HOST=mailpit
   MAIL_PORT=1025
   ```

---

## 6. Conclusión

El contenedor de `/Users/mac/proy/sigepat-v02` es una base **robusta, moderna y completamente preparada** para albergar la nueva versión de SIGEPAT. Al solventar la colisión del puerto de phpMyAdmin y ajustar los límites de memoria para Excel, el equipo de desarrollo dispondrá de un entorno local de primer nivel con PHP 8.4, React 19, Tailwind CSS y Redis listos para comenzar la migración.
