## API

```js
var ZLib = {
  //"deflate": // TODO: impl
    "inflate": ZLib_inflate  // ZLib.inflate(source:Uint8Array, options:Object = {}):Uint8Array
};
```


## ZLib.inflate

ZLib.inflate(source:Uint8Array, options:Object = {}):Uint8Array は、Uint8Array を受け取りデコードしたデータを新しい Uint8Array として返します。

options に指定可能な値は以下の通りです。

| keyword                        |                     |
|--------------------------------|---------------------|
| options.verify:Boolean = false | チェックサムを計算します |
| options.bufferSize:Integer = 0x8000 | デコードに使用するバッファサイズを指定します |