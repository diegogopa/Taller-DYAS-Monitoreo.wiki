# Arquitectura de observabilidad

```mermaid
flowchart LR
    k6["k6<br/>(tráfico)"] -->|"POST /api/pedidos<br/>GET /api/pedidos/{id}"| P["pedidos :8081"]
    k6 -->|"GET /api/inventario/{producto}"| I["inventario :8082<br/>+ simulador de fallas"]
    P -->|"POST /reservas<br/>+ encabezado traceparent"| I

    subgraph Señales
      direction TB
      PR["Prometheus :9090<br/>scrape cada 5 s<br/>+ reglas de alerta"]
      J["Jaeger :16686<br/>recibe OTLP :4318"]
      G["Grafana :3000<br/>dashboard aprovisionado"]
    end

    PR -.->|"pull: GET /actuator/prometheus"| P
    PR -.->|"pull: GET /actuator/prometheus"| I
    P ==>|"push: spans por OTLP"| J
    I ==>|"push: spans por OTLP"| J
    G -->|PromQL| PR
    G -->|"traza por traceId"| J
```

Las flechas punteadas son **pull** (Prometheus va a buscar las métricas) y las gruesas son **push** (cada servicio envía sus spans a Jaeger).

## Qué hace cada componente

| Componente | Qué hace |
|------------|----------|
| **pedidos** | Recibe los pedidos. Antes de confirmarlos llama a `inventario` para reservar unidades. Publica la métrica de negocio `pedidos_total` (Counter, por resultado). |
| **inventario** | Guarda el stock en memoria y publica `inventario_stock` (Gauge, por producto). Tiene un **simulador de fallas** (`/api/fallas`) para agregar errores o latencia en caliente. |
| **Spring Boot Actuator + Micrometer** | Instrumentan los dos servicios: métricas HTTP con histograma (para calcular percentiles), métricas de la JVM y las de negocio. Las publican en `/actuator/prometheus`. |
| **OpenTelemetry** | Crea un span por cada petición recibida y por cada llamada saliente, propaga el `traceId` con el encabezado `traceparent` y envía los spans por OTLP. También agrega `[traceId-spanId]` a cada línea de log. |
| **Prometheus** | Cada 5 s lee `/actuator/prometheus` de los dos servicios (modelo pull), guarda las series de tiempo y evalúa las reglas de `prometheus/alertas.yml`. |
| **Grafana** | Muestra el dashboard *Tienda - Observabilidad*. Las fuentes de datos (Prometheus y Jaeger) y el dashboard se **aprovisionan desde archivos del repositorio**: nada se configura a mano. |
| **Jaeger** | Recibe los spans de los dos servicios, arma las trazas y calcula el grafo de dependencias. |
| **k6** | Genera tráfico constante. Solo corre con `docker compose run` porque tiene `profiles: ["trafico"]`. |

Los dos servicios salen **de la misma imagen Docker** (`dyasmonitoreo/tienda:1.0`): el perfil de Spring (`SPRING_PROFILES_ACTIVE`) decide cuál se ejecuta.

## Targets de Prometheus

Los dos servicios del job `tienda` en **UP**, con un scrape de 6 a 9 ms cada 5 segundos:

![targets](imagenes/04-targets.png)
