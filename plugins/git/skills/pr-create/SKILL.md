---
name: pr-create
description: 現在のブランチから Ready for review の PR を作成します。テンプレートに従い、ラベルを自動で選びます。Use when PR の作成、プルリクエストの作成を求められた際に使用する。
argument-hint: '[--base <branch>]'
allowed-tools:
  - Bash
  - Read
  - Glob
  - Grep
  - Skill
  - Task
  - TaskCreate
  - TaskUpdate
  - TaskList
---

# PR 作成ワークフロー

未コミットの変更があれば、推奨度が最も高いメッセージを使い、確認なしでコミットします。現在のブランチから Ready for review の PR を作成します。

## 重要な原則

1. **PR タイトル・description の言語は対象リポジトリに従う** - 既存の PR やコミット履歴を確認し、リポジトリで使用されている言語 (日本語/英語等) に合わせる
2. **日本語で PR タイトル・description を書く場合は `japanese-text-style` スキルに従う** - スペース、句読点、括弧のルールを適用する
3. PR は Ready for review で作成する。作成後の監視は行わない
4. **PR タイトルは Conventional Commits に準拠する** - コミットが 1 つの場合はそのメッセージをそのまま使用し、2 つ以上の場合は commit-proposer subagent で生成する
5. **PR テンプレートがある場合は必ず準拠する**
6. **ラベルはリポジトリに存在するもののみ使用する**

## 作業開始前の準備

**必須:** 作業開始前に TaskList で残存タスクを確認し、存在する場合は全て TaskUpdate({ status: "deleted" }) で削除する。その後、TaskCreate ツールで以下のステップをタスクとして登録する:

```
TaskCreate({ subject: "事前確認", description: "ブランチ状態、リモート差分を確認", activeForm: "事前確認を実行中" })
TaskCreate({ subject: "未コミット変更のコミット", description: "変更があれば推奨候補 1 で確認なしにコミット", activeForm: "未コミット変更をコミット中" })
TaskCreate({ subject: "PR テンプレートの確認", description: "PULL_REQUEST_TEMPLATE.md を探索・読み込み", activeForm: "PR テンプレートを確認中" })
TaskCreate({ subject: "PR タイトルの生成", description: "コミットが 1 つならそのメッセージを使用、2 つ以上なら commit-proposer subagent で生成", activeForm: "PR タイトルを生成中" })
TaskCreate({ subject: "ラベルの選択", description: "リポジトリのラベル一覧から適切なものを選択", activeForm: "ラベルを選択中" })
TaskCreate({ subject: "PR 作成", description: "gh pr create で Ready for review の PR を作成", activeForm: "PR を作成中" })
TaskCreate({ subject: "完了報告", description: "PR URL を報告し、ブラウザで開く", activeForm: "完了報告を作成中" })
```

各ステップの開始時に TaskUpdate で `in_progress` に、完了時に `completed` に更新する。

## 実行手順

### 1. 事前確認

以下を確認する:

```bash
# 現在のブランチと状態を確認
git status
git branch --show-current

# ベースブランチを確認 (引数で指定されていない場合は main または master)
git remote show origin | grep 'HEAD branch'

# リモートとの差分を確認 (<base> は上記で確認したベースブランチに置き換える)
git log origin/<base>..HEAD --oneline
```

**確認事項:**

- 未コミットの変更があるか (次のステップで対応)
- ベースブランチとの差分があるか (未コミットの変更も含む)

### 2. 未コミットの変更を自動でコミットしてプッシュ

変更がなければ「公開前の検査」に進みます。変更がある場合は、承認を求める `commit` スキルを呼び出さず、次の手順でコミットします。

1. `git status --short --untracked-files=all` で、ステージング済み、未ステージング、未追跡のファイルを確認します。各ディレクトリで `.env`、`.env.*`、`*.env`、`*.pem`、`*.key`、`credentials*`、`*secret*`、`*token*` に一致するファイルを探します。この例に限らず、機密情報を含むおそれのあるファイルはすべて対象です。該当する場合はパスだけを報告し、`git add` の前に処理を中止します。
2. ステージング前に、変更したファイルの内容をローカルで検査します。ステージング済みの差分、未ステージングの差分、未追跡ファイルの内容をすべて対象にします。リポジトリのシークレット検査ツールを使います。なければローカルでパターン検索し、秘密鍵、トークン、パスワードの埋め込みを調べます。検出した値は表示せず、ファイル名だけを出力します。検出時や検査を完了できない場合は、コミットとプッシュを中止します。
3. 検査を通った変更だけを `git --literal-pathspecs add -- <検査済みのファイルパス>...` でステージングします。検査後に変更が増えたり、内容が変わったりした場合は、手順 1 からやり直します。`git diff --cached --quiet` が終了コード 0 を返したら、コミットを省きます。
4. Task ツールで `git:commit-proposer` を直接呼び出し、ステージング済みの差分からコミットメッセージの候補を推奨順に提案させます。
5. 推奨度が最も高いメッセージ (候補 1) を採用し、ユーザーの確認を待たずに `git commit` を実行します。フックが失敗した場合は、フックを無効にせず、原因を修正して機密情報の検査からやり直します。解決できなければ処理を中止します。

#### 公開前の検査

フックが成功してもステージング内容は変わることがあります。コミットの有無にかかわらず、プッシュや PR 作成の前に次の手順で検査します。

1. `git rev-parse HEAD` で先端の SHA を記録します。`git rev-list origin/<base>..<SHA>` が空なら、PR を作成せずに終了します。
2. 列挙した各コミットの変更ファイルと内容を、ステージング前と同じ基準で検査します。作業ツリーや最終差分だけでなく、フック適用後の実際のコミットを調べます。機密情報を検出した場合や検査を完了できない場合は、プッシュと PR 作成を中止します。
3. 未プッシュの場合は `git push origin <SHA>:refs/heads/<branch>` で検査済みのコミットだけを送ります。プッシュに失敗したら処理を中止します。

### 3. PR テンプレートの確認

```bash
# テンプレートファイルを探す
ls -la .github/PULL_REQUEST_TEMPLATE.md 2>/dev/null || \
ls -la .github/PULL_REQUEST_TEMPLATE/ 2>/dev/null || \
ls -la docs/PULL_REQUEST_TEMPLATE.md 2>/dev/null
```

テンプレートが存在する場合は Read ツールで内容を確認し、そのフォーマットに準拠した description を作成する。

### 4. PR タイトルの生成

`git log origin/<base>..HEAD --oneline` を実行し、コミット数を確認する (ステップ 2 で新規コミットが追加された可能性があるため、必ずここで再取得する)。

**コミットが 1 つの場合:** `git log origin/<base>..HEAD -1 --format='%s'` で subject のみ取得し、そのまま PR タイトルとして使用する。commit-proposer subagent の呼び出しはスキップする。

**コミットが 2 つ以上の場合:** commit-proposer subagent を Task ツールで呼び出す。

```
Task({
  subagent_type: "git:commit-proposer",
  description: "PR タイトル候補の生成",
  prompt: "PR のコミット履歴から PR タイトル候補を提案してください。ベースブランチ: <base>。PR タイトルとして Conventional Commits 形式で提案してください。"
})
```

subagent がコミット履歴の分析、commitlint 設定の確認、PR タイトル候補の生成を実行する。

### 5. ラベルの選択

```bash
# リポジトリのラベル一覧を取得
gh label list --json name,description
```

変更内容に基づいて適切なラベルを選択する:

| 変更タイプ       | 推奨ラベル               |
| ---------------- | ------------------------ |
| 新機能追加       | `enhancement`, `feature` |
| バグ修正         | `bug`, `fix`             |
| ドキュメント     | `documentation`, `docs`  |
| リファクタリング | `refactor`, `tech-debt`  |
| テスト追加       | `test`, `testing`        |
| 依存関係更新     | `dependencies`           |
| 破壊的変更       | `breaking-change`        |

存在しないラベルは使用しない。

### 6. PR 作成

ローカルとリモートの対象ブランチがどちらも検査済みの SHA を指していることを確認します。確認できなければ中止します。一致した場合だけ Ready for review の PR を作成します。

```bash
gh pr create \
  --title "<タイトル>" \
  --body "<説明>" \
  --base <ベースブランチ> \
  --head <branch> \
  --label "<ラベル1>,<ラベル2>" \
  --assignee @me
```

### 7. 完了報告

作成された PR の URL を報告し、ブラウザで開く:

```bash
# PR の URL を取得
gh pr view --json url --jq '.url'

# ブラウザで PR を開く
gh pr view --web
```

**報告フォーマット:**

```
## PR 作成完了

- **PR:** #<number>
- **タイトル:** <タイトル>
- **URL:** <url>
- **状態:** Ready for review

ブラウザで PR を開きました。
```

## エラーハンドリング

### gh CLI が使用できない場合

GitHub MCP ツールにフォールバックする:

- `mcp__github__create_pull_request` で PR 作成 (`draft: false`)
- `mcp__github__list_labels` でラベル取得

### 認証エラー

```bash
gh auth status
gh auth login
```

### リモートブランチが存在しない

手順 2 の「公開前の検査」に戻ります。
