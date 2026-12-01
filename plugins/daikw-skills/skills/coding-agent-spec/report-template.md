# Coding Agent Spec Report

Date: <確認時点>
Targets: <依頼された製品・バージョン・CLI/アプリなどのsurface>
Topics: <仕様上の問い>

## Summary

問いへの回答と、互換性や実装判断に影響する点。

## Agent Details

対象ごとに該当するトピックのみを記載する。

| 論点 | 確認する内容 |
|---|---|
| Hooks | イベント、入力スキーマ、出力制御、終了コード、対象バージョン |
| Config | 設定元、読み込み順、上書き、スキーマ |
| MCP | 設定と接続、利用可能な機能、権限、制限 |
| CLI | 正確なコマンド・フラグ、入出力、バージョン |
| Extensions | スキル/エージェントの発見、適用、参照、仕様差 |
| Sessions | 保存と再開の範囲、既存セッションへの適用 |

## Cross-Agent Comparison

比較を依頼されたときに使用し、列は実際の対象のみにする。

| Feature | <Agent A / version> | <Agent B / version> | 根拠・条件 |
|---|---|---|---|
| <依頼された比較軸> | … | … | … |

## Assumptions

公式の記載・実装・実測に基づく事実と、それらから推測した部分を区別する。

## Unknown / Needs Verification

不明な論点、調査した範囲、確定に必要な証拠。

## Sources

URLまたは実装箇所、バージョン/確認時点、どの主張の裏付けとなるか。
