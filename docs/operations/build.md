# Build Guide — Proyecto Quarkus 3 / Java 21

## 1. Propósito
Definir el proceso de **construcción y empaquetado** del proyecto, asegurando consistencia entre entornos de desarrollo, CI/CD y producción.

---

## 2. Requisitos
- Java 21 JDK instalado
- Maven 3.8+ (`./mvnw` incluido)
- Docker (opcional, para contenedores)
- PostgreSQL 16 (local o remoto)
- Git

---

## 3. Estructura del proyecto
project-root/
├── src/main/java/        → código fuente
├── src/main/resources/   → configuración y archivos estáticos
├── src/test/java/        → tests unitarios y de integración
├── pom.xml               → configuración de Maven
└── Dockerfile            → construcción de imagen para despliegue

---

## 4. Comandos principales de Maven

### 4.1 Limpieza y compilación
```bash
./mvnw clean compile
```
### 4.2 Ejecutar pruebas
```bash
./mvnw test
```
### 4.3 Empaquetar JAR ejecutable
```bash
./mvnw package
```

- El JAR final se encuentra en target/
- Se recomienda usar el perfil de production para builds finales

### 4.4 Ejecutar en modo desarrollo
```bash
./mvnw quarkus:dev
```
- Arranca la aplicación con hot reload
- Swagger UI disponible en http://localhost:8080/q/swagger-ui/

### 4.5 Verificar cobertura y calidad
```bash
./mvnw verify
```
- Ejecuta tests, análisis de código y validaciones.


## 5. Variables de entorno
- QUARKUS_PROFILE → define el perfil (dev, test, prod)
- DB_URL → URL de la base de datos PostgreSQL
- DB_USER → usuario
- DB_PASSWORD → contraseña
- JWT_SECRET → clave secreta para JWT

## Ejemplo:
export QUARKUS_PROFILE=dev
export DB_URL=jdbc:postgresql://localhost:5432/dbname
export DB_USER=root
export DB_PASSWORD=root
export JWT_SECRET=miclave123

## 6. Construcción de Docker

### 6.1 Multi-stage Dockerfile optimizado
```dockerfile
# Build stage
FROM maven:3.8.6-openjdk-21-slim AS build
WORKDIR /app

# Copy only dependency files first (for layer caching)
COPY pom.xml .
COPY .mvn .mvn
COPY mvnw .
RUN ./mvnw dependency:go-offline

# Copy source and build
COPY src ./src
RUN ./mvnw clean package -DskipTests

# Runtime stage  
FROM registry.access.redhat.com/ubi8/openjdk-21-runtime:latest

# Create app user (security best practice)
RUN useradd -r -s /bin/false appuser

# Copy built application
COPY --from=build /app/target/quarkus-app/ /app/
COPY --from=build /app/target/quarkus-app/lib/ /app/lib/
COPY --from=build /app/target/quarkus-app/app/ /app/app/
COPY --from=build /app/target/quarkus-app/quarkus/ /app/quarkus/

# Set ownership and permissions
RUN chown -R appuser:appuser /app
USER appuser

EXPOSE 8080
ENTRYPOINT ["java", "-jar", "/app/quarkus-run.jar"]
```

### 6.2 Dockerfile para compilación nativa (GraalVM)
```dockerfile
FROM quay.io/quarkus/quarkus-micro-image:2.0
COPY target/*-runner /application
EXPOSE 8080
USER 1001
ENTRYPOINT ["./application", "-Dquarkus.http.host=0.0.0.0"]
```

### 6.3 Comandos Docker optimizados
```bash
# Build imagen con cache
docker build --target build -t proyecto-api:build .
docker build --from build -t proyecto-api:latest .

# Multi-platform build
docker buildx build --platform linux/amd64,linux/arm64 -t proyecto-api:latest .

# Ejecutar con variables de entorno seguras
docker run -d -p 8080:8080 \
  --env-file .env.prod \
  --restart unless-stopped \
  --name proyecto-api \
  proyecto-api:latest
```

## 7. Integración CI/CD

### 7.1 GitHub Actions workflow ejemplo
```yaml
# .github/workflows/ci.yml
name: CI/CD Pipeline

on:
  push:
    branches: [ main, develop ]
  pull_request:
    branches: [ main ]

jobs:
  test:
    runs-on: ubuntu-latest
    
    services:
      postgres:
        image: postgres:15
        env:
          POSTGRES_PASSWORD: postgres
          POSTGRES_DB: testdb
        options: >-
          --health-cmd pg_isready
          --health-interval 10s
          --health-timeout 5s
          --health-retries 5

    steps:
    - uses: actions/checkout@v3
    
    - name: Set up JDK 21
      uses: actions/setup-java@v3
      with:
        java-version: '21'
        distribution: 'temurin'
        cache: maven
    
    - name: Run tests
      run: ./mvnw clean verify
    
    - name: Upload coverage reports
      uses: codecov/codecov-action@v3
      with:
        file: target/site/jacoco/jacoco.xml

  security-scan:
    runs-on: ubuntu-latest
    steps:
    - uses: actions/checkout@v3
    
    - name: OWASP Dependency Check
      uses: dependency-check/Dependency-Check_Action@main
      with:
        project: 'proyecto-api'
        path: '.'
        format: 'ALL'
    
    - name: Upload dependency check results
      uses: actions/upload-artifact@v3
      with:
        name: dependency-check-report
        path: reports/

  build-and-deploy:
    needs: [test, security-scan]
    runs-on: ubuntu-latest
    if: github.ref == 'refs/heads/main'
    
    steps:
    - uses: actions/checkout@v3
    
    - name: Build Docker image
      run: |
        docker build -t ${{ secrets.REGISTRY }}/proyecto-api:${{ github.sha }} .
        docker push ${{ secrets.REGISTRY }}/proyecto-api:${{ github.sha }}
    
    - name: Deploy to staging
      run: |
        # Your deployment script here
        echo "Deploying to staging..."
```

### 7.2 GitLab CI/CD alternativo
```yaml
# .gitlab-ci.yml
stages:
  - test
  - security
  - build
  - deploy

variables:
  MAVEN_OPTS: "-Dmaven.repo.local=$CI_PROJECT_DIR/.m2/repository"

cache:
  paths:
    - .m2/repository/

test:
  stage: test
  image: maven:3.8.6-openjdk-21
  services:
    - postgres:15
  variables:
    POSTGRES_DB: testdb
    POSTGRES_USER: postgres
    POSTGRES_PASSWORD: postgres
  script:
    - ./mvnw clean verify
  artifacts:
    reports:
      junit: target/surefire-reports/TEST-*.xml
      coverage_report:
        coverage_format: jacoco
        path: target/site/jacoco/jacoco.xml

security:
  stage: security
  image: owasp/dependency-check:latest
  script:
    - dependency-check --project proyecto-api --scan . --format ALL
  artifacts:
    paths:
      - dependency-check-report.html
```

### 7.3 Maven profiles para CI/CD
```xml
<!-- pom.xml profiles -->
<profiles>
  <profile>
    <id>ci</id>
    <properties>
      <quarkus.test.profile>ci</quarkus.test.profile>
      <skipITs>false</skipITs>
    </properties>
  </profile>
  
  <profile>
    <id>coverage</id>
    <build>
      <plugins>
        <plugin>
          <groupId>org.jacoco</groupId>
          <artifactId>jacoco-maven-plugin</artifactId>
          <executions>
            <execution>
              <goals>
                <goal>prepare-agent</goal>
              </goals>
            </execution>
            <execution>
              <id>report</id>
              <phase>test</phase>
              <goals>
                <goal>report</goal>
              </goals>
            </execution>
          </executions>
        </plugin>
      </plugins>
    </build>
  </profile>
</profiles>
```


## 8. Buenas prácticas de build
- Usar siempre la versión de Maven incluida (./mvnw) para consistencia.
- Limpiar (clean) antes de empaquetar.
- Nunca subir JARs a Git.
- Mantener variables de entorno sensibles fuera del código.
- Verificar cobertura mínima antes de mergear a main/master.


## 9. Referencias
- Quarkus Maven Guide￼
- Dockerizing Quarkus￼
- PostgreSQL JDBC￼
- Quarkus Profiles￼
