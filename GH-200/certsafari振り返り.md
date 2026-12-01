# GitHub Actions Expert (GH-200) 学習まとめ

このチャットで扱った内容を、試験前に振り返りやすいようにテーマ別に整理する。

---

# 1. GitHub Actions の基本構造

GitHub Actions の基本的な階層は次のとおり。

```text
Workflow
└── Job
    └── Step
        ├── uses
        └── run
```

例：

```yaml
name: Node.js CI

on:
  push:
    branches:
      - main

jobs:
  test:
    runs-on: ubuntu-latest

    steps:
      - uses: actions/checkout@v4

      - run: npm ci

      - run: npm test
```

## `runs-on`

JobをどのRunnerで実行するかを指定する。

```yaml
runs-on: ubuntu-latest
```

代表例：

```yaml
runs-on: ubuntu-latest
runs-on: windows-latest
runs-on: macos-latest
```

### 注意

`runs-on` を省略すると自動的に `ubuntu-latest` になる、という理解は誤り。

Jobを実行するRunnerは `runs-on` で指定する。

---

# 2. `actions/checkout` と `GITHUB_WORKSPACE`

`actions/checkout` は、リポジトリのファイルをRunnerにチェックアウトするAction。

```yaml
- uses: actions/checkout@v4
```

チェックアウトされたファイルは、Runner上の `GITHUB_WORKSPACE` に配置される。

```mermaid
flowchart TD
    A[Workflow開始] --> B[GitHub-hosted runner]
    B --> C[actions/checkout]
    C --> D[GITHUB_WORKSPACE]
    D --> E[src]
    D --> F[package.json]
    D --> G[package-lock.json]
```

重要なのは、

```text
actions/checkout
    ↓
リポジトリ取得
    ↓
GITHUB_WORKSPACEに配置
```

という関係。

---

# 3. Docker Container Action

Docker Container Actionは、

> Action専用の実行環境をDockerイメージとしてまとめたい

場合に利用する。

例えば、

- 特定バージョンのPython
- Linuxパッケージ
- 独自CLI
- 特定のライブラリ

などが必要なActionに向いている。

```mermaid
flowchart TD
    A[actions/checkout] --> B[GITHUB_WORKSPACE]
    B --> C[Docker Container Action起動]
    B -->|mount| C
    C --> D[リポジトリのファイルを利用]
```

つまり、

```text
checkout
→ GITHUB_WORKSPACEにリポジトリ配置

Docker Action
→ GITHUB_WORKSPACEをコンテナから利用
```

と分けて理解する。

---

# 4. Dependency Cache

依存キャッシュは、`npm ci` などで毎回すべてのパッケージをネットワークから取得することを避けるために利用する。

例：

```yaml
steps:
  - uses: actions/checkout@v4

  - uses: actions/cache@v4
    with:
      path: ~/.npm
      key: ${{ runner.os }}-npm-${{ hashFiles('**/package-lock.json') }}

  - run: npm ci
```

## `hashFiles()`

```yaml
hashFiles('**/package-lock.json')
```

は、`package-lock.json` の内容からハッシュを計算する。

```mermaid
flowchart TD
    A[package-lock.json] --> B[hashFiles]
    B --> C[ハッシュ値]
    C --> D[Cache Key]
    D --> E{同じCache Keyが存在?}
    E -->|Yes| F[キャッシュ復元]
    E -->|No| G[新しいキャッシュ]
    F --> H[npm ci]
    G --> H
```

`package-lock.json` が変わると、基本的にハッシュ値も変わる。

```text
変更前
package-lock.json
→ abc123

変更後
package-lock.json
→ xyz789
```

## npmの場合

一般的には `node_modules` をそのまま再利用するのではなく、

```text
~/.npm
```

をキャッシュする。

そのため、

```text
Cache Hit
 ↓
~/.npm 復元
 ↓
npm ci
 ↓
キャッシュ済みパッケージを利用
 ↓
ダウンロード量減少
 ↓
高速化
```

となる。

---

# 5. Jobの並列実行と `needs`

## 並列実行

Job同士に依存関係を設定しなければ、並列実行できる。

```yaml
jobs:
  build:
    runs-on: ubuntu-latest

  test:
    runs-on: ubuntu-latest
```

```mermaid
flowchart LR
    A[Workflow] --> B[Build]
    A --> C[Test]
```

## 直列実行

```yaml
test:
  needs: build
```

とすると、

```mermaid
flowchart LR
    A[Workflow] --> B[Build]
    B --> C[Test]
```

となる。

覚え方：

```text
needsなし
→ 並列

needsあり
→ 依存先の完了を待つ
```

---

# 6. Larger Runner

通常より多くのCPUやメモリを持つGitHub-hosted runner。

目的は、

```text
Job並列化
→ Workflow全体を短縮

Larger Runner
→ Jobそのものを高速化
```

という違い。

Larger RunnerはOrganization側などで準備してから、そのラベルを指定する。

```yaml
jobs:
  build:
    runs-on: ubuntu-8-core
```

---

# 7. `workflow_dispatch`

WorkflowをGitHub UIなどから手動実行したい場合に使用する。

```yaml
on:
  workflow_dispatch:
    inputs:
      tag:
        description: Release tag
        required: true
        type: string

      environment:
        description: Target environment
        required: false
        type: string
        default: development
```

## `required` と `default`

```text
required
→ ユーザーに入力を要求するか

default
→ 入力されなかった場合に使う値
```

したがって、

```yaml
required: false
```

だからといって、

```yaml
default:
```

が必須になるわけではない。

## Input Type

代表例：

```yaml
type: string
type: boolean
type: choice
type: environment
```

注意：

```yaml
type: boolean # OK
type: bool    # NG
```

---

# 8. Reusable Workflow

別Workflowから再利用するWorkflow。

呼び出される側では、

```yaml
on:
  workflow_call:
```

を使用する。

例：

```yaml
name: Reusable Deploy

on:
  workflow_call:
    inputs:
      environment:
        required: true
        type: string

jobs:
  deploy:
    runs-on: ubuntu-latest

    steps:
      - run: echo "Deploy to ${{ inputs.environment }}"
```

呼び出す側：

```yaml
jobs:
  deploy:
    uses: ./.github/workflows/deploy.yml
    with:
      environment: staging
```

```mermaid
flowchart LR
    A[Calling Workflow] -->|with| B[Reusable Workflow]
    B --> C[workflow_call.inputs]
```

---

# 9. `with` と `inputs`

基本的な関係：

```text
呼び出す側
with:
  environment: staging
          │
          ▼
呼び出される側
inputs:
  environment:
```

覚え方：

> `with` = 値を渡す

例えば、

```yaml
with:
  deploy_target: ${{ github.event.inputs.deploy_target }}
```

なら、

```text
github.event.inputs.deploy_target
              ↓
         値を取得
              ↓
with:
  deploy_target
              ↓
呼び出し先へ渡す
```

となる。

---

# 10. Custom Action と `action.yml`

通常のWorkflow：

```text
.github/workflows/ci.yml
```

自作Action：

```text
action.yml
```

という違いがある。

Workflowを書く場合には `action.yml` は不要。

`action.yml` は、

> 自分でActionそのものを作る

場合に使用する。

---

# 11. Custom Actionの種類

主に次の種類を区別する。

```text
Custom Action
│
├─ JavaScript Action
│
├─ Docker Container Action
│
└─ Composite Action
```

## JavaScript Action

```yaml
runs:
  using: node24
  main: dist/index.js
```

## Docker Container Action

```yaml
runs:
  using: docker
  image: Dockerfile
```

## Composite Action

```yaml
runs:
  using: composite

  steps:
    - shell: bash
      run: npm ci

    - shell: bash
      run: npm test
```

覚え方：

```text
nodeXX
→ JavaScript

docker
→ Docker

composite
→ 複数Stepをまとめる
```

---

# 12. Composite Action

複数のStepをまとめて再利用するAction。

例えば毎回、

```yaml
- run: npm ci
- run: npm run lint
- run: npm test
```

と書いていた処理を、

```text
Composite Action
├─ npm ci
├─ npm run lint
└─ npm test
```

としてまとめられる。

Workflowからは、

```yaml
- uses: ./.github/actions/node-ci
```

などとして利用する。

---

# 13. SecretをCustom Actionへ渡す

Custom Actionの `action.yml` では、Secret専用の `secrets:` を定義するのではなく、通常はinputとして受け取る。

```yaml
inputs:
  api-key:
    required: true
```

呼び出すWorkflow：

```yaml
- uses: owner/my-action@v1
  with:
    api-key: ${{ secrets.MY_API_KEY }}
```

```mermaid
flowchart LR
    A[GitHub Secret] --> B[Workflow]
    B -->|with| C[action.yml inputs]
```

## Reusable Workflowとの違い

Reusable Workflowでは、

```yaml
on:
  workflow_call:
    secrets:
      token:
        required: true
```

とSecretを定義できる。

整理：

| 対象 | Secretの受け取り |
|---|---|
| Custom Action | `inputs` |
| Reusable Workflow | `workflow_call.secrets` |

---

# 14. Service Container

Service Containerとは、

> Jobの処理を支援するために一時的に起動するDockerコンテナ

代表例：

- Redis
- PostgreSQL
- MySQL

Integration Testでよく使用する。

```yaml
jobs:
  test:
    runs-on: ubuntu-latest

    services:
      redis:
        image: redis
        ports:
          - 6379:6379

    steps:
      - uses: actions/checkout@v4

      - run: npm test
```

```mermaid
flowchart LR
    A[Integration Test Job] --> B[Test Steps]
    A --> C[Redis Service Container]
    B -->|接続| C
```

## Service Containerの構造

```text
job
└─ services
   └─ redis
      ├─ image
      ├─ ports
      ├─ env
      └─ options
```

最初に、

```yaml
services:
```

という入れ物を作って、その中にRedisなどを定義する。

---

# 15. Matrix Strategy

複数の環境・バージョンで同じJobを実行するときに使用する。

```yaml
strategy:
  matrix:
    os:
      - ubuntu-latest
      - windows-latest

    node-version:
      - 20
      - 22
      - 24
```

組み合わせは、

```text
Ubuntu + Node 20
Ubuntu + Node 22
Ubuntu + Node 24

Windows + Node 20
Windows + Node 22
Windows + Node 24
```

となる。

## `exclude`

特定の組み合わせだけ除外できる。

```yaml
exclude:
  - os: windows-latest
    node-version: 20
```

```text
Matrix
 ↓
基本の組み合わせを作成
 ↓
exclude
 ↓
特定の組み合わせを削除
```

---

# 16. GitHub Environment

Environmentは、StagingやProductionなどのデプロイ先を管理する仕組み。

```text
production Environment
│
├─ Deployment protection rules
├─ Deployment branches / tags
├─ Environment secrets
└─ Environment variables
```

Workflowからは、

```yaml
jobs:
  deploy:
    runs-on: ubuntu-latest
    environment: production
```

と指定する。

---

# 17. Deployment branches

例えばProduction Environmentを、

> `main` ブランチからのみ利用可能

にできる。

```mermaid
flowchart LR
    A[main] -->|OK| D[Production]
    B[staging] -->|NG| D
    C[feature branch] -->|NG| D
```

これはBranch Protectionとは別物。

```text
Branch Protection
→ mainブランチ自体を保護
→ PR必須、Status Check必須など

Deployment branches
→ Environmentへデプロイできるbranch/tagを制限
```

---

# 18. Environment Secret

Environment固有のSecretを登録できる。

例えば、

```text
Production
├─ AZURE_CLIENT_ID
└─ API_TOKEN
```

といった構成。

Protection RulesとEnvironment SecretsはEnvironmentの中に存在する。

```mermaid
flowchart TD
    A[Production Environment] --> B[Protection Rules]
    A --> C[Environment Secrets]
    B --> D[main only]
    C --> E[AZURE_CLIENT_ID]
```

なお、

```text
Deployment branches設定
→ Secret追加
```

でなければならないという厳密な依存関係はない。

Environment作成後なら、それぞれ設定できる。

---

# 19. Job Outputs

あるJobの結果を別Jobへ渡せる。

例：

```text
build
 ↓
image_tagを出力
 ↓
deployで利用
```

利用する側：

```yaml
deploy:
  needs: build
```

参照：

```yaml
${{ needs.build.outputs.image_tag }}
```

覚え方：

```text
別JobのOutput
        ↓
needs.<job-id>.outputs.<output-name>
```

---

# 20. Reusable WorkflowのOutput

Reusable Workflow自体から値を返すこともできる。

例：

```yaml
outputs:
  image_tag:
    description: Docker image tag
    value: ${{ jobs.build.outputs.tag }}
```

呼び出したJobのOutputを別Jobから参照する場合：

```yaml
deploy:
  needs: call-build
```

```yaml
${{ needs.call-build.outputs.image_tag }}
```

---

# 21. `$GITHUB_STEP_SUMMARY`

GitHub Actionsの実行結果画面にMarkdown形式のSummaryを表示するための環境ファイル。

例：

```bash
echo "## Test Results" >> "$GITHUB_STEP_SUMMARY"
echo "✅ All tests passed" >> "$GITHUB_STEP_SUMMARY"
```

GitHub UI：

```text
Repository
 ↓
Actions
 ↓
Workflow Run
 ↓
Summary
```

から確認できる。

## `>` と `>>`

```text
>>
→ 追記

>
→ 上書き
```

例えば、

```bash
echo "" > "$GITHUB_STEP_SUMMARY"
```

で現在のStep Summaryを上書きできる。

---

# 22. テスト結果をJob Summaryへ表示

基本的な処理：

```mermaid
flowchart LR
    A[Test実行] --> B[JSON生成]
    B --> C[Markdown生成]
    C --> D[Summary整理]
    D --> E[GITHUB_STEP_SUMMARYへ書き込み]
```

例えば、

```markdown
## Test Results

| Test | Result |
|---|---|
| Unit | Pass |
| Integration | Pass |
| E2E | Fail |
```

のような結果をActions画面に表示できる。

---

# 23. YAML Anchor / Alias

同じYAMLファイル内で設定を再利用できる。

```yaml
env: &common-env
  NODE_ENV: test
  CI: true
```

これを、

```yaml
env: *common-env
```

で再利用する。

展開イメージ：

```yaml
env:
  NODE_ENV: test
  CI: true
```

覚え方：

```text
& = Anchor
    名前を付ける

* = Alias
    再利用する
```

---

# 24. YAML Anchor / Reusable Workflow / Composite Action の違い

```text
同一YAML内で設定を再利用
        ↓
YAML Anchor / Alias

Job単位の処理をWorkflow間で再利用
        ↓
Reusable Workflow
        ↓
workflow_call

複数StepをActionとして再利用
        ↓
Composite Action
        ↓
runs.using: composite
```

---

# 25. Artifact

Workflowの実行結果として生成したファイルを保存できる。

```yaml
- uses: actions/upload-artifact@v4
  with:
    name: build
    path: dist/
```

別Jobから取得する場合は `download-artifact` を使用する。

```mermaid
flowchart LR
    A[Build Job] --> B[dist]
    B --> C[upload-artifact]
    C --> D[Artifact Storage]
    D --> E[download-artifact]
    E --> F[Deploy Job]
```

---

# 26. Artifactの保持期間

Artifactごとに保持期間を設定できる。

```yaml
- uses: actions/upload-artifact@v4
  with:
    name: build
    path: dist/
    retention-days: 7
```

これは、

```text
Artifact生成
 ↓
7日間保持
 ↓
期限切れ
```

という意味。

---

# 27. REST APIによるArtifact操作

Artifactを削除するときは、最終的に `artifact ID` が必要。

考え方：

```text
Artifactを削除したい
 ↓
artifact IDが必要
 ↓
Artifact一覧が必要
 ↓
Workflow run IDが必要
 ↓
API認証が必要
```

実行順：

```mermaid
flowchart LR
    A[Authenticate] --> B[Run ID取得]
    B --> C[Artifact一覧取得]
    C --> D[Artifact ID取得]
    D --> E[DELETE]
```

重要：

```text
run ID
≠
artifact ID
```

---

# 28. REST APIによるSecret更新

Repository SecretをREST API経由で更新する場合、平文Secretを直接送信するわけではない。

基本手順：

```mermaid
flowchart TD
    A[TokenでAPI認証] --> B[Repository Public Key取得]
    B --> C[Public Key + key_id]
    C --> D[LibSodiumでSecret暗号化]
    D --> E[encrypted_value生成]
    E --> F[encrypted_value + key_idをPUT]
```

覚え方：

```text
Authenticate
 ↓
Get Key
 ↓
Encrypt
 ↓
PUT
```

## TokenとPublic Keyの役割

```text
Token
→ GitHub REST APIの認証・認可

Public Key
→ Secretを暗号化する
```

この2つを混同しない。

---

# 29. Secretのスコープ

Secretには複数のスコープがある。

```text
Repository Secret
Organization Secret
Environment Secret
```

REST APIでは、それぞれ対象のスコープに応じたAPIやPublic Keyを使う。

---

# 30. Actionのバージョニング

例：

```yaml
uses: owner/my-action@v1
```

`v1` はGitタグ。

Semantic Versioningでは、

```text
v1.2.3
│ │ │
│ │ └─ PATCH
│ └─── MINOR
└───── MAJOR
```

基本的な考え方：

```text
バグ修正
→ PATCH

後方互換性のある機能追加
→ MINOR

破壊的変更
→ MAJOR
```

例えば、

```text
v1.0.0
 ↓ 機能追加
v1.1.0
 ↓ バグ修正
v1.1.1
 ↓ 破壊的変更
v2.0.0
```

となる。

## Major Tag

```yaml
uses: owner/action@v1
```

の `v1` は、

> 自動的にv1系最新版を探す特殊な値

ではなく、Action提供者が管理するGitタグ。

```text
最初

v1 ──→ v1.0.0

新リリース後

v1 ──→ v1.1.0
```

のように更新する。

---

# 31. Workflow Templates

Organization共通のWorkflow Templateを用意できる。

基本構造：

```text
Organization
└─ .github
   └─ workflow-templates
      ├─ node-ci.yml
      └─ node-ci.properties.json
```

Workflow Template本体：

```text
node-ci.yml
```

テンプレートの表示情報：

```text
node-ci.properties.json
```

として管理する。

---

# 32. Audit Log / Billing / Workflow Logs の違い

試験では「何を調べたいのか」に注目する。

```text
誰が何をした？
        ↓
Audit Log

どれくらい使った？
いくらかかった？
        ↓
Billing / Usage

なぜWorkflowが失敗した？
        ↓
Workflow Run Logs
```

特に、

```text
Organization全体
+
コスト
+
GitHub Actions使用量
```

ならBilling / Usageを考える。

---

# 33. GitHub Actions Workflowの無効化

UI操作：

```text
Repository
 ↓
Actions
 ↓
対象Workflow
 ↓
「…」
 ↓
Disable workflow
```

Workflowのコードを削除することとは別の操作。

---

# 34. 全体の関係

このチャットで学習した内容を大きく分類すると次のようになる。

```mermaid
flowchart TD
    A[GitHub Actions]

    A --> B[Workflow基礎]
    A --> C[再利用]
    A --> D[実行環境]
    A --> E[デプロイ]
    A --> F[成果物]
    A --> G[REST API]

    B --> B1[checkout]
    B --> B2[cache]
    B --> B3[needs]
    B --> B4[matrix]
    B --> B5[workflow_dispatch]
    B --> B6[Job Summary]

    C --> C1[Reusable Workflow]
    C --> C2[Composite Action]
    C --> C3[JavaScript Action]
    C --> C4[Docker Action]
    C --> C5[YAML Anchor]

    D --> D1[GitHub-hosted Runner]
    D --> D2[Larger Runner]
    D --> D3[Service Container]

    E --> E1[Environment]
    E --> E2[Deployment branches]
    E --> E3[Environment Secrets]

    F --> F1[Artifact]
    F --> F2[Job Outputs]

    G --> G1[Artifact API]
    G --> G2[Secret API]
```

---

# 35. 試験で特に混同しやすいポイント

## `workflow_dispatch` vs `workflow_call`

```text
workflow_dispatch
→ 人が手動実行

workflow_call
→ 別Workflowから呼び出す
```

---

## `with` vs `inputs`

```text
with
→ 値を渡す側

inputs
→ 値を受け取る側
```

---

## `needs` の2つの役割

```text
needs: build
→ build完了後に実行

needs.build.outputs.xxx
→ buildのOutputを取得
```

---

## Branch Protection vs Deployment Branches

```text
Branch Protection
→ Gitブランチを保護

Deployment Branches
→ Environmentへデプロイ可能なbranch/tagを制御
```

---

## Cache vs Artifact

```text
Cache
→ Workflowを高速化するための再利用データ
→ 例: ~/.npm

Artifact
→ Workflowの成果物
→ 例: dist/, test-results
```

---

## Docker Action vs Service Container

```text
Docker Action
→ Actionそのものをコンテナで実行

Service Container
→ Jobを支援するRedisやDBなどを起動
```

---

## Reusable Workflow vs Composite Action

```text
Reusable Workflow
→ Job単位の再利用

Composite Action
→ Step単位の再利用
```

---

## Job Output vs Artifact

```text
Job Output
→ 小さな値を渡す
→ version、tag、URLなど

Artifact
→ ファイルを渡す
→ build成果物など
```

---

# 36. GH-200向け最重要対応表

| 問題文のキーワード | 思い浮かべるもの |
|---|---|
| Manual execution | `workflow_dispatch` |
| Called by another workflow | `workflow_call` |
| Pass value | `with` / `inputs` |
| Run after another job | `needs` |
| Read another job's output | `needs.<job>.outputs` |
| Multiple OS / versions | `matrix` |
| Skip one matrix combination | `exclude` |
| Database / Redis for tests | Service Container |
| Reuse multiple steps as an Action | Composite Action |
| Reuse jobs/workflow logic | Reusable Workflow |
| Repository files needed | `actions/checkout` |
| Checked-out repository location | `GITHUB_WORKSPACE` |
| Speed up dependency download | Cache |
| Store build/test result files | Artifact |
| Display Markdown in Actions Summary | `$GITHUB_STEP_SUMMARY` |
| Production/Staging controls | Environment |
| Restrict branches that can deploy | Deployment branches |
| API Secret update | Public Key → LibSodium → PUT |
| Run same YAML config in same file | Anchor `&` / Alias `*` |
| Breaking change | Major version |
| Organization Actions usage/cost | Billing / Usage |

---

# 37. 実際に作る練習サンプル

## 基礎

- [ ] 基本Node.js CI
- [ ] Dependency Cache付きCI
- [ ] Build / Test並列Workflow
- [ ] `needs` を使った直列Workflow
- [ ] `workflow_dispatch` による手動実行

## 再利用

- [ ] Reusable Workflow
- [ ] `with` / `inputs` の値受け渡し
- [ ] Composite Action
- [ ] JavaScript Action
- [ ] Docker Container Action
- [ ] YAML Anchor / Alias

## 応用

- [ ] Redis Service Container
- [ ] Matrix Strategy
- [ ] `exclude` を使ったMatrix
- [ ] GitHub Environment付きDeploy
- [ ] Environment Secret
- [ ] Deployment Branch Protection
- [ ] Job Outputs
- [ ] `$GITHUB_STEP_SUMMARY`
- [ ] Artifact Upload / Download
- [ ] `retention-days`

## API

- [ ] REST APIでArtifact一覧取得
- [ ] REST APIでArtifact削除
- [ ] REST APIでRepository Public Key取得
- [ ] LibSodiumでSecret暗号化
- [ ] REST APIでRepository Secret更新

---

# 38. 最終的に作ってみたい統合Workflow

個別機能を理解したら、次のようなWorkflowを1つ作ると復習になる。

```mermaid
flowchart TD
    A[workflow_dispatch]

    A --> B[inputs]
    B --> C[Reusable Workflow]

    C --> D[Build Job]
    C --> E[Test Job]

    D --> F[Dependency Cache]
    E --> G[Redis Service Container]

    D --> H[Artifact]
    E --> I[Job Summary]

    D --> J[image_tag Output]

    J --> K[Deploy Job]
    H --> K

    K --> L[Production Environment]
    L --> M[Deployment Protection]
    L --> N[Environment Secrets]
```

このWorkflowで、

```text
workflow_dispatch
workflow_call
inputs
with
checkout
GITHUB_WORKSPACE
cache
hashFiles
matrix
needs
outputs
artifact
service container
GITHUB_STEP_SUMMARY
environment
environment secrets
deployment protection
```

といった、このチャットで扱った主要項目をまとめて確認できる。

---

# 試験直前の最低限チェック

次の質問に即答できる状態を目指す。

- `workflow_dispatch` と `workflow_call` の違いは？
- `with` と `inputs` はどちらが渡す側？
- `needs` を付けるとJobはどうなる？
- 別JobのOutputをどう参照する？
- `hashFiles()` は何をしている？
- CacheとArtifactの違いは？
- `GITHUB_WORKSPACE` には何がある？
- Service Containerは何のために使う？
- Docker Actionとの違いは？
- Matrixの `exclude` は何をする？
- Composite Actionの `runs.using` は？
- Custom ActionでSecretをどう受け取る？
- Reusable WorkflowではSecretをどう定義する？
- EnvironmentのDeployment branchesは何を制限する？
- `$GITHUB_STEP_SUMMARY` はどこに表示される？
- `>` と `>>` の違いは？
- YAMLの `&` と `*` は何？
- Repository SecretをREST APIで更新する順番は？
- `v1` と `v1.2.3` の関係は？
- 破壊的変更ではどのバージョンを上げる？


# GH-200 学習まとめへの追加項目

## 1. Release の Draft / Prerelease

Actionのバージョニングとは別に、GitHub Releaseには公開状態を制御する概念がある。

### Draft Release

まだ一般公開しないリリース。

```text
Release作成
  ↓
Draftとして保存
  ↓
公開前の状態
  ↓
Publish
  ↓
正式公開
```

### Prerelease

正式版の前段階であることを示して公開する。

例：

```text
v2.0.0-beta.1
v2.0.0-rc.1
```

### SemVerとの違い

ここを混同しない。

```text
Semantic Versioning
→ 変更内容・互換性をVersion番号で表現する

MAJOR
MINOR
PATCH
```

一方、

```text
Draft / Prerelease
→ Releaseの公開状態・成熟度を表す
```

### 試験対策

```text
破壊的変更
→ MAJOR

後方互換性のある新機能
→ MINOR

後方互換性のあるバグ修正
→ PATCH

まだ公開したくない
→ Draft

正式版前として公開したい
→ Prerelease
```

---

## 2. GitHub Actions の Usage / Billing と Audit Log

Organization全体のGitHub Actions利用状況やコストを確認する場合と、
管理操作を調査する場合を区別する。

### Usage / Billing

確認したいもの：

```text
GitHub Actionsをどれだけ利用したか
Runner利用量
Actionsの課金・コスト
Organization全体の使用状況
```

考える機能：

```text
Billing / Usage
```

### Audit Log

確認したいもの：

```text
誰が設定を変更したか
誰がOrganizationで特定の操作をしたか
どの管理操作がいつ実行されたか
```

考える機能：

```text
Audit Log
```

### Workflow Run Logs

確認したいもの：

```text
なぜWorkflowが失敗したか
どのStepでエラーになったか
コマンドが何を出力したか
```

考える機能：

```text
Workflow Run Logs
```

### 覚え方

```text
「誰が何をした？」
        ↓
Audit Log

「どれくらい使った？コストは？」
        ↓
Billing / Usage

「なぜWorkflowが失敗した？」
        ↓
Workflow Run Logs
```

---

## 3. 手順並べ替え問題の解き方

今回の失点では、個別機能そのものよりも
「前提となる操作」と「その後にできる操作」の順番で間違えるケースが多かった。

対象例：

```text
WorkflowのDisable

Service Container設定

Environment設定

Artifact REST API操作

Job Summary生成

Starter Workflow設定
```

### 基本ルール

手順問題では、最終操作から逆算する。

```text
最終的に何をしたい？
        ↓
その操作には何が必要？
        ↓
さらにそのためには何が必要？
        ↓
必要条件を逆算
        ↓
最後に実行順へ並べ直す
```

### 例：Artifact削除

ゴールから逆算：

```text
ArtifactをDELETEしたい
        ↓
artifact IDが必要
        ↓
Artifact一覧が必要
        ↓
run IDが必要
        ↓
REST APIへの認証が必要
```

実行順に戻す：

```mermaid
flowchart LR
    A["Authenticate"] --> B["Run ID取得"]
    B --> C["Artifact一覧取得"]
    C --> D["Artifact ID取得"]
    D --> E["DELETE"]
```

### 例：Repository Secret更新

```text
SecretをPUTしたい
        ↓
encrypted_valueが必要
        ↓
暗号化する必要がある
        ↓
Public Keyが必要
        ↓
Public Keyを取得するにはAPIアクセスが必要
        ↓
認証が必要
```

実行順：

```mermaid
flowchart LR
    A["Authenticate"] --> B["Public Key取得"]
    B --> C["LibSodiumで暗号化"]
    C --> D["encrypted_value + key_id"]
    D --> E["PUT"]
```

### 試験での判断方法

並べ替え問題が出たら、

1. ゴールを特定する
2. ゴールに直接必要なものを特定する
3. その前提条件を逆算する
4. YAMLの場合は外側から内側の階層も確認する
5. 最後に実行順へ並べ直す

特に、

```text
認証
コンテナ/Environmentなどの作成
ID取得
入力データ生成
```

は、その後の操作の前提条件になりやすい。
