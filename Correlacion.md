# Correlación métrica → log → traza

Con `tasaError=0.3` activo:

## 1. La métrica avisa

`TasaDeErroresAlta` en Firing para inventario (30.9 %) y pedidos (16.6 %) ([[ver Alertas|Alertas]]). Ya sabemos **que** algo falla, pero no **por qué** ni **dónde empieza**.

## 2. El log de pedidos dice qué pasó

```bash
docker compose logs pedidos | grep ERROR | tail -3
```

```text
pedidos-1 | 2026-11-08T20:44:51.775Z ERROR 1 --- [pedidos] [nio-8081-exec-2] [f5eaebc88f28023d81856a2e31fff21a-5c96d1c5a204832b] e.u.dyas.tienda.comun.ManejadorErrores : Error al atender la solicitud: El inventario respondió 500
```

Pedidos dice que **inventario** le respondió 500. Spring Boot agrega automáticamente el bloque `[traceId-spanId]`.

## 3. El mismo traceId en el log de inventario

```bash
docker compose logs inventario | grep f5eaebc88f28023d81856a2e31fff21a
```

![Logs](imagenes/17-log-pedidos-inventario.png)

| Servicio | Hora | traceId | spanId | Mensaje |
|----------|------|---------|--------|---------|
| inventario | 20:44:51.**774** | `f5eaebc88f28023d81856a2e31fff21a` | `649f8693b44b7c57` | *Falla simulada en el servicio de inventario* |
| pedidos | 20:44:51.**775** | `f5eaebc88f28023d81856a2e31fff21a` | `5c96d1c5a204832b` | *El inventario respondió 500* |

El **traceId es el mismo** porque es una sola petición. El **spanId cambia** porque cada servicio registra su propio paso. Inventario falla **1 ms antes**: el error nace ahí y pedidos registra la consecuencia.

## 4. La traza muestra el recorrido

`http://localhost:16686/trace/f5eaebc88f28023d81856a2e31fff21a`

![Traza con error](imagenes/18-jaeger-traza-error.png)

Los **3 spans tienen el ícono rojo de error**: el fallo nació en el span de inventario (`FallaSimuladaException`) y se propagó hacia arriba hasta la petición original (`InventarioNoDisponibleException` en pedidos). `ManejadorErrores` registra la excepción en la observación HTTP y en el span; sin eso, la traza no quedaría marcada como error.

## Resumen

| Señal | Respondió |
|-------|-----------|
| **Métrica** (alerta) | *¿Hay un problema?* Sí: 30 % de errores en inventario y 17 % en pedidos. |
| **Log** | *¿Qué pasó en esta petición?* Inventario respondió 500 por una falla simulada. |
| **Traza** | *¿Por dónde pasó y dónde falló?* pedidos → inventario; el error nació en inventario. |
| **traceId** | El hilo que une las tres. |
