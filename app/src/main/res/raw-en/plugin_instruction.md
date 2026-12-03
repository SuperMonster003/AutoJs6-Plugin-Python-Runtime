Python Runtime lets AutoJs6 run Python scripts: when you run a `.py` file in AutoJs6, this plugin runs it with CPython 3.13.9 in its own process. Scripts can use the Python standard library, and through the `autojs6` package they can call AutoJs6 features such as toasts, the clipboard, dialogs, files, screenshots, color and image search, OCR, UI selectors, and taps and swipes.

### Getting started

1. Enable this plugin in the AutoJs6 Plugin Center. On Android 17 and later, enabling it asks for permission to access nearby devices; allow it, or this plugin stays off.
2. Create a file ending in `.py` in AutoJs6 and write Python code in it; see the example below.
3. Run the file as usual; the output of `print` appears in the AutoJs6 console as it happens.

### Main features

- **Standard CPython**: CPython 3.13.9 with the full standard library; scripts can go online through the standard library.
- **Separate process**: scripts run in this plugin's process, so errors do not affect AutoJs6.
- **AutoJs6 features**: the `autojs6` package provides toasts, the clipboard, dialogs, file reading and writing, app launching, screenshots, color and image search, OCR, UI selectors, taps, swipes and more.
- **Interactive input**: when the script runs in the foreground, `input()` and `getpass.getpass()` show an input box for you to type in.
- **Projects**: a Python project can import its own modules and pure Python packages, with no online installation.

### Using it in scripts

Import the `autojs6` package to call AutoJs6 features:

```python
import autojs6
from autojs6 import app, clip, dialogs

print("AutoJs6 " + app.snapshot()["versionName"])
name = dialogs.prompt("Your name?", default="AutoJs6")
clip.set("Hello, " + str(name))
autojs6.toast("Copied to the clipboard")
```

When a feature is not available to this run (for example, the accessibility service is off), the call raises `CapabilityUnavailableError`:

```python
from autojs6 import automator, CapabilityUnavailableError

try:
    automator.back()
except CapabilityUnavailableError as error:
    print("accessibility is not available:", error)
```

- The `autojs6` package is only available in scripts run by this plugin; each run can call AutoJs6 features at most 1024 times.
- Dialogs and `input()` only work when the script runs in the foreground; background starts such as scheduled tasks do not show any UI.
- A single run lasts at most 5 minutes by default. Online pip installation is not supported, and third-party native libraries are not guaranteed to work; there are no UI scripts, debugger or REPL.

### Requirements

- Android 7.0 or later and AutoJs6 6.8.0 or later.
- Only 64-bit devices are supported (arm64-v8a and x86_64).
- AutoJs6 and this plugin must be signed with the same signature.
- This plugin requests the network permission so that scripts can go online through the standard library; on Android 17 and later it also needs permission to access nearby devices (local network).

### FAQ

**The run reports `PYTHON_RUNTIME_PLUGIN_DISABLED` or `PYTHON_RUNTIME_PROVIDER_UNTRUSTED`**

The first means this plugin is turned off in the Plugin Center (this also happens on Android 17 and later when access to nearby devices is not allowed); enable it again. The second means this plugin and AutoJs6 have different signatures; make sure both come from the same release source.

**A call raises `CapabilityUnavailableError`**

The feature is not available to this run. Taps and UI selectors, for example, need the AutoJs6 accessibility service, and OCR needs an available OCR engine. Turn on the service or feature and run again.

**Dialogs or `input()` report `INTERACTIVE_NOT_ALLOWED`**

The script was started in the background (for example, by a scheduled task), and background runs cannot show any UI. Run scripts that need interaction directly in AutoJs6.

**The run reports `PYTHON_RUNTIME_EXECUTION_TIMEOUT`**

The run went over its time limit (5 minutes by default). Shorten each run, for example by splitting a large task into several runs.

See [AutoJs6 documentation > Python Runtime](https://supermonster003.github.io/AutoJs6-Documentation/#/pythonRuntime) for every function of the `autojs6` package, and the [project homepage](https://github.com/SuperMonster003/AutoJs6-Plugin-Python-Runtime) for more information.
