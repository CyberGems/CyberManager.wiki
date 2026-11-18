[English](Settings) · **Español**

# Configuración

CyberManager ofrece numerosas opciones de configuración desde la ventana de Configuración.

Abre **Configuración** desde las pestañas principales, con `Ctrl+3` o con `Ctrl+,`. Su contenido aprovecha el ancho disponible y usa texto más grande con el tamaño de ventana por defecto. Acerca de se abre desde la marca o con `F1`, con controles de actualización y enlaces en un diálogo compacto.

---

## Categorías de configuración

### General
| Opción | Descripción |
|---|---|
| **Idioma** | Inglés / Español |
| **Tema de la aplicación** | CyberManager / Gris / Claro |
| **Atajo global** | Atajo editable de mostrar/ocultar (por defecto: Alt+Shift+M) |
| **Siempre encima** | Fija la ventana sobre las demás |
| **Enviar a la bandeja al minimizar** | Oculta de la barra de tareas al minimizar, desactivado por defecto |
| **Enviar a la bandeja al cerrar** | Envía la aplicación a la bandeja al cerrar, activado por defecto |
| **Iniciar con Windows** | Apertura automática al iniciar sesión |
| **Iniciar minimizado** | Arranca en la bandeja del sistema |
| **Buscar actualizaciones automáticamente** | Comprueba las actualizaciones al iniciar |
| **Restablecer ajustes de fábrica** | Reinicia todas las preferencias configurables |

---

### Pantalla
| Opción | Descripción |
|---|---|
| **Intervalo de actualización** | Frecuencia de actualización de procesos (ms): también controla la velocidad de los minigráficos y las métricas del sistema |
| **Agrupar procesos** | Agrupa por aplicación |
| **Mostrar suspendidos** | Muestra los procesos suspendidos |
| **Tamaño de letra de las filas** | Tamaño de letra de la cuadrícula |

La monitorización de disco tiene su propio intervalo fijo de 500 ms y no cambia con este ajuste.

---

### Lista de procesos
| Opción | Descripción |
|---|---|
| **Ocultar procesos del sistema** | Filtra los procesos del sistema de Windows manteniendo visible el shell del escritorio |

El mismo interruptor está disponible en el pie de la ventana principal y ambos se mantienen sincronizados.

---

### Ventana
| Opción | Descripción |
|---|---|
| **Posición de la ventana** | Izquierda/arriba guardados |
| **Tamaño de la ventana** | Ancho/alto guardados |
| **Maximizada** | Estado de ventana maximizada |
| **Monitor** | Pantalla de destino |

Si la posición guardada ya no cae dentro de ningún monitor, la ventana se recentra en lugar de abrirse fuera de pantalla.

---

### Estado recordado

CyberManager guarda más cosas aparte de las opciones anteriores, para que la cuadrícula vuelva tal como la dejaste:

| Estado | Descripción |
|---|---|
| **Columna y dirección de ordenación** | La última columna ordenada y su orden se restauran al arrancar |
| **Columnas ocultas** | Las columnas ocultadas desde el menú de cabecera siguen ocultas |
| **Historial de búsqueda** | Las 10 búsquedas no vacías más recientes |
| **Historial de tareas** | Las últimas 20 peticiones de apertura correctas, eliminables una a una o todas desde Ejecutar nueva tarea |
| **Confirmaciones suprimidas** | Decisiones que pediste recordar, como la acción al cerrar |

---

## Archivo de configuración

### Ubicación
```
%LOCALAPPDATA%\CyberManager\settings.json
```

Un archivo por equipo más antiguo, en `%ProgramData%\CyberManager\settings.json`, se sigue leyendo como alternativa cuando todavía no existe el archivo por usuario.

### Edición manual
1. Cierra CyberManager
2. Edita el archivo JSON
3. Vuelve a abrir CyberManager

---

## Cerrar la ventana

Al cerrar la ventana (botón X, `Alt+F4` o el botón de cierre compacto) se pregunta si minimizar al área de notificaciones o salir por completo. Ambas opciones pueden recordar la decisión, y una decisión recordada omite el diálogo en cierres posteriores. Pulsa `Intro` para minimizar a la bandeja, `Espacio` para salir o `Escape` para cancelar.

---

## Reiniciar la configuración

### Restablecer valores por defecto
1. Ve a Configuración
2. Haz clic en **Restablecer valores por defecto**
3. Confirma el restablecimiento si se te pide

El restablecimiento devuelve a su estado inicial los temas, la posición de la ventana, el comportamiento de la bandeja, los historiales de búsqueda y tareas, las decisiones de confirmación, las columnas ocultas, la ordenación y los atajos globales.

> ⚠️ Esto borra todos los ajustes. Exporta antes si lo necesitas.
