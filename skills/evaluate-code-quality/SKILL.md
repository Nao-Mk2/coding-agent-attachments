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
- CPU、メモリ、DB、ネットワーク、I/O、ロック競合などの資源消費と性能劣化
- 理解容易性と変更容易性
- リポジトリで明文化されたアーキテクチャ上の責務と依存方向
- 単一責任の原則に基づく変更理由の分離
- 変更された仕様を直接アサートするテストの不足
- レビュー対象外のシステムとの契約に依存する確認事項

指摘の採用・除外、分類、証拠水準、例外の判定規則は [references/review-contract.md](references/review-contract.md) に集約されている。評価前に同文書を読み、最終報告時に [references/output-template.md](references/output-template.md) を適用する。
アーキテクチャ、境界、責務、依存方向を評価する場合は、判断前に [references/architecture-responsibility.md](references/architecture-responsibility.md) を読む。

## 入力と証拠の収集

レビュー対象は、GitHub Pull Request、`staged`、HEADとの差分を基本とする。貼り付けられたdiffも扱えるが、リポジトリ文脈を確認できない判断は [references/review-contract.md](references/review-contract.md) の「不確実性」として扱う。

最初は変更の全容を把握するために必要な情報だけを収集する。

- PRでは、最初にbase SHAとhead SHAを確定し、以後の主担当とsub-agentの調査へ同じSHAを使用する。その後、タイトル、本文、変更ファイル、diff統計、CI結果、関連Issue・仕様を確認する。per-file patchは、主担当または委譲先が担当観点に必要なファイルだけを読む。
- PRの証拠は原則として`git diff <base_sha>...<head_sha>`、`git show <head_sha>:<path>`、`git show <base_sha>:<path>`から収集する。作業中のHEAD、index、working treeをPRの証拠として使用しない。
- `staged`では`git diff --cached`とindex上の内容だけを対象とし、unstaged差分を混ぜない。指定がなければHEADとの差分を確認する。
- 変更ファイル一覧とdiff統計から、影響する境界、共有処理、利用経路を特定する。
- 差分だけで判断せず、変更箇所の周辺、呼び出し元、公開契約、既存テストを必要な範囲で読む。
- 変更後の要件と維持すべき制約を整理し、設計と実装を照合する（[references/review-contract.md](references/review-contract.md) の「変更後の要件から設計を評価する」）。
- 問題条件の到達可能性を確認する際は、公開契約、入力制約、データ制約、実際の利用経路を区別して調べる（判定規則は [references/review-contract.md](references/review-contract.md) の「仕様充足ゲート」に従う）。
- 外部システムの挙動を前提にする変更では、リポジトリ内の仕様、クライアント実装、テスト、関連資料から契約を確認する（確認できない場合の扱いは [references/review-contract.md](references/review-contract.md) の「レビュー対象と外部システムの責務境界」に従う）。
- 生成物とvendorは原則として意味解析の対象外とする。ただし、公開型や契約への影響確認に必要な場合は読む。
- 提供済みのCI結果と、コードからの推論を区別する。

不確実性を減らせる場合に限り、安全な対象テストまたは静的検査を実行してよい。依存関係の導入、コード生成、ファイルを書き換える検査、無関係なフルスイートは実行しない。

## 調査の委譲

主担当のコンテキストをdiff全文や調査過程で埋めない。小さく局所的で、公開契約、データ、権限、外部境界を変更しない差分は主担当が直接確認する。それ以外は、利用可能なsub-agentへ必要な観点だけを1〜3件委譲する。

- **挙動と仕様テスト**: 挙動変更、共有処理、複数の利用経路、事業ルール、不変条件を調査する。
- **セキュリティ**: 認証・認可、入力、機密データ、秘密情報、外部通信、依存関係などの境界を調査する。
- **パフォーマンス**: CPU、メモリ、DB、ネットワーク、ディスクI/O、外部API呼び出し、ロック競合、各種プール、レイテンシへの影響を調査する。
- **理解・変更容易性**: 分散した不変条件、過剰な間接化、追跡しにくいデータフローを調査する。
- **アーキテクチャと責務**: リポジトリで明文化された責務、依存方向、境界型、ポート、単一責任、変更理由の混在を調査する。

ユーザーがアーキテクチャ、レイヤ責務、依存方向、単一責任を明示的に依頼した場合は、差分の大小にかかわらず**アーキテクチャと責務**専用のsub-agentへ委譲する。通常のコードレビューでも、次のいずれかがある場合は同じ担当へ委譲する。

- 複数のパッケージやモジュールを跨ぐ変更
- interface、port、adapter、client、repositoryの変更
- command、DTO、event、公開型の変更
- 依存注入やアプリケーション組み立ての変更
- 業務判断、外部通信、永続化、表示変換の移動

小さく局所的で、境界や依存関係を変えない差分は主担当が直接確認してよい。専用sub-agentには [references/architecture-responsibility.md](references/architecture-responsibility.md) と [references/review-contract.md](references/review-contract.md) を読ませ、PRでは固定したbase SHAとhead SHAを明示する。変更概要やdiffの再掲を求めず、同referenceの返却形式に従わせる。

sub-agentを利用するレビューでは、パフォーマンスを他の観点と混ぜず、専用のsub-agentへ委譲する。sub-agentを利用できない場合や主担当が直接確認する小さな差分でも、パフォーマンスを独立した観点として調査する。

複数観点を独立に調査できる場合は並列に委譲する。sub-agentには、担当観点に関係する変更後の要件が当初から存在したと仮定して設計を評価させる。
変更概要の作成やdiffの再掲を求めず、[references/review-contract.md](references/review-contract.md) の該当する判定規則に従ってリポジトリを直接調査させ、次の候補だけを簡潔に返させる。

- 指摘候補: `Must`または`Should`、観点、タイトル、`path:line`、コードから確定した挙動、到達可能性の根拠、期待仕様の根拠、結論を反転させる未確認前提（`なし`または具体的内容）、発生条件、影響、対応案、確信度
- パフォーマンス計測候補: タイトル、`path:line`、負荷増加の仕組み、顕在化しうる条件、懸念する資源と影響、計測案
- テスト不足候補: 対象仕様、実装箇所、現在のテスト証拠、不足するアサーション、推奨テスト、優先度
- 外部契約候補: 対象システム、リポジトリ側の前提、確認できない外部契約、契約が満たされない場合の影響、確認先
- 不確実性候補: 判断できないこと、重要な理由、確認に必要な情報

候補作成段階でも、[references/review-contract.md](references/review-contract.md) の「仕様充足ゲート」「レビュー対象と外部システムの責務境界」「不確実性」を適用させる。結論を反転させる未確認前提がある候補は`Must`/`Should`候補として返さず、外部契約に依存するなら外部契約候補、レビュー対象が所有する仕様・期待結果に依存するなら不確実性候補として返させる。候補がなければ、該当なしとだけ返させる。sub-agentを利用できない場合は、同じ観点を主担当が確認する。

## 統合

sub-agentの候補をそのまま転記しない。主担当が根拠箇所を直接確認したうえで、[references/review-contract.md](references/review-contract.md) の判定規則を適用して最終的な採否・分類・統合を確定する。

- **通常の指摘候補**: 「証拠の扱い」「仕様充足ゲート」「指摘の分類」に従い、必要な証拠と仕様充足ゲートの3点を満たすものだけを残す。仕様充足ゲートで未確認前提により現在の実装が正しくなり得る候補は、「レビュー対象と外部システムの責務境界」「不確実性」に従って確認事項へ移す。
- **アーキテクチャと責務の候補**: 主担当が固定した比較対象のbaseとheadをともに確認し、「5. アーキテクチャ上の責務と単一責任」（差分分類の定義は [references/architecture-responsibility.md](references/architecture-responsibility.md)）に従って採否・除外・不確実性への振り分けを行う。
- **パフォーマンス計測候補**: 「3. パフォーマンス上の計測候補」に従い、計測候補としての採否、除外、および通常の指摘・セキュリティ・外部契約への振り分けを行う。
- **外部契約候補と不確実性候補**: 「レビュー対象と外部システムの責務境界」「不確実性」に従い、専用セクションと不確実性の振り分け、リポジトリ内根拠に基づく昇格・除外、条件付き判断の整理を行う。
- **テスト不足候補と重複整理**: 「6. 仕様をアサートするテストの不足」「重複と統合の扱い」に従い、優先度判定、同一原因の統合、未確定仕様や性能テスト不足に関する重複報告の除外を行う。

## 最終報告

[references/output-template.md](references/output-template.md) の5セクションと出力規則だけを適用して報告する。変更概要、品質特性表、総合リスク分類、一般的な追加テスト一覧は出力しない。

PRへコメントを投稿するのは、ユーザーが明示的に依頼した場合だけとする。ユーザーの言語に合わせ、指定がなければ日本語で報告する。
