# 第10回 やってみよう（京葉線データベースアプリ keiyo2 のCRUD）

起動方法：`node app5.js` を実行し，`http://localhost:8080/keiyo2` にアクセスする．

## (1) CRUDのCRU

| 機能 | method | リソース名 | 内容 |
|-|-|-|-|
| 一覧 | get | `/keiyo2` | 駅の一覧を表示（`views/keiyo2.ejs`） |
| 新規登録（フォーム） | get | `/keiyo2/create` | `/public/keiyo2_new.html` へリダイレクト |
| 新規登録（処理） | post | `/keiyo2` | `station2` に追加して一覧へリダイレクト |
| 詳細表示 | get | `/keiyo2/:number` | 駅の詳細を表示（`views/keiyo2_detail.ejs`） |
| 編集（フォーム） | get | `/keiyo2/edit/:number` | 編集フォームを表示（`views/keiyo2_edit.ejs`） |
| 更新（処理） | post | `/keiyo2/update/:number` | `station2` を書き換えて詳細へリダイレクト |
| 削除（処理） | get | `/keiyo2/delete/:number` | `station2` から削除して一覧へリダイレクト |

`:number` は配列 `station2` の添字（0始まり）であり，駅の `id` とは別物である．

POSTのリクエストボディ（`req.body`）を使うため，`app.use(express.urlencoded({ extended: true }));` を追加した．
また，`/keiyo2/create` は `/keiyo2/:number` より前に書いている（逆にすると `create` が番号として扱われる）．

### スライドからの変更点

- 新規登録後は `res.render` ではなく一覧へ**リダイレクト**する．再読み込みによる二重登録を防ぐため．
- 新規登録時のIDは `station2.length + 1` ではなく「今ある最大のID + 1」にした．削除後に `length + 1` を使うとIDが重複するため．
- 乗降客数と距離は `Number()` で数値に変換して保存する．
- 編集テンプレートでは，駅コード欄に `data.code` を表示し，更新先は `data.id - 1` ではなく添字 `id` を使う（削除や追加でIDと添字がずれても正しく動くようにするため）．
- 更新後は，変更内容を確認できるように詳細ページへリダイレクトする．
- 存在しない番号が指定された場合は，詳細・編集・更新・削除のいずれも一覧へ戻す．

これまでに作った `/aed`，`/keiyo`，`/keiyo_db2`，`/lang`，`/janken2` なども変わらず動くことを確認した．

## (2) ページ遷移図

削除は**詳細表示ページ**から実行する．削除するデータの中身を確認してから消せるようにするため．
誤操作を防ぐため，削除リンクを押すと確認ダイアログを出す．

```mermaid
stateDiagram-v2
    [*] --> 一覧
    一覧: 一覧 get /keiyo2
    詳細: 詳細表示 get /keiyo2/:number
    編集: 編集 get /keiyo2/edit/:number
    更新: 更新処理 post /keiyo2/update/:number
    登録フォーム: 新規登録 get /keiyo2/create (→ /public/keiyo2_new.html)
    登録: 新規登録処理 post /keiyo2
    削除: 削除処理 get /keiyo2/delete/:number

    一覧 --> 詳細: 駅名
    一覧 --> 登録フォーム: 追加
    登録フォーム --> 登録: 登録(1)
    登録 --> 一覧: リダイレクト
    登録フォーム --> 一覧: 駅一覧に戻る
    詳細 --> 編集: 編集
    編集 --> 更新: 更新(2)
    更新 --> 詳細: リダイレクト
    編集 --> 詳細: 詳細に戻る
    編集 --> 一覧: 駅一覧に戻る
    詳細 --> 削除: 削除（確認ダイアログでOK）
    削除 --> 一覧: リダイレクト
    詳細 --> 一覧: 駅一覧に戻る
```

#### (1)(2)のパラメータ（リクエストボディ）

パラメータ名 | 属性 | 内容 | 値
-|-|-|-
code | text | 駅コード | JE01など（必須）
name | text | 駅名 | 文字列（必須）
change | text | 乗り換え線 | 文字列（空でも可）
passengers | number | 乗降客数 | 0以上の整数（必須）
distance | number | 東京駅からの距離 | 0以上，0.1km単位（必須）

## (3) 削除機能

`/keiyo2/delete/:number` で `station2.splice( number, 1 )` により削除し，一覧へリダイレクトする．
番号が整数でない場合や存在しない番号の場合は何もせずに一覧へ戻す．

## 補足

データはサーバの変数に入れているだけなので，サーバを再起動すると追加・変更・削除した内容は消える．
