# socket.io の使い方

以下のようにモジュールの読み込み等の設定をしている前提で話す．

サーバーサイドのjavascript上
```javascript
const app = express();
const server = http.Server(app);
const io = socketIO(server);
```

クライアントサイドのjavascript上
```javascript
const socket = io();
```

## 1. イベントの送り方

### 1.1. サーバからクライアント全体に送る

![](wiki/images/wiki_server_to_all_clients.png)

* サーバーサイドのjavascript上で以下のように書けば良い．

```javascript
io.sockets.emit('クライアントに送る際のイベント名', ${データ})
```

### 1.2. サーバーから特定のクライアントに送る

![](wiki/images/wiki_server_to_client.pdf)

* サーバーサイドのjavascript上で以下のようにクライアントから送られてきたイベントに応答する形で書けば良い．
* ソケットIDを取得するために`io.on('connection', function(socket){})`の関数処理内に記述する．
* `io.to(${送りたいクライアントのソケットID}).emit()`を用いる．

```javascript
io.on('connection', function(socket) {
    socket.on('クライアントから送られてきたイベント名', function(data) {
        io.to(socket.id).emit('特定のクライアントに送るイベント名', ${データ})
    });
};
```

### 1.3. クライアントからサーバーに送る

![](wiki/images/wiki_client_to_server.pdf)

* クライアントサイドのjavascript上で以下のように書けば良い．
* 主な使い方としては，`$(document).on(event => )`等のイベント処理内に書くことが多い．

```javascript
socket.emit('サーバーに送るイベント名', ${データ})
```

## 2. イベントの受け取り方

### 2.1. サーバーがクライアントから受け取る

![](wiki/images/wiki_client_to_server.pdf)

* サーバーサイドのjavascript上で以下のように書けば良い．
* `io.on('connection', function(socekt) {})`内にイベント処理一覧を`socket.on()`で登録していく．

```javascript
io.on('connection', function(socket) {
    socket.on('クライアントから受け取るイベント名', function(data) {
        // 処理
    });
};
```

### 2.2. クライアントがサーバーから受け取る

![](wiki/images/wiki_server_to_client.pdf)

* クライアントサイドのjavascript上で以下のように書けば良い．

```javascript
socket.on('クライアントから受け取るイベント名', function(data) {
    // 処理
});
```

# モジュール化の方法

## クラスのモジュール化

今回はNode.jsを用いているので，以下のようにクライスファイルの最後に`module.exports = ${クラス名}`でモジュール化を行う．

```javascript
// classA.js

class ClassA {
    // static property
    static static_prop = new Array();

    constructor() {
        // コンストラクタ処理
    }
    methodA() {
        // メソッドA処理
    }
}

module.exports = ClassA;
```

インポートしたい場合は，インポートさせるファイルに以下のように書けば良い．

`require('')`にはインポートさせるファイルからの相対パスを書く(基本的に`'./'`や`'../'`のようにカレントディレクトリまたは親ディレクトリから書き始める必要あり)．

```javascript
// ClassAを用いたいスクリプト(例えばmain.js)

const ClassA = require('path/to/ClassA/file');

let classA = new ClassA();
```

## 関数群のモジュール化

```javascript
// utils.js

exports.add = function(a, b) {
  return a + b;
}
```

```javascript
// main.js

const utils = require('path/to/utils');

console.log(utils.add(1, 3)); // 4
```

# 参考資料

* [export/importとexports/require](https://qiita.com/kumagaias/items/c8e87bbea496a5351234)
* [CommonJSのモジュールシステムをおさらい](https://hysryt.com/archives/1542)
* [Static properties and methods](https://javascript.info/static-properties-methods)