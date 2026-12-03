Python Runtime permite que AutoJs6 ejecute scripts Python: cuando ejecuta un archivo `.py` en AutoJs6, este plugin lo ejecuta con CPython 3.13.9 en su propio proceso. Los scripts pueden usar la biblioteca estándar de Python y, mediante el paquete `autojs6`, llamar a funciones de AutoJs6 como los toasts, el portapapeles, los diálogos, los archivos, las capturas de pantalla, la búsqueda de colores e imágenes, el OCR, los selectores de interfaz, los toques y los deslizamientos.

### Primeros pasos

1. Active este plugin en el Centro de plugins de AutoJs6. En Android 17 y posteriores, al activarlo se pide permiso para acceder a dispositivos cercanos; concédalo, o este plugin seguirá desactivado.
2. Cree en AutoJs6 un archivo que termine en `.py` y escriba código Python en él; vea el ejemplo más abajo.
3. Ejecute el archivo como de costumbre; la salida de `print` aparece en directo en la consola de AutoJs6.

### Funciones principales

- **CPython estándar**: CPython 3.13.9 con toda la biblioteca estándar; los scripts pueden conectarse a la red mediante la biblioteca estándar.
- **Proceso independiente**: los scripts se ejecutan en el proceso de este plugin, así que los errores no afectan a AutoJs6.
- **Funciones de AutoJs6**: el paquete `autojs6` ofrece toasts, portapapeles, diálogos, lectura y escritura de archivos, inicio de aplicaciones, capturas de pantalla, búsqueda de colores e imágenes, OCR, selectores de interfaz, toques, deslizamientos y más.
- **Entrada interactiva**: cuando el script se ejecuta en primer plano, `input()` y `getpass.getpass()` muestran un cuadro de entrada para que escriba.
- **Proyectos**: un proyecto Python puede importar sus propios módulos y paquetes de Python puro, sin instalación en línea.

### Uso en scripts

Importe el paquete `autojs6` para llamar a las funciones de AutoJs6:

```python
import autojs6
from autojs6 import app, clip, dialogs

print("AutoJs6 " + app.snapshot()["versionName"])
name = dialogs.prompt("Your name?", default="AutoJs6")
clip.set("Hello, " + str(name))
autojs6.toast("Copied to the clipboard")
```

Cuando una función no está disponible para esta ejecución (por ejemplo, el servicio de accesibilidad está desactivado), la llamada lanza `CapabilityUnavailableError`:

```python
from autojs6 import automator, CapabilityUnavailableError

try:
    automator.back()
except CapabilityUnavailableError as error:
    print("accessibility is not available:", error)
```

- El paquete `autojs6` solo está disponible en scripts ejecutados por este plugin; cada ejecución puede llamar a funciones de AutoJs6 como máximo 1024 veces.
- Los diálogos y `input()` solo funcionan en primer plano; los inicios en segundo plano, como las tareas programadas, no muestran ninguna interfaz.
- Una ejecución dura como máximo 5 minutos de forma predeterminada. No se admite la instalación en línea con pip ni se garantiza que funcionen bibliotecas nativas de terceros; no hay scripts de interfaz (UI), depurador ni REPL.

### Requisitos

- Android 7.0 o posterior y AutoJs6 6.8.0 o posterior.
- Solo se admiten dispositivos de 64 bits (arm64-v8a y x86_64).
- AutoJs6 y este plugin deben estar firmados con la misma firma.
- Este plugin solicita el permiso de red para que los scripts se conecten mediante la biblioteca estándar; en Android 17 y posteriores también necesita permiso para acceder a dispositivos cercanos (red local).

### Preguntas frecuentes

**La ejecución indica `PYTHON_RUNTIME_PLUGIN_DISABLED` o `PYTHON_RUNTIME_PROVIDER_UNTRUSTED`**

El primero significa que este plugin está desactivado en el Centro de plugins (también ocurre en Android 17 y posteriores si no se permite el acceso a dispositivos cercanos): actívelo de nuevo. El segundo significa que este plugin y AutoJs6 tienen firmas distintas: asegúrese de que ambos procedan de la misma fuente de publicación.

**Una llamada lanza `CapabilityUnavailableError`**

La función no está disponible para esta ejecución. Los toques y los selectores de interfaz, por ejemplo, necesitan el servicio de accesibilidad de AutoJs6, y el OCR necesita un motor OCR disponible. Active el servicio o la función y vuelva a ejecutar.

**Los diálogos o `input()` indican `INTERACTIVE_NOT_ALLOWED`**

El script se inició en segundo plano (por ejemplo, desde una tarea programada), y una ejecución en segundo plano no puede mostrar ninguna interfaz. Ejecute directamente en AutoJs6 los scripts que necesitan interacción.

**La ejecución indica `PYTHON_RUNTIME_EXECUTION_TIMEOUT`**

La ejecución superó su límite de tiempo (5 minutos de forma predeterminada). Acorte cada ejecución, por ejemplo dividiendo una tarea grande en varias ejecuciones.

Todas las funciones del paquete `autojs6` están en [Documentación de AutoJs6 > Python Runtime](https://supermonster003.github.io/AutoJs6-Documentation/#/pythonRuntime); más información en la [página del proyecto](https://github.com/SuperMonster003/AutoJs6-Plugin-Python-Runtime).
