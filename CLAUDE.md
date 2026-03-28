# jobmux

tmux ベースのバックグラウンドジョブマネージャー。

## 目的

コーディングエージェントがバックグラウンドでタスクを実行するためのツール。
エージェントプロセスの再起動に巻き込まれず、人間が `attach` で介入できる。

## 設計思想

- **ステートを自分で持たない** — セッションの存在・状態・メタデータはすべて tmux に委譲する
- **ミニマル** — tmux コマンドの薄いラッパー。余計な抽象化をしない

## コマンド

```
jobmux spawn <name> <command...>   # CWD でバックグラウンド実行
jobmux list                        # CWD のタスク一覧
jobmux tail [-f] [-n 10] <name>    # scrollback からログ取得
jobmux kill <name>                 # 停止
jobmux attach <name>               # tmux session に接続
```

## 内部仕様

- セッション名: `jobmux_<CWDのハッシュ短縮>_<name>`
- `list` は現在の CWD のハッシュで prefix フィルタ
- ログは tmux scrollback buffer のみ（ファイル書き出しなし）
