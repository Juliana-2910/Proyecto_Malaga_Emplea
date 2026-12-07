<!-- Identidad visual Málaga Emplea -->
<p align="center">
  <img src="public/images/Logo%20Malaga%20Emplea.png" alt="Logo de Málaga Emplea" width="190">
</p>

<h1 align="center">Málaga Emplea</h1>

<p align="center">
  <strong>Conectando talento y oportunidades en nuestra región.</strong><br>
  Una plataforma web para la publicación, consulta y gestión de ofertas laborales, postulaciones y procesos de contratación.
</p>

<p align="center">
  <a href="https://laravel.com"><img src="https://img.shields.io/badge/Laravel-12.70.0-333333?logo=laravel" alt="Laravel 12.70.0"></a>
  <a href="https://www.php.net/"><img src="https://img.shields.io/badge/PHP-8.2%2B-4DB6E8?logo=php&logoColor=white" alt="PHP 8.2 o superior"></a>
  <a href="https://tailwindcss.com/"><img src="https://img.shields.io/badge/Tailwind_CSS-4.3.3-4DB6E8?logo=tailwindcss&logoColor=white" alt="Tailwind CSS 4.3.3"></a>
  <a href="https://vite.dev/"><img src="https://img.shields.io/badge/Vite-7.3.6-333333?logo=vite" alt="Vite 7.3.6"></a>
  <a href="https://www.mysql.com/"><img src="https://img.shields.io/badge/MySQL-configuración_predeterminada-4DB6E8?logo=mysql&logoColor=white" alt="MySQL"></a>
</p>

---

## Descripción

**Málaga Emplea** es una aplicación web creada como iniciativa formativa de Edison Ruiz y Juliana Alvarez, en el marco del programa Análisis y Desarrollo de Software (ADSO) del SENA. Está pensada para Málaga y la provincia de García Rovira, Santander.

La plataforma conecta a personas que buscan generar ingresos con empresas y empleadores que necesitan contratar personal o encontrar prestadores de servicios. Acompaña el proceso desde la publicación de una oportunidad y la postulación hasta la gestión de candidatos, la contratación y las calificaciones posteriores.

> Proyecto desarrollado por sus autores con fines formativos. No es una aplicación oficial del SENA ni un sistema de la Alcaldía.

## Problemática y solución

En comunidades locales, las oportunidades de empleo y servicios pueden difundirse por canales dispersos, lo que dificulta que quienes buscan trabajo encuentren opciones y que empleadores lleguen a personas disponibles.

Málaga Emplea propone un espacio común para publicar y consultar oportunidades, enviar y revisar postulaciones y dar seguimiento a sus estados. También contempla ofertas asociadas a servicios y categorías, así como calificaciones vinculadas a procesos de contratación.

## Objetivos

- Facilitar el acceso local a oportunidades laborales y de prestación de servicios.
- Permitir que personas y empresas publiquen y administren oportunidades.
- Organizar las postulaciones y el avance de sus estados.
- Ofrecer herramientas para mantener perfiles y consultar calificaciones relacionadas con contrataciones.

## Funcionalidades y módulos

| Módulo | Funcionalidades implementadas |
| --- | --- |
| **Portal de oportunidades** | Consulta y filtrado de ofertas disponibles; publicación y administración de ofertas; asociación con categorías y servicios; fechas, ubicación, tipo de contrato y estado. |
| **Postulaciones** | Envío y cancelación de postulaciones; consulta de postulaciones propias; revisión de candidatos por quien publicó; cambios de estado entre enviado, aceptado, rechazado y contratado. |
| **Perfiles y hojas de vida** | Registro y edición de perfiles personales y de empresa; gestión de hojas de vida; cambio de contraseña. |
| **Calificaciones** | Calificaciones entre las partes asociadas a una contratación y consulta de reputación. |
| **Administración** | Panel con módulos para usuarios, empresas, ofertas, categorías, servicios, hojas de vida, postulaciones, calificaciones y roles. |
| **Seguridad de cuentas** | Inicio de sesión para personas y empresas, registro diferenciado, recuperación de contraseña, control de cuentas activas y autorización por permisos. |

## Tecnologías

Las versiones indicadas corresponden a las restricciones de `composer.json` y a las versiones fijadas en los archivos de bloqueo del repositorio.

| Tecnología | Versión / uso |
| --- | --- |
| PHP | `^8.2` |
| Laravel Framework | `12.70.0` |
| MySQL | Conexión predeterminada del archivo `.env.example` |
| SQLite | Base de datos en memoria configurada para las pruebas |
| Blade | Plantillas del lado del servidor |
| Tailwind CSS | `4.3.3` |
| Vite | `7.3.6` |
| Alpine.js | `3.17.5` |
| Spatie Laravel Permission | `8.3.2` |
| Pest | `3.8.7` |
| PHPUnit | `11.5.56` |
| JavaScript y npm | Gestión de dependencias y compilación de recursos |

El frontend también incorpora Axios, FullCalendar, ApexCharts, Flatpickr y jsVectorMap.

### Identidad visual

La interfaz toma como referencia los colores del proyecto:

| Color | Código | Uso visual |
| --- | --- | --- |
| Gris oscuro | `#333333` | Texto y elementos principales |
| Azul | `#4DB6E8` | Acentos e interacción |
| Gris claro | `#F4F4F4` | Fondos y superficies |

## Arquitectura y organización

La aplicación sigue la estructura de Laravel y separa responsabilidades en capas:

- **Rutas** en `routes/web.php` y `routes/seguridad.php`.
- **Controladores** en `app/Http/Controllers`, que atienden las solicitudes web.
- **Form Requests** en `app/Http/Requests`, para validaciones de formularios.
- **Servicios** en `app/Services`, con reglas de negocio y coordinación de operaciones.
- **Repositorios** en `app/Repositories`, para el acceso y las consultas a datos.
- **Modelos** en `app/Models`, que representan las entidades persistidas.
- **Middleware** en `app/Http/Middleware`, para comprobar cuenta activa y permisos.
- **Vistas Blade** en `resources/views`; estilos y JavaScript fuente en `resources/css` y `resources/js`.
- **Migraciones y seeders** en `database/migrations` y `database/seeders`.

Las entidades principales incluyen usuarios, empresas, ofertas, postulaciones, hojas de vida, servicios, categorías y calificaciones. Spatie Laravel Permission gestiona roles y permisos. Vite compila los recursos del frontend.

## Roles, autenticación y permisos

El sistema contempla los roles **persona natural**, **empresa** y **administrador**. Las cuentas personales y de empresa se autentican mediante guards separados (`web` y `empresa`). El acceso requiere una cuenta activa.

Los permisos se asignan por módulo y acción, y se comprueban mediante middleware y las políticas de autorización de Laravel. La configuración incluye administración de roles y permisos; las capacidades de empresa pueden ajustarse desde la gestión de seguridad.

## Requisitos previos

- PHP `8.2` o superior y extensiones requeridas por Laravel.
- Composer.
- Node.js y npm.
- MySQL disponible para el entorno local y la base de datos creada.
- Git.

## Instalación y configuración

1. Clona el repositorio e ingresa en la carpeta del proyecto:

   ```bash
   git clone https://github.com/Juliana-2910/Proyecto_Malaga_Emplea.git
   cd Proyecto_Malaga_Emplea
   ```

2. Instala las dependencias PHP y crea el archivo de entorno:

   ```bash
   composer install
   cp .env.example .env
   ```

   En Windows PowerShell, usa `Copy-Item .env.example .env` en lugar de `cp`.

3. Crea una base de datos MySQL vacía, por ejemplo `proyecto_malaga_emplea`. Edita `.env` y configura al menos:

   ```dotenv
   APP_NAME="Málaga Emplea"
   APP_ENV=local
   APP_DEBUG=true
   APP_URL=http://localhost

   DB_CONNECTION=mysql
   DB_HOST=127.0.0.1
   DB_PORT=3306
   DB_DATABASE=proyecto_malaga_emplea
   DB_USERNAME=root
   DB_PASSWORD=
   ```

   Sustituye el usuario y la contraseña por los de tu instalación. No compartas el archivo `.env`.

4. Genera la clave de la aplicación:

   ```bash
   php artisan key:generate
   ```

5. Antes de cargar los datos iniciales, configura en `.env` un correo y una contraseña propios para la cuenta administradora. La configuración reconoce `SEGURIDAD_ADMIN_EMAIL` y `SEGURIDAD_ADMIN_PASSWORD` (y opcionalmente `SEGURIDAD_ADMIN_NAME` y `SEGURIDAD_ADMIN_APELLIDOS`). Luego ejecuta:

   ```bash
   php artisan migrate
   php artisan db:seed
   ```

   El seeder principal crea roles y permisos iniciales, la cuenta administradora, categorías y servicios.

6. Instala las dependencias JavaScript y compila los recursos:

   ```bash
   npm ci
   npm run build
   ```

## Ejecución

Para trabajar en desarrollo con servidor Laravel, cola y Vite:

```bash
composer run dev
```

El script deja los procesos activos en la terminal. Abre la dirección local que indique Laravel, normalmente [http://127.0.0.1:8000](http://127.0.0.1:8000).

También puedes iniciar las piezas por separado:

```bash
php artisan serve
npm run dev
```

## Pruebas automatizadas

El repositorio incluye pruebas de unidad y de funcionalidades con Pest y PHPUnit, configuradas para usar SQLite en memoria. Cubren el portal y los flujos de acceso de empresas, recuperación y cambio de contraseña.

Para ejecutarlas:

```bash
php artisan test
```

## Documentación del proyecto

### Documentación técnica

[Documentación técnica de Málaga Emplea](https://raw.githubusercontent.com/Juliana-2910/Proyecto_Malaga_Emplea/Desarrollo/documentacion/Documentacion%20Final%20Malaga%20Emplea.pdf) — Documento del proyecto que reúne el planteamiento del problema, objetivos, marcos de referencia y fases de desarrollo.

### Manual de usuario

[Manual de usuario de Málaga Emplea](https://raw.githubusercontent.com/Juliana-2910/Proyecto_Malaga_Emplea/Desarrollo/documentacion/Manual%20de%20Usuario%20Malaga%20Emplea.pdf) — Guía paso a paso para el uso de la plataforma por personas naturales, empresas y administradores.
## Recursos gráficos 

El repositorio incluye el logo y fondos de marca en `public/images/`. El logo de la portada se referencia con una ruta relativa al repositorio para que GitHub pueda mostrarlo. No se encontraron capturas de pantallas de la aplicación adecuadas para documentar aquí.

## Equipo de desarrollo

- **Edison Ruiz (yamid2918@gmail.com)**
- **Juliana Alvarez (juliana.loal29@gmail.com)**

Málaga Emplea es una iniciativa desarrollada por sus autores como proyecto formativo ADSO.

## Estado del proyecto

El repositorio contiene una aplicación Laravel funcional con módulos de oportunidades, postulaciones, perfiles y administración, además de pruebas automatizadas. El proyecto se presenta como iniciativa formativa en desarrollo; este README describe el código disponible y no implica despliegue en producción.
