# 📚 Índice de Documentación - Proyecto Quarkus

## 🗂️ **Navegación rápida**

| Documento | Propósito | Audiencia | Última actualización |
|-----------|-----------|-----------|---------------------|
| [📋 INSTRUCTIONS.md](./development/INSTRUCTIONS.md) | Directrices para IA y desarrollo | Desarrolladores, IA | 2025-10-31 |
| [🏗️ architecture.md](./development/architecture.md) | Arquitectura del sistema | Arquitectos, Devs, QA | 2025-10-31 |
| [🔒 SECURITY.md](./security/SECURITY.md) | Políticas de seguridad | Security, DevOps | 2025-10-31 |
| [🧪 TEST.md](./operations//TEST.md) | Estrategias de testing | QA, Desarrolladores | 2025-10-31 |
| [🏗️ build.md](./operations//build.md) | Construcción y CI/CD | DevOps, Desarrolladores | 2025-10-31 |
| [📋 api-guidelines.md](./development/api-guidelines.md) | Convenciones de API REST | Frontend, Backend | 2025-10-31 |
| [🛡️ threat-model.md](./security/threat-model.md) | Análisis de amenazas | Security, Arquitectos | 2025-10-31 |

---

## 🚀 **Quick Start**

### Para desarrolladores nuevos:
1. 📖 Leer [INSTRUCTIONS.md](./development/INSTRUCTIONS.md) - Convenciones del proyecto
2. 🏗️ Revisar [architecture.md](./development/architecture.md) - Entender la arquitectura  
3. 🔧 Seguir [build.md](./operations/build.md) - Configurar entorno local
4. 🧪 Consultar [TEST.md](./operations/TEST.md) - Ejecutar pruebas

### Para arquitectos/leads:
1. 🏗️ [architecture.md](./development/architecture.md) - Decisiones arquitectónicas
2. 🔒 [SECURITY.md](./security/SECURITY.md) - Revisión de seguridad
3. 🛡️ [threat-model.md](./security/threat-model.md) - Análisis de riesgos
4. 📋 [api-guidelines.md](./development/api-guidelines.md) - Estándares de API

### Para QA/Testing:
1. 🧪 [TEST.md](./operations/TEST.md) - Estrategias y herramientas
2. 🔒 [SECURITY.md](./security/SECURITY.md) - Checklist de seguridad
3. 📋 [api-guidelines.md](./development/api-guidelines.md) - Contratos de API

### Para DevOps:
1. 🏗️ [build.md](./operations/build.md) - CI/CD y deployment
2. 🔒 [SECURITY.md](./security/SECURITY.md) - Configuración segura
3. 🛡️ [threat-model.md](./security/threat-model.md) - Monitoreo de amenazas

---

## 🔗 **Enlaces importantes**

### **Stack tecnológico:**
- **Framework:** [Quarkus 3.5.0](https://quarkus.io/guides/)
- **Lenguaje:** [Java 21 LTS](https://openjdk.org/projects/jdk/21/)
- **Base de datos:** [PostgreSQL 15+](https://www.postgresql.org/docs/15/)
- **Testing:** [JUnit 5](https://junit.org/junit5/) + [RestAssured](https://rest-assured.io/)

### **Herramientas de desarrollo:**
- **Build:** [Maven](https://maven.apache.org/guides/)
- **Containers:** [Docker](https://docs.docker.com/)
- **Seguridad:** [JWT](https://jwt.io/) + [OWASP](https://owasp.org/www-project-top-ten/)

---

## ✅ **Checklist de desarrollo**

### Antes de comenzar desarrollo:
- [ ] Leer INSTRUCTIONS.md completo
- [ ] Configurar entorno según build.md
- [ ] Revisar architecture.md para patrones
- [ ] Configurar IDE con settings del proyecto

### Antes de commit:
- [ ] Tests pasan (`./mvnw verify`)
- [ ] Cobertura > 80%
- [ ] Seguir convenciones de api-guidelines.md
- [ ] Security checklist validado

### Antes de merge:
- [ ] Code review completado
- [ ] CI/CD pipeline verde
- [ ] Documentación actualizada
- [ ] Threat model revisado si aplica

---

## 🆘 **Solución de problemas comunes**

| Problema | Solución | Documento |
|----------|----------|-----------|
| Error de compilación | Verificar Java 21 y Maven | [build.md](./operations/build.md) |
| Tests fallan | Revisar configuración de BD | [TEST.md](./operations/TEST.md) |
| JWT no funciona | Verificar configuración seguridad | [SECURITY.md](./security/SECURITY.md) |
| API no cumple estándar | Revisar guidelines | [api-guidelines.md](./development/api-guidelines.md) |
| Vulnerabilidad detectada | Consultar threat model | [threat-model.md](./security/threat-model.md) |

---

## 📈 **Métricas de calidad**

### **Objetivos del proyecto:**
- ✅ **Cobertura de código:** > 80%
- ✅ **Tiempo de respuesta:** < 200ms promedio
- ✅ **Disponibilidad:** > 99.9%
- ✅ **Vulnerabilidades:** 0 críticas, < 5 medias
- ✅ **Documentación:** 100% APIs documentadas

### **Revisiones periódicas:**
- 📅 **Semanal:** Métricas de calidad y performance
- 📅 **Mensual:** Revisión de dependencias y seguridad
- 📅 **Trimestral:** Actualización de threat model y arquitectura

---

## 📞 **Contactos y soporte**

- **Arquitectura:** Team Lead / Senior Developer
- **Seguridad:** Security Team / DevSecOps
- **CI/CD:** DevOps Team / Platform Engineering
- **Testing:** QA Team / Test Automation

---

*Última actualización: 31 de octubre de 2025*  
*Versión de documentación: 2.0*