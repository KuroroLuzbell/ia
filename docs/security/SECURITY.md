# Security — Proyecto Quarkus 3 / Java 21

## 1. Propósito
Establecer políticas de seguridad y mejores prácticas para proteger la aplicación, los datos y los usuarios.  
Sirve como referencia para desarrolladores, QA y operaciones.

---

## 2. Autenticación y autorización
- Todos los endpoints protegidos mediante **JWT** (`quarkus-smallrye-jwt`).
- Roles obligatorios definidos con `@RolesAllowed` o `@PermitAll`.
- Tokens con expiración y revocación según necesidad.
- Endpoints públicos deben documentarse explícitamente.
- No exponer secretos ni tokens en URLs ni logs.

---

## 3. Validación y sanitización
- Todos los inputs validados con **Jakarta Validation** (`@Valid`, `@NotBlank`, `@Email`, etc.).
- Escapar/sanitizar datos para prevenir:
  - Inyección SQL
  - Cross-Site Scripting (XSS)
  - Inyección de comandos o headers
- Validar formatos y longitudes máximas de strings, números y fechas.

---

## 4. Gestión de secretos
- Variables sensibles fuera del código fuente (`DB_PASSWORD`, `JWT_SECRET`, API keys).
- Uso de gestores de secretos (Vault, AWS Secrets Manager, etc.) cuando sea posible.
- Nunca registrar contraseñas ni tokens completos en logs.

---

## 4. CORS y cabeceras HTTP

### Configuración CORS específica para Quarkus:
```properties
# application.properties
quarkus.http.cors=true
quarkus.http.cors.origins=https://app.empresa.com,https://admin.empresa.com
quarkus.http.cors.headers=accept,authorization,content-type,x-requested-with,x-correlation-id
quarkus.http.cors.methods=GET,POST,PUT,DELETE,OPTIONS
quarkus.http.cors.exposed-headers=x-total-count,x-correlation-id
```

### Implementación programática si se requiere lógica compleja:
```java
@ApplicationScoped
public class CorsConfigurationSource {
    
    @ConfigProperty(name = "cors.allowed.origins")
    List<String> allowedOrigins;
    
    public boolean isOriginAllowed(String origin) {
        return allowedOrigins.contains(origin) || 
               (isDevelopment() && origin.startsWith("http://localhost"));
    }
}
```

### Cabeceras de seguridad obligatorias:
```java
@Provider
public class SecurityHeadersFilter implements ContainerResponseFilter {
    
    @Override
    public void filter(ContainerRequestContext request, 
                      ContainerResponseContext response) {
        response.getHeaders().add("X-Content-Type-Options", "nosniff");
        response.getHeaders().add("X-Frame-Options", "DENY");
        response.getHeaders().add("X-XSS-Protection", "1; mode=block");
        response.getHeaders().add("Strict-Transport-Security", 
            "max-age=31536000; includeSubDomains");
        response.getHeaders().add("Content-Security-Policy", 
            "default-src 'self'; script-src 'self'");
    }
}
```

---

## 6. Logging y auditoría
- Registrar:
  - Usuario y rol
  - Acción realizada
  - Timestamp
  - Request ID / Correlation ID
- No registrar:
  - Contraseñas
  - Tokens completos
  - Datos sensibles en bruto
- Logs de auditoría deben ser inmutables y centralizados (Prometheus / ELK / Grafana).

---

## 7. Encriptación
- Todas las conexiones externas deben usar TLS (HTTPS).
- JWT firmados con HS256 o RS256 según criticidad.
- Cifrado de datos sensibles en base de datos opcional según necesidad.

---

## 8. Buenas prácticas de desarrollo seguro
- Mantener dependencias actualizadas.
- Ejecutar análisis de vulnerabilidades en CI/CD.
- Revisiones de seguridad de pull requests.
- Evitar hardcode de configuraciones o secretos.
- Aplicar **principio de menor privilegio** en roles y accesos.

---

## 9. Checklist de seguridad (Pre-deployment)

### ✅ **Autenticación y autorización**
- [ ] JWT expiration configurado (< 15 min para access tokens)
- [ ] Refresh tokens implementados y seguros
- [ ] Todos los endpoints tienen `@RolesAllowed` o `@PermitAll`
- [ ] Roles mínimos necesarios asignados por endpoint
- [ ] Test de autorización para cada endpoint

### ✅ **Validación y sanitización**
- [ ] Todos los DTOs tienen validaciones `@Valid`
- [ ] Campos de entrada tienen límites de tamaño
- [ ] Emails validados con regex estricto
- [ ] URLs validadas contra whitelist
- [ ] Queries JPA usan parámetros tipados

### ✅ **Configuración de producción**
- [ ] HTTPS obligatorio (`quarkus.http.ssl.port=8443`)
- [ ] Variables sensibles externalizadas
- [ ] Logs de producción sin datos sensibles
- [ ] Debug/Dev endpoints deshabilitados
- [ ] Rate limiting configurado

### ✅ **Dependencias y vulnerabilidades**
- [ ] `mvn dependency:analyze` sin vulnerabilidades críticas
- [ ] Dependencias actualizadas a versiones seguras
- [ ] OWASP Dependency Check passed
- [ ] No dependencias con licencias restrictivas

### ✅ **Monitoreo y auditoría**
- [ ] Logs de auditoría configurados
- [ ] Métricas de seguridad habilitadas
- [ ] Alertas de seguridad configuradas
- [ ] Correlation IDs en todas las requests

### ✅ **Base de datos**
- [ ] Conexión cifrada (SSL/TLS)
- [ ] Usuario con permisos mínimos
- [ ] Backup y recovery plan documentado
- [ ] No datos sensibles en plain text

---

## 9. Referencias
- [Quarkus Security Guide](https://quarkus.io/guides/security)
- [MicroProfile JWT](https://microprofile.io/project/eclipse/microprofile-jwt-auth)
- [OWASP Top 10](https://owasp.org/www-project-top-ten/)
- [Jakarta Validation](https://jakarta.ee/specifications/bean-validation/3.0/)

