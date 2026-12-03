Python Runtime은 AutoJs6가 Python 스크립트를 실행하게 합니다. AutoJs6에서 `.py` 파일을 실행하면 이 플러그인이 자체 프로세스에서 CPython 3.13.9로 실행합니다. 스크립트는 Python 표준 라이브러리를 쓸 수 있고, `autojs6` 패키지를 통해 toast, 클립보드, 대화상자, 파일, 스크린샷, 색상과 이미지 찾기, OCR, UI 선택자, 탭과 스와이프 등 AutoJs6 기능을 호출할 수 있습니다.

### 시작하기

1. AutoJs6 플러그인 센터에서 이 플러그인을 활성화합니다. Android 17 이상에서는 활성화할 때 주변 기기 접근 권한을 요청하니 허용하세요. 허용하지 않으면 이 플러그인은 꺼진 상태로 남습니다.
2. AutoJs6에서 `.py`로 끝나는 파일을 새로 만들고 Python 코드를 작성합니다. 예시는 아래를 참고하세요.
3. 평소처럼 파일을 실행합니다. `print`의 출력은 AutoJs6 콘솔에 실시간으로 표시됩니다.

### 주요 기능

- **표준 CPython**: CPython 3.13.9와 전체 표준 라이브러리를 쓰며, 스크립트는 표준 라이브러리로 네트워크에 접속할 수 있습니다.
- **별도 프로세스**: 스크립트는 이 플러그인의 프로세스에서 실행되므로 오류가 나도 AutoJs6에 영향을 주지 않습니다.
- **AutoJs6 기능**: `autojs6` 패키지는 toast, 클립보드, 대화상자, 파일 읽기와 쓰기, 앱 실행, 스크린샷, 색상과 이미지 찾기, OCR, UI 선택자, 탭, 스와이프 등을 제공합니다.
- **대화형 입력**: 포그라운드에서 실행할 때 `input()`과 `getpass.getpass()`는 입력 상자를 띄웁니다.
- **프로젝트**: Python 프로젝트는 프로젝트 안의 모듈과 순수 Python 패키지를 온라인 설치 없이 가져올 수 있습니다.

### 스크립트에서 사용하기

`autojs6` 패키지를 가져오면 AutoJs6 기능을 호출할 수 있습니다:

```python
import autojs6
from autojs6 import app, clip, dialogs

print("AutoJs6 " + app.snapshot()["versionName"])
name = dialogs.prompt("Your name?", default="AutoJs6")
clip.set("Hello, " + str(name))
autojs6.toast("Copied to the clipboard")
```

이번 실행에서 쓸 수 없는 기능을 호출하면 (예: 접근성 서비스가 꺼져 있을 때) `CapabilityUnavailableError`가 발생합니다:

```python
from autojs6 import automator, CapabilityUnavailableError

try:
    automator.back()
except CapabilityUnavailableError as error:
    print("accessibility is not available:", error)
```

- `autojs6` 패키지는 이 플러그인이 실행하는 스크립트에서만 쓸 수 있으며, 한 번의 실행에서 AutoJs6 기능을 최대 1024번 호출할 수 있습니다.
- 대화상자와 `input()`은 포그라운드에서 실행할 때만 쓸 수 있습니다. 예약 작업 등 백그라운드 시작에서는 UI가 표시되지 않습니다.
- 한 번의 실행은 기본적으로 최대 5분입니다. pip 온라인 설치는 지원하지 않으며 서드파티 네이티브 라이브러리의 동작도 보장하지 않습니다. UI 스크립트, 디버거, REPL은 제공하지 않습니다.

### 요구 사항

- Android 7.0 이상, AutoJs6 6.8.0 이상.
- 64비트 기기 (arm64-v8a와 x86_64) 만 지원합니다.
- AutoJs6와 이 플러그인은 같은 서명을 사용해야 합니다.
- 이 플러그인은 스크립트가 표준 라이브러리로 네트워크에 접속할 수 있도록 네트워크 권한을 요청합니다. Android 17 이상에서는 주변 기기 (로컬 네트워크) 접근 권한도 필요합니다.

### 자주 묻는 질문

**실행 시 `PYTHON_RUNTIME_PLUGIN_DISABLED` 또는 `PYTHON_RUNTIME_PROVIDER_UNTRUSTED`가 표시되는 경우**

앞의 것은 이 플러그인이 플러그인 센터에서 꺼져 있다는 뜻이므로 (Android 17 이상에서 주변 기기 접근을 허용하지 않았을 때도 마찬가지입니다) 다시 활성화하세요. 뒤의 것은 이 플러그인과 AutoJs6의 서명이 다르다는 뜻이므로 둘이 같은 배포처에서 받은 것인지 확인하세요.

**호출 시 `CapabilityUnavailableError`가 발생하는 경우**

이번 실행에서는 그 기능을 쓸 수 없습니다. 예를 들어 탭과 UI 선택자에는 AutoJs6 접근성 서비스가, OCR에는 사용할 수 있는 OCR 엔진이 필요합니다. 해당 서비스나 기능을 켠 뒤 다시 실행하세요.

**대화상자나 `input()`에서 `INTERACTIVE_NOT_ALLOWED`가 표시되는 경우**

스크립트가 백그라운드에서 시작되었습니다 (예: 예약 작업). 백그라운드 실행에서는 UI를 띄울 수 없으니 상호작용이 필요한 스크립트는 AutoJs6에서 직접 실행하세요.

**실행 시 `PYTHON_RUNTIME_EXECUTION_TIMEOUT`이 표시되는 경우**

실행이 제한 시간 (기본 5분) 을 넘었습니다. 큰 작업을 여러 번의 실행으로 나누는 등 한 번의 실행 시간을 줄이세요.

`autojs6` 패키지의 모든 함수는 [AutoJs6 문서 > Python Runtime](https://supermonster003.github.io/AutoJs6-Documentation/#/pythonRuntime)에서, 그 밖의 정보는 [프로젝트 페이지](https://github.com/SuperMonster003/AutoJs6-Plugin-Python-Runtime)에서 확인하세요.
