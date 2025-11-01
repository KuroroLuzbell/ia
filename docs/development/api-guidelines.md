# API Guidelines — Quarkus 3 / Java 21

## 1. Propósito
Establecer las convenciones de diseño, seguridad y estructura para todas las APIs REST desarrolladas con Quarkus 3 y Java 21.  
El objetivo es asegurar coherencia, mantenibilidad y cumplimiento de buenas prácticas.

---

## 2. Convenciones generales
- Base path: `/api/v{version}/` (ej. `/api/v1/users`)
- Recursos en plural: `/users`, `/orders`, `/charges`
- Identificadores: UUID o `Long`
- Respuestas en formato JSON UTF-8
- Versionado obligatorio (no mezclar v1/v2 en un mismo recurso)
- Documentación accesible vía `/q/swagger-ui`

---

## 3. Estructura del proyecto
src/
├── main/java/com/empresa/api/resource/   → controladores REST
├── main/java/com/empresa/service/        → lógica de negocio
├── main/java/com/empresa/dto/            → modelos de transporte
├── main/java/com/empresa/entity/         → entidades JPA
└── test/java/com/empresa/                → pruebas unitarias/integración

---

## 4. Reglas de diseño REST
| Acción | Método | Ejemplo | Descripción |
|--------|---------|----------|--------------|
| Listar | GET | `/api/v1/users` | Devuelve una lista paginada |
| Detalle | GET | `/api/v1/users/{id}` | Devuelve un elemento |
| Crear | POST | `/api/v1/users` | Crea un nuevo registro |
| Actualizar | PUT | `/api/v1/users/{id}` | Reemplaza completamente |
| Parcial | PATCH | `/api/v1/users/{id}` | Actualiza parcialmente |
| Eliminar | DELETE | `/api/v1/users/{id}` | Elimina recurso |

---

## 5. Reglas de implementación
- Usar **`@Path`**, **`@Produces`**, **`@Consumes`**, y **`@Inject`** en cada recurso.
- Lógica de negocio en `service`, nunca en el `resource`.
- Responder con `Response` o `Uni<Response>` (programación reactiva).
- Validar entrada con `@Valid` y `jakarta.validation`.
- No retornar entidades JPA directamente (usar DTOs).

---

## 6. Estándar de respuesta

### Estructura unificada para éxito:
```json
{
  "success": true,
  "data": {
    "id": 1,
    "name": "Usuario ejemplo"
  },
  "meta": {
    "timestamp": "2025-10-31T14:00:00Z",
    "version": "v1",
    "requestId": "req-123-abc"
  }
}
```

### Para listas paginadas:
```json
{
  "success": true,
  "data": [
    {"id": 1, "name": "Usuario 1"},
    {"id": 2, "name": "Usuario 2"}
  ],
  "meta": {
    "timestamp": "2025-10-31T14:00:00Z",
    "version": "v1",
    "pagination": {
      "page": 1,
      "size": 20,
      "total": 100,
      "totalPages": 5
    }
  }
}
```

### Para errores:
```json
{
  "success": false,
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Los datos enviados no son válidos",
    "details": [
      "Campo 'email' es obligatorio",
      "Campo 'password' debe tener al menos 6 caracteres"
    ]
  },
  "meta": {
    "timestamp": "2025-10-31T14:00:00Z",
    "version": "v1",
    "requestId": "req-123-abc"
  }
}
```

### Paginación y filtros estándar:
| Parámetro | Descripción | Ejemplo |
|-----------|-------------|---------|
| `page` | Número de página (1-based) | `?page=1` |
| `size` | Elementos por página | `?size=20` |
| `sort` | Campo de ordenamiento | `?sort=name,asc` |
| `filter` | Filtro por campo | `?filter=active:true` |
| `search` | Búsqueda general | `?search=texto` |

### Headers de respuesta para paginación:
```http
X-Total-Count: 100
X-Page-Count: 5
X-Current-Page: 1
X-Per-Page: 20
```

---

## 7. Seguridad
- Autenticación mediante JWT (quarkus-smallrye-jwt).
- Uso obligatorio de @RolesAllowed o @PermitAll.
- Tokens deben tener expiración.
- No registrar información sensible en logs.
- Validar origen (Origin, Referer) y cabeceras CORS.
- Endpoints públicos deben estar explícitamente documentados.



## 8. Documentación OpenAPI
- Todos los recursos deben tener @Tag y @Operation.
- Respuestas deben especificarse con @APIResponse.
- El esquema debe incluir ejemplos representativos.
- Actualizar la documentación antes de cada release.



## 9. Logging y trazabilidad
- Usar org.jboss.logging.Logger.
- Incluir correlation-id en logs y cabeceras HTTP.
- Evitar stacktraces en respuestas de error.
- Los logs de auditoría deben incluir usuario, acción y timestamp.



## 10. Versionado y compatibilidad
- Los cambios incompatibles deben generar una nueva versión (/api/v2).
- Mantener soporte limitado para versiones anteriores.
- Documentar los cambios en CHANGELOG.md.



## 11. Pruebas y control de calidad
- Tests unitarios con JUnit 5 y Mockito.
- Tests de integración con RestAssured.
- Cobertura mínima del 80%.
- Validar casos exitosos, errores y permisos.



## 12. Requisitos de despliegue

Antes del merge o despliegue:
1. mvn verify sin errores.
2. Cobertura mínima aprobada.
3.  Swagger actualizado.
4. Validación de seguridad (/health, /metrics, /q/openapi).



## 13. Referencias
- Quarkus RESTEasy Reactive￼
- MicroProfile OpenAPI￼
- MicroProfile JWT￼
- Jakarta Validation 3.0￼
