# API Stand Tests - REST API Testing

## What is this?
This repository contains test cases and validations for a REST API, demonstrating backend testing skills, status code validation and JSON response verification.

## Product / Functionality under test
- REST API for stand/resource management
- Endpoints for CRUD operations and response validations

## Objective
Validate that API endpoints respond correctly with expected status codes, data and formats, ensuring backend quality before frontend integration.

## Scope
**Included:**
- Status code validation (200, 201, 400, 404, etc.)
- JSON response structure verification
- Test cases for critical endpoints
- Input validation testing
- Test case documentation

**Not included:**
- API performance testing (load testing)
- Advanced security testing (authentication, complex authorizations)
- Frontend integration testing

## Artifacts in this folder
| File | Description | Skill demonstrated |
|---------|-------------|---------------------|
| View full repository | API test cases and execution | Requests, Python, test design, API validation |

## Key decisions
- **Prioritized critical endpoints** that directly impact product functionality
- **Focused on status code validation** because they are key indicators of API health and facilitate debugging
- **Used Python + Requests** as they are lightweight, effective and widely used in the industry
- **Documented test cases** to facilitate review and maintenance by other QAs

## Results
- Documented test cases for API endpoints
- Status code and response structure validations implemented
- Early backend bug detection before frontend integration
- Coverage of basic positive and negative scenarios

## What would I improve next?
- Add load and performance testing with tools like locust or JMeter
- Implement more robust JSON schema validations (jsonschema library)
- Integrate with CI/CD for automatic execution on each deploy
- Add authentication and authorization tests
- Expand coverage to more endpoints and edge cases

---

# API Stand Tests - REST API Testing

## ¿Que es esto?
Este repositorio contiene casos de prueba y validaciones para una API REST, demostrando habilidades en testing de backend, validacion de status codes y verificacion de respuestas JSON.

## Producto / Funcionalidad bajo prueba
- API REST de stand/gestion de recursos
- Endpoints para operaciones CRUD y validaciones de respuestas

## Objetivo
Validar que los endpoints de la API respondan correctamente con los status codes, datos y formatos esperados, asegurando la calidad del backend antes de la integracion con el frontend.

## Alcance
**Incluido:**
- Validacion de status codes (200, 201, 400, 404, etc.)
- Verificacion de estructura de respuestas JSON
- Casos de prueba para endpoints criticos
- Testing de validaciones de entrada
- Documentacion de casos de prueba

**No incluido:**
- Testing de rendimiento de API (load testing)
- Pruebas de seguridad avanzadas (autenticacion, autorizaciones complejas)
- Testing de integracion con frontend

## Artefactos en esta carpeta
| Archivo | Descripcion | Habilidad demostrada |
|---------|-------------|---------------------|
| Ver repositorio completo | Casos de prueba y ejecucion de API testing | Requests, Python, test design, API validation |

## Decisiones clave
- **Priorice endpoints criticos** que impactan directamente la funcionalidad del producto
- **Enfoque en validacion de status codes** porque son indicadores clave de salud de la API y facilitan debugging
- **Use Python + Requests** por ser herramientas ligeras, efectivas y ampliamente usadas en la industria
- **Documente casos de prueba** para facilitar revision y mantenimiento por otros QA

## Resultados
- Casos de prueba documentados para endpoints de la API
- Validaciones de status codes y estructura de respuestas implementadas
- Deteccion temprana de bugs de backend antes de integracion con frontend
- Cobertura de escenarios positivos y negativos basicos

## ¿Que mejoraria despues?
- Agregar pruebas de carga y rendimiento con herramientas como locust o JMeter
- Implementar validaciones de schema JSON mas robustas (jsonschema library)
- Integrar con CI/CD para ejecucion automatica en cada deploy
- Agregar pruebas de autenticacion y autorizaciones
- Expandir cobertura a mas endpoints y casos de borde

---

**Mentalidad QA:** Este proyecto demuestra mi capacidad para probar el backend de forma independiente del frontend. Entiendo que una API solida es la base de cualquier aplicacion web moderna, y que validar status codes y estructuras de respuesta previene bugs dificiles de rastrear en el frontend.
