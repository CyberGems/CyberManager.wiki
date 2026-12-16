**Español** · [English](Services)

# Servicios de Windows

La pestaña Servicios lista los servicios locales de modo usuario disponibles para la cuenta actual. Cada fila muestra el nombre visible, el nombre interno, el estado, el PID y el tipo de inicio. Al seleccionar una fila se leen su ejecutable, cuenta y dependencias. Windows entrega los nombres y descripciones en el idioma instalado del sistema.

## Explorar servicios

- Busca por nombre visible, nombre interno o descripción, o escribe un PID exacto.
- Filtra servicios en ejecución, detenidos, en pausa o cambiando de estado.
- Actualiza al instante con `F5`. `Ctrl+F` o `Ctrl+E` enfoca el campo de búsqueda.
- Usa **Ir al proceso** para encontrar el proceso anfitrión. El menú contextual de un solo proceso abre Servicios filtrados por ese PID, y **Mostrar todos** quita el filtro.
- **Más opciones** incluye **Abrir Servicios de Windows** y **Buscar en línea** para el servicio seleccionado.

## Acciones de control

- Iniciar, detener y reiniciar requieren confirmación y muestran siempre Cancelar. Los estados pendientes y los errores nunca se presentan como correctos.
- Si Windows deniega el permiso, CyberManager ofrece un único aviso de administrador para esa acción. La aplicación principal mantiene su nivel de privilegio actual.
- Solo se habilitan las acciones permitidas por el estado actual. Los servicios deshabilitados no se pueden iniciar aquí y los que no aceptan detención no se pueden detener ni reiniciar.
- Los dependientes activos bloquean la detención y el reinicio. Se muestran sus nombres y CyberManager no los detiene automáticamente.
- La espera de estado dura hasta 30 segundos. Un tiempo de espera agotado significa que la solicitud quizá sigue en curso, así que conviene comprobar el estado real antes de reintentar.

## Actualización y coste

Los servicios se actualizan cada dos segundos mientras la pestaña está visible. Cambiar de pestaña, entrar en modo Compacto, minimizar u ocultar la ventana detiene el muestreo periódico. Las filas existentes se conservan y solo se actualizan las celdas modificadas.

La configuración y las descripciones se guardan en caché un minuto. Al seleccionar una fila se vuelven a leer su ejecutable, cuenta y dependencias.

Una comparación controlada del 2026-12-15 con 311 servicios midió +0,15 puntos porcentuales de CPU de toda la máquina y +1,80 MiB de memoria residente para el muestreo cada dos segundos frente a una tabla congelada. El método y los límites están en la [guía de servicios](https://github.com/CyberGems/CyberManager/blob/main/docs/services.es.md) del repositorio.

## Límites

- Los controladores, los equipos remotos y las acciones masivas quedan fuera de esta versión.
- El cambio del tipo de inicio no está disponible aquí.
- Un proceso puede alojar varios servicios. CyberManager enlaza con ese proceso en lugar de atribuir a cada servicio todo su CPU o memoria.
- Las solicitudes ya aceptadas por Windows continúan al ocultar la pestaña. Ocultarla detiene la supervisión, no una operación aceptada.

## Relacionado

- [Gestión de procesos](Process-Management-es)
- [Información del sistema](System-Information-es)
- [Atajos de teclado](Keyboard-Shortcuts-es)
