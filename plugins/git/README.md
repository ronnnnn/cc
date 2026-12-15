# Git Plugin

Git/GitHub 操作を効率化する Claude Code plugin です。

## 機能

### Skills

| スキル                     | 説明                                                            |
| -------------------------- | --------------------------------------------------------------- |
| `/git:commit`              | 全変更をステージングし、Conventional Commits 形式でコミット     |
| `/git:pr-create`           | PR を作成 (テンプレート準拠、ラベル自動選択)                    |
| `/git:pr-review`           | PR を複数 AI でレビューし、指摘箇所にコメントを投稿             |
| `/git:pr-fix`              | レビュー指摘を修正 (妥当性判断、コミット/返信前に承認)          |
| `/git:pr-update`           | PR のタイトルと description を最新化                            |
| `/git:japanese-text-style` | 日本語テキストのスペース・句読点・括弧・文体ルール              |
| `/git:pr-explain`          | PR の変更内容を包括的に収集・分析し、丁寧に解説 (`--html` 対応) |
| `/git:pr-ci`               | CI 失敗の調査・修正 (ci-analyzer subagent で原因分析)           |
| `/git:pr-status`           | PR のステータス (CI、レビュー、マージ可否) を簡潔に報告         |
| `/git:pr-watch`            | PR を定期監視し、レビュー/CI 失敗を自動修正・コミット・プッシュ |

### Agents

| エージェント          | 説明                                                                    |
| --------------------- | ----------------------------------------------------------------------- |
| `ci-analyzer`         | CI 失敗のログを取得・分析し、原因と修正方針を構造化レポートで返却       |
| `commit-proposer`     | 変更差分を分析し、commitlint 設定に準拠したコミットメッセージ候補を提案 |
| `pr-status-collector` | PR のステータス情報 (メタデータ、CI、レビュー、マージ可否) を収集       |

## インストール

### マーケットプレースから (推奨)

```bash
# 1. マーケットプレースを追加
/plugin marketplace add ronnnnn/cc

# 2. プラグインマネージャーを開く
/plugin

# 3. Discover タブで "git" を選択してインストール
```

または CLI から直接インストール:

```bash
/plugin install git@cc
```

**インストールスコープ:**

| スコープ  | 説明                                   |
| --------- | -------------------------------------- |
| `user`    | 全プロジェクトで使用可能 (デフォルト)  |
| `project` | このリポジトリの全コラボレーターで共有 |
| `local`   | このリポジトリで自分のみ使用           |

スコープを指定してインストール:

```bash
claude plugin install git@cc --scope project
```

詳細は [Discover and install prebuilt plugins through marketplaces](https://code.claude.com/docs/en/discover-plugins) を参照。

## 使い方

### コミット

```bash
/git:commit  # 全変更をステージングしてコミット
```

**ワークフロー:**

1. 全変更 (unstaged + untracked) を自動ステージング
2. **commit-proposer subagent** が差分分析・commitlint 確認・メッセージ候補生成
3. **コミットメッセージ候補を最大 3 つ提示** (推奨度順)
4. **ユーザー承認を取得**
5. 選択されたメッセージでコミット実行

### PR 作成

```bash
/git:pr-create              # 現在のブランチから PR を作成
/git:pr-create --base main  # ベースブランチを指定
```

**自動処理:**

- 未コミットの変更があれば、最も推奨するメッセージ (候補 1) で確認なしにコミット
- Ready for review で PR を作成
- PR タイトルは **Conventional Commits** 形式 (commitlint 設定があれば準拠)
- `.github/PULL_REQUEST_TEMPLATE.md` に準拠した description
- リポジトリのラベルから適切なものを自動選択
- Assignee は PR 作成者自身
- **完了後、ブラウザで PR を自動的に開く**

### レビュー指摘の修正

```bash
/git:pr-fix      # 現在のブランチの PR を修正
/git:pr-fix 123  # PR #123 を修正
```

**ワークフロー:**

1. 未解決 (unresolved) のレビューコメントを取得
2. 各コメントがレビューかを判定し、レビューの妥当性を判断 (利用枠不足の通知など指摘を含まないものには返信しない)
3. 修正が必要なもののみ修正
4. **commit-proposer subagent** でコミットメッセージ生成
5. **コミット前にユーザー承認を取得**
6. Conventional Commits 形式でコミット実行
7. **返信コメント前にユーザー承認を取得**
8. レビューコメントに返信 (お礼などの定型句は含めず、対応内容と理由のみ)

### PR タイトルと description の更新

```bash
/git:pr-update      # 現在のブランチの PR を更新
/git:pr-update 123  # PR #123 を更新
```

**自動処理:**

- 全コミットを確認し、タイトルと description が古くなっていれば更新
- タイトルは **Conventional Commits** 形式 (commitlint 設定があれば準拠)
- description はテンプレートまたは既存フォーマットに準拠
- **タイトルと description をまとめて確認・更新**

### PR レビュー

```bash
/git:pr-review                                    # 現在のブランチの PR をレビュー
/git:pr-review 123                                # PR #123 をレビュー
/git:pr-review https://github.com/owner/repo/123 # URL で指定
```

**ワークフロー:**

1. PR の差分を取得
2. **code-reviewer subagent** で並列レビュー (Claude / Codex (codex-plugin-cc コマンド優先・MCP フォールバック) / Antigravity MCP)
3. インラインコメント案を作成
4. **コメント投稿前にユーザー承認を取得**
5. 承認後、PR にコメントを投稿

### PR 解説

```bash
/git:pr-explain https://github.com/owner/repo/pull/123  # URL で指定
/git:pr-explain 123                                      # PR 番号で指定
/git:pr-explain                                          # ローカル変更 → PR → 直近コミットの優先度で対象を決定
/git:pr-explain 123 --html                               # 解説を HTML ドキュメントとして出力
```

**ワークフロー:**

1. PR のメタデータ、description、diff、レビューコメント、PR コメントを包括的に収集
2. 変更対象の**呼び出し元・依存先・型定義・テスト**を LSP で探索し、diff に映っていない既存システムを把握
3. 以下の構造で丁寧に解説:
   - **対応概要**: 変更内容を簡潔に説明
   - **背景説明**: 前提となる仕組み (読み飛ばし可) と、この変更の動機
   - **直感**: トイデータの Before/After で「何が本質的に変わったか」を提示
   - **実装説明**: 処理の流れを理解しやすい順序で解説
4. `--html` 指定時は解説を中間 md に書き出し、**`dev:docs-html` に委譲**して単一 HTML を生成 (未導入時はコマンドライン出力にフォールバック)

**出力形態:**

| 指定              | 出力                                                         |
| ----------------- | ------------------------------------------------------------ |
| なし (デフォルト) | コマンドラインに Markdown で出力。ファイルは作成しない       |
| `--html`          | `dev:docs-html` 経由で図解付きの単一 HTML ドキュメントを生成 |

### PR ステータス確認

```bash
/git:pr-status                                     # 現在のブランチの PR のステータスを確認
/git:pr-status 123                                 # PR #123 のステータスを確認
/git:pr-status https://github.com/owner/repo/pull/123  # URL で指定
```

**ワークフロー:**

1. PR のメタデータ、CI、レビュー、マージ可否を **pr-status-collector subagent** で並列収集
2. 簡潔なステータスレポートを作成:
   - **基本情報**: タイトル、作成者、ブランチ、変更規模
   - **CI ステータス**: 各チェックの成功/失敗/進行中
   - **レビューステータス**: 承認状況と未解決コメントのサマリ
   - **マージ可否**: コンフリクト有無、必須チェック通過状況
   - **次のアクション**: 状況に応じた推奨アクション

### CI 失敗の調査・修正

```bash
/git:pr-ci      # 現在のブランチの PR の CI を調査・修正
/git:pr-ci 123  # PR #123 の CI を調査・修正
```

**ワークフロー:**

1. PR の CI チェック状態を取得
2. **ci-analyzer subagent** が失敗ログを分析し原因を特定
3. 分析結果と修正計画をユーザーに提示
4. **修正方針の承認を取得**
5. コードを修正しローカルで検証
6. **コミット前にユーザー承認を取得**
7. Conventional Commits 形式でコミット・プッシュ

### PR 監視・自動修正

```bash
/git:pr-watch      # 現在のブランチの PR を監視
/git:pr-watch 123  # PR #123 を監視
```

**ワークフロー:**

1. PR のレビューコメントと CI 失敗を **2 分間隔で定期監視**
2. 未解決のレビューコメントを検出 → 妥当性判断 → **自動修正・コミット・プッシュ**
3. CI 失敗を検出 → **ci-analyzer subagent** で原因分析 → **自動修正・コミット・プッシュ**
4. レビューコメントに **自動返信・resolve・+1 リアクション** (指摘を含まない通知・サマリーには返信しない)
5. **ユーザー確認なし** で全ステップを自律実行
6. アイドル上限 30 分 / 絶対上限 120 分で自動終了

## 前提条件

- **Git** がインストールされていること
- PR 関連コマンドには **gh CLI** が必要

```bash
# Git 確認
git --version

# gh CLI 確認 (PR コマンド用)
gh --version
gh auth status
```

## ファイル構造

```
git/
├── .claude-plugin/
│   └── plugin.json          # Plugin マニフェスト
├── skills/
│   ├── commit/
│   │   └── SKILL.md         # コミットスキル
│   ├── pr-create/
│   │   └── SKILL.md         # PR 作成スキル
│   ├── pr-review/
│   │   └── SKILL.md         # PR レビュースキル
│   ├── pr-fix/
│   │   └── SKILL.md         # レビュー修正スキル
│   ├── pr-update/
│   │   └── SKILL.md         # Description 更新スキル
│   ├── japanese-text-style/
│   │   └── SKILL.md         # 日本語テキストスタイルガイド
│   ├── pr-explain/
│   │   ├── SKILL.md         # PR 解説スキル
│   │   └── references/
│   │       └── writing-guide.md  # 解説の文体・図示ガイド
│   ├── pr-ci/
│   │   └── SKILL.md         # CI 失敗の調査・修正スキル
│   ├── pr-watch/
│   │   └── SKILL.md         # PR 監視・自動修正スキル
│   └── pr-status/
│       └── SKILL.md         # PR ステータス報告スキル
├── agents/
│   ├── ci-analyzer.md          # CI 失敗分析エージェント
│   ├── commit-proposer.md      # コミットメッセージ提案エージェント
│   └── pr-status-collector.md  # PR ステータス情報収集エージェント
└── README.md
```

## 技術仕様

| 項目             | 内容                                   |
| ---------------- | -------------------------------------- |
| **ツール**       | git, gh CLI (PR 用)                    |
| **言語**         | 日本語                                 |
| **コミット形式** | Conventional Commits / commitlint 準拠 |

## トラブルシューティング

### gh CLI が認証されていない

```bash
gh auth login
```

### PR が見つからない

現在のブランチに関連する PR がない場合は、PR 番号を明示的に指定してください:

```bash
/git:pr-fix 123
```

### コミットする変更がない

```
コミットする変更がありません。
```

### pre-commit hook が失敗した

hook のエラーを確認し、問題を修正してから再度コマンドを実行してください。
