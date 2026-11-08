# Reflexión final

## ¿Qué diferencia hay entre monitoreo y observabilidad? Ejemplo con este taller

El **monitoreo** responde preguntas que se conocen de antemano y avisa cuando algo se sale de lo normal: las reglas `TasaDeErroresAlta` y `LatenciaP95Alta` son monitoreo. Alguien decidió de antemano que más de 5 % de errores o un p95 mayor a 500 ms es un problema.

La **observabilidad** es poder responder preguntas **que nadie anticipó** a partir de los datos que el sistema produce. Cuando se disparó la alerta de errores, la alerta no decía *dónde* nacía el problema. Con las mismas señales se pudo preguntar algo nuevo: ¿el 17 % de pedidos es un problema de pedidos o viene de otro lado? El traceId del log llevó al log de inventario y a la traza, que mostraron que el error nacía en inventario. Igual con la latencia: ninguna alerta dice "el tiempo se va en inventario", pero la traza lenta lo mostró en una imagen. Monitoreo es saber **que** algo falla; observabilidad es poder averiguar **por qué**.

## ¿Por qué la latencia se mide con percentiles y no con el promedio?

Porque **el promedio esconde a los usuarios que peor la pasan**. Si 95 peticiones tardan 10 ms y 5 tardan 2 s, el promedio es 110 ms, un valor que no vivió ningún usuario: 95 tuvieron una experiencia excelente y 5 una muy mala. El p95 dice "el 95 % de las peticiones tardó menos de esto", así que si sube, una parte real de los usuarios está sufriendo. Además, el promedio se mueve poco cuando solo una parte del tráfico se vuelve lenta. Por eso el SLO del curso y la alerta `LatenciaP95Alta` usan p95, y por eso hay que publicar el histograma (`percentiles-histogram.http.server.requests=true`) para poder calcularlo.

## ¿Por qué los errores 404 y 409 no cuentan para la alerta de tasa de errores?

Porque no son **fallas del servidor** sino **respuestas correctas a peticiones que no se pueden cumplir**: el producto no existe (404) o no hay stock (409). El sistema funcionó exactamente como debía. Si contaran, la alerta se dispararía por el comportamiento de los clientes y no por un problema del servicio. En el taller, k6 genera 404 y 409 todo el tiempo, y con ellos la alerta estaría siempre encendida. Una alerta que suena sin que haya nada que arreglar enseña al equipo a ignorarla. Los 4xx se vigilan como **métricas de negocio** (`pedidos_total{resultado="sin_stock"}`: ventas perdidas por falta de stock), no como alerta de disponibilidad.

## ¿Qué pasaría con las trazas si `InventarioClienteHttp` usara `RestClient.create()`?

La llamada funcionaría igual, pero **no llevaría el encabezado `traceparent`**. El `RestClient.Builder` que inyecta Spring Boot viene instrumentado por Micrometer Tracing: crea el span `http post` del cliente y agrega el encabezado. Con `RestClient.create()`:

- Inventario no recibiría el traceId y **empezaría una traza nueva**: en Jaeger aparecerían **dos trazas separadas** por cada pedido, una de cada servicio, en lugar de una con 3 spans.
- Desaparecería el span `http post` de pedidos, así que no se podría medir el tiempo de red entre servicios.
- El grafo *System Architecture* no mostraría la flecha `pedidos → inventario`.
- Los logs de pedidos e inventario tendrían **traceIds distintos**, así que la correlación del paso 7 se rompería.

## ¿Qué tendríamos que agregar para obtener la bonificación de observabilidad de la entrega 3?

Para el proyecto del curso (CampusFix, Java 21, arquitectura hexagonal y H2):

1. **Dependencias:** Actuator, `micrometer-registry-prometheus` y `spring-boot-starter-opentelemetry`, con las propiedades de `application.properties` del taller (histograma de latencia, muestreo y endpoint OTLP). Si el proyecto sigue sin Spring Boot, usar el agente Java de OpenTelemetry y la librería cliente de Prometheus.
2. **Copiar `prometheus/` y `grafana/`** y los servicios del `docker-compose.yaml`, cambiando los targets de `prometheus.yml` por los del proyecto.
3. **Un dashboard aprovisionado ligado al SLO** del Corte 2: latencia p95, tasa de error y throughput, con el umbral del SLO como línea de referencia, como en el panel de latencia de este taller.
4. **Métricas de negocio propias** del dominio: incidencias reportadas por canal (QR o formulario), incidencias que superan el SLA y tiempo de atención (`Timer`). La política de SLA del proyecto es exactamente el tipo de cosa que conviene medir.
5. **Al menos una regla de alerta** sobre errores 5xx o p95, con `for` para no avisar por picos.
6. **Trazas que crucen al menos dos componentes**: en CampusFix, la API y el adaptador de mantenimiento externo, o la base de datos (agregando spans de JDBC).
7. **Logs con traceId** (vienen gratis con la configuración) y, si se elige esa vía, centralizados con Loki.
8. **Proteger `/actuator`** y cambiar la contraseña `admin/admin` de Grafana antes de exponer nada.

La lección más útil del taller para el proyecto es que **cada tipo de falla mueve una señal distinta**. Los errores no subieron la latencia y la latencia no generó errores; la alerta decía *que* había un problema, el log *qué* era y la traza *dónde* estaba. Sin las tres, el diagnóstico de la entrega 3 sería adivinar.
