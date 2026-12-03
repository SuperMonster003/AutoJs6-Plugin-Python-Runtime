Python Runtime 让 AutoJs6 运行 Python 脚本: 在 AutoJs6 中运行 `.py` 文件时, 本插件在自己的进程中用 CPython 3.13.9 执行. 脚本可以使用 Python 标准库, 并通过 `autojs6` 包调用 toast, 剪贴板, 对话框, 文件, 截图, 找色找图, OCR, 控件选择器与点击滑动等 AutoJs6 功能.

### 开始使用

1. 在 AutoJs6 插件中心启用本插件. Android 17 及以上启用时会请求访问附近设备的权限, 请允许; 未允许时本插件保持关闭.
2. 在 AutoJs6 中新建以 `.py` 结尾的文件, 写入 Python 代码, 示例见下文.
3. 照常运行该文件, `print` 的输出实时显示在 AutoJs6 的控制台中.

### 主要功能

- **标准 CPython**: CPython 3.13.9 与完整标准库, 脚本可以通过标准库联网.
- **独立进程**: 脚本在本插件的进程中运行, 出错不影响 AutoJs6.
- **AutoJs6 功能**: `autojs6` 包提供 toast, 剪贴板, 对话框, 文件读写, 启动应用, 截图, 找色找图, OCR, 控件选择器, 点击与滑动等.
- **交互输入**: 在前台运行时, `input()` 与 `getpass.getpass()` 会弹出输入框请你输入.
- **项目**: Python 项目可以导入项目中的模块与纯 Python 包, 不需要联网安装.

### 在脚本中使用

导入 `autojs6` 包即可调用 AutoJs6 的功能:

```python
import autojs6
from autojs6 import app, clip, dialogs

print("AutoJs6 " + app.snapshot()["versionName"])
name = dialogs.prompt("Your name?", default="AutoJs6")
clip.set("Hello, " + str(name))
autojs6.toast("Copied to the clipboard")
```

本次运行无法使用某项功能时 (例如无障碍服务未开启), 调用会抛出 `CapabilityUnavailableError`:

```python
from autojs6 import automator, CapabilityUnavailableError

try:
    automator.back()
except CapabilityUnavailableError as error:
    print("accessibility is not available:", error)
```

- `autojs6` 包只在由本插件执行的脚本中可用; 每次运行最多调用 AutoJs6 功能 1024 次.
- 对话框与 `input()` 只在前台运行时可用; 定时任务等后台启动不会弹出界面.
- 单次运行默认最长 5 分钟. 不支持 pip 在线安装, 也不保证第三方原生库可用; 不提供界面 (UI) 脚本, 调试器与 REPL.

### 运行要求

- Android 7.0 或更高版本, AutoJs6 6.8.0 或更高版本.
- 只支持 64 位设备 (arm64-v8a 与 x86_64).
- AutoJs6 与本插件须使用相同的签名.
- 本插件申请网络权限, 供脚本通过标准库联网; Android 17 及以上还需要允许它访问附近的设备 (本地网络).

### 常见问题

**运行时提示 `PYTHON_RUNTIME_PLUGIN_DISABLED` 或 `PYTHON_RUNTIME_PROVIDER_UNTRUSTED`**

前者表示本插件在插件中心被关闭 (Android 17 及以上未允许访问附近设备时也会如此), 请重新启用; 后者表示本插件与 AutoJs6 的签名不同, 请确认两者来自同一发布来源.

**调用时抛出 `CapabilityUnavailableError`**

本次运行无法使用该功能, 例如点击与控件选择器需要开启 AutoJs6 的无障碍服务, OCR 需要可用的 OCR 引擎. 开启对应的服务或功能后再次运行即可.

**对话框或 `input()` 提示 `INTERACTIVE_NOT_ALLOWED`**

脚本是在后台启动的 (例如定时任务), 后台运行不能弹出界面. 需要交互的脚本请在 AutoJs6 中直接运行.

**运行时提示 `PYTHON_RUNTIME_EXECUTION_TIMEOUT`**

本次运行超过了时限 (默认 5 分钟). 请缩短单次运行的耗时, 例如把大任务分成多次运行.

`autojs6` 包的全部函数见 [AutoJs6 文档 > Python 运行时 (Python Runtime)](https://supermonster003.github.io/AutoJs6-Documentation/#/pythonRuntime), 其他信息见 [项目主页](https://github.com/SuperMonster003/AutoJs6-Plugin-Python-Runtime).
