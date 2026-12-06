[[Home]] > [[機能|API]]

# 機能

クラスごとのプロパティとメソッドの一覧です。TagList や AMF0 の値の形は [[設計|Design]]、コード例は [[利用方|Usage]] にあります。

## IO_FLV

| メソッド | 内容 |
|---|---|
| `parse($flvdata)` | FLV のデータを読む。シグネチャが `FLV` でなければ例外 |
| `build($opts = [])` | 読んだ内容から FLV を組み立てて、バイト列を返す ([[設計|Design]] の「書き出し」)。読み込みが途中で止まっていたときなどは例外 |
| `dump($opts = [])` | 構造を表示する。`$opts['hexdump']` が真なら、ヘッダ (DataOffset まで)、各タグ (PreviousTagSize、タグヘッダ、中身)、最後の PreviousTagSize のバイト列も 16 進ダンプで表示する |
| `IO_FLV::getTagName($tagType)` | TagType の名前 (`AudioTag`, `VideoTag`, `ScriptTag`, それ以外は `UnknownTag`) |
| `parseTag($bitin)` | タグを 1 個読む (`parse()` の中で使う) |

| プロパティ | 内容 |
|---|---|
| `Signature` | `"FLV"` |
| `Version` | バージョン (通常 1) |
| `TypeFlags` | 音声・動画の有無のフラグ (1 バイト) |
| `TypeFlagsAudio` / `TypeFlagsVideo` | 音声 (0x04) / 動画 (0x01) のフラグが立っているか (bool) |
| `DataOffset` | 最初のタグの位置 (ヘッダの大きさ、通常 9) |
| `TagList` | タグの配列 ([設計](https://github.com/yoya/IO_FLV/wiki/Design) の「TagList」) |

`build()` は `TypeFlags` の音声・動画のビットを `TypeFlagsAudio` / `TypeFlagsVideo` から作り、ほかのビットは `TypeFlags` のまま書きます。

## IO_FLV_Tag_Audio

| プロパティ | 内容 |
|---|---|
| `SoundFormat` | 音声の形式 (下表) |
| `SoundRate` | 0: 5.5 kHz, 1: 11 kHz, 2: 22 kHz, 3: 44 kHz |
| `SoundSize` | 0: 8 ビット, 1: 16 ビット |
| `SoundType` | 0: モノラル, 1: ステレオ |
| `AACPacketType` | AAC (SoundFormat 10) のときだけ。0: sequence header, 1: raw |
| `SoundData` | 残りの中身 (バイト列) |

| SoundFormat | 意味 |
|---|---|
| 0 | Linear PCM (プラットフォームのエンディアン) |
| 1 | ADPCM |
| 2 | MP3 |
| 3 | Linear PCM (リトルエンディアン) |
| 4, 5, 6 | Nellymoser (16 kHz モノラル, 8 kHz モノラル, その他) |
| 7, 8 | G.711 A-law, mu-law |
| 10 | AAC |
| 11 | Speex |
| 14 | MP3 8 kHz |
| 15 | 機器固有 |

| メソッド | 内容 |
|---|---|
| `parse($bitin, $dataSize)` / `dump()` | 読む / 表示する |
| `build()` | 中身のバイト列を返す (AAC なら `AACPacketType` も書く) |
| `getAudioFormatName($format)` `getAudioRateName($rate)` `getAudioSizeName($size)` `getAudioTypeName($type)` | 値の名前 (static) |

## IO_FLV_Tag_Video

| プロパティ | 内容 |
|---|---|
| `FrameType` | 1: キーフレーム, 2: インターフレーム, 3: 破棄可能なインターフレーム (H.263), 4: 生成されたキーフレーム, 5: 情報・コマンド |
| `CodecID` | 2: Sorenson H.263, 3: Screen video, 4: On2 VP6, 5: On2 VP6 (アルファ付き), 6: Screen video version 2, 7: AVC |
| `AVCPacketType` | AVC (CodecID 7) のときだけ。0: sequence header, 1: NALU, 2: end of sequence |
| `CompositionTime` | AVC のときだけ。表示時刻のずれ (ミリ秒、符号付き 24 ビット) |
| `Data` | 残りの中身 (バイト列) |

| メソッド | 内容 |
|---|---|
| `parse($bitin, $dataSize)` / `dump()` | 読む / 表示する |
| `build()` | 中身のバイト列を返す (AVC なら `AVCPacketType` と `CompositionTime` も書く) |
| `getVideoFrameTypeName($type)` `getVideoCodecIDName($id)` | 値の名前 (static) |

## IO_FLV_Tag_Script

| プロパティ | 内容 |
|---|---|
| `Name` | 1 つ目の AMF0 の値 (onMetaData などの文字列) |
| `Value` | 2 つ目の AMF0 の値 (onMetaData なら ECMA array) |
| `_trailingData` | `Value` の後ろ、`DataSize` の内側に残るバイト列 (書き出しでそのまま書く) |

| メソッド | 内容 |
|---|---|
| `parse($bitin, $dataSize)` / `dump()` | 読む / 表示する |
| `build()` | `Name` と `Value` を AMF0 に符号化し直し、`_trailingData` を足したバイト列を返す |
| `buildScriptDataValue($data)` | AMF0 の値を 1 個バイト列にする。String や ECMA array の名前が 65535 バイトを超えると例外 |
| `parseScriptDataValue($bitin)` | AMF0 の値を 1 個読む |
| `parseScriptDataObjectProperty($bitin)` | ECMA array の要素 (名前と値) を 1 個読む |
| `dumpDataValue($data, $level = 0)` | AMF0 の値を表示する |
| `getScriptTypeName($type)` | AMF0 の型番号の名前 (static) |

## サンプル

| スクリプト | 内容 |
|---|---|
| `sample/flvdump.php [-h] -f <flvfile>` | 構造を表示する。`-h` でバイト列の 16 進ダンプも出す |
| `sample/flvrebuild.php -f <flvfile>` | 読んで `build()` した結果を標準出力に書く。`-f -` で標準入力から読む。例外のときはメッセージを標準エラーに出して終了コード 1 |
