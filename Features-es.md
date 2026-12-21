[English](Features) · **Español**

# Funciones

CyberManager incluye mapas de calor de recursos, minigráficos en tiempo real, temas, integración con la bandeja del sistema, atajos globales, historial de búsqueda, control de procesos por lotes y un filtro de procesos pesados.

## Categorías de proceso, seguimiento del ciclo de vida y menú contextual moderno

- **Filtros por categoría**: filtra los procesos al instante por función con los botones de chip en modo Completo (**Todos**, **Aplicaciones**, **Segundo plano**) o con el desplegable específico en modo Compacto.
- **Inspección del nombre de usuario**: muestra la cuenta propietaria de cada proceso con la columna opcional Nombre de usuario, que también permite buscar y filtrar por usuario.
- **Estado y animaciones del ciclo de vida**: sigue el estado del proceso con la columna Estado («En ejecución», «Suspendido», «Finalizado»), acompañada de suaves fundidos carmesí al terminar un proceso y fundidos esmeralda al aparecer uno nuevo.
- **Menú contextual de cristal**: el menú de clic derecho usa el desenfoque Acrylic nativo de Windows, translucidez refinada, separadores finos centrados y una jerarquía ergonómica con **Finalizar tarea** justo bajo el cursor y **Propiedades del proceso** al final.

## Ejecutar nueva tarea y monitorización de disco

- Abre **Ejecutar nueva tarea** desde el botón + de cualquiera de las barras de procesos o con `Ctrl+N`. Admite programas, argumentos, carpetas, documentos, URL, selector de archivos y privilegios de administrador opcionales. Los últimos 20 comandos aceptados se pueden reutilizar o eliminar. Consulta [Ejecutar nueva tarea](Run-New-Task-es).
- Abre **Rendimiento, Discos** con `Ctrl+4` o con un LED de actividad. Elige todos los discos físicos combinados o uno solo, con historiales de lectura/escritura y utilización a 500 ms, latencia, colas y totales de sesión. Consulta [Información del sistema](System-Information-es#pestaña-de-discos).
- Los controles y la marca de la barra de título muestran los atajos en insignias. `Alt+M` abre Más con el primer elemento enfocado para navegar con las flechas.
- La configuración aprovecha mejor el ancho por defecto de la ventana y usa texto más grande. Acerca de muestra el resultado de la búsqueda, y el aviso flotante indica la versión instalada y la disponible.

---

## Control de procesos por lotes

Selecciona varios procesos y actúa sobre todos a la vez, como con los archivos del Explorador de Windows.

- **Ctrl+clic** añade o quita una fila, **Shift+clic** selecciona un rango y arrastrar sobre las filas dibuja una selección rectangular
- La barra de acciones muestra el recuento y el botón **Finalizar selección ({n})**; `Supr` finaliza todo el lote
- Seleccionar el padre de un grupo amplía el lote a todas las instancias de esa aplicación
- Una única confirmación indica el número total de instancias que se van a finalizar
- Hacer clic derecho dentro de la selección conserva el lote en lugar de reducirlo a una fila
- Las acciones que solo aplican a un proceso (Propiedades, reiniciar, suspender, reanudar, prioridad, copiar ruta, abrir carpeta, buscar en línea) se desactivan mientras hay un lote seleccionado

---

## Reinicio de procesos

Reiniciar vuelve a lanzar un proceso desde la ruta de su ejecutable:

- Primero se inicia el reemplazo y el original solo se termina si el relanzamiento tiene éxito
- Las aplicaciones empaquetadas (UWP / Microsoft Store) se rechazan con un mensaje claro, porque su imagen no se puede relanzar desde la carpeta protegida WindowsApps
- Disponible en el menú contextual y en las barras de los modos completo y compacto

---

## Pausar monitoreo

Pausar el monitoreo detiene la instantánea de la lista de procesos mientras el resto de la interfaz sigue viva:

- La lista conserva su última instantánea, para que puedas examinar filas que de otro modo desaparecerían o cambiarían de orden
- El muestreo de CPU y RAM continúa, así que los indicadores, totales y minigráficos siguen actualizándose
- El botón de la barra muestra un icono de reproducción y un acento mientras está en pausa, y el pie indica que el monitoreo está en pausa
- Se alterna con `Ctrl+P`

---

## Pestaña Inicio

La pestaña Inicio lista en un solo lugar todas las entradas de arranque del registro y de las carpetas de inicio, con la fila seleccionada resaltada.

- **Habilitar / Deshabilitar**: activa o desactiva una entrada con un paso de confirmación. El valor original del registro se copia en `%LOCALAPPDATA%\CyberManager\startup-approvals-backup.log` antes del cambio; si el respaldo falla, el cambio se aborta.
- **Semántica por usuario**: las entradas de HKLM se habilitan y deshabilitan escribiendo en la clave `StartupApproved` del propio usuario bajo HKCU, igual que hace el Administrador de tareas.
- **Fuera de alcance a propósito**: eliminar una entrada del sistema para todos los usuarios o borrar su clave `Run` no se ofrece desde la pestaña.

---

## Modo compacto

El modo compacto ofrece un monitor de procesos denso y en vivo para vigilar el consumo de recursos mientras trabajas en otras aplicaciones.

- Muestra nombres descriptivos de proceso, CPU, RAM, PID e insignias de proceso
- Incluye información emergente de CPU/RAM y mapas de calor de recursos
- Admite fijar, acciones contextuales, búsqueda, historial de búsquedas recientes y ajuste del ancho de columnas
- Incluye el control de pausa de detección, el menú Más y el menú de visibilidad de columnas
- Incluye el deslizador de zoom del texto de filas en el pie, compartido con el modo Completo
- Comparte con el modo Completo el filtro de procesos pesados, la selección por lotes y el orden recordado

---

## Widget flotante de métricas

Mantén CPU y RAM visibles en una ventana aparte mientras la lista principal está minimizada o detrás de otras aplicaciones.

- Abre o cierra el widget con el atajo global **Alt+Shift+F1** o con el control de widget flotante de la barra principal
- El mismo interruptor aparece en el menú de la bandeja y en los menús de las tarjetas CPU y RAM, así el estado del widget se lee igual en todos los sitios donde se cambia
- Arrástralo por su cuerpo para colocarlo o activa **Siempre visible** para mantenerlo sobre las demás ventanas
- Muestra lecturas en vivo de CPU y RAM con gráficos de historial; el historial de CPU separa tiempo de usuario y de kernel
- El botón **Más** de la cabecera del widget abre el mismo menú que el clic derecho sobre el widget, así cada acción queda a un clic
- El **modo compacto** cambia los minigráficos alargados por un anillo de uso por métrica, manteniendo los valores visibles en menos espacio. Se activa desde el menú Más o con doble clic en el widget
- Cada pantalla recuerda su propia disposición. Una pantalla que nunca configuraste hereda la elegida en otra de la misma resolución, y el panel que entra hace un fundido breve para confirmar el cambio
- Su LED de disco muestra lecturas en verde, escrituras en rojo y ambas en ámbar. Haz clic en él o pulsa `Ctrl+4` para restaurar la ventana principal y abrir el rendimiento de disco
- Pasa el ratón sobre una métrica para ver detalles: modelo de CPU y porcentajes de usuario/kernel, o RAM en uso, disponible y total
- Se recuerda la posición de la ventana, que se mantiene dentro de un monitor disponible tras cambios de pantalla

---

## Avisos de actualización persistentes

Cuando hay una versión más reciente, el aviso flotante sigue accesible desde la barra de título en modo Completo o Compacto y desde el menú del área de notificaciones. Ábrelo de nuevo en cualquier momento para ver el progreso o acceder al paquete listo.

---

## Minigráficos en vivo

El pie de la ventana principal muestra **minigráficos de CPU y RAM en tiempo real** junto al recuento de procesos y los totales.

### Minigráfico de CPU
- Muestra el historial de uso total de CPU (ventana móvil de 60 muestras)
- Superpone el tiempo de kernel en un color secundario
- Muestra el porcentaje actual de CPU como etiqueta de texto

### Minigráfico de RAM
- Muestra el historial del porcentaje de carga de memoria (ventana móvil de 60 muestras)
- Muestra la RAM usada en GB como etiqueta de texto

### Rendimiento
- Las métricas se muestrean con el intervalo de actualización configurado; los gráficos se mueven con suavidad entre esas muestras reales sin recopilar datos extra
- Los dibujos en caché comparten un reloj de animación; la animación se pausa si los gráficos están ocultos o su ventana está minimizada, y respeta los ajustes de animación de Windows
- Las 60 muestras ofrecen ~48 segundos de tendencia visible con el intervalo por defecto de 800 ms

---

## Vista de rendimiento

La vista **Rendimiento** ofrece métricas de hardware y rendimiento en las pestañas Resumen, CPU, Memoria, Actividad del sistema y Discos, con historiales que se mueven con suavidad entre muestras.

### Apertura
Selecciona **Rendimiento** en la navegación principal o usa `Ctrl+2`.

### Pestaña Resumen
- Minigráficos de CPU y RAM (vista ampliada)
- Tarjeta GPU con modelo, VRAM dedicada, porcentaje de uso y barra del motor
- Resumen de hardware compartido junto a las pestañas secundarias, con modelo de CPU y capacidad de RAM
- Totales del sistema: handles, hilos y recuento de procesos
- Desglose de CPU: total, kernel, usuario
- Memoria: en uso, disponible, total (GB)
- Topología de hardware: núcleos, zócalos, procesadores lógicos

La tarjeta GPU lee identidades DXGI en caché y solo muestrea mientras la pestaña Resumen está visible. Las columnas GPU opcionales se activan en Configuración y se guardan con el resto de preferencias de la lista.

### Pestaña CPU
- Minigráfico de historial de CPU a ancho completo
- Modelo de CPU, número de núcleos y procesadores lógicos
- Porcentajes en tiempo real de total, kernel y usuario

### Pestaña Memoria
- Minigráfico de historial de memoria a ancho completo
- Desglose detallado de la memoria:
  - Total, en uso, disponible (GB)
  - Carga de confirmación: actual, límite, pico (GB)
  - Memoria de kernel: pool paginado y pool no paginado (MB)
  - Recuento de handles

### Pestaña Actividad del sistema
- Recuento de procesos, hilos y handles
- Pool de kernel paginado y no paginado (MB)

### Funciones
- **Discos** ofrece utilización combinada o por disco físico, historiales de lectura/escritura, tasas de transferencia, latencia, longitud de cola y totales de bytes de sesión
- CPU y memoria siguen el intervalo de actualización configurado; las muestras de disco llegan aparte cada 500 ms
- Interfaz en seis idiomas: inglés, español, alemán, francés, italiano y portugués (Brasil)
- Integrado en la ventana principal con estilo sin marco y colores del tema

---

## Mapa de calor de recursos

### Qué es
Un tinte térmico adaptable muestra el consumo de recursos de un vistazo:
- **CPU** — Intensidad de color según el uso de CPU
- **RAM** — Intensidad de color según el uso de memoria
- Similar a la visualización del Administrador de tareas de Windows

### Colores del mapa de calor
| Uso | Color |
|---|---|
| **Bajo** | Frío (verde/azul) |
| **Medio** | Templado (amarillo/naranja) |
| **Alto** | Caliente (rojo) |

### Configuración
- Activa o desactiva el mapa de calor en Configuración
- Ajusta la intensidad del color
- Mapa de calor por columna (CPU, RAM)

---

## Temas

### Temas disponibles
| Tema | Descripción |
|---|---|
| **CyberManager** | Superficie oscura obsidiana con sello cian neón (predeterminado) |
| **Gris** | Superficie de carbón neutro |
| **Claro** | Pizarra clara con tinte cian, nunca blanco puro |

### Funciones de los temas
- Una tarjeta **Apariencia** en Configuración reúne las tres vistas previas de tema y diez muestras de tinte de acento
- Tintes de acento: Cian (predeterminado), Azul, Violeta, Fucsia, Rosa, Rojo, Coral, Ámbar, Verde y Plata
- Las vistas previas de tema siguen el tinte de acento seleccionado; Plata ofrece un acento gris neutro y Rojo usa un relleno profundo con etiqueta blanca
- Tematización dinámica de recursos con cambio instantáneo, sin reiniciar
- Interruptores animados
- Ventana opaca sin marco con esquinas redondeadas DWM y menús contextuales y popups acrílicos

---

## Bandeja del sistema

Consulta [Bandeja del sistema](System-Tray-es) para el icono de la bandeja, el menú completo y el submenú de ayuda.

Los comportamientos al minimizar y al cerrar se describen en [Configuración](Settings-es).

---

## Atajo global

### Atajo por defecto
Pulsa `Alt+Shift+M` para mostrar u ocultar CyberManager desde cualquier aplicación.

### Personalización
1. Ve a Configuración → General y Apariencia
2. Haz clic en el campo del atajo
3. Pulsa la combinación de teclas que quieras
4. El atajo se actualiza al instante; también puedes usar los controles de restablecer y borrar

### Requisitos
- Debe incluir al menos un modificador
- No puede entrar en conflicto con los atajos del sistema

---

## Siempre visible

### Fijar la ventana
Mantén CyberManager visible sobre las demás ventanas:
- Actívalo en Configuración → General y Apariencia
- Útil para vigilar los recursos mientras trabajas
- Desactívalo para volver al comportamiento normal

El widget flotante tiene su propio pin. Mientras está fijado, el widget vuelve al frente si una ventana siempre visible de otra aplicación lo tapa durante más de unos segundos. Las superposiciones breves (notificaciones, menús de bandeja, herramientas de captura) siguen apareciendo encima, y los diálogos propios de CyberManager nunca quedan detrás.

---

## Actualización automática

### Cómo funciona
1. El aviso flotante muestra las novedades junto a **Ver en GitHub**, **Omitir versión**, **Más tarde** y **Actualizar ahora**. **Actualizar ahora** inicia la descarga.
2. El aviso muestra el progreso y ofrece **Cancelar descarga** y **Descargar en segundo plano**.
3. Cuando el paquete esté listo, elige **Más tarde** o **Reiniciar para actualizar**. Si el paquete descargado es un ZIP, elige **Abrir carpeta de descarga** para encontrarlo.

### Opciones de actualización
| Opción | Descripción |
|---|---|
| **Avisos de actualización** | Consulta las versiones de GitHub al iniciar cuando está activado |

### Actualización manual
1. En **Acerca de**, pulsa **Comprobar ahora**. Acerca de muestra el resultado y abre el aviso flotante si hay una actualización disponible.
2. También puedes descargar un instalador desde la [última versión](https://github.com/CyberGems/CyberManager/releases/latest).

---

## Gestión de la ventana

### Memoria de posición
- La posición de la ventana se guarda al cerrar
- Recuerda en qué monitor estaba
- Recuerda si estaba maximizada

### Varios monitores
- Elige el monitor de destino en Configuración
- La ventana se abre en la pantalla elegida
- Opción de seguir al cursor

### Alta densidad de píxeles
- Reconocimiento de DPI PerMonitorV2
- Representación nítida en pantallas de alta densidad
- Escalado automático
