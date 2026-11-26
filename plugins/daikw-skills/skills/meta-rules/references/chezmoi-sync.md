# dotfile manager との同期（chezmoi を例に）

`~/.claude/` 配下を chezmoi 等の dotfile manager で管理している場合、スキル / ルール / agent を編集したら、source 側も同期させる必要がある。片側だけ編集して放置すると、次回の `apply` で変更が巻き戻る。

このドキュメントは chezmoi を例にしているが、他の dotfile manager でも同じ手順で同期できる。

## チェックリスト

- [ ] 編集対象が dotfile manager の管理下にあるか確認する（`chezmoi managed <path>` 等）
- [ ] 編集後、source と destination の乖離を確認する（`chezmoi status` 等）
- [ ] 通常ファイルの変更は source 側へ反映する（`chezmoi re-add <path>` 等）
- [ ] テンプレート（`.tmpl`）ファイルは source 側を直接編集する
- [ ] 乖離を解消後、source の git リポジトリで commit する（push は別途承認）

## テンプレートファイルの注意点（chezmoi 固有）

`.tmpl` 拡張子のファイルは、ホスト固有の条件分岐（`{{ if eq .chezmoi.hostname ... }}`）や変数展開を含む。`chezmoi re-add` を実行するとテンプレート構文が失われるため、必ず source 側の `.tmpl` ファイルを直接編集する。`chezmoi execute-template < <(...)` で動作確認できる。

他の dotfile manager（stow, yadm, dotbot 等）を使っている場合は、それぞれの template / hook 機構に合わせて読み替えること。
