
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

***

Sistema *DBCanvas — Database Diagram Generator*

Informe de Especificación de Requerimientos

Versión *2.0*

| CONTROL DE VERSIONES | | | | | |
| :-: | :- | :- | :- | :- | :- |
| Versión | Hecha por | Revisada por | Aprobada por | Fecha | Motivo |
| 1.0 | KHZM / JAVE | | | Abril 2026 | Versión Original |
| 2.0 | KHZM / JAVE | | | Mayo 2026 | Incorporación de historias de usuario (Como/Quiero/Para), criterios de aceptación Gherkin (DADO/CUANDO/ENTONCES) y diagramas de secuencia por módulo |

***

## ÍNDICE GENERAL

1. Introducción
   - 1.1 Propósito
   - 1.2 Alcance
   - 1.3 Definiciones, Siglas y Abreviaturas
   - 1.4 Referencias
2. Descripción General
   - 2.1 Perspectiva del Producto
   - 2.2 Funciones del Producto
   - 2.3 Características de los Usuarios
   - 2.4 Restricciones
3. Historias de Usuario
   - 3.1 Módulo de Autenticación
   - 3.2 Módulo Core — Generación de Diagramas
   - 3.3 Módulo de Exportación
   - 3.4 Módulo de Colaboración
   - 3.5 Módulo de Control de Versiones
   - 3.6 Módulo Desktop — Conectores
4. Criterios de Aceptación y Escenarios Gherkin
   - 4.1 Módulo de Autenticación
   - 4.2 Módulo Core — Generación de Diagramas
   - 4.3 Módulo de Exportación
   - 4.4 Módulo de Colaboración
   - 4.5 Módulo de Control de Versiones
   - 4.6 Módulo Desktop — Conectores
5. Diagramas de Secuencia
   - 5.1 Registro e Inicio de Sesión
   - 5.2 Generación de Diagrama desde SQL DDL
   - 5.3 Generación de Diagrama desde Conexión Directa (Desktop)
   - 5.4 Exportación de Diagrama
   - 5.5 Colaboración en Tiempo Real
   - 5.6 Control de Versiones del Diagrama
6. Requerimientos Específicos
   - 6.1 Requisitos Funcionales
   - 6.2 Requisitos No Funcionales
   - 6.3 Requisitos de Interfaces
   - 6.4 Modelo Lógico de Datos

***

## 1. Introducción

### 1.1 Propósito

El presente documento describe los requisitos funcionales y no funcionales del sistema **DBCanvas — Generador de Diagramas de Base de Datos**. Su objetivo es servir como contrato funcional entre los desarrolladores y los interesados, especificando el comportamiento exacto del software mediante historias de usuario en formato **"Como… Quiero… Para…"**, criterios de aceptación y escenarios de prueba en formato **Gherkin (DADO… CUANDO… ENTONCES…)**, y diagramas de secuencia por cada flujo principal del sistema.

### 1.2 Alcance

DBCanvas es un **generador de diagramas de base de datos**. No es un gestor de bases de datos, no modifica esquemas, no ejecuta queries sobre los datos del usuario. Su única función es:

1. **Recibir un esquema** (vía texto DDL, archivo JSON, o conexión directa a una BD).
2. **Convertirlo a un modelo intermedio universal** (`SchemaModel`).
3. **Renderizar un diagrama visual** (ERD).
4. **Exportar el resultado** (PNG, SVG, Mermaid `.mmd`).

### 1.3 Definiciones, Siglas y Abreviaturas

- **ERD:** Diagrama Entidad-Relación.
- **SQL DDL:** Data Definition Language — instrucciones para definir estructuras (`CREATE TABLE`, `ALTER TABLE`).
- **SchemaModel:** Modelo intermedio universal que representa entidades y relaciones de cualquier tipo de base de datos.
- **Gherkin:** Lenguaje de especificación de comportamiento (BDD) con las palabras clave DADO, CUANDO, ENTONCES.
- **BDD:** Behavior Driven Development — desarrollo guiado por comportamiento.
- **Historia de Usuario:** Descripción informal de una funcionalidad desde la perspectiva del usuario final.
- **SPA:** Single Page Application.
- **Monorepo:** Repositorio único que almacena múltiples proyectos o paquetes.
- **Debounce:** Técnica de optimización que retrasa la ejecución de una función hasta que el usuario deja de escribir.

### 1.4 Referencias

- FD01 v1.1 — Informe de Factibilidad de DBCanvas
- FD02 v2.0 — Documento de Visión de DBCanvas
- FD04 v1.0 — Arquitectura de Software de DBCanvas
- Issues del repositorio GitHub: #1–#40

***

## 2. Descripción General

### 2.1 Perspectiva del Producto

DBCanvas opera como un **pipeline de transformación de datos unidireccional**:

```

[Fuente de entrada] → [SchemaModel] → [Generador Mermaid] → [Diagrama Visual]

```

El sistema **solo lee** la estructura de la base de datos. Nunca modifica, inserta ni elimina datos en la base de datos del usuario.

### 2.2 Funciones del Producto

A alto nivel, el software permite:

1. **Parsear texto estructurado** (SQL DDL, JSON Schema) y convertirlo en un `SchemaModel`.
2. **Conectarse a bases de datos reales** (solo lectura) para extraer su estructura automáticamente.
3. **Renderizar diagramas ERD** en tiempo real usando Mermaid.js.
4. **Exportar el diagrama** a PNG, SVG, `.mmd` y SQL DDL formateado.
5. **Guardar y compartir diagramas** en la nube (Web App).
6. **Colaborar en tiempo real** con múltiples usuarios sobre el mismo diagrama.
7. **Gestionar versiones** del diagrama con historial, restauración y comparación.

### 2.3 Características de los Usuarios

| Tipo de Usuario | Necesidad Principal | Superficie |
| :-- | :-- | :-- |
| **Desarrollador de software** | Visualizar rápidamente el esquema de su BD sin instalar herramientas pesadas | Desktop |
| **Estudiante de BD** | Pegar un `CREATE TABLE` y obtener el diagrama ERD al instante | Web |
| **Arquitecto de software** | Generar diagramas actualizados de BD complejas para revisiones | Desktop / Web |
| **Docente** | Usar la herramienta como material didáctico para enseñar modelado | Web |

### 2.4 Restricciones

- El sistema **solo lee** la estructura de la base de datos. No realiza operaciones de escritura.
- El parser SQL DDL cubre las variantes más frecuentes de `CREATE TABLE`. Dialectos muy exóticos pueden no ser soportados.
- Los conectores directos (Desktop) requieren que el usuario tenga acceso de red a la BD objetivo.

***

## 3. Historias de Usuario

### 3.1 Módulo de Autenticación

---

**HU-01 — Registro de cuenta**

> **Como** estudiante o desarrollador nuevo en DBCanvas,
> **quiero** poder crear una cuenta con mi correo electrónico y una contraseña,
> **para** acceder a las funcionalidades de guardado y colaboración de diagramas en la nube.

**Prioridad:** Alta | **Estimación:** 3 puntos | **Issue:** #3

---

**HU-02 — Inicio de sesión**

> **Como** usuario registrado en DBCanvas,
> **quiero** poder iniciar sesión con mi correo y contraseña,
> **para** acceder a mis proyectos y diagramas guardados anteriormente.

**Prioridad:** Alta | **Estimación:** 2 puntos | **Issue:** #4

---

**HU-03 — Cierre de sesión**

> **Como** usuario autenticado en DBCanvas,
> **quiero** poder cerrar mi sesión de forma segura,
> **para** proteger mis datos cuando termino de trabajar o uso un equipo compartido.

**Prioridad:** Alta | **Estimación:** 1 punto | **Issue:** #4

---

### 3.2 Módulo Core — Generación de Diagramas

---

**HU-04 — Generar diagrama desde SQL DDL**

> **Como** desarrollador o estudiante de bases de datos,
> **quiero** pegar sentencias SQL DDL (CREATE TABLE) en el editor de DBCanvas,
> **para** obtener automáticamente un diagrama ERD visual sin tener que dibujarlo manualmente.

**Prioridad:** Alta | **Estimación:** 8 puntos | **Issue:** #6

---

**HU-05 — Actualización en tiempo real del diagrama**

> **Como** usuario que escribe SQL DDL en el editor,
> **quiero** que el diagrama ERD se actualice automáticamente mientras escribo (con un retraso máximo de 500 ms),
> **para** recibir feedback visual inmediato de los cambios en el esquema sin necesidad de presionar ningún botón.

**Prioridad:** Alta | **Estimación:** 3 puntos | **Issue:** #6

---

**HU-06 — Generar diagrama desde JSON Schema**

> **Como** desarrollador que trabaja con bases de datos NoSQL o APIs REST,
> **quiero** pegar un JSON Schema en el editor de DBCanvas,
> **para** obtener un diagrama visual de la estructura de mi modelo de datos documental.

**Prioridad:** Alta | **Estimación:** 5 puntos | **Issue:** #7

---

**HU-07 — Seleccionar entidades a mostrar**

> **Como** usuario que trabaja con bases de datos con muchas tablas,
> **quiero** poder seleccionar y deseleccionar individualmente qué entidades aparecen en el diagrama,
> **para** enfocar la visualización en el subconjunto de tablas relevante para mi tarea actual.

**Prioridad:** Media | **Estimación:** 3 puntos | **Issue:** #5

---

**HU-08 — Guardar diagrama en un proyecto**

> **Como** usuario autenticado en DBCanvas,
> **quiero** poder guardar el diagrama que estoy editando con un nombre dentro de un proyecto,
> **para** recuperarlo en sesiones futuras sin tener que volver a pegar el SQL.

**Prioridad:** Alta | **Estimación:** 5 puntos | **Issue:** #5

---

### 3.3 Módulo de Exportación

---

**HU-09 — Exportar diagrama como PNG**

> **Como** desarrollador o arquitecto de software,
> **quiero** poder descargar el diagrama ERD generado como imagen PNG,
> **para** insertarlo en documentación técnica, presentaciones o el README del proyecto.

**Prioridad:** Alta | **Estimación:** 3 puntos | **Issue:** #17

---

**HU-10 — Exportar diagrama como SVG**

> **Como** desarrollador que necesita diagramas escalables,
> **quiero** poder descargar el diagrama ERD generado como archivo SVG,
> **para** usar una imagen vectorial de alta calidad que no pierde resolución al ampliarla.

**Prioridad:** Alta | **Estimación:** 2 puntos | **Issue:** #17

---

**HU-11 — Exportar diagrama como Mermaid (.mmd)**

> **Como** desarrollador que usa Markdown en su documentación,
> **quiero** poder copiar el código Mermaid del diagrama al portapapeles,
> **para** pegarlo directamente en archivos `.md` de GitHub, Notion o Confluence y que se renderice automáticamente.

**Prioridad:** Alta | **Estimación:** 2 puntos | **Issue:** #18

---

### 3.4 Módulo de Colaboración

---

**HU-12 — Invitar colaborador por email**

> **Como** propietario de un proyecto en DBCanvas,
> **quiero** poder invitar a un colaborador enviando su dirección de correo electrónico,
> **para** que pueda ver y editar el diagrama del proyecto junto conmigo.

**Prioridad:** Media | **Estimación:** 5 puntos | **Issue:** #19

---

**HU-13 — Ver cursores de colaboradores en tiempo real**

> **Como** usuario editando un diagrama compartido,
> **quiero** ver en tiempo real los cursores de otros colaboradores que están trabajando simultáneamente,
> **para** tener conciencia visual de qué parte del diagrama están revisando o modificando.

**Prioridad:** Media | **Estimación:** 5 puntos | **Issue:** #20

---

**HU-14 — Compartir diagrama con link público de solo lectura**

> **Como** propietario de un diagrama en DBCanvas,
> **quiero** generar un link público de solo lectura para mi diagrama,
> **para** compartirlo con personas que no tienen cuenta en DBCanvas sin darles permisos de edición.

**Prioridad:** Media | **Estimación:** 3 puntos | **Issue:** #26

---

### 3.5 Módulo de Control de Versiones

---

**HU-15 — Crear un commit del diagrama**

> **Como** usuario editando un diagrama en DBCanvas,
> **quiero** poder guardar una versión del estado actual del diagrama con un mensaje descriptivo,
> **para** tener un punto de restauración seguro antes de realizar cambios significativos en el esquema.

**Prioridad:** Media | **Estimación:** 5 puntos | **Issue:** #22

---

**HU-16 — Ver historial de versiones**

> **Como** usuario con múltiples versiones guardadas de un diagrama,
> **quiero** poder abrir un panel lateral que liste todas las versiones anteriores con su mensaje y fecha,
> **para** entender la evolución del diagrama a lo largo del tiempo.

**Prioridad:** Media | **Estimación:** 3 puntos | **Issue:** #23

---

**HU-17 — Restaurar versión anterior**

> **Como** usuario que cometió un error en el diagrama,
> **quiero** poder restaurar el diagrama a una versión anterior del historial con un clic,
> **para** deshacer cambios incorrectos sin perder el historial de trabajo.

**Prioridad:** Media | **Estimación:** 3 puntos | **Issue:** #24

---

**HU-18 — Comparar dos versiones del diagrama**

> **Como** arquitecto de software revisando la evolución del esquema,
> **quiero** poder seleccionar dos versiones del diagrama y ver sus diferencias en una vista lado a lado,
> **para** identificar qué tablas, columnas o relaciones fueron agregadas, modificadas o eliminadas entre versiones.

**Prioridad:** Baja | **Estimación:** 8 puntos | **Issue:** #25

---

### 3.6 Módulo Desktop — Conectores de Base de Datos

---

**HU-19 — Conectar a base de datos PostgreSQL**

> **Como** desarrollador backend que trabaja con PostgreSQL,
> **quiero** ingresar las credenciales de mi base de datos en el formulario de conexión de la Desktop App,
> **para** que DBCanvas extraiga automáticamente el esquema completo y genere el diagrama ERD sin que yo tenga que escribir ningún SQL.

**Prioridad:** Alta | **Estimación:** 8 puntos | **Issue:** #9

---

**HU-20 — Conectar a base de datos MySQL**

> **Como** desarrollador que trabaja con MySQL o MariaDB,
> **quiero** poder conectarme directamente a mi base de datos MySQL desde la Desktop App de DBCanvas,
> **para** obtener el diagrama ERD de mi esquema en segundos sin herramientas adicionales.

**Prioridad:** Alta | **Estimación:** 5 puntos | **Issue:** #10

---

**HU-21 — Conectar a base de datos MongoDB**

> **Como** desarrollador que trabaja con MongoDB,
> **quiero** conectarme a mi base de datos MongoDB desde la Desktop App,
> **para** que DBCanvas infiera la estructura de mis colecciones mediante sampling y genere un diagrama visual de mis modelos de datos.

**Prioridad:** Alta | **Estimación:** 8 puntos | **Issue:** #12

---

## 4. Criterios de Aceptación y Escenarios Gherkin

### 4.1 Módulo de Autenticación

---

#### HU-01 — Registro de cuenta

**Escenario 1: Registro exitoso con datos válidos**

```gherkin
DADO que el usuario se encuentra en la página de registro de DBCanvas
  Y el usuario ingresa el correo "usuario@example.com"
  Y el usuario ingresa la contraseña "MiContraseña123!"
  Y el usuario ingresa la confirmación de contraseña "MiContraseña123!"
CUANDO el usuario hace clic en el botón "Crear cuenta"
ENTONCES el sistema crea la cuenta en la tabla usuarios de Supabase
  Y el sistema redirige al usuario al dashboard de proyectos
  Y el sistema muestra el mensaje "¡Bienvenido a DBCanvas!"
```

**Escenario 2: Registro fallido por correo ya registrado**

```gherkin
DADO que el usuario se encuentra en la página de registro
  Y el correo "usuario@example.com" ya existe en la base de datos
CUANDO el usuario intenta registrarse con ese mismo correo
ENTONCES el sistema muestra el mensaje de error "Este correo ya está registrado"
  Y el formulario no se envía
  Y el campo de correo queda resaltado en rojo
```

**Escenario 3: Registro fallido por contraseñas que no coinciden**

```gherkin
DADO que el usuario se encuentra en la página de registro
  Y el usuario ingresa la contraseña "Contraseña123!"
  Y el usuario ingresa la confirmación "OtraContraseña456!"
CUANDO el usuario hace clic en "Crear cuenta"
ENTONCES el sistema muestra el mensaje "Las contraseñas no coinciden"
  Y no se crea ningún registro en la base de datos
```


---

#### HU-02 — Inicio de sesión

**Escenario 1: Login exitoso con credenciales válidas**

```gherkin
DADO que el usuario se encuentra en la página de login de DBCanvas
  Y el usuario tiene una cuenta registrada con correo "usuario@example.com"
CUANDO el usuario ingresa el correo "usuario@example.com" y la contraseña correcta
  Y hace clic en "Iniciar sesión"
ENTONCES el sistema valida las credenciales contra Supabase Auth
  Y el sistema crea una sesión activa para el usuario
  Y el sistema redirige al usuario al dashboard de proyectos
```

**Escenario 2: Login fallido por contraseña incorrecta**

```gherkin
DADO que el usuario se encuentra en la página de login
CUANDO el usuario ingresa el correo "usuario@example.com" y una contraseña incorrecta
  Y hace clic en "Iniciar sesión"
ENTONCES el sistema muestra el mensaje "Correo o contraseña incorrectos"
  Y no se crea ninguna sesión
  Y el usuario permanece en la página de login
```

**Escenario 3: Login fallido por campos vacíos**

```gherkin
DADO que el usuario se encuentra en la página de login
CUANDO el usuario deja el campo de correo vacío
  Y hace clic en "Iniciar sesión"
ENTONCES el sistema muestra el mensaje de validación "El correo es requerido"
  Y no realiza ninguna petición al servidor
```


---

#### HU-03 — Cierre de sesión

**Escenario 1: Cierre de sesión exitoso**

```gherkin
DADO que el usuario tiene una sesión activa en DBCanvas
  Y el usuario se encuentra en cualquier página de la aplicación
CUANDO el usuario hace clic en su avatar y selecciona "Cerrar sesión"
ENTONCES el sistema invalida el token de sesión en Supabase
  Y el sistema limpia los datos de sesión del localStorage
  Y el sistema redirige al usuario a la página de login
  Y el usuario no puede acceder a rutas protegidas sin volver a autenticarse
```


---

### 4.2 Módulo Core — Generación de Diagramas


---

#### HU-04 — Generar diagrama desde SQL DDL

**Escenario 1: Generación exitosa desde CREATE TABLE válido**

```gherkin
DADO que el usuario se encuentra en el editor de DBCanvas
  Y el editor está vacío
CUANDO el usuario pega el siguiente SQL en el editor:
  """
  CREATE TABLE usuarios (
    id SERIAL PRIMARY KEY,
    email VARCHAR(255) NOT NULL UNIQUE,
    nombre VARCHAR(100),
    created_at TIMESTAMP DEFAULT NOW()
  );
  CREATE TABLE proyectos (
    id SERIAL PRIMARY KEY,
    usuario_id INT REFERENCES usuarios(id),
    nombre VARCHAR(200) NOT NULL
  );
  """
ENTONCES el parser @dbcanvas/parsers procesa el DDL en menos de 500ms
  Y el canvas muestra un diagrama ERD con las entidades "usuarios" y "proyectos"
  Y el diagrama muestra la relación de clave foránea entre "proyectos" y "usuarios"
  Y todos los atributos de cada tabla son visibles en sus respectivas entidades
```

**Escenario 2: Error controlado con SQL inválido**

```gherkin
DADO que el usuario se encuentra en el editor de DBCanvas
CUANDO el usuario escribe SQL con sintaxis inválida como "CREAT TABEL foo ()"
ENTONCES el sistema no crashea ni muestra pantalla en blanco
  Y el sistema muestra un mensaje de error descriptivo debajo del editor
  Y el diagrama anterior (si existía) permanece visible sin cambios
```


---

#### HU-05 — Actualización en tiempo real del diagrama

**Escenario 1: Actualización automática al escribir**

```gherkin
DADO que el usuario tiene un diagrama ERD activo en el canvas
CUANDO el usuario modifica el contenido del editor de código
  Y espera 300ms sin escribir más (debounce)
ENTONCES el diagrama ERD en el canvas se actualiza automáticamente
  Y la actualización completa ocurre en menos de 500ms desde el último keystroke
  Y el usuario no necesita presionar ningún botón para refrescar el diagrama
```


---

#### HU-06 — Generar diagrama desde JSON Schema

**Escenario 1: Generación exitosa desde JSON Schema válido**

```gherkin
DADO que el usuario se encuentra en el editor de DBCanvas
  Y el selector de modo está en "JSON Schema"
CUANDO el usuario pega un JSON Schema válido con propiedades anidadas
ENTONCES el parser infiere las entidades a partir de las definiciones del schema
  Y el diagrama ERD muestra cada definición como una entidad con sus atributos
  Y los tipos de datos JSON (string, number, boolean, array) se mapean a tipos visuales
  Y el diagrama se renderiza en menos de 500ms
```


---

### 4.3 Módulo de Exportación


---

#### HU-09 — Exportar diagrama como PNG

**Escenario 1: Descarga exitosa de PNG**

```gherkin
DADO que el usuario tiene un diagrama ERD visible en el canvas de DBCanvas
CUANDO el usuario hace clic en el botón "Exportar" de la toolbar
  Y selecciona la opción "PNG"
ENTONCES el sistema genera una imagen PNG del diagrama actual
  Y el navegador descarga automáticamente el archivo con nombre "diagrama.png"
  Y el archivo PNG tiene una resolución mínima de 1920x1080 píxeles
  Y el archivo es una imagen válida que puede abrirse en cualquier visor de imágenes
```

**Escenario 2: Intento de exportar canvas vacío**

```gherkin
DADO que el usuario se encuentra en el editor con el canvas vacío
CUANDO el usuario intenta exportar como PNG
ENTONCES el sistema muestra el mensaje "No hay diagrama para exportar"
  Y no se genera ni descarga ningún archivo
```


---

#### HU-10 — Exportar diagrama como SVG

**Escenario 1: Descarga exitosa de SVG**

```gherkin
DADO que el usuario tiene un diagrama ERD visible en el canvas
CUANDO el usuario hace clic en "Exportar" y selecciona "SVG"
ENTONCES el sistema genera un archivo SVG vectorial del diagrama
  Y el navegador descarga el archivo con nombre "diagrama.svg"
  Y el archivo SVG es válido y se puede abrir en navegadores y editores vectoriales
  Y el SVG mantiene la calidad visual al escalarse a cualquier tamaño
```


---

#### HU-11 — Exportar diagrama como Mermaid

**Escenario 1: Copia exitosa del código Mermaid al portapapeles**

```gherkin
DADO que el usuario tiene un diagrama ERD visible en el canvas
CUANDO el usuario hace clic en "Exportar" y selecciona "Copiar Mermaid"
ENTONCES el sistema copia el código Mermaid erDiagram al portapapeles del sistema operativo
  Y el sistema muestra una notificación toast "¡Código Mermaid copiado!"
  Y el código copiado es válido y renderizable en GitHub Markdown, Notion o Mermaid Live Editor
```


---

### 4.4 Módulo de Colaboración


---

#### HU-12 — Invitar colaborador por email

**Escenario 1: Invitación exitosa a usuario registrado**

```gherkin
DADO que el usuario propietario tiene un proyecto abierto en DBCanvas
  Y el usuario hace clic en "Invitar colaborador"
CUANDO el propietario ingresa el correo "colaborador@example.com"
  Y hace clic en "Enviar invitación"
ENTONCES el sistema registra al colaborador en la tabla colaboradores con permiso "editor"
  Y el sistema envía un email de notificación a "colaborador@example.com"
  Y el colaborador aparece en la lista de miembros del proyecto
```

**Escenario 2: Invitación fallida a correo no registrado**

```gherkin
DADO que el usuario propietario intenta invitar a un colaborador
CUANDO ingresa un correo que no existe en la base de datos de DBCanvas
  Y hace clic en "Enviar invitación"
ENTONCES el sistema muestra el mensaje "Este usuario no tiene cuenta en DBCanvas"
  Y no se registra ningún colaborador en la base de datos
```


---

#### HU-13 — Ver cursores de colaboradores en tiempo real

**Escenario 1: Visualización de cursor de colaborador activo**

```gherkin
DADO que el usuario A y el usuario B están editando el mismo diagrama simultáneamente
  Y ambos tienen sesiones activas en DBCanvas
CUANDO el usuario B mueve su cursor sobre el canvas del diagrama
ENTONCES el usuario A ve el cursor del usuario B en tiempo real en su propio canvas
  Y el cursor del usuario B muestra su nombre o inicial como etiqueta
  Y el movimiento del cursor se refleja con una latencia menor a 200ms
```


---

#### HU-14 — Link público de solo lectura

**Escenario 1: Generación exitosa de link público**

```gherkin
DADO que el usuario propietario tiene un diagrama guardado en DBCanvas
CUANDO el usuario hace clic en "Compartir" y activa el toggle "Link público"
ENTONCES el sistema genera una URL única de solo lectura para el diagrama
  Y la URL se copia automáticamente al portapapeles
  Y cualquier persona con esa URL puede ver el diagrama sin necesidad de cuenta
  Y el visitante del link no puede modificar el diagrama
```

**Escenario 2: Desactivación del link público**

```gherkin
DADO que el usuario tiene un link público activo para su diagrama
CUANDO el usuario desactiva el toggle "Link público"
ENTONCES la URL pública deja de ser accesible inmediatamente
  Y cualquier visitante que intente acceder recibe un error 404
```


---

### 4.5 Módulo de Control de Versiones


---

#### HU-15 — Crear un commit del diagrama

**Escenario 1: Commit exitoso con mensaje descriptivo**

```gherkin
DADO que el usuario tiene cambios no guardados en el diagrama actual
CUANDO el usuario hace clic en "Guardar versión"
  Y escribe el mensaje "Agrego tabla de pagos con FK a pedidos"
  Y confirma el commit
ENTONCES el sistema guarda el estado actual del diagrama (código Mermaid + posiciones) en el historial
  Y el nuevo commit aparece al inicio de la lista del panel de historial
  Y el commit muestra el mensaje, la fecha y hora, y el avatar del autor
```

**Escenario 2: Intento de commit sin mensaje**

```gherkin
DADO que el usuario intenta crear un commit del diagrama
CUANDO el usuario deja el campo de mensaje vacío
  Y hace clic en "Guardar versión"
ENTONCES el sistema muestra el mensaje de validación "El mensaje del commit es requerido"
  Y no se guarda ninguna versión nueva en el historial
```


---

#### HU-16 — Ver historial de versiones

**Escenario 1: Apertura del panel de historial**

```gherkin
DADO que el usuario tiene un diagrama con al menos 2 versiones guardadas
CUANDO el usuario hace clic en el ícono de "Historial" en la toolbar
ENTONCES el sistema abre el panel lateral de historial
  Y el panel muestra la lista de commits ordenados del más reciente al más antiguo
  Y cada commit muestra: mensaje, nombre del autor, fecha y hora en formato relativo
  Y el commit activo está resaltado visualmente
```


---

#### HU-17 — Restaurar versión anterior

**Escenario 1: Restauración exitosa a versión anterior**

```gherkin
DADO que el usuario tiene el panel de historial abierto
  Y el usuario selecciona una versión anterior del diagrama
CUANDO el usuario hace clic en "Restaurar esta versión"
  Y confirma la acción en el diálogo de confirmación
ENTONCES el editor carga el código Mermaid de la versión seleccionada
  Y el canvas renderiza el diagrama correspondiente a esa versión
  Y se crea automáticamente un nuevo commit con el mensaje "Restaurado a: [mensaje original]"
  Y el historial muestra el nuevo commit de restauración al inicio
```


---

#### HU-18 — Comparar dos versiones del diagrama

**Escenario 1: Comparación exitosa entre dos versiones**

```gherkin
DADO que el usuario tiene el panel de historial abierto
  Y el diagrama tiene al menos 2 versiones guardadas
CUANDO el usuario selecciona la versión A como "base" y la versión B como "comparar"
  Y hace clic en "Comparar versiones"
ENTONCES el sistema muestra una vista dividida (split view) con ambos diagramas
  Y las entidades agregadas en la versión B se resaltan en verde
  Y las entidades eliminadas respecto a la versión A se resaltan en rojo
  Y las entidades sin cambios se muestran sin resaltado
```


---

### 4.6 Módulo Desktop — Conectores


---

#### HU-19 — Conectar a base de datos PostgreSQL

**Escenario 1: Conexión exitosa a PostgreSQL**

```gherkin
DADO que el usuario tiene la Desktop App de DBCanvas abierta
  Y el usuario abre el formulario de conexión
CUANDO el usuario ingresa:
  | Campo    | Valor       |
  | Host     | localhost   |
  | Puerto   | 5432        |
  | Usuario  | postgres    |
  | Password | mipassword  |
  | Database | mi_bd       |
  Y el usuario hace clic en "Conectar"
ENTONCES el backend Go envía POST /connect con las credenciales
  Y el conector lib/pq establece la conexión con PostgreSQL
  Y el backend consulta information_schema.tables y columns
  Y el sistema muestra la pantalla TableSelector con la lista de tablas disponibles
  Y las credenciales NO se almacenan en localStorage ni en ningún archivo local
```

**Escenario 2: Conexión fallida por credenciales incorrectas**

```gherkin
DADO que el usuario ingresa credenciales incorrectas en el formulario de conexión
CUANDO el usuario hace clic en "Conectar"
ENTONCES el backend Go intenta la conexión y recibe error de autenticación
  Y el sistema muestra el mensaje "Error de conexión: credenciales inválidas"
  Y el formulario permanece visible para corregir los datos
  Y la contraseña incorrecta no aparece en ningún log del sistema
```

**Escenario 3: Generación de diagrama tras conexión exitosa**

```gherkin
DADO que el usuario está en la pantalla TableSelector con tablas cargadas
CUANDO el usuario selecciona las tablas "usuarios", "proyectos" y "diagramas"
  Y hace clic en "Generar Diagrama"
ENTONCES el backend Go consulta PKs, FKs y columnas de las tablas seleccionadas
  Y construye el SchemaModel con las relaciones entre entidades
  Y retorna el JSON SchemaModel al frontend Electron
  Y el frontend convierte el SchemaModel a string Mermaid ERD
  Y el canvas renderiza el diagrama ERD con las 3 entidades y sus relaciones
```


---

#### HU-21 — Conectar a base de datos MongoDB

**Escenario 1: Conexión e inferencia de schema exitosa**

```gherkin
DADO que el usuario tiene la Desktop App abierta
  Y el usuario selecciona "MongoDB" como motor en el formulario de conexión
CUANDO el usuario ingresa la cadena de conexión MongoDB válida
  Y hace clic en "Conectar"
ENTONCES el backend Go establece conexión con mongo-driver
  Y para cada colección ejecuta una aggregation $sample de 100 documentos
  Y infiere los campos que aparecen en ≥20% de los documentos del sample
  Y asigna el tipo de dato por mayoría (≥80% del mismo tipo)
  Y muestra la pantalla TableSelector con las colecciones como "tablas"
```

**Escenario 2: Colección con documentos heterogéneos**

```gherkin
DADO que el usuario se conecta a una base de datos MongoDB
  Y una colección tiene documentos con estructura muy variable
CUANDO el sistema hace el sampling de 100 documentos de esa colección
ENTONCES el sistema incluye solo los campos que aparecen en ≥20% de los documentos
  Y el diagrama muestra un aviso "Esquema inferido — puede no ser completo"
  Y el usuario puede usar igualmente el diagrama generado como punto de partida
```


---

## 5. Diagramas de Secuencia

### 5.1 Registro e Inicio de Sesión

```mermaid
sequenceDiagram
    actor U as Usuario
    participant UI as Página Login/Register
    participant Auth as Supabase Auth
    participant DB as PostgreSQL (tabla usuarios)

    Note over U,DB: Flujo de Registro

    U->>UI: Ingresa email, password, confirmación
    UI->>UI: Validar campos (frontend)
    UI->>Auth: signUp({ email, password })
    Auth->>DB: INSERT INTO usuarios (email, password_hash)
    DB-->>Auth: Usuario creado (UUID)
    Auth-->>UI: { user, session }
    UI->>U: Redirige a /dashboard

    Note over U,DB: Flujo de Login

    U->>UI: Ingresa email y password
    UI->>Auth: signIn({ email, password })
    Auth->>DB: SELECT usuarios WHERE email = ?
    DB-->>Auth: Usuario encontrado
    Auth-->>UI: { session: { access_token, user } }
    UI->>UI: Guarda sesión en memoria
    UI->>U: Redirige a /dashboard
```


---

### 5.2 Generación de Diagrama desde SQL DDL (Web App)

```mermaid
sequenceDiagram
    actor U as Usuario
    participant Editor as Monaco Editor
    participant Debounce as Debounce Timer (300ms)
    participant Parser as @dbcanvas/parsers
    participant MermaidGen as Mermaid Generator
    participant Viewer as DiagramViewer (Mermaid.js)

    U->>Editor: Escribe/pega SQL DDL
    Editor->>Debounce: onChange(text)
    Note over Debounce: Espera 300ms sin cambios
    Debounce->>Parser: parseSQLDDL(text)
    Parser->>Parser: Tokenizar → AST → SchemaModel
    alt SQL válido
        Parser-->>MermaidGen: SchemaModel { entities, relationships }
        MermaidGen->>MermaidGen: Construir string erDiagram Mermaid
        MermaidGen-->>Viewer: mermaidString
        Viewer->>Viewer: mermaid.render(mermaidString) → SVG
        Viewer->>U: Diagrama ERD actualizado en canvas
    else SQL inválido
        Parser-->>Editor: ParseError { message, line }
        Editor->>U: Muestra error descriptivo debajo del editor
        Note over Viewer: Diagrama anterior permanece sin cambios
    end
```


---

### 5.3 Generación de Diagrama desde Conexión Directa (Desktop App)

```mermaid
sequenceDiagram
    actor U as Usuario
    participant Electron as Electron UI
    participant IPC as IPC (main process)
    participant Go as Backend Go (child process)
    participant DB as Base de Datos del Usuario

    U->>Electron: Ingresa credenciales en ConnectionForm
    Electron->>IPC: ipcRenderer.invoke('db-connect', credentials)
    IPC->>Go: POST /connect { engine, host, port, user, pass, db }
    Go->>DB: Handshake via driver nativo (lib/pq / go-sql-driver / etc.)
    
    alt Conexión exitosa
        DB-->>Go: Connected
        Go-->>IPC: { sessionId: "abc123" }
        IPC-->>Electron: { sessionId }
        Electron->>U: Muestra pantalla TableSelector
        
        U->>Electron: Selecciona tablas y hace clic "Generar"
        Electron->>IPC: ipcRenderer.invoke('db-generate', { sessionId, tables })
        IPC->>Go: POST /generate { sessionId, tables: ["users","orders"] }
        Go->>DB: SELECT information_schema.columns, key_column_usage WHERE table_name IN (...)
        DB-->>Go: Metadatos crudos (columnas, PKs, FKs)
        Go->>Go: Normalizar a SchemaModel JSON
        Go-->>IPC: { schemaModel: { entities, relationships } }
        IPC-->>Electron: SchemaModel
        Electron->>Electron: SchemaModel → Mermaid string → SVG
        Electron->>U: Diagrama ERD renderizado en canvas
    else Conexión fallida
        DB-->>Go: Error (autenticación / red / timeout)
        Go-->>IPC: { error: "connection refused" }
        IPC-->>Electron: Error
        Electron->>U: Muestra mensaje de error en formulario
    end
```


---

### 5.4 Exportación de Diagrama

```mermaid
sequenceDiagram
    actor U as Usuario
    participant Toolbar as Toolbar del Editor
    participant ExportSvc as Export Service
    participant Canvas as DiagramViewer (SVG)
    participant OS as Sistema Operativo

    U->>Toolbar: Clic en botón "Exportar"
    Toolbar->>U: Muestra menú desplegable (PNG / SVG / Mermaid)

    alt Exportar PNG
        U->>Toolbar: Selecciona "PNG"
        Toolbar->>ExportSvc: exportPNG(canvasRef)
        ExportSvc->>Canvas: Obtener elemento SVG del DOM
        ExportSvc->>ExportSvc: Serializar SVG → canvas HTML → toBlob('image/png')
        ExportSvc->>OS: URL.createObjectURL(blob) → trigger download
        OS->>U: Descarga "diagrama.png"
    else Exportar SVG
        U->>Toolbar: Selecciona "SVG"
        Toolbar->>ExportSvc: exportSVG(canvasRef)
        ExportSvc->>Canvas: Obtener elemento SVG del DOM
        ExportSvc->>ExportSvc: Serializar SVG a string XML
        ExportSvc->>OS: Blob SVG → trigger download
        OS->>U: Descarga "diagrama.svg"
    else Exportar Mermaid
        U->>Toolbar: Selecciona "Copiar Mermaid"
        Toolbar->>ExportSvc: copyMermaidToClipboard(mermaidString)
        ExportSvc->>OS: navigator.clipboard.writeText(mermaidString)
        OS-->>ExportSvc: OK
        ExportSvc->>U: Toast "¡Código Mermaid copiado al portapapeles!"
    end
```


---

### 5.5 Colaboración en Tiempo Real

```mermaid
sequenceDiagram
    actor A as Usuario A (propietario)
    actor B as Usuario B (colaborador)
    participant UIa as DBCanvas — Sesión A
    participant UIb as DBCanvas — Sesión B
    participant Presence as Supabase Presence
    participant Broadcast as Supabase Broadcast
    participant DB as PostgreSQL (tabla diagramas)

    Note over A,DB: Ambos usuarios abren el mismo diagrama

    A->>UIa: Abre diagrama compartido
    UIa->>Presence: presence.track({ user: "A", cursor: {x,y} })

    B->>UIb: Abre mismo diagrama (link de invitación)
    UIb->>Presence: presence.track({ user: "B", cursor: {x,y} })
    Presence-->>UIa: onSync → { A: {...}, B: {...} }
    UIa->>A: Muestra cursor de Usuario B en canvas

    Note over A,DB: Usuario A mueve un nodo

    A->>UIa: Arrastra entidad "usuarios" a nueva posición
    UIa->>Broadcast: channel.send({ type: 'node-move', nodeId: 'usuarios', x: 320, y: 150 })
    Broadcast-->>UIb: Recibe evento node-move
    UIb->>B: Actualiza posición del nodo "usuarios" en su canvas

    Note over A,DB: Usuario A guarda el diagrama

    A->>UIa: Clic en "Guardar"
    UIa->>DB: UPDATE diagramas SET mermaid_code = ?, config = ? WHERE id = ?
    DB-->>UIa: OK
    UIa->>Broadcast: channel.send({ type: 'diagram-saved' })
    Broadcast-->>UIb: Recibe evento diagram-saved
    UIb->>B: Muestra toast "Usuario A guardó el diagrama"
```


---

### 5.6 Control de Versiones del Diagrama

```mermaid
sequenceDiagram
    actor U as Usuario
    participant UI as DBCanvas Editor
    participant VersionSvc as Version Service
    participant DB as PostgreSQL (tabla versiones)
    participant Panel as Panel de Historial

    Note over U,DB: Crear commit

    U->>UI: Clic en "Guardar versión"
    UI->>U: Muestra modal de mensaje de commit
    U->>UI: Escribe "Agrego tabla de pagos" y confirma
    UI->>VersionSvc: createVersion({ diagramaId, mensaje, mermaidCode, config })
    VersionSvc->>DB: INSERT INTO versiones (diagrama_id, mensaje, contenido, autor_id, created_at)
    DB-->>VersionSvc: { versionId: "v7" }
    VersionSvc-->>UI: OK
    UI->>U: Toast "Versión guardada" + Panel se actualiza

    Note over U,DB: Ver historial y restaurar

    U->>Panel: Abre panel de historial
    Panel->>VersionSvc: getVersions(diagramaId)
    VersionSvc->>DB: SELECT * FROM versiones WHERE diagrama_id = ? ORDER BY created_at DESC
    DB-->>VersionSvc: [ v7, v6, v5, v4, ... ]
    VersionSvc-->>Panel: Lista de versiones
    Panel->>U: Muestra lista con mensajes y fechas

    U->>Panel: Selecciona versión v4 y hace clic "Restaurar"
    Panel->>UI: Confirmar restauración
    U->>UI: Confirma en diálogo
    UI->>VersionSvc: restoreVersion({ diagramaId, versionId: "v4" })
    VersionSvc->>DB: SELECT contenido FROM versiones WHERE id = "v4"
    DB-->>VersionSvc: { mermaidCode: "...", config: {...} }
    VersionSvc->>DB: UPDATE diagramas SET mermaid_code = ?, config = ?
    VersionSvc->>DB: INSERT INTO versiones (mensaje: "Restaurado a: Agrego tabla usuarios")
    DB-->>VersionSvc: OK
    VersionSvc-->>UI: SchemaModel de v4
    UI->>U: Canvas muestra el diagrama de la versión v4
```


---

## 6. Requerimientos Específicos

### 6.1 Requisitos Funcionales (RF)

#### Módulo Core — Generación de Diagramas

| ID | Nombre | Descripción | Superficie | Prioridad |
| :-- | :-- | :-- | :-- | :--: |
| **RF01** | Parser SQL DDL → SchemaModel | El sistema debe recibir texto SQL DDL (variantes PostgreSQL, MySQL, SQL Server, CQL) y producir un `SchemaModel` con entidades, atributos y relaciones en tiempo real (debounce ≤ 300 ms). | Web / Desktop | Alta |
| **RF02** | Parser JSON Schema → SchemaModel | El sistema debe recibir un JSON Schema o documento de ejemplo y producir un `SchemaModel` infiriendo entidades y atributos (incluyendo estructuras anidadas). | Web / Desktop | Alta |
| **RF03** | Renderizado Mermaid en tiempo real | El `SchemaModel` debe convertirse automáticamente a sintaxis Mermaid ERD y renderizarse como SVG interactivo en el canvas, actualizándose con cada cambio. | Web / Desktop | Alta |
| **RF04** | Exportación multi-formato | El usuario debe poder exportar el diagrama a PNG, SVG, `.mmd` (Mermaid) y SQL DDL formateado con un solo clic. | Web / Desktop | Alta |
| **RF05** | Selección de entidades | El usuario debe poder seleccionar/deseleccionar entidades del `SchemaModel` para controlar qué tablas aparecen en el diagrama. | Web / Desktop | Media |

#### Módulo Desktop — Conectores de Base de Datos

| ID | Nombre | Descripción | Superficie | Prioridad |
| :-- | :-- | :-- | :-- | :--: |
| **RF06** | Conector PostgreSQL | Conexión directa vía `lib/pq`, lectura de `information_schema` para extraer tablas, columnas, PKs, FKs. | Desktop | Alta |
| **RF07** | Conector MySQL | Conexión directa vía `go-sql-driver/mysql`, lectura de `information_schema`. | Desktop | Alta |
| **RF08** | Conector SQLite | Conexión directa vía `go-sqlite3`, lectura de `PRAGMA table_info` y `PRAGMA foreign_key_list`. | Desktop | Alta |
| **RF09** | Conector MongoDB | Conexión vía `mongo-driver`, inferencia de esquema mediante sampling de 100 documentos con `$sample` y regla de frecuencia ≥20%. | Desktop | Alta |
| **RF10** | Formulario de conexión | Interfaz visual con campos para host, puerto, usuario, contraseña y nombre de BD, con validación en tiempo real y botón "Test Connection". | Desktop | Alta |

#### Módulo Web — Autenticación y Persistencia

| ID | Nombre | Descripción | Superficie | Prioridad |
| :-- | :-- | :-- | :-- | :--: |
| **RF11** | Registro de usuario | El sistema debe permitir crear cuentas con email y contraseña (hash bcrypt via Supabase Auth). | Web | Alta |
| **RF12** | Inicio de sesión | Autenticación con email y contraseña, creación de sesión con JWT. | Web | Alta |
| **RF13** | Guardado de diagramas | Los usuarios autenticados podrán guardar, nombrar y organizar sus diagramas en proyectos. | Web | Alta |
| **RF14** | Exportación PNG y SVG | Descarga del diagrama en formato PNG y SVG desde la toolbar. | Web / Desktop | Alta |
| **RF15** | Exportación Mermaid | Copia del código Mermaid erDiagram al portapapeles. | Web / Desktop | Alta |

#### Módulo Web — Colaboración

| ID | Nombre | Descripción | Superficie | Prioridad |
| :-- | :-- | :-- | :-- | :--: |
| **RF16** | Invitación de colaboradores | El propietario puede invitar colaboradores por email. | Web | Media |
| **RF17** | Cursores en tiempo real | Los cursores de los colaboradores se muestran en tiempo real via Supabase Presence. | Web | Media |
| **RF18** | Sync de nodos en tiempo real | Los cambios de posición de nodos se propagan a todos los colaboradores via Supabase Broadcast. | Web | Media |
| **RF19** | Link público de solo lectura | Generación de URL pública no autenticada para visualizar el diagrama sin edición. | Web | Media |

#### Módulo Web — Control de Versiones

| ID | Nombre | Descripción | Superficie | Prioridad |
| :-- | :-- | :-- | :-- | :--: |
| **RF20** | Crear versión (commit) | Guardar el estado actual del diagrama con un mensaje descriptivo. | Web | Media |
| **RF21** | Panel de historial | Lista de versiones ordenadas con mensaje, autor y fecha. | Web | Media |
| **RF22** | Restaurar versión | Cargar el estado de una versión anterior en el editor. | Web | Media |
| **RF23** | Comparar versiones | Vista comparativa lado a lado de dos versiones con diferencias resaltadas. | Web | Baja |

### 6.2 Requisitos No Funcionales (RNF)

| ID | Categoría | Descripción |
| :-- | :-- | :-- |
| **RNF01** | Desempeño | El parseo del DDL y la regeneración del SVG debe completarse en ≤ 500 ms para esquemas de hasta 50 tablas. |
| **RNF02** | Privacidad (Desktop) | La aplicación de escritorio opera 100% local. Ningún dato del esquema del usuario se transmite a servidores externos. |
| **RNF03** | Seguridad | Las contraseñas nunca se almacenan en `localStorage` ni aparecen en logs. Solo se guarda host y nombre de BD en "conexiones recientes". |
| **RNF04** | Usabilidad | Exportar un diagrama tras su generación no debe requerir más de 2 clics desde el canvas. |
| **RNF05** | Compatibilidad | La Web App debe funcionar en Chrome 100+, Firefox 100+, Safari 16+ y Edge 100+. |
| **RNF06** | Extensibilidad | La interfaz `Connector` en Go y el sistema de parsers en TypeScript deben ser extensibles para agregar nuevos motores o dialectos sin modificar código existente. |
| **RNF07** | Calidad de código | SonarCloud Quality Gate debe pasar con cobertura ≥ 70% y 0 vulnerabilidades críticas en cada merge a `main`. |
| **RNF08** | Colaboración | Los cambios de posición de nodos entre colaboradores deben propagarse con latencia < 200ms bajo condiciones de red normales. |

### 6.3 Requisitos de Interfaces

- **Interfaces de Usuario (UI):** Componentes React construidos con Shadcn/UI + TailwindCSS. Pantallas: `Editor + Canvas` (principal), `Connection Modal` (Desktop), `Login/Register` (Web), `Dashboard / Projects` (Web), `History Panel` (Web).
- **Interfaces de Software:**
    - Editor de código: Monaco Editor con syntax highlighting para SQL y JSON.
    - Renderer de diagramas: Mermaid.js para generar SVG interactivo.
    - Conectores: Drivers nativos Go para cada motor de BD.
    - Persistencia Web: Supabase SDK para PostgreSQL con Auth y Realtime.
    - Infraestructura: Terraform provider de Vercel para gestión del despliegue.


### 6.4 Modelo Lógico de Datos

#### SchemaModel (modelo intermedio universal — `packages/parsers`)

```typescript
interface SchemaModel {
  entities: Entity[];
  relationships: Relationship[];
  metadata?: {
    sourceType: 'sql-ddl' | 'json-schema' | 'pg-connector' | 'mysql-connector' | 'mongo-connector';
    parsedAt: string;
    engineVersion?: string;
  };
}

interface Entity {
  name: string;
  attributes: Attribute[];
  primaryKey?: string[];
}

interface Attribute {
  name: string;
  type: string;
  nullable: boolean;
  isPrimaryKey: boolean;
  isForeignKey: boolean;
  references?: {
    entity: string;
    attribute: string;
  };
}

interface Relationship {
  from: string;
  to: string;
  type: 'one-to-one' | 'one-to-many' | 'many-to-many';
  label?: string;
}
```


#### Base de datos Web App (PostgreSQL — Supabase)

- `usuarios`: `id (UUID PK)`, `email`, `password_hash`, `nombre`, `avatar_url`, `created_at`, `updated_at`
- `proyectos`: `id (UUID PK)`, `usuario_id (FK → usuarios)`, `nombre`, `descripcion`, `created_at`, `updated_at`
- `diagramas`: `id (UUID PK)`, `proyecto_id (FK → proyectos)`, `usuario_id (FK → usuarios)`, `nombre`, `tipo_fuente`, `contenido_fuente`, `schema_json (JSONB)`, `mermaid_code`, `config (JSONB)`, `created_at`, `updated_at`
- `versiones`: `id (UUID PK)`, `diagrama_id (FK → diagramas)`, `autor_id (FK → usuarios)`, `mensaje`, `mermaid_code`, `config (JSONB)`, `created_at`
- `colaboradores`: `id (UUID PK)`, `diagrama_id (FK → diagramas)`, `usuario_id (FK → usuarios)`, `permiso (editor | viewer)`, `created_at`

***