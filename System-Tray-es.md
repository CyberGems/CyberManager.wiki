[English](System-Tray) · **Español**

# Bandeja del sistema

CyberManager sigue monitorizando desde el área de notificación, y su menú de bandeja es un menú contextual nativo de Windows con los estilos propios de la bandeja de la app, para que se lea bien sobre el escritorio.

---

## Icono de la bandeja

| Acción | Resultado |
|---|---|
| **Clic izquierdo** | Muestra la ventana principal si está oculta y la minimiza si está visible. |
| **Clic derecho** | Abre el menú de la bandeja descrito abajo. |

El icono se registra en el área de notificación de Windows y se restaura solo si el Explorador se reinicia.

La información emergente del icono sigue el formato del suite: muestra `CyberManager · Alt+Shift+M` con el atajo global, o solo `CyberManager` cuando no hay atajo configurado. Mientras hay una actualización disponible, la información emergente pasa al aviso localizado de actualización con la versión nueva en lugar del atajo. La versión en sí se queda en la cabecera del menú.

---

## Menú

| Elemento | Acción |
|---|---|
| **Cabecera** | `CyberManager <versión>` con el icono de la app, en el color de acento. Al hacer clic se abre la vista Acerca de. |
| **Aviso de actualización** | Solo aparece cuando la última comprobación encontró una versión nueva. Usa el color de acento y abre la comprobación de actualizaciones. |
| **Mostrar** / **Ocultar** | Alterna la ventana principal. Junto al elemento se muestra el atajo global. |
| **Información del sistema...** | Abre la pestaña Información del sistema. Atajo: `Ctrl+I`. |
| **Actualizar procesos** | Recarga la lista de procesos al momento. Atajo: `F5`. |
| **Widget flotante** | Fila con interruptor que muestra u oculta el widget flotante de métricas. Junto a ella se muestra el atajo del widget. El menú permanece abierto al cambiar el interruptor, así se ve el estado nuevo y puedes volver a cambiarlo sin reabrir el menú. |
| **Configuración...** | Abre la configuración. |
| **Ayuda** | Abre el submenú de ayuda descrito abajo. |
| **Más aplicaciones de CyberGems** | Enumera las demás apps del suite con sus iconos. Se oculta cuando las recomendaciones del suite están desactivadas. |
| **Salir** | Cierra CyberManager, en color de peligro. |

### Submenú Ayuda

| Elemento | Acción |
|---|---|
| **Ayuda** | Abre el wiki de CyberManager. |
| **Preguntas frecuentes** | Abre las FAQ del wiki. |
| **Historial de cambios** | Abre la lista de versiones. |
| **Sitio web** | Abre cybergems.org. |
| **Donar** | Abre la sección de donaciones del repositorio. |
| **Acerca de CyberManager...** | Abre la vista Acerca de (es una pestaña, no un diálogo). |
| **Buscar actualizaciones** | Busca una versión nueva a petición. |

---

## Minimizar a la bandeja

- **Enviar a la bandeja al minimizar** está desactivado de forma predeterminada, así que minimizar mantiene el botón en la barra de tareas.
- **Enviar a la bandeja al cerrar** está activado de forma predeterminada, así que cerrar oculta la app en la bandeja en lugar de salir.
- Los dos comportamientos se configuran de forma independiente en Configuración.
- Al cerrar se pregunta si minimizar o salir; la respuesta se puede recordar y, a partir de entonces, los cierres posteriores la siguen sin preguntar.
- El registro de inicio con `--minimized` arranca la app directamente en la bandeja.

---

## Páginas relacionadas

- [Configuración](Settings-es) para el comportamiento de la bandeja, los atajos y las opciones de inicio.
- [Funciones](Features-es) para el comportamiento de la ventana.
- [Atajos de teclado](Keyboard-Shortcuts-es) para `Ctrl+I`, `F5` y el atajo global.
