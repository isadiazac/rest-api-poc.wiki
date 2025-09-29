# Wiki de APIs REST

## Introducción
Una **API REST (Representational State Transfer)** es un estilo de arquitectura que permite la comunicación entre sistemas distribuidos mediante HTTP.  
Se utiliza ampliamente en aplicaciones web, móviles y microservicios, ya que es flexible, escalable y fácil de integrar.

---

## Principios REST
- **Stateless** → cada request es independiente y contiene la información necesaria.  
- **Uniform Interface** → URLs claras y consistentes para identificar recursos.  
- **Layered System** → capas como seguridad, caché y balanceadores.  
- **Representación de recursos** → JSON o XML.  

---

## Buenas prácticas de diseño
- Uso correcto de verbos HTTP: `GET`, `POST`, `PUT`, `DELETE`.  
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
- Riesgos: inyección, XSS, CSRF, sobreexposición de datos  
- Medidas: HTTPS, validación de entrada, JWT/OAuth2, rate limiting  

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
```
src/  
  routes/       → Endpoints de auth y tasks  
  middleware/   → Middleware de autenticación  
  db/           → Configuración y migraciones  
  index.js      → Archivo principal  

docker-compose.yml → Orquestación de contenedores  
Dockerfile          → Imagen de la API  
schema.sql          → Esquema inicial de BD  
openapi.yaml        → Documentación OpenAPI  
test/               → Scripts de prueba (K6)  
```

### Configuración
Clonar el repositorio:
```bash
git clone https://github.com/isadiazac/rest-api-poc.git
cd rest-api-poc
```

Configurar archivo **.env** con PostgreSQL y JWT.  

Levantar contenedores:
```bash
docker compose up --build
```

- API disponible en: [http://localhost:3000](http://localhost:3000)  
- PostgreSQL escucha en el puerto `5432`  

Ejecutar migraciones:
```bash
docker exec -it rest_api_poc_api node src/index.js migrate
```

### Endpoints
- **GET /health** – Health check  
- **POST /api/v1/auth/register** – Registrar usuario  
- **POST /api/v1/auth/login** – Iniciar sesión  
- **GET /api/v1/tasks** – Listar tareas  
- **POST /api/v1/tasks** – Crear tarea  
- **PUT /api/v1/tasks/{id}** – Marcar completada  
- **DELETE /api/v1/tasks/{id}** – Eliminar tarea  

### Pruebas de carga con K6
```bash
docker run --rm -i -v ${PWD}/test:/scripts -w /scripts grafana/k6 run k6_load_test.js
```
Simula usuarios logueándose y consultando tareas.

### Uso con contenedores
Entrar al contenedor:
```bash
docker exec -it rest_api_poc_api bash
```

Salir con:
```bash
exit
```
o `Ctrl+D`.

Detener servicios:
```bash
docker compose down
```

### Usuario de prueba
- **Usuario:** `isabela`  
- **Contraseña:** `123456`  
