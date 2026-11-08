# Taller de Monitoreo y Observabilidad

**Curso:** Diseño y Arquitectura de Software, Universidad de La Sabana (2026)

## Integrantes

| Nombre | Correo institucional |
|--------|----------------------|
| Diego Gomez | diegogopa@unisabana.edu.co |

> El taller se realizó de forma individual.

## Propósito

Instrumentar una aplicación Java + Spring Boot de dos servicios (`pedidos` e `inventario`) y montar, con un solo `docker compose up`, el stack para **saber si el sistema funciona bien y, cuando no, encontrar la causa**: métricas con Micrometer y Prometheus, dashboards en Grafana, trazas distribuidas con OpenTelemetry y Jaeger, alertas y logs correlacionados por `traceId`.

Repositorio: https://github.com/diegogopa/Taller-DYAS-Monitoreo

## Stack levantado

`mvn -B verify`: **47 pruebas, 0 fallos**, `All coverage checks have been met` y `BUILD SUCCESS` (Java 21). Después, `docker compose up -d --build` levantó los cinco servicios: `pedidos`, `inventario`, `prometheus` y `grafana` en `(healthy)`, y `jaeger` en `Up` (su imagen no trae herramientas para definir un healthcheck).

![docker compose ps](imagenes/02-compose-ps.png)

Prueba manual de la API: stock de `teclado` (50 000), pedido creado (`201`), `portatil` sin stock (`409`), `tablet` inexistente (`404`), consulta del pedido y la métrica propia `pedidos_total` con una serie por resultado.

![API](imagenes/03-api.png)

El tráfico se generó con `docker compose run --rm -e DURACION=30m k6`: 10 iteraciones por segundo, y en cada iteración consulta el stock, crea un pedido y lo consulta.

## Contenido

1. [[Arquitectura de observabilidad|Arquitectura]]
2. [[Métricas y PromQL|Metricas]]
3. [[Dashboard en Grafana|Dashboard]]
4. [[Trazas distribuidas|Trazas]]
5. [[Alertas|Alertas]]
6. [[Correlación métrica → log → traza|Correlacion]]
7. [[Reflexión final|Reflexion-final]]
