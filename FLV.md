
- https://www.adobe.com/devnet/f4v.html

# FLV のファイル形式

![image](https://user-images.githubusercontent.com/26040/62857972-03ba4980-bd34-11e9-9b03-af0a26b1575f.png)


図は Filter:0 の場合です。Filter:1 では構造が違います。

## FLV ヘッダ

![image](https://user-images.githubusercontent.com/26040/62861451-7fb98f00-bd3e-11e9-9992-2f4465f296dc.png)

## FLV ファイルの本体
![image](https://user-images.githubusercontent.com/26040/62860845-7deecc00-bd3c-11e9-8554-adc9c9de2f00.png)

## FLV タグ

![image](https://user-images.githubusercontent.com/26040/62861396-51d44a80-bd3e-11e9-96c5-aae828ff8037.png)

### Audio タグ

![image](https://user-images.githubusercontent.com/26040/62866839-d62dca00-bd4c-11e9-8c92-0aea4caf54fd.png)

### Video タグ

![image](https://user-images.githubusercontent.com/26040/62916749-ad511780-bdd4-11e9-816f-aa4a0bde081f.png)

### Script タグ

- ScriptDataValue

![image](https://user-images.githubusercontent.com/26040/62916766-be018d80-bdd4-11e9-9560-a6786ba43768.png)

- ScriptDataValue

![image](https://user-images.githubusercontent.com/26040/62916886-26e90580-bdd5-11e9-8c49-580a799e3c40.png)

DOUBLE は IEEE 754 形式で、ビッグエンディアンです。

- ScriptDataValue - ECMA 配列

![image](https://user-images.githubusercontent.com/26040/62917381-fd30de00-bdd6-11e9-8cb4-583587f8e239.png)

