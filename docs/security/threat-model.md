# Threat Model — Proyecto Quarkus 3 / Java 21

## 1. Propósito
Identificar y analizar amenazas potenciales al sistema, describiendo los riesgos, sus posibles impactos y las mitigaciones implementadas o planificadas.

Este documento se mantiene vivo y debe actualizarse ante cambios de arquitectura o seguridad.

---

## 2. Alcance
Incluye todos los componentes del backend Quarkus:
- APIs REST expuestas al público (`/api/v1/*`)
- Base de datos PostgreSQL
- Autenticación y autorización (JWT)
- Logs y trazabilidad
- Integraciones externas

---

## 3. Metodología
Modelo basado en **STRIDE**:
| Categoría | Riesgo |
|------------|--------|
| **S**poofing | Suplantación de identidad |
| **T**ampering | Alteración de datos |
| **R**epudiation | Falta de trazabilidad |
| **I**nformation disclosure | Fuga de información |
| **D**enial of service | Interrupción del servicio |
| **E**levation of privilege | Escalada de privilegios |

---

## 4. Identificación de activos críticos
| Activo | Descripción | Nivel de sensibilidad |
|--------|--------------|------------------------|
| Credenciales JWT | Tokens de sesión de usuario | Alto |
| Base de datos de usuarios | Datos personales | Alto |
| API pública `/api/v1` | Punto de entrada principal | Alto |
| Logs de auditoría | Registros de actividad | Medio |
| Variables de entorno | Claves y secretos | Alto |

---

## 5. Amenazas principales y mitigaciones

| ID | Amenaza | Descripción | Impacto | Mitigación actual | Estado |
|----|----------|-------------|----------|-------------------|--------|
| T1 | **Suplantación JWT** | Robo o falsificación de token | Alto | Firmado con HS256 + expiración corta (15 min) | ✅ Mitigado |
| T2 | **Inyección SQL** | Parámetros inseguros en consultas | Alto | Uso de JPA + parámetros tipados + validación | ✅ Mitigado |
| T3 | **Fuga de datos sensibles** | Exposición de contraseñas o tokens | Alto | Filtros en logs + DTO sin datos privados | ✅ Mitigado |
| T4 | **Ataque DoS** | Exceso de requests simultáneos | Medio | Configuración de rate-limiting / Quarkus Filter | 🟡 Parcial |
| T5 | **CORS abierto** | Solicitudes desde orígenes no confiables | Medio | Configuración CORS explícita | ✅ Mitigado |
| T6 | **Escalada de privilegios** | Usuario normal accede a recursos admin | Alto | Validación de roles con `@RolesAllowed` | ✅ Mitigado |
| T7 | **Dependencias vulnerables** | Librerías desactualizadas o inseguras | Medio | Revisión periódica con `mvn versions:display-dependency-updates` | 🟡 Pendiente |
| T8 | **Configuración insegura en producción** | Logs o endpoints abiertos | Alto | Revisión previa al despliegue (`security.md`) | 🟢 En revisión |

---

## 6. Diagrama lógico (resumen del flujo seguro)

```text
[Cliente] --(JWT Auth)--> [API REST Quarkus] --(JPA)--> [PostgreSQL]
       \                                                
        \----(Logs + Audit)--> [Sistema de monitoreo ELK]
```

## 7. Recomendaciones pendientes
- Implementar rate-limiting nativo en Quarkus (Extensión o proxy inverso).
- Monitorear expiración de tokens JWT mediante refresh tokens.
- Configurar auditoría de acceso a datos sensibles.
- Automatizar escaneo de vulnerabilidades en CI/CD (OWASP Dependency-Check o Snyk).

## 8. Validaciones periódicas
- Revisión trimestral de amenazas.
- Auditoría de dependencias cada release.
- Simulaciones de ataques (Pentest interno o externo).
- Validación de configuración SSL/TLS.

## 9. Referencias
- OWASP Threat Modeling Cheat Sheet￼
- Microsoft STRIDE Model￼
- Quarkus Security Guide￼
- OWASP Dependency-Check￼