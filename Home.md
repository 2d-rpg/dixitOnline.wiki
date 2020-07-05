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
`node`バージョン確認
```
node -v
```
`v14.5.0`となっていればOK!