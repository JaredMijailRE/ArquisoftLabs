# SwArch — Estructura del sistema y propiedades

## 1. Representación gráfica de la estructura del sistema

### 1.1 Vista de despliegue (Docker Compose)

```mermaid
flowchart TB
    subgraph host["Host (localhost)"]
        subgraph docker["Docker Compose"]
            subgraph swarch_mo["swarch-mo (contenedor)"]
                app["Flask app (Python)"]
                app --> |puerto 5000| port_mo
            end
            subgraph swarch_db["swarch-db (contenedor)"]
                mysql["MySQL 8.0"]
                mysql --> |puerto 3306| port_db
            end
            swarch_mo --> |DATABASE_URL| swarch_db
        end
        port_mo["8080:5000"]
        port_db["3306:3306"]
    end
    browser["Cliente (navegador)"] --> |http://localhost:8080| port_mo
```

### 1.2 Vista de capas de la aplicación (arquitectura en capas)

```mermaid
flowchart TB
    subgraph presentation["Capa de presentación"]
        templates["templates/ (base.html, grade_list.html)"]
        grade_controller["controllers/grade_controller.py"]
    end

    subgraph business["Capa de lógica de negocio"]
        grade_service["services/grade_service.py"]
    end

    subgraph data["Capa de acceso a datos"]
        grade_repository["repositories/grade_repository.py"]
    end

    subgraph domain["Capa de dominio / persistencia"]
        grade_model["models/grade.py (Grade, db)"]
        config["config.py (DB_CONFIG)"]
    end

    subgraph infrastructure["Infraestructura"]
        mysql["MySQL (swarch-db)"]
    end

    templates --> grade_controller
    grade_controller --> grade_service
    grade_service --> grade_repository
    grade_repository --> grade_model
    grade_model --> config
    config --> mysql
```

### 1.3 Flujo de datos (petición típica)

```mermaid
sequenceDiagram
    participant U as Usuario/Navegador
    participant C as grade_controller
    participant S as grade_service
    participant R as grade_repository
    participant M as Model (Grade, db)
    participant DB as MySQL

    U->>C: GET / o POST /add o GET /delete/id
    C->>S: list_grades() | create_grade() | delete_grade()
    S->>R: get_all() | add() | delete_by_id()
    R->>M: Grade.query / db.session
    M->>DB: SQL
    DB-->>M: Resultados
    M-->>R: Objetos / confirmación
    R-->>S: Datos
    S-->>C: Datos
    C->>U: render_template() o redirect()
```

### 1.4 Estructura de directorios del proyecto

```
swarch/
├── app.py                 # Punto de entrada, configura Flask y blueprints
├── config.py              # Configuración (DB desde env)
├── docker-compose.yaml    # Orquestación: swarch-mo + swarch-db
├── Dockerfile             # Imagen de la app Python/Flask
├── requirements.txt
├── controllers/
│   └── grade_controller.py   # Rutas y manejo HTTP
├── services/
│   └── grade_service.py     # Casos de uso (listar, crear, eliminar)
├── repositories/
│   └── grade_repository.py  # Acceso a BD (CRUD)
├── models/
│   └── grade.py             # Entidad Grade y SQLAlchemy db
└── templates/
    ├── base.html
    └── grade_list.html
```

---

## 2. Cinco propiedades identificadas del sistema

### 2.1 Arquitectura en capas (Layered Architecture)

El sistema está organizado en capas bien definidas: **presentación** (controladores y plantillas), **lógica de negocio** (servicios), **acceso a datos** (repositorios) y **dominio/persistencia** (modelos y configuración). Cada capa usa solo la capa inferior, lo que facilita el mantenimiento y los cambios (por ejemplo, cambiar la base de datos afecta sobre todo a repositorios y modelos).

### 2.2 Separación de responsabilidades (Separation of Concerns)

Cada componente tiene una responsabilidad clara: los **controladores** solo reciben peticiones, extraen datos y delegan en servicios; los **servicios** orquestan la lógica de negocio sin conocer HTTP ni SQL; los **repositorios** encapsulan las operaciones sobre la base de datos; los **modelos** definen la estructura de los datos. Esto mejora la legibilidad y la posibilidad de probar cada parte por separado.

### 2.3 Contenedorización y orquestación (Containerization & Orchestration)

La aplicación se ejecuta en **Docker**: un contenedor para la app Flask (**swarch-mo**) y otro para MySQL (**swarch-db**). **Docker Compose** define los servicios, la red, las variables de entorno (`DATABASE_URL`) y la dependencia `depends_on: swarch-db`. Esto proporciona un entorno reproducible y aislado, fácil de levantar con `docker-compose up --build`.

### 2.4 Persistencia relacional y ORM (Persistence & ORM)

La persistencia se realiza en **MySQL 8.0** mediante **Flask-SQLAlchemy**. El modelo `Grade` (id, student_name, subject, score) se mapea a la tabla `grades`. La conexión se configura por variable de entorno (`DATABASE_URL`), lo que permite cambiar de entorno (desarrollo/producción) sin modificar código. Las tablas se crean en el arranque con `db.create_all()`.

### 2.5 Acoplamiento débil entre capas (Loose Coupling)

Las capas se comunican mediante interfaces claras: el controlador llama a funciones del servicio; el servicio llama al repositorio; el repositorio usa el modelo y la sesión de SQLAlchemy. No hay dependencias circulares ni acceso directo a la base de datos desde la presentación. Esto permite sustituir implementaciones (por ejemplo, otro repositorio o otro almacenamiento) con un impacto limitado en el resto del sistema.

---

**Resumen:** El proyecto **swarch** es una aplicación web en Flask que gestiona calificaciones, desplegada con Docker Compose y organizada en capas (controladores, servicios, repositorios, modelos), con persistencia en MySQL y bajo acoplamiento entre componentes.
