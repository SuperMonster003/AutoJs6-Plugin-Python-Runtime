Python Runtime は AutoJs6 で Python スクリプトを実行できるようにします. AutoJs6 で `.py` ファイルを実行すると, 本プラグインが自身のプロセスで CPython 3.13.9 を使って実行します. スクリプトは Python 標準ライブラリを使え, `autojs6` パッケージを通じて toast, クリップボード, ダイアログ, ファイル, スクリーンショット, 色と画像の検索, OCR, UI セレクター, タップとスワイプなどの AutoJs6 の機能を呼び出せます.

### はじめに

1. AutoJs6 のプラグインセンターで本プラグインを有効にします. Android 17 以降では有効にするときに付近のデバイスへのアクセス許可を求められるので, 許可してください. 許可しないと本プラグインはオフのままです.
2. AutoJs6 で `.py` で終わるファイルを新規作成し, Python のコードを書きます. 例は下記を参照してください.
3. いつも通りファイルを実行します. `print` の出力は AutoJs6 のコンソールにリアルタイムで表示されます.

### 主な機能

- **標準の CPython**: CPython 3.13.9 と標準ライブラリ一式が使え, スクリプトは標準ライブラリでネットワークにアクセスできます.
- **独立したプロセス**: スクリプトは本プラグインのプロセスで実行されるため, エラーが起きても AutoJs6 に影響しません.
- **AutoJs6 の機能**: `autojs6` パッケージは toast, クリップボード, ダイアログ, ファイルの読み書き, アプリの起動, スクリーンショット, 色と画像の検索, OCR, UI セレクター, タップ, スワイプなどを提供します.
- **対話入力**: フォアグラウンドで実行しているとき, `input()` と `getpass.getpass()` は入力欄を表示します.
- **プロジェクト**: Python プロジェクトは, プロジェクト内のモジュールと純粋な Python パッケージをオンラインでのインストールなしにインポートできます.

### スクリプトでの使い方

`autojs6` パッケージをインポートすると AutoJs6 の機能を呼び出せます:

```python
import autojs6
from autojs6 import app, clip, dialogs

print("AutoJs6 " + app.snapshot()["versionName"])
name = dialogs.prompt("Your name?", default="AutoJs6")
clip.set("Hello, " + str(name))
autojs6.toast("Copied to the clipboard")
```

この実行で使えない機能を呼び出すと (たとえばユーザー補助サービスがオフのとき), `CapabilityUnavailableError` が送出されます:

```python
from autojs6 import automator, CapabilityUnavailableError

try:
    automator.back()
except CapabilityUnavailableError as error:
    print("accessibility is not available:", error)
```

- `autojs6` パッケージは本プラグインが実行するスクリプトでのみ使えます. 1 回の実行で AutoJs6 の機能を呼び出せるのは最大 1024 回です.
- ダイアログと `input()` はフォアグラウンドで実行しているときだけ使えます. スケジュールされたタスクなどのバックグラウンド起動では UI は表示されません.
- 1 回の実行は既定で最長 5 分です. pip によるオンラインインストールには対応せず, サードパーティのネイティブライブラリの動作も保証しません. UI スクリプト, デバッガー, REPL はありません.

### 動作要件

- Android 7.0 以降, AutoJs6 6.8.0 以降.
- 64 ビットのデバイス (arm64-v8a と x86_64) のみに対応します.
- AutoJs6 と本プラグインは同じ署名である必要があります.
- 本プラグインはスクリプトが標準ライブラリでネットワークにアクセスできるようネットワーク権限を求めます. Android 17 以降では付近のデバイス (ローカルネットワーク) へのアクセス許可も必要です.

### よくある質問

**実行時に `PYTHON_RUNTIME_PLUGIN_DISABLED` または `PYTHON_RUNTIME_PROVIDER_UNTRUSTED` と表示される**

前者は本プラグインがプラグインセンターでオフになっていることを示すので (Android 17 以降で付近のデバイスへのアクセスを許可していない場合も同じです), 再び有効にしてください. 後者は本プラグインと AutoJs6 の署名が異なることを示すので, 両者が同じ配布元から入手したものか確認してください.

**呼び出しで `CapabilityUnavailableError` が送出される**

この実行ではその機能を使えません. たとえばタップと UI セレクターには AutoJs6 のユーザー補助サービスが, OCR には使用できる OCR エンジンが必要です. 該当するサービスや機能をオンにしてから, もう一度実行してください.

**ダイアログや `input()` で `INTERACTIVE_NOT_ALLOWED` と表示される**

スクリプトがバックグラウンドで起動されました (たとえばスケジュールされたタスク). バックグラウンドの実行では UI を表示できません. 対話が必要なスクリプトは AutoJs6 で直接実行してください.

**実行時に `PYTHON_RUNTIME_EXECUTION_TIMEOUT` と表示される**

実行が制限時間 (既定 5 分) を超えました. 大きな処理を複数回の実行に分けるなどして, 1 回あたりの実行時間を短くしてください.

`autojs6` パッケージのすべての関数は [AutoJs6 ドキュメント > Python Runtime](https://supermonster003.github.io/AutoJs6-Documentation/#/pythonRuntime) を, その他の情報は [プロジェクトページ](https://github.com/SuperMonster003/AutoJs6-Plugin-Python-Runtime) を参照してください.
