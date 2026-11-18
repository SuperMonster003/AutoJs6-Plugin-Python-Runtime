{{ instruction_p_what }}

### {{ instruction_h3_start }}

{{ placeholder_instruction_start_steps }}

### {{ instruction_h3_features }}

{{ placeholder_instruction_features }}

### {{ instruction_h3_script }}

{{ instruction_p_script }}

```python
import autojs6
from autojs6 import app, clip, dialogs

print("AutoJs6 " + app.snapshot()["versionName"])
name = dialogs.prompt("Your name?", default="AutoJs6")
clip.set("Hello, " + str(name))
autojs6.toast("Copied to the clipboard")
```

{{ instruction_p_script_errors }}

```python
from autojs6 import automator, CapabilityUnavailableError

try:
    automator.back()
except CapabilityUnavailableError as error:
    print("accessibility is not available:", error)
```

{{ placeholder_instruction_script_notes }}

### {{ instruction_h3_requirements }}

{{ placeholder_instruction_requirements }}

### {{ instruction_h3_faq }}

{{ placeholder_instruction_faq }}

{{ instruction_p_more }}
