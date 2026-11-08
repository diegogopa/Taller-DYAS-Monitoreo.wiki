# Métricas y PromQL

Todas las consultas excluyen `/actuator` (`uri!~"/actuator.*"`): son las peticiones del propio Prometheus y del healthcheck, no tráfico de usuarios.

## Consulta 3: Rate (peticiones por segundo)

```promql
sum by (application) (rate(http_server_requests_seconds_count{uri!~"/actuator.*"}[1m]))
```

![q3](imagenes/05-q3-rate.png)

**Interpretación:** al arrancar k6, cada servicio sube a **~18-20 peticiones por segundo**. Cada iteración de k6 (10/s) genera 2 peticiones a cada servicio: pedidos recibe el `POST` y el `GET` del pedido, e inventario recibe el `GET` del stock y el `POST` de la reserva. Una línea queda un poco por debajo de 20 porque cuando el producto no existe o no tiene stock, el flujo cambia: no hay reserva, o no hay pedido que consultar. Es la **R** del método RED.

## Consulta 5: Errors (fracción de errores 5xx)

```promql
sum by (application) (rate(http_server_requests_seconds_count{uri!~"/actuator.*", status=~"5.."}[1m]))
  / sum by (application) (rate(http_server_requests_seconds_count{uri!~"/actuator.*"}[1m]))
```

**Sin fallas:** *Empty query result*. No existe ninguna serie con `status=~"5.."` que dividir. Los 404 y 409 de k6 no aparecen porque son errores del cliente, no del servidor.

![q5 sin errores](imagenes/06a-q5-sin-errores.png)

**Con `tasaError=0.3`:** inventario se estabiliza en **~0.30 (30 %)** y pedidos en **~0.18 (18 %)**.

![q5 con errores](imagenes/06b-q5-con-errores.png)

**Interpretación:**

- Inventario falla en el 30 % de sus operaciones, como se configuró el simulador.
- Pedidos falla menos porque **solo la mitad de sus peticiones llama a inventario**: el `POST /api/pedidos` puede devolver 503, pero el `GET /api/pedidos/{id}` nunca toca inventario. El error se **propaga, pero diluido**.
- La subida tarda **un minuto completo** (de 20:39:00 a 20:40:00) porque `rate(...[1m])` promedia la última ventana de 1 minuto. El mismo retraso aparece al apagar las fallas.

Es la **E** del método RED.

## Consulta 6: Duration (latencia p95)

```promql
histogram_quantile(0.95, sum by (application, le) (rate(http_server_requests_seconds_bucket{uri!~"/actuator.*"}[1m])))
```

![q6](imagenes/07-q6-p95.png)

**Interpretación:** sin fallas, el p95 de **pedidos** baja de ~11 ms a **~5 ms** y el de **inventario** de ~2 ms a **~1 ms**. Los valores altos del principio son el arranque en frío de la JVM (clases que se cargan y JIT que todavía no optimiza). Pedidos siempre es más lento porque **incluye** el tiempo de su llamada a inventario. Con `latenciaMs=800`, el p95 de los dos sube a ~0.8 s ([[Alertas|Alertas]]). Es la **D** del método RED.

## Consulta 7: Métrica de negocio (pedidos de los últimos 5 minutos)

```promql
sum by (resultado) (increase(pedidos_total[5m]))
```

![q7](imagenes/08-q7-negocio.png)

**Interpretación:** la serie `confirmado` crece mientras se llena la ventana de 5 minutos y se estabiliza en **~2 500 pedidos**, que equivale a unos 8.4 pedidos confirmados por segundo. `sin_stock` y `producto_inexistente` se quedan en ~200 cada una. Esta métrica responde una pregunta de negocio que las métricas HTTP no pueden responder: **cuántos pedidos se pierden y por qué**. Un 409 por stock agotado es un éxito técnico pero una venta perdida.

## Otras consultas

| Consulta | Qué muestra |
|----------|-------------|
| `up{job="tienda"}` | 1 por cada servicio que Prometheus logra leer. |
| `inventario_stock` | Stock por producto (Gauge): baja lentamente con cada pedido. |
| `sum by (application) (jvm_memory_used_bytes{area="heap"})` | Memoria heap de cada JVM. |

> **Para discutir: ¿por qué solo cuentan los 5xx?** Un 404 (producto inexistente) o un 409 (sin stock) son **respuestas correctas** del sistema a una petición que no se puede cumplir: el servicio funcionó bien. Si contaran para la alerta, un cliente que pide muchos productos inexistentes la dispararía sin que el sistema tenga ningún problema. Los 5xx indican que **el servidor** falló. Los 4xx sí conviene vigilarlos, pero como métrica de negocio (por ejemplo `pedidos_total{resultado="sin_stock"}`), no como alerta de disponibilidad.
