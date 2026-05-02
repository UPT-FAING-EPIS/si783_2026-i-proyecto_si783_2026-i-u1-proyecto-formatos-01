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

Informe de Arquitectura de Software

Versión *2.0*

| CONTROL DE VERSIONES | | | | | |
| :-: | :- | :- | :- | :- | :- |
| Versión | Hecha por | Revisada por | Aprobada por | Fecha | Motivo |
| 1.0 | KHZM / JAVE | | | Abril 2026 | Versión Original |
| 2.0 | KHZM / JAVE | | | Mayo 2026 | Actualización arquitectura Web App con Next.js + Supabase + React Flow |

***

## ÍNDICE GENERAL

1. Introducción
2. Representación Arquitectónica
3. Metas y Restricciones Arquitectónicas
4. Vista Lógica
5. Vista de Procesos
6. Vista de Despliegue
7. Vista de Infraestructura

***

## 1. Introducción

### 1.1 Propósito

Este documento proporciona una visión completa de la arquitectura del sistema **DBCanvas — Generador de Diagramas de Base de Datos** en su versión Web App. Describe las decisiones de diseño que permiten al sistema recibir esquemas SQL (PostgreSQL, SQL Server, MySQL) y JSON Schema (NoSQL), generar diagramas ERD interactivos en un canvas drag & drop con React Flow, y soportar colaboración en tiempo real entre múltiples usuarios con control de versiones integrado.

### 1.2 Alcance

Se describen: la arquitectura del monorepo Next.js con pnpm workspaces y Turborepo, el pipeline `DDL/JSON → SchemaModel → React Flow Nodes/Edges`, la integración con Supabase para autenticación, persistencia y Realtime, el sistema de version control de diagramas, y la infraestructura de despliegue con Docker + Nginx + VPS o Vercel.

### 1.3 Cambios respecto a v1.0

La versión 2.0 de este informe refleja la decisión arquitectónica de **priorizar la Web App** sobre la Desktop App por restricciones de tiempo de desarrollo. Los cambios principales son:

| Componente | v1.0 (original) | v2.0 (actual) |
| :-- | :-- | :-- |
| Framework web | React + Vite SPA | **Next.js 14 App Router** |
| Canvas visual | Mermaid.js (solo render) | **React Flow** (drag & drop interactivo) |
| Persistencia | `@insforge/cli` | **Drizzle ORM + Supabase PostgreSQL** |
| Auth | Custom | **Supabase Auth** |
| Realtime | No implementado | **Supabase Realtime** (cursores + sync) |
| Version control | No implementado | **`diagram_versions` table** (commits) |
| Backend | Go HTTP server | **Next.js API Routes** (sin backend separado) |
| Desktop App | Planned v1.0 | Pospuesto a roadmap futuro |
| Deploy | Sin definir | **Docker + Nginx + VPS / Vercel** |

***

## 2. Representación Arquitectónica

### 2.1 Patrón Central: Pipeline DDL → React Flow

La decisión arquitectónica principal es que **toda fuente de entrada (SQL DDL o JSON Schema) se convierte a un modelo intermedio `SchemaModel`** antes de renderizarse como nodos y edges en React Flow. El parseo ocurre 100% en el cliente (browser), sin llamadas al servidor.

```mermaid
graph LR
    subgraph Entradas
        A[SQL DDL - PostgreSQL]
        B[T-SQL - SQL Server]
        C[MySQL DDL]
        D[JSON Schema - NoSQL]
    end

    subgraph "packages/parsers (client-side TypeScript)"
        E[SQL Parser]
        F[JSON Schema Parser]
        G[SchemaModel\n tables, columns, relations]
    end

    subgraph "React Flow Canvas"
        H[TableNode\n columnas + tipos + PK/FK]
        I[RelationEdge\n cardinalidad 1:N / N:M]
    end

    subgraph Salida
        J[Export PNG]
        K[Export SVG]
        L[Export .mmd Mermaid]
        M[Guardar en Supabase]
    end

    A --> E
    B --> E
    C --> E
    D --> F
    E --> G
    F --> G
    G --> H
    G --> I
    H --> J
    H --> K
    H --> L
    H --> M
```

**¿Por qué este patrón?**
- **Privacidad:** El schema del usuario nunca sale de su navegador durante el parseo. Supabase solo recibe el `flow_json` serializado al guardar explícitamente.
- **Sin backend propio:** Los parsers TypeScript puros eliminan la necesidad de un servidor Go para la Web App.
- **Extensibilidad:** Agregar soporte a un nuevo motor = implementar un parser que retorne `SchemaModel`. No se toca React Flow ni la UI.

### 2.2 Estructura del Monorepo

```mermaid
graph TD
    A["Monorepo DBCanvas\npnpm workspaces + Turborepo"] --> B["apps/"]
    A --> C["packages/"]
    A --> D["doc/"]
    A --> E[".github/workflows/"]

    B --> B1["apps/web\nNext.js 14 App Router"]

    C --> C1["packages/parsers\n@dbcanvas/parsers"]
    C --> C2["packages/ui\n@dbcanvas/ui"]

    B1 -.->|importa| C1
    B1 -.->|importa| C2

    E --> E1["ci.yml"]
    E --> E2["snyk.yml"]
    E --> E3["sonarqube.yml"]
```

| Paquete | Responsabilidad | Lenguaje |
| :-- | :-- | :-- |
| `packages/parsers` | Parsers puros: SQL DDL → SchemaModel, JSON Schema → SchemaModel. Sin dependencias de browser ni Node.js. Testeables con Vitest de forma aislada. | TypeScript |
| `packages/ui` | Componentes React compartidos: `DiagramViewer`, `CodeEditor`, `TableNode`, `RelationEdge`, `VersionPanel` | TypeScript / React |
| `apps/web` | Next.js 14 App Router. Integra parsers, React Flow, Supabase Auth/DB/Realtime, API Routes para persistencia. | TypeScript |

### 2.3 Estructura interna de apps/web

apps/web/
├── app/
│ ├── (auth)/
│ │ ├── login/page.tsx ← Supabase Auth UI
│ │ └── register/page.tsx
│ ├── dashboard/page.tsx ← Lista de proyectos
│ ├── editor/[id]/page.tsx ← Canvas principal
│ ├── share/[token]/page.tsx ← Vista pública solo lectura
│ └── layout.tsx
├── components/
│ ├── canvas/
│ │ ├── TableNode.tsx ← Nodo React Flow personalizado
│ │ ├── RelationEdge.tsx ← Edge con cardinalidad
│ │ └── DiagramCanvas.tsx ← React Flow wrapper
│ ├── editor/
│ │ ├── MonacoEditor.tsx ← Monaco con syntax SQL
│ │ └── EditorPanel.tsx ← Panel izquierdo
│ └── versions/
│ ├── VersionPanel.tsx ← Historial de commits
│ └── VersionDiff.tsx ← Comparación split-view
├── lib/
│ ├── db/
│ │ ├── schema.ts ← Drizzle schema
│ │ └── client.ts ← Drizzle + Supabase
│ ├── supabase/
│ │ ├── client.ts ← Browser client
│ │ ├── server.ts ← Server client (SSR)
│ │ └── realtime.ts ← Realtime subscriptions
│ └── parsers/
│ └── index.ts ← Re-export @dbcanvas/parsers
└── app/api/
├── diagrams/route.ts ← GET/POST diagramas
├── diagrams/[id]/route.ts ← GET/PUT/DELETE
├── versions/route.ts ← POST commit
└── share/route.ts ← Generar token público


***

## 3. Metas y Restricciones Arquitectónicas

| Meta / Restricción | Descripción |
| :-- | :-- |
| **Parseo client-side** | Los parsers SQL DDL y JSON Schema se ejecutan 100% en el navegador. Ningún schema del usuario se envía al servidor durante el parseo. |
| **Solo lectura de BD** | El sistema nunca modifica la base de datos del usuario. Los parsers trabajan sobre texto DDL, no sobre conexiones live. |
| **Sin backend propio** | La Web App usa exclusivamente Next.js API Routes + Supabase. No requiere servidor Go ni infraestructura adicional. |
| **Realtime opt-in** | La sincronización en tiempo real se activa solo cuando hay múltiples usuarios con el mismo diagrama abierto. No consume recursos en sesiones individuales. |
| **Sin vendor lock-in** | Drizzle ORM sobre PostgreSQL estándar permite migrar de Supabase a cualquier instancia PostgreSQL con un `pg_dump`. |
| **Extensibilidad de parsers** | Agregar soporte para un nuevo motor SQL = implementar un parser que retorne `SchemaModel`. No se modifica React Flow ni la capa de UI. |
| **Deploy reproducible** | Docker Compose garantiza que el entorno de producción en VPS sea idéntico al de desarrollo local. |

***

## 4. Vista Lógica

### 4.1 Diagrama de Clases — SchemaModel

```mermaid
classDiagram
    class SchemaModel {
        +tables: Table[]
        +relations: Relation[]
        +sourceType: 'sql' | 'json'
        +dialect: 'postgresql' | 'mysql' | 'mssql' | 'json'
    }

    class Table {
        +id: string
        +name: string
        +schema: string
        +columns: Column[]
        +position: Position
    }

    class Column {
        +name: string
        +type: string
        +isPrimaryKey: boolean
        +isForeignKey: boolean
        +isNullable: boolean
        +defaultValue: string | null
        +references: Reference | null
    }

    class Relation {
        +id: string
        +sourceTable: string
        +sourceColumn: string
        +targetTable: string
        +targetColumn: string
        +cardinality: 'one-to-one' | 'one-to-many' | 'many-to-many'
    }

    class Reference {
        +table: string
        +column: string
    }

    class Position {
        +x: number
        +y: number
    }

    SchemaModel "1" --> "n" Table
    SchemaModel "1" --> "n" Relation
    Table "1" --> "n" Column
    Column "0..1" --> "1" Reference
    Table "1" --> "1" Position
```

### 4.2 Diagrama de Clases — Entidades Supabase (Drizzle Schema)

```mermaid
classDiagram
    class users {
        +id: uuid PK
        +email: string
        +name: string
        +avatar_url: string
        +created_at: timestamp
    }

    class projects {
        +id: uuid PK
        +owner_id: uuid FK
        +name: string
        +description: string
        +created_at: timestamp
    }

    class collaborators {
        +project_id: uuid FK
        +user_id: uuid FK
        +role: owner|editor|viewer
    }

    class diagrams {
        +id: uuid PK
        +project_id: uuid FK
        +name: string
        +flow_json: jsonb
        +mermaid_string: text
        +source_type: sql|json
        +share_token: string
        +created_at: timestamp
        +updated_at: timestamp
    }

    class diagram_versions {
        +id: uuid PK
        +diagram_id: uuid FK
        +version_number: int
        +flow_json: jsonb
        +message: string
        +created_by: uuid FK
        +created_at: timestamp
    }

    users "1" --> "n" projects : owner_id
    projects "1" --> "n" collaborators
    users "1" --> "n" collaborators
    projects "1" --> "n" diagrams
    diagrams "1" --> "n" diagram_versions
    users "1" --> "n" diagram_versions : created_by
```

### 4.3 Interacción — Flujo de Parseo y Render

```mermaid
sequenceDiagram
    participant U as Usuario
    participant Monaco as Monaco Editor
    participant Parser as @dbcanvas/parsers
    participant RF as React Flow Canvas
    participant SB as Supabase PostgreSQL

    U->>Monaco: Pega o escribe SQL DDL / JSON Schema
    Monaco->>Parser: Texto (debounce 300ms)
    Parser->>Parser: Tokenizar → AST → SchemaModel
    Parser->>RF: SchemaModel {tables, relations}
    RF->>RF: SchemaModel → TableNodes + RelationEdges
    RF->>U: Diagrama ERD interactivo renderizado

    Note over U,RF: El parseo ocurre 100% en el browser

    U->>RF: Arrastra tablas, ajusta posiciones
    U->>SB: Click "Guardar"
    RF->>SB: POST /api/diagrams {flow_json, mermaid_string}
    SB-->>U: Confirmación guardado
```

### 4.4 Interacción — Colaboración Realtime

```mermaid
sequenceDiagram
    participant A as Usuario A
    participant B as Usuario B
    participant RF as React Flow (ambos)
    participant SB as Supabase Realtime

    A->>RF: Abre editor/[diagram-id]
    B->>RF: Abre editor/[diagram-id]
    RF->>SB: Subscribe canal 'diagram:{id}'

    A->>RF: Mueve tabla "users" a (x:200, y:300)
    RF->>SB: Broadcast {type: 'node_move', nodeId: 'users', position: {x:200,y:300}, user: 'A'}
    SB->>B: Recibe broadcast
    B->>RF: Actualiza posición nodo 'users'

    Note over A,B: Latencia < 500ms

    A->>RF: Cursor en posición (x:450, y:120)
    RF->>SB: Broadcast {type: 'cursor', position: {x:450,y:120}, user: 'A', color: '#3B82F6'}
    SB->>B: Recibe cursor de A
    B->>RF: Muestra cursor con nombre "Jefferson"
```

### 4.5 Interacción — Version Control

```mermaid
sequenceDiagram
    participant U as Usuario
    participant UI as Editor UI
    participant API as Next.js API Route
    participant DB as Supabase PostgreSQL

    U->>UI: Click "Guardar versión"
    UI->>U: Modal: ingresar mensaje de commit
    U->>UI: "Agrego tabla inventario y relaciones"
    UI->>API: POST /api/versions {diagram_id, flow_json, message}
    API->>DB: SELECT MAX(version_number) WHERE diagram_id = X
    DB-->>API: version_number = 3
    API->>DB: INSERT diagram_versions {version_number: 4, flow_json, message, created_by}
    DB-->>API: Version 4 creada
    API-->>UI: {version: 4, created_at: ...}
    UI->>U: Toast "Versión 4 guardada"

    Note over U,DB: Para restaurar versión anterior

    U->>UI: Click en Versión 2 → "Restaurar"
    UI->>API: GET /api/versions/{version_id}
    API->>DB: SELECT flow_json WHERE id = version_id
    DB-->>API: flow_json de versión 2
    API-->>UI: flow_json
    UI->>UI: Carga flow_json en React Flow
    UI->>API: POST /api/versions (auto-backup versión actual antes de restaurar)
    UI->>U: Canvas restaurado a Versión 2
```

***

## 5. Vista de Procesos

### 5.1 Cobertura de Tipos de Base de Datos

| Categoría | Motor | Mecanismo de entrada | Cómo genera el diagrama |
| :-- | :-- | :-- | :-- |
| **Relacional** | PostgreSQL 14+ | Parser SQL DDL client-side | ERD clásico: tablas, columnas, PKs, FKs, cardinalidad |
| **Relacional** | SQL Server / T-SQL | Parser T-SQL client-side | ERD con soporte de tipos NVARCHAR, IDENTITY, UNIQUEIDENTIFIER |
| **Relacional** | MySQL 8 / MariaDB | Parser MySQL DDL client-side | ERD con tipos ENUM, AUTO_INCREMENT, ENGINE |
| **Documental / NoSQL** | MongoDB, CouchDB | Parser JSON Schema client-side | ERD de colecciones: campos como atributos, tipos inferidos |
| **Key-Value** | Redis, DynamoDB | Parser JSON Schema (definición manual) | Diagrama de stores con key/value types |

### 5.2 Pipeline de Parseo SQL Multi-Dialecto

```mermaid
graph TD
    A[Texto DDL ingresado] --> B{Detectar dialecto}
    B -->|CREATE TABLE con IDENTITY| C[SQL Server Parser]
    B -->|CREATE TABLE con AUTO_INCREMENT / ENGINE| D[MySQL Parser]
    B -->|CREATE TABLE estándar / SERIAL / UUID| E[PostgreSQL Parser]
    B -->|Objeto JSON / array| F[JSON Schema Parser]

    C --> G[SchemaModel]
    D --> G
    E --> G
    F --> G

    G --> H[React Flow Nodes]
    G --> I[React Flow Edges]
    H --> J[Canvas renderizado]
    I --> J
```

### 5.3 Ciclo de vida de un diagrama

```mermaid
stateDiagram-v2
    [*] --> Nuevo: Usuario crea diagrama
    Nuevo --> Editando: Pega DDL o JSON
    Editando --> Editando: Modifica SQL (debounce)
    Editando --> Guardado: Click "Guardar"
    Guardado --> Editando: Continúa editando
    Guardado --> Versionado: Click "Guardar versión"
    Versionado --> Editando: Continúa editando
    Versionado --> Restaurado: Restaura versión anterior
    Restaurado --> Editando: Continúa editando
    Guardado --> Compartido: Activa link público
    Compartido --> [*]: Viewer externo accede (solo lectura)
```

***

## 6. Vista de Despliegue

### 6.1 Opción A — VPS con Docker + Nginx

```mermaid
graph TD
    subgraph "Internet"
        U[Usuario / Navegador]
    end

    subgraph "VPS Ubuntu 22.04"
        N[Nginx\nReverse Proxy + SSL]
        W["Container: dbcanvas-web\nNext.js 14 :3000"]
    end

    subgraph "Supabase Cloud"
        DB[(PostgreSQL\nDrizzle Schema)]
        AUTH[Auth Service\nJWT + OAuth]
        RT[Realtime Service\nWebSocket]
    end

    U -->|HTTPS :443| N
    N -->|HTTP :3000| W
    W -->|REST API| DB
    W -->|Auth API| AUTH
    W -->|WebSocket| RT
```

**Stack de contenedores:**

```yaml
# docker-compose.yml
services:
  web:       # Next.js build standalone → puerto 3000
  nginx:     # Reverse proxy + SSL Let's Encrypt → puertos 80/443
```

### 6.2 Opción B — Vercel (deploy simplificado)

```mermaid
graph TD
    subgraph "Vercel Edge Network"
        V[Next.js App\nVercel Serverless]
    end

    subgraph "Supabase Cloud"
        DB2[(PostgreSQL)]
        AUTH2[Auth]
        RT2[Realtime]
    end

    U2[Usuario] -->|HTTPS| V
    V -->|REST| DB2
    V -->|Auth| AUTH2
    V -->|WebSocket| RT2
```

### 6.3 Variables de entorno requeridas

| Variable | Descripción | Requerida en |
| :-- | :-- | :-- |
| `NEXT_PUBLIC_SUPABASE_URL` | URL del proyecto Supabase | Web App (browser) |
| `NEXT_PUBLIC_SUPABASE_ANON_KEY` | Anon key pública de Supabase | Web App (browser) |
| `SUPABASE_SERVICE_ROLE_KEY` | Service role key (solo servidor) | API Routes |
| `NEXTAUTH_SECRET` | Secret para firmar sesiones | API Routes |
| `NEXTAUTH_URL` | URL pública del deploy | API Routes |
| `DATABASE_URL` | Connection string PostgreSQL para Drizzle | Migraciones |

***

## 7. Vista de Infraestructura

### 7.1 Diagrama de infraestructura completo

```mermaid
graph LR
    subgraph "Desarrollador"
        DEV[Dev Machine\npnpm dev]
        GH[GitHub Repository]
    end

    subgraph "CI/CD - GitHub Actions"
        CI[ci.yml\nbuild + vitest + playwright]
        SNYK[snyk.yml\nSecurity scan]
        SONAR[sonarqube.yml\nQuality gate]
    end

    subgraph "Producción"
        VPS[VPS / Vercel\nNext.js App]
    end

    subgraph "Supabase Cloud"
        PGDB[(PostgreSQL\n5 tablas Drizzle)]
        SBAUTH[Auth Service]
        SBRT[Realtime\nWebSocket]
        SBST[Storage\navatares]
    end

    DEV -->|git push| GH
    GH --> CI
    GH --> SNYK
    GH --> SONAR
    CI -->|deploy on main| VPS
    VPS --> PGDB
    VPS --> SBAUTH
    VPS --> SBRT
    VPS --> SBST
```

### 7.2 GitHub Actions — Workflows

| Workflow | Trigger | Qué hace |
| :-- | :-- | :-- |
| `ci.yml` | Push a cualquier rama | `pnpm install` → `pnpm build` → `vitest run` → `playwright test` |
| `snyk.yml` | Push a `main` / PRs | Análisis de dependencias con Snyk, falla si hay vulnerabilidades críticas |
| `sonarqube.yml` | Push a `main` | Análisis de calidad de código, quality gate debe pasar (0 bugs, 0 vulnerabilidades) |

### 7.3 Análisis de infraestructura con Terraform

El siguiente código Terraform representa la infraestructura estimada para un deploy en producción sobre un VPS (DigitalOcean Droplet) con Supabase Cloud como servicio gestionado:

```hcl
# terraform/main.tf

terraform {
  required_providers {
    digitalocean = {
      source  = "digitalocean/digitalocean"
      version = "~> 2.0"
    }
  }
}

# VPS para Next.js + Nginx
resource "digitalocean_droplet" "dbcanvas_web" {
  name   = "dbcanvas-web"
  region = "nyc3"
  size   = "s-1vcpu-1gb"   # $6/mes — suficiente para el MVP
  image  = "ubuntu-22-04-x64"

  tags = ["dbcanvas", "production", "web"]
}

# Firewall: solo puertos 80, 443 y 22
resource "digitalocean_firewall" "dbcanvas_fw" {
  name        = "dbcanvas-firewall"
  droplet_ids = [digitalocean_droplet.dbcanvas_web.id]

  inbound_rule {
    protocol         = "tcp"
    port_range       = "80"
    source_addresses = ["0.0.0.0/0", "::/0"]
  }

  inbound_rule {
    protocol         = "tcp"
    port_range       = "443"
    source_addresses = ["0.0.0.0/0", "::/0"]
  }

  inbound_rule {
    protocol         = "tcp"
    port_range       = "22"
    source_addresses = ["0.0.0.0/0"]
  }

  outbound_rule {
    protocol              = "tcp"
    port_range            = "all"
    destination_addresses = ["0.0.0.0/0", "::/0"]
  }
}

# IP estática para el dominio
resource "digitalocean_reserved_ip" "dbcanvas_ip" {
  region = "nyc3"
}

resource "digitalocean_reserved_ip_assignment" "dbcanvas_ip_assign" {
  ip_address = digitalocean_reserved_ip.dbcanvas_ip.ip_address
  droplet_id = digitalocean_droplet.dbcanvas_web.id
}

output "server_ip" {
  value = digitalocean_reserved_ip.dbcanvas_ip.ip_address
}
```

**Estimación de costos mensuales de infraestructura:**

| Recurso | Proveedor | Costo/mes (USD) | Costo/mes (S/.) |
| :-- | :-- | :-- | :-- |
| VPS s-1vcpu-1gb (Next.js + Nginx) | DigitalOcean | $6.00 | S/. 22.50 |
| Supabase PostgreSQL + Auth + Realtime | Supabase Cloud | $0.00 (Free tier) | S/. 0.00 |
| Dominio .com (anual / 12) | Namecheap | $1.08 | S/. 4.05 |
| SSL Let's Encrypt | Let's Encrypt | $0.00 | S/. 0.00 |
| GitHub Actions (2,000 min/mes Free) | GitHub | $0.00 | S/. 0.00 |
| Snyk Free tier | Snyk | $0.00 | S/. 0.00 |
| SonarQube Cloud Free | SonarQube | $0.00 | S/. 0.00 |
| **Total mensual** | | **$7.08** | **S/. 26.55** |

> **Alternativa zero-cost:** Deploy en Vercel Free tier elimina el costo del VPS. La única inversión sería el dominio opcional. Para efectos académicos, el subdominio `.vercel.app` es suficiente.