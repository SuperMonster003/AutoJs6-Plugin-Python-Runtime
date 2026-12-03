Python Runtime 讓 AutoJs6 執行 Python 指令碼: 在 AutoJs6 中執行 `.py` 檔案時, 本外掛在自己的行程中用 CPython 3.13.9 執行. 指令碼可以使用 Python 標準程式庫, 並透過 `autojs6` 套件呼叫 toast, 剪貼簿, 對話框, 檔案, 螢幕截圖, 找色找圖, OCR, 控制項選擇器與點擊滑動等 AutoJs6 功能.

### 開始使用

1. 在 AutoJs6 外掛中心啟用本外掛. Android 17 以上啟用時會要求存取鄰近裝置的權限, 請允許; 未允許時本外掛保持關閉.
2. 在 AutoJs6 中新增以 `.py` 結尾的檔案, 寫入 Python 程式碼, 範例見下文.
3. 照常執行該檔案, `print` 的輸出即時顯示在 AutoJs6 的主控台中.

### 主要功能

- **標準 CPython**: CPython 3.13.9 與完整標準程式庫, 指令碼可以透過標準程式庫連網.
- **獨立行程**: 指令碼在本外掛的行程中執行, 出錯不影響 AutoJs6.
- **AutoJs6 功能**: `autojs6` 套件提供 toast, 剪貼簿, 對話框, 檔案讀寫, 啟動應用程式, 螢幕截圖, 找色找圖, OCR, 控制項選擇器, 點擊與滑動等.
- **互動輸入**: 在前景執行時, `input()` 與 `getpass.getpass()` 會彈出輸入框請你輸入.
- **專案**: Python 專案可以匯入專案中的模組與純 Python 套件, 不需要連網安裝.

### 在指令碼中使用

匯入 `autojs6` 套件即可呼叫 AutoJs6 的功能:

```python
import autojs6
from autojs6 import app, clip, dialogs

print("AutoJs6 " + app.snapshot()["versionName"])
name = dialogs.prompt("Your name?", default="AutoJs6")
clip.set("Hello, " + str(name))
autojs6.toast("Copied to the clipboard")
```

本次執行無法使用某項功能時 (例如無障礙服務未開啟), 呼叫會擲回 `CapabilityUnavailableError`:

```python
from autojs6 import automator, CapabilityUnavailableError

try:
    automator.back()
except CapabilityUnavailableError as error:
    print("accessibility is not available:", error)
```

- `autojs6` 套件只在由本外掛執行的指令碼中可用; 每次執行最多呼叫 AutoJs6 功能 1024 次.
- 對話框與 `input()` 只在前景執行時可用; 排程工作等背景啟動不會彈出介面.
- 單次執行預設最長 5 分鐘. 不支援 pip 線上安裝, 也不保證第三方原生程式庫可用; 不提供介面 (UI) 指令碼, 偵錯工具與 REPL.

### 執行需求

- Android 7.0 或更高版本, AutoJs6 6.8.0 或更高版本.
- 只支援 64 位元裝置 (arm64-v8a 與 x86_64).
- AutoJs6 與本外掛須使用相同的簽章.
- 本外掛要求網路權限, 供指令碼透過標準程式庫連網; Android 17 以上還需要允許它存取鄰近裝置 (區域網路).

### 常見問題

**執行時提示 `PYTHON_RUNTIME_PLUGIN_DISABLED` 或 `PYTHON_RUNTIME_PROVIDER_UNTRUSTED`**

前者表示本外掛在外掛中心被關閉 (Android 17 以上未允許存取鄰近裝置時也會如此), 請重新啟用; 後者表示本外掛與 AutoJs6 的簽章不同, 請確認兩者來自同一發布來源.

**呼叫時擲回 `CapabilityUnavailableError`**

本次執行無法使用該功能, 例如點擊與控制項選擇器需要開啟 AutoJs6 的無障礙服務, OCR 需要可用的 OCR 引擎. 開啟對應的服務或功能後再次執行即可.

**對話框或 `input()` 提示 `INTERACTIVE_NOT_ALLOWED`**

指令碼是在背景啟動的 (例如排程工作), 背景執行不能彈出介面. 需要互動的指令碼請在 AutoJs6 中直接執行.

**執行時提示 `PYTHON_RUNTIME_EXECUTION_TIMEOUT`**

本次執行超過了時限 (預設 5 分鐘). 請縮短單次執行的耗時, 例如把大任務分成多次執行.

`autojs6` 套件的全部函式見 [AutoJs6 文件 > Python 執行階段 (Python Runtime)](https://supermonster003.github.io/AutoJs6-Documentation/#/pythonRuntime), 其他資訊見 [專案首頁](https://github.com/SuperMonster003/AutoJs6-Plugin-Python-Runtime).
