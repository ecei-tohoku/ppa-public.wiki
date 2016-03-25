# 講義Webサイト

URL: http://ecei-tohoku.github.io/ppa/

## 概要

Webサイトは静的Content Management Systemである[Jekyll](https://jekyllrb.com/)と連携した[GitHub Pages](https://pages.github.com/)として公開されている．コンテンツは[gh-pagesブランチ](https://github.com/ecei-tohoku/ppa/tree/gh-pages)に置かれている．このブランチ上にはMarkdown形式のコンテンツ，デザインテンプレート，Jekyllの設定ファイルが置かれており，これらのファイルとWebサイトの内容が常に同期するようになっている．したがって，Markdown形式のファイルを編集するだけでWebサイトを更新できる．HTMLファイルを直接編集したり，Markdown形式のファイルをHTMLに変換する必要はない．

## Jekyll

[gh-pagesブランチ](https://github.com/ecei-tohoku/ppa/tree/gh-pages)を更新すると，即座にWebサイトに反映されてしまうので，gh-pageブランチにpushする前にローカル環境で動作試験をした方がよい．

```
ruby 2.2.4p230 (2015-12-16 revision 53155) [i386-mingw32]

C:\Users\okazaki>gem install jekyll
```
jekyllをインストール後，gh-pagesブランチを`git clone`すれば，Webサイトのコンテンツがローカル環境で扱えるようになる．
```
C:\Users\okazaki>cd projects\ppa
C:\Users\okazaki\projects\ppa>jekyll serve
Configuration file: C:/Users/okazaki/projects/ppa/_config.yml
            Source: C:/Users/okazaki/projects/ppa
       Destination: C:/Users/okazaki/projects/ppa/_site
 Incremental build: disabled. Enable with --incremental
      Generating...
                    done in 0.437 seconds.
  Please add the following to your Gemfile to avoid polling for changes:
    gem 'wdm', '>= 0.1.0' if Gem.win_platform?
 Auto-regeneration: enabled for 'C:/Users/okazaki/projects/ppa'
Configuration file: C:/Users/okazaki/projects/ppa/_config.yml
    Server address: http://127.0.0.1:4000/ppa/
  Server running... press ctrl-c to stop.
```

このように表示されたら，ウェブブラウザから[http://localhost:4000/ppa/](http://localhost:4000/ppa/)にアクセスすると，ローカル環境で動作しているWebサイトを確認できる．

## Webサイト更新の方法

Webサイトを更新する方法として，以下の2つがある．

1. ローカルに`git clone`してきたファイル群を編集し，`gh-pages`ブランチにpushする
2. GitHub上で直接gh-pagesブランチのファイル郡を編集する

以下，それぞれについて述べる．

### 1. ローカルで編集し`gh-pages`ブランチにpushする場合

まずJekyllのディレクトリ構成を知っておく必要がある．
これについては，[Jekyllの公式ページ](https://jekyllrb.com/docs/structure/)に詳しく述べられているため，まずはそちらを参照されたい．

本講義のWebサイトも基本的には同じディレクトリによって構成されているが，一部新しく加えられたものが存在する．(例: `images`, `kadai1`, `tips` など)
`images`はWebサイト上で使用する画像ファイルをまとめたディレクトリだが，`kadai1`や`tips`には，WebサイトのページになるMarkdown形式のファイルが保存されている．

`kadai1`や`tips`などのディレクトリに保存したMarkdownファイルの取り扱いは，`_post`ディレクトリ内部のそれとは異なることに注意せよ．
具体的には，これらのファイルは，Jekyllのビルド時に自動でリンクが貼られることはない．
その代わり，`_data`ディレクトリ内の`*.yml`ファイルが必要となる．
(例えば，`menu.yml`内に記述すれば，メニューバーにそのページへのリンクが反映される)

ディレクトリ構成に従ってファイルを編集したら，`jekyll serve --basename ""`を実行し，編集が正しく反映されていることを確認後，`gh-pages`ブランチにpushすれば良いだろう．

### 2. GitHub上で直接ファイル郡を編集する場合

基本的には上で述べた方法でWebサイトを更新すれば良いのだが，これは少々煩雑なやり方であることは否めない．
一部のファイルに数行の追加・修正を行いたい場合など，もっと手軽に更新したい場合もあるだろう．(例: 学生への短い告知や注意などを追加したい，など)

その場合，この方法を利用すると良い．

以下，例として学生への告知を`index.md`に追加する場合について説明する．

> まず，[gh-pagesブランチ](https://github.com/ecei-tohoku/ppa/tree/gh-pages)にアクセスし，`index.md`ファイルをクリックする．

> その後，画面右上の鉛筆アイコン(Edit this fileと表示される)を選択する．

> ![index.mdの編集](images/edit_index.png)

> 編集をした後，変更点を記述し，`Commit Changes`をクリック

> ![commit changes](images/commit_change.png)

以上で編集がWebサイトに反映される．

## Case別 どのファイルを編集するべきか?
(**編集者注: 03/24時点で`index.md`や`_post`内のファイルの取り扱いにおけるルールなどは未確定であり，議論の余地が多分にあります**)

### Case1: 学生へ短い連絡をしたい

学生へちょっとした注意事項などを述べたい場合は`index.md`を編集すれば良い．
ここにMarkdown形式で記述すれば，トップページにそれが反映される．

### Case2: 学生へ(比較的長めの)連絡をしたい
`_post`ディレクトリ内部に，`yyyy-mm-dd-記事タイトル.md`というフォーマットに沿った名前のファイルを配置してやれば良い．Jekyllのビルド時に，トップページには自動でリンクが貼られるようになっている．

(この辺りの仕組みを詳しく知りたい場合は，`_layout`ディレクトリ内の`index.html`を参照せよ)

**注: Markdownで記事を作成する場合は，ファイルの上部に必ず[Front Matter](https://jekyllrb.com/docs/frontmatter/)を記述すること! (Front Matterの無いファイルはHTMLに変換されないため)**

例として，以下のように記述すればよい

![Example of md file](images/example_md.png)


