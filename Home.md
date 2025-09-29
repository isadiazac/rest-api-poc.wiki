<wiki>
  <section title="Introducción">
    <p>Una API REST (Representational State Transfer) es un estilo de arquitectura que permite la comunicación entre sistemas distribuidos mediante HTTP.</p>
    <p>Se utiliza ampliamente en web apps, móviles y microservicios, ya que es flexible, escalable y fácil de integrar.</p>
  </section>

  <section title="Principios REST">
    <bullet>Stateless → cada request es independiente y contiene la información necesaria.</bullet>
    <bullet>Uniform Interface → URLs claras y consistentes para identificar recursos.</bullet>
    <bullet>Layered System → capas como seguridad, caché y balanceadores.</bullet>
    <bullet>Representación de recursos → JSON o XML.</bullet>
  </section>

  <section title="Buenas prácticas de diseño">
    <bullet>Uso correcto de verbos HTTP (GET, POST, PUT, DELETE).</bullet>
    <bullet>Endpoints claros: /api/v1/users, /api/v1/tasks/{id}</bullet>
    <bullet>Versionado: /api/v1/</bullet>
    <bullet>Seguridad: HTTPS, JWT, OAuth2</bullet>
  </section>

  <section title="Documentación con Swagger / OpenAPI">
    <link url="https://swagger.io/">Swagger</link>
    <link url="https://www.openapis.org/">OpenAPI Initiative</link>
    <bullet>Documentación interactiva</bullet>
    <bullet>Pruebas en vivo</bullet>
    <bullet>Facilita onboarding de nuevos devs</bullet>
  </section>

  <section title="Comparación REST vs gRPC vs GraphQL">
    <table>
      <header>
        <col>Característica</col>
        <col>REST</col>
        <col>gRPC</col>
        <col>GraphQL</col>
      </header>
      <row>
        <col>Formato</col>
        <col>JSON / XML</col>
        <col>Protobuf (binario)</col>
        <col>JSON</col>
      </row>
      <row>
        <col>Velocidad</col>
        <col>Media</col>
        <col>Muy alta</col>
        <col>Media</col>
      </row>
      <row>
        <col>Facilidad de uso</col>
        <col>Muy fácil (HTTP/JSON)</col>
        <col>Requiere configuración</col>
        <col>Alta, curva de aprendizaje en queries</col>
      </row>
      <row>
        <col>Casos de uso</col>
        <col>Web, móviles, microservicios simples</col>
        <col>Comunicación entre microservicios</col>
        <col>Apps con datos complejos y flexibles</col>
      </row>
      <row>
        <col>Documentación</col>
        <col>Swagger, OpenAPI</col>
        <col>Protobuf schema</col>
        <col>SDL</col>
      </row>
      <row>
        <col>Ventajas</col>
        <col>Estándar, simple</col>
        <col>Eficiente, rápido</col>
        <col>Flexibilidad, evita overfetching</col>
      </row>
      <row>
        <col>Desventajas</col>
        <col>Más lento, sobrecarga de datos</col>
        <col>Complejo, soporte limitado</col>
        <col>Consultas costosas, requiere buen diseño</col>
      </row>
    </table>
  </section>

  <section title="Pruebas de rendimiento y seguridad">
    <subsection title="Rendimiento">
      <bullet>Herramientas: JMeter, k6, Apache Bench</bullet>
      <bullet>Métricas: latencia, concurrencia, throughput</bullet>
    </subsection>
    <subsection title="Seguridad">
      <bullet>Referencia: OWASP Top 10</bullet>
      <bullet>Riesgos: inyección, XSS, CSRF, sobreexposición</bullet>
      <bullet>Medidas: HTTPS, validación, JWT/OAuth2, rate limiting</bullet>
    </subsection>
  </section>

  <section title="ToDo API PoC">
    <p>Proyecto de prueba de concepto (PoC) de una API REST para manejo de tareas. Incluye autenticación JWT y persistencia en PostgreSQL.</p>

    <subsection title="Tecnologías">
      <bullet>Node.js (ES Modules)</bullet>
      <bullet>Express</bullet>
      <bullet>PostgreSQL</bullet>
      <bullet>Docker & Docker Compose</bullet>
      <bullet>K6 (pruebas de carga)</bullet>
    </subsection>

    <subsection title="Estructura del proyecto">
      <code>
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
      </code>
    </subsection>

    <subsection title="Configuración">
      <code>git clone https://github.com/isadiazac/rest-api-poc.git</code>
      <code>cd rest-api-poc</code>
      <p>Configurar archivo .env con PostgreSQL y JWT.</p>
      <code>docker compose up --build</code>
      <p>API: http://localhost:3000 – PostgreSQL: 5432</p>
      <code>docker exec -it rest_api_poc_api node src/index.js migrate</code>
    </subsection>

    <subsection title="Endpoints">
      <bullet>GET /health – Health check</bullet>
      <bullet>POST /api/v1/auth/register – Registrar usuario</bullet>
      <bullet>POST /api/v1/auth/login – Iniciar sesión</bullet>
      <bullet>GET /api/v1/tasks – Listar tareas</bullet>
      <bullet>POST /api/v1/tasks – Crear tarea</bullet>
      <bullet>PUT /api/v1/tasks/{id} – Marcar completada</bullet>
      <bullet>DELETE /api/v1/tasks/{id} – Eliminar tarea</bullet>
    </subsection>

    <subsection title="Pruebas de carga con K6">
      <code>
        docker run --rm -i -v ${PWD}/test:/scripts -w /scripts grafana/k6 run k6_load_test.js
      </code>
      <p>Simula usuarios logueándose y consultando tareas.</p>
    </subsection>

    <subsection title="Uso con contenedores">
      <code>docker exec -it rest_api_poc_api bash</code>
      <p>Salir con exit o Ctrl+D</p>
      <code>docker compose down</code>
    </subsection>

    <subsection title="Usuario de prueba">
      <bullet>Usuario: isabela</bullet>
      <bullet>Contraseña: 123456</bullet>
    </subsection>
  </section>
</wiki>
