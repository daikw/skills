# CI情報の取得

URLとremoteから特定した対象に対し、インストール済みのCLIで対応するコマンドを使う。
引数や機能に差異がある場合は、そのCLIのhelpを確認する。ログは必要な部分に絞り、秘密情報を含む行は応答や成果物へ転載しない。

## GitHub

```sh
gh pr checks <pr-number> --repo <owner/repo>
gh run list --repo <owner/repo> --branch <branch>
gh run view <run-id> --repo <owner/repo> --log-failed
gh run watch <run-id> --repo <owner/repo>
```

PR/MRのheadとrunのhead SHAを照合する。対象commitとは別のrunを混同しない。

## GitLab

```sh
glab ci view
glab ci trace <job-id>
```

GitLabのremoteが設定された対象repoで実行する。pipeline、job、commitの関係は取得したmetadataで確認する。
CLIで必要なmetadataが出力されない場合は、認証済みの読み取りAPIに対象IDを指定して取得する。

## ローカル再現

workflow / pipeline定義とpackage managerの既存scriptから、実際に実行するコマンドを確認する。
CI専用のサービスやsecretがない場合は、ローカル再現を省略した理由を示し、実行可能な代替検証を選ぶ。
単なる確認コマンドの代わりに、エミュレータの導入や有料runnerの追加起動を自動で始めない。
