# Supply Chain Security

## 目的

AI エージェントが依存関係の追加、一時実行、ベースイメージの変更を通じて、サプライチェーン攻撃を誘発・拡大させないことを最優先とする。

## 基本原則

- 依存関係の追加・更新やベースイメージの変更は、新しい第三者コードに実行権を与える行為として扱う。
- 既存の依存関係、標準ライブラリ、既存の社内イメージで解決できる場合は、新規の依存関係を増やさない。
- 推測でパッケージ名、Docker イメージ名、インストール手順を生成しない。
- 不明な場合は fail closed とし、安全性を確認できない依存関係は追加しない。
- `security.md` の一般セキュリティ要件に加え、本ルールを独立して適用する。

## 禁止事項

- `npx`, `bunx`, `pnpm dlx`, `uvx` など、一回限りの外部コード実行ランチャーの使用
- `latest`, `*`, `x`, `^`, `~`, 範囲指定、Git URL、GitHub shorthand、HTTP(S) URL を用いた外部依存の追加
- `package.json` や `pyproject.toml` だけを変更し、対応する lockfile を更新しないこと
- `--ignore-scripts=false`, `npm_config_ignore_scripts=false`, `enableScripts=true` などによる install script 保護の緩和
- `FROM node:22`, `FROM ubuntu:latest` のような、tag-only / latest / implicit latest による Docker ベースイメージの指定
- `curl | sh` やリモート install script の無検証での実行

## Node.js 依存追加ルール

1. 依存関係の追加は `pnpm add --save-exact <pkg>@<version>` を優先する。
2. pnpm 移行前で npm を使う場合でも、`npm install --save-exact <pkg>@<version>` を使う。
3. `package.json` と `pnpm-lock.yaml` または `package-lock.json` を同一の変更で更新する。
4. 同一パッケージ配下で lockfile を混在させない。
5. `packageManager` フィールドは固定し、意図なく変更しない。

依存関係を追加する前に、必ず以下を確認すること。

- パッケージ名が、公式ドキュメントまたは公式 registry 上の正確な名前と一致している
- 目的の有名パッケージに対する typo ではない
- 公式リポジトリ URL、メンテナ、公開期間、更新履歴に不自然な点がない
- 既存の依存関係では代替できない理由がある

## Python 依存追加ルール

1. 依存関係の追加は `uv add '<pkg>==<version>'` を優先する。
2. `pyproject.toml` と `uv.lock` を同一の変更で更新する。
3. VCS / URL / path による依存関係は、既存の方針として必要な場合を除き追加しない。
4. PyPI 上の公式 URL、公開者、更新履歴を確認する。
5. バージョン指定は固定 (`==`) を原則とする。

## install script / lifecycle script

- `preinstall`, `install`, `postinstall`, `prepare` は高リスクとして扱う。
- install script を通すために保護設定を緩めない。
- 新規の依存関係に lifecycle script がある場合は、何が実行されるかを確認する。
- script の実行が不可避な場合のみ、その必要性と影響範囲を説明する。

## Docker ルール

- 外部ベースイメージは必ず `tag@sha256:<digest>` で固定する。
- `latest` の指定およびタグの省略は禁止とする。
- build stage / runtime stage の両方を個別に digest pinning する。
- `FROM ${BASE_IMAGE}` のような変数展開は、コミットされた値が digest pinning 済みであると確認できる場合のみ許可する。
- 公式または組織管理のイメージを優先する。
- Dockerfile 内でリモートスクリプトを実行する場合は、同じ変更内で checksum または signature の検証を入れる。

## lockfile 整合性

- manifest と lockfile は常に整合していなければならない。
- install や lockfile の更新が失敗した場合、manifest の変更だけを残して終了してはならない。
- 依存関係を削除・更新した場合も、lockfile を必ず更新する。

## エージェントの完了条件

依存関係の追加・更新、または Docker ベースイメージの変更を行った場合の完了条件は以下の通りとする。

- 新規の依存関係または新規イメージの理由を説明できる
- 固定バージョンまたは digest pinning が適用されている
- lockfile が更新されている
- 未確認事項がある場合は `UNKNOWN` として明示している
