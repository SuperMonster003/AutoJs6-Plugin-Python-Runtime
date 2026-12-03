******

### 更新履歴

******

# v0.5.6

###### 2026/12/04

* `改善` プラグインセンターに使い方の説明を追加 (はじめに, 主な機能, スクリプトでの使い方, 動作要件, よくある質問の 5 部構成)
* `改善` autojs6.com へのリンクを GitHub 上のアドレスに変更 (このドメインは 2027 年 3 月で期限切れ)

# v0.5.5

###### 2026/10/05

* `改善` プラグインセンターのアイコンに Icon Studio で調整したサイズ, 位置, 明暗の図稿と円形背景を適用し, 再生成可能な原稿とパラメーターを保持
* `改善` Android のアプリ情報アイコンに Icon Studio と共通の図案と明暗の背景色を使用し, プラグインセンターの透明な図案と既存のランチャー設定を維持

# v0.5.4

###### 2026/09/19

* `注記` 0.5.4 安定版ソース候補. 最終候補の端末検証と公開は過去の beta 結果とは別に扱います
* `修正` 共有ビルドプラグイン 1.8.3 により, AGP 9.1 での SDK XML v4 解析警告と, JVM 単体テストの組み立て時に APK ネイティブライブラリのアラインメント検証が誤って実行される問題
* `改善` Android 17 のローカルネットワーク認可をプラグインセンターの有効化操作と設定に統一し, ランチャーの認可ページを削除; 未許可時は無効のまま自動起動を通知せずにスキップ
* `改善` Android 17 (SDK 37) に対応し, プラグイン独立のローカルネットワーク権限設定と復旧案内を提供

# v0.5.3

###### 2026/09/15

* `改善` compileSdk を 37 (Android 17) に引き上げ, targetSdk はターゲット依存の動作を検証するまで 36 のまま

# v0.5.2

###### 2026/09/13

* `注記` 0.5.2 安定版ソース候補. 最終候補の端末検証と公開は過去の beta 結果とは別に扱います
* `修正` ファイル記述子とシンボリックリンクの保護を維持して Android 7 の出力ファイル読み取りを修正
* `修正` インストール済み APK に含まれるネイティブ ABI のみを報告
* `修正` ビルド環境の言語にかかわらずプラグインのビルド日付を英語に統一

# v0.5.1

###### 2026/09/13

* `注記` 0.5.1 安定版ソース候補. 最終候補の端末検証と公開は過去の beta 結果とは別に扱います
* `修正` clean 後に Chaquopy が生成する ProGuard ルールファイルが見つからず Release ビルドに失敗する問題
* `改善` 64 ビットのネイティブライブラリの 16 KB ページアラインメントをビルド時に検証, manifest 契約の検査と JSON レポートに対応
* `改善` ホストからの有効化, メタデータ, 多言語文書および署名済み APK の収集を共通規約に統一

# v0.5.0

###### 2026/08/25

* `注記` 0.5.0 は累積安定版のソース候補です。正確な SM003 署名 beta 候補は Android の 10 項目を通過しましたが、安定 APK、tag、publication の完了はまだ宣言しません
* `追加` M6 は M1-M5 の機能と再利用可能な 2/3/4 テスト材料を統合し、軽量な alpha → beta → stable 候補および公開境界を固定します
* `改善` QV710AF65F から回収した 0.5.0-beta.1 arm64 APK は正式候補とバイト単位で一致し、2 回目の完全な十項目実行は 10/10 PASS でした

# v0.5.0-beta.1

###### 2026/08/25

* `注記` 0.5.0-beta.1 は機能凍結済みのソース候補です。正確な SM003 署名 alpha 候補は Android の 10 項目を通過しましたが、beta APK、安定版、publication の完了はまだ宣言しません
* `追加` M6 に再利用可能な 2/3/4 テストプロジェクトと独立 artifact 検証を追加し、import、stdin/対話入力、構造化結果を反復可能に検収できるようにしました
* `改善` QV710AF65F から回収した 0.5.0-alpha.6 arm64 APK は正式候補とバイト単位で一致し、完全な十項目チェックは 10/10 PASS でした

# v0.5.0-alpha.6

###### 2026/08/25

* `注記` 6 番目の current-tree alpha candidate; OnePlus OPD2413 などの OEM で初回 Plugin 有効化に必要な AutoJs6 WakeActivity 契約を追加し, production signed candidate、beta、publication の完了は主張しない
* `修正` `org.autojs.plugin.WAKE_ACTIVITY` と `org.autojs.plugin.action.WAKE` を宣言し, signature permission で保護され直ちに終了する NoDisplay Activity を提供; Plugin Center の `ACTIVATE` が `stopped/notLaunched` を解除して有効化を自動再試行できるようにする
* `改善` `afca7b14c` debug Host と同じ signer の診断 Plugin で元の失敗を再現・復旧し, startup probe は `277 ms` で構造化結果を返した; signer 不一致は独立して `PYTHON_RUNTIME_PROVIDER_UNTRUSTED` として fail closed することも確認

# v0.5.0-alpha.5

###### 2026/08/25

* `注記` 5 番目の current-tree alpha 候補; 正確な clean `afca7b14c` から 3 件の Host API release AAR を再ビルドして payload のバイト一致を確認し, provenance lock をそのソースへ更新; signed APK、Android 10 項目 smoke、beta、publication の完了は宣言しない
* `改善` 分離 worktree で Host `verifyPythonReleaseApiDistributionGate` を実行し, `dirty=false` で AutoJs6 6.8.0/versionCode 5276、protocol 1.6、source fingerprint、distribution manifest SHA-256 を固定

# v0.5.0-alpha.4

###### 2026/08/25

* `注記` 4 番目の current-tree alpha candidate。M6 は未公開の 0.2/0.3/0.4 waypoint を 1 つの累積 0.5.0 train に統合し、beta、stable release、signing、publication は主張しません
* `追加` `tools/verify-m6-candidate.py` に明示的な `--source-only`/`--full` profile を追加し、clean Git、version、Changelog、generated document、AAR lock に加えて portable test、R2 static gate、offline debug build を検査します
* `改善` 10 項目の Android smoke checklist と alpha → beta → 0.5.0 promotion を固定します。local gate は ADB、signing、tag、push、publication を実行しません

# v0.5.0-alpha.3

###### 2026/08/24

* `注記` 3 番目の M5 current-tree alpha candidate。QV710AF65F で long-running と Host FIFO の focused Android smoke が通過し、startup 実測により process retention を対象外としましたが、publication や release は主張しません
* `改善` 5 回の fresh-process launch は 441/447/429/427/428 ms で、5 個の異なる Plugin PID を確認しました。全 sample の median は 429 ms、初回を除く median は 428.5 ms、最大値は 447 ms です
* `改善` 1000 ms threshold 未満のため process-prewarm 評価を終了し、keep-process option を追加せず、per-execution process retirement と state-isolation/cancellation semantics を維持します

# v0.5.0-alpha.2

###### 2026/08/24

* `注記` 2 番目の M5 current-tree alpha candidate。Host FIFO と offline JVM/portable gate は通過済みですが、Android concurrency smoke、true parallel CPython、prewarm、publication、release は主張しません
* `追加` Provider discovery 前に active owner 1 件と最大 32 waiter の公平な Host FIFO で同時 Python launch を受け付けます。queued Stop は interrupt 可能で、Plugin binding、request timeout 消費、long-task 通知の先行作成を行いません
* `改善` dispatch 済み session close 後に Provider binding を最大 3 秒保持し、process generation retirement を確認してから FIFO handoff します。protocol 1.6、3 AAR、Plugin single-session/no-provider-queue 境界は変更しません

# v0.5.0-alpha.1

###### 2026/08/24

* `注記` 最初の M5 current-tree alpha 候補です. protocol 1.6 foreground long-running source と offline Host/Plugin JVM・portable gate は成功しましたが, M5 Android smoke は未実行で publication、concurrency、process prewarm は主張しません
* `追加` project 単位の `executionMode=long-running` を追加し実行 deadline をなくします. Host `specialUse` foreground service、常駐 notification、Stop action が lifetime を所有し, schedule、background/Intent、developer launch は downgrade せず拒否します
* `改善` Provider は 15 s ごとに順序付き heartbeat を送信し, Host は start 2 min、heartbeat 45 s、独立 foreground-service lease を強制します. liveness loss と Stop は process-restart cancellation で fail closed し, bounded protocol 1.0-1.5 は互換のままです

# v0.4.0-alpha.9

###### 2026/08/24

* `注記` 9 番目の current-tree alpha 候補. M4 Path C native package 評価を `NOT_ADMITTED` で完了し、組み込み runtime は `stdlib-only` を維持します. Pillow、NumPy、OpenCV または推移的 native payload は追加せず、新しい device acceptance も主張しません
* `改善` ADR 0004 は `--no-index --find-links` による dual ABI offline debug build を記録します. Pillow 11.0.0 は各 APK に 2,054,483 bytes、NumPy 1.26.2 は 21,931,164 bytes を追加し、6 出力すべてが `zipalign -c -P 16 4` を通過しました
* `改善` NDK 29 の完全 closure ELF 監査は両 ABI の FreeType `0x1000` と x86_64 の OpenBLAS/libgfortran `0x1000` を拒否します. OpenCV に公式 `cp313` Android wheel はなく、再開には再現可能な NDK r28+ wheel と 16 KiB public-engine acceptance が必要です

# v0.4.0-alpha.8

###### 2026/08/24

* `注記` 8 番目の current-tree alpha 候補. M4 Path B build-time package 評価を `NOT_ADMITTED` で完了し、組み込み runtime は `stdlib-only` を維持します. `requests` を含む候補依存関係は追加せず、新しい device acceptance も主張しません
* `改善` ADR 0003 は stdlib-only debug APK baseline を arm64-v8a 23,709,688 bytes、x86_64 23,726,048 bytes、universal 34,622,039 bytes と記録します. 監査済み offline wheelhouse なしの虚偽の差分を避け、将来の採用には Gradle `--offline`、`--no-index`、`--require-hashes`、license/hash lock、3 APK の size delta と dual ABI public-engine acceptance を要求します

# v0.4.0-alpha.7

###### 2026/08/24

* `注記` M3 自動化の第 7 current-tree alpha 候補。実 Settings の完全ワークフローは API 37 エミュレーターで合格し、公開、M4 パス B/C、完全な端末マトリクスは本宣言の対象外です
* `追加` `app.launch`、`selector.find`、`selector.click`、`images.capture_screen` を使い、PNG 構造と対象コントロールの包含を厳密に検証する有界な実 Settings ワークフロー `m3_complete_automation` を追加
* `修正` Python シリアライズ前に `right < left` または `bottom < top` のアクセシビリティ境界をアンカー保持の zero-area 軸へ正規化し、正確な selector クエリで無関係なツリーノードを隔離
* `改善` エクスポートされた `RunIntentActivity` 公開プロジェクト経路を API 37 エミュレーターで検証し、1080x2424 PNG と SHA-256 検証済み成果物を確認後、アクセシビリティを 0/null に戻して正確なテスト staging をすべて削除

# v0.4.0-alpha.6

###### 2026/08/24

* `注記` 6 番目の M3 automation current-tree alpha candidate. 設定済み Host OCR recognition は eligible service のある API 37 emulator で成功し、API 31 physical device では accessibility service を変更せず fail-closed しました. より高度な OCR、publication、完全な device matrix はこの claim の対象外です
* `追加` 有界な PNG/JPEG bytes を受け取り、設定済み Host OCR engine の ordered immutable text-line tuple を返す `autojs6.ocr.recognize(image)` を追加
* `改善` 1 MiB の PNG/JPEG upload、24 KiB raw chunk、SHA-256 verification を再利用し、enabled/authorized/compatible な Host OCR service だけを選択します. 結果を 256 行、1 行 4 KiB strict UTF-8、合計 48 KiB に制限し、buffer を常に release/zeroize し、`OCR_UNAVAILABLE` または `OCR_FAILED` を安定して報告します

# v0.4.0-alpha.5

###### 2026/08/24

* `注記` 現行 tree の第 5 M3 automation alpha candidate です. 有界 template matching は accessibility 有効の API 37 emulator で成功し、API 31 実機では accessibility service を変更せず fail-closed しました. OCR、公開、完全な device matrix はこの主張に含みません
* `追加` PNG/JPEG bytes、任意の有界 region、左上座標または `None` を扱う `autojs6.images.find_image(template, *, region=None, threshold=0)` を追加
* `改善` 実行ごとに最大 1 MiB の template 1 個を 24 KiB raw chunk と SHA-256 検証で upload し、各辺 2048 pixel 以下で decode、`autojs6-python-image-match-v1` の row-major 順で deterministic scan します. 完全 opaque pixel だけを対象、他を wildcard とし、OpenCV は不要で、必ず release と buffer の zero 化を行い、Android の 333 ms screenshot throttle だけを有界な 350 ms 待機後に retry します

# v0.4.0-alpha.4

###### 2026/08/24

* `注記` 現行 tree の第 4 M3 automation alpha candidate; 有界 screen color search は accessibility 有効の API 37 emulator で成功し、API 31 実機では既存 service を変更せず fail-closed を確認; template image matching、OCR、公開、完全な device matrix は対象外
* `追加` 厳密な RGB integer または `#RRGGBB` text、任意の有界 region、座標または `None` result を持つ `autojs6.images.find_color(color, *, region=None, threshold=0)` を追加
* `改善` 呼び出しごとに新しい Android 11+ accessibility screenshot を 1 枚取得し、0..255 の channel 別 threshold で deterministic row-major 順に走査し、厳密な `autojs6-python-color-match-v1` を検証して image byte や handle を Python へ転送しない

# v0.4.0-alpha.3

###### 2026/08/24

* `注記` 現在の tree に対する 3 番目の M3 automation alpha candidate. Android 11+ の有界 screen-capture 完全経路は accessibility service を有効にした API 37 emulator で focused acceptance に合格し, fail-closed は既存の accessibility service を変更せず API 31 physical device で合格しました; image/color matching, OCR, publication, 完全な device matrix はこの claim の対象外です
* `追加` 検証済み PNG/JPEG encoded bytes を返すか execution output artifact を atomic に書き込み公開する `autojs6.images.capture_screen` を追加
* `改善` 各実行で最大 1 capture を保持し, 32 KiB raw chunk で転送して encoded data を 4 MiB に制限. Python は order, EOF, SHA-256, format signature を検証して常に release し, Host は replacement/release/terminal で zero 化し, service 有効化や設定画面を行わず安定した error を返します

# v0.4.0-alpha.2

###### 2026/08/24

* `注記` 現在の tree に対する 2 番目の M3 automation alpha candidate. 上限付き selector/UI tree の完全経路は accessibility service を有効にした API 37 emulator で focused acceptance に合格し, fail-closed は既存の accessibility service を変更せず API 31 physical device で合格しました; screenshot, OCR, publication, 完全な device matrix はこの claim の対象外です
* `追加` 分離された accessibility tree data, AND 結合の first-match query, 不透明な execution-local node reference による明示的 action を提供する live `autojs6.selector.snapshot/find/click/set_text` API を追加
* `改善` Snapshot node, depth, payload, node text, selector scan size, query/set text, retained node を制限; 不完全な scan は `SELECTOR_SCAN_LIMIT_EXCEEDED`, stale reference は `STALE_NODE`, accessibility 利用不可は設定を開かず `CapabilityUnavailableError` として報告

# v0.4.0-alpha.1

###### 2026/08/23

* `注記` 最初の M3 automation current-tree alpha candidate. 有界な座標/global action は accessibility を有効にした API 37 emulator の focused acceptance に合格し, API 31 physical device は既存 accessibility service を変更せず fail-closed に合格. selector/UI tree、screenshot、OCR、publication、完全な device matrix は対象外です
* `追加` Host accessibility 経由の live `autojs6.automator.click/long_click/press/swipe/back/home` API を追加し, 実際の dispatch 結果を boolean で返す
* `改善` 座標は 0 から 1000000 までの bool ではない厳密な整数, press/swipe duration は 1 から 4000 ms に限定. Host accessibility が利用できない場合は設定を開かず `CapabilityUnavailableError` を送出

# v0.3.0-alpha.6

###### 2026/08/23

* `注記` 最初の M4 current-tree alpha candidate. Project-local pure-Python dependency path は 2 device の focused acceptance に合格し, 後続の M3/M4 batch, publication, 完全な device matrix はこの claim の対象外です
* `追加` 許可済み project root の project-local pure-Python package と `.dist-info` metadata に対応し, version 固定済みの再現可能な `requests` example を提供しつつ runtime installer は追加しない
* `改善` Workspace 上限を圧縮後 64 MiB、file entry 8192 件、展開後 128 MiB に拡張し, dispatch 前に snapshot の実際の 3 次元要件と Provider capability を照合. Missing import は online pip や engine fallback を行わず `ModuleNotFoundError` のまま維持

# v0.3.0-alpha.5

###### 2026/08/23

* `注記` M3 5 番目の current-tree alpha candidate です. 第 2 batch の有界な Host engines が 2 device の focused acceptance を通過しましたが、後続 capability、公開、完全な device matrix は含みません
* `追加` path を含まない現在の engine metadata、非 Python Host child script の非同期起動、確定的 self-stop を提供する live `autojs6.engines.current/run/stop_self` API を追加
* `改善` child path は実行 root 相対の正規化形式のみを受け付け、成功起動は実行ごとに最大 16 回; nested Python は `NESTED_PYTHON_NOT_ALLOWED`、`stop_self` は provider process restart で cancel

# v0.3.0-alpha.4

###### 2026/08/23

* `注記` M3 4 番目の current-tree alpha candidate です. Foreground Host dialogs が 2 device の focused acceptance を通過しましたが、engines、後続 capability、公開、完全な device matrix は含みません
* `追加` foreground 限定の `autojs6.dialogs.alert/confirm/prompt/select` API を追加し、acknowledgement、boolean、nullable text、0-based nullable index を型付きで返します
* `改善` dialog title、content、reply、item を制限し、Host 所有 dialog を 1 件ずつ直列化し、background 起動は UI を開かず安定した `INTERACTIVE_NOT_ALLOWED` で拒否します

# v0.3.0-alpha.3

###### 2026/08/23

* `注記` M3 3 番目の current-tree alpha candidate です. 第 2 batch の有界 Host files が 2 device の focused acceptance を通過しましたが、dialogs、engines、後続 capability、公開、完全な device matrix は含みません
* `追加` 現在の project root または standalone script directory 内で有界な UTF-8 text access を行う live `autojs6.files.read_text/write_text/exists/is_file/is_dir/list` API を追加
* `改善` unsafe または root 外の path を拒否し、text と direct listing を制限し、安定した file error を返し、live Host root と凍結済み Plugin workspace snapshot を明確に分離

# v0.3.0-alpha.2

###### 2026/08/23

* `注記` M3 2 番目の current-tree alpha candidate です. 最初の低リスク Host capability 一式を実装しましたが, 後続 batch、公開、完全な device matrix はこの宣言に含みません
* `追加` live `autojs6.device.info()` のバッテリー/画面/明るさ/音量データ、`autojs6.console.log/warn/error` Host console レベル、`autojs6.notice` 通知を追加
* `改善` device result schema を厳密に検証し、通知権限不足を設定画面や権限状態の変更なしで安定した `PERMISSION_DENIED` として返す

# v0.3.0-alpha.1

###### 2026/08/23

* `注記` M3 最初の current-tree alpha candidate です. protocol 1.5 と低リスク Host capability subset を実装しましたが, 後続 capability、公開、完全な device matrix はこの宣言に含みません
* `追加` request UUID、plugin UID、単調 call ID、1024 call quota、64 KiB message、5 秒 Host dispatch 上限に結び付く pure-data JSON の protocol 1.5 execution-scoped Host capability broker を追加
* `追加` live Host API `autojs6.toast`、`autojs6.clip.get/set`、`autojs6.app.launch/launch_app/open_url` を追加
* `改善` terminal、cancel、Binder death、cleanup の全経路で broker を無効化し、unavailable capability と Host/protocol error を安定した Python error に変換

# v0.2.0-alpha.1

###### 2026/08/13

* `注記` 0.1 後の U1 current-tree alpha candidate. U1-R2 の module entry, live output, foreground 組み込み input, 明示的 structured JSON, 上限付き output artifact は E2 までのみ完了しています. background 起動と直接の sys.stdin は非対話のままで, R2 E3 は未完了であり, current-tree の結果は device matrix/release/public evidence ではありません
* `追加` 最大 1 MiB の有限な事前提供 stdin snapshot を追加し, `input()` と `sys.stdin` に決定的な入力と EOF を提供
* `追加` workspace module, nested entry の sibling/root module, package-relative import に対応して project import semantics を完成
* `追加` プロトコル 1.2 の明示的な `entryMode=file|module` を追加し, module 実行は `runpy` により正しい `__package__`, `__spec__`, project root の `sys.path[0]`, relative import を使用し, file mode は変更しない
* `追加` プロトコル 1.3 で有限 snapshot の EOF 後に foreground 限定の上限付き prompt/reply を追加し, 組み込み `input()` は表示入力, `getpass.getpass()` は非表示入力を使用し, background 起動では入力 UI を開かず, 直接の `sys.stdin` は有限のままにする
* `追加` プロトコル 1.4 で明示的な厳密 JSON result と任意 output artifact を追加し, count, normalized path, file/aggregate size, exact PFD reference, SHA-256 を制限して stdout から result を推測しない
* `修正` 実行前に source を strict UTF-8 で decode し, 非 UTF-8 encoding cookie による contract 回避を防止
* `改善` `INTERNET` を付与して信頼済みスクリプトが標準ライブラリのネットワーククライアントを直接利用できるようにし、online pip と自動コードダウンロードは引き続き無効化
* `改善` Provider の実行上限を 30 分、有界出力を 16 MiB / 16384 chunks に拡大
* `改善` 上限付き stdout/stderr chunk と credit backpressure をスクリプト実行中へ移し, terminal 前の順序付き部分出力を保持して terminal 後の出力を禁止
* `改善` 実行ごとに独立した `__main__` を使用し, stdin/stdout/stderr, argv, cwd, `sys.path`, module, importer cache の状態を復元
* `改善` open 後に start されない session に 5 秒 lease を適用し, 期限後に input, descriptor, 単一 session slot を解放
* `改善` Host 側 discovery だけに依存せず, Provider の Binder 境界で最低 Host versionCode 5275 を強制

# v0.1.0

###### 2026/08/12

* `注記` 0.1.0 は stable Plugin source identity と exact Host 6.8.0/5275 lock を固定します
* `追加` AutoJs6 6.8.0 / versionCode 5275 と組み合わせる Python プロトコル 1.0-1.1, 上限付き project workspace, 読み取り専用 app/device/execution/project snapshot
* `追加` ホスト再起動なしの hot-plug: install または再有効化後の次の新規実行で ID を再検出・pin し, 不在・無効時は fallback しません
* `追加` 実行中の Binder death は replay せず現在の実行を終了し, 後続の新規実行で provider を再検出します
* `改善` Chaquopy を trusted-local, non-sandbox runtime として固定. 長期 signer は SM003, runtime/security/release owner は SuperMonster003
* `依存関係` Chaquopy 17.0.0 と CPython 3.13.9 を lock. stable APK は final source identity に紐づき, exact artifact として検証されます

# v0.1.0-alpha.1

###### 2026/08/09

* `注記` R2 概念実証ソース. Gradle, APK, Binder, 端末受け入れは未実施
* `追加` 専用プロセス, 1 セッション, provider キューなしの独立 Python V1 provider scaffold
* `追加` 単一ソースの `__main__` 実行, 上限付き stdout/stderr, 構造化例外, プロセス再起動キャンセル
* `追加` 固定順で 10 言語の README とアプリ内更新履歴を生成
* `依存関係` Chaquopy 17.0.0 と Python 3.13 を仮選定. パッケージ版と依存 hash はビルド検証待ち
