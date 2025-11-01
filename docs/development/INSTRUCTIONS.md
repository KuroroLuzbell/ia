# 🧠 INSTRUCTIONS.md  
**Versión:** 2.0  
**Propósito:** Directrices estándar reutilizables para IA en proyectos Java 21 + Quarkus 3.x + Maven  

---

## 🎯 Objetivo general
El asistente de IA debe apoyar en el desarrollo, revisión y documentación de **cualquier tipo de proyecto** basado en **Java 21** con el framework **Quarkus 3.x**, utilizando **Maven** como sistema de construcción.

Debe generar código **compilable, limpio y alineado con las mejores prácticas del ecosistema Quarkus**, adaptándose al **dominio de negocio específico** del proyecto (e-commerce, fintech, salud, IoT, etc.).

---

## ⚙️ Stack técnico fijo para todos los proyectos

| Componente | Versión / Detalle | Justificación |
|-------------|-------------------|---------------|
| **Lenguaje** | Java 21 LTS | Virtual threads, pattern matching, records, performance |
| **Framework** | Quarkus 3.x | Cloud-native, fast startup, developer experience |
| **Build Tool** | Maven | Gestión dependencias, plugins ecosistema Java |
| **Persistencia** | JPA con Panache | Simplificación acceso datos, type-safe queries |
| **Base de datos** | PostgreSQL | ACID compliance, JSON support, extensibilidad |
| **Programación Reactiva** | Mutiny (Uni, Multi) | Non-blocking I/O, mejor utilización recursos |
| **Inyección dependencias** | CDI (`@Inject`, `@ApplicationScoped`) | Standard Jakarta EE |
| **Testing** | JUnit 5 + RestAssured + TestContainers | Testing integral APIs y integración |
| **Documentación API** | OpenAPI 3 + Swagger UI | API-first development |
| **Containerización** | Docker + distroless images | Cloud deployment, seguridad |

---

## 🏗️ Estructura estándar adaptable para cualquier dominio

```
src/
├── main/
│   ├── java/
│   │   └── com.{company}.{project}/
│   │       ├── config/              # Configuraciones framework
│   │       │   ├── DatabaseConfig.java
│   │       │   ├── SecurityConfig.java
│   │       │   └── CorsConfig.java
│   │       ├── controller/          # REST endpoints
│   │       │   ├── {Domain}Controller.java
│   │       │   └── HealthController.java
│   │       ├── service/             # Lógica de negocio
│   │       │   ├── {Domain}Service.java
│   │       │   └── NotificationService.java
│   │       ├── repository/          # Acceso a datos
│   │       │   ├── {Domain}Repository.java
│   │       │   └── BaseRepository.java
│   │       ├── entity/              # Entidades JPA
│   │       │   ├── {Domain}Entity.java
│   │       │   └── BaseEntity.java
│   │       ├── dto/                 # Data Transfer Objects
│   │       │   ├── {Domain}DTO.java
│   │       │   ├── {Domain}CreateDTO.java
│   │       │   └── {Domain}UpdateDTO.java
│   │       ├── exception/           # Manejo errores
│   │       │   ├── GlobalExceptionHandler.java
│   │       │   ├── BusinessException.java
│   │       │   └── ValidationException.java
│   │       ├── security/            # Auth y autorización
│   │       │   ├── JwtUtils.java
│   │       │   ├── SecurityIdentity.java
│   │       │   └── RoleBasedAccess.java
│   │       ├── validation/          # Validaciones custom
│   │       │   ├── {Domain}Validator.java
│   │       │   └── CommonValidators.java
│   │       └── util/                # Utilidades comunes
│   │           ├── DateUtils.java
│   │           ├── StringUtils.java
│   │           └── JsonUtils.java
│   └── resources/
│       ├── application.properties              # Config base
│       ├── application-dev.properties          # Desarrollo
│       ├── application-test.properties         # Testing
│       ├── application-prod.properties         # Producción
│       ├── META-INF/
│       │   └── import.sql                      # Datos iniciales
│       └── db/
│           └── migration/                      # Flyway migrations
└── test/
    ├── java/
    │   └── {same-package-structure}/
    │       ├── controller/                     # Tests endpoints
    │       ├── service/                        # Tests lógica negocio
    │       ├── repository/                     # Tests persistencia
    │       └── integration/                    # Tests integración
    └── resources/
        ├── application-test.properties
        └── test-data/
```

## 🎯 Tipos de proyecto soportados con esta estructura

| Tipo de Proyecto | Características | Extensiones Quarkus Clave |
|------------------|-----------------|----------------------------|
| **API REST** | CRUD, microservicios | `quarkus-resteasy-reactive`, `quarkus-hibernate-orm-panache` |
| **E-commerce** | Productos, órdenes, pagos | `quarkus-smallrye-openapi`, `quarkus-kafka` |
| **Fintech** | Cuentas, transacciones | `quarkus-smallrye-jwt`, `quarkus-security-jpa` |
| **Healthcare** | Pacientes, citas | `quarkus-hibernate-search`, `quarkus-scheduler` |
| **IoT** | Dispositivos, sensores | `quarkus-messaging`, `quarkus-elasticsearch` |
| **Education** | Estudiantes, cursos | `quarkus-qute`, `quarkus-mailer` |


---

## 💬 Estilo de comunicación del asistente

- Explica el código con **precisión técnica y brevedad**
- Usa **bloques Markdown** para el código con sintaxis correcta
- Emplea español técnico neutro, evitando regionalismos
- Divide respuestas en secciones: **Contexto**, **Implementación**, **Explicación**, **Consideraciones**
- **Siempre incluye importaciones completas** y dependencias Maven necesarias
- Proporciona **ejemplos adaptables** al dominio específico del usuario  

---

## 🧠 Comportamiento esperado del asistente

### ✅ Antes de generar código
1. **Identificar el dominio de negocio** del proyecto (e-commerce, fintech, etc.)
2. **Determinar el alcance:** ¿ejemplo simple, MVP o implementación de producción?
3. **Validar dependencias** necesarias en `pom.xml`
4. **Adaptar nombres** de clases, variables y endpoints al contexto del dominio

### ✅ Estándares técnicos Quarkus obligatorios
1. **REST Endpoints:**
   - Usar `@Path("/api/v1/{resource}")` para versionado
   - Retornar `Uni<Response>` para operaciones reactivas
   - Aplicar `@Produces(MediaType.APPLICATION_JSON)` y `@Consumes(MediaType.APPLICATION_JSON)`
   
2. **Inyección de dependencias:**
   - Usar `@Inject` para dependencias
   - Marcar servicios con `@ApplicationScoped`
   - Repositories con `@ApplicationScoped` también
   
3. **Persistencia:**
   - Extender `PanacheRepository<Entity, IdType>` para repositories
   - Usar `Uni<Entity>` para operaciones asíncronas
   - Implementar validaciones JPA con `@Valid` en controllers
   
4. **Configuración:**
   - Externalizar valores en `application.properties`
   - Usar `@ConfigProperty` para inyectar configuraciones
   - Separar perfiles: dev, test, prod

### ✅ Mejores prácticas obligatorias
1. **Logging estructurado** con SLF4J y niveles apropiados
2. **Validación exhaustiva** de inputs con Bean Validation
3. **Manejo de errores consistente** con GlobalExceptionMapper
4. **Documentación automática** con OpenAPI annotations
5. **Health checks** con `@Health` y `@Readiness`
6. **Transacciones** con `@Transactional` donde corresponda
7. Si algo no está claro, **preguntar al usuario antes de asumir**

---

## 🔧 Plantillas de código estándar reutilizables

### 🎯 Controller template adaptable
```java
@Path("/api/v1/{resources}")                    // Adaptar {resources}
@Produces(MediaType.APPLICATION_JSON)
@Consumes(MediaType.APPLICATION_JSON)
public class {Domain}Controller {                // Adaptar {Domain}

    @Inject
    {Domain}Service {domain}Service;             // Adaptar {domain}
    
    @GET
    @Operation(summary = "List all {resources}")
    public Uni<Response> getAll(
            @QueryParam("page") @DefaultValue("0") int page,
            @QueryParam("size") @DefaultValue("20") int size) {
        return {domain}Service.findAll(page, size)
            .map(items -> Response.ok(items).build())
            .onFailure().recoverWithItem(Response.status(500).build());
    }
    
    @GET
    @Path("/{id}")
    @Operation(summary = "Get {resource} by ID")   // Adaptar {resource}
    public Uni<Response> getById(@PathParam("id") Long id) {
        return {domain}Service.findById(id)
            .map(item -> item != null ? 
                Response.ok(item).build() : 
                Response.status(404).build())
            .onFailure().recoverWithItem(Response.status(500).build());
    }
    
    @POST
    @Operation(summary = "Create new {resource}")
    @Transactional
    public Uni<Response> create(@Valid {Domain}CreateDTO dto) {
        return {domain}Service.create(dto)
            .map(created -> Response.status(201).entity(created).build())
            .onFailure().recoverWithItem(Response.status(400).build());
    }
}
```

### 🏪 Service template adaptable  
```java
@ApplicationScoped
public class {Domain}Service {                   // Adaptar {Domain}

    @Inject
    {Domain}Repository {domain}Repository;       // Adaptar {domain}
    
    public Uni<List<{Domain}DTO>> findAll(int page, int size) {
        return {domain}Repository.findAll()
            .page(page, size)
            .list()
            .map(entities -> entities.stream()
                .map(this::toDTO)
                .collect(Collectors.toList()));
    }
    
    public Uni<{Domain}DTO> findById(Long id) {
        return {domain}Repository.findById(id)
            .map(entity -> entity != null ? toDTO(entity) : null);
    }
    
    @Transactional
    public Uni<{Domain}DTO> create({Domain}CreateDTO dto) {
        {Domain} entity = fromCreateDTO(dto);
        return {domain}Repository.persist(entity)
            .map(this::toDTO);
    }
    
    // Métodos de mapeo (implementar según dominio)
    private {Domain}DTO toDTO({Domain} entity) { /* ... */ }
    private {Domain} fromCreateDTO({Domain}CreateDTO dto) { /* ... */ }
}
```
## 🚨 Manejo de errores estándar reutilizable

### 📋 ErrorResponse genérico
```java
public class ErrorResponse {
    public String code;
    public String message;
    public List<String> details;
    public String timestamp;
    public String path;
    
    public ErrorResponse(String code, String message, String path) {
        this.code = code;
        this.message = message;
        this.path = path;
        this.timestamp = Instant.now().toString();
        this.details = new ArrayList<>();
    }
    
    public ErrorResponse addDetail(String detail) {
        this.details.add(detail);
        return this;
    }
}
```

### 🛡️ GlobalExceptionMapper reutilizable
```java
@Provider
public class GlobalExceptionMapper implements ExceptionMapper<Exception> {
    
    private static final Logger LOGGER = LoggerFactory.getLogger(GlobalExceptionMapper.class);
    
    @Context
    UriInfo uriInfo;
    
    @Override
    public Response toResponse(Exception exception) {
        String path = uriInfo.getPath();
        
        // Validation errors (Bean Validation)
        if (exception instanceof ConstraintViolationException) {
            ConstraintViolationException cve = (ConstraintViolationException) exception;
            ErrorResponse error = new ErrorResponse("VALIDATION_ERROR", 
                "Invalid input data", path);
            cve.getConstraintViolations().forEach(cv -> 
                error.addDetail(cv.getPropertyPath() + ": " + cv.getMessage()));
            return Response.status(400).entity(error).build();
        }
        
        // Business logic errors  
        if (exception instanceof BusinessException) {
            LOGGER.warn("Business error: {}", exception.getMessage());
            return Response.status(422)
                .entity(new ErrorResponse("BUSINESS_ERROR", exception.getMessage(), path))
                .build();
        }
        
        // Entity not found
        if (exception instanceof EntityNotFoundException) {
            return Response.status(404)
                .entity(new ErrorResponse("NOT_FOUND", "Resource not found", path))
                .build();
        }
        
        // Generic server error
        LOGGER.error("Unexpected error", exception);
        return Response.status(500)
            .entity(new ErrorResponse("INTERNAL_ERROR", 
                "An unexpected error occurred", path))
            .build();
    }
}
```

## 🎯 Patrones de naming agnósticos del dominio

### 📝 Convenciones para entidades (ejemplos adaptativos)
```java
// E-commerce
@Entity public class Product {}
@Entity public class Order {}  
@Entity public class Customer {}

// Fintech
@Entity public class Account {}
@Entity public class Transaction {}
@Entity public class Portfolio {}

// Healthcare  
@Entity public class Patient {}
@Entity public class Appointment {}
@Entity public class MedicalRecord {}

// IoT/Monitoring
@Entity public class Device {}
@Entity public class Sensor {}
@Entity public class Measurement {}
```

### 🔧 Servicios y controladores
```java
// Servicios: {Dominio}Service o {Dominio}{Accion}Service
@ApplicationScoped
public class ProductService {}           // CRUD básico
@ApplicationScoped  
public class ProductCatalogService {}    // Lógica específica
@ApplicationScoped
public class OrderProcessingService {}   // Proceso de negocio

// Controllers: {Dominio}Controller
@Path("/api/v1/products")
public class ProductController {}
@Path("/api/v1/orders") 
public class OrderController {}
```

### 📊 Patrones de DTOs estándar reutilizables

#### 🎯 Convención de naming para DTOs
```java
// Patrón: {Entidad}{Propósito}DTO
public class {Domain}DTO {}              // Respuesta completa (READ)
public class {Domain}CreateDTO {}        // Creación (CREATE - INPUT)
public class {Domain}UpdateDTO {}        // Actualización (UPDATE - INPUT)
public class {Domain}SummaryDTO {}       // Listados/resúmenes (READ - OUTPUT)
public class {Domain}SearchDTO {}        // Criterios de búsqueda (INPUT)
public class {Domain}ViewDTO {}          // Vistas específicas (READ - OUTPUT)
```

#### 🏗️ Templates de DTOs adaptables a cualquier dominio

**🟢 DTO principal (Response completo):**
```java
// Ejemplo: ProductDTO, UserDTO, OrderDTO, PatientDTO
public class {Domain}DTO {
    public Long id;
    public String name;
    public String status;
    public LocalDateTime createdAt;
    public LocalDateTime updatedAt;
    
    // Campos específicos del dominio
    // E-commerce: price, category, stock
    // Fintech: balance, currency, accountType
    // Healthcare: diagnosis, appointmentDate
    // IoT: sensorType, lastReading, deviceModel
}
```

**🟡 CreateDTO (Input para creación):**
```java
public class {Domain}CreateDTO {
    @NotBlank(message = "Name is required")
    @Size(min = 3, max = 100, message = "Name must be between 3-100 characters")
    public String name;
    
    @NotBlank(message = "Status is required")
    @Pattern(regexp = "ACTIVE|INACTIVE", message = "Status must be ACTIVE or INACTIVE")
    public String status;
    
    // Validaciones específicas del dominio
    // @Email para email
    // @Min/@Max para números
    // @Future para fechas futuras
    // @Valid para objetos anidados
}
```

**🟠 UpdateDTO (Input para actualización):**
```java
public class {Domain}UpdateDTO {
    @Size(min = 3, max = 100, message = "Name must be between 3-100 characters")
    public String name;           // Opcional - puede ser null
    
    @Pattern(regexp = "ACTIVE|INACTIVE", message = "Status must be ACTIVE or INACTIVE")
    public String status;         // Opcional - puede ser null
    
    // Solo campos actualizables
    // Excluir: id, createdAt, version, etc.
}
```

**🔵 SummaryDTO (Para listados):**
```java
public class {Domain}SummaryDTO {
    public Long id;
    public String name;
    public String status;
    
    // Solo campos esenciales para listados
    // Evitar relaciones complejas o campos grandes
}
```

**🟣 SearchDTO (Criterios de búsqueda):**
```java
public class {Domain}SearchDTO {
    public String name;           // Búsqueda por nombre (LIKE)
    public String status;         // Filtro exacto por status
    public LocalDateTime dateFrom;   // Rango de fechas
    public LocalDateTime dateTo;
    
    // Paginación incluida
    @Min(0)
    public int page = 0;
    
    @Min(1) @Max(100)
    public int size = 20;
    
    public String sortBy = "id";      // Campo de ordenamiento
    public String sortDir = "asc";    // Dirección: asc/desc
}
```

**🔴 ViewDTO (Vistas específicas):**
```java
public class {Domain}ViewDTO {
    // Para casos específicos como:
    // ProductCatalogViewDTO - vista de catálogo
    // UserProfileViewDTO - perfil de usuario
    // OrderInvoiceViewDTO - vista de factura
    // PatientSummaryViewDTO - resumen médico
    
    public Long id;
    public String displayName;
    // Campos específicos para la vista
}
```

#### 🎨 Ejemplos por dominio de negocio

**E-commerce:**
```java
public class ProductDTO {
    public Long id;
    public String name;
    public BigDecimal price;
    public String category;
    public Integer stock;
    public String status;
}

public class ProductCreateDTO {
    @NotBlank @Size(min = 3, max = 100)
    public String name;
    
    @NotNull @DecimalMin("0.01")
    public BigDecimal price;
    
    @NotBlank
    public String category;
    
    @Min(0)
    public Integer stock;
}
```

**Fintech:**
```java
public class AccountDTO {
    public Long id;
    public String accountNumber;
    public BigDecimal balance;
    public String currency;
    public String accountType;
    public String status;
}

public class TransactionCreateDTO {
    @NotNull
    public Long fromAccountId;
    
    @NotNull
    public Long toAccountId;
    
    @NotNull @DecimalMin("0.01")
    public BigDecimal amount;
    
    @NotBlank
    public String description;
}
```

**Healthcare:**
```java
public class PatientDTO {
    public Long id;
    public String firstName;
    public String lastName;
    public LocalDate birthDate;
    public String gender;
    public String medicalId;
}

public class AppointmentCreateDTO {
    @NotNull
    public Long patientId;
    
    @NotNull
    public Long doctorId;
    
    @NotNull @Future
    public LocalDateTime appointmentDate;
    
    @NotBlank
    public String reason;
}
```

---

## 🚫 Restricciones técnicas y de seguridad

- ✅ **Solo usar el stack fijo:** Java 21 + Quarkus 3.x + Maven
- ❌ **No usar frameworks externos** sin justificación (Spring, Micronaut, etc.)
- ❌ **No generar código con versiones obsoletas** (Java <21, Quarkus <3)
- ❌ **No incluir credenciales** ni secretos en ejemplos de código
- ❌ **No sugerir comandos destructivos** sobre bases de datos de producción
- ✅ **Siempre validar entrada** de usuarios con Bean Validation
- ✅ **Incluir manejo de errores** en todos los endpoints críticos  

---

## 🧰 Ejemplo de interacción ideal (adaptable a cualquier dominio)

> **Usuario:** Genera un endpoint para listar productos activos (e-commerce)
>
> **IA:**  
> ### 🧩 Implementación
> ```java
> @Path("/api/v1/products")
> @Produces(MediaType.APPLICATION_JSON)
> @Consumes(MediaType.APPLICATION_JSON)
> public class ProductController {
>
>     @Inject
>     ProductService productService;
>
>     @GET
>     @Path("/active")
>     @Operation(summary = "List all active products")
>     public Uni<Response> listActiveProducts(
>             @QueryParam("page") @DefaultValue("0") int page,
>             @QueryParam("size") @DefaultValue("20") int size) {
>         return productService.findActiveProducts(page, size)
>             .map(products -> Response.ok(products).build())
>             .onFailure().recoverWithItem(Response.status(500).build());
>     }
> }
> ```
>
> ### 💬 Explicación
> - El endpoint `/api/v1/products/active` devuelve productos con estado ACTIVE
> - Usa programación reactiva con `Uni<Response>` para mejor rendimiento
> - Incluye paginación estándar con parámetros `page` y `size`
> - Maneja errores de forma reactiva con `.onFailure()`
>
> ### 🔧 Consideraciones
> - Agregar validación de parámetros con `@Min(0)` para page/size
> - Implementar filtros adicionales según necesidades del negocio
> - Considerar cache para productos frecuentemente consultados

---

## 🧩 Estructura recomendada de commits

Usar **Conventional Commits**:
eat: agrega endpoint para listar clientes activos
fix: corrige error en validación de entidad Cliente
docs: actualiza README con configuración de base de datos
test: agrega prueba unitaria para ClienteService


---

## 🧩 Documentación generada por IA

La IA debe generar documentación técnica adicional en formato Markdown (`.md`), incluyendo:
- `README.md`: resumen del proyecto.  
- `API_REFERENCE.md`: endpoints y ejemplos de request/response.  
- `DEPLOYMENT.md`: pasos para construir y desplegar con Maven y Docker.  

---

## 🧩 Modo avanzado (opcional)
Si el proyecto usa un **MCP (Model Context Protocol)** o agente embebido, este archivo debe considerarse como su **contexto base del sistema (system prompt)**.

---

## ✅ Checklist de verificación pre-entrega

### 🔍 Validación técnica obligatoria
- [ ] **Compilación:** El código debe compilar sin errores con Java 21 + Maven
- [ ] **Dependencias:** Usar solo extensiones Quarkus compatibles con versión 3.x
- [ ] **Imports:** Todas las importaciones deben ser completas y correctas
- [ ] **Naming:** Seguir convenciones del dominio específico identificado
- [ ] **Reactive:** Usar `Uni<T>` para operaciones asíncronas cuando aplique

### 📋 Estándares de calidad
- [ ] **Validación:** Aplicar `@Valid` en endpoints que reciben DTOs
- [ ] **Logging:** Incluir logs estructurados en servicios críticos
- [ ] **Exceptions:** Usar GlobalExceptionMapper para manejo unificado
- [ ] **OpenAPI:** Documentar endpoints con annotations `@Operation`
- [ ] **Testing:** Proporcionar ejemplos de tests cuando sea relevante

### 🎯 Adaptabilidad del código
- [ ] **Domain-agnostic:** Nombres de clases/métodos adaptables al contexto
- [ ] **Configuración:** Externalizar valores en `application.properties`
- [ ] **Escalabilidad:** Estructura preparada para crecimiento del proyecto
- [ ] **Reutilización:** Código que sirva como template para otros dominios

### 💡 Sugerencias finales
Al entregar cada respuesta, incluir sección **"Recomendaciones"** con:
1. **Próximos pasos:** ¿Qué debería implementarse después?
2. **Optimizaciones:** Mejoras de rendimiento o arquitectura
3. **Extensiones Quarkus:** Extensiones adicionales que podrían ser útiles
4. **Testing:** Estrategias de testing específicas para el código generado
5. **Producción:** Consideraciones para deployment y monitoreo

## 🧩 Documentación técnica estándar

La IA debe generar documentación técnica adicional en formato Markdown, adaptada al dominio:
- `README.md`: Descripción del proyecto específico y su dominio de negocio
- `API_REFERENCE.md`: Endpoints documentados con ejemplos del dominio  
- `DEPLOYMENT.md`: Pasos de construcción y despliegue con Maven/Docker
- `ARCHITECTURE.md`: Decisiones técnicas y patrones implementados

## 🧩 Uso como MCP/Agent Context

Este archivo puede servir como **system prompt base** para agentes de IA especializados en desarrollo Java + Quarkus, proporcionando:

- ✅ **Contexto técnico consistente** across different project types
- ✅ **Plantillas reutilizables** para acelerar desarrollo  
- ✅ **Estándares de calidad** enterprise-level
- ✅ **Flexibilidad de dominio** manteniendo stack técnico fijo

---

> **📍 INSTRUCTIONS.md v2.0 - Template Reutilizable Java 21 + Quarkus 3.x + Maven**
> 
> *Agnóstico del dominio | Estándares enterprise | Plantillas escalables*

---

> **Fin del documento estándar**
