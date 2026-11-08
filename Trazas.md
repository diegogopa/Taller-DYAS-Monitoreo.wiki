# Trazas distribuidas con Jaeger

## Traza normal de `POST /api/pedidos`

![Traza](imagenes/11-jaeger-traza.png)

| Span | Servicio | Duración |
|------|----------|----------|
| `http post /api/pedidos` (raíz) | pedidos | 4.1 ms |
| `http post` (llamada saliente con `RestClient`) | pedidos | 2.9 ms |
| `http post /api/inventario/{producto}/reservas` | inventario | 0.52 ms |

Una sola traza (*Services 2, Depth 3, Total Spans 3*) cruza los dos servicios. El span de inventario es **hijo** del `http post` de pedidos porque la llamada viajó con el encabezado `traceparent`. De los 2.9 ms que pedidos espera a inventario, inventario solo trabaja 0.52 ms: **~2.4 ms se van en la red y el manejo HTTP** entre los dos contenedores.

> **Detalle observado:** en una búsqueda, las trazas de los últimos segundos aparecían con 2 spans (solo pedidos). Cada servicio envía sus spans a Jaeger **en lotes, cada pocos segundos**, y el lote de inventario todavía no había llegado. Al volver a buscar, las mismas trazas aparecen completas con 3 spans.

## Grafo de dependencias

![Arquitectura](imagenes/12-jaeger-arquitectura.png)

Jaeger calcula el grafo **solo a partir de las trazas**: `pedidos → inventario` con **5763** llamadas. El bucle `pedidos → pedidos` (5777) representa el span del servidor de pedidos que tiene como hijo al span del cliente HTTP, dentro del mismo servicio. La diferencia de 14 corresponde a llamadas cuyo span de inventario no llegó: las del arranque, cuando inventario no estaba listo, y las de los últimos segundos.

## Traza lenta (`latenciaMs=800`)

![Traza lenta](imagenes/21-jaeger-traza-lenta.png)

| | Traza normal | Traza lenta |
|-|-------------|-------------|
| Total (`POST /api/pedidos`) | 4.1 ms | **803 ms** |
| Span de inventario | 0.52 ms | **~800 ms** |
| Red y HTTP entre servicios | ~2.4 ms | ~2-3 ms (igual) |

La barra de **inventario ocupa todo el ancho** de la traza: el tiempo se fue en inventario, no en pedidos ni en la red. Para encontrarla se usó *Min Duration = 700ms* en la búsqueda; todas las trazas nuevas duraban entre 801 y 805 ms.

> **Para discutir: sin trazas, ¿cómo sabríamos dónde se fue el tiempo?** Habría que comparar el p95 de cada servicio en Prometheus (ver que inventario también sube a 800 ms y suponer que es la causa) o cruzar logs por hora. Las dos opciones son indirectas: con varios servicios, o con una base de datos o un servicio externo de por medio, se vuelve adivinanza. La traza muestra **la misma petición** paso a paso, con su duración.
