# Wiki de APIs REST

## Introducción
Una API REST (Representational State Transfer) es un estilo de arquitectura que permite la comunicación entre sistemas distribuidos mediante HTTP.  
Se utiliza ampliamente en web apps, móviles y microservicios, ya que es flexible, escalable y fácil de integrar.

---

## Principios REST
- **Stateless** → cada request es independiente y contiene la información necesaria.  
- **Uniform Interface** → URLs claras y consistentes para identificar recursos.  
- **Layered System** → capas como seguridad, caché y balanceadores.  
- **Representación de recursos** → JSON o XML.  

---

## Buenas prácticas de diseño
- Uso correcto de verbos HTTP (`GET`, `POST`, `PUT`, `DELETE`).  
- Endpoints claros: `/api/v1/users`, `/api/v1/tasks/{id}`  
- Versionado: `/api/v1/`  
- Seguridad: HTTPS, JWT, OAuth2  

---

## Documentación con Swagger / OpenAPI
- [Swagger](https://swagger.io/)  
- [OpenAPI Initiative](https://www.openapis.org/)  

**Beneficios:**  
- Documentación interactiva  
- Pruebas en vivo  
- Facilita onboarding de nuevos devs  

---

## Comparación: REST vs gRPC vs GraphQL

| Característica   | REST                         | gRPC                     | GraphQL                           |
|------------------|------------------------------|--------------------------|-----------------------------------|
| **Formato**      | JSON / XML                  | Protobuf (binario)       | JSON                              |
| **Velocidad**    | Media                        | Muy alta                 | Media                             |
| **Facilidad**    | Muy fácil (HTTP/JSON)        | Requiere configuración   | Alta, curva de aprendizaje en queries |
| **Casos de uso** | Web, móviles, microservicios | Comunicación entre microservicios | Apps con datos complejos y flexibles |
| **Documentación**| Swagger, OpenAPI             | Protobuf schema          | SDL                               |
| **Ventajas**     | Estándar, simple             | Eficiente, rápido        | Flexibilidad, evita overfetching  |
| **Desventajas**  | Más lento, sobrecarga datos  | Complejo, soporte limitado| Consultas costosas, requiere buen diseño |

---

## Pruebas de rendimiento y seguridad

### Rendimiento
- Herramientas: **JMeter**, **k6**, **Apache Bench**  
- Métricas: latencia, concurrencia, throughput  

### Seguridad
- Referencia: **OWASP Top 10**  
- Riesgos: inyección, XSS, CSRF, sobreexposición  
- Medidas: HTTPS, validación, JWT/OAuth2, rate limiting  

---

## ToDo API PoC
Proyecto de **prueba de concepto (PoC)** de una API REST para manejo de tareas.  
Incluye autenticación **JWT** y persistencia en **PostgreSQL**.

### Tecnologías
- Node.js (ES Modules)  
- Express  
- PostgreSQL  
- Docker & Docker Compose  
- K6 (pruebas de carga)  

### Estructura del proyecto
