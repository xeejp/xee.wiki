# API一覧

| name | 引数 | 説明 |
|---|---|---|
| init/0 | - | 実験作成時に呼ばれる |
| join/2 | `data, id` | 学生が実験ページを開くたびに呼ばれる |
| receive/2 | `data, received_data` | ホストからデータが送られてきた時に呼ばれる |
| receive/3 | `data, received_data, id` | 参加者からデータが送られてきた時に呼ばれる |

# 出力形式
以下のようなマップを返してください。
```elixir
%{
    "data" => DATA,
    "host" => HOST_MESSAGE,
    "participant" => %{
        PARTICIPANT_ID => PARTICIPANT_MESSAGE,
    }
}
```
