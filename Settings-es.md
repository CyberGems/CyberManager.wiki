[English](Settings) · **Español**

# Configuración

Abre **Configuración** desde las pestañas principales, con `Ctrl+3` o `Ctrl+,`. Acerca de se abre desde la marca o con `F1`.

La ventana se organiza en cuatro bloques: **General y Apariencia**, **Lista de Procesos**, **Rendimiento y Motor** y **Sistema e Integración**.

---

## Buscar ajustes

- El campo de búsqueda de la parte superior sigue visible mientras el contenido se desplaza. Filtra todos los bloques a la vez, incluidos los atajos, las confirmaciones y el restablecimiento de fábrica.
- La coincidencia ignora los acentos y las mayúsculas y combina las palabras en cualquier orden. Escribe `agrupar aplicacion` para encontrar **Agrupar procesos por aplicación**. La búsqueda lee nombres, descripciones, títulos de sección y etiquetas de opción, nunca valores actuales ni rutas privadas.
- Mientras hay una consulta activa, solo quedan las filas y tarjetas coincidentes, con un recuento de resultados bajo el campo. Si nada coincide, la vista muestra un mensaje sin resultados y mantiene el campo editable.
- **Ctrl+F** o **Ctrl+E** enfoca y selecciona el campo de búsqueda. **Esc** borra primero una consulta no vacía y devuelve el foco al campo; con la consulta vacía, **Esc** sale de Configuración y vuelve a la pestaña de origen.
- Usa el botón de limpiar para recuperar la vista completa. Mientras un campo de atajo está grabando, es dueño de **Ctrl+F**, **Ctrl+E** y **Esc**.

## General y Apariencia

| Opción | Descripción |
|---|---|
| **Idioma** | English, Español, Deutsch, Français, Italiano o Português (Brasil); cambia la interfaz al instante sin reiniciar |
| **Tema de la interfaz** | Una tarjeta **Apariencia** reúne las vistas previas **CyberManager — Obsidiana y Cyan Neón**, **Gris** y **Claro — Pizarra y cian**, que siguen el tinte de acento activo; se aplica al instante sin reiniciar |
| **Color de acento del tema** | Diez tintes de acento: Cian (predeterminado), Azul, Violeta, Fucsia, Rosa, Rojo, Coral, Ámbar, Verde o Plata; recolorea resaltados, píldoras y controles en los tres temas. Plata ofrece un acento gris neutro |
| **Configuración rápida** | **Mostrar configuración rápida** repite la configuración inicial de tres pasos para idioma y apariencia, frecuencia de actualización, comportamiento de la bandeja y agrupación de procesos |

---

## Lista de Procesos

| Opción | Descripción |
|---|---|
| **Mostrar proceso System Idle (PID 0)** | Muestra el tiempo ocioso del CPU como una fila; desactivado por defecto, como el Administrador de tareas |
| **Agrupar procesos por aplicación** | Agrupa varias instancias bajo un encabezado expandible; activado por defecto |
| **Atenuar procesos suspendidos** | Dibuja con menor opacidad los procesos suspendidos o en ahorro de energía; activado por defecto |
| **Resaltar procesos nuevos** | Destella brevemente los procesos que entran al sistema; activado por defecto |
| **Ocultar procesos del sistema** | Oculta tareas del kernel, controladores e imágenes dentro de la carpeta Windows y deja tus aplicaciones; desactivado por defecto. El interruptor de la barra de acciones de la ventana principal (o `Ctrl+H`) controla la misma preferencia |

---

## Rendimiento y Motor

| Opción | Descripción |
|---|---|
| **Frecuencia de actualización** | **Rápido (500 ms)**, **Normal (800 ms — Predeterminado)** o **Lento (2000 ms)**. Controla la cuadrícula de procesos, los minigráficos y las métricas del sistema |

La monitorización de disco mantiene su propio intervalo fijo de 500 ms y no sigue este ajuste.

---

## Sistema e Integración

| Opción | Descripción |
|---|---|
| **Iniciar con Windows** | Ejecuta CyberManager al iniciar sesión; refleja el registro de inicio real de Windows y está desactivado por defecto en instalaciones nuevas |
| **Enviar a la bandeja al minimizar** | Al minimizar, oculta la ventana de la barra de tareas y la deja en la bandeja; desactivado por defecto |
| **Enviar a la bandeja al cerrar** | Al cerrar, la aplicación sigue activa en la bandeja; activado por defecto |
| **Siempre visible** | Mantiene la ventana de CyberManager sobre otras aplicaciones; desactivado por defecto |
| **Mostrar recomendaciones de apps de CyberGems** | Muestra la suite de CyberGems en Acerca de y en el menú de la bandeja; activado por defecto |
| **Atajo de teclado global** | Haz clic en el campo y pulsa una combinación; **Alt+Shift+M** por defecto. El control de restablecer lo recupera y borrarlo lo desactiva |
| **Atajo del widget flotante** | Muestra u oculta el widget de métricas; **Alt+Shift+F1** por defecto. Las instalaciones actualizadas desde una versión anterior trasladan aquí su valor predeterminado previo de forma automática |

---

## Estado recordado

Estos valores no tienen control en Configuración, pero se guardan para que la cuadrícula vuelva tal como la dejaste:

| Estado | Descripción |
|---|---|
| **Columna y dirección de ordenación** | La última columna ordenada y su orden se restauran al arrancar; el valor predeterminado es CPU descendente |
| **Columnas ocultas** | Las columnas ocultadas desde el menú de cabecera siguen ocultas |
| **Historial de búsqueda** | Las 10 búsquedas no vacías más recientes |
| **Historial de tareas** | Las últimas 20 peticiones de apertura correctas, eliminables una a una o todas desde Ejecutar nueva tarea |
| **Confirmaciones suprimidas** | Decisiones que pediste recordar, como la acción al cerrar |
| **Tamaño del texto de filas** | El tamaño de 11 a 17 px compartido por los modos Completo y Compacto, ajustado desde los deslizadores de sus pies |

---

## Archivo de configuración

```
%LOCALAPPDATA%\CyberManager\settings.json
```

Un archivo por equipo más antiguo, en `%ProgramData%\CyberManager\settings.json`, se lee como alternativa mientras no exista el archivo por usuario.

Para editarlo a mano, cierra CyberManager, cambia el JSON y vuelve a abrir la aplicación.

---

## Cerrar la ventana

Al cerrar la ventana (botón X, `Alt+F4` o el botón de cierre compacto) se pregunta si minimizar al área de notificaciones o salir por completo. Ambas opciones pueden recordar la decisión, y una decisión recordada omite el diálogo en cierres posteriores. Pulsa `Intro` para minimizar a la bandeja, `Espacio` para salir o `Escape` para cancelar.

---

## Restablecer la configuración

**Restaurar ajustes de fábrica**, al pie de la ventana, recupera el idioma, el tema, el tinte de acento, el tamaño del texto de filas, la frecuencia de actualización, los interruptores de la lista de procesos, la ordenación, los historiales de búsqueda y tareas, las confirmaciones suprimidas, el comportamiento de la bandeja, la geometría de las ventanas y ambos atajos globales. Las columnas ocultas guardadas no se tocan.

> ⚠️ Esto borra las preferencias configurables. Exporta antes si las necesitas.
