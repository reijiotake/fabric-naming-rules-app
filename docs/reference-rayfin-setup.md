# Rayfinセットアップ手順

Rayfinの解説動画: https://youtu.be/wE21_UElORM

## コマンドの順番

```powershell
node -v
npm -v
npm create @microsoft/rayfin@latest APP-FabricNamingRules -- --template blankapp --workspace <your-gold-workspace>
cd APP-FabricNamingRules
npm run dev
```

新しいターミナルでデプロイします。

```powershell
cd APP-FabricNamingRules
npx rayfin up
npx rayfin up status
```

v1ができたら、`npx rayfin up` してgitもコミット・pushしておくのがおすすめです。

## つまずきやすいところ

- `node -v` が通らない: Node.jsが入っていないか、PATHに通っていない。Node.js（22.13以上）を入れ、VS Codeやターミナルを開き直す
- npmがPowerShellの実行ポリシーで止まる: `Set-ExecutionPolicy -Scope CurrentUser RemoteSigned` を実行する
- PowerShellでは `--` が落ちて、テンプレート指定がRayfinに届かないことがある。デフォルトテンプレートで作られてもアプリ作成自体は進められる
- ログインで止まったら `npx rayfin login` をもう一度実行する
- デプロイ前に何が起きるか見たいときは `npx rayfin up --dry-run`
