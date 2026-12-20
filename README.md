# office-display

2Fオフィスの常設ディスプレイ（フォトフレーム）と、その周辺の小さな仕組みをまとめたリポジトリです。

実装は2つだけです。

1. **photo-frame-rs** — 写真をコラージュ状に表示するネイティブRustアプリ（egui/eframe + OpenGL/X11）。ブラウザもWebViewも使いません。
2. **presence-dimmer** — カメラの顔検出を見て、無人なら画面を暗くし、人が来たら戻す小さなデーモン。

このリポジトリには**写真そのもの・認証情報・社内ホスト名やIPアドレスは含めていません**。写真は表示機のローカルHTTPプロキシから取得し、このアプリは認証を行いません。

## 全体像

```
                    ┌────────────────────────── 表示機 (Linux, X11 :1) ──┐
                    │                                                    │
  Immich / 写真 ──▶ │  photo-manager (loopback :8081)                    │
                    │        ▲                                           │
                    │        │ GET /api/photos, /photos/<name>           │
                    │  photo-frame-rs ──────────────┐                    │
                    │   (fullscreen / OpenGL)       │ live tile          │
                    │                               ▲                    │
                    │  room-survey (loopback :8094)│ 解析と描画         │
                    │        ▲            ▲         │                    │
                    │        │            │         │                    │
                    │  camera (8082)   mic (ALSA)   │                    │
                    │  face detector (loopback :8093) ─┘                 │
                    │        ▲                                           │
                    │        │ GET /status (faces, healthy, age)         │
                    │  presence-dimmer ── xrandr --brightness ──▶ HDMI   │
                    │                                                    │
                    │  office-stats (loopback :8095)                      │
                    │   1分ごとの集約をSQLiteへ / 週間グリッドを返す      │
                    │                                                    │
  OSM / 気象庁 / ──▶ │  atlas (loopback :8099) ── 地図・雨雲・地球 ──▶ 情報帯 │
  NASA / Nominatim  │   公開データを取得。ディスクキャッシュ付き          │
                    │                                                    │
  DeepSeek API ◀──▶ │  earendil (loopback :8101) ◀── speech (8098) の字幕 │
  earendil.com ───▶ │   呼びかけを聞いて答え、声で話す ──▶ Values の帯    │
                    └────────────────────────────────────────────────────┘
```

- アプリ（photo-frame-rs）は `127.0.0.1` としか話しません。このリポジトリのサービスで外部と通信するのは `atlas` と `earendil` だけです。`atlas` は地図タイル・雨雲・天気・衛星画像を、`earendil` はロゴと Values の原文を取得し、呼びかけられた質問の書き起こしだけを DeepSeek API へ送ります（写真は別管理の photo-manager が Immich から取得します）。
- 顔検出は「何人いるか」だけを使い、身元特定・履歴保存はしません。
- カメラ映像はメモリ上だけで扱い、ディスクに残しません。

## photo-frame-rs

写真を2〜4枚のコラージュとして表示し、一定時間ごとに入れ替えます。

### 主なフラグ

| フラグ | 意味 |
|---|---|
| `--fullscreen` | 全画面表示 |
| `--scale N` | 論理ピクセル比（4Kなら `2`） |
| `--camera` / `--no-camera` | 右下のカメラプレビュー |
| `--live-tile` / `--no-live-tile` | ライブ映像をコラージュの1枚として描く（`--camera` を含意） |
| `--camera-port N` | ライブ映像の取得先ポート（既定 8082、`room-survey` は 8094） |
| `--status-port 8096` | `GET /health` `/status`（ループバック限定） |
| `--run-seconds N` | 自動終了（動作確認用） |
| `--no-strip` | 右の情報帯を出さず、以前の全幅コラージュに戻す（atlas にも接続しない） |
| `--no-earendil` | コラージュの下の Values の帯と相談画面を出さない（earendil にも接続しない） |
| `--lat D` / `--lon D` | オフィスの位置。太陽高度（配色）と地図・地球のマーカーに使う（既定は広島のオフィス） |

`--live-tile` は、いちばん大きなカードを選び、そこにライブ映像を描きます。写真のレイアウト計算には手を入れず、描画だけを差し替えるので、レイアウトの不変条件を壊しません。

- カードに合う写真は描画をスキップし、カードの下地だけを残します
- 映像はアスペクトを保って収めます（contain）。切ると読み物として成立しないため
- 取得先は `--camera-port` で切り替えられます（既定は生カメラ 8082、計測図は 8094）

### 情報帯と表情

画面の右 30% は、すりガラス風の情報帯です。上から、大きな時計と日付、今日の天気（動くアイコンと気温）、地図カード、この先1時間の雨、出典が並びます。コラージュはその左に収まります（レイアウト計算には手を入れず、仮想ビューポートとオフセットを渡しているだけです）。

地図カードは約15秒ごとに巡回します。準備できたビューだけが巡回に入ります。

| ビュー | 中身 |
|---|---|
| 地球 | 前日の実際の地球（NASA GIBS）と夜の街の灯り。昼夜の境界は実際の太陽位置から計算し、衛星がゆっくり周回する |
| 雨雲 · 日本 | 気象庁の高解像度降水ナウキャスト。傾けた3Dの地図に過去60分と予報60分をループ再生し、オフィスから光の柱が立つ |
| 周辺の雨雲 | オフィス周辺約40kmの OpenStreetMap に雨雲を重ねる。雨が近いと30秒に延びる |
| 撮影地 | 表示中の写真に GPS があれば、市区町村の地図（遠ければ地球）に位置を示す |

**表情**
- **空**: 背景は、オフィス地点の太陽高度に合わせて連続的に変わる空のグラデーションです。夜は藍色に星、夜明けと夕方は桃色から橙、昼は青空になります
- **光**: 表示中の写真の色を拾った大きな光のにじみがゆっくり流れ、柔らかい光の粒が漂います
- **天気**: 雨なら雨筋が降り、雪なら雪が舞い、曇りなら空の色が落ち着いて雲が流れます。60分以内に雨が来るときは雨として扱います。切り替わりは約60秒かけてなめらかに移ります
- **写真**: 白い縁のプリントとして 3D 空間に浮かびます
  - カメラはいつもゆっくり揺れています
  - 新しい写真は回転しながら奥から飛び込み、古い写真は回転しながら奥へ去ります
  - 着地すると光沢紙のようなきらめきが一度走り、そのあとはゆっくり寄っていきます
- 帯を出しているあいだは 30fps で再描画します

`/status` には `strip_enabled`・`theme_phase`・`theme_mood`・`atlas_state`・`strip_view` が出ます。

## atlas

地図・雨雲・天気・地球・撮影地をまとめて用意する、ループバックのサービスです（`127.0.0.1:8099`）。このリポジトリのサービスで外部と通信するのはこれだけです（写真の取得は別管理の photo-manager → Immich）。

| 取得元 | 用途 | 更新 |
|---|---|---|
| OpenStreetMap タイル | 日本全体・周辺・撮影地の地図 | ディスクに7日以上キャッシュ。識別できる User-Agent を付ける |
| 気象庁 降水ナウキャスト | 雨雲フレーム、オフィス地点の雨の見通し | 5分ごと |
| 気象庁 府県天気予報 | 天気・最高/最低気温・配色の天気 | 30分ごと |
| NASA GIBS | 地球の昼（前日の VIIRS）と夜の灯り | 1日1回 |
| Nominatim | 撮影地の市区町村名 | 丸めた座標ごとにキャッシュ、1秒1回まで |

- 気象庁のタイルは公式 API ではありません。取れないときは帯に「雨雲データなし」と出るだけで、他は動き続けます
- 出典（© OpenStreetMap contributors · 気象庁 · NASA GIBS）は帯の下に常に表示します
- **撮影地の扱い**
  - 座標は 0.05°（約5km）に丸めてから使い、市区町村の粒度でしか出しません
  - 外部（Nominatim）へ送るのは丸めた座標だけです
  - 写真名と場所の対応はメモリにだけ置き、ディスクには残しません

| 変数 | 既定 | 意味 |
|---|---|---|
| `ATLAS_LAT` / `ATLAS_LON` | `34.4080` / `132.4547` | オフィスの位置（広島市西区楠木町） |
| `ATLAS_FORECAST_OFFICE` | `340000` | 府県予報の発表官署コード（広島県） |
| `ATLAS_FORECAST_AREA` | `340010` | 府県予報の一次細分区域コード（南部） |
| `ATLAS_TEMP_POINT` | `67437` | 気温を取るアメダス地点（広島） |
| `ATLAS_CACHE_DIR` | `/var/cache/atlas`（systemd） | タイル・衛星画像・地名のキャッシュ |

### 手元での確認

```sh
just dev-photos     # GPS付きのサンプル写真を作って :8081 で配る
just dev-atlas      # 本物の取得元に繋いで :8099 で配る
just dev-frame      # 窓で起動
just test           # Rust と atlas のテスト
```

### ビルド

Rust 1.99 以降。

```sh
cd photo-frame-rs
cargo test --locked
cargo build --release --locked
# => target/release/photo-frame-rs
```

実行時はOpenGL/EGL/MesaとX11のライブラリが必要です（動的ロードのため `ldd` には出ません）。

### 状態の確認

```sh
curl -s http://127.0.0.1:8096/health
curl -s http://127.0.0.1:8096/status | jq .
```

`camera_state`・`camera_rendering_frames`・`content_generation` などが見えます。

## presence-dimmer

2秒ごとに2つの信号を見て、画面を「起こす／休ませる」だけの小さなデーモンです。

- **顔** — ローカルの顔検出 `/status` の人数（身元は見ない）
- **動き** — カメラのスナップショットを128x72のグレースケールにして、直前のフレームとの平均差分

顔検出だけだと遠くに立っている人を落とすため、動きを併用しています（実測で静止時は差分0.3〜0.6、動きがあると数倍に跳ねます）。どちらも反応しない状態が既定900秒続くと `xrandr --brightness 0.5` へフェードし、次の動き・顔で1秒以内に全輝度へ戻ります。

- 画像はディスクに残さず、直前1フレームとの比較にしか使いません
- 両方の信号が取れないときは **安全側**（全輝度のまま）
- 輝度を変えた直後5秒は動き判定を止め、自分の変化で起き続けるのを防ぐ

設定は systemd の `Environment=` で行います。

| 変数 | 既定 | 意味 |
|---|---|---|
| `PRESENCE_OUTPUT` | `HDMI-2` | 対象のRandR出力 |
| `PRESENCE_IDLE_SECONDS` | `900` | 暗くするまでの無反応時間 |
| `PRESENCE_DIM` | `0.5` | 暗くするときの輝度 |
| `PRESENCE_MOTION_DIFF` | `2.0` | 動きとみなす平均差分 |
| `PRESENCE_STATUS_URL` | `http://127.0.0.1:8093/status` | 顔検出の状態 |
| `PRESENCE_SNAPSHOT_URL` | `http://127.0.0.1:8082/snapshot.jpg` | 動き判定に使うスナップショット |

## room-survey

部屋の状態を「計測図」として描き、MJPEGで配信するサービスです。写真を加工するのではなく、解析結果を図にします。

| 信号 | 取り方 | 図への出方 |
|---|---|---|
| 明るさ | カメラフレーム | 等高線（部屋が地形になる） |
| 動き | フレーム差分 | 動いた場所にオレンジの輪 |
| 音 | ALSA 16kHz → FFT 56帯域 | 下部のスペクトラム、計測値 |
| 顔 | 顔検出の `/status` | 人数の表示（身元は見ない） |

- 出力は **正方形 720x720**。ライブタイルのカードがほぼ正方形なので、余白なく収まります
- カメラは正方形に中央クロップし、歪ませません
- 音は絶対値ではなく**その瞬間のスペクトルの形**で正規化します（静かな部屋でも死なないため）
- `GET /stream` がMJPEG、`GET /frame.jpg` が静止画、`GET /status` が計測値

### 日次レポートカード

1日1回、決まった時刻に数秒だけ「今日のまとめ」を表示します。

- 稼働時間（動きが閾値以上の分数）、24時間の活動バー
- いちばん賑やかだった時刻・静かだった時刻
- その日の最大音量、サンプル数
- 先週の同じ曜日との比

比べるには材料が要るので、**3時間分以上のデータがない日は時刻の比較を出しません**。その日トータル60分未満のうちは「COLLECTING」と表示します。

| 変数 | 既定 | 意味 |
|---|---|---|
| `SURVEY_REPORT_AT` | `18:30` | 表示する時刻（HH:MM） |
| `SURVEY_REPORT_SECONDS` | `25` | 表示秒数 |

MJPEGの各パートには `X-Frame-Sequence` と RFC3339 の `X-Frame-Timestamp` が必要です（アプリ側が検証します）。時刻は3秒以内でなければ捨てられます。

## speech

マイクの持ち主です。ALSAは1プロセスしか掴めないので、録音はここだけが行い、音量・スペクトラム・字幕をまとめて配ります。

```
GET /status  {"db":…, "bands":[…], "text":…, "partial":…, "speaking":bool,
              "phrases":[{"seq":41, "at":…, "text":"エンゼル ヒール なら どう 思う"}, …]}
```

`phrases` は確定した直近のフレーズ（既定6つ）に通し番号を付けたもので、`earendil` が呼びかけを聞き取るのに使います。番号は再起動で1に戻ります。

- **既定の字幕はざっくり**です。日本語の小さいVoskモデルに、マイクの mono PCM16 ストリームを流しています。Whisper は後述の設定で選べます
- 画面に出るだけ。**ディスクには一切書きません**。話者も特定しません
- 直近数フレーズだけをメモリに保持し、古くなれば消えます
- Vosk では `SPEECH_VAD_DB` を発話中の表示と途中字幕の消去に使い、音声認識の区切りは Vosk が判定します

`room-survey` はこのサービスから音量・スペクトラム・字幕を受け取り、計測図の下部に字幕を描きます。表示中は `LISTENING` を出します。

### 端末内の Whisper を使う

`SPEECH_BACKEND=whisper` で、事前に配置した日本語対応の Whisper モデルを CPU で使えます。音声はメモリ内の PCM だけで処理し、外部へ送ったり音声ファイルへ保存したりしません。追加依存は `speech/requirements-whisper.txt` です。

表示機の `~/speech/speech.env` に設定します。このファイルは配備時に上書きしません。

```sh
SPEECH_BACKEND=whisper
SPEECH_WHISPER_MODEL=/absolute/path/to/local/faster-whisper-small
SPEECH_WHISPER_THREADS=2
SPEECH_WHISPER_PROMPT=エンデルヒール
```

モデルのディレクトリには `config.json`・`model.bin`・`tokenizer.json`・`vocabulary.txt` を事前に配置します。実行時にはモデルのダウンロードを行いません。`SPEECH_WHISPER_PROMPT` は固有名詞の表記のヒントです。無音確率が高い結果、圧縮率が高い反復、ヒントの名前だけの結果は表示・呼びかけ判定へ渡しません。

発話は既定で0.7秒の無音、または8秒の上限で区切ります。`SPEECH_WHISPER_VAD_DB`・`SPEECH_WHISPER_SILENCE_SECONDS`・`SPEECH_WHISPER_MAX_SECONDS` で調整できます。認識結果には録音開始の `started_at` と発話終了の `at` を付け、テレビの発声区間に重なる録音を `earendil` が除外します。認識に時間がかかる場合は `earendil.env` の `EARENDIL_PHRASE_MAX_AGE` と `EARENDIL_LISTEN_SECONDS` も調整します。

## earendil

Earendil Inc. の [Values](https://earendil.com/values/) を常に画面に出し、テレビに話しかけると「エンデルヒールならどうするか」を答えるループバックのサービスです（`127.0.0.1:8101`）。社内では Earendil を親しみをこめて「エンデルヒール」と呼んでいます。「ヒンメルならそうした」のように、迷ったときの道しるべにするためのものです。

### 画面

- **Values の帯**: コラージュの下に、すりガラスの帯が常にあります。左に Earendil のロゴ（ゆっくり呼吸するように光り、先端で星がまたたく）、右に `EARENDIL · VALUES 03 / 14`、英語の名前、日本語の要約。18秒ごとに次の項目へ入れ替わります（Values 7つと Operating Principles 7つ）
- **相談画面**: 呼びかけられると帯がコラージュ全体へ広がり、ロゴが前に出てきます
  - 聞いている間は聞こえた言葉を出し、考えている間はロゴに光が走ります
  - 話している間はロゴが声の大きさに合わせて脈打ち、波紋が広がります
  - 答えは大きな文字で出し、根拠にした Values を下に並べます
  - 話し終えてから25秒たつと帯に戻り、答えが拠った Value を最初に表示します
- 小さく「Earendil の Values をもとに AI が答えています」と出します。Earendil Inc. の公式な見解ではありません

### 話しかけ方

「**エンデルヒールなら**、締め切り前の徹夜ってどう思う？」のように、名前と質問を一息で言います。名前だけ言って間を置き、8秒以内に質問しても構いません。

既定の Vosk の小さいモデルでは、名前はまず正しく書き起こされません。実測した聞き間違い（「エンゼル ヒール」「エンゼル ビール」「えー で いる なら」など）をかな読みで照合しています。Whisper でも同じ呼びかけ判定を使います。

- 「エンゼル ヒール」のような**強い候補**は、それだけで反応します
- 「エネルギー」のような普通の言葉でもある**弱い候補**は、完全一致し、すぐ後に「なら」「さん」などが続くときだけ反応します

テレビ自身の声が字幕に入るので、話している間と話し終えて2秒の間の字幕は無視します。

### 答え

- DeepSeek API（`deepseek-flash`、reasoning effort `none`、ストリーミング）に、Values の要約と原文を前提として渡します。答えは2〜4文の話し言葉で「エンデルヒールなら、」から始まります。人格の指示は `earendil/persona.md` にあります
- 文が出来上がるたびに読み上げへ回すので、答えを書き終える前に話し始めます
- 続けて聞けるよう、直近3往復を3分間だけメモリに持ちます

### 声

| `EARENDIL_TTS` | 使うもの |
|---|---|
| `auto`（既定） | VOICEVOX が動いていればそれ、なければ Open JTalk、macOS なら `say`、どれもなければ字幕だけ |
| `voicevox` | [VOICEVOX ENGINE](https://github.com/VOICEVOX/voicevox_engine)（`127.0.0.1:50021`、話者は既定 13 = 青山龍星）。クレジットを画面に出します |
| `openjtalk` | `open_jtalk`（`sudo apt install open-jtalk open-jtalk-mecab-naist-jdic hts-voice-nitech-jp-atr503-m001`） |
| `say` / `none` | 開発用の macOS の声 / 声なし |

再生は `aplay -D $EARENDIL_AUDIO_OUT`（配備では `AUDIO_OUT`、既定 `default`）です。合成した音声は `/run/earendil` に再生中だけ置き、すぐ消します。

VOICEVOX ENGINE は読み上げる文を URL に載せて受け取るので、エンジンのアクセスログに答えの文が残ります。動かすときはログを捨ててください（systemd なら `StandardOutput=null`、docker なら `--log-driver none`）。

### 取得するもの・送るもの

| 相手 | 内容 | 頻度 |
|---|---|---|
| earendil.com | ロゴの SVG（`EARENDIL_EMBLEM_URL`。ローカルのパスも可）と Values のページ本文 | 起動時と1日1回。`/var/cache/earendil` にキャッシュ |
| DeepSeek API（`https://api.deepseek.com`） | 呼びかけを含む発話の書き起こし（質問）と直近の会話 | 呼びかけられたときだけ |

- **音声はこの機械から出ません**。送るのは書き起こした文字だけです
- 質問と答えはログにもディスクにも残しません。ログには状態名とエラーの種類だけを出します
- ロゴと Values の原文はリポジトリに入れていません（実行時に取得）。`earendil/values.json` の英語の名前は原文どおり、日本語の要約はチームが書いたものです

### 設定

API キーは表示機の `~/earendil/earendil.env`（`chmod 600`、リポジトリには入れない）に置きます。ユニットが `EnvironmentFile=` で読みます。キーがなくても帯は動き、質問には「APIキーが設定されていません」と答えます。

```sh
# 表示機で
cat > ~/earendil/earendil.env <<'EOF'
DEEPSEEK_API_KEY=...
EARENDIL_MODEL=deepseek-flash
# EARENDIL_TTS=openjtalk
EOF
chmod 600 ~/earendil/earendil.env
sudo systemctl restart earendil
```

| 変数 | 既定 | 意味 |
|---|---|---|
| `EARENDIL_PERSONA` | `エンデルヒール` | 呼び名（答えの書き出しと画面の名前） |
| `EARENDIL_MODEL` / `EARENDIL_EFFORT` | `deepseek-flash` / `none` | モデルと推論の深さ（`none`・`low`・`high`・`max`） |
| `EARENDIL_EMBLEM_URL` | earendil.com のロゴ | 別のロゴにしたいときは SVG の URL かパス |
| `EARENDIL_LISTEN_SECONDS` / `EARENDIL_HOLD_SECONDS` | `8` / `25` | 名前だけのあと質問を待つ秒数 / 答えを出しておく秒数 |
| `EARENDIL_PHRASE_MAX_AGE` | `10` | 取り込む録音開始からの最大経過秒数（正の有限値、上限60秒）。端末内の音声認識に時間がかかる場合は増やします |
| `EARENDIL_WAKE_REQUIRES_CUE` | `0` | `1` で名前の後の「なら」などを必須にします。名前ヒントを使う Whisper での誤反応を抑えるための設定です |

全部の変数は `earendil/earendil_server.py` の冒頭にあります。

### 手元での確認

```sh
just dev-photos             # 写真
just dev-earendil-fake      # 台本どおりに動く偽の earendil（キーもマイクも不要）。--state speaking などで固定
just dev-frame              # 帯と相談画面を見る

just dev-earendil           # 本物（キーが要る）。EARENDIL_TTS=say で Mac から声が出る
just dev-ask "締め切り前の徹夜ってどう思う"   # 呼びかけを聞いたことにして質問する
```

## office-stats

表示機がすでに測っている値を、1分単位の集約として残します。

| 列 | 内容 |
|---|---|
| `motion` / `motion_peak` | 動きの平均と最大 |
| `db` / `db_peak` | 音量の平均と最大 |
| `faces` | その1分で観測した最大の顔数 |
| `n` | その1分に入ったサンプル数（10秒ごと） |

**保存しないもの**: 画像、音声、顔の位置、個人の識別。行は「分」と集約値だけで、誰がいたかは残りません。

- 保存先: `~/office-stats/stats.db`（SQLite）
- 保持: 既定120日
- API: `/stats/today`、`/stats/week`（7x24グリッド）、`/stats/recent?minutes=N`、`/status`

計測図の下部にはこの週間グリッドが表示されます。データが溜まるまでは空セルのままなので、**数日動かして初めて意味が出ます**。「VS USUAL」もその曜日・時刻のサンプルが20分以上ないうちは `-` を表示します。

## 配備

表示機側のユーザー名・ホスト名は環境変数で渡します（リポジトリには書きません）。

```sh
export DISPLAY_HOST=<display-host>
export DISPLAY_USER=<display-user>
export APP_ROOT=/home/$DISPLAY_USER/photo-frame-rs

# Python サービス（atlas・room-survey・earendil など）とユニットを入れる。初回と、それらを変えたとき
# earendil の声を出す ALSA デバイス（テレビの HDMI）。既定は default
# export AUDIO_OUT=hdmi:CARD=PCH,DEV=0
# オフィスの位置と予報区は既定で広島（atlas の表）。別の場所に置くときだけ上書きする
# export ATLAS_LAT=... ATLAS_LON=... ATLAS_FORECAST_OFFICE=... ATLAS_FORECAST_AREA=... ATLAS_TEMP_POINT=...
./deploy/install-units.sh

# photo-frame-rs を入れ替える
./deploy/build-and-deploy.sh
```

`install-units.sh` は次を行います。

1. `atlas/`・`survey/`・`speech/`・`stats/`・`presence/`・`earendil/` を表示機へコピー（`earendil.env` には触れない）
2. `~/earendil/.venv` を作り、DeepSeek の OpenAI 互換 API を呼ぶための `openai` SDK を入れる（Debian/Ubuntu では `python3-venv` が要る）
3. systemd ユニットを描画して設置（`ATLAS_*` と `AUDIO_OUT` はここでユニットに入る）
4. 有効化し、`atlas`・`earendil` は起動・再起動、`speech` は再起動して新しいコードを反映

`build-and-deploy.sh` は次を行います。

1. `photo-frame-rs` を表示機へ `rsync`
2. 表示機上で `cargo build --release --locked`
3. `$APP_ROOT/releases/<version>-<date>/bin/` へ配置し、`current` を差し替え
4. `photo-frame-rs.service` を再起動
5. `/health` で確認

オフィスの位置は、ユニットの `Environment=ATLAS_LAT/ATLAS_LON` でアプリにも渡ります（フラグではないので、古いリリースへ戻しても起動できます）。

### ロールバック

```sh
# 直前のリリースへ戻す
ssh "$DISPLAY_USER@$DISPLAY_HOST" '
  cd ~/photo-frame-rs/releases && ls -1dt */ | sed -n 2p
'
```

`current` をそのディレクトリへ張り替えて `systemctl restart photo-frame-rs` します。

## 表示機のX起動

表示機は tty1 の自動ログインから `startx -- :1` でXを起動し、`.xinitrc` はXとウィンドウマネージャだけを立ち上げて `sleep infinity` で維持します。アプリ本体は systemd が管理します（`systemd/` 以下）。

- `DISPLAY=:1` を固定しているのは、unit側の `DISPLAY=:1` と一致させるためです。
- unit は `/tmp/.X11-unix/X1` ができるまで待ってから起動します（systemdのtarget順序とXの起動は無関係なので、競合を避けるため）。

## 起動順の注意

この構成は「X → ウィンドウマネージャ → アプリ」の順に揃っている必要があります。2つ踏んだ罠:

- **全画面にならない** — アプリは起動時に一度だけ全画面を要求します。openboxより先に起動すると要求が捨てられ、小さいウィンドウのまま残ります。unit は X ソケットに加えて `_NET_SUPPORTING_WM_CHECK` を待ちます。
- **写真が読めない** — 写真管理サービスは起動直後にDNS/経路が未準備だと Immich に届かず、503のまま続くことがあります。`network.target` では足りないので `network-online.target` を要求させます。

## 方針

- **認証情報を置かない** — アプリはループバックのHTTPを読むだけで、トークンもAPIキーも持ちません。DeepSeek API のキーは表示機の `~/earendil/earendil.env`（`chmod 600`）にだけあり、`earendil` だけが読みます。
- **写真を同梱しない** — 画像は実行時に取得します。
- **外へ出るのは atlas と earendil だけ**（このリポジトリの中では）
  - `atlas` は公開データ（地図・気象・衛星画像）を取りに行くだけで、送るのはタイル座標と丸めた撮影地の座標だけです。写真名はログにもディスクにも残しません
  - `earendil` が送るのは、呼びかけられたときの質問の書き起こしだけです。音声は送りません
- **顔は数えるだけ** — 身元特定・保存はしません。
- **落ちても戻る** — systemd `Restart=always`、検出器異常時は明るいまま。

## Feedback / 要望・不具合報告

不具合報告や機能要望は、人間・AI エージェントのどちらからでも統一窓口へ送れます（個人情報や API キーなどの秘密情報は含めないでください）。

- 仕様・Web 案内: https://kan.2-38.com/feedback
- AI エージェント向けスキル: https://kan.2-38.com/SKILL.md
- 公開 MCP: `https://kan.2-38.com/mcp`（`get_feedback_challenge` → `submit_feedback`、`project: "kandotrun/office-display"`）
