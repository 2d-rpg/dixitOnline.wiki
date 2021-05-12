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
# アクション名の設定（オプションだが、わかりやすさのためにほぼ確実につける）
name: ${action name}

# トリガー（GitHub Event）（必須項目。いつアクションすればいいのかわからなくなってしまうため。）
on:
    push:
        branches: [ master, ... ]
    pull_request:
        branches: [ master, ... ]

# アクション内容（GitHub Action）（必須項目。何すんねんって話。）
jobs:
    # ジョブ名を決める。任意。
    ${job name e.g. build}:
        # どの環境で動かすか
        runs-on: ${os-and-version e.g. ubuntu-latest}
        # このjobでのステップ
        steps:
        # usesはactions以下にあるテンプレートアクション(https://github.com/actions)を用いる。
        # checkoutアクションでは、このymlに記述したworkflowが自身のレポジトリにアクセスできるようにしてくれる。
        # @v2はこのアクションレポジトリのバージョン。
        # 各ステップではこのようにnameなしでも可。
        - uses: actions/checkout@v2
        - name: ${this step name e.g. Set Up SDK 1.8}
          uses: actions/setup-java@v1
        # withを用いることで、設定可能。
          with:
              java-version: 1.8
        - name: ${this step name e.g. Grant execute permisson}
        # runはコマンド実行。
        - run: chmod +x gradlew
        - name: ${this step name e.g. Build with Gradle}
        - run: ./gradlew build
    ${job name 2}:
        # :::
        # :::
```