# EMERSON MOOG INFINITY

Keith Emerson-style infinite Moog/Hammond solo generator with ELP-style trio backing. A single-file browser app built on Tone.js — no build step, no samples, everything synthesized in real time.

キース・エマーソン風のMoog/Hammondソロを無限に自動生成する、単一HTMLのブラウザアプリです。ELP風のトリオ（ピックベース+ドラム）を従え、演奏の途中でMoogモジュラーからHammondオルガンへの持ち替えまで行います。ビルド不要、サンプル不使用、すべてリアルタイムシンセシスです。

## デモ / 実行方法

**→ https://matsuo-koya.github.io/emerson-moog-infinity/**

ローカルで動かす場合は`index.html`をブラウザで開くだけです。ビルドもサーバーも要りません。

1. **START**を押すと演奏が始まります（ブラウザの自動再生制限のため、必ずクリックが必要です）
2. スライダーで調整: **TEMPO** / **INTENSITY**（フレーズの過激さ）/ **SYNTH** / **BASS** / **DRUMS**（各音量）
3. **EXPORT MIDI**: 直前の演奏の2声リードをStandard MIDI File（Format 1）で書き出し
4. **● REC VIDEO**: 録画待機→STARTで演奏と同時に録画開始。パネル・鍵盤・波形込みのMP4/WebMが落ちます

推奨ブラウザはChrome/Edge系です（MP4録画はMediaRecorderの対応コーデックに依存し、非対応環境ではWebMにフォールバックします）。

## 特徴

- **フレーズエンジン16型**: sus4ステートメント、4度カスケード、速弾き、マシンガン連打、絶叫グリス、泣きベンド→走句、Hoedown風シャッフル、Tarkus風5音オスティナート（4/4とのクロスリズム）、ブルース・クラッシュ、バロック風ゼクエンツ、付点ファンファーレ（4度/5度ハモリ強制）、鍵盤スミア、ペダルポイント等を重み付きで無限に紡ぎます
- **FURYシステム**: 演奏が進むと凶暴度が上昇し、テンポ・歪み・フィルター・パッチ選択・フレーズ選択が連動して過激化。BOIL→MELTDOWN→BERSERK→COOLDOWNを循環します
- **パッチ7種**: Moog系5種（FAT SAW STACK / PWM SCREAMER / SYNC GROWL / RESONANT WASP / AM METAL）+Hammond C-3のクリーン/オーバードライブ2種。数フレーズごとに自動で持ち替えます
- **Hammondセクション**: ドローバー相当の加算合成、単発トリガーのハーモニック・パーカッション（3rd）、キークリック、振幅変調主体のレスリー・シミュレーション（SLOW/FAST回転数切替、実機的なスピンアップ/ダウンのランプ付き）
- **ELPトリオ**: 3層構造のピックベース（生成+変異でラインが増殖）、ヒューマナイズ済みドラム（タイミングジッタ、レイドバックスネア、フラム、打撃強度連動の音色変化、共鳴バズ）
- **パネル描画**: Moog IIIc風モジュールパネル（パッチごとにケーブル配線が掛け替わる）⇔Hammond C-3コンソール（ドローバー・回転するレスリーローター）が演奏に追従して切り替わり、鍵盤表示にはピッチベンドの実周波数を反映するベンドカーソル付き

## 技術構成

- [Tone.js](https://tonejs.github.io/) 14.8.49（cdnjsから読み込み。ローカル実行時はネットワーク接続が必要です）
- それ以外の依存なし。単一HTML+Canvas 2D
- フォントはJost/IBM Plex Monoを指定していますが読み込んではおらず、未インストール環境ではシステムフォントにフォールバックします

長時間演奏の安定化（Transportの詰まり、NaN汚染による無音化などへの対策）については[docs/STABILITY_NOTES.md](docs/STABILITY_NOTES.md)にまとめています。Tone.jsでジェネレーティブ・ミュージックを作る方の参考になれば幸いです。

## 関連記事

開発の経緯はテクノエッジの連載CloseBoxで紹介しています。

- [キース・エマーソンが弾けないので、無限にエマーソンを弾き続ける機械をAIに作ってもらった（CloseBox）](https://www.techno-edge.net/article/2026/07/18/5311.html)

## ライセンス

MIT License（[LICENSE](LICENSE)参照）。

Tone.jsはMIT Licenseで配布されています。Copyright (c) Yotam Mann and contributors.

## 免責・商標について

本プロジェクトはキース・エマーソンおよびEmerson, Lake & Palmerへの非公式なファントリビュートであり、アーティスト、その遺族・権利者、および下記の企業とは一切関係ありません。

Moog、MinimoogはMoog Music Inc.の、Hammond、LeslieはSuzuki Musical Instrument Manufacturing Co., Ltd.の商標です。本プロジェクトでの言及はすべて楽器の歴史的文脈を示すためのものです。音源はサンプリングを一切使用せず、すべてWeb Audio上のシンセシスで生成しています。既存楽曲の再現・複製は行っていません。

## 軽量モード（非力な端末向け）

Android タブレットなど非力な端末では自動で軽量モードになります（画面の `MODE` ボタン、または `?perf=lite` / `?perf=full` で切り替え）。

- 音声バッファを大きく取り、標本化周波数を 24kHz に下げる（`?lat=` `?sr=` で変更可）
- リード・ベース・エフェクトも Tone.js の合成器を使わず、ブラウザ標準ノードで直接組む（コンプレッサーは曲線型のリミッターに、残響はモノラル型に）
- ドラム、オルガン、打鍵ノイズ、残響、コンプレッサーを Tone.js を介さずブラウザ標準のノードで直接組む
- ハイハットの金属音シンセを省き、ノイズ層で代える
- 画面は 30fps、光彩なし
- 横長のタッチ画面では、左にパネルと鍵盤、右に操作を並べて画面いっぱいに表示する

リードとベースの音色は通常モードと同じ Tone.js の合成器のままです。
