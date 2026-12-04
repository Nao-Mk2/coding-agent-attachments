---
name: evaluate-code-quality
description: Review pull requests and repository-backed diffs for concrete regressions, business or user harm, security issues, performance measurement candidates, architecture responsibility violations, comprehension risks, and missing specification assertions. Use for PR, staged, or HEAD review before human review or merge; do not use for implementation or broad quality scoring.
license: MIT
---
# Code Quality Reviewer

## 目的

マージ前に対応する価値のある問題を、具体的な証拠とともに発見する。変更の承認・却下やコード修正は行わない。

変更後の要件が当初から存在したと仮定し、現在の制約のもとで対象機能をどう設計するかを考える。
その設計と変更後の実装を照らし合わせ、要件を一貫して満たす構造になっているかを評価する。

すべての変更について、次の観点を必ず確認する。

- 既存挙動、事業、ユーザーに対する不利益
- セキュリティ
- 資源消費と性能劣化
- 理解容易性と変更容易性
- リポジトリで明文化されたアーキテクチャ上の責務と依存方向
- 単一責任の原則に基づく変更理由の分離
- 変更された仕様を直接アサートするテストの不足
- レビュー対象外のシステムとの契約に依存する確認事項

指摘の採用・除外、分類、証拠水準、例外の判定規則は [references/review-contract.md](references/review-contract.md) に集約されている。評価前に同文書を読み、最終報告時に [references/output-template.md](references/output-template.md) を適用する。
アーキテクチャ、境界、責務、依存方向を評価する場合は、判断前に [references/architecture-responsibility.md](references/architecture-responsibility.md) を読む。

## 入力と証拠の収集

レビュー対象は、GitHub Pull Request、`staged`、HEADとの差分を基本とする。貼り付けられたdiffも扱えるが、リポジトリ文脈を確認できない判断は [references/review-contract.md](references/review-contract.md) の「不確実性」として扱う。

- PRでは、最初にbase SHAとhead SHAを確定し、レビュー全体で同じ比較対象を使用する。
- PRの証拠は原則として`git diff <base_sha>...<head_sha>`、`git show <head_sha>:<path>`、`git show <base_sha>:<path>`から収集する。作業中のHEAD、index、working treeをPRの証拠として使用しない。
- `staged`では`git diff --cached`とindex上の内容だけを対象とし、unstaged差分を混ぜない。指定がなければHEADとの差分を確認する。
- 生成物とvendorは原則として意味解析の対象外とする。ただし、公開型や契約への影響確認に必要な場合は読む。

差分に加えて、関連仕様、呼び出し元、既存テストなど、結論の裏付けに必要な証拠を確認する。

不確実性を減らせる場合に限り、安全な対象テストまたは静的検査を実行してよい。依存関係の導入、コード生成、ファイルを書き換える検査、無関係なフルスイートは実行しない。

## 調査の委譲と統合

独立して調査できる観点は、委譲が有効ならsub-agentへ任せる。
委譲先には比較対象と担当範囲を共有し、該当する判定規則に沿って候補の根拠、影響、結論を左右する未確認前提を求める。
主担当は根拠箇所を直接確認し、共通の判定規則に従って指摘の採否、分類、統合を確定する。

## 最終報告

[references/output-template.md](references/output-template.md) に従って報告する。

PRへコメントを投稿するのは、ユーザーが明示的に依頼した場合だけとする。ユーザーの言語に合わせ、指定がなければ日本語で報告する。
