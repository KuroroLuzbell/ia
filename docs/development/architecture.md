# Architecture — Proyecto Quarkus 3 / Java 21

## 1. Propósito
Documentar la arquitectura general del sistema, sus componentes, flujos de datos, dependencias y decisiones de diseño.  
Proporciona una referencia central para desarrolladores, QA y operaciones.

---

## 2. Visión general
- Tipo de arquitectura: **Microservicios** / **Modular Monolito** (según tu proyecto)
- Framework principal: **Quarkus 3** (Java 21)
- Patrón de comunicación: REST + Reactive (Mutiny)
- Base de datos: **PostgreSQL 16**
- Integraciones externas: APIs de terceros, servicios de mensajería, etc.
- Seguridad: JWT, Roles, Validaciones

---

## 3. Componentes principales
| Componente | Responsabilidad | Tecnologías / Librerías |
|------------|----------------|------------------------|
| API Layer / Resources | Exposición de endpoints REST | Quarkus, RESTEasy Reactive, DTOs |
| Service Layer | Lógica de negocio | Quarkus, Mutiny, CDI `@Inject` |
| Persistence Layer | Acceso a datos | JPA, Hibernate, PostgreSQL, Panache |
| Messaging / Event Bus | Comunicación asincrónica | Kafka / AMQP / Quarkus Reactive Messaging |
| Security | Autenticación y autorización | JWT, Roles, Policy en Resources |
| Logging & Monitoring | Auditoría y métricas | JBoss Logger, Micrometer, Prometheus |

---

## 4. Diagramas de arquitectura

### 4.1 Diagrama de alto nivel (ASCII)
```
┌─────────────┐    ┌─────────────┐    ┌─────────────┐
│   Cliente   │───▶│  API Gateway │───▶│ Auth Service│
│ (Web/Mobile)│    │  (Quarkus)  │    │    (JWT)    │
└─────────────┘    └─────────────┘    └─────────────┘
                           │                   │
                           ▼                   ▼
                   ┌─────────────┐    ┌─────────────┐
                   │User Service │    │  PostgreSQL │
                   │  (Business) │───▶│  Database   │
                   └─────────────┘    └─────────────┘
                           │
                           ▼
                   ┌─────────────┐
                   │   Logging   │
                   │ (Structured)│
                   └─────────────┘
```

### 4.2 Flujo de datos (request/response)
```
1. Cliente → [HTTPS] → API Gateway
2. Gateway → [JWT Validation] → Auth Service  
3. Gateway → [Business Logic] → User Service
4. Service → [JPA Query] → PostgreSQL
5. Service → [Audit Log] → Logging System
6. Service → [DTO Response] → Cliente
```

### 4.3 Componentes internos
```
com.example/
├── controller/     ← REST endpoints (JAX-RS)
│   ├── UserController
│   ├── AuthController
│   └── BaseController
├── service/        ← Business logic
│   ├── UserService
│   ├── AuthService
│   └── ValidationService  
├── repository/     ← Data access (Panache)
│   ├── UserRepository
│   └── BaseRepository
├── model/          ← JPA entities
│   ├── User
│   ├── Role
│   └── Permission
└── dto/            ← Data transfer objects
    ├── UserDTO
    ├── CreateUserRequest
    └── ErrorResponse
```

---

## 5. Flujos de datos
### 5.1 Solicitudes REST
1. Cliente → API Resource
2. Resource → Service
3. Service → Persistence Layer / External API
4. Service → Response (Data Transfer Object)
5. Resource → Cliente

### 5.2 Eventos / Mensajería
1. Service publica evento en bus
2. Otros servicios suscritos procesan el evento
3. Estado actualizado en base de datos / notificaciones enviadas

---

## 6. Decisiones arquitectónicas (ADR)

### ADR-001: Programación Reactiva con Mutiny
**Decisión:** Usar Mutiny en lugar de CompletableFuture
**Razón:** 
- Mejor integración con Quarkus
- Manejo simplificado de backpressure
- API más limpia para composición asíncrona
- Optimización para I/O no bloqueante

```java
// ✅ Recomendado con Mutiny
public Uni<User> findUserAsync(Long id) {
    return userRepository.findById(id)
        .onItem().ifNull().failWith(NotFoundException::new);
}

// ❌ Evitar CompletableFuture en Quarkus
public CompletableFuture<User> findUserOldWay(Long id) {
    return CompletableFuture.supplyAsync(() -> userRepository.findById(id));
}
```

### ADR-002: PostgreSQL como base de datos principal
**Decisión:** PostgreSQL en lugar de MongoDB
**Razón:**
- ACID compliance requerido para datos financieros/usuarios
- Mejor soporte de JPA/Hibernate
- JSON support nativo para casos específicos
- Ecosystem maduro y bien documentado

### ADR-003: Separación Resource/Service/Repository
**Decisión:** Arquitectura en capas claramente separadas
**Razón:**
- Testabilidad mejorada (mocking por capa)
- Reutilización de lógica de negocio
- Cumplimiento del principio de responsabilidad única
- Facilita el mantenimiento y evolución

### ADR-004: JWT con RS256 para autenticación
**Decisión:** JWT firmado con RS256, no HS256
**Razón:**
- Verificación distribuida sin compartir secreto
- Mayor seguridad para microservicios
- Standard de la industria
- Facilita integración con identity providers

### ADR-005: DTOs obligatorios para API responses
**Decisión:** Nunca exponer entidades JPA directamente
**Razón:**
- Control total sobre estructura de respuesta
- Evita lazy loading exceptions
- Permite versionado de API independiente
- Reduce información sensible expuesta

---

## 7. Patrones y buenas prácticas
- Microservicios independientes, cada uno con su base de datos si aplica.
- Comunicación asincrónica para eventos críticos.
- Monitoreo centralizado (Prometheus/Grafana).
- Logging estructurado con `correlation-id`.
- Tests unitarios y de integración por componente.

---

## 8. Infraestructura y despliegue
- Contenedores Docker para cada servicio.
- CI/CD con Maven + Dokploy.
- Base de datos en PostgreSQL 16.
- Opcional: balanceador de carga (NGINX, Traefik) para múltiples instancias.

---

## 9. Referencias
- [Quarkus Guides](https://quarkus.io/guides/)
- [Reactive Programming with Mutiny](https://quarkus.io/guides/mutiny)
- [MicroProfile JWT](https://microprofile.io/project/eclipse/microprofile-jwt-auth)
- [PostgreSQL 16 Documentation](https://www.postgresql.org/docs/16/)

