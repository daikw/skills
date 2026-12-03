# Claude Code と Codex 以外のハーネスの保存形式

Antigravity CLI、Cursor、Pi、OpenCode、Grok、DeepSeek の会話履歴を調べるときに参照する。
記載した配置は、2026-12-03 に macOS の 1 台で観測した内容と、各 CLI に同梱された資料に基づいている。
版によって変わるため、検索の前に実在する保存先と schema を読み取って確認する。

| ハーネス | 確認した版 | 根拠 |
|---|---|---|
| Antigravity CLI (`agy`) | 1.4.6 | 実機の観測 |
| Cursor Agent (`agent` / `cursor-agent`) | 2026.01.23 | 実機の観測 |
| Pi (`pi`) | 1.7.0 | 同梱資料 `docs/sessions.md` `docs/session-format.md`。実際の会話ファイルは未観測 |
| OpenCode (`opencode`) | 1.18.21 | 実機の観測 |
| Grok (`grok`) | 1.0.70 | 実機の観測と同梱資料 `17-sessions.md` |
| DeepSeek (`dsh`) | — | 未確認 |

## Antigravity CLI

```text
~/.gemini/antigravity-cli/conversations/<conversation-id>.db   # 会話ごとの SQLite
~/.gemini/antigravity-cli/conversation_summaries.db            # 要約と全文索引
~/.gemini/antigravity-cli/history.jsonl                        # 入力履歴
~/.gemini/antigravity-cli/brain/<conversation-id>/             # 会話が作った計画などの成果物
```

会話ごとの DB では `steps` の本文が blob になっており、そのままでは全文検索できない。
検索は `conversation_summaries.db` から始める。

- `conversation_summaries` 表には、`conversation_id`、`title`、`preview`、`workspace_uris`、`last_modified_time` がある。作業場所は `workspace_uris` で確認する。
- `conversations_fts` 表は FTS5 の索引で、`title`、`workspace`、`project`、`user_body`、`agent_body` を持つ。FTS5 を含まない SQLite では開けない。観測した端末では macOS 標準の `sqlite3` が `no such module: fts5` で失敗した一方、Python の `sqlite3` では読み取れた。
- 索引の tokenizer は `unicode61` であり、空白で区切られない日本語は `MATCH` で部分一致しない。日本語のキーワードは `LIKE` で探す。
- 索引に載っている会話は、会話 DB の全件と一致しないことがある（観測時は 196 件中 189 件）。索引にないことを、会話がないことの根拠にしない。

```sh
python3 - 'キーワード' <<'EOF'
import os, sqlite3, sys

path = os.path.expanduser("~/.gemini/antigravity-cli/conversation_summaries.db")
db = sqlite3.connect(f"file:{path}?mode=ro", uri=True)
like = f"%{sys.argv[1]}%"
rows = db.execute(
    "select distinct s.conversation_id, s.last_modified_time, s.workspace_uris, s.title"
    " from conversations_fts f join conversation_summaries s using (conversation_id)"
    " where f.user_body like ? or f.agent_body like ? or f.title like ?"
    " order by s.last_modified_time desc",
    (like, like, like),
)
for row in rows:
    print(*row, sep="\t")
EOF
```

`history.jsonl` は 1 行につき 1 入力が記録されており、`display`、`timestamp`、`type`、`workspace` を持つ。

以前の Gemini CLI の記録が、同じ `~/.gemini` に残っていることがある。
`~/.gemini/tmp/<project>/chats/session-<timestamp>-<id>.json`（新しい版では `.jsonl`）がそれに当たる。
`<project>` はハッシュ値または短い名前で、名前の場合は同じ階層の `.project_root` に元のパスが記載されている。

## Cursor

```text
~/.cursor/projects/<project-key>/agent-transcripts/<session-id>/<session-id>.jsonl
```

各行は `role` と `message` を持つ。project-key は作業場所のパスの `/` を `-` に置き換えたもので、先頭の `-` は付かない。
作業場所を開いていない会話は `empty-window` に格納される。
Claude Code の project-key と同様、一意に逆変換することはできない。

観測できたのはこの transcript のみであり、Cursor Agent CLI や IDE がほかの場所に保持する会話の記録は確認していない。
transcript が見つからないことだけをもって、会話がないとは判断しない。

`agent` という名前のコマンドは、Cursor 以外の CLI でも導入される。観測した端末では Grok が同名のコマンドを配置しており、`PATH` の順序によってそちらが先に見つかった。
どのハーネスで会話したかを確かめる際は、`agent` の実体を調べる。

## Pi

```text
~/.pi/agent/sessions/--<path>--/<timestamp>_<session-id>.jsonl
```

保存先は `--session-dir`、環境変数 `PI_CODING_AGENT_SESSION_DIR`、設定の `sessionDir` で変更でき、CLI の引数が優先される。
各行は `type` を持つ JSON で、先頭の `type: "session"` の行に `id`、`timestamp`、`cwd` が記録される。
エントリは `id` と `parentId` による木構造になっており、分岐しても同じファイルに書き込まれる。会話の流れを追うときは、行の順ではなく親子関係をたどる。

## OpenCode

```text
~/.local/share/opencode/opencode.db          # SQLite
~/.local/state/opencode/prompt-history.jsonl # 入力履歴
```

`session` 表には `id`、`directory`、`title`、`parent_id`、`time_created`、`time_updated` がある。
`message` 表と `part` 表は、`data` 列に JSON を保持する。`message` の `$.role` は `user` または `assistant` で、`part` の `$.type` には `text`、`reasoning`、`step-start`、`step-finish` などがある。
本文は、`type` が `text` である `part` の `$.text` に格納される。

DB は読み取り専用で開く。キーワードに `'` を含める場合は `''` に置き換える。

```sh
sqlite3 "file:$HOME/.local/share/opencode/opencode.db?mode=ro" "
  select id, directory, title from session
  where id in (
    select session_id from part
    where json_extract(data, '\$.type') = 'text'
      and json_extract(data, '\$.text') like '%キーワード%'
  )"
```

`parent_id` を持つ session は、別の session から派生したものである。集計の際は、親と重複して数えないようにする。

## Grok

`GROK_HOME` が設定されていればその場所が、未設定であれば `~/.grok` が基点になる。

```text
<GROK_HOME>/sessions/<encoded-cwd>/<session-id>/
  summary.json        # 題名、時刻、モデル、件数、info.cwd
  chat_history.jsonl  # モデルに送った会話
  updates.jsonl       # 会話とツール呼び出しの更新の流れ
  events.jsonl        # MCP の接続などの出来事
  system_prompt.txt   # 送信したシステムプロンプト
```

`<encoded-cwd>` は作業場所を URL エンコードしたものである。同梱資料によれば、255 バイトを超える場合は短い名前とハッシュに置き換わり、元のパスは同じ階層の `.cwd` に記録される。
作業場所は `summary.json` の `info.cwd` でも確認できる。

同梱資料の一部（`14-headless-mode.md`）では `sessions/` が SQLite であると説明されているが、観測した 1.0.70 では上記の JSONL だった。

```sh
grok_home="${GROK_HOME:-$HOME/.grok}"
rg -l -i -F --glob 'chat_history.jsonl' -- 'キーワード' "$grok_home/sessions"
```

`system_prompt.txt` や `prompt_context.json` まで検索すると、注入された指示にヒットしてしまう。発言を探すときは `chat_history.jsonl` に絞る。

## DeepSeek

`dsh`（npm の `@deepseek-ai/dsh`）の保存先と形式は確認していない。
導入されている環境において、ヘルプ、設定、実際に作成されるファイルから保存先を確かめたうえで検索する。
確認できるまでは、検索した範囲に含めず、未確認として報告する。

## JSONL をまとめて探す

```sh
# Pi
rg -l -i -F --glob '*.jsonl' -- 'キーワード' "$HOME/.pi/agent/sessions"

# Cursor
rg -l -i -F --glob '**/agent-transcripts/**/*.jsonl' -- 'キーワード' "$HOME/.cursor/projects"

# 以前の Gemini CLI
rg -l -i -F --glob '**/chats/session-*' -- 'キーワード' "$HOME/.gemini/tmp"
```
