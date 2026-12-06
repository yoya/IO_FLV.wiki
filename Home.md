# 紹介

IO_FLV は、FLV (Flash Video) ファイルを解釈してダンプする PHP ライブラリです。
ヘッダとタグ (音声・動画・スクリプトデータ) の列を読み、onMetaData などのスクリプトデータ (AMF0) を値に直します。
ビット単位の読み込みに [IO_Bit](https://github.com/yoya/IO_Bit) を使っています。

ライセンスは MIT です。

# 概要

## インストール

```
% composer require yoya/io_flv
```

## できること

- FLV ヘッダ (バージョン、音声・動画の有無) とタグの列を読む
- 音声タグ: SoundFormat (MP3, AAC など)、サンプリングレート、サンプルサイズ、モノラル・ステレオ、AAC の AACPacketType
- 動画タグ: FrameType、CodecID (Sorenson H.263, VP6, AVC など)、AVC の AVCPacketType と CompositionTime
- スクリプトデータタグ: onMetaData などを AMF0 の値として読む
- 音声・動画の中身はバイト列のまま取り出せる (デコードはしない)
- 構造のダンプ (`sample/flvdump.php`)。`-h` でヘッダ・各タグのバイト列も 16 進ダンプで出す
- 読んだ内容を書き換えて FLV に書き出す (`build()`、`sample/flvrebuild.php`)。DataOffset、DataSize、PreviousTagSize は計算し直す

# ページ一覧

| ページ | 内容 |
|---|---|
| [設計](https://github.com/yoya/IO_FLV/wiki/Design) | クラスの構成、TagList と AMF0 の値の形、エラー時の挙動、書き出しの流れ、既知の制限 |
| [利用方](https://github.com/yoya/IO_FLV/wiki/Usage) | flvdump.php (`-h` を含む)、flvrebuild.php、タグの一覧・onMetaData・キーフレームの時刻を読むコード例、書き換えて書き出す例 |
| [機能](https://github.com/yoya/IO_FLV/wiki/API) | クラスごとのプロパティとメソッド (`build()` を含む)、サンプルの一覧 |
| [FLV](https://github.com/yoya/IO_FLV/wiki/FLV) | FLV の形式 (ヘッダ、タグ、音声・動画・スクリプトデータ) の図解 |
| [FLV 形式](https://github.com/yoya/IO_FLV/wiki/Format) | FLV の構造の解説 (入門から実務まで、図付き) |

# 関連ライブラリ

| ライブラリ | 関係 |
|---|---|
| [IO_Bit](https://github.com/yoya/IO_Bit/wiki) | バイト・ビット単位で読み書きする土台のライブラリ |
| [IO_VP6](https://github.com/yoya/IO_VP6/wiki) | FLV の映像コーデックの 1 つ |
| [IO_F4V](https://github.com/yoya/IO_F4V/wiki) | 同じ Flash Video の、MP4 (ISOBMFF) 形式のほう |
| [IO_SWF](https://github.com/yoya/IO_SWF/wiki) | 同じ Flash の形式 |

ほかの動画の形式: [IO_ISOBMFF](https://github.com/yoya/IO_ISOBMFF/wiki), [IO_HEVC](https://github.com/yoya/IO_HEVC/wiki), [IO_AV1](https://github.com/yoya/IO_AV1/wiki), [IO_Matroska](https://github.com/yoya/IO_Matroska/wiki)。IO_* の全体は [IO_Bit の Wiki](https://github.com/yoya/IO_Bit/wiki) の一覧にあります。

# テスト

```
% php tests/run.php
```

依存の無い回帰テストです。失敗すると終了コード 1 を返します。
