# fabric-naming-rules-app

Microsoft Fabricのアイテム名が命名規則に合っているかを可視化し、違反アイテムに提案名を出すアプリです。Rayfinで実装し、実データで動作しています。

命名規則は決めることより、作るたびに守り続けることの方が難しいものです。Fabric標準機能では命名パターンを強制できないため、このアプリは作成を止めるのではなく、達成度を見える化して直しやすくする方向に振っています。

## 構成

- 命名規則: [docs/naming-rules-v1.md](docs/naming-rules-v1.md)（正）
- 設計: [docs/design.md](docs/design.md) / [docs/app-design.md](docs/app-design.md)
- データ: ワークスペース・アイテム一覧をマスターテーブル化し、セマンティックモデル経由でアプリが読む（[docs/fabric-master-table-design.md](docs/fabric-master-table-design.md)）
- 更新: パイプライン `PL-Daily-FabricMasterTable-Refresh`（Notebook実行＋セマンティックモデル更新）。アプリの「パイプラインを開いて更新」ボタンから遷移して手動実行する
- アプリ本体のコードはこのリポジトリには含めていません（Rayfinで実装）

## 記事

- マスターテーブルの作り方（Qiita公開済み）: [Microsoft Fabricのワークスペース・アイテム一覧をマスターテーブル化する方法](https://qiita.com/ReijiOtake/items/6b54f9c62b9c315a3dd3)

## 使い方（最小限）

1. Qiita記事の手順でマスターテーブルと取得用Notebookを用意する
2. Notebook実行＋セマンティックモデル更新のパイプラインを作る（最初から作っておくのがおすすめ）
3. Rayfinでアプリを作成し、`npx rayfin up` でデプロイする（[docs/reference-rayfin-setup.md](docs/reference-rayfin-setup.md)）
4. アプリを開いて達成度を確認し、提案名をコピーしてFabric側で直す

## 開発の進め方

命名規則の文章化・要件定義・設計はAIと壁打ちし、実装はGitHub Copilotを使ってRayfinで進めました。Copilotへは一度に全部頼まず、動く最小版を確認してから画面ごとに分けて段階的に頼むのがコツでした。プロンプト履歴（参考）は [docs/reference-prompt.md](docs/reference-prompt.md) に残しています。
