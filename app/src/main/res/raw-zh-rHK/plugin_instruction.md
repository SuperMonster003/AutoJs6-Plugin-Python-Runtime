Python Runtime 讓 AutoJs6 運行 Python 腳本: 在 AutoJs6 中運行 `.py` 文件時, 本插件在自己的進程中用 CPython 3.13.9 執行. 腳本可以使用 Python 標準庫, 並透過 `autojs6` 套件調用 toast, 剪貼板, 對話框, 文件, 截圖, 找色找圖, OCR, 控件選擇器與點擊滑動等 AutoJs6 功能.

### 開始使用

1. 在 AutoJs6 插件中心啟用本插件. Android 17 及以上啟用時會請求存取附近設備的權限, 請允許; 未允許時本插件保持關閉.
2. 在 AutoJs6 中新建以 `.py` 結尾的文件, 寫入 Python 代碼, 示例見下文.
3. 照常運行該文件, `print` 的輸出即時顯示在 AutoJs6 的控制台中.

### 主要功能

- **標準 CPython**: CPython 3.13.9 與完整標準庫, 腳本可以透過標準庫連網.
- **獨立進程**: 腳本在本插件的進程中運行, 出錯不影響 AutoJs6.
- **AutoJs6 功能**: `autojs6` 套件提供 toast, 剪貼板, 對話框, 文件讀寫, 啟動應用, 截圖, 找色找圖, OCR, 控件選擇器, 點擊與滑動等.
- **互動輸入**: 在前台運行時, `input()` 與 `getpass.getpass()` 會彈出輸入框請你輸入.
- **項目**: Python 項目可以導入項目中的模組與純 Python 套件, 不需要連網安裝.

### 在腳本中使用

導入 `autojs6` 套件即可調用 AutoJs6 的功能:

```python
import autojs6
from autojs6 import app, clip, dialogs

print("AutoJs6 " + app.snapshot()["versionName"])
name = dialogs.prompt("Your name?", default="AutoJs6")
clip.set("Hello, " + str(name))
autojs6.toast("Copied to the clipboard")
```

本次運行無法使用某項功能時 (例如無障礙服務未開啟), 調用會拋出 `CapabilityUnavailableError`:

```python
from autojs6 import automator, CapabilityUnavailableError

try:
    automator.back()
except CapabilityUnavailableError as error:
    print("accessibility is not available:", error)
```

- `autojs6` 套件只在由本插件執行的腳本中可用; 每次運行最多調用 AutoJs6 功能 1024 次.
- 對話框與 `input()` 只在前台運行時可用; 定時任務等後台啟動不會彈出界面.
- 單次運行預設最長 5 分鐘. 不支援 pip 在線安裝, 也不保證第三方原生庫可用; 不提供界面 (UI) 腳本, 調試器與 REPL.

### 運行要求

- Android 7.0 或更高版本, AutoJs6 6.8.0 或更高版本.
- 只支援 64 位設備 (arm64-v8a 與 x86_64).
- AutoJs6 與本插件須使用相同的簽名.
- 本插件申請網絡權限, 供腳本透過標準庫連網; Android 17 及以上還需要允許它存取附近的設備 (本地網絡).

### 常見問題

**運行時提示 `PYTHON_RUNTIME_PLUGIN_DISABLED` 或 `PYTHON_RUNTIME_PROVIDER_UNTRUSTED`**

前者表示本插件在插件中心被關閉 (Android 17 及以上未允許存取附近設備時也會如此), 請重新啟用; 後者表示本插件與 AutoJs6 的簽名不同, 請確認兩者來自同一發佈來源.

**調用時拋出 `CapabilityUnavailableError`**

本次運行無法使用該功能, 例如點擊與控件選擇器需要開啟 AutoJs6 的無障礙服務, OCR 需要可用的 OCR 引擎. 開啟對應的服務或功能後再次運行即可.

**對話框或 `input()` 提示 `INTERACTIVE_NOT_ALLOWED`**

腳本是在後台啟動的 (例如定時任務), 後台運行不能彈出界面. 需要互動的腳本請在 AutoJs6 中直接運行.

**運行時提示 `PYTHON_RUNTIME_EXECUTION_TIMEOUT`**

本次運行超過了時限 (預設 5 分鐘). 請縮短單次運行的耗時, 例如把大任務分成多次運行.

`autojs6` 套件的全部函數見 [AutoJs6 文檔 > Python 運行時 (Python Runtime)](https://supermonster003.github.io/AutoJs6-Documentation/#/pythonRuntime), 其他信息見 [項目主頁](https://github.com/SuperMonster003/AutoJs6-Plugin-Python-Runtime).
