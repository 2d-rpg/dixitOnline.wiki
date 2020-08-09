Welcome to the dixitOnline wiki!

# 環境構築

今回の実装ではリアルタイム性のあるオンラインゲームの実装なので
Node.jsにあるSocket.IOを使う
そのためにNode.jsのインストールをしてもらう

homebrewは流石に入っていると思うのでそれ以降の話をする

## Node.jsのインストール
`homebrew`から`nodebrew`をインストール
```
brew install nodebrew
```
入っているかバージョン確認
```
nodebrew -v
```
`nodebrew`のsrcディレクトリを作成
```
mkdir -p ~/.nodebrew/src
```
安定版をインストール
```
nodebrew install-binary stable
```
入っているかバージョン確認
```
nodebrew ls
```
おそらく`v14.5.0`と出るはずなので，そうでない場合は適宜変更してそのバージョンを有効化
```
nodebrew use v14.5.0
```
`node`のパスを通し，`source`する
```
echo 'export PATH=$HOME/.nodebrew/current/bin:$PATH' >> ~/.zshrc
source ~/.zshrc
```
`node`バージョン確認
```
node -v
```
`v14.5.0`となっていればOK!

# ローカルでの試運転
このリポジトリをクローン
```
git clone https://github.com/2d-rpg/dixitOnline.git
cd dixitOnline
```
masterブランチからdevelopブランチに移動
```
git checkout develop
```
各自の開発ブランチ生成(`${yourname}`は`watanabe`or`yoshikawa`)
```
git checkout -b feature/${yourname}
```
リモートにpush
```
git push --set-upstream origin feature/${yourname}
```
(ローカル)サーバー起動
```
cd backend && npm install || node server.js
```
別ウィンドウでReactのdevelopmentサーバ起動
```
cd frontend && npm install || npm start
```
ブラウザから`localhost:3000`にアクセス

# 参考資料

- [MacにNode.jsをインストール](https://qiita.com/kyosuke5_20/items/c5f68fc9d89b84c0df09)
- [いまさら聞けないWebSocketとSocket.IOの基礎知識＆インストール](https://www.atmarkit.co.jp/ait/articles/1603/14/news015.html)
- [チャットアプリ開発に見る、Socket.IOの基本ライブラリの使い方](https://www.atmarkit.co.jp/ait/articles/1604/27/news026.html)
- [使うのはJavaScriptとNode.jsだけ！30分で3Dオンライン対戦ゲームを作って公開してみた](https://paiza.hatenablog.com/entry/paizacloud_online_multiplayer_game)