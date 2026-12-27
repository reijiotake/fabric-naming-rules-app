# Microsoft Fabric アイテム命名規則

## 概要

Microsoft Fabric アイテムの命名を統一し、ワークスペース全体での一貫性と可読性を確保するためのルールです。

---

## 基本原則

- **命名パターン**: `接頭辞-[修飾子]-名前`
- **接頭辞**: 大文字で統一する（例: `PL`、`NB`、`LH`）
- **環境・期間・起動方式などの修飾子**: 環境は大文字（`DEV` / `TEST` / `PROD`）、期間や起動方式は PascalCase（`Daily` / `Monthly` / `Manual` / `Event`）
- **名前（説明部分）**: PascalCase で書く（例: `MonthlySalary`、`ExecutiveSummary`）
- **略語**: `ETL`、`SQL`、`SPN` など、一般的な略語は大文字のまま書く
- **区切り文字**: ハイフン（`-`）で統一する。ハイフンは意味のスロット（期間・対象・処理内容など）の区切りに使い、スロットの中の複数語は PascalCase でつなぐ。スロットが1つだけのタイトル系はハイフンなしとする（例: `PL-Weekly-CustomerMaster-Refresh`、`RP-ExecutiveSummary`）
- **例外**: Lakehouse は `-` を使用できないため、区切り文字にアンダースコア（`_`）を使う（例: `LH_Sales`）。User Data Functions もアンダースコアを使う（例: `UDF_SalesConnector`）

小文字だけで統一すると一覧で単語の切れ目が読み取りにくいため、接頭辞と環境は大文字、説明部分は PascalCase とし、一覧で種類と意味を拾いやすくします。

---

## 自動生成アイテムの扱い

Fabric が自動生成するアイテムは命名チェックの対象外とする。たとえば Planning 用の `__fabric_plan_sys` や、名前に `(automatically generated)` が付く自動生成レポート・セマンティックモデルがある。

SQL分析エンドポイントのように親アイテムに付随し、名前を独立して指定できないものも対象外とし、名前を指定できる親アイテムをチェックする。名前だけで自動生成と判断できない場合は、作成元や製品仕様を確認する。

---

## 注意：作成後に名前を変更できないアイテム

Fabric のアイテムの中には、作成後に名前を変更できないものがあります。2026-12-15 時点で公式ドキュメント等から確認できたものは、次のとおりです。

- SQLデータベース
- Cosmos DB
- PostgreSQLデータベース
- MLモデル

これらは作成時点の命名がそのまま残り続けるため、適当な名前で作ってしまうと、後で規則に合わせたくても直せず、作り直しや移行が必要になる場合があります。アイテムを作る前に、この命名規則に沿った名前になっているか必ず確認してください。

なお、Fabric のアイテム種別は増えていくため、この一覧が将来にわたって網羅的であるとは限りません。新しいアイテム種別を使うときは、名前を変更できるかどうかを事前に確認する必要があります。

また、名前を変更できるアイテムでも、変更が安全とは限りません。たとえば Lakehouse の名前を変えると、SQL分析エンドポイントの名前も連動して変わり、古い名前を参照している Notebook や Pipeline、Semantic Model などが影響を受ける可能性があります。名前の変更は、単なる表示の修正ではなく、小さな移行作業として扱ってください。

---

## ワークロード別命名規則

### 共通基盤

#### Workspace（ワークスペース）

**形式**: `WS-<環境>-<用途>`

| 項目 | 説明 | 例 |
|------|------|-----|
| 接頭辞 | `WS` | - |
| 環境 | `DEV` / `TEST` / `PROD` など | - |
| 用途 | PascalCase | `Sales`、`Finance`、`Analytics` |

**例**:
- `WS-DEV-Sales`
- `WS-PROD-Finance`
- `WS-TEST-Analytics`

#### フォルダ（ワークスペース内）

**形式**: `<番号>_<用途>`

**例**:
- `00_DataStore`
- `01_DDL`
- `10_FabricMasterTable`

番号は10刻みを基本とし、間に挿入できる余地を残す。用途はPascalCase。DDL用Notebookは `01_DDL` に集約し、処理用Notebookは用途ごとのフォルダに入れる。

---

### Data Engineering

#### Lakehouse（レイクハウス）

**形式**: `LH_<用途>`

| 項目 | 説明 | 例 |
|------|------|-----|
| 接頭辞 | `LH` | - |
| 用途 | PascalCase | `Sales`、`RawData`、`Staging` |

**例**:
- `LH_Sales`
- `LH_RawData`
- `LH_Staging`

> Lakehouse は `-` を使用できない制約があるため、区切り文字はアンダースコア（`_`）を使用する。名前は英字で始まり、英数字とアンダースコアのみ、最大123文字。

> SQL Endpoint は Lakehouse に付随するものなので、命名をユーザーから指定することはできません。

---

#### Notebook（ノートブック）

**形式**: `NB-<処理対象>-<処理内容>`

| 項目 | 説明 | 例 |
|------|------|-----|
| 接頭辞 | `NB` | - |
| 処理対象 | 対象データ / ドメイン（PascalCase） | `Sales`、`Customer`、`Order` |
| 処理内容 | 実施する処理（PascalCase、略語は大文字） | `ETL`、`Transform`、`Ingest` |

**例**:
- `NB-Sales-ETL`
- `NB-Customer-Transform`
- `NB-Order-Ingest`

テーブル定義（DDL）用のNotebookは例外として、`NB` 接頭辞を付けず `DDL` から始める。対象フォルダの番号を入れることで、フォルダ構成と対応し、どの用途のテーブル定義かが名前から追える。

**形式（DDL用）**: `DDL-<番号>-<対象>`

**例**:
- `DDL-10-FabricMasterTable`
- `DDL-20-QiitaViews`

---

### Data Factory

#### Pipeline（パイプライン）

**形式**: `PL-<期間または起動方式>-<処理対象>-<処理内容>`

| 項目 | 説明 | 例 |
|------|------|-----|
| 接頭辞 | `PL` | - |
| 期間または起動方式 | 定期実行は `Daily` / `Weekly` / `Monthly` など、手動は `Manual`、イベント起動は `Event` | - |
| 処理対象 | 対象データ / ドメイン（PascalCase） | `Sales`、`Customer`、`Order` |
| 処理内容 | 実施する処理（PascalCase、略語は大文字） | `ETL`、`Refresh`、`Load` |

**例**:
- `PL-Daily-Sales-ETL`
- `PL-Weekly-Customer-Refresh`
- `PL-Monthly-Order-Load`
- `PL-Manual-Sales-Refresh`
- `PL-Event-Order-Ingest`

複数の方式で起動する場合は、主な運用方式を名前に使い、その他の起動方式は説明欄に記載する。主な方式を決められない場合は `Multi` を使う（例: `PL-Multi-Sales-Refresh`）。

---

#### Variable Library（変数ライブラリ）

**形式**: `VL-<用途>`

**例**:
- `VL-BronzeSilver`
- `VL-Main`

これはライブラリアイテムの名前であり、ライブラリ内の変数名や値セット名にはそれぞれの制約を適用する。

---

#### Connection（接続）

**形式**: `CON-<接続先>-<利用主体>`

| 項目 | 説明 | 例 |
|------|------|-----|
| 接頭辞 | `CON` | - |
| 接続先 | 接続するサービスや Fabric オブジェクト（PascalCase） | `Lakehouse`、`BigQuery`、`SQLServer` |
| 利用主体 | 接続に使用するユーザー名、またはサービスプリンシパル名 | `reijiotake`、`SPN-FabricIngestion` |

**例**:
- `CON-Lakehouse-reijiotake`
- `CON-BigQuery-reijiotake`
- `CON-BigQuery-SPN-FabricIngestion`

> ユーザー認証の場合はユーザー名をそのまま、サービスプリンシパル認証の場合は `SPN-<サービスプリンシパル名>` を利用主体として指定する。

---

### Databases

#### SQL Database（SQLデータベース）

**形式**: `SQLDB-<用途>`

**例**:
- `SQLDB-Wedding`
- `SQLDB-Sales`

SQLデータベースは作成後に名前を変更できないため、作成前に名前を確認する。Fabric が自動生成するものは命名チェックの対象外とする。

---

#### Mirrored Database（ミラーリングDB）

**形式**: `MD-<ソース>-<用途>`

| 項目 | 説明 | 例 |
|------|------|-----|
| 接頭辞 | `MD` | - |
| ソース | ミラーリング元のデータソース（PascalCase） | `SharePoint`、`SQLServer`、`Sales` |
| 用途 | 目的や対象（PascalCase） | `List`、`Warehouse`、`Ingest` |

**例**:
- `MD-SharePoint-List`
- `MD-SQLServer-Warehouse`
- `MD-Sales-Ingest`

---

#### Snowflake Database

**形式**: `SNOW-<用途>`

**例**:
- `SNOW-SalesAnalytics`

---

#### Mirrored OneLake

**形式**: `MOL-<用途>`

**例**:
- `MOL-SharedSales`

---

#### Share Subscription（共有サブスクリプション）

**形式**: `SUB-<共有元または用途>`

**例**:
- `SUB-SalesShare`

名前を指定できない場合は、指定可能な共有元などの名前を確認し、このアイテム自体は命名チェックの対象外とする。

---

### Power BI

#### Semantic Model（セマンティックモデル）

**形式**: `SM-<タイトル>`

| 項目 | 説明 | 例 |
|------|------|-----|
| 接頭辞 | `SM` | - |
| タイトル | モデルの説明的な名前（PascalCase） | `Sales`、`Customer`、`Order` |

**例**:
- `SM-Sales`
- `SM-Customer`
- `SM-Order`

---

#### Report（レポート）

**形式**: `RP-<タイトル>`

| 項目 | 説明 | 例 |
|------|------|-----|
| 接頭辞 | `RP` | - |
| タイトル | レポートの説明的な名前（PascalCase） | `ExecutiveSummary`、`SalesDashboard` |

**例**:
- `RP-ExecutiveSummary`
- `RP-SalesDashboard`
- `RP-MonthlyReport`

---

#### Plan（プラン）

**形式**: `PLAN-<対象>-<用途>`

| 項目 | 説明 | 例 |
|------|------|-----|
| 接頭辞 | `PLAN` | - |
| 対象 | 計画の対象やドメイン（PascalCase） | `Wedding`、`Project`、`Migration` |
| 用途 | 計画の目的や内容（PascalCase） | `CostEstimate`、`Budget`、`Schedule` |

**例**:
- `PLAN-Wedding-CostEstimate`
- `PLAN-Project-Schedule`
- `PLAN-Migration`

---

### Data Science / AI

#### User Data Functions（ユーザーデータ関数）

**形式**: `UDF_<用途>`

**例**:
- `UDF_SalesConnector`
- `UDF_DataValidation`

既存のアイテム名に合わせて区切り文字にアンダースコアを使う。これはアイテムの名前であり、内部の関数名やパラメーター名にはそれぞれの制約を適用する。

---

#### Data Agent（データエージェント）

**形式**: `DA-<対象>-<用途>`

| 項目 | 説明 | 例 |
|------|------|-----|
| 接頭辞 | `DA` | - |
| 対象 | 対象データソースまたはドメイン（PascalCase） | `SharePoint`、`Sales`、`Finance` |
| 用途 | エージェントの役割（PascalCase） | `Search`、`Assist`、`QnA` |

**例**:
- `DA-SharePoint-Search`
- `DA-Sales-Assist`
- `DA-Finance-QnA`

---

#### Operations Agent（オペレーションエージェント）

**形式**: `OA-<対象>-<用途>`

**例**:
- `OA-Fabric-Monitor`

---

#### Data Build Tool Job（dbtジョブ）

**形式**: `DBT-<対象>-<処理内容>`

**例**:
- `DBT-Sales-Transform`

---

### Real-Time Intelligence

#### Activator（アクティベーター）

**形式**: `ACT-<対象>-<目的>`

| 項目 | 説明 | 例 |
|------|------|-----|
| 接頭辞 | `ACT` | - |
| 対象 | 監視対象や対象データソース（PascalCase） | `TradeRecordList`、`Sales`、`Finance` |
| 目的 | 何を検知・通知するか（PascalCase） | `Alert`、`Notify`、`Threshold` |

**例**:
- `ACT-TradeRecordList-Alert`
- `ACT-Sales-Notify`
- `ACT-Finance-Threshold`

> Reflex は Fabric のアクティベーター実装として扱い、命名は `ACT-` で統一する案とする。

---

---

## Azureリソース

Fabricの外側（Azure側）に置くリソースも、同じ考え方で命名する。接頭辞は大文字、説明部分はPascalCase、区切りはハイフン。ただし、リソース種別ごとに使える文字や長さの制限が違うものは、その制限を優先する。

### Resource Group（リソースグループ）

**形式**: `RG-<目的>-<番号>`

**例**:
- `RG-MVP-01`
- `RG-FabricInventory-01`

リソースグループは後から名前を変更できない。環境（DEV / PROD）を分けない汎用的な入れ物では、環境の代わりに連番を使う。目的が変わっても名前が残るので、用途を限定しすぎない名前にする。

### Key Vault

**形式**: `kv-<目的>-<番号>`（小文字）

**例**:
- `kv-example-01`

Key Vault名は全世界で一意で、3〜24文字、英数字とハイフンのみ、先頭は英字という制限がある。大文字も使えるが、URLに含まれるため小文字で統一する。名前が取られていた場合は末尾の番号を変える。

Key Vaultの中のシークレット名は、`sc` を接頭辞にして小文字とハイフンで書く。シークレット名は英数字とハイフンのみのため、Fabricアイテムのような大文字・PascalCaseは使わない。どのサービスプリンシパルのシークレットかと、何の目的で使っているかまで名前に入れる。サービスプリンシパル名は小文字とハイフンに直して入れる（例：`SPN-ExamplePurpose` → `sp-example-purpose`）。

**形式**: `sc-<サービスプリンシパル名>-<目的>`

**例**:
- `sc-sp-example-purpose-fabric-master-table`

Key Vaultのシークレットには説明欄がないため、目的はタグに日本語で書く。名前だけでは「消してよいか」「いつまで必要か」が分からなくなるため、利用先と用途、有効期限をタグに残す。

**タグの例**:
- `purpose`: `Fabricマスタ（棚卸しテーブル）取得用サービスプリンシパルのクライアントシークレット。読み取り専用Admin APIの呼び出しに使用`
- `expires`: `2028-12-25`

### アプリ登録（サービスプリンシパル）

**形式**: `SPN-<目的>`

**例**:
- `SPN-FabricInventory`

何のための identity かが名前から分かるようにする。読み取り専用のものと更新できるものは、名前でも区別できるように分ける。

---


### セキュリティグループ

**形式**: `SG-SP-<サービスプリンシパル名>`

**例**:
- `SG-SP-ExamplePurpose`

サービスプリンシパル名は接頭辞 `SPN-` を外して入れる。名前は「誰が入っているか」に寄せ、何を許可するグループかは説明欄に日本語で書く（例：「Fabric読み取り専用Admin APIを許可するサービスプリンシパル用」）。表示名は英語にし、検索やスクリプトで扱いやすくする。

---


### Fabric Apps

**形式**: `APP-<用途>`

**例**:
- `APP-FabricNamingRules`

Fabric のアイテム種別 `AppBackend` にもこの形式を適用する。

---

## 補足事項

1. **複合ワード**: 説明部分の複数語は PascalCase でつなぐ（例: `MonthlySalary`）。セグメント同士はハイフン（`-`）で区切る
2. **避けるべき文字**: スペース、アンダースコア（`_`。Lakehouse と User Data Functions を除く）、特殊文字
3. **文字・長さの制限**: アイテム種別ごとに異なるため、作成前に各種別の最新の制限を確認し、この規則より優先する。名前は簡潔に保つ。Lakehouse は最大123文字
4. **重複**: 同じワークスペース内で同じ名前のアイテムは作成不可
5. **Azure リソース**: 上の「Azureリソース」の節を参照。種別ごとの文字・長さ制限があるものは、その制限を優先する

---

## 命名規則チェックリスト

アイテムを作成する際は、以下を確認してください。

- [ ] 接頭辞は正しいか？（大文字か？）
- [ ] 環境は大文字、説明部分は PascalCase になっているか？
- [ ] ハイフン（`-`）で適切に区切られているか？（Lakehouse と User Data Functions は `_`）
- [ ] 種別固有の使用可能文字と長さの制限を満たしているか？
- [ ] 作成後に名前を変更できないアイテムではないか？（変更できない場合は特に慎重に）
- [ ] 描写的で理解しやすい名前になっているか？
- [ ] 同じワークスペース内に重複がないか？

---

**作成日**: 2026-07-08
**改訂日**: 2026-12-26
**バージョン**: 1.2
