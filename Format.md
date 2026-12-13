[[Home]] > [[FLV 形式|Format]]

# FLV 形式

FLV (Flash Video) ファイルの中身がどう並んでいるかを、段階を追って説明します。
はじめての人は「レベル 1」から、形式を知っていて IO_FLV で読みたい人は「レベル 3」から読んでください。
IO_FLV での読み方は [[設計|Design]] と [[利用方|Usage]] に、以前からある形式の図は [[FLV]] にあります。

| レベル | 対象 | 内容 |
|---|---|---|
| 1. 入門 | FLV を見たことがある人 | FLV とは何か、全体の形 |
| 2. 基礎 | バイナリを読んでみたい人 | ヘッダとタグ、実際のバイト列 |
| 3. 詳細 | パーサを書く・直す人 | タグヘッダ、TagType の全一覧、時刻、特別な値、音声・動画・スクリプトデータのフィールドと全部の値 (SoundFormat 16、FrameType 16、CodecID 16、AMF0 の型 18) |
| 4. 実務 | 実際のファイルを扱う人 | 読む順序、Enhanced FLV (PacketType、FourCC など)、暗号化 (Annex F)、FFmpeg の癖、落とし穴、仕様書の誤り・食い違い、安全と脆弱性、道具、うんちく |

例に使う `sample.flv` は、FFmpeg で作った 0.2 秒の動画 (H.264、64×48、10 fps) と音声 (AAC、44.1 kHz、モノラル) の 4059 バイトのファイルです。

# レベル 1: 入門

## FLV とは

FLV は、Macromedia (のちに Adobe) の Flash Player で動画を流すための形式です。2000 年代には YouTube やニコニコ動画などの動画サイトで広く使われました。
Flash Player は 2020 年で終わりましたが、FLV のタグの形は配信の RTMP と同じなので、ライブ配信 (配信ソフトから配信サーバへ送る部分など) ではいまも使われています。

仕様は Adobe の「Video File Format Specification」の付録 E (版 10.1、2010 年 8 月) にあります。同じ文書の本文は F4V という別の形式 (MP4 と同じ ISO の箱の形式) で、FLV とは中身がまったく違います。

## 全体の形

FLV は、9 バイトのヘッダの後に「タグ」が並ぶだけの単純な形です。タグには音声、動画、スクリプトデータ (メタデータ) の 3 種類があり、時刻を持っています。

![FLV ファイルの全体像](https://raw.githubusercontent.com/wiki/yoya/IO_FLV/images/flv-overview.svg)

1. **FLV ヘッダ**: シグネチャ `FLV`、版、音声・動画があるかどうか。
2. **タグの列**: 各タグの前に、直前のタグの大きさ (PreviousTagSize) が 4 バイトで入ります。最初は 0 です。
3. 最初のタグは、たいてい `onMetaData` という名前のスクリプトデータタグで、長さ、幅と高さ、コーデックなどが入っています。

前から読むだけで再生できるので、ファイルを作りながら送る (配信する) のに向いています。

# レベル 2: 基礎

## 数はビッグエンディアン

2〜4 バイトの数は、上の桁のバイトが先に来ます (ビッグエンディアン)。たとえば `00 00 01 17` は 0x117 = 279 です。
同じ Adobe の SWF はリトルエンディアンなので、混同に気を付けます。

## 実際のバイト列

`sample.flv` を `xxd` で見ると、先頭はこうなっています。

```
00000000: 464c 5601 0500 0000 0900 0000 0012 0001  FLV.............
00000010: 0c00 0000 0000 0000 0200 0a6f 6e4d 6574  ...........onMet
00000020: 6144 6174 6108 0000 000c 0008 6475 7261  aData.......dura
```

- 0 バイト目から `46 4c 56` (`FLV`)、版 `01`、フラグ `05` (音声と動画がある)、ヘッダの大きさ `00 00 00 09` (9) です。
- 9 バイト目の `00 00 00 00` が最初の PreviousTagSize (0) です。
- 13 バイト目からが最初のタグです。`12` (18 = スクリプトデータ)、大きさ `00 01 0c` (268)、時刻 `00 00 00` と `00`、StreamID `00 00 00` の 11 バイトのタグヘッダの後に、中身が続きます。
- 中身は AMF0 という形式の値で、`02` (文字列) `00 0a` (10 文字) `onMetaData`、続いて `08` (ECMA array) `00 00 00 0c` (12 個) です。

次のタグ (動画) の手前はこうです。

```
00000120: 0000 0009 0000 0117 0900 0029 0000 0000  ...........)....
00000130: 0000 0017 0000 0000 0142 c00a ffe1 0015  .........B......
```

- `00 00 09` は onMetaData の終わりの印です。
- `00 00 01 17` (279) が PreviousTagSize で、直前のタグの大きさ 11 + 268 です。
- `09` (動画) のタグヘッダの後の `17` が動画の情報 (キーフレーム、AVC)、`00` が AVC の種類 (設定)、`00 00 00` が時刻の補正です。

## IO_FLV で見る

`sample/flvdump.php` は、ヘッダとタグを順に表示します ([[利用方|Usage]])。
PHP 8.2 以降では Deprecated のメッセージが出るので、ここでは `-d error_reporting='E_ALL & ~E_DEPRECATED'` を付けています。

```
% php sample/flvdump.php -f sample.flv
Signature:FLV Version:1 Audio:1 Video:1 DataOffset:9
[0] PreviousTagSize:0 Filter:0 TagType:18(ScriptTag)
  DataSize:268 Timestamp:0 StreamID:0
  Type:2(String) Value:onMetaData
  Type:8(ECMA array) Length:12
  Name:duration: Value:
    Type:0(Number) Value:0.223
  Name:width: Value:
    Type:0(Number) Value:64
(略)
[1] PreviousTagSize:279 Filter:0 TagType:9(VideoTag)
  DataSize:41 Timestamp:0 StreamID:0
FrameType:1(key frame (AVC, seekable)) CodecID:7(AVC)
AVCPacketType:0 CompositionTime:0
             0  1  2  3  4  5  6  7   8  9  a  b  c  d  e  f  0123456789abcdef
0x00000000  01 42 c0 0a ff e1 00 15  67 42 c0 0a da 11 ec 04   B      gB      
[2] PreviousTagSize:52 Filter:0 TagType:8(AudioTag)
  DataSize:7 Timestamp:0 StreamID:0
SoundFormat:10(AAC) SoundRate:3(44 kHz)
SoundSize:1(16-bit samples) SoundType:1(Stereo sound)
AACPacketType:0
             0  1  2  3  4  5  6  7   8  9  a  b  c  d  e  f  0123456789abcdef
0x00000000  12 08 56 e5 00                                      V             
(以下略)
```

`sample.flv` には 16 個のタグがあります (スクリプトデータ 1、動画 4、音声 11)。

# レベル 3: 詳細

## FLV ヘッダとタグヘッダ

![FLV ヘッダとタグヘッダのバイト配置](https://raw.githubusercontent.com/wiki/yoya/IO_FLV/images/flv-header.svg)

FLV ヘッダ:

| 位置 | 大きさ | 内容 | IO_FLV のプロパティ |
|---|---|---|---|
| 0 | 3 | シグネチャ `FLV` | `Signature` |
| 3 | 1 | 版 (1) | `Version` |
| 4 | 1 | フラグ。ビット 2 が音声あり、ビット 0 が動画あり、ほかは 0 | `TypeFlags`, `TypeFlagsAudio`, `TypeFlagsVideo` |
| 5 | 4 | DataOffset: ヘッダの大きさ (版 1 では 9) | `DataOffset` |

タグ (PreviousTagSize の 4 バイトの後):

| 位置 | 大きさ | 内容 | IO_FLV のキー |
|---|---|---|---|
| 0 | 2 ビット | 予約 (0) | 読み飛ばす |
| 0 | 1 ビット | Filter: 1 なら暗号化などの前処理が必要 | `Filter` |
| 0 | 5 ビット | TagType: 8 = 音声、9 = 動画、18 = スクリプトデータ | `TagType` |
| 1 | 3 | DataSize: タグヘッダの後ろの大きさ (タグ全体 − 11) | `DataSize` |
| 4 | 3 | Timestamp: 時刻 (ミリ秒) の下位 24 ビット | `Timestamp` |
| 7 | 1 | TimestampExtended: 時刻の上位 8 ビット | `TimestampExtended` |
| 8 | 3 | StreamID (常に 0) | `StreamID` |
| 11 | DataSize | 種類ごとのヘッダと中身 | `AudioTag` / `VideoTag` / `ScriptTag` |

時刻は、最初のタグを 0 としたミリ秒で、上位 8 ビットと合わせて 32 ビットの符号付きの数です。24 ビットだけでは約 4 時間 39 分で一周します。

![Timestamp と TimestampExtended](https://raw.githubusercontent.com/wiki/yoya/IO_FLV/images/flv-timestamp.svg)

### TagType の全一覧

TagType は 5 ビットなので 0〜31 です。

| TagType | 意味 | 出典 | IO_FLV |
|---|---|---|---|
| 8 | 音声 | 仕様書 v10.1 | 解釈する (`AudioTag`) |
| 9 | 動画 | 仕様書 v10.1 | 解釈する (`VideoTag`) |
| 15 | AMF3 で書いたスクリプトデータ | Enhanced RTMP | 生のまま (`UnknownTag`、`Data` に入る) |
| 18 | スクリプトデータ (AMF0) | 仕様書 v10.1 | 解釈する (`ScriptTag`) |
| 0〜7、10〜14、16、17、19〜31 | 未定義 | | 生のまま (`UnknownTag`) |

Enhanced RTMP は、FLV の TagType を RTMP のメッセージの種類の番号と同じものとしています。RTMP では 8 が音声、9 が動画、18 が AMF0 のデータメッセージ、15 が AMF3 のデータメッセージです。`tests/data/av.flv` の最後のタグは TagType 15 で、IO_FLV は `TagType:15(UnknownTag)` と表示し、中身をバイト列のまま持ちます。

### 特別な値

| 場所 | 値 | 意味 |
|---|---|---|
| シグネチャ | `46 4C 56` | `FLV` |
| 版 | `01` | 仕様書 v10.1 の版は 1 だけ |
| DataOffset | 9 | 版 1 のヘッダの大きさ。これより大きいと、間に追加の領域がある (`audio.flv` は 13) |
| PreviousTagSize0 | 0 | ヘッダの直後の PreviousTagSize は常に 0 |
| 最初のタグの Timestamp | 0 | 仕様書は「最初のタグは常に 0」としている |
| StreamID | 0 | 常に 0 |
| Filter | 1 | 前処理 (暗号化の解除) が必要。下の「暗号化 (Annex F)」 |
| CompositionTime | SI24 | AVC の NAL ユニット (AVCPacketType 1) でだけ意味を持ち、ほかは 0。`av.flv` の `ff ff d8` は −40 ミリ秒 |
| 空の音声メッセージ | 長さ 0 | Enhanced RTMP は、ヘッダも無い空の音声を「無音」の合図としている |


## 音声タグ

![音声タグと動画タグの先頭バイトのビット配置](https://raw.githubusercontent.com/wiki/yoya/IO_FLV/images/flv-av-bits.svg)

先頭の 1 バイトに形式が入り、AAC のときだけ 1 バイト続きます。IO_FLV では `IO_FLV_Tag_Audio` のプロパティになります。

| ビット | 内容 | IO_FLV |
|---|---|---|
| 7〜4 | SoundFormat (下の表) | `SoundFormat` |
| 3〜2 | SoundRate: 0 = 5.5 kHz、1 = 11 kHz、2 = 22 kHz、3 = 44 kHz | `SoundRate` |
| 1 | SoundSize: 0 = 8 ビット、1 = 16 ビット (無圧縮の形式でだけ意味がある) | `SoundSize` |
| 0 | SoundType: 0 = モノラル、1 = ステレオ | `SoundType` |
| (次の 1 バイト) | AACPacketType: 0 = 設定 (AudioSpecificConfig)、1 = 音声のデータ | `AACPacketType` |

残りは `SoundData` にバイト列のまま入ります。

![SoundFormat と CodecID の使われ方](https://raw.githubusercontent.com/wiki/yoya/IO_FLV/images/flv-codec-space.svg)

| SoundFormat | 形式 | 補足 | IO_FLV |
|---|---|---|---|
| 0 | リニア PCM (作った環境のエンディアン) | 16 ビットの並びが作った機械次第なので、仕様書は使うべきでないとしている | 名前を表示 |
| 1 | ADPCM | | 名前を表示 |
| 2 | MP3 | | 名前を表示 |
| 3 | リニア PCM (リトルエンディアン) | 8 ビットは符号なし、16 ビットは符号付き | 名前を表示 |
| 4 | Nellymoser 16 kHz モノラル | SoundRate と SoundType は無視される | 名前を表示 |
| 5 | Nellymoser 8 kHz モノラル | 同上 | 名前を表示 |
| 6 | Nellymoser | ほかのサンプリングレート | 名前を表示 |
| 7 | G.711 A-law | 仕様書は「reserved」とも書く | 名前を表示 |
| 8 | G.711 μ-law | 同上 | 名前を表示 |
| 9 | 予約 | Enhanced RTMP では ExHeader (FourCC で形式を示す) | `reserved` と表示 |
| 10 | AAC | Flash Player 9.0.115.0 以降 | 名前を表示、AACPacketType も読む |
| 11 | Speex | Flash Player 10 以降。16 kHz モノラルで、SoundRate 0、SoundSize 1、SoundType 0 にする | 名前を表示 |
| 12、13 | 未定義 | Enhanced RTMP でも予約 | `UnknownFormat` |
| 14 | MP3 8 kHz | 仕様書は「reserved」とも書く | 名前を表示 |
| 15 | 機器固有の音声 | 同上 | 名前を表示 |

AACPacketType は 0 = 設定 (AudioSpecificConfig)、1 = 生の AAC のフレームです。仕様書は、この AudioSpecificConfig は MP4 の `esds` 箱の中身とは違う、と注意しています。

AAC では SoundRate を 3、SoundType を 1 にする決まりで、本当のサンプリングレートとチャンネル数は AAC の設定 (AudioSpecificConfig) から取ります。`sample.flv` もモノラルですが `SoundType:1(Stereo sound)` と出ます。

## 動画タグ

先頭の 1 バイトに種類とコーデックが入り、AVC (H.264) のときだけ 4 バイト続きます。IO_FLV では `IO_FLV_Tag_Video` のプロパティになります。

| ビット・位置 | 内容 | IO_FLV |
|---|---|---|
| 7〜4 | FrameType: 1 = キーフレーム、2 = インターフレーム、3 = 捨ててよいインターフレーム (H.263 のみ)、4 = サーバが作ったキーフレーム、5 = 情報・コマンド | `FrameType` |
| 3〜0 | CodecID (下の表) | `CodecID` |
| (次の 1 バイト) | AVCPacketType: 0 = 設定 (AVCDecoderConfigurationRecord)、1 = NAL ユニット、2 = シーケンスの終わり | `AVCPacketType` |
| (次の 3 バイト) | CompositionTime: 表示時刻の補正 (ミリ秒、符号付き) | `CompositionTime` |

残りは `Data` にバイト列のまま入ります。

FrameType は 4 ビットで、仕様書が決めているのは 1〜5 です。0 と 6〜15 は未定義で、IO_FLV は `UnknownFrameType` と表示します。FrameType 5 (情報・コマンド) のときは、中身の 1 バイトが 0 = クライアント側のシークの開始、1 = シークの終わりです (Enhanced RTMP の VideoCommand)。

| CodecID | コーデック | 出典 | IO_FLV |
|---|---|---|---|
| 0、1 | 未定義 | | `UnknownCodecID` |
| 2 | Sorenson H.263 | 仕様書 v10.1 | 名前を表示 |
| 3 | Screen video | 仕様書 v10.1 | 名前を表示 |
| 4 | On2 VP6 | 仕様書 v10.1 | 名前を表示 |
| 5 | On2 VP6 (アルファ付き) | 仕様書 v10.1 | 名前を表示 |
| 6 | Screen video 版 2 | 仕様書 v10.1 | 名前を表示 |
| 7 | AVC (H.264) | 仕様書 v10.1 | 名前を表示、AVCPacketType と CompositionTime も読む |
| 8 | RealH263 | FFmpeg (`flv.h`) のみ | `UnknownCodecID` |
| 9 | MPEG-4 Part 2 | FFmpeg のみ | `UnknownCodecID` |
| 10、11 | 未定義 | | `UnknownCodecID` |
| 12 | HEVC (X_HEVC) | FFmpeg のみ。`flv.h` は「標準でない拡張だが実際に使われている」と注記 | `UnknownCodecID` |
| 13〜15 | 未定義 | | `UnknownCodecID` |

AVCPacketType は 0 = 設定、1 = NAL ユニット、2 = シーケンスの終わりで、3〜255 は未定義です。

AVC の設定 (AVCPacketType 0) は MP4 の `avcC` 箱と同じ中身で、NAL ユニットは 4 バイトなどの長さを前に付けた形 (スタートコードでない形) です。
`sample.flv` の最初の動画タグの中身 `01 42 c0 0a ff e1 ...` は、版 1、プロファイル 66 (Baseline)、レベル 10 の設定です。

## スクリプトデータタグと AMF0

スクリプトデータタグの中身は、AMF0 の値が 2 つです。1 つ目は名前 (文字列、`onMetaData` など)、2 つ目は値 (ECMA array) です。
AMF0 の値は、1 バイトの型の後に、型ごとの中身が続きます。

| 型 | 名前 | 中身 | IO_FLV |
|---|---|---|---|
| 0 | Number | 8 バイトの倍精度浮動小数点数 (ビッグエンディアン) | 読む |
| 1 | Boolean | 1 バイト (0 以外が真) | 読む |
| 2 | String | 長さ 2 バイト + 文字列 | 読む |
| 3 | Object | (名前, 値) の列 + 終わりの印 `00 00 09` | 読まない (例外) |
| 4 | MovieClip | 予約。使われない | 読まない (例外) |
| 5 | Null | なし | 読む |
| 6 | Undefined | なし | 読む |
| 7 | Reference | 2 バイト (前に出た複合型の番号) | 読む |
| 8 | ECMA array | おおよその個数 4 バイト + (名前, 値) の列 + `00 00 09` | 読む |
| 9 | Object end | Object と ECMA array の終わりの印の一部 | 終わりの印としてだけ読む |
| 10 | Strict array | 個数 4 バイト + 値の列 (終わりの印なし) | 読まない (例外) |
| 11 | Date | 1970 年からのミリ秒 (8 バイト) + 時差 (分、2 バイト) | 読まない (例外) |
| 12 | Long string | 長さ 4 バイト + 文字列 | 読む |
| 13 | Unsupported | 送れない型の代わり。中身なし | 読まない (例外) |
| 14 | RecordSet | 予約。使われない | 読まない (例外) |
| 15 | XML document | 長さ 4 バイト + XML の文字列 | 読まない (例外) |
| 16 | Typed object | クラス名 (長さ 2 バイト + 文字列) + Object と同じ並び | 読まない (例外) |
| 17 | AVM+ | ここから先の値は AMF3 | 読まない (例外) |

型 4、14 は AMF0 の仕様書でも予約、型 17 は Flash Player 9 で AMF3 と一緒に足されたものです。FLV の仕様書 v10.1 の SCRIPTDATAVALUE が挙げる型は 0〜12 (4 は予約、9 は終わりの印) で、13 以降はありません。

(名前, 値) の名前は、型のバイトを持たない「長さ 2 バイト + 文字列」です。終わりの印 `00 00 09` は、長さ 0 の名前と型 9 (Object end marker) と読めます。

`onMetaData` によく入る名前は次のとおりです。

| 名前 | 内容 |
|---|---|
| `duration` | 長さ (秒) |
| `width`, `height` | 幅と高さ (ピクセル) |
| `framerate` | フレームレート |
| `videocodecid`, `audiocodecid` | CodecID と SoundFormat の値 |
| `videodatarate`, `audiodatarate` | ビットレート (kbps) |
| `audiosamplerate`, `audiosamplesize`, `stereo` | 音声の形式 |
| `filesize` | ファイルの大きさ |

`keyframes` (キーフレームの時刻と位置の表) は仕様の表にはありませんが、多くの道具が Object で書き込みます。

# レベル 4: 実務

## 読み方

1. ヘッダを読み、`DataOffset` の位置へ移ります (9 と決めつけない)。
2. PreviousTagSize (4 バイト) を読み、タグヘッダ (11 バイト) を読みます。
3. 中身を読んだ後は、中身の解釈がどこで終わったかにかかわらず、タグヘッダの後ろから `DataSize` 進んだ位置へ移ります。知らない TagType も同じように飛ばします。
4. 2 に戻ります。ファイルの最後には、最後のタグの PreviousTagSize が残ります。

PreviousTagSize を使うと、後ろから前へタグをたどれます。ファイルが壊れていないかの確認にも使えます (11 + DataSize と合うか)。

IO_FLV もこの順に読みます。ただし Filter が 1 のタグや、未対応の AMF0 の型を含むタグがあると、そこで読むのをやめます ([[設計|Design]])。

## Enhanced FLV

FLV の CodecID は 4 ビットしかなく、H.265 (HEVC) や AV1 を表せません。そこで Veovera が 2023 年に「Enhanced RTMP」の仕様をまとめ、FLV も広げました。FFmpeg や OBS などが対応しています。

- 動画の先頭バイトの最上位ビット (それまでの FrameType は 8 未満なので常に 0) を IsExHeader とします。
- IsExHeader が 1 のときは、下位 4 ビットを CodecID ではなく PacketType (0 = 設定、1 = フレーム、2 = 終わり、3 = 補正なしのフレーム、4 = メタデータ、5 = MPEG-2 TS 形式の設定) と読み、その後に 4 文字のコーデック名 (`hvc1`、`av01`、`vp09`) が続きます。
- その後の版 (v2) までに、音声 (AC-3、E-AC-3、Opus、FLAC) やマルチトラックの拡張も加わっています。

FFmpeg 9.0 で H.265 の FLV を作ると、最初の動画タグはこう始まります。

```
000000c0: 0000 0000 0000 9068 7663 3101 0408 0000  .......hvc1.....
```

`90` は IsExHeader 1、FrameType 1、PacketType 0 (設定) で、続く `68 76 63 31` が `hvc1` です。

IO_FLV は Enhanced FLV を知らないので、このタグを `FrameType:9(UnknownFrameType) CodecID:0(UnknownCodecID)` のように読みます。タグの区切りは `DataSize` で決まるので、タグの列は最後まで読めます。

### Enhanced RTMP の値の一覧

![動画タグの先頭バイトの 2 つの読み方](https://raw.githubusercontent.com/wiki/yoya/IO_FLV/images/flv-ex-video-header.svg)

v2 (文書の版 v2-2026-11-22-r2) で確かめた値です。

| 種類 | 値 |
|---|---|
| VideoPacketType | 0 SequenceStart (設定)、1 CodedFrames、2 SequenceEnd、3 CodedFramesX (CompositionTime を省いたフレーム)、4 Metadata (HDR の情報などを AMF で。映像のデータは無い)、5 MPEG2TSSequenceStart、6 Multitrack、7 ModEx |
| 動画の FourCC | `vp08` VP8、`vp09` VP9、`av01` AV1、`avc1` AVC、`hvc1` HEVC、`vvc1` VVC |
| SoundFormat 9 (ExHeader) の AudioPacketType | 0 SequenceStart、1 CodedFrames、2 SequenceEnd、3 予約、4 MultichannelConfig、5 Multitrack、6 予約、7 ModEx |
| 音声の FourCC | `ac-3` AC-3、`ec-3` E-AC-3、`Opus` Opus、`.mp3` MP3、`fLaC` FLAC、`mp4a` AAC |
| AvMultitrackType | 0 OneTrack、1 ManyTracks、2 ManyTracksManyCodecs |
| ModEx の種類 | 0 TimestampOffsetNano (ミリ秒の時刻に足すナノ秒の補正) |

FourCC の `Opus` と `fLaC` は大文字を含み、`.mp3` は先頭がピリオドです。

## 暗号化 (Annex F)

仕様書 v10.1 の Annex F は、Flash Media Rights Management Server (FMRMS) と Flash Access 2.0 のための暗号化を決めています。IO_FLV は Filter が 1 のタグを読むと例外を投げます。

- 暗号化の情報は `|AdditionalHeader` という名前のスクリプトデータタグに入ります。名前の先頭が縦棒なのは仕様書が注意しているとおりです。その中の EncryptionHeader の Version は 1 = FMRMS v1.x、2 = Flash Access 2.0 です。
- Filter が 1 のタグは、中身の前に EncryptionTagHeader があり、フィルタの名前が `Encryption` (全部暗号化) か `SE` (Selective Encryption、タグごとに暗号化するかを選ぶ) です。
- 暗号は AES-CBC で、IV は 16 バイト、詰め物は RFC 2630 の方式です。
- 版 2 では音声と動画のタグは全部 Filter を 1 にし、暗号化しないスクリプトデータは Filter を 0 にします。onMetaData を復号せずに読めるようにするためです。
- `tests/data/filter.flv` は Filter が 1 のタグを含み、IO_FLV はそこで止まります。

## FFmpeg の癖

FFmpeg の `libavformat/flvdec.c`、`flvenc.c`、`flv.h` で確かめたものです。

- スクリプトデータの名前は `onMetaData`、`onCuePoint`、`|RtmpSampleAccess` だけを解釈し、`onTextData` と `onCaptionInfo` は字幕として扱います。それ以外の名前は「Unknown type」として解釈しません。
- AMF0 の入れ子は深さ 16 (`MAX_DEPTH`) までで、それより深いとエラーを返します。「無限の再帰を防ぐための任意の上限」とコメントにあります。
- 形式の判定 (probe) で、DataOffset から 40 バイト先が `NGINX RTMP` なら、nginx-rtmp で録画した生配信のファイルとみなします。
- 優酷 (Youku) の KUX ファイルは、先頭が `KDK 00 00` で、FLV のデータは 0xE40000 バイト目から始まります。FFmpeg は `kux` という別の形式として読みます。
- `-flv_ignore_prevtag 1` で PreviousTagSize を無視し、DataSize だけでタグをたどります。
- 書き出しの `-flvflags` には `add_keyframe_index` (onMetaData に `keyframes` の Object を書き、中に `times` と `filepositions` の配列を入れる)、`no_sequence_end`、`no_metadata`、`no_duration_filesize` があります。
- CodecID 8、9、12 は FFmpeg だけの番号です (上の CodecID の表)。

## よくある落とし穴・互換性

- **時刻はタグの順に増えるとは限らない**: 音声と動画が交互に入るので、種類ごとに見ると増えていても、ファイルの順では前後します。`sample.flv` でも、最後の動画タグ (シーケンスの終わり、時刻 123) は時刻 209 の音声タグの後にあります。
- **AAC の SoundRate と SoundType を信じない**: AAC では常に 44 kHz・ステレオと書く決まりです。
- **onMetaData の値はあてにならないことがある**: 作る道具によって入る名前が違い、`duration` や `filesize` が 0 や古い値のこともあります (配信を録画したものなど)。
- **ECMA array の個数はおおよそ**: 仕様でも「おおよその個数」とされています。終わりの印 `00 00 09` まで読むのが確実です。IO_FLV は個数どおりに読んだ後で終わりの印を求めるので、個数が違うと読めません。
- **Object を含む onMetaData**: FFmpeg の `-flvflags add_keyframe_index` などで `keyframes` を書くと Object が入ります。IO_FLV はここで読むのをやめます (FFmpeg 9.0 で作ったファイルで確かめました)。
- **複数の音声・動画**: 仕様では音声と動画は 1 つずつまでです (Enhanced RTMP v2 のマルチトラックを除く)。

## 仕様書の誤り・食い違い

- SoundFormat の表は 7、8、14、15 に名前を付けた後で「Formats 7, 8, 14, and 15 are reserved」と書いています。9 は表の中で「reserved」です。
- AVCDecoderConfigurationRecord の説明に「avcC box in an MP4/FLV file」とあります。FLV に箱は無いので、MP4/F4V の誤りと読めます。
- E.5 節は onMetaData を「onMetadata」と書いています (小文字の d)。目次や NetStream のプロパティ名、実際のファイル (FFmpeg の出力など) は `onMetaData` です。暗号化の Annex F にも「onMetadata」があります。
- AMF0 の仕様書は、Date の時差 (time-zone) を予約とし、入れることも使うこともすべきでないとしていますが、FLV の仕様書の SCRIPTDATADATE は同じ 2 バイトを LocalDateTimeOffset (UTC からの分) としています。
- AMF0 の仕様書は、各ページのヘッダが「AMF 3 Specification」になっています。2.18 節の Typed Object の文法は、マーカーに typed-object-marker でなく object-marker を書いています。
- IO_FLV の `Script.php` は、型 7 (Reference) の読み出しの箇所のコメントが `// Boolean` になっています。読み方は UI16 で正しいです。

## 安全

- `DataSize` や AMF0 の長さ・個数は 24〜32 ビットの数です。ファイルの残りと照らしてから読み、巨大な領域を確保しないようにします。
- AMF0 の Object や ECMA array は入れ子にできるので、深さに上限を設けます。Reference (7) は前に出た値を指すので、輪にならないようにします。
- 音声・動画の中身はデコーダに渡ります。デコーダの脆弱性を突くデータが入っていることがあるので、信頼できないファイルはデコーダを最新に保って扱います。

FLV に関わる脆弱性の例です (説明は NVD による)。

| CVE | 内容 |
|---|---|
| CVE-2018-15822 | FFmpeg 2.8 までの `flvenc.c` の `flv_write_packet` が空の音声パケットを確かめず、アサーションで止まる |
| CVE-2013-7015 | FFmpeg 2.1 より前の Flash Screen Video (CodecID 3) のデコーダ `flashsv.c` が高さの値を正しく確かめず、配列の範囲外にアクセスする |

## 道具

| 道具 | 使い方 |
|---|---|
| `ffprobe -show_packets file.flv` | 音声・動画のパケットごとの時刻、大きさ、位置 (FFmpeg) |
| `ffprobe -show_format file.flv` | 全体の長さや大きさ |
| `ffmpeg -i in.mp4 -c copy out.flv` | MP4 などから再エンコードせずに FLV にする (コーデックが FLV で使えるもののとき) |
| `xxd file.flv` | バイト列をそのまま見る |
| `php sample/flvdump.php -f file.flv` | IO_FLV でヘッダとタグを順に出す |

## うんちく

- Enhanced RTMP の作業には、Adobe、Google、Twitch、FFmpeg・VideoLAN、OBS などが名を連ねています。v1 は 2023 年 3 月 23 日にベータが出て、2023 年 7 月 31 日の v1-2023-07-31-r1 で確定しました。
- 仕様書によると、AAC は Flash Player 9.0.115.0 から、Speex は Flash Player 10 から再生できます。
- 仕様書は、動画タグの中身は SWF の VideoFrame と同じ、音声タグの中身は SWF にもある形式なら DefineSound と同じだとしています。
- RTMP の「無音」のメッセージ (空の音声) は、Enhanced RTMP の文書が「これまで文書化されていなかった」と書いて説明しています。

## IO_FLV でどこまで読めるか

- ヘッダ、タグヘッダ、音声・動画の先頭のヘッダ (AAC と AVC の追加のバイトを含む)、スクリプトデータの AMF0 の値 (Object、Strict array、Date を除く) を読みます。
- 音声・動画の中身 (MP3、AAC、AVC など) は解釈せず、バイト列のまま持ちます。
- Filter が 1 (暗号化) のタグや、未対応の AMF0 の型を含むタグがあると、そこで読むのをやめます。
- Enhanced FLV の拡張ヘッダは解釈しません (上)。
- `build()` で書き出せます。DataOffset、DataSize、PreviousTagSize は計算し直します ([[設計|Design]] の「書き出し」)。

詳しくは [[設計|Design]] の「既知の制限」にあります。

## 最初のタグ位置は DataOffset + 4

`audio.flv` の DataOffset は 13 です。標準の 9 バイトのヘッダと 4 バイトの追加の領域の後、位置 13 に PreviousTagSize0 があり、最初のタグは位置 17 から始まります。タグの開始位置を 9 や 13 に決め打ちすると、追加の領域や PreviousTagSize をタグヘッダとして読んでしまいます。

タグの DataSize を n とすると、次の PreviousTagSize は `11 + n` です。タグヘッダの 11 バイトは含み、PreviousTagSize 自身の 4 バイトは含みません。今のタグから次のタグまでの距離は `11 + n + 4` になります。

[テストデータ生成コード](https://github.com/yoya/IO_FLV/blob/master/tests/data/make.php) · [テストの期待値](https://github.com/yoya/IO_FLV/blob/master/tests/run.php)

## 仕様

- Adobe Flash Video File Format Specification Version 10.1 の Annex E (FLV)、Annex F (FLV の暗号化) (2010 年。Adobe のサイトからは消えており、[Veovera が置いている写し](https://veovera.org/docs/legacy/video-file-format-v10-1-spec.pdf) がある)
- [Enhanced RTMP](https://github.com/veovera/enhanced-rtmp) (Veovera。Enhanced FLV を含む。値の一覧は [v2 の文書](https://github.com/veovera/enhanced-rtmp/blob/main/docs/enhanced/enhanced-rtmp-v2.md)、歴史は [v1 の文書](https://github.com/veovera/enhanced-rtmp/blob/main/docs/enhanced/enhanced-rtmp-v1.md))
- FFmpeg の [flvdec.c](https://github.com/FFmpeg/FFmpeg/blob/master/libavformat/flvdec.c)、[flvenc.c](https://github.com/FFmpeg/FFmpeg/blob/master/libavformat/flvenc.c)、[flv.h](https://github.com/FFmpeg/FFmpeg/blob/master/libavformat/flv.h)
- NVD: [CVE-2018-15822](https://nvd.nist.gov/vuln/detail/CVE-2018-15822)、[CVE-2013-7015](https://nvd.nist.gov/vuln/detail/CVE-2013-7015)
- AMF0: Adobe の Action Message Format (AMF 0) Specification
- ISO/IEC 14496-15 (AVCDecoderConfigurationRecord)、ISO/IEC 14496-3 (AudioSpecificConfig)
