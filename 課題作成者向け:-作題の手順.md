# 課題ページ

`gh-pages` ブランチ (https://github.com/ecei-tohoku/ppa/tree/gh-pages) の下に、それぞれ下記のようなフォルダを作り、課題文を作成します。

- 課題1: https://github.com/ecei-tohoku/ppa/tree/gh-pages/kadai1_kfm3k4si
- 課題2: https://github.com/ecei-tohoku/ppa/tree/gh-pages/kadai2_7zy286hm
- 課題3: https://github.com/ecei-tohoku/ppa/tree/gh-pages/kadai3_5rghrwza

※ランダムな英数字は、学生さんが URL を推測し、次の未公開課題を先に解かないようにするためのものです。

※詳しい編集方法については、[こちら](https://github.com/ecei-tohoku/ppa/wiki/Web) を参照してください。

課題公開時は、https://github.com/ecei-tohoku/ppa/blob/gh-pages/_data/menu.yaml を編集し、課題文へのリンクを貼ります。

# 面接順の公開

学籍番号等の個人情報を含むため、github リポジトリには面接表を含めません。http://localweb.ecei.tohoku.ac.jp/~enshu25 以下で公開します。`enshu25` のアカウントを使って演習室サーバ (e.g. `eiw01.ec.ecei.tohoku.ac.jp`) にログインし、面接表を転送してください。その後、表のページ (通例、`index.md`) からリンクを張ってください。

# テストケースの編集

`master` ブランチ (https://github.com/ecei-tohoku/ppa/tree/master) 以下に自動採点システムのテストケースを配置します。

## ファイル構成

テストケースは、`judge/task` 以下に配置します。まず、課題ごとにディレクトリを区切り (例: 課題1-1 = `p11`)、テストケース1個につき、4種類のファイルを作成します。課題1-1、テストケース1を例にとって説明します:

    judge/task/p11 ... 課題1-1のテストケース1が格納されたディレクトリ
    judge/task/p11/t01.stdin ... テストケースの入力値
    judge/task/p11/t01.stdout ... テストケースの出力値
    judge/task/p11/t01.argv ... 自動採点システムに渡す引数 (通常は空でよい)
    judge/task/p11/t01.stderr ... テストケースの出力値（標準エラー出力）


## デバッグ

テストケースを作成したら、まずは手元での動作確認をしてみましょう。

まず、EasySandbox (https://github.com/daveho/EasySandbox) をインストールします。

```
$ cd ~/install/
$ git clone https://github.com/daveho/EasySandbox.git
$ cd EasySandbox/
$ make
$ make runtests
```

同ディレクトリに、`EasySandbox.so` が生成されているはずです。

次に、`master` ブランチを clone します。

```
$ git clone https://github.com/ecei-tohoku/ppa.git
```

設定ファイルを作成し（ここでは、`conf.yaml` とする）、次の内容を記述します。

    judge:
      easysandbox_so: '/(EasySandbox へのパス)/EasySandbox.so'

テストしたいプログラムを `prog-11.c`, テストしたいテストケースを `task/p11/t01.*` とします。下記のコマンドによりデバッグができます。

    cd judge
    python3 judge.py --config conf.yaml task/p11/t01.argv < prog-11.c

また、`python3 judge.py --config conf.yaml task/p11/t*.argv < prog-11.c` のように、複数のテストケースを同時にテストすることができます。


## 自動採点システムへの反映

### テストケース

リポジトリに `push` した後、システム管理者（担当: 井之上）にご連絡ください。`push` しただけではシステムには反映されません。


### 採点システム上での表示

課題の公開は、自動採点システム上で行うことができます。ログイン後、メニュー「管理」→「課題の公開設定」と辿り、適切な公開範囲を設定してください。

なお、課題の表示タイトルなどを変更する場合、システム管理者側（担当: 井之上）での作業が必要となります。担当までご連絡をお願いいたします。


# 採点基準

各課題の採点基準を、wiki に記述します。

https://github.com/ecei-tohoku/ppa/wiki

wiki の編集はウェブから直接行うことが可能ですが、下記のリポジトリを `clone`・編集後、直接 `push` することも可能です。特に画像の編集は、（裏技を使わない限り）この方法でないとできません。

```
https://github.com/ecei-tohoku/ppa.wiki.git
```

画像のサイズを指定する場合は、通常の画像表示コマンドの代わりに img タグを利用します:

```
<img src="images/p31_ans_2.png" width="48">
```
