[[Home]] > [[設計|Design]]

# 設計

使い方の例は [[利用方|Usage]]、プロパティとメソッドの一覧は [[機能|API]]、FLV の形式は [[FLV]] にあります。

## クラス

| クラス | 役割 |
|---|---|
| `IO_FLV` | 入口。ヘッダとタグの列 (`TagList`) を読む。`parse()`, `build()`, `dump()` |
| `IO_FLV_Tag_Audio` | 音声タグ (TagType 8) |
| `IO_FLV_Tag_Video` | 動画タグ (TagType 9) |
| `IO_FLV_Tag_Script` | スクリプトデータタグ (TagType 18) |
| `IO_Bit` (別パッケージ) | ビット単位の読み込み |

## TagList

`IO_FLV::parse()` は、ヘッダを読んだあと `DataOffset` に移り、タグを順に読んで `TagList` に入れます。
各要素は次のキーを持つ配列です。

| キー | 内容 |
|---|---|
| `PreviousTagSize` | 直前のタグの大きさ (最初のタグでは 0) |
| `Reserved` | タグヘッダ先頭の予約の 2 ビット (書き出しでそのまま書く) |
| `Filter` | 1 なら暗号化されたタグ (未対応) |
| `TagType` | 8: 音声, 9: 動画, 18: スクリプトデータ |
| `DataSize` | 中身の大きさ (バイト) |
| `Timestamp` / `TimestampExtended` | 時刻 (ミリ秒) の下位 24 ビット / 上位 8 ビット |
| `StreamID` | ストリーム ID (仕様では常に 0) |
| `AudioTag` / `VideoTag` / `ScriptTag` | `TagType` に応じたオブジェクト。それ以外の TagType では無い |
| `Data` | 音声・動画・スクリプトデータ以外の TagType のときだけ。中身のバイト列 |

## 音声タグ・動画タグ

先頭のバイトにある形式の情報 (音声は SoundFormat など、動画は FrameType と CodecID) をプロパティに読み、
AAC なら `AACPacketType`、AVC なら `AVCPacketType` と `CompositionTime` も読みます。
残りの中身は、音声は `SoundData`、動画は `Data` にバイト列のまま入れます。MP3 や AVC などのデコードはしません。

## スクリプトデータタグと AMF0 の値

スクリプトデータタグは、AMF0 の値を 2 つ (`Name` と `Value`) 読みます。onMetaData なら `Name` が文字列 `onMetaData`、`Value` が ECMA array です。

AMF0 の値は `["Type" => 型番号, "Value" => 値]` の配列です。

| Type | 名前 | Value |
|---|---|---|
| 0 | Number | float (8 バイトの倍精度浮動小数点数、ビッグエンディアン) |
| 1 | Boolean | 1 バイトの整数 (0 か 1) |
| 2 | String | 文字列 (長さは 16 ビット) |
| 5 | Null | `null` |
| 6 | Undefined | `null` |
| 7 | Reference | 16 ビットの整数 |
| 8 | ECMA array | `["Name" => 名前, "Value" => AMF0 の値]` の列 |
| 12 | Long string | 文字列 (長さは 32 ビット) |

Object (3), Strict array (10), Date (11) などは未対応で、例外になります。

# 実装詳細

## タグの位置

各タグは、中身を読み終えたあと、中身の先頭から `DataSize` 進んだ位置に移ります。
中身の解釈が `DataSize` より短くても長くても、次のタグの位置はずれません。
ファイル末尾の `PreviousTagSize` (4 バイト) は値としては読まず、最後のタグの後ろのバイト列として持ちます (書き出しで使います)。

## エラー

- シグネチャが `FLV` でないときだけ、`parse()` が例外を投げます。
- タグを読む途中で例外が起きると、その例外を標準エラーに出し、そこで読むのをやめます。それまでに読んだタグは `TagList` に残ります。
  `parse()` 自体は例外を投げないので、途中で止まったかどうかは `TagList` の数や位置から判断します ([[利用方|Usage]] に例があります)。
- `sample/flvdump.php` は、シグネチャが違うときはメッセージを標準エラーに出して終了コード 1 で終わります。

## ダンプ

`dump()` は、ヘッダ、各タグのヘッダ、タグの種類ごとの中身を表示します。
音声・動画タグは、中身の先頭 16 バイトを 16 進ダンプで表示します。
`TimestampExtended` は 0 でないときだけ表示します。

`dump(['hexdump' => true])` (flvdump.php の `-h`) では、さらにヘッダ (DataOffset まで)、各タグ (PreviousTagSize、11 バイトのタグヘッダ、中身) の後、最後の PreviousTagSize (`PreviousTagSize:N` の行を付けて) のバイト列を、元のファイルの位置で 16 進ダンプします。
`-h` を付けないときの表示は変わりません。

## 書き出し

`build()` は読んだ内容から FLV を組み立てます。

1. ヘッダを書く。DataOffset は 9 + (ヘッダと DataOffset の間にあったバイト列の長さ) にし、そのバイト列もそのまま書く。
2. タグごとに中身を作る。音声・動画は各プロパティと `SoundData` / `Data`、スクリプトデータは `Name` と `Value` を AMF0 に符号化し直したもの (+ `_trailingData`)、それ以外の TagType は `Data`。
3. PreviousTagSize (直前のタグの 11 + DataSize、最初は 0)、タグヘッダ (DataSize は中身の長さ)、中身を書く。
4. 最後の PreviousTagSize を計算して書き、その後ろにあったバイト列もそのまま書く。

変更しなければ、読んだファイルと同じバイト列になります (AMF0 の Number の NaN や -0 のビット列も同じになります)。
`parse()` が途中で読むのをやめたとき、タグの中身が DataSize を越えて読まれたとき、DataSize がデータの終わりを越えるとき、DataOffset が 9 より小さいときは、`build()` は例外を投げます。

# 既知の制限

- AMF0 の Object, Strict array, Date には対応していない。これを含むスクリプトデータタグ (`keyframes` を Object で持つ onMetaData など) があると、そのタグ以降は読まれない。
- Filter が 1 (暗号化) のタグがあると、そのタグ以降は読まれない。
- ECMA array は、先頭の要素数どおりに読んだあと終端 (`00 00 09`) を要求する。要素数が実際と違うと例外になる。
- Enhanced FLV (Enhanced RTMP による拡張。H.265、AV1、VP9 など) の拡張ヘッダは解釈しない。拡張ヘッダのある動画タグも先頭バイトを `FrameType` と `CodecID` として読むので、`FrameType:9 CodecID:0` のような誤った値になる (PacketType が 4 なら On2 VP6、7 なら AVC と表示され、7 のときは `AVCPacketType` と `CompositionTime` まで読むので `Data` が 4 バイト短くなる)。音声の拡張ヘッダ (SoundFormat 9) も、続くビットを `SoundRate` などとして読む。タグの区切りは `DataSize` で決まるので、タグの列は最後まで読める。
- 途中で読むのをやめても flvdump.php の終了コードは 0。
- flvdump.php は標準入力 (`-f -`) には対応していない (flvrebuild.php は対応している)。
- ダンプの `Audio:` `Video:` はフラグが立っていないと空になる (0 とは表示しない)。
- `build()` は PreviousTagSize を計算し直すので、PreviousTagSize が 11 + 直前のタグの DataSize になっていないファイルは、同じバイト列には戻らない。
- PHP 8.2 以降では動的プロパティの Deprecated メッセージが出る。`php -d error_reporting='E_ALL & ~E_DEPRECATED' ...` で消せる。
