[English](Run-New-Task) · **Español**

# Ejecutar nueva tarea

Abre un programa, una carpeta, un documento o un recurso de Internet directamente desde CyberManager.

## Apertura del diálogo

Haz clic en el **botón +** junto a las acciones de proceso en modo Completo o Compacto, o pulsa **Ctrl+N**. Escribe el destino en **Abrir** y pulsa **Intro**. **Esc** cancela el diálogo.

## Ejemplos

| Entrada | Acción |
|---|---|
| `explorer.exe` | Abre el Explorador de Windows mediante la búsqueda de ejecutables de Windows |
| `notepad.exe` | Abre el Bloc de notas |
| `"C:\Program Files\Example\Example.exe" --help` | Lanza un ejecutable con argumentos |
| `%USERPROFILE%\Documents` | Abre la carpeta Documentos |
| `https://cybergems.org` | Abre el sitio web con su controlador registrado |

Se admiten argumentos y variables de entorno. Entrecomilla las rutas con espacios. Los nombres de ejecutable simples funcionan cuando Windows puede localizarlos en sus ubicaciones de búsqueda de ejecutables o en las App Paths registradas.

**Examinar** abre por defecto la carpeta Archivos de programa del sistema. Acepta programas, accesos directos y otros archivos; al elegir un acceso directo se conservan su destino y sus argumentos configurados.

## Privilegios de administrador

Activa **Ejecutar con privilegios de administrador** cuando haga falta. Windows se encarga de cualquier solicitud de autorización. La casilla empieza desmarcada cada vez que abres un diálogo nuevo y no se guarda con las entradas del historial. Los procesos siguen heredando los privilegios actuales de la aplicación salvo que Windows los gestione de otro modo.

Si Windows rechaza la petición o cancelas la autorización, el diálogo sigue abierto y explica lo ocurrido. El comando no se añade al historial.

## Tareas recientes

- Las **20 peticiones de apertura correctas** más recientes se guardan entre sesiones, de la más nueva a la más antigua.
- Selecciona una entrada para rellenar el campo de comando y pulsa **Intro** o elige **Ejecutar**.
- Desde el campo de comando, pulsa **Abajo** para entrar en la lista de tareas recientes y usa las flechas para elegir una entrada.
- Elimina una entrada con su botón **X** o usa **Vaciar historial** para borrarlas todas.
- El historial guarda el comando original, con sus argumentos y variables de entorno, así que revisa una entrada antes de volver a ejecutarla.

Una petición aceptada puede abrir un recurso en una aplicación ya existente en lugar de crear un proceso nuevo. El historial registra la petición de apertura aceptada; no sigue el ciclo de vida ni el estado de salida de la aplicación.
