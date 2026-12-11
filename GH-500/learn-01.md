# GH-500 試験対策ノート
## 第1章：GitHub Advanced Security の概要

### 学習目標

このモジュールでは、以下の内容を理解する。

1. GitHub Advanced Security（GHAS）の目的と主要機能
2. Code scanning、Secret scanning、Dependabot の違い
3. Dependency graph と脆弱性検出の仕組み
4. セキュリティアラートの種類と管理方法
5. GHAS と DevSecOps、Shift Left Security の関係
6. Copilot Autofix と Security campaigns の役割

---

# 1. GitHub Advanced Security（GHAS）とは

GitHub Advanced Security（GHAS）は、ソフトウェア開発ライフサイクルにセキュリティを組み込むためのアプリケーションセキュリティソリューション。

主な目的は以下のとおり。

- ソースコードの脆弱性を検出する
- API キーなどの機密情報の漏洩を防止する
- 依存ライブラリの既知の脆弱性を検出する
- セキュリティ問題の修正を支援する
- 開発ワークフローにセキュリティチェックを統合する

重要なのは、GHAS が単なる脆弱性検出ツールではないということ。

**脆弱性の検出・防止・修正支援・管理までを提供する仕組みである。**

---

# 2. GHAS の主要なセキュリティ領域

GHAS に関連するセキュリティ機能は、大きく3つの領域に整理できる。

| 領域 | 保護対象 | 主な機能 |
|---|---|---|
| GitHub Code Security | ソースコード | Code scanning、Copilot Autofix |
| GitHub Secret Protection | 認証情報・機密情報 | Secret scanning、Push protection |
| Supply Chain Security | 外部ライブラリ・依存関係 | Dependabot、Dependency graph、Dependency review |

※ Supply Chain Security はセキュリティ対策の領域を表す。すべての機能が同一の有料ライセンスに含まれるわけではない。

## 2.1 Code scanning

ソースコードを解析し、セキュリティ上の脆弱性を検出する機能。

代表的な解析エンジンが CodeQL。

### 検出対象の例

- SQL インジェクション
- クロスサイトスクリプティング（XSS）
- 安全でないデータ処理
- その他のセキュリティ上の問題

### CodeQL

CodeQL は、コードを解析して脆弱性を検出するためのエンジン。

GitHub Actions と組み合わせることで、Pull Request 作成時などに自動解析を実行できる。

### SARIF

SARIF（Static Analysis Results Interchange Format）は、静的解析結果を共通形式で表現するためのフォーマット。

外部の静的解析ツールが生成した SARIF ファイルを GitHub にアップロードすることで、Code scanning alerts として管理できる。

### 試験対策

- Code scanning：コードの脆弱性を検出
- CodeQL：コードを解析するエンジン
- SARIF：静的解析結果を表現するフォーマット

**CodeQL と SARIF は別のもの。**

---

## 2.2 Secret scanning

ソースコードや Git 履歴などに含まれるシークレット情報を検出する機能。

### 検出対象の例

- API キー
- アクセストークン
- クラウドサービスの認証情報
- その他のサポート対象シークレット

### Push protection

シークレットを含むコードが GitHub にプッシュされることを防止する機能。

| 機能 | 役割 |
|---|---|
| Secret scanning | シークレットを検出する |
| Push protection | シークレットを含むプッシュを事前にブロックする |

Push protection は、サポート対象のシークレットを検出した場合にプッシュをブロックする。

ただし、すべての種類の機密情報を必ず検出できるわけではない。

また、設定や権限によってはブロックをバイパスできる場合がある。

### Custom patterns

組織独自の形式のシークレットを検出するための機能。

例えば、社内システムで独自形式の API キーを使用している場合、そのパターンを登録して検出できる。

### シークレット漏洩時の対応

1. 漏洩したシークレットを特定する
2. シークレットを無効化する
3. 新しいシークレットに更新する
4. コードから機密情報を削除する
5. 必要に応じて影響範囲を調査する

**コードから削除するだけでは不十分。**

Git 履歴などに残っている可能性があるため、シークレットの無効化・ローテーションが重要。

---

# 3. Dependabot

Dependabot は、プロジェクトの依存関係に関する脆弱性の検出や更新を支援する仕組み。

主に3つの機能がある。

| 機能 | 役割 |
|---|---|
| Dependabot alerts | 既知の脆弱性を通知する |
| Dependabot security updates | 脆弱性を修正するための PR を作成する |
| Dependabot version updates | 依存ライブラリの通常のバージョン更新 PR を作成する |

## 3.1 Dependabot alerts

プロジェクトが使用している依存ライブラリに既知の脆弱性が見つかった場合、アラートを生成する。

例えば、使用中の NuGet パッケージに脆弱性が発見された場合。

Dependabot alerts は、Dependency graph と GitHub Advisory Database の情報を利用する。

## 3.2 Dependabot security updates

既知の脆弱性を修正するため、依存ライブラリを安全なバージョンへ更新する PR を作成する。

目的はセキュリティ問題の修正。

## 3.3 Dependabot version updates

依存ライブラリを新しいバージョンへ更新する PR を作成する。

目的は依存関係を継続的に更新すること。

脆弱性が存在しなくても更新対象になる。

### 試験対策

以下の違いを覚える。

- alerts：脆弱性の通知
- security updates：脆弱性を修正する更新
- version updates：通常のバージョン更新

---

# 4. Dependency graph（依存関係グラフ）

## 4.1 Dependency graph とは

プロジェクトが使用している依存ライブラリと、その依存関係を把握する仕組み。

GitHub はマニフェストファイルやロックファイルなどを解析し、依存関係を識別する。

### 直接依存と推移的依存

依存関係には2種類ある。

| 種類 | 説明 |
|---|---|
| Direct dependency | プロジェクトが直接参照しているライブラリ |
| Transitive dependency | 直接参照しているライブラリが依存する別のライブラリ |

例：

```text
自分のアプリ
    |
    v
ライブラリA（直接依存）
    |
    v
ライブラリB（推移的依存）
```

自分で直接追加していないライブラリにも、脆弱性が存在する可能性がある。

そのため、推移的依存も把握することが重要。

---

## 4.2 Manifest file と Lock file

### Manifest file

プロジェクトが必要とする依存関係を宣言するファイル。

例：

- package.json
- requirements.txt
- pom.xml
- .csproj

### Lock file

依存関係の解決結果や、使用するパッケージのバージョンなどを記録するファイル。

例：

- package-lock.json
- packages.lock.json

### 違い

| ファイル | 役割 |
|---|---|
| Manifest file | 必要な依存関係を宣言する |
| Lock file | 解決された依存関係を記録する |

Dependency graph は、これらの情報を利用して依存関係を把握する。

---

# 5. GitHub Advisory Database

GitHub Advisory Database は、既知のセキュリティ脆弱性に関する情報を管理するデータベース。

Dependabot alerts は、Dependency graph の情報と GitHub Advisory Database の情報を照合して、脆弱性を検出する。

## Dependabot alerts が生成される仕組み

```text
1. GitHub が依存関係を解析
          |
          v
2. Dependency graph を作成
          |
          v
3. GitHub Advisory Database と照合
          |
          v
4. 脆弱性のある依存関係を特定
          |
          v
5. Dependabot alerts を生成
          |
          v
6. 必要に応じて修正 PR を作成
```

### 重要なポイント

Dependency graph 自体が脆弱性情報を管理しているわけではない。

- Dependency graph：使用しているライブラリを把握
- Advisory Database：既知の脆弱性情報を提供
- Dependabot alerts：照合結果からアラートを生成

この関係は試験で重要。

---

# 6. Dependency review

Dependency review は、Pull Request で追加・変更される依存関係を確認する機能。

新しく追加するライブラリに既知の脆弱性が存在する場合などに、その問題を確認できる。

## Dependabot alerts との違い

| 機能 | 主な確認対象 |
|---|---|
| Dependabot alerts | 既存の依存関係 |
| Dependency review | PR で追加・変更される依存関係 |

### 例

既存のアプリで脆弱性のあるライブラリを使用している場合：

→ Dependabot alerts

PR で脆弱性のあるライブラリを新しく追加する場合：

→ Dependency review

**既存のリスクを監視するか、新しく持ち込むリスクを確認するかが違い。**

---

# 7. SBOM（Software Bill of Materials）

SBOM は、ソフトウェアを構成するライブラリやコンポーネントを一覧化したもの。

日本語では「ソフトウェア部品表」と呼ばれる。

### 用途

- ソフトウェアの構成要素を把握する
- 使用しているライブラリを確認する
- 脆弱性が発見された際に影響範囲を調査する
- ソフトウェアサプライチェーンを管理する

GitHub では、Dependency graph の情報を SPDX 互換の SBOM としてエクスポートできる。

### SPDX

Software Package Data Exchange の略。

ソフトウェアの構成要素やライセンスなどの情報を表現するための標準。

### 試験対策

- Dependency graph：依存関係を把握する
- SBOM：ソフトウェアの構成要素を一覧化する
- SPDX：SBOM などを表現する標準形式

---

# 8. セキュリティアラート

GitHub では、セキュリティ問題をアラートとして管理できる。

| アラート | 検出対象 |
|---|---|
| Code scanning alerts | ソースコードの脆弱性 |
| Secret scanning alerts | 機密情報の漏洩 |
| Dependabot alerts | 依存ライブラリの既知の脆弱性 |

Code scanning では、外部ツールが生成した SARIF 形式の解析結果も利用できる。

## アラートへの対応

アラートが発生した場合、次の観点で確認する。

1. 脆弱性の重大度
2. 実際に悪用される可能性
3. 影響を受ける機能やシステム
4. 修正方法の有無
5. 修正による影響

アラートが検出されたことと、実際に攻撃可能であることは必ずしも同じではない。

検出結果を調査し、適切に対応する必要がある。

---

# 9. セキュリティアラートへのアクセス権限

GitHub では、リポジトリのロールやセキュリティ機能のアクセス設定によって、アラートを閲覧できるユーザーが異なる。

代表的な考え方は以下のとおり。

| アラート | アクセス権限の考え方 |
|---|---|
| Code scanning alerts | Write 以上のロールなど |
| Dependabot alerts | Write 以上のロールなど |
| Secret scanning alerts | Admin ロールや個別に許可されたユーザーなど |

※ 実際のアクセス権限は、リポジトリの公開範囲、ロール、組織設定、個別の権限付与によって異なる。

### 重要なポイント

Secret scanning のアラートには機密性の高い情報が含まれる場合がある。

そのため、適切なアクセス制御が必要。

また、必要なユーザーにセキュリティアラートへのアクセス権を個別に付与できる場合がある。

**セキュリティ担当者に必ず Admin ロールを付与する必要があるわけではない。**

---

# 10. Copilot Autofix

Copilot Autofix は、Code scanning で検出された脆弱性に対して、AI が修正案を生成する機能。

## 処理の流れ

```text
Code scanning
      |
      v
脆弱性を検出
      |
      v
Copilot Autofix
      |
      v
AI が修正案を生成
      |
      v
開発者が内容を確認
      |
      v
修正・テスト
```

### CodeQL との違い

| 機能 | 役割 |
|---|---|
| CodeQL | 脆弱性を検出する |
| Copilot Autofix | 脆弱性の修正案を生成する |

### 注意点

Copilot Autofix が生成したコードが必ず正しいとは限らない。

開発者によるレビューとテストが必要。

---

# 11. Security campaigns

Security campaigns は、複数のセキュリティアラートをまとめて修正活動を進めるための機能。

主に組織的な脆弱性対応で利用する。

### 主な用途

- 対象アラートをまとめる
- 修正活動を調整する
- 対応状況を追跡する
- 複数チームで修正を進める

### Copilot Autofix との違い

| 機能 | 目的 |
|---|---|
| Copilot Autofix | 個々の脆弱性の修正を支援 |
| Security campaigns | 複数の脆弱性の修正活動を管理 |

**Autofix は修正支援、Campaigns は修正活動の管理。**

---

# 12. Shift Left Security と DevSecOps

## 12.1 Shift Left Security

開発工程の早い段階からセキュリティ対策を取り入れる考え方。

従来は、開発の後半でセキュリティチェックを実施することが多かった。

Shift Left Security では、開発中からセキュリティチェックを行う。

### メリット

- 脆弱性を早期発見できる
- 修正コストを削減できる
- 開発者が問題を理解しやすい
- リリース直前の重大な問題を減らせる

## 12.2 DevSecOps

Development、Security、Operations を統合する考え方。

開発・セキュリティ・運用を分離するのではなく、開発ライフサイクル全体でセキュリティを確保する。

### GitHub での実装例

| 開発段階 | セキュリティ対策 |
|---|---|
| コードを Push | Push protection |
| PR を作成 | Code scanning |
| 依存関係を変更 | Dependency review |
| PR をレビュー | セキュリティアラートの確認 |
| マージ | 必要なセキュリティチェックの通過を要求 |
| 継続的な保守 | Dependabot alerts |

### 注意点

Code scanning を有効化しただけでは、脆弱性のある PR が必ずマージ禁止になるわけではない。

マージを制限するには、Branch protection rules や Rulesets などを適切に設定する必要がある。

---

# 13. GHAS を利用するユーザーの役割

| ロール | 主な役割 |
|---|---|
| Developer | コードの実装と脆弱性の修正 |
| Security Engineer | セキュリティリスクの監視と対応の調整 |
| Administrator | セキュリティ機能やポリシーの管理 |

### Developer

- コードの実装
- PR のセキュリティチェック
- 脆弱性の修正
- Copilot Autofix の活用

### Security Engineer

- セキュリティアラートの監視
- リスクの評価
- 修正優先順位の判断
- Security campaigns の活用

### Administrator

- セキュリティ機能の有効化
- アクセス権限の管理
- セキュリティポリシーの設定
- ライセンス管理

セキュリティは特定の担当者だけでなく、開発チーム全体で取り組む必要がある。

---

# 14. 試験で混同しやすい機能の比較

| キーワード | 対応する機能 |
|---|---|
| ソースコードの脆弱性を検出 | Code scanning |
| CodeQL による静的解析 | Code scanning |
| AI による修正案の生成 | Copilot Autofix |
| API キーの漏洩を検出 | Secret scanning |
| シークレットを含む Push をブロック | Push protection |
| 独自形式のシークレットを検出 | Custom patterns |
| 依存関係の脆弱性を通知 | Dependabot alerts |
| 脆弱性修正の PR を作成 | Dependabot security updates |
| 通常のバージョン更新 PR を作成 | Dependabot version updates |
| PR の依存関係変更を確認 | Dependency review |
| 直接依存・推移的依存を把握 | Dependency graph |
| 既知の脆弱性情報を提供 | GitHub Advisory Database |
| ソフトウェアの構成要素を一覧化 | SBOM |
| SBOM などの標準形式 | SPDX |
| 静的解析結果の交換形式 | SARIF |
| 複数の脆弱性の修正活動を管理 | Security campaigns |

---

# 15. モジュール評価の復習

## 問題1

### GitHub Advanced Security（GHAS）とは何か？

**正解：開発者を支援するアプリケーションセキュリティソリューション**

GHAS は、コードの脆弱性検出だけでなく、シークレット保護や依存関係のセキュリティ対策などを提供する。

単一の静的解析ツールではない。

---

## 問題2

### Code scanning はソフトウェア開発プロジェクトのセキュリティにどのように貢献するか？

**正解：コードベースのセキュリティの脆弱性を特定して対処する**

Code scanning は、ソースコードのセキュリティ上の問題を検出する。

依存関係の更新やシークレットの保護とは役割が異なる。

---

## 問題3（要復習）

### Dependabot は GHAS の依存関係グラフをどのように使用するか？

**Microsoft Learn の想定正解：GitHub Advisory Database を使用して依存関係データを相互参照するため**

### 解説

Dependency graph は、プロジェクトが使用している依存関係を把握する。

Dependabot alerts は、その情報と GitHub Advisory Database の脆弱性情報を照合する。

既知の脆弱性が見つかった場合、アラートが生成される。

### 混同しやすい選択肢

「プロジェクトの依存関係の潜在的なセキュリティの脆弱性に関するアラートを生成するため」

これも Dependabot alerts の動作としては正しい。

ただし、今回の問題では Dependency graph を具体的にどう利用するかが問われている。

そのため、データベースとの照合を説明した選択肢が想定正解となる。

### 覚えるべき関係

```text
Dependency graph
    |
    v
依存関係の情報
    |
    v
GitHub Advisory Database と照合
    |
    v
Dependabot alerts
```

---

## 問題4

### GHAS は開発ライフサイクルにセキュリティをどのように統合するか？

**正解：Pull Request のセキュリティチェックを自動化し、開発ワークフロー内で問題を明らかにする**

GHAS は、PR などの開発ワークフローにセキュリティチェックを組み込める。

これにより、問題を早期に発見して修正できる。

これは Shift Left Security の考え方に関連する。

※ 実際にすべての PR でチェックを実行するには、適切な設定が必要。

---

## 問題5

### GHAS で Dependency graph はどのような役割を果たすか？

**正解：依存関係を識別し、Dependabot alerts や Dependency review などの機能を支える**

Dependency graph は、プロジェクトが使用しているライブラリを把握するための基盤。

脆弱性の照合や依存関係の変更確認に利用される。

---

## 問題6

### Push protection はコードベースのセキュリティ保護にどのように役立つか？

**正解：検出されたシークレットを含むプッシュを、リポジトリに到達する前にブロックする**

Push protection は、シークレットの漏洩を事前に防止するための機能。

Secret scanning は検出、Push protection はプッシュ時の防止という違いがある。

---

# 16. 最重要ポイントの最終確認

試験前に、以下の10項目を説明できるか確認する。

- [ ] GHAS がアプリケーションセキュリティソリューションであることを説明できる
- [ ] Code scanning と Secret scanning の違いを説明できる
- [ ] Secret scanning と Push protection の違いを説明できる
- [ ] Dependabot の3つの機能を区別できる
- [ ] Dependency graph の直接依存と推移的依存を説明できる
- [ ] Dependency graph と GitHub Advisory Database の関係を説明できる
- [ ] Dependabot alerts と Dependency review の違いを説明できる
- [ ] CodeQL、SARIF、Copilot Autofix の違いを説明できる
- [ ] SBOM と SPDX の役割を説明できる
- [ ] Shift Left Security と DevSecOps の考え方を説明できる

---

# 17. このモジュールのまとめ

GitHub Advanced Security は、開発ワークフローにセキュリティを組み込み、脆弱性の検出・防止・修正支援を行うための仕組み。

特に重要なのは、次の3つの保護対象を区別すること。

1. **Code scanning**
   - 自分たちが書いたコードの脆弱性を検出する

2. **Secret scanning**
   - API キーやアクセストークンなどの漏洩を検出・防止する

3. **Dependabot**
   - 外部ライブラリや依存関係のセキュリティリスクを管理する

また、Dependency graph は依存関係の情報を把握するための基盤であり、Dependabot alerts などの機能を支えている。

GHAS を利用することで、開発の早い段階からセキュリティチェックを実施し、問題の検出から修正までを GitHub 上で進められる。

**GH-500 の試験対策では、各機能の名称を覚えるだけでなく、「何を検出するのか」「どのタイミングで動作するのか」「どの機能と連携するのか」を理解することが重要。**

---

# 参考資料

- [Microsoft Learn：GitHub Advanced Security の概要](https://learn.microsoft.com/ja-jp/training/modules/introduction-github-advanced-security/)
- [GitHub Docs：GitHub Advanced Security](https://docs.github.com/ja/get-started/learning-about-github/about-github-advanced-security)
- [GitHub Docs：Dependabot](https://docs.github.com/ja/code-security/dependabot)
- [GitHub Docs：Code scanning](https://docs.github.com/ja/code-security/code-scanning)
- [GitHub Docs：Secret scanning](https://docs.github.com/ja/code-security/secret-scanning)
