# 🤖 RoboTech Backend - Guía Rápida y Documentación

> **Nota:** La documentación principal y detallada del proyecto ha sido consolidada en [README.md](file:///c:/Users/EDU/Desktop/backrobo-main/README.md).

---

## 📌 Resumen del Proyecto

**RoboTech Backend** es una plataforma RESTful desarrollada en **Spring Boot 3.2.0** y **Java 17** para la gestión integral de competencias y torneos de robótica (Mini Sumo, Seguidor de Línea, Combate, etc.).

### Capacidades Clave:
1. **Control de Acceso Basado en Roles (RBAC):**
   - `ROLE_ADMIN`: Administración global de clubes, sedes, categorías, usuarios y deshabilitaciones.
   - `ROLE_CLUB_OWNER`: Gestión de su club, aprobación/rechazo de robots de sus competidores, pases y emisión de códigos de invitación.
   - `ROLE_JUDGE`: Oficialización de torneos, asignación de modalidad (`ELIMINATORIA` o `TODOS_CONTRA_TODOS`), registro de puntajes en tiempo real y avance de llaves.
   - `ROLE_COMPETITOR`: Registro de robots con especificaciones técnicas, inscripción a torneos aprobados y solicitud de transferencias entre clubs.
   - `ROLE_USER`: Usuario base con capacidad de solicitar admisión a un club con cupos libres.

2. **Motor de Torneos y Brackets:**
   - Brackets de eliminación directa validados a potencias de 2 (2, 4, 8, 16 participantes) con rondas desde `OCTAVOS` hasta `FINAL`.
   - Modalidad de liga / todos contra todos.
   - Algoritmo de puntuación reglamentaria (3 pts por victoria, 1 pt por empate en liga, 0 pts por derrota).
   - Cálculo de efectividad porcentual en vivo.

3. **Caché y Alto Rendimiento:**
   - **Caffeine Cache** para la tabla de posiciones con TTL de 5 segundos e invalidación reactiva ante eventos de puntuación o finalización.

4. **Automatización y Tareas Cron:**
   - **TorneoScheduler:** Tarea cron periódica para activación automática de torneos programados por fecha.

5. **Detección Inteligente Anti-Duplicados:**
   - **SimilarityService:** Algoritmo Jaro-Winkler para prevenir colisión de nombres de robots, torneos, clubes y cuentas de correo.

6. **Vistas SQL y Reportes PDF:**
   - 5 vistas optimizadas en MySQL 8 para consultas analíticas instantáneas.
   - Generación de reportes ejecutivos en PDF mediante **iText 7**.

7. **Notificaciones por Email:**
   - Integración transaccional con la API de **Resend**.

---

Para consultar la arquitectura completa en diagrama, el catálogo exhaustivo de los 18 controladores, variables de entorno y credenciales de prueba, por favor consulta [README.md](file:///c:/Users/EDU/Desktop/backrobo-main/README.md).
