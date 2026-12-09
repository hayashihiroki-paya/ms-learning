# GH-100 学習ノート：GitHub Enterpriseの管理・サポート・拡張・EMU

## 目次

1. GitHub Enterpriseの機能と管理
2. GitHub Enterpriseのサポート
3. Enterpriseの大規模運用
4. Enterprise Managed Users（EMU）
5. 混同しやすい機能の比較
6. GH-100試験対策チェックリスト

---

# 1. GitHub Enterpriseの機能と管理

## 1.1 GitHub Enterpriseとは

GitHub Enterpriseは、企業がGitHubを組織的に利用するためのサービス。

主に次のような管理機能を提供する。

- ユーザーとアクセス権限の管理
- 認証とセキュリティの統制
- 開発ルールの標準化
- CI/CDの管理
- 監査ログの確認
- 複数Organizationの一元管理

### GH-200との違い

| 認定試験 | 主な学習対象 |
|---|---|
| GH-200 | GitHub ActionsによるCI/CDの実装 |
| GH-100 | GitHub Enterpriseの組織全体の管理 |

GH-100では、個々の機能の使い方だけでなく、組織全体で安全かつ効率的に運用するための管理方法が重要。

## 1.2 UpkeepとAutomation

GitHub Enterpriseの機能は、大きく2つの観点で整理できる。

| 分類 | 目的 | 主な機能 |
|---|---|---|
| Upkeep | 環境の維持・管理 | SAML SSO、SCIM、GitHub Connect |
| Automation | 開発作業の自動化 | GitHub Actions、Dependabot、GHAS |

### Upkeep

GitHubを安全に利用し続けるための管理。

例：
- 新入社員のアクセス権限を設定する
- 退職者のアクセスを停止する
- 認証基盤を統一する
- GitHub Enterprise ServerとCloudを連携する

### Automation

開発作業を自動化する仕組み。

例：
- Push時にテストを実行する
- Pull Requestのセキュリティチェックを実行する
- Staging環境へ自動デプロイする
- 依存関係の脆弱性を検出する

## 1.3 開発ワークフローの標準化

組織全体で一貫した開発ルールを適用する。

### コラボレーションモデル

| モデル | 特徴 | 主な用途 |
|---|---|---|
| Fork and Pull | リポジトリをForkして変更を提案 | OSS開発 |
| Branch | 同じリポジトリ内でブランチを作成 | 社内開発 |

### Rulesets

Rulesetsは、ブランチやタグなどに対してルールを設定する機能。

設定例：

- Pull Requestのレビューを必須にする
- CIの成功をマージ条件にする
- mainブランチへの直接Pushを禁止する
- 特定のブランチの削除を禁止する

#### Branch protection rulesとの違い

| 項目 | Branch protection rules | Rulesets |
|---|---|---|
| 主な用途 | ブランチの保護 | ブランチやタグなどのルール管理 |
| Organization横断の適用 | 基本的にリポジトリ単位 | Organization単位で複数リポジトリに適用可能 |
| 複数ルールの組み合わせ | 制約がある | 複数のRulesetを組み合わせられる |

**ポイント：Rulesetsは、複数リポジトリへのルールの一元適用に適している。**

## 1.4 GitHub Connect

GitHub Enterprise ServerとGitHub Enterprise Cloudを連携する仕組み。

| サービス | 特徴 |
|---|---|
| GitHub Enterprise Cloud | GitHubがクラウド上で提供 |
| GitHub Enterprise Server | 企業が自社インフラなどで運用 |

GitHub Connectを利用すると、Enterprise ServerからGitHub.comの一部機能を利用できる。

※すべての機能やデータが自動的に同期されるわけではない。

## 1.5 GitHub Actionsの組織管理

GH-100では、ワークフローの実装よりも管理が重要。

管理対象の例：

- 利用可能なActionsの制限
- Runnerの管理
- Secretsの管理
- Environmentの保護ルール
- Actionsの使用量とコスト
- Reusable Workflowsによる共通化

### CI/CDの運用例

```mermaid
flowchart TD
    A[Pull Request作成] --> B[GitHub Actions]
    B --> C[ビルド・テスト]
    C --> D[セキュリティチェック]
    D --> E{チェック成功?}
    E -->|Yes| F[レビュー・マージ]
    E -->|No| G[修正]
    G --> A
    F --> H[Stagingへデプロイ]
    H --> I[承認]
    I --> J[Productionへデプロイ]
```

### 関連機能

| 機能 | 役割 |
|---|---|
| Reusable Workflows | ワークフローの共通化 |
| Environments | デプロイ先ごとの保護設定 |
| Secrets | 認証情報などの安全な管理 |
| Dependabot | 依存関係の更新支援 |
| GitHub Advanced Security | コードやシークレットなどのセキュリティ検査 |

## 1.6 組織の利用状況と外部ツール

### Organization Activity Insights

組織の開発活動を把握する。

例：
- Pull Requestの傾向
- Issueの傾向
- 利用されているプログラミング言語

### Dependency Insights

組織内で利用している依存関係を把握し、セキュリティリスクの調査に役立てる。

### GitHub Marketplace

GitHubと連携する外部ツールを導入できる。

管理者が確認すべきこと：

1. 提供元は信頼できるか
2. 要求される権限は適切か
3. 組織のセキュリティポリシーに適合するか
4. 継続的に管理できるか

Verified Creatorであることだけで、安全性が保証されるわけではない。

---

# 2. GitHub Enterpriseのサポート

## 2.1 サポートプラン

GitHub Enterpriseでは、サポートプランによって対応時間などが異なる。

| 項目 | Enterprise Support | Premium Support |
|---|---|---|
| サポート体制 | 標準 | より手厚い対応 |
| 緊急時の対応 | 標準の対応時間 | 迅速な初期応答 |
| 利用目的 | 一般的な問題解決 | 重大な障害への迅速な対応 |

具体的な初期応答時間や保証条件は、契約プランと最新の公式情報を確認する。

### 初期応答時間と解決時間の違い

- 初期応答時間：サポート担当者から最初の返答があるまでの時間
- 解決時間：問題が実際に解決するまでの時間

**初期応答時間が30分でも、30分以内の復旧を保証するわけではない。**

## 2.2 管理者とGitHubサポートの役割

### 管理者が対応する問題

- リポジトリの権限設定
- Organizationの設定
- CI/CDの設定ミス
- SAML SSOの設定確認
- Git履歴の修正

### GitHubサポートに相談する問題

- GitHub製品自体の障害
- アカウント回復に関する問題
- セキュリティインシデント
- 課金や契約の問題
- GitHub側のキャッシュ削除など、管理者だけでは対応できない処理

### 判断の流れ

```mermaid
flowchart TD
    A[問題発生] --> B{組織の設定が原因?}
    B -->|Yes| C[管理者が設定を確認]
    B -->|No・不明| D[ログや影響範囲を調査]
    C --> E{解決した?}
    E -->|Yes| F[対応完了]
    E -->|No| D
    D --> G{GitHub側の支援が必要?}
    G -->|Yes| H[サポートチケット作成]
    G -->|No| I[管理者が対応を継続]
```

## 2.3 サポートチケット

問い合わせ時には、調査に必要な情報を提供する。

### 記載する情報

- 問題の概要
- 発生日時
- 再現手順
- 発生頻度
- エラーメッセージ
- 業務への影響
- 実施済みの調査や対処

### 問い合わせ例

```text
問題：
GitHub ActionsのデプロイJobが失敗する

発生日時：
2026/12/09 10:00頃

再現手順：
1. mainブランチへPushする
2. GitHub Actionsが起動する
3. デプロイJobでエラーが発生する

エラー：
Resource not found

影響：
Staging環境へのデプロイができない

確認済み事項：
Workflowの設定と認証情報を確認した
```

### 優先度

| 優先度 | 考え方 |
|---|---|
| Low | 一般的な問い合わせ |
| Medium | 一部ユーザーに影響する問題 |
| High | 重大な機能障害 |
| Critical | 重大なサービス停止やセキュリティ問題 |

実際の優先度の定義は、サポート契約に従う。

**エラーの種類だけでなく、業務への影響で判断する。**

## 2.4 Support Bundle

GitHub Enterprise Server（GHES）の障害調査に必要な情報をまとめたファイル。

含まれる情報の例：

- アプリケーションログ
- システム構成
- CPU・メモリ・ディスクの情報
- ネットワーク関連情報
- エラー情報

### 取得方法

管理コンソールから取得する方法と、コマンドで取得する方法がある。

```bash
ssh admin@your-ghes-instance
```

```bash
ghe-support-bundle -o /path/to/directory/
```

### 目的

GHESで障害が発生したとき、GitHubサポートが原因を調査できるようにする。

## 2.5 Diagnostics

Diagnosticsは、GHESのシステム状態を診断するための情報。

### Support Bundleとの違い

| 項目 | Support Bundle | Diagnostics |
|---|---|---|
| 主な目的 | 詳細な障害調査 | システム状態の診断 |
| 主な内容 | ログや構成情報など | サービス状態やシステム情報など |
| 主な用途 | サポートへの調査依頼 | 健全性や問題の確認 |

両者には情報の重複もある。

## 2.6 サポート情報の安全な送信

Support Bundleには機密性のある情報が含まれる可能性がある。

そのため、GitHubサポートが提供する安全なアップロード方法を優先する。

注意点：

- 公開リポジトリにアップロードしない
- 誰でもアクセスできるストレージに保存しない
- 必要な関係者だけにアクセスを許可する

---

# 3. Enterpriseの大規模運用

## 3.1 大規模運用で発生する課題

Enterpriseの規模が大きくなると、次のような問題が発生する。

- ユーザーの管理負担が増える
- Organizationが複数になる
- アクセス権限が複雑になる
- 外部アプリの管理が難しくなる
- セキュリティ監査が必要になる

これらに対応するため、認証・プロビジョニング・自動化・監査を組み合わせる。

## 3.2 SAML SSO

SAML SSOは、企業のIDプロバイダー（IdP）を利用して認証する仕組み。

IdPの例：
- Microsoft Entra ID
- Okta

### 認証の流れ

```mermaid
sequenceDiagram
    participant U as ユーザー
    participant G as GitHub
    participant I as Entra ID

    U->>G: GitHubにアクセス
    G->>I: 認証を要求
    U->>I: サインイン
    I-->>G: 認証結果を通知
    G-->>U: 許可されたリソースへアクセス
```

SAML SSOは認証の仕組みであり、アカウントの作成・削除を自動化するものではない。

## 3.3 SCIM

SCIMは、ユーザーのライフサイクルを管理するための仕組み。

正式名称：

System for Cross-domain Identity Management

主な処理：

- ユーザーの作成
- ユーザー情報の更新
- ユーザーの無効化
- プロビジョニング解除

### SAML SSOとSCIMの違い

| 項目 | SAML SSO | SCIM |
|---|---|---|
| 目的 | 認証 | ユーザー管理 |
| ログイン | ○ | × |
| ユーザー作成 | × | ○ |
| ユーザー情報更新 | × | ○ |
| アカウント無効化 | 認証を制限 | プロビジョニングを制御 |

覚え方：

- SAML SSO：本人確認
- SCIM：アカウント管理

## 3.4 GitHub API

GitHub APIを利用すると、管理作業を自動化できる。

利用例：

- リポジトリ情報の取得
- ユーザー情報の取得
- アクセス権限の管理
- 監査ログの取得
- 外部システムとの連携

### Audit Log APIの例

```bash
curl -H "Authorization: Bearer YOUR_TOKEN" \
  https://api.github.com/enterprises/YOUR_ENTERPRISE/audit-log
```

| 項目 | 意味 |
|---|---|
| YOUR_TOKEN | API認証トークン |
| YOUR_ENTERPRISE | Enterpriseの識別名 |
| audit-log | 監査ログ取得用エンドポイント |

実行には適切な権限が必要。

## 3.5 ポーリングとWebhook

### ポーリング

定期的にAPIを呼び出して変更を確認する方法。

例：
1分ごとにIssue一覧を取得する。

### Webhook

イベントが発生したときに通知を受け取る方法。

例：
Issueが作成されたタイミングで外部システムに通知する。

| 項目 | ポーリング | Webhook |
|---|---|---|
| 動作 | 定期的に問い合わせ | イベント発生時に通知 |
| API呼び出し | 多くなりやすい | 不要な問い合わせを減らせる |
| 主な用途 | 定期的な状態確認 | イベント駆動の処理 |

イベントをきっかけに処理したい場合は、Webhookが適していることが多い。

## 3.6 Audit Log

Audit Logは、Enterprise内で行われた操作を記録する仕組み。

確認できる操作の例：

- アクセス権限の変更
- リポジトリ設定の変更
- Organization設定の変更
- アプリの権限変更

### SIEMとの連携

SIEMは、複数システムのセキュリティログを収集・分析する仕組み。

```mermaid
flowchart LR
    A[GitHub Audit Log] --> B[ログ収集]
    B --> C[SIEM]
    C --> D[分析・監視]
    D --> E[異常検知・通知]
```

SIEMの例：
- Splunk
- Elastic Stack

GitHubの監査ログを外部に集約することで、長期保存や組織横断の分析に活用できる。

## 3.7 Enterprise Teams

複数Organizationにまたがるチーム管理を効率化するための機能。

例：

- frontend-org
- backend-org
- infrastructure-org

複数Organizationに所属する開発者を、Enterpriseレベルで一元的に管理する。

※Microsoft Learnの学習ページではプレビュー機能として紹介されている。利用可能な機能は最新の提供状況を確認する。

## 3.8 Enterprise Apps

EnterpriseレベルでGitHub Appsを管理するための機能。

主な管理対象：

- アプリの利用状況
- アプリのアクセス権限
- アプリのインストール
- Organizationをまたぐアプリ管理

重要なのは、外部アプリに必要以上の権限を付与しないこと。

※学習ページではプレビュー機能として紹介されている。

## 3.9 GitHub ActionsとGitHub Apps

### GitHub Actions

GitHub上のイベントをきっかけに、Runnerでワークフローを実行する仕組み。

用途：
- CI/CD
- テスト
- ビルド
- デプロイ

### GitHub Apps

GitHub APIと連携するアプリケーションを構築する仕組み。

用途：
- GitHub Bot
- 外部サービスとの同期
- Issueの自動処理
- Organization横断の連携

### 比較

| 項目 | GitHub Actions | GitHub Apps |
|---|---|---|
| 主な目的 | ワークフローの実行 | GitHubとのアプリ連携 |
| 実行場所 | Runner | アプリ側の実行環境など |
| イベント処理 | Workflowを起動 | Webhookなどを受信 |
| 認証 | GITHUB_TOKENなど | JWT、Installation Tokenなど |
| 主な用途 | CI/CD | Bot・外部サービス連携 |

### GitHub Appsの認証

GitHub Appsでは、JWTとInstallation Tokenを使い分ける。

| トークン | 役割 |
|---|---|
| JWT | GitHub App自身の認証 |
| Installation Token | インストール先に許可されたAPI操作 |

### GitHub Appsの処理例

```mermaid
sequenceDiagram
    participant U as ユーザー
    participant G as GitHub
    participant A as GitHub App

    U->>G: Issue作成
    G->>A: Webhook送信
    A->>G: JWTで認証
    G-->>A: Installation Token発行
    A->>G: APIでIssueにラベルを追加
    G-->>A: 処理結果
```

※Installation Tokenを取得するには、Appのインストールと適切な権限が必要。

---

# 4. Enterprise Managed Users（EMU）

## 4.1 EMUとは

Enterprise Managed Users（EMU）は、企業がGitHubユーザーアカウント自体を管理する仕組み。

通常のGitHubアカウントは個人が所有する。

一方、EMUでは企業がIdPを通じてアカウントを作成・管理する。

## 4.2 通常のアカウントとの違い

| 項目 | 通常のGitHubアカウント | EMU |
|---|---|---|
| アカウントの管理主体 | 個人 | 企業 |
| アカウント作成 | ユーザー自身 | IdP経由 |
| 認証 | GitHub認証やSSOなど | 企業のIdP |
| ユーザー名 | 個人が設定 | 企業が管理 |
| メールアドレス | 個人が管理 | 企業が管理 |
| 退職時 | Organizationから削除 | IdPから無効化 |
| Publicリポジトリ | 作成可能 | 作成不可 |

### 重要な違い

GitHub Enterprise Cloudを利用していることと、EMUを利用していることは同じではない。

Enterprise Cloudでは、主に次の2つのモデルがある。

1. Personal Accounts
2. Enterprise Managed Users

## 4.3 EMUとSAML SSO・SCIM

EMUでは、SAML SSOとSCIMを組み合わせて利用する。

- SAML SSO：認証
- SCIM：アカウントのプロビジョニング

### ユーザー作成の流れ

```mermaid
flowchart TD
    A[Entra IDにユーザー登録] --> B[GitHub利用対象に割り当て]
    B --> C[SCIMでGitHubアカウント作成]
    C --> D[必要なアクセス権限を設定]
    D --> E[SAML SSOで認証]
    E --> F[GitHubを利用]
```

### 注意点

**SAML SSOを設定しただけではEMUにはならない。**

通常の個人アカウントを利用するEnterpriseでも、SAML SSOを使用できる。

EMUは、企業がアカウント自体を管理するユーザー管理モデル。

## 4.4 EMUのアクセス制限

EMUでは、企業の知的財産を保護するための制限がある。

代表例：

- EMU EnterpriseではPublicリポジトリを作成できない
- 企業外部との共同作業に制限がある
- ユーザー情報を企業が管理する

### 制限する理由

例えば、開発者が次の2つを扱っている場合。

- 会社のPrivateリポジトリ
- 個人のOSSリポジトリ

誤ったアカウントやリポジトリで操作すると、会社のコードを外部に公開してしまうリスクがある。

EMUでは、企業用アカウントの利用範囲を制限することで、このリスクを軽減する。

※EMUだけで情報漏えいを完全に防止できるわけではない。

## 4.5 EMUのユースケース

### ① オンボーディング

新入社員のGitHubアカウントを自動的に準備する。

1. Entra IDにユーザー登録
2. GitHub利用対象に割り当て
3. SCIMでGitHubアカウント作成
4. 必要なチーム・リポジトリへのアクセスを設定

### ② オフボーディング

退職者のGitHubアクセスを停止する。

1. IdPでユーザーを無効化
2. SCIMでGitHub側に変更を反映
3. GitHubのマネージドユーザーを無効化

### ③ 知的財産の保護

企業用アカウントと個人用アカウントを分離する。

これにより、誤操作によるソースコードの公開リスクを軽減する。

### ④ 外部コンサルタントの管理

契約期間中だけGitHubへのアクセスを許可する。

1. 契約開始時にEMUアカウントを作成
2. 必要な権限を付与
3. 契約終了時にIdPで無効化
4. GitHubへのアクセスを停止

## 4.6 EMUの重要ポイント

- EMUは企業がGitHubアカウントを管理する仕組み
- SAML SSOは認証を担当する
- SCIMはアカウント管理を担当する
- EMUではPublicリポジトリを作成できない
- オンボーディングとオフボーディングを自動化できる
- 外部コンサルタントのアクセス管理にも利用できる

---

# 5. 混同しやすい機能の比較

## 5.1 認証・アカウント管理

| 機能 | 目的 |
|---|---|
| SAML SSO | ユーザー認証 |
| SCIM | ユーザーのプロビジョニング |
| EMU | 企業によるGitHubアカウントの管理 |

### 関係性

```mermaid
flowchart TD
    A[企業のIdP] --> B[SAML SSO]
    A --> C[SCIM]
    B --> D[ユーザー認証]
    C --> E[アカウント作成・更新・無効化]
    D --> F[EMU]
    E --> F
    F --> G[企業管理のGitHubアカウント]
```

## 5.2 自動化・連携

| 機能 | 目的 |
|---|---|
| GitHub Actions | ワークフローの実行 |
| GitHub Apps | GitHub APIを利用したアプリ連携 |
| Webhook | イベント発生時の通知 |
| GitHub API | GitHubの情報取得・操作 |

## 5.3 セキュリティ・監査

| 機能 | 目的 |
|---|---|
| Rulesets | 開発ルールの統制 |
| Audit Log | 操作履歴の記録 |
| SIEM | セキュリティログの集約・分析 |
| GHAS | コードなどのセキュリティ検査 |
| Dependabot | 依存関係の更新支援 |

## 5.4 Enterprise Serverのサポート

| 機能 | 目的 |
|---|---|
| GitHub Connect | ServerとCloudの連携 |
| Support Bundle | 障害調査用の情報収集 |
| Diagnostics | システム状態の診断 |
| Support Ticket | GitHubサポートへの問い合わせ |

---

# 6. GH-100試験対策チェックリスト

## GitHub Enterpriseの管理

- [ ] UpkeepとAutomationの違いを説明できる
- [ ] Fork and PullとBranchモデルの違いを説明できる
- [ ] Rulesetsの目的を説明できる
- [ ] Branch protection rulesとの違いを説明できる
- [ ] GitHub Connectの役割を説明できる
- [ ] GitHub Actionsの組織管理で必要な設定を理解している

## GitHub Enterpriseのサポート

- [ ] サポートプランによる対応の違いを理解している
- [ ] 初期応答時間と解決時間の違いを説明できる
- [ ] 管理者が対応する問題を判断できる
- [ ] GitHubサポートへ問い合わせるべき問題を判断できる
- [ ] サポートチケットに必要な情報を説明できる
- [ ] Support Bundleの役割を説明できる
- [ ] ghe-support-bundleコマンドを知っている
- [ ] Diagnosticsの目的を説明できる

## Enterpriseの大規模運用

- [ ] SAML SSOの役割を説明できる
- [ ] SCIMの役割を説明できる
- [ ] SAML SSOとSCIMの違いを説明できる
- [ ] GitHub APIの用途を理解している
- [ ] Webhookとポーリングの違いを説明できる
- [ ] Audit Logの目的を説明できる
- [ ] SIEMとの連携目的を理解している
- [ ] Enterprise Teamsの目的を理解している
- [ ] Enterprise Appsの目的を理解している
- [ ] GitHub ActionsとGitHub Appsの違いを説明できる
- [ ] JWTとInstallation Tokenの違いを説明できる

## Enterprise Managed Users

- [ ] EMUの目的を説明できる
- [ ] Personal Accountsとの違いを説明できる
- [ ] EMUとSAML SSOの関係を理解している
- [ ] EMUとSCIMの関係を理解している
- [ ] EMUのPublicリポジトリ制限を理解している
- [ ] オンボーディングの流れを説明できる
- [ ] オフボーディングの流れを説明できる
- [ ] EMUによる知的財産保護の考え方を理解している

---

# 7. 最重要ポイントのまとめ

## ① GitHub Enterpriseは組織全体の管理が目的

GH-100では、個々の機能の実装だけでなく、組織全体のセキュリティと運用効率を考える。

## ② SAML SSO・SCIM・EMUは役割が異なる

- SAML SSO：認証
- SCIM：ユーザー管理
- EMU：企業管理のGitHubアカウント

## ③ Rulesetsで開発ルールを統一する

複数のリポジトリに対して、共通の保護ルールを適用できる。

## ④ GitHub ActionsとGitHub Appsは用途が異なる

- GitHub Actions：CI/CDなどのワークフロー実行
- GitHub Apps：GitHub APIを利用したアプリ連携

## ⑤ Audit Logで操作履歴を監視する

権限変更や設定変更などを追跡し、セキュリティ監査に役立てる。

## ⑥ 管理者とGitHubサポートの役割を理解する

管理者が解決すべき問題と、GitHubサポートへエスカレーションすべき問題を区別する。

## ⑦ EMUは企業によるアカウント管理を実現する

企業がIdPを通じてGitHubアカウントを管理し、入社・退職に伴うアクセス管理を自動化する。

---

# 8. 参考資料

- [Microsoft Learn：GitHub Enterpriseの機能](https://learn.microsoft.com/ja-jp/training/modules/github-administration-for-enterprise-support-adoption/2-github-enterprise-tools-and-features)
- [GitHub Docs](https://docs.github.com/ja)
- [GitHub Enterprise Cloudドキュメント](https://docs.github.com/ja/enterprise-cloud@latest)
- [GitHub Enterprise Serverドキュメント](https://docs.github.com/ja/enterprise-server@latest)

※このノートはチャット内で学習した内容を整理したもの。サポートの応答時間、プレビュー機能、利用可能な認証方式など、変更される可能性がある情報は最新の公式ドキュメントで確認する。
