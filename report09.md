# ページ遷移図（keiyo2）

```mermaid
flowchart LR
    一覧 -->|"GET /keiyo2/\n:number"| 詳細
    一覧 -->|"GET /keiyo2/\ncreate"| 新規登録
    新規登録 -->|"POST /keiyo2"| 一覧
    詳細 -->|"GET /keiyo2/\nedit/:number"| 編集
    編集 -->|"POST /keiyo2/\nupdate/:number"| 詳細
    詳細 -->|"GET /keiyo2/\ndelete/:number"| 削除
    削除 -->|"redirect /kgiteiyo2"| 一覧
    詳細 -->|"GET /keiyo2"| 一覧
```
