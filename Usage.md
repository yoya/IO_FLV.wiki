[[Home]] > [[利用方|Usage]]

# 利用方

プロパティとメソッドの一覧は [[機能|API]]、TagList や AMF0 の値の形は [[設計|Design]] にあります。

## flvdump.php

構造をダンプします。

```
% php vendor/yoya/io_flv/sample/flvdump.php -f input.flv
Signature:FLV Version:1 Audio:1 Video:1 DataOffset:9
[0] PreviousTagSize:0 Filter:0 TagType:18(ScriptTag)
  DataSize:135 Timestamp:0 StreamID:0
  Type:2(String) Value:onMetaData
  Type:8(ECMA array) Length:6
  Name:duration: Value:
    Type:0(Number) Value:2.5
  Name:width: Value:
    Type:0(Number) Value:320
(omit)
[3] PreviousTagSize:15 Filter:0 TagType:9(VideoTag)
  DataSize:14 Timestamp:40 StreamID:0
FrameType:1(key frame (AVC, seekable)) CodecID:7(AVC)
AVCPacketType:1 CompositionTime:80
             0  1  2  3  4  5  6  7   8  9  a  b  c  d  e  f  0123456789abcdef
0x00000000  00 00 00 05 65 88 84 00  10                           e           
[4] PreviousTagSize:25 Filter:0 TagType:8(AudioTag)
  DataSize:8 Timestamp:23 StreamID:0
SoundFormat:10(AAC) SoundRate:3(44 kHz)
SoundSize:1(16-bit samples) SoundType:1(Stereo sound)
AACPacketType:1
             0  1  2  3  4  5  6  7   8  9  a  b  c  d  e  f  0123456789abcdef
0x00000000  21 10 05 20 a4 1b                                 !               
```

`-h` を付けると、ヘッダ、各タグ (PreviousTagSize からタグの終わりまで)、最後の PreviousTagSize のバイト列を、ファイル内の位置で 16 進ダンプします (音声・動画の先頭 16 バイトのダンプはそのまま出ます)。

```
% php vendor/yoya/io_flv/sample/flvdump.php -h -f av.flv
Signature:FLV Version:1 Audio:1 Video:1 DataOffset:9
             0  1  2  3  4  5  6  7   8  9  a  b  c  d  e  f  0123456789abcdef
0x00000000  46 4c 56 01 05 00 00 00  09                       FLV      
[0] PreviousTagSize:0 Filter:0 TagType:18(ScriptTag)
  DataSize:123 Timestamp:0 StreamID:0
(略)
[1] PreviousTagSize:134 Filter:0 TagType:9(VideoTag)
  DataSize:16 Timestamp:0 StreamID:0
FrameType:1(key frame (AVC, seekable)) CodecID:7(AVC)
AVCPacketType:0 CompositionTime:0
             0  1  2  3  4  5  6  7   8  9  a  b  c  d  e  f  0123456789abcdef
0x00000000  01 64 00 1e ff e1 00 00  01 00 00                  d              
             0  1  2  3  4  5  6  7   8  9  a  b  c  d  e  f  0123456789abcdef
0x00000090           00 00 00 86 09  00 00 10 00 00 00 00 00                  
0x000000a0  00 00 17 00 00 00 00 01  64 00 1e ff e1 00 00 01          d       
0x000000b0  00 00                                               
(略)
PreviousTagSize:14
             0  1  2  3  4  5  6  7   8  9  a  b  c  d  e  f  0123456789abcdef
0x00000120                                                00                  
0x00000130  00 00 0e                                             
```

## flvrebuild.php

読んで `build()` し直した FLV を標準出力に書きます。変更していないので、元と同じバイト列になります。

```
% php vendor/yoya/io_flv/sample/flvrebuild.php -f av.flv > out.flv
% cmp av.flv out.flv && echo same
same
```

読み込みが途中で止まるファイルでは、メッセージを標準エラーに出して終了コード 1 で終わります (読み込みの例外も標準エラーに出ます)。

```
% php vendor/yoya/io_flv/sample/flvrebuild.php -f object.flv 2>&1 >/dev/null | tail -1
#4 {main}build: parse stopped at tag 1: Unknown Type:3(Object)
```

## タグの一覧

```php
require_once 'IO/FLV.php';

$flv = new IO_FLV();
$flv->parse(file_get_contents('input.flv'));
foreach ($flv->TagList as $tag) {
    echo IO_FLV::getTagName($tag["TagType"]), " time:", $tag["Timestamp"];
    if (isset($tag["VideoTag"])) {
        $video = $tag["VideoTag"];
        echo " codec:", IO_FLV_Tag_Video::getVideoCodecIDName($video->CodecID);
        echo " bytes:", strlen($video->Data);
    } elseif (isset($tag["AudioTag"])) {
        $audio = $tag["AudioTag"];
        echo " format:", IO_FLV_Tag_Audio::getAudioFormatName($audio->SoundFormat);
        echo " bytes:", strlen($audio->SoundData);
    } elseif (isset($tag["ScriptTag"])) {
        $script = $tag["ScriptTag"];
        echo " ", $script->Name["Value"];             // onMetaData
        foreach ($script->Value["Value"] as $prop) {  // ECMA array
            echo " ", $prop["Name"], "=", $prop["Value"]["Value"];
        }
    }
    echo "\n";
}
```

```
ScriptTag time:0 onMetaData duration=2.5 width=320 height=240 videocodecid=7 audiocodecid=10 encoder=test
VideoTag time:0 codec:AVC bytes:11
AudioTag time:0 format:AAC bytes:2
VideoTag time:40 codec:AVC bytes:9
AudioTag time:23 format:AAC bytes:6
```

## onMetaData を読む

AMF0 の値を PHP の値に直してから使います。

```php
require_once 'IO/FLV.php';

// AMF0 の値 (["Type" => ..., "Value" => ...]) を PHP の値に直す
function amf2php($v) {
    if ($v["Type"] === 8) {  // ECMA array
        $a = [];
        foreach ($v["Value"] as $prop) {
            $a[$prop["Name"]] = amf2php($prop["Value"]);
        }
        return $a;
    }
    return $v["Value"];
}

$flv = new IO_FLV();
$flv->parse(file_get_contents('input.flv'));
foreach ($flv->TagList as $tag) {
    if (isset($tag["ScriptTag"]) && $tag["ScriptTag"]->Name["Value"] === "onMetaData") {
        $meta = amf2php($tag["ScriptTag"]->Value);
        echo $meta["width"], "x", $meta["height"], " ", $meta["duration"], "sec\n";
    }
}
```

```
320x240 2.5sec
```

## キーフレームの時刻

時刻は `Timestamp` (下位 24 ビット) と `TimestampExtended` (上位 8 ビット) を合わせたミリ秒です。

```php
require_once 'IO/FLV.php';

$flv = new IO_FLV();
$flv->parse(file_get_contents('input.flv'));
foreach ($flv->TagList as $tag) {
    if (isset($tag["VideoTag"]) && $tag["VideoTag"]->FrameType === 1) {
        $video = $tag["VideoTag"];
        if ($video->CodecID === 7 && $video->AVCPacketType !== 1) {
            continue;  // AVC の sequence header などは飛ばす
        }
        $time = ($tag["TimestampExtended"] << 24) | $tag["Timestamp"];  // ミリ秒
        echo "keyframe: {$time}ms\n";
    }
}
```

```
keyframe: 40ms
```

## 最後まで読めたか確かめる

タグの途中で例外が起きても `parse()` は例外を投げず、そこまでのタグを残して終わります ([[設計|Design]] の「エラー」)。
最後まで読めたかは、タグの大きさを足してファイルの大きさと比べると分かります。

```php
require_once 'IO/FLV.php';

$data = file_get_contents($argv[1]);
$flv = new IO_FLV();
$flv->parse($data);
$end = $flv->DataOffset;
foreach ($flv->TagList as $tag) {
    $end += 4 + 11 + $tag["DataSize"];  // PreviousTagSize + タグヘッダ + 中身
}
$end += 4;                              // 最後の PreviousTagSize
if ($end < strlen($data)) {
    echo "stopped at offset $end (".count($flv->TagList)." tags)\n";
} else {
    echo "all ".count($flv->TagList)." tags\n";
}
```

```
% php check.php input.flv
all 5 tags
% php check.php keyframes-object.flv 2>/dev/null
stopped at offset 13 (0 tags)
```

2 つ目は、onMetaData に Object (未対応) を含むファイルです。

## 書き換えて書き出す

onMetaData の `encoder` の文字列を書き換えて、別のファイルに書き出します。DataSize と次のタグの PreviousTagSize は `build()` が計算し直します。

```php
require_once 'IO/FLV.php';

$flv = new IO_FLV();
$flv->parse(file_get_contents('av.flv'));
foreach ($flv->TagList[0]["ScriptTag"]->Value["Value"] as $i => $prop) {
    if ($prop["Name"] === "encoder") {
        $flv->TagList[0]["ScriptTag"]->Value["Value"][$i]["Value"]["Value"] = "IO_FLV build";
    }
}
file_put_contents('out.flv', $flv->build());
```

```
% php sample/flvdump.php -f out.flv
(略)
[0] PreviousTagSize:0 Filter:0 TagType:18(ScriptTag)
  DataSize:127 Timestamp:0 StreamID:0
(略)
  Name:encoder: Value:
    Type:2(String) Value:IO_FLV build
[1] PreviousTagSize:138 Filter:0 TagType:9(VideoTag)
(略)
```

元の av.flv では DataSize:123、PreviousTagSize:134 です。
