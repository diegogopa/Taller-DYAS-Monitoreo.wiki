# Alertas

Reglas en `prometheus/alertas.yml`, evaluadas cada 5 s:

| Regla | Condición | `for` | Severidad |
|-------|-----------|-------|-----------|
| `TasaDeErroresAlta` | fracción de 5xx (consulta 5) **> 0.05** | 30s | `critica` |
| `LatenciaP95Alta` | p95 (consulta 6) **> 0.5 s** | 30s | `advertencia` |

Las dos agrupan por `application`, así que hay **una instancia de la alerta por servicio**.

## Estado inicial

![Inactive](imagenes/13-alertas-inactive.png)

## Errores: `POST /api/fallas?tasaError=0.3`

Unos 20 segundos después, cuando la ventana de 1 minuto ya reflejaba los errores, la alerta pasó a **Pending**. Se vieron las dos fases a la vez: inventario ya en **Firing** y pedidos todavía en **Pending**.

![Pending](imagenes/14-alerta-errores-pending.png)

Después de 30 s más (`for: 30s`), las dos instancias en **Firing**:

![Firing errores](imagenes/15-alerta-errores-firing.png)

| Servicio | Valor | Activa desde |
|----------|-------|--------------|
| inventario | **30.9 %** | 1m 49s |
| pedidos | **16.6 %** | 1m 39s |

Inventario se disparó **primero** porque es donde nace el error; pedidos lo hizo después y con un valor menor (ver la consulta 5 en [[Métricas|Metricas]]).

Panel de errores de Grafana en el mismo intervalo:

![Grafana errores](imagenes/16-grafana-errores.png)

- La tasa de errores supera la línea roja del 5 % desde las 15:39.
- Aparecen las series `inventario ... 500` y `pedidos POST /api/pedidos 503`.
- Las peticiones de pedidos bajan de ~18 a ~16 req/s: cuando un pedido falla, k6 ya no hace el `GET` del pedido.
- **La latencia no se movió:** los errores son rápidos, por eso no se disparó la otra alerta.

## Latencia: `POST /api/fallas?latenciaMs=800`

Al cambiar a latencia, los errores se apagan. En el cruce se vio **una alerta saliendo y otra entrando**: `TasaDeErroresAlta` seguía en Firing (la ventana `[1m]` todavía tenía errores) mientras `LatenciaP95Alta` pasaba a Pending.

![Cruce](imagenes/19a-alertas-cruce.png)

`LatenciaP95Alta` en **Firing**, con `TasaDeErroresAlta` ya en Inactive:

![Firing latencia](imagenes/19-alerta-latencia-firing.png)

| Servicio | p95 |
|----------|-----|
| inventario | **0.800 s** |
| pedidos | **0.797 s** |

A diferencia de los errores, **la latencia se transmite casi completa**: cada `POST /api/pedidos` espera la respuesta de inventario. El p95 de pedidos sale un poco por debajo de 0.8 s porque `histogram_quantile` **estima** el valor a partir de los buckets, y porque los `GET /api/pedidos/{id}` siguen siendo rápidos.

![Grafana latencia](imagenes/20-grafana-latencia.png)

El dashboard muestra los tres momentos del experimento: normal, con errores (solo sube la tasa de errores) y con latencia (solo sube el p95, a ~800 ms). Cada falla mueve **su propia métrica**, por eso conviene una alerta por síntoma.

> El tráfico no bajó con la latencia: k6 mantiene 10 iteraciones por segundo abriendo más usuarios virtuales (llegó a 19 en lugar de 10). En un sistema real, más peticiones esperando al mismo tiempo significa más presión sobre el servicio lento.

## Vuelta a la normalidad: `DELETE /api/fallas`

Uno o dos minutos después, cuando la ventana `[1m]` dejó de incluir las peticiones lentas, las dos alertas volvieron a **Inactive**. Ciclo completo: **Inactive → Pending → Firing → Inactive** para las dos reglas.

![Inactive final](imagenes/22-alertas-inactive-final.png)
