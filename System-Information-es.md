[English](System-Information) · **Español**

# Información del sistema

La vista **Rendimiento** tiene cinco pestañas: Resumen, CPU, Memoria, Actividad del sistema y Discos. Los gráficos de historial se mueven con suavidad entre muestras reales. CPU y memoria siguen el intervalo de actualización configurado; los discos usan un intervalo aparte de 500 ms.

---

## Apertura

Selecciona **Rendimiento** en la navegación principal o pulsa `Ctrl+2`. El comando Información del sistema (`Ctrl+I`) también abre esta vista.

Pulsa `Ctrl+4`, o haz clic en un LED de actividad de disco de la ventana principal o del widget flotante, para ir directamente a **Discos**. Al abrirlo desde el widget se restaura la ventana principal y se sale del modo Compacto si hace falta.

---

## Pestaña Resumen

La vista por defecto muestra una visión general del sistema:

| Sección | Métricas |
|---|---|
| **Gráfico de CPU** | Minigráfico de historial total + kernel (60 muestras) |
| **Gráfico de RAM** | Minigráfico del historial de carga de memoria (60 muestras) |
| **Totales** | Identificadores, subprocesos y recuento de procesos |
| **CPU** | Total %, kernel %, usuario % |
| **Memoria** | En uso, disponible, total (GB) |
| **Topología** | Núcleos físicos, zócalos y procesadores lógicos |

La cabecera muestra el modelo de CPU, el recuento de núcleos/subprocesos y la capacidad total de RAM.

---

## Pestaña CPU

Métricas detalladas de CPU:

| Métrica | Descripción |
|---|---|
| **Gráfico de historial** | Minigráfico de CPU total + kernel a ancho completo |
| **Modelo de CPU** | Nombre del procesador obtenido del registro |
| **Núcleos** | Número de núcleos físicos |
| **Lógicos** | Número de procesadores lógicos (subprocesos) |
| **Total %** | Utilización global de CPU |
| **Kernel %** | Tiempo empleado en modo kernel |
| **Usuario %** | Tiempo empleado en modo usuario |

---

## Pestaña Memoria

Desglose completo de la memoria:

| Métrica | Descripción |
|---|---|
| **Gráfico de historial** | Minigráfico del porcentaje de carga de memoria |
| **Total** | RAM física total (GB) |
| **En uso** | RAM usada en ese momento (GB + %) |
| **Disponible** | RAM física libre (GB) |
| **Carga de confirmación** | Confirmación actual (GB) |
| **Límite de confirmación** | Límite máximo de confirmación (GB) |
| **Pico de confirmación** | Confirmación más alta desde el arranque (GB) |
| **Bloque paginado** | Bloque paginado de kernel (MB) |
| **Bloque no paginado** | Bloque no paginado de kernel (MB) |
| **Identificadores** | Recuento total de identificadores del sistema |

---

## Pestaña Actividad del sistema

Métricas de E/S y de kernel de todo el sistema:

| Métrica | Descripción |
|---|---|
| **Procesos** | Recuento total de procesos |
| **Subprocesos** | Recuento total de subprocesos |
| **Identificadores** | Recuento total de identificadores |
| **Bloque paginado** | Bloque paginado de kernel (MB) |
| **Bloque no paginado** | Bloque no paginado de kernel (MB) |

---

## Pestaña de discos

Elige **Todos los discos combinados** o un disco físico en el selector. Las letras de unidad identifican los volúmenes de cada disco; un disco físico puede tener varios volúmenes.

| Métrica | Descripción |
|---|---|
| **Tiempo activo** | Utilización del disco y su historial porcentual |
| **Tasa de transferencia** | Historiales separados de lectura y escritura, con escala de gráfico adaptable |
| **Lectura / Escritura** | Tasas de transferencia actuales |
| **Tiempo de respuesta medio** | Latencia de las peticiones; la latencia combinada se pondera por el recuento de transferencias |
| **Cola de disco actual** | Peticiones pendientes, sumadas en modo combinado |
| **Total leído / escrito** | Bytes acumulados desde que empezó la monitorización |
| **Transferencias por segundo** | Operaciones de lectura y escritura por segundo |
| **Discos físicos** | Número de discos disponibles incluidos en la vista actual |

El tiempo activo combinado es la media de los discos disponibles. Las tasas de transferencia, operaciones, colas y totales de bytes de sesión son sumas. Un valor ausente se muestra como no disponible, no como cero.

El historial de disco conserva **120 muestras a 500 ms**, aproximadamente 60 segundos, independientemente de la actualización de la lista de procesos y de la pausa de detección. El LED de disco es verde para lecturas, rojo para escrituras, ámbar para ambas y tenue cuando está inactivo o no disponible. Su información emergente muestra el estado actual, las tasas de transferencia y la insignia del atajo `Ctrl+4`.

Los contadores de disco vienen directamente de los controladores de disco de Windows. No hace falta registrar categorías PDH/PerfDisk. El muestreo inicial y los errores de dispositivo tienen estados explícitos; los dispositivos que se reconectan se redescubren. El muestreo se pausa cuando no están visibles ni la ventana principal ni el widget flotante.

---

## Cómo funciona

### Recopilación de CPU y memoria

El singleton `SystemMetricsCollector` reúne las métricas en cada ciclo de actualización de procesos:

- **Tiempos de CPU** mediante `GetSystemTimes` (inactivo, kernel, usuario)
- **Memoria** mediante `GlobalMemoryStatusEx`
- **Carga de confirmación** mediante `GetPerformanceInfo`
- **Topología de CPU** mediante `GetProcessorInformation` y el registro
- **Historial** guardado en búferes circulares de 60 muestras

Las métricas se recopilan junto con el ciclo de actualización de procesos. Los dibujos en caché animan entre muestras sin sondeos adicionales. La animación se pausa cuando un gráfico está oculto o su ventana está minimizada, y respeta los ajustes de animación de Windows.
