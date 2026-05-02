
<center>

![logo UPT](./media/logo-upt.png)

**UNIVERSIDAD PRIVADA DE TACNA**

**FACULTAD DE INGENIERÍA**

**Escuela Profesional de Ingeniería de Sistemas**

**Proyecto *DBCanvas — Generador de Diagramas de Base de Datos***

Curso: *Base de Datos II*

Docente: *Mag. Patrick Cuadros Quiroga*

Integrantes:

***Zapana Murillo, Kiara Holly (2023077087)***

***Vargas Espinoza, Jefferson Alfonso (2023076820)***

**Tacna – Perú**

***2026***

</center>

<div style="page-break-after: always; visibility: hidden">\pagebreak</div>

| CONTROL DE VERSIONES | | | | | |
| :-: | :- | :- | :- | :- | :- |
| Versión | Hecha por | Revisada por | Aprobada por | Fecha | Motivo |
| 1.0 | KHZM / JAVE | | | Marzo 2026 | Versión Original basada en FD01 |
| 2.0 | KHZM / JAVE | | | Mayo 2026 | Incorporación de Roadmap con fechas de liberación, características por versión y estructura del GitHub Wiki |

<br><br><br><br><br>

**Sistema *DBCanvas — Database Diagram Generator***

**Documento de Visión**

**Versión *2.0***

<div style="page-break-after: always; visibility: hidden">\pagebreak</div>

## ÍNDICE GENERAL

1. Introducción
   - 1.1 Propósito
   - 1.2 Alcance
   - 1.3 Definiciones, Siglas y Abreviaturas
   - 1.4 Referencias
   - 1.5 Visión General

2. Posicionamiento
   - 2.1 Oportunidad de negocio
   - 2.2 Definición del problema

3. Descripción de los interesados y usuarios
   - 3.1 Resumen de los interesados
   - 3.2 Resumen de los usuarios
   - 3.3 Entorno de usuario
   - 3.4 Perfiles de los interesados
   - 3.5 Perfiles de los Usuarios
   - 3.6 Necesidades de los interesados y usuarios

4. Vista General del Producto
   - 4.1 Perspectiva del producto
   - 4.2 Resumen de capacidades
   - 4.3 Suposiciones y dependencias
   - 4.4 Costos y precios
   - 4.5 Licenciamiento e instalación

5. Características del producto

6. Restricciones

7. Rangos de calidad

8. Precedencia y Prioridad

9. Roadmap del Producto
   - 9.1 Versiones liberadas
   - 9.2 Versiones planificadas
   - 9.3 Cronograma visual

10. GitHub Wiki — Estructura y Contenido

11. Otros requerimientos del producto

CONCLUSIONES

RECOMENDACIONES

BIBLIOGRAFÍA

WEBGRAFÍA

<div style="page-break-after: always; visibility: hidden">\pagebreak</div>

**<u>Informe de Visión</u>**

## 1. Introducción

### 1.1 Propósito

El propósito del presente Documento de Visión es definir claramente las necesidades, características y objetivos del proyecto **DBCanvas — Generador de Diagramas de Base de Datos**. Este documento está orientado a alinear la comprensión del sistema entre los desarrolladores, el docente asesor y los usuarios finales, proporcionando una visión a alto nivel de los problemas que soluciona y de qué forma la herramienta agrega valor respecto a las alternativas del mercado. La versión 2.0 incorpora el Roadmap del producto con fechas de liberación concretas y la estructura del GitHub Wiki del repositorio.

### 1.2 Alcance

**DBCanvas** desarrollará una solución integral de tipo web y escritorio. El alcance incluye:

- Una **Web App** (React + Next.js) que interpreta SQL DDL y esquemas JSON en tiempo real sin backend para visualizar diagramas de entidad-relación (ERD), con persistencia en Supabase y colaboración en tiempo real.
- Una **App de Escritorio** (Electron + Go) capaz de crear conexiones directas a motores de base de datos como PostgreSQL, MySQL, SQLite y MongoDB para inferir su esquema en tiempo real y mostrar el ERD directamente desde la base de datos de producción.

El alcance **excluye** la modificación o diseño visual bidireccional (actualización de la BD a partir de cambios gráficos del diagrama o Forward Engineering) y servicios de alojamiento en nube de bases de datos del usuario.

### 1.3 Definiciones, Siglas y Abreviaturas

- **ERD:** Diagrama Entidad-Relación. Representación abstracta del esquema conceptual de bases de datos.
- **SQL DDL:** Data Definition Language, instrucciones SQL usadas para definir estructuras de datos (CREATE, ALTER).
- **SPA:** Single Page Application (Aplicación de Página Única).
- **Monorepo:** Repositorio único de control de versiones que almacena el código de múltiples proyectos o paquetes.
- **IPC:** Inter-Process Communication.
- **CI/CD:** Integración Continua y Despliegue Continuo.
- **IaC:** Infrastructure as Code — definición de infraestructura mediante archivos de código versionables.
- **BaaS:** Backend as a Service — plataforma que provee servicios de backend (autenticación, base de datos, storage) sin gestión de servidores.
- **Roadmap:** Hoja de ruta del producto con versiones, fechas de liberación y características planificadas.

### 1.4 Referencias

- *FD01 v1.1 — Informe de Factibilidad de DBCanvas*
- *FD03 v1.0 — Especificación de Requerimientos de DBCanvas*
- *FD04 v1.0 — Arquitectura de Software de DBCanvas*
- Documentación oficial de Mermaid.js
- Estándar de desarrollo web React/Next.js/Go
- [GitHub Wiki del repositorio](https://github.com/UPT-FAING-EPIS/proyecto-si783-2026-i-u1-generador-de-diagramas-de-base/wiki)

### 1.5 Visión General

El documento comienza con el análisis y posicionamiento, identificando la oportunidad para un generador de esquemas automático sin envío de datos al exterior. A continuación describe detalladamente los tipos de usuarios y sus necesidades. Luego resume las capacidades y características centrales que hacen que el producto sea innovador, estableciendo las restricciones, prioridades y requisitos legales. Finaliza con el **Roadmap completo** del producto con fechas de liberación por versión y la **estructura del GitHub Wiki** que documenta el proyecto públicamente.

<div style="page-break-after: always; visibility: hidden">\pagebreak</div>

## 2. Posicionamiento

### 2.1 Oportunidad de negocio

Actualmente crear diagramas ERD es una labor fragmentada. Las herramientas potentes que se conectan directamente a bases de datos y permiten visualizar sus relaciones son corporativas, muy costosas y extremadamente pesadas, orientadas fundamentalmente a Database Administrators. Por el contrario, las herramientas web ligeras carecen de capacidades de conectividad en tiempo real o en su defecto obligan al usuario a cargar sus esquemas privados de bases de datos a servidores de terceros, lo cual representa una brecha de seguridad.

La oportunidad radica en proveer una herramienta "Zero Config" local, ligera y de código abierto que reduzca de minutos a segundos el levantamiento de documentación base en el ciclo de desarrollo.

### 2.2 Definición del problema

| El problema de | la documentación de esquemas y diagramas ERD de bases de datos de forma tradicional (inaccesible, desactualizada o que compromete la privacidad). |
| :--- | :--- |
| **Afecta a** | Desarrolladores de software, arquitectos, estudiantes e ingenieros de datos. |
| **El impacto de este problema es** | Dificulta el _onboarding_ de nuevos desarrolladores en los proyectos (añade deuda técnica), obliga a usar software comercial de cientos de dólares, o exponer esquemas privados en herramientas web de terceros. |
| **Una solución exitosa sería** | Una herramienta única, instalable o usable vía web, que opere 100% de manera local, extraiga eficientemente los diagramas y no interfiera con datos sensibles. |

<div style="page-break-after: always; visibility: hidden">\pagebreak</div>

## 3. Descripción de los interesados y usuarios

### 3.1 Resumen de los interesados

| Nombre | Descripción | Responsabilidades |
| :--- | :--- | :--- |
| **Equipo de Desarrollo** | Kiara Zapana y Jefferson Vargas | Desarrollar, integrar el backend Go con el frontend React/Electron, gestionar la infraestructura Terraform y mantener el GitHub Wiki actualizado. |
| **Docente Asesor** | Mag. Patrick Cuadros Quiroga | Validar la arquitectura, garantizar el seguimiento metodológico del proyecto y asegurar la calidad técnica en la entrega. |
| **Comunidad Open Source** | Potenciales contribuidores externos | Extender conectores, parsers y características después del release v1.0 bajo licencia MIT. |

### 3.2 Resumen de los usuarios

| Nombre | Descripción |
| :--- | :--- |
| **Desarrollador de Software** | Persona que implementa código y necesita conocer qué forma tiene la base de datos para crear consultas efectivas. |
| **Arquitecto de Software** | Responsable de analizar la estructura de los datos del sistema para plantear ampliaciones y diseñar la evolución del producto. |
| **Estudiantes / Docentes** | Integrantes del entorno educativo que utilicen la herramienta para agilizar la comprensión de bases de datos. |

### 3.3 Entorno de usuario

El usuario no requiere infraestructura en nube. Puede acceder de dos formas directas desde cualquier ambiente doméstico u oficina corporativa:

- **Navegador web:** Accediendo a la Web App desplegada en Vercel para renderizado al vuelo de scripts SQL y diagramas guardados en la nube.
- **Entorno Nativo:** Instalando la app en escritorio bajo Windows 10+, macOS 11+, o Ubuntu 20.04+ para conexión directa a bases de datos de producción con privacidad total.

### 3.4 Perfiles de los interesados

- **Desarrolladores/Propietarios (KIARA/JEFFERSON):** Estudiantes universitarios de la UPT enfocados en lograr un producto funcional y optimizado que satisfaga los hitos del curso Base de Datos II. Ambos tienen experiencia en desarrollo web moderno (React, TypeScript) y están aprendiendo Go y Electron durante el transcurso del proyecto.

- **Docente Asesor (Patrick Cuadros Quiroga):** Evaluador técnico con criterios de calidad definidos en rúbrica. Valora la completitud de la documentación, el uso correcto de herramientas de CI/CD, análisis de seguridad (SonarCloud, Snyk), gestión del repositorio (GitHub Projects, Wiki, Releases) e infraestructura como código (Terraform).

### 3.5 Perfiles de los Usuarios

- **Perfil Técnico Medio/Alto:** Entusiasta o profesional informático que conoce de la interacción básica de bases de datos, que no tiene tiempo o presupuesto para grandes infraestructuras. Considera vital la privacidad de su esquema local y requiere fluidez en la exportación (SVG/PNG/Mermaid) para insertarlo en sus READMEs y documentación técnica.

### 3.6 Necesidades de los interesados y usuarios

| Necesidad | Prioridad | Solución Actual | Solución Propuesta (DBCanvas) |
| :--- | :---: | :--- | :--- |
| Conexión sencilla a BD de producción | Alta | Descargar clientes pesados como DataGrip o PGAdmin | Backend Go embebido con interfaz minimalista, sin instalación de runtimes adicionales. |
| Interpretar sintaxis SQL a la vista | Alta | dbdiagram.io (riesgo de nube pública) | Parser en cliente en tiempo real que convierte DDL a diagrama ERD local. |
| Exportar diagramas para documentación | Alta | Capturas de pantalla o reportes propietarios | Exportación a SVG, PNG, `.mmd` y SQL DDL formateado con un clic. |
| Colaborar en diagramas en equipo | Media | Compartir imágenes por correo | Colaboración en tiempo real con cursores, historial de versiones y link público. |
| Reproducir el entorno de despliegue | Media | Configuración manual en panel de Vercel | `terraform apply` desde `infra/terraform/` recrea el entorno completo. |

<div style="page-break-after: always; visibility: hidden">\pagebreak</div>

## 4. Vista General del Producto

### 4.1 Perspectiva del producto

DBCanvas es un sistema diseñado localmente como un componente desacoplado e independiente de cualquier servicio cloud, basado en una arquitectura monorepo. Desde la interfaz gráfica en React/Next.js o Electron, el usuario provee sus credenciales o su script; en caso de credenciales, el backend en Go (corriendo invisiblemente en localhost o en background con Electron) se ocupa de obtener internamente el `schema_information` para ser renderizado sin un intermediario o red exterior de servidor.

### 4.2 Resumen de capacidades

| Capacidad | Descripción |
| :--- | :--- |
| **Conectividad Múltiple** | Se conecta directamente vía Go-Drivers a PostgreSQL, MySQL, SQLite y MongoDB para inferir esquemas en tiempo real. |
| **Parser a memoria (Client-side)** | Ejecución TypeScript pura en Web App para analizar DDL y JSON Schema en vivo (debounce de 300ms). |
| **Renderizado e Interacción** | Diagrama ERD visual interactivo con Mermaid.js, capacidades de zoom, paneo y selección de entidades. |
| **Exportación Un Clic** | Salida a PNG, SVG, sentencias formateadas SQL o código Mermaid `.mmd`. |
| **Colaboración en Tiempo Real** | Cursores colaborativos, sync de posición de nodos y control de versiones de diagramas con historial. |
| **Infraestructura Reproducible** | Despliegue en Vercel gestionado con Terraform; `terraform apply` desde `infra/terraform/`. |

### 4.3 Suposiciones y dependencias

- **Suposición 1:** El usuario posee permisos de red y acceso a las credenciales válidas de la base de datos a la cual quiere conectarse.
- **Suposición 2:** Si el usuario utiliza MongoDB, sus colecciones poseen un grado razonable de homogeneidad para que el algoritmo de inferencia probabilística extraiga un esquema significativo.
- **Suposición 3:** Los tiers gratuitos de Vercel y Supabase se mantienen disponibles durante el ciclo de vida académico del proyecto. En caso de cambio, la infraestructura Terraform facilita la migración a otro proveedor.
- **Dependencia:** El producto requerirá de versiones modernas de navegadores web que soporten ES Modules; así como un hardware mínimo (512 MB RAM en Web y ~200 MB en Desktop).

### 4.4 Costos y precios

DBCanvas mantiene una filosofía libre y sin dependencias comerciales. Su adquisición, distribución y operación por parte del usuario final es completamente **gratuita ($0)**. Su viabilidad financiera radica en el ahorro de horas/hombre frente a opciones de costo mensual en dólares (ver análisis completo en FD01 v1.1, sección 4.2.5).

### 4.5 Licenciamiento e instalación

El producto se liberará a través del repositorio público bajo licencia **MIT**. La instalación de su App de Escritorio se proporcionará con instaladores precompilados: `.exe` para Windows, `.dmg` para macOS y `.AppImage` para Linux, sin que el usuario esté obligado a instalar Go ni Node.js en su sistema operativo. La Web App estará disponible en la URL de Vercel generada por `terraform output web_app_url`.

<div style="page-break-after: always; visibility: hidden">\pagebreak</div>

## 5. Características del producto

1. **Auto-descubrimiento en tiempo real:**
   Lectura de *Information Schema* para bases SQL y de análisis de muestreo de documentos (*Aggregations*) en MongoDB para generar representaciones visuales automáticas. Diseño asíncrono que garantiza UI Response continua. En milisegundos se pueden visualizar cientos de tablas.

2. **Interpretador DDL Offline (Browser):**
   El usuario puede pegar un volcado de miles de líneas usando sentencias complejas de CREATE TABLE. El monorepo analiza los AST (Abstract Syntax Trees) garantizando la privacidad de los datos bajo el paradigma *Client-Side Execution*.

3. **Selector modular y plantillas visuales:**
   Posibilita filtrar interactivamente qué tablas o relaciones proyectar con el componente `TableSelector`, así como la aplicación de plantillas de estilo para los reportes del usuario.

4. **Colaboración en tiempo real:**
   Cursores colaborativos mediante Supabase Presence, sync de posición de nodos con Supabase Broadcast, invitación de colaboradores por email y link público de solo lectura.

5. **Control de versiones de diagramas:**
   Historial completo de cambios, restauración a versión anterior y comparación visual entre versiones desde el panel lateral.

6. **Onboarding interactivo:**
   Tour guiado la primera vez que el usuario abre el editor, con pasos destacados de los componentes principales mediante tooltips animados con Framer Motion.

7. **Dark/Light mode:**
   Soporte completo de tema oscuro y claro con `next-themes`, persistido en las preferencias del usuario.

8. **Infraestructura como Código:**
   El despliegue en Vercel está completamente definido en `infra/terraform/`, versionado en el repositorio y ejecutable de forma reproducible por cualquier miembro del equipo.

<div style="page-break-after: always; visibility: hidden">\pagebreak</div>

## 6. Restricciones

- **Restricción Operativa (Scope):** Por las limitantes de estimación de esfuerzo en 30 días con dos personas, los conectores directos cubren PostgreSQL, MySQL, SQLite y MongoDB. Oracle, Cassandra y SQL Server quedan para versiones futuras.
- **Restricción de Flujo de Tareas:** El producto funciona de manera unidireccional Data → Diagrama. No permite acciones estructurales en el camino contrario (Forward Engineering).
- **Restricciones de Hardware/Compatibilidad:** El renderizado de Mermaid.js con más de 500 tablas simultáneas puede experimentar caídas de FPS en equipos con CPU/RAM limitados.
- **Restricción de Infraestructura:** El tier gratuito de Vercel tiene un límite de 100 GB de bandwidth mensual y el de Supabase de 500 MB de almacenamiento. Para proyectos con alto tráfico se requiere migrar al tier Pro (ver análisis en FD01 v1.1, sección 4.2.5).

<div style="page-break-after: always; visibility: hidden">\pagebreak</div>

## 7. Rangos de Calidad

- **Desempeño y velocidad de respuesta:** El sistema web y desktop tiene una latencia esperada de *debounce* de ~300 a 500 ms al parsear manualmente.
- **Fiabilidad en Parser TypeScript:** Se garantiza tolerancia de variantes de código DDL (PK Inline vs Constraint). Ninguna falla en el SQL debe hacer *crashear* la aplicación; debe emitir errores controlados visualmente.
- **Seguridad en Integridad de Credenciales:** Inexistencia de rastros de texto plano en los Logs para las claves de bases de datos de producción; el local storage retiene explícitamente solo parámetros `host` y `database name`.
- **Calidad de código:** SonarCloud Quality Gate debe pasar en cada merge a `main` (cobertura ≥ 70%, 0 vulnerabilidades críticas). Snyk no debe reportar dependencias con CVE crítico sin mitigación documentada.

<div style="page-break-after: always; visibility: hidden">\pagebreak</div>

## 8. Precedencia y Prioridad

El desarrollo atiende directamente a 4 Milestones críticos con dependencia secuencial técnica:

- **Prioridad 1 (Base - v0.1):** Despliegue del Monorepo con Turborepo, pnpm, CI/CD y Actions — esqueleto de intercambio técnico.
- **Prioridad 2 (Backend Core - v0.2):** Habilitar los Drivers en Go (endpoints, algoritmos de inferencia para MongoDB, SQL) posibilitando que el backend opere autónomamente.
- **Prioridad 3 (Web View - v0.3):** Consumo del API, Monaco Editor, Parser de AST en TypeScript de los DDL. En este punto la Web App es 100% utilitaria.
- **Prioridad 4 (Runtime Nativo - v1.0):** Motor frontend + motor Go empaquetados en Electron, compilado a binarios nativos.

<div style="page-break-after: always; visibility: hidden">\pagebreak</div>

## 9. Roadmap del Producto

El roadmap define las versiones del producto, sus fechas de liberación y las características principales entregadas o planificadas en cada una.

### 9.1 Versiones Liberadas

#### v0.1 — Fundación del Monorepo
**Fecha de liberación:** 1 de Abril de 2026
**Estado:** ✅ Liberada

Características principales:
- Setup del monorepo con `pnpm workspaces` y `Turborepo`
- Packages compartidos `@dbcanvas/ui` y `@dbcanvas/parsers`
- Pipeline CI/CD en GitHub Actions con análisis Snyk
- Schema de base de datos con Drizzle ORM + Supabase
- Autenticación: Registro de usuario
- Autenticación: Login y gestión de sesión
- CRUD de proyectos
- Parser SQL DDL → SchemaModel para PostgreSQL y MySQL
- Parser T-SQL y MySQL adicional

#### v0.2 — Motor de Exportación
**Fecha de liberación:** 15 de Abril de 2026
**Estado:** ✅ Liberada

Características principales:
- Exportación del diagrama como **PNG y SVG**
- Exportación del diagrama como **Mermaid `.mmd`** al portapapeles
- Refinamiento del editor Monaco con syntax highlighting SQL
- Mejoras de rendimiento en el renderer Mermaid

#### v0.3 — Colaboración y Control de Versiones
**Fecha de liberación:** 25 de Abril de 2026
**Estado:** ✅ Liberada

Características principales:
- **Invitación de colaboradores** al proyecto por email
- **Cursores colaborativos** en tiempo real con Supabase Presence
- **Sync realtime** de posición de nodos con Supabase Broadcast
- **Control de versiones:** commit de diagrama con mensaje
- **Panel de historial** de versiones con lista de commits
- **Restauración** a versión anterior del diagrama
- **Comparación visual** entre dos versiones
- **Link público de solo lectura** del diagrama
- **Command Palette** (Ctrl+K) con búsqueda de acciones
- Tests E2E con Playwright (2/3 passing en CI)

#### v0.4 — UI/UX Polish
**Fecha de liberación:** 2 de Mayo de 2026
**Estado:** ✅ Liberada

Características principales:
- **Dashboard** mejorado con grid de proyectos y estadísticas
- **Dark / Light mode** con `next-themes`, persistido en preferencias
- **Toolbar del editor** con tooltips shadcn/ui
- **Responsive tablet layout** con toggle del panel de editor
- **Onboarding tour** interactivo la primera vez en el editor
- **Animaciones y micro-interacciones** con Framer Motion
- **Rediseño UI Login y Register** unificados con nuevo design system
- **Rediseño landing page** moderno con grid de fondo y resplandor
- Integración de SonarCloud Quality Gate en el workflow de CI

***

### 9.2 Versiones Planificadas

#### v0.5 — Conectores Desktop (Backend Go)
**Fecha de liberación planificada:** 20 de Mayo de 2026
**Estado:** 🔄 En planificación

Características principales planificadas:
- Conector directo a **PostgreSQL** mediante `lib/pq`
- Conector directo a **MySQL / MariaDB** mediante `go-sql-driver/mysql`
- Conector directo a **SQLite** mediante `go-sqlite3` con soporte de `PRAGMA`
- Conector directo a **MongoDB** con inferencia por sampling (`$sample` 100 docs)
- API REST Go: endpoints `/connect`, `/schemas`, `/tables`, `/generate`, `/disconnect`
- Formulario de conexión visual con validación en tiempo real y "Test Connection"
- Pantalla de selección visual de tablas (componente `TableSelector`)

#### v1.0 — Desktop App + Release Final
**Fecha de liberación planificada:** 31 de Mayo de 2026
**Estado:** 🔄 En planificación

Características principales planificadas:
- **Desktop App Electron** con spawn del backend Go como proceso hijo
- Flujo completo: Conectar → Seleccionar Tablas → Generar Diagrama → Exportar
- Empaquetado del binary Go para Windows, macOS y Linux dentro del installer
- Instaladores nativos: `.exe` (Windows), `.dmg` (macOS), `.AppImage` (Linux)
- **GitHub Release** con los 3 instaladores como assets descargables
- **GitHub Package** del componente `@dbcanvas/parsers` publicado en el registry
- Infraestructura de producción finalizada con Terraform (`terraform apply`)
- README completo con procedimientos de instalación, parámetros y despliegue

***

### 9.3 Cronograma Visual

```

MARZO 2026         ABRIL 2026              MAYO 2026
|                  |                       |
v0.1 ─────────────► v0.2 ────► v0.3 ─────► v0.4 ──► v0.5 ──────────► v1.0
01/04              15/04       25/04        02/05     20/05            31/05
│                  │           │            │         │                │
│ Monorepo         │ Export    │ Colab.     │ UI/UX   │ Conectores     │ Desktop
│ Auth             │ PNG/SVG   │ RT Cursors │ Polish  │ Go (PG/MySQL/  │ Electron
│ CRUD             │ Mermaid   │ Versioning │ Dark    │ SQLite/Mongo)  │ Installers
│ Parsers DDL      │           │ Cmd Palette│ Mode    │ REST API Go    │ Releases
│ CI/CD + Snyk     │           │ E2E Tests  │ Anim.   │               │ Packages

```

***

### 9.4 Backlog de Características Futuras (post v1.0)

Las siguientes características han sido identificadas pero quedan fuera del alcance académico de la Unidad 1. Podrán ser implementadas por la comunidad open source:

| Característica | Versión tentativa | Descripción |
| :-- | :--: | :-- |
| Conector Oracle Database | v1.1 | Via `godror` driver, lectura de `ALL_TAB_COLUMNS` y `ALL_CONSTRAINTS` |
| Conector SQL Server | v1.1 | Via `go-mssqldb`, lectura de `INFORMATION_SCHEMA` de SQL Server |
| Conector Cassandra (CQL) | v1.2 | Via driver oficial de DataStax para Go |
| Soporte multi-idioma (i18n) | v1.2 | Internacionalización en inglés, español y portugués |
| Exportación a dbml | v1.3 | Formato nativo de dbdiagram.io para interoperabilidad |
| Diagrama de clases UML | v1.3 | Además de ERD, renderizar diagramas de clases desde el SchemaModel |
| Plugin VS Code | v2.0 | Extensión para generar diagramas ERD directamente desde el IDE |
| CLI standalone | v2.0 | `dbcanvas generate --dsn postgres://...` sin interfaz gráfica |

<div style="page-break-after: always; visibility: hidden">\pagebreak</div>

## 10. GitHub Wiki — Estructura y Contenido

El GitHub Wiki del repositorio ([enlace al Wiki](https://github.com/UPT-FAING-EPIS/proyecto-si783-2026-i-u1-generador-de-diagramas-de-base/wiki)) documenta el proyecto de forma pública y accesible para contribuidores externos y evaluadores. A continuación se detalla la estructura de páginas que debe existir:

### 10.1 Estructura de páginas del Wiki

```

📚 DBCanvas Wiki
├── 🏠 Home
│   ├── Descripción general del proyecto
│   ├── Badge de estado del CI (GitHub Actions)
│   ├── Badge de SonarCloud Quality Gate
│   └── Links rápidos a todas las secciones
│
├── 🚀 Inicio Rápido
│   ├── Prerrequisitos (Node 20 LTS, pnpm, Go 1.22)
│   ├── Clonar el repositorio
│   ├── pnpm install
│   ├── pnpm dev (levantar todos los servicios)
│   └── Abrir http://localhost:3000
│
├── 🏗️ Arquitectura
│   ├── Diagrama del monorepo (Mermaid)
│   ├── Pipeline de transformación: Entrada → SchemaModel → Diagrama
│   ├── Paquetes compartidos (@dbcanvas/ui, @dbcanvas/parsers)
│   └── Comunicación Go ↔ Electron (IPC)
│
├── 📦 Instalación
│   ├── Web App (acceso directo a Vercel)
│   ├── Desktop App — Windows (.exe)
│   ├── Desktop App — macOS (.dmg)
│   └── Desktop App — Linux (.AppImage)
│
├── 🗺️ Roadmap
│   ├── Versiones liberadas (v0.1 → v0.4)
│   ├── Versiones planificadas (v0.5, v1.0)
│   ├── Backlog de características futuras (post v1.0)
│   └── Cronograma visual por milestone
│
├── 🤝 Contribuir
│   ├── Fork + clone
│   ├── Convención de commits (Conventional Commits)
│   ├── Cómo agregar un nuevo conector Go
│   ├── Cómo agregar un nuevo parser TypeScript
│   └── Pull Request checklist
│
├── 🔌 API Reference
│   ├── POST /connect
│   ├── GET /schemas
│   ├── GET /tables
│   ├── POST /generate
│   └── DELETE /disconnect
│
├── 🧪 Testing
│   ├── Tests unitarios con Vitest
│   ├── Tests E2E con Playwright
│   └── Ejecutar el suite completo
│
├── 🔒 Seguridad
│   ├── Análisis con SonarCloud
│   ├── Análisis de dependencias con Snyk
│   └── Política de reporte de vulnerabilidades
│
└── ☁️ Infraestructura (Terraform)
├── Requisitos (Terraform >= 1.5, token de Vercel)
├── terraform init / plan / apply
├── Variables requeridas (terraform.tfvars)
└── Outputs (URL de producción)

```

### 10.2 Página de inicio del Wiki (Home)

La página `Home` del Wiki debe contener como mínimo:

```markdown
# DBCanvas — Generador de Diagramas de Base de Datos

[
[
[

DBCanvas es una herramienta open source que genera diagramas ERD
automáticamente a partir de conexiones reales a bases de datos,
SQL DDL y JSON Schema.

## Links rápidos
- [Inicio Rápido](./Inicio-Rápido)
- [Arquitectura](./Arquitectura)
- [Roadmap](./Roadmap)
- [API Reference](./API-Reference)
- [Infraestructura Terraform](./Infraestructura-Terraform)
- [Web App en producción](https://dbcanvas.vercel.app)
```


### 10.3 Página de Roadmap del Wiki

La página `Roadmap` del Wiki debe replicar la sección 9 de este documento en formato simplificado con tablas y badges de estado, permitiendo a visitantes del repositorio conocer el estado actual del proyecto sin leer el FD02 completo.

<div style="page-break-after: always; visibility: hidden">
</div>

## 11. Otros requerimientos del producto

**a) Estándares Legales**
Se prioriza el cumplimiento del GDPR y la **Ley N° 29733 de Protección de Datos Personales del Perú**. Dado el manejo de información de arquitecturas potencialmente patentadas, la herramienta garantiza que de forma física o en caché persistente no sale nada de lo evaluado y renderizado desde el software DBCanvas fuera del ordenador local (versión Desktop). La versión Web almacena únicamente metadatos del diagrama (código Mermaid, SchemaModel JSON) en Supabase, nunca datos de las tablas del usuario.

**b) Estándares de comunicación**
Se utilizarán contratos API JSON rígidos con interfaces bien documentadas (`docs/api-contract.md`) para el intercambio entre las peticiones TypeScript cliente y respuesta JSON del binario Go, con manejo estándar de códigos de status HTTP REST (200, 400, 500).

**c) Estándares de calidad y seguridad**
El desarrollo se acompaña de políticas de testing exhaustivo usando `Vitest` (pruebas unitarias de las transformaciones de código texto al parser Mermaid ERD) y de E2E a nivel visual (flujos correctos) usando `Playwright`. SonarCloud verifica la calidad de código en cada push y Snyk analiza las dependencias en busca de vulnerabilidades conocidas (CVEs).

**d) Estándares de infraestructura**
Toda la infraestructura de producción (Vercel, Supabase) está definida como código Terraform en `infra/terraform/` y versionada en el repositorio. No se permiten cambios manuales en los paneles de Vercel o Supabase; todos los cambios de infraestructura deben pasar por `terraform apply` previo `terraform plan` ejecutado en CI.

<div style="page-break-after: always; visibility: hidden">
</div>

**CONCLUSIONES**

El sistema integral de generación de diagramas **DBCanvas** ofrece a los usuarios una alternativa que conjuga dos factores escasos en este ámbito: flexibilidad en origen (texto SQL o conexión viva local) con confidencialidad absoluta mediante ejecución autónoma del navegador o escritorio. Basado en su posicionamiento claro como software educativo y herramienta pragmática con arquitecturas punteras (Monorepo Go, Electron, React+Next.js), el proyecto evidencia modernidad y soluciona eficazmente una dependencia constante hacia herramientas corporativas masivas.

El **Roadmap detallado con fechas de liberación** (v0.1 el 01/04/2026 hasta v1.0 el 31/05/2026) y la **estructura del GitHub Wiki** con 10 secciones documentadas garantizan transparencia total sobre el estado y la proyección del producto, facilitando la evaluación por parte del docente asesor y la contribución por parte de la comunidad open source.

<div style="page-break-after: always; visibility: hidden">
</div>

**RECOMENDACIONES**

1. Mantener el **GitHub Wiki actualizado** con cada release, actualizando el badge de estado del CI y los links a los instaladores descargables.
2. Mantener un control de la compatibilidad frente a las dependencias de **Mermaid.js**, dado que es el núcleo visual del proyecto; fijar sus versiones en el `package.json`.
3. Seguir las recomendaciones metodológicas del avance por Milestones como prioridad para no interrumpir el testeo continuo del Backend (Go) antes de integrar Electron.
4. Para implementaciones futuras del backlog post v1.0, documentar en el Wiki una guía de extensión de conectores para que la comunidad pueda contribuir nativamente.
5. Ejecutar **`terraform plan`** antes de cualquier cambio de infraestructura y revisarlo en el PR correspondiente, manteniendo el estado de Terraform sincronizado con la realidad de producción.

<div style="page-break-after: always; visibility: hidden">
</div>

**BIBLIOGRAFÍA**

- Cuadros Quiroga, Patrick. (2026). *Material del Curso de Base de Datos II*. Universidad Privada de Tacna.
- Documento: *FD01 v1.1 — Informe de Factibilidad DBCanvas*. Zapana, K. \& Vargas, J. (Mayo 2026).
- HashiCorp. (2026). *Terraform Documentation — Vercel Provider*. HashiCorp Developer.

<div style="page-break-after: always; visibility: hidden">
</div>

**WEBGRAFÍA**

- Go Standard Library Documentation. (2026). "net/http". *The Go Programming Language*. [Online]. https://pkg.go.dev/net/http
- Electron JS. (2026). "Building a Cross Platform Desktop App". *Electron*. [Online]. https://www.electronjs.org/docs
- React. (2026). "Official Documentation React". *React*. [Online]. https://react.dev
- Mermaid. (2026). "Entity Relationship Diagrams". *Mermaid.js*. [Online]. https://mermaid.js.org/syntax/entityRelationshipDiagram.html
- Vercel. (2026). "Vercel Terraform Provider". *Vercel Docs*. [Online]. https://registry.terraform.io/providers/vercel/vercel/latest/docs
- Supabase. (2026). "Supabase Documentation". *Supabase*. [Online]. https://supabase.com/docs

<div style="page-break-after: always; visibility: hidden">
</div>

```


