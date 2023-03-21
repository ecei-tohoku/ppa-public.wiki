## 自動採点システムの仕組み
+ pythonサーバ
+ データベース：mongoDB
+ Web開発フレームワーク：Flask (＋jinja2テンプレートエンジン)
+ タスク分散／非同期実行環境：Celery+Redis
+ Cコードのコンパイル＆実行：easysandbox


## 問題ページの編集方法

## テストケースの編集方法

## 自動採点システム上の管理者用ツール
### ユーザの追加
+ https://www.ppa.riec.tohoku.ac.jp/ppa/admin/add-user
+ 自分用のテストユーザアカウント、過年度学生用アカウントの作成。
+ admin権限のユーザは追加できない。

### パスワードのリセット
+ https://www.ppa.riec.tohoku.ac.jp/ppa/admin/reset-user
+ 学生がパスワードを忘れたとき用のツール。
+ ユーザIDと同じに設定しておいて、ログインしたらすぐに変更するように伝える。

### 採点済み履歴の削除
+ https://www.ppa.riec.tohoku.ac.jp/ppa/admin/delete-latest-scored-submission
+ 間違ってTAに提出してしまったとき用のリセット機能。
+ システム上では際限なくリセットできてしまうので、同一学生につき一回のみしか認めないように。

### 問題の期限、仕様などの編集
+ https://www.ppa.riec.tohoku.ac.jp/ppa/admin/edit-task-settings
+ 提出期限、採点基準の編集が可能。
+ 保存ボタンを押すとすぐにサーバに反映される。