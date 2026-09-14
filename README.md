# 🤖 RoboTech Backend - Sistema de Gestión de Torneos de Robótica

> **Backend RESTful de alto rendimiento para la administración integral de competencias de robótica, clubes, participantes, inspección técnica de robots, generación automatizada de brackets, cálculo de rankings en tiempo real y reportes analíticos en PDF.**

---

## 📑 Tabla de Contenidos
1. [Descripción General](#-descripción-general)
2. [Arquitectura del Sistema](#-arquitectura-del-sistema)
3. [Stack Tecnológico](#-stack-tecnológico)
4. [Control de Acceso Basado en Roles (RBAC)](#-control-de-acceso-basado-en-roles-rbac)
5. [Módulos y Funcionalidades Clave](#-módulos-y-funcionalidades-clave)
   - [1. Autenticación y Seguridad JWT](#1-autenticación-y-seguridad-jwt)
   - [2. Sistema Anti-Duplicados y Similitud Inteligente](#2-sistema-anti-duplicados-y-similitud-inteligente)
   - [3. Gestión de Clubs y Cupos](#3-gestión-de-clubs-y-cupos)
   - [4. Flujos de Transferencia y Admisión](#4-flujos-de-transferencia-y-admisión)
   - [5. Protocolo de Deshabilitación de Clubs](#5-protocolo-de-deshabilitación-de-clubs)
   - [6. Registro e Inspección Técnica de Robots](#6-registro-e-inspección-técnica-de-robots)
   - [7. Motor de Torneos, Brackets y Matchmaking](#7-motor-de-torneos-brackets-y-matchmaking)
   - [8. Scheduler y Automatización](#8-scheduler-y-automatización)
   - [9. Caché de Alto Rendimiento (Caffeine)](#9-caché-de-alto-rendimiento-caffeine)
   - [10. Vistas SQL y Generación de Reportes PDF](#10-vistas-sql-y-generación-de-reportes-pdf)
6. [Estructura del Proyecto](#-estructura-del-proyecto)
7. [Base de Datos y Vistas Analíticas](#-base-de-datos-y-vistas-analíticas)
8. [Catálogo de Endpoints REST](#-catálogo-de-endpoints-rest)
9. [Variables de Entorno y Configuración](#-variables-de-entorno-y-configuración)
10. [Instalación, Ejecución y Datos de Prueba](#-instalación-ejecución-y-datos-de-prueba)

---

## 📖 Descripción General

**RoboTech Backend** es una plataforma robusta construida con **Spring Boot 3** y **Java 17**, diseñada para coordinar eventos y torneos competitivos de robótica (Mini Sumo, Seguidor de Línea, Combate / BattleBots, etc.).

El sistema orquesta todo el ciclo de vida de una competencia:
- Registro de participantes controlado mediante códigos únicos de invitación.
- Homologación e inspección técnica de robots por categorías y pesos reglamentarios.
- Aprobación de robots y solicitudes de membresía por los directores de club (*Club Owners*).
- Asignación de jueces oficiales por torneo.
- Generación automatizada de llaves y brackets de eliminación directa o calendarios de liga (todos contra todos).
- Registro en vivo de resultados de enfrentamientos con puntuación y efectividad porcentual.
- Generación de reportes formales en formato PDF apoyados en vistas analíticas de base de datos.
- Notificaciones transaccionales vía correo electrónico (Resend).

---

## 🏗️ Arquitectura del Sistema

El backend sigue el patrón arquitectónico por capas (**N-Tier Layered Architecture**) y principios de diseño orientado al dominio, asegurando alta cohesión y bajo acoplamiento:

```mermaid
graph TD
    Client[Clientes Web / Frontend SPA / Swagger UI] -->|HTTP / REST + Bearer JWT| Security[Filtro de Seguridad JWT & CORS]
    
    subgraph Spring Boot 3 Layer
        Security --> Controllers[Capa de Controladores REST]
        Controllers --> Services[Capa de Lógica de Negocio / Servicios]
        
        subgraph Motores Especializados
            Services --> Similarity[Motor de Similitud Jaro-Winkler]
            Services --> BracketEngine[Generador de Brackets & Matchmaking]
            Services --> CacheService[Caffeine Cache - 5s TTL]
            Services --> Scheduler[TorneoScheduler - Tareas Cron]
            Services --> PDFService[Generador de Reportes iText 7]
            Services --> EmailService[Servicio de Emails Resend]
        end
        
        Services --> Repositories[Capa de Persistencia Spring Data JPA]
    end
    
    subgraph Data Layer
        Repositories --> MySQL[(MySQL 8 / Aiven Cloud DB)]
        MySQL --> Views[(Vistas Analíticas SQL)]
        Views --> Repositories
    end
```

### Componentes de la Arquitectura
1. **Security Layer:** Filtro de autenticación sin estado (`JwtAuthenticationFilter`), interceptor de tokens Bearer, encriptación BCrypt y control de acceso granular basado en roles (`@PreAuthorize`).
2. **Controller Layer:** Expone 18 controladores RESTful documentados con especificación OpenAPI / Swagger 3.
3. **Service Layer:** Contiene las reglas de negocio, transacciones atómicas (`@Transactional`), control de cupos, validaciones y lógica de torneos.
4. **Persistence Layer:** Repositorios Spring Data JPA para entidades transaccionales y repositorios dedicados para vistas analíticas de solo lectura.
5. **Caching Layer:** Integración de Caffeine Cache para optimizar la latencia del cálculo de tablas de posiciones en torneos de alto tráfico.

---

## 🛠️ Stack Tecnológico

| Componente | Tecnología | Detalle |
| :--- | :--- | :--- |
| **Lenguaje** | Java 17 | LTS moderna con soporte para records y pattern matching |
| **Framework** | Spring Boot 3.2.0 | Núcleo del backend (Web, Data JPA, Security, Cache, Validation) |
| **Seguridad** | Spring Security 6 + JJWT 0.11.5 | Autenticación JWT stateless con clave HMAC-SHA de 256 bits |
| **Base de Datos** | MySQL 8.0+ | Alojamientos en la nube (Aiven Cloud) con conexión segura SSL |
| **ORM** | Hibernate 6 / Spring Data JPA | Mapeo objeto-relacional y consultas optimizadas |
| **Caché en Memoria** | Caffeine Cache | Almacenamiento temporal de rankings con autoexpiración a 5s |
| **Generación de Reportes** | iText 7.2.5 & Apache POI 5.2.4 | Generación dinámica de reportes ejecutivos en PDF y Excel |
| **Similitud Inteligente** | Apache Commons Text 1.11.0 | Algoritmo Jaro-Winkler para prevención de duplicados |
| **Envío de Correos** | Resend Java SDK 3.1.0 | Envío de correos transaccionales y notificaciones |
| **Documentación API** | Springdoc OpenAPI 2.3.0 | Interfaz Swagger UI interactiva |
| **Construcción** | Apache Maven 3.8+ | Gestión de dependencias y empaquetado JAR |

---

## 👥 Control de Acceso Basado en Roles (RBAC)

El sistema implementa 5 roles jerárquicos y especializados:

| Rol | Descripción | Permisos Principales |
| :--- | :--- | :--- |
| `ROLE_ADMIN` | Superadministrador del sistema | • Crear y gestionar Clubs y Sedes.<br>• Crear Torneos y asignarles un Juez responsable.<br>• Crear usuarios y enviar credenciales automáticas.<br>• Deshabilitar clubs y reubicar o degradar miembros masivamente.<br>• Restablecer emails mediante consulta de DNI.<br>• Generar y descargar reportes globales de torneos y clubs. |
| `ROLE_CLUB_OWNER` | Director / Propietario de Club | • Actualizar datos de su club propio.<br>• Generar códigos de registro para nuevos integrantes (sujeto a cupo).<br>• Aprobar o rechazar robots inscritos por sus competidores.<br>• Autorizar solicitudes de salida de miembros a otros clubs.<br>• Aceptar o rechazar solicitudes de ingreso a su club.<br>• Descargar reporte PDF de rendimiento de su club. |
| `ROLE_JUDGE` | Juez Oficial de Competencia | • Asignado formalmente a torneos por el Administrador.<br>• Seleccionar la modalidad del torneo (`ELIMINATORIA` o `TODOS_CONTRA_TODOS`).<br>• Generar enfrentamientos y llaves de competencia.<br>• Registrar resultados y puntajes oficiales de cada match.<br>• Avanzar ganadores de fase (`OCTAVOS` → `CUARTOS` → `SEMIFINAL` → `FINAL`).<br>• Finalizar oficialmente el torneo. |
| `ROLE_COMPETITOR` | Competidor Inscrito en Club | • Registrar robots con especificaciones y fotos.<br>• Inscribir sus robots aprobados en torneos acordes a su categoría.<br>• Solicitar transferencia a otro club.<br>• Consultar brackets, resultados y rankings en tiempo real. |
| `ROLE_USER` | Usuario registrado sin Club | • Perfil básico tras registro independiente o degradación.<br>• Solicitar ingreso a un club disponible que tenga cupos libres. |

---

## ⚙️ Módulos y Funcionalidades Clave

### 1. Autenticación y Seguridad JWT
- **Registro con código:** Los competidores deben registrarse proporcionando un código único emitido por un Club Owner o Admin. El código garantiza que el usuario pertenezca a un club con cupos disponibles.
- **Tokens Bearer Stateless:** Al iniciar sesión (`POST /api/auth/login`), se retorna un JWT firmado con vigencia de 24 horas (`86400000 ms`), que contiene el email, roles y DNI del usuario.
- **Endpoint `/api/auth/me`:** Permite al frontend obtener el estado fresco del usuario directamente de la base de datos (vital cuando sus roles o club cambian tras una transferencia o degradación).
- **Recuperación de contraseña:** Flujo seguro mediante token con expiración temporal enviado por correo a través de Resend.

### 2. Sistema Anti-Duplicados y Similitud Inteligente
Implementado en `SimilarityService` mediante el algoritmo de **Jaro-Winkler**:
- **Detección de emails similares:** Evalúa la parte local (`local-part`) y compara con dominio idéntico para evitar typos o intentos de suplantación (umbral `85%`).
- **Nombres y Apellidos:** Evita registros duplicados con nombres fonética u ortográficamente similares (umbral `80%`).
- **Robots, Torneos, Categorías y Sedes:** Validación previa a la inserción para evitar nombres repetidos o confusos dentro del sistema.
- **Validación estricta de DNI:** Expresión regular que exige exactamente 8 dígitos numéricos peruanos.

### 3. Gestión de Clubs y Cupos
- Los clubs poseen límite máximo de miembros configurado por defecto en 16 (`maxParticipantes`).
- Cálculo dinámico de vacantes disponibles (`cuposDisponibles`).
- Solo el Administrador puede fundar clubs y asignar a su `owner`.
- El Owner gestiona la lista de miembros y genera códigos de invitación solo si hay cupo disponible.

### 4. Flujos de Transferencia y Admisión
El sistema ofrece dos flujos de integración:
1. **Admisión de Usuario Nuevo (`INGRESO_NUEVO`):**
   - Un usuario con `ROLE_USER` solicita vacante en un club.
   - Si el Owner del club acepta, el usuario se asocia al club y es promovido automáticamente a `ROLE_COMPETITOR`.
2. **Transferencia entre Clubs (`TRANSFERENCIA`):**
   - **Paso 1:** El competidor solicita el traslado a otro club.
   - **Paso 2:** El Owner del club actual aprueba o deniega la liberación (`PENDIENTE_SALIDA` → `PENDIENTE_INGRESO`).
   - **Paso 3:** El Owner del club receptor aprueba o rechaza el ingreso. Al aprobar, el competidor se transfiere de forma segura.

### 5. Protocolo de Deshabilitación de Clubs
Permite al Administrador dar de baja un club inactivo o sancionado:
- **Paso 1:** Creación del expediente de deshabilitación y notificación por correo a todos los miembros con plazo límite.
- **Paso 2 (Reubicación Masiva):** El Admin puede canalizar en bloque a los miembros a un club destino que posea cupos suficientes.
- **Paso 3 (Degradación Segura):** A los miembros no reubicados se les remueven los roles `ROLE_COMPETITOR` o `ROLE_CLUB_OWNER`, se les asigna `ROLE_USER`, se desvinculan del club y sus robots en revisión pasan a estado `RECHAZADO`.

### 6. Registro e Inspección Técnica de Robots
- Cada robot cuenta con un código alfanumérico único generado automáticamente (ej: `ROB-A1B2C3D4`).
- Validación de peso máximo frente al límite reglamentario de la categoría.
- Almacenamiento de fotos técnicas y especificaciones (microcontrolador, sensores, motores).
- Flujo de estados: `PENDIENTE` → `APROBADO` (solo robots aprobados por el Club Owner pueden competir) o `RECHAZADO`.

### 7. Motor de Torneos, Brackets y Matchmaking
El núcleo de competencias (`TorneoService`) gestiona torneos por categoría y sede:

```
[ Torneo: PENDIENTE ]
        │  (Admin inicia o Scheduler activa por fecha)
        ▼
[ Torneo: ACTIVO ] ────► Juez Asigna Modalidad
                              │
             ┌────────────────┴────────────────┐
             ▼                                 ▼
      [ ELIMINATORIA ]               [ TODOS CONTRA TODOS ]
      • Exige 2, 4, 8 o 16 robots     • Todos contra todos (Liga)
      • Fases: OCTAVOS, CUARTOS,      • 3 pts victoria, 1 pt empate
        SEMIFINAL, FINAL              • Cómputo de efectividad %
      • Prohibido el empate           • Tabla acumulada
      • Avance dinámico de llaves
             │                                 │
             └────────────────┬────────────────┘
                              ▼
                      [ FINALIZACIÓN ]
                      • Desalojo de caché de ranking
                      • Archivo histórico
                      • Generación de reporte PDF
```

- **Validación estricta de potencias de 2:** Para llaves de eliminación, se restringe a 2, 4, 8 o 16 participantes para garantizar brackets simétricos sin *byes*.
- **Puntuación Reglamentaria:**
  - Victoria: **+3 puntos**
  - Empate: **+1 punto** (únicamente válido en liga *Todos Contra Todos*)
  - Derrota: **0 puntos**
- **Efectividad Porcentual:**
  $$\text{Efectividad} = \frac{(\text{Ganados} \times 3) + \text{Empatados}}{(\text{Partidos Jugados} \times 3)} \times 100$$

### 8. Scheduler y Automatización
`TorneoScheduler` ejecuta rutinas en segundo plano mediante expresiones Cron:
- **`0 * * * * ?` (Cada minuto):** Evalúa torneos en estado `PENDIENTE` con activación programada activada (`activacionAutomatica = true`) cuya fecha haya llegado, poniéndolos en `ACTIVO`.
- **`0 */5 * * * ?` (Cada 5 minutos):** Emite trazas en log con el conteo de torneos que iniciarán en la hora entrante.
- **`0 0 8 * * ?` (Diariamente a las 8 AM):** Genera un informe resumido en logs del total de torneos pendientes, activos y cerrados.

### 9. Caché de Alto Rendimiento (Caffeine)
- El ranking en vivo de un torneo se calcula y almacena en caché (`@Cacheable(value = "ranking", key = "'torneo_' + #torneoId")`) con un TTL de **5 segundos**.
- Esto previene saturación en base de datos frente a miles de solicitudes simultáneas en pantallas del evento o transmisiones en directo.
- **Evicción Inmediata (`@CacheEvict`):** La caché se invalida inmediatamente cuando un juez registra un nuevo resultado o cuando el torneo se da por finalizado.

### 10. Vistas SQL y Generación de Reportes PDF
El sistema cuenta con un motor de reportería profesional implementado con **iText 7**:
- `PDFReportService` consume directamente **Vistas de MySQL**, garantizando que el PDF se construya con datos pre-agregados en milisegundos.
- Emite documentos PDF formateados con cabeceras, paleta cromática de la marca, tablas paginadas, sellos de tiempo y firma digital de resultados.

---

## 🗄️ Base de Datos y Vistas Analíticas

El esquema de persistencia se complementa con 5 vistas SQL optimizadas (`db/migration/V1__create_views.sql`):

```mermaid
erDiagram
    USERS ||--o{ ROBOTS : "posee"
    USERS }o--|| CLUBS : "pertenece a"
    ROBOTS }o--|| CATEGORIAS : "clasificado en"
    TORNEOS }o--|| CATEGORIAS : "pertenece a"
    TORNEOS }o--|| SEDES : "se realiza en"
    TORNEOS ||--o{ PARTICIPANTES : "inscribe"
    TORNEOS ||--o{ ENFRENTAMIENTOS : "organiza"
    PARTICIPANTES }o--|| ROBOTS : "compite con"
    PARTICIPANTES }o--|| USERS : "representa a"
    ENFRENTAMIENTOS }o--|| PARTICIPANTES : "participante 1 y 2"
```

### Vistas SQL Implementadas:
1. `vista_torneos_completa`: Agregación de torneo, categoría, sede, juez designado, cantidad total de participantes y conteo de enfrentamientos pendientes vs completados.
2. `vista_participantes_detalle`: Relación participante-robot-usuario-club, cómputo de partidos ganados/empatados/perdidos y cálculo de efectividad porcentual.
3. `vista_ranking_general`: Genera el ranking dinámico por torneo utilizando funciones de ventana SQL (`ROW_NUMBER() OVER (PARTITION BY p.torneo_id ORDER BY p.puntuacion_total DESC, p.partidos_ganados DESC)`).
4. `vista_enfrentamientos_resultado`: Cruce de participantes, robots, clubes, jueces y determinación del ganador por enfrentamiento.
5. `vista_estadisticas_club`: Métricas globales por club: total miembros, robots registrados, victorias, derrotas, empates, puntos acumulados y trofeos ganados en el historial.

---

## 📂 Estructura del Proyecto

```text
com.robotech/
├── RobotechBackendApplication.java    # Clase principal de arranque Spring Boot
│
├── config/                            # Clases de configuración
│   ├── ApplicationConfig.java         # AuthenticationProvider, UserDetailsService
│   ├── CacheConfig.java               # Configuración de Caffeine Cache
│   ├── DataInitializer.java           # Seeder de datos de desarrollo (!prod)
│   ├── SchedulerConfig.java           # Habilitación de tareas programadas
│   ├── SecurityConfig.java            # Configuración de Spring Security, CORS y filtros
│   ├── SwaggerConfig.java             # Configuración de OpenAPI 3
│   └── ValidationConfig.java          # Validadores y utilitarios
│
├── controllers/                       # Controladores RESTful (18 controladores)
│   ├── AdminController.java           # Altas de usuarios administrativos y credenciales
│   ├── AuthController.java            # Login, registro con código, perfil /me
│   ├── CategoriaController.java       # Gestión de categorías de robótica
│   ├── ClubController.java            # CRUD de clubs y consulta de integrantes
│   ├── ClubDeshabilitacionController.java # Proceso de baja y reubicación de clubs
│   ├── CodigoRegistroController.java  # Emisión y validación de códigos de invitación
│   ├── EmailResetController.java      # Restablecimiento de correos vía DNI
│   ├── FileUploadController.java      # Subida de fotos de robots y avatares
│   ├── HealthController.java          # Endpoint de chequeo de salud / ping
│   ├── HistorialController.java       # Archivo histórico de campeones y torneos
│   ├── PDFReportController.java       # Descarga de reportes PDF de torneos y clubs
│   ├── PasswordResetController.java   # Recuperación de contraseña por token/email
│   ├── RobotController.java           # Registro y aprobación técnica de robots
│   ├── RoleController.java            # Consulta de roles del sistema
│   ├── SedeController.java            # Gestión de sedes y recintos deportivos
│   ├── TorneoController.java          # Ciclo de vida de torneos, brackets y resultados
│   ├── TransferenciaController.java   # Solicitudes de transferencia e ingresos a clubs
│   └── UserController.java            # Consulta y actualización de usuarios
│
├── dto/                               # Data Transfer Objects (Peticiones y Respuestas)
│   ├── AuthResponse.java, LoginRequest.java, RegisterRequest.java
│   ├── CreateTorneoRequest.java, EnfrentamientoDTO.java, RankingDTO.java
│   ├── SolicitudTransferenciaDTO.java, ClubDeshabilitacionDTO.java, etc.
│
├── exception/                         # Manejo centralizado de errores
│   └── GlobalExceptionHandler.java    # Captura y formateo de excepciones HTTP
│
├── models/                            # Entidades JPA y modelos de dominio
│   ├── User.java, Role.java, Club.java, Sede.java, Categoria.java
│   ├── Robot.java, Torneo.java, Participante.java, Enfrentamiento.java
│   ├── CodigoRegistro.java, SolicitudTransferencia.java, ClubDeshabilitacion.java
│   ├── PasswordResetToken.java, EmailResetToken.java, HistorialTorneo.java
│   └── views/                         # Mapeos JPA de Vistas SQL (Read-Only)
│       ├── VistaTorneoCompleta.java, VistaParticipanteDetalle.java
│       ├── VistaRankingGeneral.java, VistaEnfrentamientoResultado.java
│       └── VistaEstadisticasClub.java
│
├── repositories/                      # Repositorios JPA y vistas
│   ├── UserRepository.java, TorneoRepository.java, RobotRepository.java, etc.
│   └── views/                         # Repositorios de vistas de base de datos
│
├── security/                          # Seguridad de bajo nivel
│   ├── AuthService.java               # Lógica de login, hash y tokens
│   ├── JwtAuthenticationFilter.java   # Filtro que intercepta peticiones HTTP
│   └── JwtService.java                # Emisión, decodificación y validación de JWT
│
└── services/                          # Servicios con lógica de negocio
    ├── TorneoService.java             # Motor de brackets, modalidades y resultados
    ├── RankingService.java            # Cómputo de tablas y gestión de caché
    ├── SimilarityService.java         # Detección inteligente de duplicados (Jaro-Winkler)
    ├── TransferenciaService.java      # Gestión del flujo de pases entre clubs
    ├── ClubDeshabilitacionService.java # Lógica de degradación y reubicación de clubs
    ├── PDFReportService.java          # Renderizado de reportes PDF con iText 7
    ├── EmailService.java              # Integración con API de Resend
    ├── TorneoScheduler.java           # Automatización de torneos programados
    ├── RobotService.java, ClubService.java, etc.
```

---

## 📡 Catálogo de Endpoints REST

A continuación se presenta un resumen de los endpoints principales de la API:

### 🔐 Autenticación y Cuentas (`/api/auth`)
- `POST /api/auth/login` - Iniciar sesión (retorna token JWT y perfil).
- `POST /api/auth/register` - Registrar competidor mediante código de club (soporta `multipart/form-data` para avatar).
- `GET /api/auth/me` - Obtener datos y roles actualizados del usuario autenticado.
- `POST /api/auth/password/forgot` - Solicitar enlace de recuperación de contraseña.
- `POST /api/auth/password/reset` - Restablecer contraseña con token de verificación.

### 🏆 Torneos y Competencias (`/api/torneos`)
- `GET /api/torneos` - Listar todos los torneos (Público).
- `GET /api/torneos/activos` - Listar torneos en curso (Público).
- `GET /api/torneos/{id}/bracket` - Visualizar llaves o calendario de enfrentamientos (Público).
- `GET /api/torneos/{id}/ranking` - Visualizar ranking en tiempo real (Caché Caffeine 5s).
- `POST /api/torneos` - Crear torneo y programar activación (Solo `ADMIN`).
- `POST /api/torneos/{id}/unirse` - Inscribir robot aprobado en torneo (Solo `COMPETITOR`).
- `POST /api/torneos/{id}/iniciar` - Poner torneo en estado ACTIVO (Solo `ADMIN`).
- `POST /api/torneos/{id}/asignar-modalidad` - Definir modalidad (`ELIMINATORIA` o `TODOS_CONTRA_TODOS`) (Solo `JUDGE` asignado).
- `POST /api/torneos/{id}/generar-enfrentamientos` - Generar bracket y matches (Solo `JUDGE` asignado).
- `PUT /api/torneos/{id}/enfrentamientos/{enfId}/resultado` - Cargar puntos oficiales (Solo `JUDGE` asignado).
- `POST /api/torneos/{id}/avanzar-ganadores` - Generar siguiente ronda o finalizar torneo (Solo `JUDGE` asignado).

### 🤖 Robots (`/api/robots`)
- `POST /api/robots` - Registrar nuevo robot para evaluación (Solo `COMPETITOR`).
- `GET /api/robots/mis-robots` - Listar robots propios (Solo `COMPETITOR`).
- `GET /api/robots/mi-club` - Listar robots de los miembros del club (Solo `CLUB_OWNER`).
- `GET /api/robots/mi-club/pendientes` - Listar robots pendientes de revisión (Solo `CLUB_OWNER`).
- `PUT /api/robots/{id}/aprobar` - Aprobar robot para que pueda participar en torneos (Solo `CLUB_OWNER`).
- `PUT /api/robots/{id}/rechazar` - Rechazar robot con motivo técnico (Solo `CLUB_OWNER`).

### 🛡️ Clubs de Robótica (`/api/clubs`)
- `GET /api/clubs` - Listar todos los clubs y sus vacantes disponibles (Público).
- `POST /api/clubs` - Crear nuevo club y asignar dueño (Solo `ADMIN`).
- `GET /api/clubs/my-club` - Consultar datos del propio club (Solo `CLUB_OWNER`).
- `GET /api/clubs/my-club/miembros` - Listar competidores miembros (Solo `CLUB_OWNER`).
- `PUT /api/clubs/my-club` - Modificar información institucional (Solo `CLUB_OWNER`).

### 🔄 Pases y Transferencias (`/api/transferencias`)
- `POST /api/transferencias/solicitar-ingreso` - Solicitar unión a un club (Para `USER` sin club).
- `POST /api/transferencias/solicitar` - Solicitar cambio de club (Para `COMPETITOR`).
- `GET /api/transferencias/mis-solicitudes` - Consultar historial de peticiones del usuario.
- `GET /api/transferencias/pendientes-salida` - Solicitudes que esperan salida (Para `CLUB_OWNER`).
- `GET /api/transferencias/pendientes-ingreso` - Solicitudes que esperan ingreso (Para `CLUB_OWNER`).
- `PUT /api/transferencias/{id}/procesar-salida` - Aprobar/Rechazar salida (Para `CLUB_OWNER` de origen).
- `PUT /api/transferencias/{id}/procesar-ingreso` - Aprobar/Rechazar admisión (Para `CLUB_OWNER` de destino).

### 📄 Reportes PDF (`/api/reportes`)
- `GET /api/reportes/torneos/{id}/pdf` - Descargar informe completo de torneo (`ADMIN`, `JUDGE`, `CLUB_OWNER`).
- `GET /api/reportes/torneos/{id}/ranking/pdf` - Descargar tabla final de posiciones en PDF.
- `GET /api/reportes/clubs/{id}/pdf` - Descargar informe de rendimiento histórico del club (`ADMIN`, `CLUB_OWNER`).
- `GET /api/reportes/torneos/pdf` - Descargar sumario global de torneos (`ADMIN`).
- `GET /api/reportes/clubs/pdf` - Descargar ranking general de clubes (`ADMIN`).

---

## ⚙️ Variables de Entorno y Configuración

El proyecto se configura mediante variables de entorno en el archivo `src/main/resources/application.properties`:

| Variable | Descripción | Valor por Defecto |
| :--- | :--- | :--- |
| `DB_URL` | URL JDBC de conexión a MySQL | `jdbc:mysql://...` (Aiven Cloud con SSL) |
| `DB_USERNAME` | Usuario de base de datos | `avnadmin` |
| `DB_PASSWORD` | Contraseña de base de datos | *(Obligatorio)* |
| `PORT` | Puerto de escucha del servidor | `8080` (o asignado por Render/Heroku) |
| `FRONTEND_URL` | URL de la aplicación frontend para CORS | `https://frontendrobotech-gfx4.onrender.com` |
| `RESEND_API_KEY` | Llave de API para el servicio Resend | *(Obligatorio para emails)* |
| `application.security.jwt.secret-key` | Clave secreta hexadecimal para firma JWT | Configurada en properties |
| `application.security.jwt.expiration` | Tiempo de vida del JWT en ms | `86400000` (24 horas) |

---

## 🚀 Instalación, Ejecución y Datos de Prueba

### Requisitos Previos
- **Java JDK 17** o superior instalado.
- **Apache Maven 3.8+** instalado.
- Servidor de base de datos **MySQL 8.0+** accesible.

### Pasos para Ejecutar Localmente

1. **Clonar el repositorio:**
   ```bash
   git clone https://github.com/JorgeRuiz20/BackendRobotech.git
   cd backrobo-main
   ```

2. **Configurar las variables de entorno:**
   En Windows PowerShell:
   ```powershell
   $env:DB_URL="jdbc:mysql://localhost:3306/robotech?createDatabaseIfNotExist=true&serverTimezone=America/Lima"
   $env:DB_USERNAME="root"
   $env:DB_PASSWORD="tu_password"
   $env:RESEND_API_KEY="re_123456789"
   ```

3. **Compilar y construir el proyecto:**
   ```bash
   mvn clean package -DskipTests
   ```

4. **Iniciar la aplicación:**
   ```bash
   mvn spring-boot:run
   ```

5. **Acceder a la documentación interactiva Swagger UI:**
   Abre tu navegador en: [http://localhost:8080/swagger-ui/index.html](http://localhost:8080/swagger-ui/index.html)

---

### 🔑 Credenciales de Prueba (Perfil `!prod` / DataInitializer)

Al arrancar en un entorno que no sea producción, la clase `DataInitializer` puebla automáticamente la base de datos con un ecosistema completo para pruebas inmediatas:

- **Administrador:**
  - **Email:** `admin@robotech.com`
  - **Contraseña:** `Admin123!`
- **Juez Oficial:**
  - **Email:** `juez1@robotech.com`
  - **Contraseña:** `Juez123!`
- **Directores de Club:**
  - `owner1@robotech.com` (RoboTech Lima) | Contraseña: `Owner123!`
  - `owner2@robotech.com` (MecaTronics) | Contraseña: `Owner123!`
- **Competidores:**
  - `comp1@robotech.com` hasta `comp16@robotech.com` | Contraseña: `Comp123!`
- **Torneo Precargado:**
  - **Nombre:** *Copa Nacional Mini Sumo 2025*
  - **Estado:** `ACTIVO` (Con 16 competidores inscritos y robots aprobados, listo para que el juez asigne la modalidad y genere la llave de eliminación).

---

## 👨‍💻 Autores y Créditos

Proyecto desarrollado por el equipo de ingeniería de **RoboTech**. Diseñado para impulsar el talento en robótica y automatización de competencias a nivel universitario y profesional.

