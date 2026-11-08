# Dashboard en Grafana

El dashboard **Tienda - Observabilidad** se carga solo al arrancar Grafana, desde `grafana/dashboards/tienda.json`. Las fuentes de datos vienen de `grafana/provisioning/datasources/datasources.yml`.

## Dashboard con tráfico de k6

![RED](imagenes/09a-grafana-red.png)
![Negocio y JVM](imagenes/09b-grafana-negocio-jvm.png)
![JVM después de recrear el stack](imagenes/10c-jvm.png)

| Fila | Panel | Qué muestra en la captura |
|------|-------|---------------------------|
| Tráfico HTTP (RED) | Peticiones por segundo | ~20 req/s por servicio. |
| | Tasa de errores 5xx | 0 %, por debajo de la línea roja del 5 %. |
| | Latencia p95 | Baja de ~12 ms a ~4 ms en pedidos y ~1 ms en inventario después del arranque. |
| | Peticiones por endpoint y código de estado | La mayoría son `GET /api/inventario/{producto} 200` y `POST /api/pedidos 201`, con algo de 404 y 409. |
| Métricas de negocio | Pedidos por resultado (por minuto) | ~500 confirmados por minuto y ~50 de `sin_stock` y `producto_inexistente`. |
| | Stock del inventario | Cada producto baja lentamente; `portatil` está en 0 desde el inicio. |
| JVM (USE) | Memoria heap usada | Sube y baja en sierra entre ~24 y ~56 MiB: es el recolector de basura liberando memoria. |
| | Uso de CPU del proceso | Por debajo del 2 % en estado estable. |

## Panel nuevo: "Peticiones por endpoint de inventario"

```promql
sum by (uri) (rate(http_server_requests_seconds_count{application="inventario", uri!~"/actuator.*"}[1m]))
```

El panel se agregó **directamente en `grafana/dashboards/tienda.json`**, el archivo aprovisionado, y se subió al repositorio. Para comprobar que queda versionado se recreó el stack desde cero (`docker compose down -v` y `docker compose up -d`): el panel apareció solo, sin configurar nada en la interfaz.

> Se editó el JSON en lugar de exportar desde la interfaz porque Grafana 13 puede exportar en un formato de dashboard más nuevo que el que usa el aprovisionamiento por archivos (`schemaVersion` 41).

![Panel nuevo](imagenes/10-panel-nuevo.png)
![Panel nuevo en detalle](imagenes/10b-panel-nuevo-detalle.png)

**Lectura:** inventario recibe **~10 req/s en cada endpoint**: `/api/inventario/{producto}` (las consultas de stock que hace k6) y `/api/inventario/{producto}/reservas` (las reservas que hace pedidos). Con el panel general por código de estado se ve *qué falla*; con este se ve *de dónde viene la carga* de inventario.

> En las primeras capturas después de recrear el stack aparecen las series `pedidos POST /api/pedidos 503` y `error_inventario`, aunque el simulador no tenía fallas. k6 empezó a enviar tráfico cuando `inventario` aún no estaba listo, y pedidos respondió 503 a esos pedidos. Es un ejemplo de cómo una métrica de negocio deja ver un problema de arranque.
