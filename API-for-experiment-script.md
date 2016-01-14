# はじめに
以下で単に`DATA`と書いた時、それは実験内で取り回されるデータを示します。
また、`STUDENT_DATA`は学生用テンプレートに渡されるデータ、
`TEACHER_DATA`は教師用テンプレートに渡されるデータを示します。

# スクリプトの呼び出し形式
システムは実行時引数をつけてスクリプトを実行します
例：`python main.py init`

# API一覧
実行時引数のつけ方は以下の３つがあります。

| name | 実効時引数 | 説明 |
|---|---|---|
| init | `init` | ゲーム作成時に呼ばれる |
| join | `join DATA [ID]` | 新しい学生が参加したら呼ばれる 学生からの時はIDも渡される |
| receive | `receive DATA RECEIVED_DATA [ID]` | ブラウザからデータが送られてきた時に呼ばれる 学生からの時はIDも渡される |
| update | `update DATA` | 設定された秒数ごとに呼ばれる |

# 出力形式
以下のようなjsonデータを返してください。
```javascript
{
    "data": DATA,
    "student": STUDENT_DATA,
    "teacher": TEACHER_DATA
}
```
