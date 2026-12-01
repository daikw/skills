# 読み込み経路の確認

以下は候補となる位置である。指定されたハーネスの欄だけを参照し、実際の loader や現在のツールから編集元を確かめる。
各 root を列挙していることは、全内容の読み込みを許可するものではない。

## Codex

- グローバル指示と、cwd に適用される AGENTS.md / override / fallback 文書。
- user/repo の skill root と、設定された plugin marketplace が指す編集元および installed path。
- `config.toml` はまず存在とメタデータを確認し、必要な model/profile/skills/plugin/hook/permission の項目だけを抽出する。
- plugin cache と source checkout を区別する。利用可能な plugin CLI の list や詳細から、有効な配布先を確かめる。
- memory はそのセッションで指定された index と更新口を起点に、現在の問いに関係する entry をたどる。

## Claude Code

- user と project の CLAUDE.md、適用される rules、user/repo の skill root。
- skills/commands/agents と plugin source/install path の関係。
- settings の hooks・permissions・enabledPlugins など、必要な項目だけを抽出する。
- plugin registry は有効な名前・source・install path・version の範囲を読む。認証や環境は出力しない。
- project memory は対象 project の index を起点にする。他の project へ広げる場合は、その理由が必要。

## 確認の際の注意

- path・mtime・存在は filesystem 上の証拠であり、読み込みや挙動の証拠とは異なる。
- シェルを使う場合は `rg --files` などで名前を絞り、必要なファイルや設定項目だけを読む。
- plugin や hook の list/health と、実作業の完了は区別する。
- 個人の disabled 設定、archived 状態、過去の拒否や停止理由を、無断で修復すべき欠陥とみなさない。
- 新しい process/thread で読み込みを確かめる。現在実行中の session の振る舞いを、適用後の証拠にしない。
