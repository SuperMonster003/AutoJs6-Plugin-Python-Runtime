******

### 변경 이력

******

# v0.5.6

###### 2026/12/03

* `개선` 플러그인 센터에 사용 설명을 추가함 (시작하기, 주요 기능, 스크립트에서 사용하기, 요구 사항, 자주 묻는 질문의 다섯 부분)
* `개선` autojs6.com으로 연결되던 링크를 GitHub 주소로 변경함 (해당 도메인은 2027년 3월에 만료됨)

# v0.5.5

###### 2026/10/05

* `개선` 플러그인 센터 아이콘에 Icon Studio에서 조정한 크기, 위치, 밝은 이미지와 어두운 이미지 및 원형 배경을 적용하고 재생성 가능한 원본과 매개변수를 유지
* `개선` Android 앱 정보 아이콘에 Icon Studio의 그림과 밝은 배경 및 어두운 배경을 사용하고 플러그인 센터의 투명 그림과 기존 런처 옵션을 유지

# v0.5.4

###### 2026/09/19

* `안내` 0.5.4 안정 버전 소스 후보. 최종 기기 검증과 공개는 과거 beta 결과와 별도로 진행합니다
* `수정` 공유 빌드 플러그인 1.8.3을 통해 AGP 9.1의 SDK XML v4 파싱 경고 및 JVM 단위 테스트 조립 작업에서 APK 네이티브 라이브러리 정렬 검사가 잘못 실행되는 문제 해결
* `개선` Android 17 로컬 네트워크 권한 요청을 플러그인 센터의 활성화 흐름과 설정으로 통합하고 런처 권한 페이지 제거; 권한이 없으면 비활성 상태를 유지하고 자동 시작을 조용히 건너뜀
* `개선` Android 17 (SDK 37) 대응 및 플러그인별 로컬 네트워크 권한 설정과 복구 안내 제공

# v0.5.3

###### 2026/09/15

* `개선` compileSdk 를 37 (Android 17) 로 올리며, targetSdk 는 대상 버전에 의존하는 동작을 검증할 때까지 36 으로 유지

# v0.5.2

###### 2026/09/13

* `안내` 0.5.2 안정 버전 소스 후보. 최종 기기 검증과 공개는 과거 beta 결과와 별도로 진행합니다
* `수정` 파일 설명자 및 심볼릭 링크 보호를 유지하면서 Android 7 출력 파일 읽기 호환성 수정
* `수정` 설치된 APK에 실제 포함된 네이티브 ABI만 보고
* `수정` 빌드 환경 언어와 관계없이 플러그인 메타데이터의 빌드 날짜를 영어로 통일

# v0.5.1

###### 2026/09/13

* `안내` 0.5.1 안정 버전 소스 후보. 최종 기기 검증과 공개는 과거 beta 결과와 별도로 진행합니다
* `수정` clean 후 Chaquopy가 생성한 ProGuard 규칙 파일이 없어 Release 빌드가 실패하는 문제
* `개선` 64비트 네이티브 라이브러리의 16 KB 페이지 정렬을 빌드 시 검증, manifest 계약 검사 및 JSON 보고서 지원
* `개선` 호스트 활성화, 메타데이터, 다국어 문서 및 서명된 APK 수집을 공통 규칙에 맞게 정리

# v0.5.0

###### 2026/08/25

* `안내` 0.5.0 누적 안정 소스 후보입니다. 정확한 SM003 서명 beta 후보가 Android 10개 항목을 통과했으며 안정 APK, tag 또는 publication 완료를 아직 선언하지 않습니다
* `추가` M6는 M1-M5 기능과 재사용 가능한 2/3/4 테스트 자료를 통합하고 경량 alpha → beta → stable 후보 및 배포 경계를 고정합니다
* `개선` QV710AF65F에서 추출한 0.5.0-beta.1 arm64 APK가 공식 후보와 바이트 단위로 일치했고 두 번째 전체 10개 실행이 10/10 PASS였습니다

# v0.5.0-beta.1

###### 2026/08/25

* `안내` 0.5.0-beta.1 기능 동결 소스 후보입니다. 정확한 SM003 서명 alpha 후보가 Android 10개 항목을 통과했으며 beta APK, 안정 버전 또는 publication 완료를 아직 선언하지 않습니다
* `추가` M6에 재사용 가능한 2/3/4 테스트 프로젝트와 독립 artifact 검증기를 추가해 import, stdin/대화형 입력 및 구조화 결과를 반복 검수할 수 있게 했습니다
* `개선` QV710AF65F에서 추출한 0.5.0-alpha.6 arm64 APK가 공식 후보와 바이트 단위로 일치했고 전체 10개 체크리스트가 10/10 PASS였습니다

# v0.5.0-alpha.6

###### 2026/08/25

* `안내` 여섯 번째 current-tree alpha 후보; OnePlus OPD2413 및 유사 OEM의 첫 Plugin 활성화를 위한 AutoJs6 WakeActivity 계약을 추가하며 production signed candidate, beta 또는 publication 완료를 주장하지 않음
* `수정` `org.autojs.plugin.WAKE_ACTIVITY`와 `org.autojs.plugin.action.WAKE`를 선언하고 signature permission으로 보호되며 즉시 종료되는 NoDisplay Activity를 제공; Plugin Center의 `ACTIVATE`가 `stopped/notLaunched`를 해제하고 활성화를 자동 재시도하도록 함
* `개선` `afca7b14c` debug Host와 동일 signer의 진단 Plugin으로 원래 실패를 재현·복구하고 startup probe가 `277 ms`에 구조화 결과를 반환함; signer 불일치는 별도로 `PYTHON_RUNTIME_PROVIDER_UNTRUSTED`로 fail closed됨을 확인

# v0.5.0-alpha.5

###### 2026/08/25

* `안내` 다섯 번째 current-tree alpha 후보; 정확한 clean `afca7b14c`에서 Host API release AAR 3개를 다시 빌드해 payload 바이트가 동일함을 확인하고 provenance lock을 해당 소스로 갱신; signed APK, Android 10개 smoke, beta 또는 publication 완료를 선언하지 않음
* `개선` 격리된 worktree에서 Host `verifyPythonReleaseApiDistributionGate`를 실행하고 `dirty=false`로 AutoJs6 6.8.0/versionCode 5276, protocol 1.6, source fingerprint 및 distribution manifest SHA-256을 고정

# v0.5.0-alpha.4

###### 2026/08/25

* `안내` 네 번째 current-tree alpha 후보입니다. M6는 미공개 0.2/0.3/0.4 waypoint를 하나의 누적 0.5.0 train으로 통합하며 beta, stable release, signing, publication을 주장하지 않습니다
* `추가` `tools/verify-m6-candidate.py`에 명시적 `--source-only`/`--full` profile을 추가하여 clean Git, version, Changelog, generated document, AAR lock과 portable test, R2 static gate, offline debug build를 검사합니다
* `개선` 10개 Android smoke checklist와 alpha → beta → 0.5.0 promotion 순서를 고정합니다. local gate는 ADB, signing, tag, push, publication을 수행하지 않습니다

# v0.5.0-alpha.3

###### 2026/08/24

* `안내` 세 번째 M5 current-tree alpha 후보입니다. QV710AF65F에서 long-running 및 Host FIFO focused Android smoke가 통과했고 startup 측정으로 process retention을 범위에서 제외하지만 publication 또는 release 완료를 주장하지 않습니다
* `개선` 5회의 fresh-process launch가 441/447/429/427/428 ms이고 서로 다른 Plugin PID 5개를 확인했습니다. 전체 sample median은 429 ms, 첫 실행 제외 median은 428.5 ms, 최댓값은 447 ms입니다
* `개선` 1000 ms threshold 아래에서 process-prewarm 평가를 종료합니다. keep-process option을 추가하지 않고 per-execution process retirement 및 state-isolation/cancellation semantics를 유지합니다

# v0.5.0-alpha.2

###### 2026/08/24

* `안내` 두 번째 M5 current-tree alpha 후보입니다. Host FIFO 및 offline JVM/portable gate는 통과했지만 Android concurrency smoke, true parallel CPython, prewarm, publication, release 완료를 주장하지 않습니다
* `추가` Provider discovery 전에 active owner 1개와 최대 32 waiter의 공정한 Host FIFO로 동시 Python launch를 접수합니다. queued Stop은 interrupt 가능하며 Plugin binding, request timeout 소모, long-task 알림 선행 생성을 하지 않습니다
* `개선` dispatch된 session close 뒤 Provider binding을 최대 3초 유지하여 process generation retirement를 확인한 후 FIFO handoff합니다. protocol 1.6, 세 AAR, Plugin single-session/no-provider-queue 경계는 그대로입니다

# v0.5.0-alpha.1

###### 2026/08/24

* `안내` 첫 M5 current-tree alpha 후보입니다. 프로토콜 1.6 foreground long-running source와 offline Host/Plugin JVM 및 portable gate는 통과했지만 M5 Android smoke는 실행하지 않았으며 publication, concurrency, process prewarm을 주장하지 않습니다
* `추가` project 단위 `executionMode=long-running`을 추가하여 실행 deadline을 없애고 Host `specialUse` foreground service, 지속 알림 및 Stop action이 lifetime을 소유합니다. schedule, background/Intent 및 developer launch는 downgrade 없이 거부됩니다
* `개선` Provider가 15 s마다 순서 있는 heartbeat를 보내고 Host가 start 2 min, heartbeat 45 s 및 독립 foreground-service lease를 강제합니다. liveness loss와 Stop은 process-restart cancellation으로 fail closed하며 bounded protocol 1.0-1.5는 호환됩니다

# v0.4.0-alpha.9

###### 2026/08/24

* `안내` 아홉 번째 current-tree alpha 후보입니다. M4 Path C native package 평가를 `NOT_ADMITTED`로 완료하고 내장 runtime을 `stdlib-only`로 유지하며 Pillow, NumPy, OpenCV 또는 전이 native payload를 추가하지 않고 새로운 device acceptance도 주장하지 않습니다
* `개선` ADR 0004는 `--no-index --find-links` dual ABI offline debug build를 기록합니다. Pillow 11.0.0은 각 APK에 2,054,483 bytes, NumPy 1.26.2는 21,931,164 bytes를 추가하며 여섯 출력 모두 `zipalign -c -P 16 4`를 통과합니다
* `개선` NDK 29 전체 closure ELF 감사는 양 ABI의 FreeType `0x1000`과 x86_64의 OpenBLAS/libgfortran `0x1000`을 거부합니다. OpenCV에는 공식 `cp313` Android wheel이 없으며 재개에는 재현 가능한 NDK r28+ wheel과 16 KiB public-engine acceptance가 필요합니다

# v0.4.0-alpha.8

###### 2026/08/24

* `안내` 여덟 번째 current-tree alpha 후보입니다. M4 Path B build-time package 평가를 `NOT_ADMITTED`로 완료하고 내장 runtime을 `stdlib-only`로 유지하며 `requests`를 포함한 후보 의존성을 추가하지 않고 새로운 device acceptance도 주장하지 않습니다
* `개선` ADR 0003은 stdlib-only debug APK 기준을 arm64-v8a 23,709,688 bytes, x86_64 23,726,048 bytes, universal 34,622,039 bytes로 기록합니다. 감사된 offline wheelhouse 없이 거짓 size delta를 보고하지 않으며 향후 채택에는 Gradle `--offline`, `--no-index`, `--require-hashes`, license/hash lock, 세 APK size delta와 dual ABI public-engine acceptance를 요구합니다

# v0.4.0-alpha.7

###### 2026/08/24

* `안내` 일곱 번째 M3 자동화 current-tree alpha 후보이며 실제 Settings 전체 워크플로가 API 37 에뮬레이터에서 통과했습니다. 게시, M4 경로 B/C 및 전체 기기 매트릭스는 이 선언 범위 밖입니다
* `추가` `app.launch`, `selector.find`, `selector.click`, `images.capture_screen`을 사용하고 PNG 구조와 대상 컨트롤 포함 관계를 엄격히 검증하는 실제 Settings 유한 워크플로 `m3_complete_automation` 추가
* `수정` Python 직렬화 전에 `right < left` 또는 `bottom < top` 접근성 경계를 앵커를 유지하는 zero-area 축으로 정규화하고 정확한 selector 쿼리로 무관한 트리 노드를 격리
* `개선` 내보낸 `RunIntentActivity` 공개 프로젝트 경로를 API 37 에뮬레이터에서 통과시키고 1080x2424 PNG와 SHA-256 검증 아티팩트를 확인한 뒤 접근성을 0/null로 복원하고 정확한 테스트 staging을 모두 제거

# v0.4.0-alpha.6

###### 2026/08/24

* `안내` 여섯 번째 M3 automation current-tree alpha candidate입니다. 설정된 Host OCR recognition은 eligible service가 있는 API 37 emulator에서 통과했고 API 31 physical device에서는 accessibility service를 변경하지 않고 fail-closed했습니다. 더 풍부한 OCR, publication 및 전체 device matrix는 이 claim에 포함하지 않습니다
* `추가` 제한된 PNG/JPEG bytes를 받아 설정된 Host OCR engine의 ordered immutable text-line tuple을 반환하는 `autojs6.ocr.recognize(image)` 추가
* `개선` 1 MiB PNG/JPEG upload, 24 KiB raw chunk 및 SHA-256 verification을 재사용하고 enabled/authorized/compatible Host OCR service만 선택합니다. 결과를 256줄, 줄당 4 KiB strict UTF-8, 합계 48 KiB로 제한하고 buffer를 항상 release/zeroize하며 `OCR_UNAVAILABLE` 또는 `OCR_FAILED`를 안정적으로 보고합니다

# v0.4.0-alpha.5

###### 2026/08/24

* `안내` 현재 tree의 다섯 번째 M3 automation alpha candidate입니다. 제한된 template matching은 accessibility가 활성화된 API 37 emulator에서 통과했고 API 31 실제 기기에서는 accessibility service를 바꾸지 않고 fail-closed했습니다. OCR, 공개 및 전체 device matrix는 이 주장에 포함하지 않습니다
* `추가` PNG/JPEG bytes, 선택적 제한 region, 왼쪽 위 좌표 또는 `None` 결과를 위한 `autojs6.images.find_image(template, *, region=None, threshold=0)` 추가
* `개선` 실행당 최대 1 MiB template 하나를 24 KiB raw chunk와 SHA-256 검증으로 업로드하고 변당 최대 2048 pixel로 decode하며 `autojs6-python-image-match-v1` 아래 deterministic row-major로 스캔합니다. 완전 불투명 pixel만 참여하고 나머지는 wildcard이며 OpenCV가 필요 없고 항상 release 후 buffer를 0으로 지우며 Android 333 ms screenshot throttle만 제한된 350 ms 대기 후 retry합니다

# v0.4.0-alpha.4

###### 2026/08/24

* `안내` 현재 tree의 네 번째 M3 automation alpha candidate; 제한된 screen color search는 accessibility가 활성화된 API 37 emulator에서 통과하고 API 31 실제 기기에서는 기존 service를 변경하지 않고 fail-closed 통과; template image matching, OCR, 공개 및 전체 device matrix는 범위 밖
* `추가` 엄격한 RGB integer 또는 `#RRGGBB` text, 선택적 제한 region, 좌표 또는 `None` 결과를 제공하는 `autojs6.images.find_color(color, *, region=None, threshold=0)` 추가
* `개선` 호출마다 새 Android 11+ accessibility screenshot 한 장을 캡처하고 0..255 채널별 threshold로 deterministic row-major 순서로 스캔하며 정확한 `autojs6-python-color-match-v1`을 검증하고 image byte나 handle을 Python으로 전송하지 않음

# v0.4.0-alpha.3

###### 2026/08/24

* `안내` 현재 tree의 세 번째 M3 automation alpha candidate입니다. 제한된 Android 11+ screen-capture 전체 경로는 accessibility service를 활성화한 API 37 emulator에서 focused acceptance를 통과했고, fail-closed는 기존 accessibility service를 변경하지 않고 API 31 physical device에서 통과했습니다; image/color matching, OCR, publication 및 전체 device matrix는 이 선언에 포함하지 않습니다
* `추가` 검증된 PNG/JPEG encoded bytes를 반환하거나 execution output artifact를 atomic하게 기록하고 게시하는 `autojs6.images.capture_screen`을 추가
* `개선` 실행당 최대 1 capture를 보존하고 32 KiB raw chunk로 전송하며 encoded data를 4 MiB로 제한합니다. Python은 order, EOF, SHA-256 및 format signature를 검증하고 항상 release하며 Host는 replacement/release/terminal에서 zero 처리하고 service 활성화나 설정 열기 없이 안정 오류를 반환합니다

# v0.4.0-alpha.2

###### 2026/08/24

* `안내` 현재 tree의 두 번째 M3 automation alpha candidate입니다. 제한된 selector/UI tree 전체 경로는 accessibility service를 활성화한 API 37 emulator에서 focused acceptance를 통과했고, fail-closed는 기존 accessibility service를 변경하지 않고 API 31 physical device에서 통과했습니다; screenshot, OCR, publication 및 전체 device matrix는 이 선언에 포함하지 않습니다
* `추가` 분리된 accessibility tree data, AND 조합 first-match query 및 불투명한 execution-local node reference를 통한 명시적 action을 제공하는 live `autojs6.selector.snapshot/find/click/set_text` API 추가
* `개선` Snapshot node, depth, payload, node text, selector scan size, query/set text 및 retained node를 제한; 불완전 scan은 `SELECTOR_SCAN_LIMIT_EXCEEDED`, stale reference는 `STALE_NODE`, accessibility 사용 불가는 설정을 열지 않고 `CapabilityUnavailableError`로 보고

# v0.4.0-alpha.1

###### 2026/08/23

* `안내` 첫 M3 automation current-tree alpha candidate. 제한된 좌표/global action은 accessibility를 활성화한 API 37 emulator의 focused acceptance를 통과했고 API 31 physical device는 기존 accessibility service를 변경하지 않고 fail-closed를 통과했습니다. selector/UI tree, screenshot, OCR, publication 및 전체 device matrix는 범위에 포함하지 않습니다
* `추가` Host accessibility를 통한 live `autojs6.automator.click/long_click/press/swipe/back/home` API를 추가하고 실제 dispatch 결과를 boolean으로 반환
* `개선` 좌표는 0부터 1000000까지 bool이 아닌 엄격한 정수, press/swipe duration은 1부터 4000 ms로 제한. Host accessibility를 사용할 수 없으면 설정을 열지 않고 `CapabilityUnavailableError`를 발생

# v0.3.0-alpha.6

###### 2026/08/23

* `안내` 첫 M4 current-tree alpha candidate. Project-local pure-Python dependency path가 두 device의 focused acceptance를 통과했으며 이후 M3/M4 batch, publication 및 전체 device matrix는 이 claim의 범위에 포함되지 않습니다
* `추가` 승인된 project root의 project-local pure-Python package와 `.dist-info` metadata를 지원하고 version이 고정된 재현 가능한 `requests` example을 제공하며 runtime installer는 추가하지 않음
* `개선` Workspace 제한을 압축 후 64 MiB, file entry 8192개, 추출 후 128 MiB로 확대하고 dispatch 전에 snapshot의 실제 3차원 요구량을 Provider capability와 대조. Missing import는 online pip 또는 engine fallback 없이 `ModuleNotFoundError`로 유지

# v0.3.0-alpha.5

###### 2026/08/23

* `안내` 다섯 번째 M3 current-tree alpha candidate입니다. 두 번째 batch의 제한된 Host engines가 두 device의 focused acceptance를 통과했지만 이후 capability, 공개 배포 및 전체 device matrix는 포함하지 않습니다
* `추가` 경로 없는 현재 engine metadata, 비 Python Host child script 비동기 실행 및 결정적 self-stop을 제공하는 live `autojs6.engines.current/run/stop_self` API 추가
* `개선` child 경로는 실행 root 상대 정규화 형식만 허용하고 실행당 성공 실행은 최대 16회; 중첩 Python은 `NESTED_PYTHON_NOT_ALLOWED`, `stop_self`는 provider process restart로 취소

# v0.3.0-alpha.4

###### 2026/08/23

* `안내` 네 번째 M3 current-tree alpha candidate입니다. Foreground Host dialogs가 두 device의 focused acceptance를 통과했지만 engines, 이후 capability, 공개 배포 및 전체 device matrix는 포함하지 않습니다
* `추가` foreground 전용 `autojs6.dialogs.alert/confirm/prompt/select` API를 추가하고 acknowledgement, boolean, nullable text 및 0-based nullable index 결과를 제공합니다
* `개선` dialog title, content, reply 및 item을 제한하고 Host 소유 dialog를 한 번에 하나씩 직렬화하며 background 실행은 UI를 열지 않고 안정된 `INTERACTIVE_NOT_ALLOWED`로 거부합니다

# v0.3.0-alpha.3

###### 2026/08/23

* `안내` 세 번째 M3 current-tree alpha candidate입니다. 두 번째 batch의 제한된 Host files가 두 device의 focused acceptance를 통과했지만 dialogs, engines, 이후 capability, 공개 배포 및 전체 device matrix는 포함하지 않습니다
* `추가` 현재 project root 또는 standalone script directory 안에서 제한된 UTF-8 text access를 제공하는 live `autojs6.files.read_text/write_text/exists/is_file/is_dir/list` API 추가
* `개선` 안전하지 않거나 root를 벗어나는 path를 거부하고 text와 direct listing을 제한하며 안정된 file error를 반환하고 live Host root와 고정된 Plugin workspace snapshot을 명확히 분리

# v0.3.0-alpha.2

###### 2026/08/23

* `안내` 두 번째 M3 current-tree alpha candidate입니다. 첫 저위험 Host capability 전체를 구현했지만 이후 batch, 공개 배포 및 전체 device matrix는 이 선언에 포함하지 않습니다
* `추가` live `autojs6.device.info()` 배터리/화면/밝기/볼륨 데이터, `autojs6.console.log/warn/error` Host console 레벨 및 `autojs6.notice` 알림 추가
* `개선` device 결과 schema를 엄격히 검증하고 알림 권한 부족을 설정 화면이나 기기 권한 변경 없이 안정된 `PERMISSION_DENIED`로 반환

# v0.3.0-alpha.1

###### 2026/08/23

* `안내` 첫 M3 current-tree alpha candidate입니다. 프로토콜 1.5와 저위험 Host capability subset은 구현했지만 이후 capability, 배포 및 전체 device matrix는 이 선언에 포함하지 않습니다
* `추가` request UUID, plugin UID, 단조 call ID, 1024회 quota, 64 KiB message 및 5초 Host dispatch 상한에 묶인 pure-data JSON 프로토콜 1.5 execution-scoped Host capability broker 추가
* `추가` live Host API `autojs6.toast`, `autojs6.clip.get/set`, `autojs6.app.launch/launch_app/open_url` 추가
* `개선` terminal, cancel, Binder death 및 cleanup 경로에서 broker를 일관되게 폐기하고 unavailable capability와 Host/protocol error를 안정된 Python error로 변환

# v0.2.0-alpha.1

###### 2026/08/13

* `안내` 0.1 이후 U1 current-tree alpha candidate. U1-R2 module entry, live output, foreground 내장 input, 명시적 structured JSON 및 제한 output artifact는 E2까지만 완료되었습니다. background 실행과 직접 sys.stdin은 비대화형으로 유지되고 R2 E3는 아직 열려 있으며 current-tree 결과는 device matrix/release/public 증거가 아닙니다
* `추가` 최대 1 MiB의 유한한 사전 제공 stdin snapshot을 추가하여 `input()`과 `sys.stdin`에 결정적 입력과 EOF 제공
* `추가` workspace module, 중첩 entry의 sibling/root module 및 package-relative import를 지원하도록 project import semantics 완성
* `추가` 프로토콜 1.2의 명시적 `entryMode=file|module`을 추가하고 module 실행은 `runpy`로 올바른 `__package__`, `__spec__`, project root의 `sys.path[0]` 및 relative import를 사용하며 file mode는 변경하지 않음
* `추가` 프로토콜 1.3에서 유한 snapshot EOF 뒤 foreground 전용 제한 prompt/reply를 추가해 내장 `input()`은 표시 입력, `getpass.getpass()`는 숨김 입력을 사용하고, background 실행은 입력 UI를 열지 않으며 직접 `sys.stdin`은 유한하게 유지
* `추가` 프로토콜 1.4에서 명시적 엄격 JSON 결과와 선택적 output artifact를 추가하고 count, normalized path, file/aggregate size, exact PFD reference 및 SHA-256을 제한하며 stdout에서 결과를 추론하지 않음
* `수정` 실행 전에 source를 strict UTF-8로 decode하여 비 UTF-8 encoding cookie가 contract를 우회하지 못하도록 수정
* `개선` 신뢰된 스크립트가 표준 라이브러리 네트워크 클라이언트를 직접 사용하도록 `INTERNET` 권한을 부여하되 online pip와 자동 코드 다운로드는 계속 비활성화
* `개선` Provider 실행 상한을 30분, 제한 출력 상한을 16 MiB / 16384 chunks로 확대
* `개선` 제한된 stdout/stderr chunk와 credit backpressure를 스크립트 실행 중으로 이동해 terminal 전의 순서 있는 부분 출력을 보존하고 이후 출력을 금지
* `개선` 실행마다 독립 `__main__`을 사용하고 stdin/stdout/stderr, argv, cwd, `sys.path`, module 및 importer cache 상태 복원
* `개선` open 후 start되지 않은 session에 5초 lease를 적용하고 만료 시 input, descriptor 및 단일 session slot 해제
* `개선` Host 측 discovery에만 의존하지 않고 Provider Binder 경계에서 최소 Host versionCode 5275 강제

# v0.1.0

###### 2026/08/12

* `안내` 0.1.0은 stable Plugin source identity와 exact Host 6.8.0/5275 lock을 고정합니다
* `추가` AutoJs6 6.8.0 / versionCode 5275와 함께 사용하는 Python 프로토콜 1.0-1.1, 제한된 project workspace 및 읽기 전용 app/device/execution/project snapshot
* `추가` 호스트 재시작 없는 hot-plug: install 또는 재활성화 후 다음 새 실행이 ID를 다시 검색하고 pin하며 없거나 비활성 상태면 fallback하지 않습니다
* `추가` 실행 중 Binder death는 replay 없이 현재 실행을 종료하고 이후 새 실행이 provider를 다시 검색합니다
* `개선` Chaquopy를 trusted-local, non-sandbox runtime으로 고정. 장기 signer는 SM003이며 runtime/security/release owner는 SuperMonster003
* `의존성` Chaquopy 17.0.0과 CPython 3.13.9를 lock. stable APK는 final source identity에 결속되고 exact artifact로 검증됩니다

# v0.1.0-alpha.1

###### 2026/08/09

* `안내` R2 개념 증명 소스. Gradle, APK, Binder 및 기기 승인은 미실행
* `추가` 전용 프로세스, 활성 세션 하나, provider 큐 없음으로 구성한 독립 Python V1 provider scaffold
* `추가` 단일 소스 `__main__` 실행, 제한된 stdout/stderr, 구조화 예외 및 프로세스 재시작 취소
* `추가` 고정 순서로 10개 언어 README와 앱 내 변경 이력 생성
* `의존성` Chaquopy 17.0.0 및 Python 3.13 사전 선택. 패키지 버전과 의존성 hash는 빌드 검증 필요
