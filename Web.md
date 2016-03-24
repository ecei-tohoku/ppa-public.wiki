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