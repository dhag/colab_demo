# 便利ツール
.ipynbファイルをちょっと見たいとき

***ipynb_viewer.html***

.mdファイルをちょっと見たいとき

***github_style_markdown_viewer.html***

***github_markdown_editor_offline_v3.html***

# colab_demo　デジタル通信用



## UDP
画像データを送受信する。自分自身で送受信。

***UDP_image_demo.ipynb***


テキストデータを受信する。pinggyでブリッジ。

***UDP_text_reciever.ipynb***

テキストデータを送信する。

***UDP_text_sender.ipynb***

## TCP
画像データを受信するサーバ。ngrokでブリッジ

***TCP_server_receiver_ngrok.ipynb***

画像データを送信するクライアント。ngrokでブリッジ

***Tcp_client_sender.ipynb***


## HTTP
ごく簡単なHTTPサーバ。ngrokでブリッジ

***HTTP_Flask_ngrokの例.ipynb***

画像をアップロードして処理したものを受け取る簡単なHTTPサーバ。ngrokでブリッジ

***HTTP_flask_browser_ngrok.ipynb***


ライブクリッカー（リアルタイム電子投票）。HTTPサーバ。ngrokでブリッジ

***HTTP_live_clicker_ngrok.ipynb***

## API
GeminiのAPIを使うサンプル。サンプル以前。

***クイックAI.ipynb***

GeminiのAPIを使うサンプル。他社もほぼ同等（だが無料枠がないものが多い）

***gemini_colab_quickstart.ipynb***

GeminiのAPIを使いこなすサンプル。Gemini固有の機能も。

***gemini_colab_advance.ipynb***

MCPのごく簡単なデモ

***gemini_colab_mcp_demo.ipynb***


## Web sock
ごく簡単なエコーサーバ

***WS_echo_server_colab_ngrok.ipynb***

チャット

***websocket_chat_colab.ipynb***

## Web hook
ラインのWeb hook

***line_webhook_colab.ipynb***

ラインのWeb hook。画像を扱える(ただしデモではごく簡単な処理だけ)

***line_dummy_image_colab.ipynb***

ラインのWeb hook。geminiによる画像生成（有償版じゃないとダメかもね）。

***line_gemini_image_colab.ipynb***
