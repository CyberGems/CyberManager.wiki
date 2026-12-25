[English](Installation-and-Setup) · **Español**

# Instalación y configuración

Esta guía explica cómo instalar CyberManager, compilarlo desde el código fuente y ejecutar la aplicación.

---

## Requisitos del sistema

| Requisito | Mínimo |
|---|---|
| **Sistema operativo** | Windows 10 de 64 bits o posterior |
| **Arquitectura** | x64 |
| **Procesador** | Doble núcleo a 2 GHz o equivalente |
| **Memoria** | 2 GB |
| **Espacio en disco** | ~100 MB |
| **Entorno de ejecución** | Runtime de escritorio .NET 10 incluido |
| **Privilegios** | Usuario estándar tras la instalación (el instalador puede pedir Administrador) |
---

## Métodos de instalación

### Instalador (recomendado)
1. Descarga el instalador más reciente desde [Versiones](https://github.com/CyberGems/CyberManager/releases/latest)
2. Ejecuta el instalador `.exe`
3. Sigue el asistente de instalación
4. Abre CyberManager. Si vuelves a abrirlo, se restaura la ventana existente dentro de la misma sesión de Windows.

### Qué hace el instalador
- Instala la aplicación
- Crea accesos directos en el menú Inicio
- Crea un acceso directo en el escritorio (opcional)
- Crea una tarea de inicio de sesión elevada si se elige la opción de arranque; la aplicación instalada se inicia minimizada

### ZIP portable
1. Descarga el ZIP portable desde versiones
2. Extráelo en cualquier carpeta
3. Ejecuta `CyberManager.exe`

### Windows SmartScreen

Windows puede mostrar un aviso de SmartScreen la primera vez que ejecutes el instalador de CyberManager; es normal hasta que Windows le dé reputación suficiente al archivo. Lo mismo puede ocurrir al abrir la versión portable.

Para continuar:

1. Haz clic en **Más información**.
2. Haz clic en **Ejecutar de todos modos**.

---

## Primer arranque

En el primer inicio, CyberManager abre la configuración rápida de tres pasos:

1. **Bienvenida**: elige el idioma de la interfaz, uno de los tres temas y un tinte de acento
2. **Comportamiento**: elige la frecuencia de actualización (Rápida 500 ms, Normal 800 ms o Lenta 2000 ms), si al cerrar se mantiene la monitorización en la bandeja del sistema y si se agrupan los procesos por aplicación
3. **Listo**: consejos rápidos para el atajo global (`Alt+Shift+M`), el modo compacto (`Ctrl+M`), el widget flotante (`Alt+Shift+F1`) y los controles de la bandeja

Usa **Omitir** o `Esc` para terminar antes; los perfiles existentes omiten la configuración rápida automáticamente. Todas las opciones se pueden cambiar más adelante en Configuración. Para volver a abrirla, usa **Configuración → General y Apariencia → Configuración rápida → Mostrar configuración rápida**.

---

## Compilar desde el código fuente

### Requisitos previos
| Herramienta | Versión |
|---|---|
| **SDK de .NET 10** | La más reciente |

### Compilación

```powershell
# Compilar la solución
dotnet build

# Ejecutar la aplicación
dotnet run --project src/CyberManager.UI/CyberManager.UI.csproj
```

### Publicación

```powershell
# Publicar una versión autocontenida para x64
dotnet publish src/CyberManager.UI/CyberManager.UI.csproj -c Release -r win-x64 --self-contained true -o ./publish-win64
```

### Crear el instalador
Compila el script de Inno Setup:
```powershell
iscc CyberManager.iss
```

---

## Inicio automático

CyberManager puede abrirse automáticamente al iniciar sesión:

El instalador ofrece **Ejecutar CyberManager al iniciar Windows**, desmarcada por defecto en instalaciones nuevas; las actualizaciones conservan tu elección anterior. Las instalaciones silenciosas no abren la aplicación.

### Activar o desactivar
- **Configuración** → General y Apariencia → **Iniciar con Windows**
- La tarea programada se llama **CyberManager** en el Programador de tareas de Windows y usa los privilegios más altos disponibles

CyberManager usa una tarea programada elevada para el arranque. Si no se puede crear la tarea o se rechaza UAC, la aplicación puede recurrir a una entrada de inicio por usuario en el registro; esa alternativa no garantiza la elevación. Activa el inicio desde la aplicación instalada y acepta UAC cuando se te pida para configurar la tarea elevada.

### Iniciar minimizado
- El registro de arranque pasa `--minimized` automáticamente
- La aplicación arranca en la bandeja del sistema

---

## Desinstalación

### Desinstalación estándar
1. Configuración de Windows → Aplicaciones → Aplicaciones instaladas
2. Busca CyberManager → Haz clic en **Desinstalar**

### Qué se elimina
- Archivos del programa
- Accesos directos del menú Inicio
- Entrada de inicio automático

### Qué se conserva
- La configuración (en `%LOCALAPPDATA%\CyberManager`)

> ⚠️ Para eliminar todos los datos, borra manualmente `%LOCALAPPDATA%\CyberManager` después de desinstalar.
