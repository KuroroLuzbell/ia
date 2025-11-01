# Test Guide — Proyecto Quarkus 3 / Java 21

## 1. Propósito
Definir las prácticas y estándares de prueba para garantizar la calidad, confiabilidad y estabilidad del código.  
Este documento aplica a todos los desarrolladores y CI/CD pipelines del proyecto.

---

## 2. Tipos de pruebas
| Tipo | Descripción | Librerías principales |
|------|--------------|------------------------|
| **Unitarias** | Validan métodos o clases individuales | JUnit 5, Mockito |
| **Integración** | Prueban la interacción entre capas o servicios | Quarkus Test, RestAssured |
| **Contratos** | Validan formato y consistencia de APIs REST | RestAssured, JSONAssert |
| **E2E (end-to-end)** | Simulan el flujo completo del sistema | Postman/Newman, Cypress (opcional) |

---

## 3. Estructura de directorios
src/
├── test/java/
│   ├── com/empresa/resource/   → tests de endpoints
│   ├── com/empresa/service/    → tests de lógica de negocio
│   ├── com/empresa/repository/ → tests de persistencia
│   └── com/empresa/util/       → helpers y utilitarios de test
└── test/resources/
└── data/                   → archivos mock o datasets

---

## 4. Herramientas y librerías
- **JUnit 5** → framework de testing principal  
- **Mockito** → mockeo de dependencias y servicios  
- **RestAssured** → pruebas HTTP/integración  
- **Hamcrest / AssertJ** → validaciones legibles  
- **Testcontainers** (opcional) → pruebas con bases reales en contenedores  
- **Jacoco** → cobertura de código

---

## 5. Ejecución de pruebas

### Local
```bash
./mvnw test
```

### Integración completa
```bash
./mvnw verify
```

### Con cobertura Jacoco
```bash
./mvnw clean verify -Pcoverage
```

### El reporte de cobertura se genera en:
target/site/jacoco/index.html

## 6. Convenciones de nombres y estructura
- Nombre de clase: <NombreClase>Test.java o <NombreClase>IT.java (para integración)
Ejemplo: UserServiceTest.java, UserResourceIT.java
- Métodos:
	* shouldCreateUser_whenValidData()
	* shouldFail_whenMissingEmail()
	* Mantener 1 clase de test por clase principal.
	* Usar Given / When / Then en los comentarios o nombres.



## 7. Reglas de implementación
- No acceder a servicios externos reales (usar mocks o contenedores).
- Evitar dependencias entre tests.
- Los tests deben ser reproducibles (mismos resultados siempre).
- Cada test debe:
	1.	Preparar datos de entrada.
	2.	Ejecutar la acción.
	3.	Validar resultado esperado.
	4.	Limpiar el entorno (si aplica).


## 8. Criterios de calidad
	•	Cobertura mínima: 80% de clases y métodos.
	•	Todos los endpoints deben tener al menos 1 test de éxito y 1 de error.
	•	Ejecutar mvn verify sin fallos antes del merge.
	•	Validar respuestas de error con estructura estándar (error, message).


## 9. Ejemplo de test unitario (UserServiceTest)
```bash
@QuarkusTest
class UserServiceTest {

    @Inject
    UserService userService;

    @Test
    void shouldCreateUser_whenValidData() {
        UserDTO dto = new UserDTO("test@example.com", "Test User");
        UserDTO result = userService.create(dto);
        assertNotNull(result);
        assertEquals("test@example.com", result.email());
    }
}
```

## 10. Ejemplo de test de integración (UserResourceIT)
```bash
@QuarkusTest
class UserResourceIT {

    @Test
    void shouldReturn200_whenListUsers() {
        given()
          .when().get("/api/v1/users")
          .then()
          .statusCode(200)
          .body("data", notNullValue());
    }
}
```

## 11. Integración con CI/CD
- Los pipelines ejecutan:
	1.	mvn clean verify
	2.	Generación de reportes de cobertura
	3.	Fallo si cobertura < 80%
	4.	Publicación de resultados (SonarQube, GitHub Actions, etc.)



## 12. Referencias
- Quarkus Testing Guide￼
- JUnit 5￼
- Mockito￼
- RestAssured￼
- Jacoco￼