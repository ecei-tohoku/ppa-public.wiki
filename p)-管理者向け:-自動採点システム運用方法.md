# 基本構成

2017-2018年度は、乾・岡崎研のサーバ `lec` で運営しております。担当教員・井之上 (naoya-i) が管理しています。

`ppa-admin` という共用ユーザを作成しており、すべての関連プログラムは、このユーザで `tmux` を立ち上げ、実行します。担当教員・井之上がこのユーザの管理権を持っています。

自動採点システムの運用には、(1) `celery`, (2) `mongod`, (3) 採点サーバ、の3種類のデーモンを稼働させておく必要があります。1デーモンにつき `tmux` の1スクリーンをそれぞれ対応させて起動しています。

なお、外部からのアクセスは、apache の ProxyPass により実現しています。具体的には、`https://www.cl.ecei.tohoku.ac.jp/ppa/` へのアクセスを、`lec` の `5000` に飛ばしています（`ufw` を用いて学内限定アクセスとしています)。

`lec` は本授業専用のサーバで、研究室環境から切り離されたところにあり、外部からのアクセスはもちろんのこと、研究室内部の人でさえ、限られた人（サーバ管理者、授業担当者）以外はアクセスできません。また、`ufw` により、必要以外のポートからのアクセスを遮断しています。


# サーバ証明書

[TAINS の証明書発行サービス](https://www2.tains.tohoku.ac.jp/others/certificate)を用いて、www.cl.ecei.tohoku.ac.jp に対して証明書を発行してもらいました。証明書本体は、`coffee` 上にあります。


# デーモン起動コマンド

## cerely

    ~/.local/bin/celery -A cmdtasks worker --loglevel=info --concurrency 4

## mongod

    mongod --dbpath ~/work/mongodb_ppa2017/ --logpath ~/work/mongodb_ppa2017/mongodb.log --port 27018 --auth

初回起動時は、データベース `ppa2017`, `ppa2017dev` を作成し、認証設定をします (`--auth` オプションなしで起動後、下記を実行)。

    use ppa2017
    db.createUser({user: "????", pwd: "????", roles: [{role: "readWrite", db: "ppa2017"}]})

## 採点サーバ

設定ファイルを YAML で記述します。基本的には、`conf/config.yaml` をコピーし、各自適切な値を設定します。また、このファイルは他人に読まれないよう、パーミッションを`600` に設定してください。仮に、作った設定ファイルを `conf/config-test.yaml` とすると、下記のコマンドで起動できます:

    python3 server.py conf/config-test.yaml


# 運用

## アカウント登録 (Web 版)

1. 自動採点システムに、管理者権限でログインします（すべてのスタッフのアカウントに管理者権限があります）。
2. メニュー「管理」-「ユーザの作成」をクリックします。各テキストボックスに必要な情報を入力し、「作成」ボタンをクリックします。

- `作成するユーザのID`: 通常は演習室アカウントIDと同じものにします (例えば `sdXXXXX`)
- `パスワード`: ログインパスワード（もし学生さんがその場にいるならば、直接入力してもらうのがよいかと思います）
- `ユーザの所属グループ`: `a`, `b`, `c`, `d` のうちいずれかを、所属しているクラスに合わせて入力してください

## アカウント登録 (tsv 版)

登録したいアカウントのリストを、下記のような Tab Separated Values (TSV) ファイルにて用意します (ここでは `users.tsv` とします)。

    ユーザID[TAB]パスワード[TAB]グループ

グループは、`admin` (教員), `ta` (TA), `a` (Aクラス学生), `b` (Bクラス学生), `c` (Cクラス学生), `d` (Dクラス学生) という6つの値が利用可能です。下記コマンドにてアカウントを作成します。

    python3 import-user.py conf/config-test.yaml < users.tsv

設定ファイルを指定している点にご注意ください。


## 採点システム上での課題公開

まず、[課題ページの編集](../Web), [テストケースの編集](../課題の編集) を行います。

次に、下記のような YAML ファイルを用意します (`task/tasks.yaml` が最新版です)。

    - id: p10
      title: 和 (体験用)
      url: http://ecei-tohoku.github.io/ppa/kadai1/p10.html
      judge: task/p10/*.argv

    - id: p11
      title: 和差算
      url: http://ecei-tohoku.github.io/ppa/kadai1/p11.html
      judge: task/p11/*.argv
      excludes: [student, a, b, c, d]

- `id` は課題ID, `title` は採点システム上での課題タイトル、`url` は課題ページのURLです。
- `judge` は、テストケースの `argv` ファイルへのパスを示します。テストケースの編集方法の詳細については、[こちら](https://github.com/ecei-tohoku/ppa/wiki/%E8%AA%B2%E9%A1%8C%E3%81%AE%E7%B7%A8%E9%9B%86) をご覧ください。
- `excludes` により、自動採点システムにおける課題の公開範囲を設定できます。公開**したくない**グループを指定してください。主として、課題 1, 2, 3 の時間差公開において使います。

これらを用意したのち、下記のコマンドを実行すると、設定が反映されます:

    python3 import-task.py conf/config-test.yaml < task/tasks.yaml

## 学内のみ閲覧可能なファイルの管理

http://localweb.ecei.tohoku.ac.jp/~enshu25/ 以下にファイルを配置します。実体は、演習室サーバの `/home/usr/enshu25/public_html/` 以下にあります。`enshu25` ユーザで演習室サーバ (e.g. `eiw01.ec.ecei.tohoku.ac.jp`) にログインし、ファイルを転送してください。