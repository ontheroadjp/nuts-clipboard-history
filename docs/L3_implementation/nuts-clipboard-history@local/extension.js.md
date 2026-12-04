# extension.js

GNOME Shell の選択変更を監視し、テキスト履歴の保存、検索画面、ショートカット、貼り付けを管理する（`nuts-clipboard-history@local/extension.js:18-103`）。

検索画面はモーダルでキーボードを取得し、上下キーまたは Ctrl+J/K で選択、Enter で貼り付ける。Ctrl+Enter は貼り付けキー送信後に選択項目を履歴から削除して保存する。フォーカスが戻らなければ送信と削除を取り消す。自身のクリップボード更新による再登録を抑制し、保留中の読み込みを無効化する（`nuts-clipboard-history@local/extension.js:74-91`, `nuts-clipboard-history@local/extension.js:175-239`）。画面外のクリックまたはタッチで画面を閉じる。既知の端末には Ctrl+Shift+V、その他には Ctrl+V を送る。独自ショートカットや未登録の端末には対応しない。

履歴はユーザーデータ領域に保存され、拡張の無効化時にショートカットと監視を解除する。Shell と Mutter の API に依存する。

## 変更履歴（git log より自動生成）

- 014855a feat(#6): paste and remove selected history item
- 89f7aa0 feat(#4): dismiss history on outside click (#5)
- 1c241f8 feat(#2): add searchable clipboard history (#3)
