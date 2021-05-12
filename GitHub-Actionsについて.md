# 概要
このページでは、GitHub Actionsについての説明を行う。
大体のイメージをもってもらうために、先に[GitHub Actionsのチュートリアル動画(English)](https://youtu.be/R8_veQiYBjI)を見ることをオススメする。

## GitHub Actionsとは
プルリクエスト・マージ・プッシュなどのGit操作イベントやissue作成など(GitHub Eventという)をトリガーとして、開発者のworkflowの一部であるissue割り当て/ラベリング・release note作成・テスト(特に統合テスト)・ビルド・アーティファクトへのプッシュやデプロイ・バージョンナンバー更新など(GitHub Actionという)を自動化し、開発者にバグ修正やさらなる改善に注力できるようにするためのツール。

## CI/CD
その様々なworkflowの１つである「テスト・ビルド・デプロイ」の部分を主に担うのがCI/CDである。
このworkflowの部分は自動化が可能な中で最も時間の要するものであり、これを自動化することで開発効率が大幅に向上する。

## workflow用ymlファイルのsyntaxについて

```yml
# アクション名の設定。今回はciにした、（オプションだが、わかりやすさのためにほぼ確実につける）
name: ci

# トリガー（GitHub Event）（必須項目。いつアクションすればいいのかわからなくなってしまうため。）
on:
  push:
    branches: [ master, ... ]
  pull_request:
    branches: [ master, ... ]

# アクション内容（GitHub Action）（必須項目。何すんねんって話。）
jobs:
  # ジョブ名を決める。任意。今回はbuildにした。
  build:
    # どの環境で動かすか。今回はubuntuの最新版。
    runs-on: ubuntu-latest
    # このjobでのステップ
    steps:
    ### step 1: Check out code
    # usesはactions以下にあるテンプレートアクション(https://github.com/actions)を用いる。
    # checkoutアクションでは、このymlに記述したworkflowが自身のレポジトリにアクセスできるようにしてくれる。
    # @v2はこのアクションレポジトリのバージョン。
    # 各ステップではこのようにnameなしでも可。
    - uses: actions/checkout@v2

    ### step 2: Set Up SDK 1.8
    # nameはステップ名。任意。今回はSet Up SDK 1.8にした。
    - name: Set Up SDK 1.8
      uses: actions/setup-java@v1
    # withを用いることで、設定可能。
      with:
        java-version: 1.8

    ### step 3: Grant execute permisson
    - name: Grant execute permisson
      # runはコマンド実行。
      run: chmod +x gradlew

    ### step 4: Build with Gradle
    - name: Build with Gradle
      run: ./gradlew build

    ### step 5: Build & Push Docker Image
    # ビルドしたものをDocker Image化し、DockerHubにプッシュする。
    # 公式ではなく、marketplaceにあるアクションレポジトリを使用。
    # https://github.com/marketplace/actions/docker-build-push-action
    - name: Build & Push Docker Image
      uses: mr-smithers-excellent/docker-build-push@v5
      with:
   　   image: repo/image
  　    tags: v1, latest
  　    registry: registry-url.io
  　    dockerfile: Dockerfile.ci
  　    username: ${{ secrets.DOCKER_USERNAME }}
   　   password: ${{ secrets.DOCKER_PASSWORD }}

  publish:
    # buildジョブが成功した場合のみ実行する
    needs: build
      # :::
      # :::
```

### 注意点

- それぞれのjobは、同じymlファイルに書いたとしてもデフォルトでは別々の環境で**並列に**実行される。
例えば、同じymlファイルにbuildとpublishの2つのjobを書いた場合デフォルトでは、両方パラレルに実行されてしまう。
buildが成功した場合のみpublishを実行したいのであれば、上記の例のようにpublishジョブの中で`needs: build`を書く必要がある。
- 複数の環境で実行したい場合は、以下のように設定する。
```yml
    runs-on: ${(matrix.os)}
      strategy:
        matrix:
          os: [ ubuntu-latest, windows-latest, macOS-latest ]
```

## 実際のCI用のyml
上記で紹介したレベルのworkflowは実用的ではないので、実際使われているCI用のymlファイルを是非参考に。

- [Rust言語](https://github.com/rust-lang/rust/actions/runs/835547518/workflow)