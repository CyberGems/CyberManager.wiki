[English](Keyboard-Shortcuts) · **Español**

# Atajos de teclado

Referencia completa de todos los atajos de teclado de CyberManager.

Pulsa **Ctrl+/** o elige **Ayuda > Atajos de teclado** en el menú Más o en el menú de la bandeja para abrir la hoja de referencia integrada. Agrupa los atajos fijos, resuelve tus atajos globales actuales e incluye un buscador; **Esc** borra primero la consulta y cierra la hoja en la siguiente pulsación.

![Hoja de atajos de teclado con atajos agrupados, atajos globales y buscador](images/wiki-shortcuts-modal-es.png)

---

**Los atajos de ventana usan un modificador más una tecla.** Las combinaciones de dos modificadores quedan para los atajos globales que funcionan desde cualquier aplicación, salvo las que Windows fija para una acción, como Ctrl+Mayús+S para Guardar como o Ctrl+Mayús+Z para Rehacer. Una acción local nunca adopta una de ellas.

## Atajos globales

Funcionan desde cualquier aplicación:

| Atajo | Acción | Configurable |
|---|---|---|
| **Alt+Shift+M** | Muestra u oculta CyberManager | Sí |
| **Alt+Shift+F1** | Muestra u oculta el widget flotante de métricas | Sí |

---

## Navegación

Recorre la cuadrícula de procesos:

| Atajo | Acción |
|---|---|
| **↑ / ↓** | Mueve la selección una fila |
| **Shift+↑ / Shift+↓** | Amplía la selección desde el ancla |
| **→** | Expande el grupo de aplicación seleccionado |
| **←** | Pliega el grupo o salta al padre |
| **RePág / AvPág** | Desplaza una página |
| **Inicio / Fin** | Salta al primer / último proceso |
| **Tab** | Cambia entre controles |

### Seleccionar varios procesos

| Gesto | Acción |
|---|---|
| **Ctrl+clic** | Añade o quita una fila de la selección |
| **Shift+clic** | Selecciona el rango entre el ancla y la fila pulsada |
| **Arrastrar sobre las filas** | Selección rectangular, como en el Explorador de Windows |
| **Clic derecho dentro de la selección** | Conserva el lote y abre su menú contextual |

La barra de acciones muestra el recuento de la selección y **Finalizar selección ({n})** termina todo el lote con una sola confirmación. Las acciones que solo tienen sentido para un proceso (Propiedades, reiniciar, suspender, reanudar, prioridad, copiar ruta, copiar información, abrir carpeta, buscar en línea) se desactivan mientras hay un lote seleccionado.

---

## Acciones

| Atajo | Acción |
|---|---|
| **Supr** | Finaliza el proceso seleccionado o toda la selección |
| **Shift+Supr** | Finaliza el árbol del proceso seleccionado |
| **Ctrl+C** | Copia la ruta del proceso seleccionado |
| **Ctrl+I** | Copia la información del proceso seleccionado |
| **Ctrl+F** / **Ctrl+E** | Enfoca el cuadro de búsqueda |
| **F5** | Actualiza la lista de procesos |
| **Ctrl+R** | Reinicia el proceso seleccionado |
| **Ctrl+P** | Pausa o reanuda el monitoreo de procesos |
| **Ctrl+N** | Abre Ejecutar nueva tarea, con los comandos recientes |
| **Ctrl+G** | Activa o desactiva la agrupación de procesos |
| **Ctrl+H** | Activa o desactiva la ocultación de procesos del sistema |
| **Apps** / **Shift+F10** | Abre el menú contextual |
| **Escape** | Borra la búsqueda / enfoca la cuadrícula |

---

## Ventana y pestañas

| Atajo | Acción |
|---|---|
| **Alt+C** | Activa o desactiva el modo compacto |
| **Ctrl+1** | Va a la pestaña Procesos |
| **Ctrl+2** | Va a la pestaña Rendimiento |
| **Ctrl+3** | Va a la pestaña Configuración |
| **Ctrl+4** | Abre Rendimiento, Discos (también funciona en el widget flotante) |
| **Ctrl+5** | Va a la pestaña Inicio |
| **Ctrl+3** o **Ctrl+,** | Abre Configuración |
| **F1** | Abre Acerca de, también disponible desde la marca |
| **Alt+M** | Abre Más con el primer elemento enfocado; sigue con las flechas |
| **Alt+U** | Busca actualizaciones o abre una disponible |
| **Alt+P** | Activa o desactiva «Siempre visible» |
| **Win+Abajo** | Restaura una ventana maximizada o la minimiza si ya está restaurada (gesto de Windows) |
| **Win+Arriba** | Maximiza la ventana (gesto de Windows) |
| **Alt+F4** | Cierra la app, incluso si la X está configurada para minimizar a la bandeja |
| **Ctrl+/** | Abre la hoja de atajos de teclado |

Los controles de la barra de título muestran sus atajos en insignias de información emergente en ambos diseños. El diálogo Ejecutar nueva tarea usa **Intro** para ejecutar, **Esc** para cancelar y **Abajo** desde el campo de comando para entrar en su lista de tareas recientes.

---

## Búsqueda

| Atajo | Acción |
|---|---|
| **Ctrl+F** / **Ctrl+E** | Enfoca el cuadro de búsqueda |
| **?** o **/** | Enfoca el cuadro de búsqueda cuando aún no lo está |
| **Cualquier tecla** | Empieza a buscar |
| **Intro** | Guarda la búsqueda en el historial |
| **Escape** | Borra la consulta de búsqueda |

---

## Configuración

| Atajo | Acción |
|---|---|
| **Ctrl+F** / **Ctrl+E** | Enfoca y selecciona el campo de búsqueda de ajustes salvo que un campo de atajo esté grabando |
| **Escape** | Borra primero una consulta de búsqueda no vacía o sale de Configuración cuando la consulta está vacía |

- La búsqueda de ajustes filtra todos los bloques en el sitio y sigue el idioma activo de la interfaz. Mientras un campo de atajo está grabando, es dueño de **Ctrl+F**, **Ctrl+E** y **Escape**.

---

## Personalizar el atajo global

### Requisitos
- Debe incluir al menos un modificador (Ctrl, Alt, Shift)
- No puede entrar en conflicto con los atajos del sistema
- Algunas combinaciones pueden estar reservadas

### Cómo cambiarlo
1. Ve a Configuración → General y Apariencia
2. Haz clic en el campo del atajo
3. Pulsa la combinación de teclas que quieras
4. El atajo se actualiza al instante. Usa el control de restablecer para volver a `Alt+Shift+M` o bórralo para desactivar el atajo global.
