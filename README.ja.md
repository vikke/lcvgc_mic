# lcvgc-mic

マイク入力からlcvgc DSLノートテキストを生成するCLIツール。

## 概要

`lcvgc-mic`は、オーディオ入力デバイス（マイク）からリアルタイムにピッチを検出し、lcvgc DSL形式のノートテキストに変換して標準出力に出力します。ライブコーディングやリアルタイム音楽入力のためのツールです。

## アーキテクチャ

```
マイク入力 → cpal (オーディオキャプチャ)
    → McLeod ピッチ検出 (NSDF + 放物線補間)
    → MIDI ノート変換
    → スケールフィルタ (オプション)
    → デュレーション量子化
    → DSL テキスト出力
```

### モジュール構成

| モジュール | 役割 |
|-----------|------|
| `pitch` | McLeodピッチ検出アルゴリズム (NSDF + 放物線補間) |
| `quantize` | 周波数→MIDI変換、MIDIノート名変換、デュレーション量子化 |
| `scale` | スケールフィルタ (メジャー、マイナー、ドリアン、ミクソリディアン、ペンタトニック) |

## インストール

```bash
cargo install --path .
```

## 使い方

```bash
# デフォルト設定で実行
lcvgc-mic

# デバイスを指定して実行
lcvgc-mic --device "USB Microphone"

# スケールフィルタ付きで実行
lcvgc-mic --scale "C major" --bpm 140 --grid "1/16"

# 利用可能なオーディオデバイスを一覧表示
lcvgc-mic --list-devices
```

## コマンドラインオプション

| オプション | デフォルト | 説明 |
|-----------|-----------|------|
| `--device <NAME>` | システムデフォルト | オーディオ入力デバイス名（部分一致） |
| `--sample-rate <HZ>` | 44100 | サンプルレート (Hz) |
| `--buffer-size <SAMPLES>` | 1024 | オーディオバッファサイズ (サンプル数) |
| `--grid <GRID>` | 1/8 | 量子化グリッド: "1/4", "1/8", "1/16" |
| `--bpm <BPM>` | 120.0 | テンポ (BPM) |
| `--scale <SCALE>` | なし | スケールフィルタ (例: "C major", "A minor") |
| `--list-devices` | - | 利用可能な入力デバイスを一覧表示 |

## 出力形式

DSLノート形式: `<ノート名>:<オクターブ>:<デュレーション>`

例:
- `c:4:8` — C4、8分音符
- `a:4:4` — A4、4分音符
- `d#:5:16` — D#5、16分音符

## 対応スケール

- Major (メジャー)
- Minor (マイナー)
- Dorian (ドリアン)
- Mixolydian (ミクソリディアン)
- Pentatonic (ペンタトニック)

## 関連プロジェクト

lcvgc_mic は以下のプロジェクトと連携して動作します:

- [lcvgc](https://github.com/vikke/lcvgc) — ライブコーディングエンジン本体。lcvgc_mic が生成する DSL テキストを評価・再生するバックエンド
- [lcvgc.nvim](https://github.com/vikke/lcvgc.nvim) — Neovim プラグイン。エディタ上からlcvgcエンジンへの接続・評価・再生を行うフロントエンド
- [tree-sitter-cvg](https://github.com/vikke/tree-sitter-cvg) — lcvgc DSL（.cvgファイル）用の Tree-sitter 文法

## ライセンス

BSD 3-Clause License. 詳細は [LICENSE](LICENSE) を参照。
