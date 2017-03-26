# コードのルール

## 全体
コードの意味段落ごとに１スペース
英語的に通じる書き方

http://qiita.com/gazayas/items/3d352d1b6ec9a225c6f6

http://qiita.com/genzouw/items/35022fa96c120e67c637

http://qiita.com/jnchito/items/dedb3b889ab226933ccf


## model
- scopeを使用時に英語的に意味が分かる流れにする。
  - :search_by(params)
  - 動詞-名詞

## view
- 部分テンプレートを使用する。
- 

## controller
- 基本的に７つのアクション
- 複数形に対しては、sをつける

## routing
- 特になし。
- 深すぎるネスト✕

## helper

## js
- $はオブジェクトに対してつける。データに対してはつけない。
- 誰でも分かる名前をつける。
## scss
- BEM記法と組み合わせる

## 命名規則
[参考記事](http://qiita.com/genzouw/items/35022fa96c120e67c637)
1.全般
大文字を利用しない

テーブル名、カラム名ともに大文字を利用しない。

複数単語の連携は スネークケース

テーブル名、カラム名ともにスネークケースを利用する。
キャメルケース、キャメルバックはNG。


2.テーブル編
基本系 は 〜s（複数形）

中間テーブルの場合
〜s（複数形） + "_" + 〜s（複数形）



3.カラム編
ある瞬間の状態（ステータス）を表す名前とする

## その他

- if文にコメントをつけて、どんな条件で分岐しているのか分かるように。(複雑な場合)

- 三項演算子
 条件 ? "true" : "false"

- クラス名を考える時
"group".classify
=>"Group"

"people".classify
=> "Person"
