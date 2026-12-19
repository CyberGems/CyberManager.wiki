[English](Process-Management) · **Español**

# Gestión de procesos

CyberManager ofrece una cuadrícula de procesos virtualizada de alto rendimiento con búsqueda, agrupación y control de procesos.

---

## Cuadrícula de procesos

### Virtualización
La cuadrícula de procesos usa virtualización de interfaz:
- Solo se dibujan las filas visibles
- Los iconos se cargan mediante una caché limitada en segundo plano y actualizan imágenes individuales sin refrescar toda la cuadrícula
- Las flechas de la barra de desplazamiento animan el movimiento píxel a píxel para reducir el parpadeo de las filas en modo Completo y Compacto; la rueda, el teclado y el control interrumpen esa animación al instante
- Modo de reciclaje para ahorrar memoria

### Columnas
| Columna | Descripción |
|---|---|
| **Proceso** | Nombre descriptivo del proceso cuando hay metadatos disponibles |
| **Estado** | Estado del ciclo de vida («En ejecución», «Suspendido», «Finalizado») con fundido carmesí animado al salir |
| **Nombre de usuario** | Cuenta propietaria del proceso, obtenida de forma segura mediante su token |
| **CPU %** | Porcentaje de uso de CPU |
| **Memoria** | Uso de memoria |
| **PID** | Identificador del proceso |
| **Hilos** | Recuento de hilos |
| **Prioridad** | Prioridad actual del proceso |
| **Ruta** | Ruta del archivo ejecutable |

Los procesos recién creados aparecen con un suave fundido esmeralda animado, mientras que los que terminan anuncian su estado de salida con un fundido carmesí. Los procesos suspendidos se muestran con opacidad reducida.

### Visibilidad de columnas
- Haz clic derecho en cualquier cabecera para abrir una lista de columnas
- Hacer clic derecho en la franja vacía tras la última cabecera abre el mismo menú
- Las columnas ocultas se recuerdan entre reinicios
- La última columna visible no se puede ocultar, así que la cuadrícula nunca queda vacía

### Ordenación
- Haz clic en una cabecera para ordenar; haz clic de nuevo para invertir la dirección
- La columna Proceso ordena por el nombre descriptivo mostrado, sin distinguir mayúsculas
- Se recuerdan la columna ordenada y la dirección entre reinicios

### Tamaño del texto de filas
- El deslizador con lupa del pie ajusta el texto de las filas entre 11px y 17px
- Los modos Completo y Compacto comparten el mismo tamaño, y las columnas numéricas de ancho fijo escalan con él para que los valores no se recorten
- En modo Compacto el deslizador queda en el pie junto al estado; la ayuda de clic derecho se oculta cuando la ventana es demasiado estrecha para ambos
- El tamaño elegido se recuerda entre reinicios

### Actualización en tiempo real
- Intervalo de actualización configurable (por defecto: 800 ms)
- Cálculo de CPU basado en deltas
- Instantáneas diferenciales para actualizaciones instantáneas
- **Pausar monitoreo** (`Ctrl+P`) detiene la instantánea de la lista de procesos mientras los indicadores del sistema, totales y minigráficos siguen actualizándose

---

## Búsqueda y filtros

### Búsqueda instantánea
Escribe para filtrar los procesos:
| Filtro | Descripción |
|---|---|
| **Nombre** | Filtra por nombre de proceso |
| **PID** | Filtra por identificador de proceso |
| **Usuario** | Filtra por el nombre de usuario propietario |
| **Ruta** | Filtra por la ruta del ejecutable |

### Filtro por categoría
Filtra la lista por la función del proceso:
- **Todos** — Vista completa de procesos
- **Aplicaciones** — Aplicaciones de escritorio interactivas
- **Segundo plano** — Servicios y procesos auxiliares en segundo plano

Disponible con botones de chip en modo Completo y mediante un desplegable específico en modo Compacto.

### Funciones de búsqueda
- Sin bloqueos, con entrada limitada (150 ms)
- No distingue mayúsculas y minúsculas
- Resultados instantáneos mientras escribes
- Historial persistente de las 10 búsquedas no vacías más recientes

### Filtro de procesos pesados
- Muestra los 10 procesos con mayor consumo combinado normalizado de CPU y RAM
- Funciona en modo Completo y Compacto
- Respeta la agrupación de procesos y se actualiza con las métricas en vivo

### Ocultar procesos del sistema
- Un interruptor en la barra de acciones (o `Ctrl+H`) y en Configuración filtra los procesos del sistema de Windows
- Se consideran procesos del sistema las tareas de kernel, las imágenes de controladores sin ruta ejecutable y todo lo que se ejecuta desde el directorio de Windows
- El shell del escritorio (`explorer.exe`) sigue visible, porque también es una ventana utilizable
- Desactivado por defecto

### Seleccionar varios procesos
La cuadrícula admite la selección estilo Explorador de Windows:

| Gesto | Resultado |
|---|---|
| **Ctrl+clic** | Añade o quita una fila |
| **Shift+clic** | Selecciona un rango desde el ancla |
| **Arrastrar sobre las filas** | Selección rectangular |
| **Shift+↑ / Shift+↓** | Amplía la selección con el teclado |

La barra de acciones muestra el recuento de la selección y un botón **Finalizar selección ({n})**, y `Supr` finaliza todo el lote tras una sola confirmación. Si se selecciona el padre de un grupo, el lote se amplía a todas sus instancias. Las acciones que solo se aplican a un proceso se desactivan mientras hay un lote seleccionado.

---

## Agrupación de procesos

### Agrupar por aplicación
Los procesos se agrupan por aplicación:
- Jerarquía de árbol expandible
- Procesos hijos anidados bajo el padre
- Agrupación activable o desactivable en Configuración

### Cabeceras de grupo
| Información | Descripción |
|---|---|
| **Nombre de la aplicación** | Nombre mostrado de la aplicación |
| **Recuento de procesos** | Número de procesos hijos |
| **CPU total** | Uso de CPU combinado |
| **RAM total** | Uso de memoria combinado |

---

## Control de procesos

### Acciones
| Acción | Descripción |
|---|---|
| **Ejecutar nueva tarea** | Abre un programa o recurso desde el botón + o con `Ctrl+N`, con historial de tareas recientes |
| **Finalizar tarea** | Termina el proceso o toda la selección |
| **Finalizar árbol** | Termina el proceso y todos sus hijos |
| **Reiniciar proceso** | Relanza el proceso desde la ruta de su ejecutable (`Ctrl+R`) |
| **Suspender** | Pausa la ejecución del proceso |
| **Reanudar** | Reanuda un proceso suspendido |
| **Establecer prioridad** | Cambia la prioridad del proceso |
| **Copiar ruta** | Copia la ruta del ejecutable al portapapeles |
| **Abrir carpeta** | Abre la carpeta contenedora en el Explorador |
| **Buscar en línea** | Busca el nombre del proceso en la web |
| **Propiedades del proceso** | Muestra nombre descriptivo, metadatos del archivo, estado en ejecución y consumo de recursos |

### Ejecutar nueva tarea

Para abrir un programa o recurso aparte, usa [Ejecutar nueva tarea](Run-New-Task-es). Esta acción es independiente de la selección de procesos, admite argumentos y privilegios de administrador opcionales y conserva las últimas 20 peticiones de apertura correctas.

### Reiniciar

Reiniciar abre primero el proceso de reemplazo y solo termina el original si el relanzamiento tiene éxito, así que un relanzamiento fallido nunca te deja sin la aplicación. Las aplicaciones empaquetadas (UWP / Microsoft Store) se rechazan con un mensaje claro, porque no se pueden relanzar ejecutando su imagen desde la carpeta protegida WindowsApps.

### Niveles de prioridad
| Nivel | Descripción |
|---|---|
| **Tiempo real** | Prioridad máxima (el sistema puede volverse inestable) |
| **Alta** | Por encima de la prioridad normal |
| **Superior normal** | Ligeramente elevada |
| **Normal** | Prioridad por defecto |
| **Inferior normal** | Ligeramente reducida |
| **Baja / Inactiva** | Solo cuando el sistema está inactivo |

### Confirmación
- Diálogos de confirmación para operaciones peligrosas
- Un finalizado por lotes pregunta una vez e indica el número total de instancias
- Al cerrar la ventana se pregunta si minimizar al área de notificaciones o salir, con opción de recordar la decisión
- Comprobación de elevación antes de cambiar la prioridad
- Avisos claros para los procesos del sistema

---

## Motor nativo NT

### Cómo funciona
CyberManager usa llamadas directas a la API NT para todas las operaciones con procesos:

| API | Propósito |
|---|---|
| `NtQuerySystemInformation` | Enumeración rápida de procesos (todos los PID en una sola llamada) |
| `NtQueryInformationProcess` | Resolución del PID padre y recuento de subprocesos |
| `QueryFullProcessImageName` | Extracción de la ruta del ejecutable |
| `NtSuspendProcess` | Suspensión de procesos |
| `NtResumeProcess` | Reanudación de procesos |
| `GetProcessMemoryInfo` | Espacio de trabajo y recuento de fallos de página |

### Rendimiento
- Recopilación asíncrona de procesos en el grupo de subprocesos
- `HashSet<int>` para limpiar PID muertos en O(1)
- `StringComparison.OrdinalIgnoreCase` para reducir asignaciones
- Las instantáneas diferenciales minimizan el consumo de CPU
- Cero dependencias de WMI o de contadores de rendimiento

### Extracción de iconos
- `SHGetFileInfo` para iconos de archivo de alta calidad
- `QueryFullProcessImageName` como alternativa para iconos basados en ruta
- Caché de iconos deduplicada por ruta de ejecutable
