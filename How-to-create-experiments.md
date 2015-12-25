### 1. レポジトリを作る
xeejp以下に新しくリポジトリを作ってローカルにクローンしてください

### 2. スクリプトファイルを追加する
[Script API](https://github.com/xeejp/xee3rd/wiki/API-for-experiment-script)
を参考にしてスクリプトを書いてください。
スクリプトの言語、ファイル名、ファイル構成等は自由です。

### 3. テンプレートファイルを追加する
[React.js チュートリアル](https://facebook.github.io/react/docs/tutorial-ja-JP.html)
を参考にしてjavascriptファイルを作ってください。
その際、React.jsのルート要素の変数名は`_root`にしてください。
データをサーバー側に送る時（ボタンを押した時など）は`_send_data`関数に送りたいデータを渡して呼び出してください。
また、最終的なファイルが単一のjavascriptファイルであれば良いので、
任意の言語、ファイル構成で作り、javascriptにコンパイルするようにするのがオススメです。
