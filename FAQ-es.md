[English](FAQ) · **Español**

# Preguntas frecuentes

Preguntas generales sobre las funciones, la configuración y la resolución de problemas de CyberManager.

---

## General

### ¿Qué es CyberManager?
CyberManager es un administrador de tareas virtualizado, ligero y de gran capacidad. Gracias a su motor nativo NT, ofrece búsqueda instantánea y un modo compacto. La alternativa definitiva al Administrador de tareas de Windows.

### ¿CyberManager es gratuito?
Sí. CyberManager es gratuito y de código abierto bajo la licencia GPL-3.0-only. Puedes ayudar a que siga siendo gratuito [aquí](https://github.com/CyberGems/CyberManager#%EF%B8%8F-donate).

### ¿Sustituye al Administrador de tareas de Windows?
No. CyberManager funciona junto al Administrador de tareas. Pulsa `Ctrl+Shift+Esc` para el Administrador de tareas y `Alt+Shift+M` para CyberManager.

### ¿Por qué es más rápido CyberManager que el Administrador de tareas?
CyberManager usa virtualización de interfaz (solo dibuja las filas visibles) y llamadas directas a la API NT, evitando la sobrecarga de WMI o de los contadores de rendimiento.

---

## Gestión de procesos

### ¿Cómo finalizo un proceso?
Selecciona un proceso y pulsa **Supr**, o haz clic derecho → Finalizar tarea.

### ¿Cómo finalizo varios procesos a la vez?
Selecciónalos con Ctrl+clic, Shift+clic o arrastrando sobre las filas y pulsa **Supr** o usa el botón de finalizar de la barra de acciones. Una única confirmación indica cuántas instancias se van a finalizar. Si seleccionas el padre de un grupo se incluyen todas las instancias de esa aplicación.

### ¿Por qué hay acciones atenuadas cuando selecciono varios procesos?
Acciones como Propiedades, reiniciar, suspender, reanudar, prioridad, copiar ruta, abrir carpeta y buscar en línea solo se aplican a un proceso. Se desactivan mientras hay un lote seleccionado, en lugar de actuar en silencio sobre una sola fila.

### ¿Puedo reiniciar un proceso?
Sí. Haz clic derecho en un proceso → **Reiniciar**, o usa el botón de reinicio de la barra. Primero se inicia el reemplazo y el original solo se termina si el relanzamiento tiene éxito. Las aplicaciones empaquetadas (UWP / Microsoft Store) no se pueden reiniciar así y se rechazan con un mensaje explicativo.

### ¿Puedo ejecutar una tarea nueva y reutilizar comandos anteriores?
Sí. Haz clic en el botón + junto a las acciones de proceso o pulsa `Ctrl+N`. El diálogo abre programas, carpetas, documentos y URL, admite argumentos y variables de entorno y conserva 20 peticiones correctas en el historial. Examinar empieza en Archivos de programa. Los privilegios de administrador son opcionales y no se recuerdan. Consulta [Ejecutar nueva tarea](Run-New-Task-es).

### ¿Funciona escribir solo explorer.exe?
Sí. Windows resuelve los nombres de ejecutable simples mediante sus ubicaciones de búsqueda de ejecutables y las App Paths registradas. Los programas fuera de esas ubicaciones necesitan la ruta completa o Examinar. Entrecomilla las rutas con espacios.

### ¿Qué hace «pausar monitoreo de procesos»?
Detiene la instantánea de la lista de procesos mientras el resto de la interfaz sigue viva: la lista se queda como está, pero el muestreo de CPU y RAM continúa para que los indicadores, totales y minigráficos sigan actualizándose. Se alterna con `Ctrl+P` o con el botón de la barra.

### ¿Cómo oculto los procesos del sistema de Windows?
Activa **Ocultar procesos del sistema** en la barra de acciones (o pulsa `Ctrl+H`) o en Configuración → Lista de Procesos. Se filtran las tareas de kernel, las imágenes de controladores y todo lo que se ejecuta desde el directorio de Windows, mientras el shell del escritorio sigue visible.

### ¿Cómo elijo qué columnas se muestran?
Haz clic derecho en cualquier cabecera de columna, o en la franja vacía tras la última, y usa la lista de selección. Las columnas ocultas se recuerdan entre reinicios y la última columna visible no se puede ocultar.

### ¿Qué es «Finalizar árbol»?
Finalizar árbol termina el proceso seleccionado y todos sus procesos hijos.

### ¿Puedo suspender procesos?
Sí. Haz clic derecho en un proceso → Suspender. Reanúdalo después con clic derecho → Reanudar.

### ¿Para qué suspendería un proceso?
Suspender pausa un proceso sin terminarlo:
- Congelar aplicaciones que no responden
- Detener temporalmente tareas en segundo plano
- Reanudarlas cuando haga falta

### ¿Cómo cambio la prioridad de un proceso?
Haz clic derecho en un proceso → Establecer prioridad → Elige el nivel. Algunas prioridades requieren elevación.

---

## Búsqueda y filtros

### ¿Cómo busco procesos?
Haz clic en el cuadro de búsqueda o pulsa `Ctrl+F` y escribe para filtrar por nombre, PID o ruta.

### ¿Puedo filtrar por PID?
Sí. Escribe el número de PID en el cuadro de búsqueda para encontrar un proceso concreto.

### ¿Cómo agrupo los procesos por aplicación?
Activa **Agrupar procesos por aplicación** en Configuración → Lista de Procesos. Los procesos se agrupan bajo su aplicación principal.

---

## Funciones

### ¿Qué es el mapa de calor de recursos?
El mapa de calor muestra el consumo de recursos con un tinte de color:
- **Verde/Azul** — Consumo bajo
- **Amarillo/Naranja** — Consumo medio
- **Rojo** — Consumo alto

### ¿Qué son los minigráficos de la parte inferior?
Los minigráficos de CPU y RAM muestran el historial de consumo en tiempo real (ventana móvil de 60 muestras). El gráfico de CPU muestra el tiempo total y de kernel; el de RAM, el porcentaje de carga de memoria. Se actualizan con el intervalo configurado.

### ¿Qué es la vista Información del sistema?
La vista Rendimiento integrada tiene cinco pestañas: Resumen, CPU, Memoria, Actividad del sistema y Discos. Incluye topología de hardware, bloques de memoria y kernel, y actividad de los discos físicos. Consulta [Información del sistema](System-Information-es) para más detalles.

### ¿Qué significan los colores del LED de disco?
El verde indica lecturas, el rojo escrituras y el ámbar ambas durante la última muestra de 500 ms. Haz clic en un LED en cualquiera de los dos diseños de ventana o en el widget flotante, o pulsa `Ctrl+4`, para abrir Discos. Elige métricas combinadas o un disco físico en su selector.

### ¿Puedo cambiar el tema?
Sí. Abre Configuración → General y Apariencia → Tema de la interfaz para elegir CyberManager, Gris o Claro, y después selecciona cualquiera de los diez tintes de acento justo debajo. Ambos se aplican al instante sin reiniciar.

### ¿Cómo minimizo a la bandeja?
Minimizar y cerrar se configuran por separado en Configuración → General y Apariencia. **Enviar a la bandeja al minimizar** está desactivado por defecto, así que al minimizar se conserva el botón en la barra de tareas, mientras que **Enviar a la bandeja al cerrar** está activado por defecto.

### ¿Por qué al cerrar la ventana me hace una pregunta?
Al cerrar se pregunta si quieres minimizar al área de notificaciones o salir por completo. Ambas opciones pueden recordar tu elección, y una elección recordada omite el diálogo en cierres posteriores. Pulsa `Intro` para minimizar a la bandeja, `Espacio` para salir o `Escape` para cancelar.

### ¿Cuál es el atajo global?
Por defecto es `Alt+Shift+M`. Personalízalo en Configuración → General y Apariencia.

---

## Rendimiento

### ¿Cuántos procesos puede gestionar CyberManager?
Más de 3000 procesos a 144 fps sin tirones, gracias a la virtualización de la interfaz.

### ¿Consume mucha CPU CyberManager?
No. CyberManager usa cálculos basados en deltas y recopilación asíncrona para reducir la sobrecarga al mínimo.

### ¿Puedo ajustar la frecuencia de actualización?
Sí. Ve a Configuración → Rendimiento y Motor → Frecuencia de actualización (por defecto: 800 ms).

---

## Resolución de problemas

### Windows muestra un aviso de SmartScreen al instalar
Es normal en las versiones nuevas hasta que Windows les dé reputación suficiente; consulta [Instalación y configuración](Installation-and-Setup-es#windows-smartscreen): haz clic en **Más información** y después en **Ejecutar de todos modos**.

### CyberManager no arranca
- Asegúrate de que el runtime de .NET 10 está instalado
- Prueba a ejecutarlo como Administrador
- Revisa el Visor de eventos de Windows por si hay errores

### El atajo global no funciona
- Comprueba si hay conflictos con otras aplicaciones
- Verifica el atajo en Configuración → General y Apariencia
- Prueba otra combinación de teclas

### No aparecen los procesos
- Comprueba si hay filtros activos en la búsqueda
- Revisa el filtro por categoría y el interruptor **Ocultar procesos del sistema**
- Prueba a actualizar (F5)

### No puedo finalizar un proceso del sistema
- Algunos procesos del sistema requieren elevación
- Ejecuta CyberManager como Administrador
- Algunos procesos críticos no se pueden finalizar

---

## Colaborar

### ¿Cómo informo de un error?
Abre una incidencia en [GitHub Issues](https://github.com/CyberGems/CyberManager/issues) con:
- Versión de CyberManager
- Versión de Windows
- Pasos para reproducirlo
- Comportamiento esperado frente al obtenido

### ¿Cómo aporto código?
1. Haz un fork del repositorio
2. Crea una rama para tu función
3. Envía una solicitud de cambios
4. Describe tus cambios en la descripción de la solicitud

### ¿Cómo ayudo con las traducciones?
Los textos de la interfaz están en `src/CyberManager.Common/I18n/`. Envía una solicitud de cambios con tu traducción.

### ¿Cómo puedo donar?
Consulta la [sección Donar](https://github.com/CyberGems/CyberManager#%EF%B8%8F-donate) del README principal.
