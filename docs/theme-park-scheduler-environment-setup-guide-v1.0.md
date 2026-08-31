# テーマパーク・スケジューラー 実環境構築手順書

- Version: **1.0**
- 対応: インフラ・運用設計 v1.1 / 実装仕様書 v2.1
- Hosting: **Vercel**
- Database: **Neon PostgreSQL**
- Repository: **GitHub**
- Authentication: **Auth.js**

## 1. 目的

本書は、テーマパーク・スケジューラーをVercelへデプロイし、本番サービスとして運用開始するための実環境構築手順を定義する。

基本方針は、**アカウント・権限・Secret等は開発者本人が管理し、コード・設定ファイル・CI/CD等はGeminiに実装させる**ことである。

---

## 2. 全体フロー

```text
設計完了
 ↓
GitHub準備
 ↓
Vercel準備
 ↓
Neon準備
 ↓
OAuth準備
 ↓
Gemini実装
 ↓
ローカルテスト
 ↓
Preview Deploy
 ↓
Staging
 ↓
Production
 ↓
Smoke Test
 ↓
運用開始
```

## 3. 役割分担

### 開発者本人

- GitHub Repository作成
- Vercel Project作成
- Neon DB作成
- OAuth Provider登録
- 本番ドメイン取得
- Secret発行・登録
- Vercel Environment Variables登録
- Production Deployの承認
- 本番Smoke Test

### Gemini

- Next.js実装
- Prisma設定・Schema
- Migration
- Server Actions
- Validation
- Test
- GitHub Actions / CI
- 必要なVercel設定
- Sentry組み込み
- `.env.example`

**Production SecretはGeminiへ渡さない。**

### ChatGPT

- 要件・設計レビュー
- 実装仕様レビュー
- Geminiへの実装指示作成
- コードレビュー
- CI / Deployエラー調査
- インフラ設計レビュー

---

## 4. 設計書の最新版

実装・構築時は以下を基準とする。

```text
要件定義 v2.0
基本設計 v2.0
詳細設計 v2.0
インフラ・運用設計 v1.1
実装仕様書 v2.1
```

仕様に矛盾がある場合、推測して進めない。

---

## 5. GitHub準備

Repository例:

```text
theme-park-scheduler
```

Branch:

```text
main
develop
feature/*
fix/*
```

対応:

```text
main    → Production
develop → Staging
feature → 開発
fix     → 修正
```

可能な範囲で`main`へBranch Protectionを設定する。

- Pull Request必須
- CI成功必須
- 直接push禁止
- Review必須

---

## 6. ローカル環境

必要:

```text
Node.js
pnpm
Git
```

Node.jsバージョンはRepositoryで固定する。

例:

```text
.nvmrc
```

または`package.json`の`engines`を利用する。

---

## 7. Geminiへの実装開始指示

以下を最初の指示として渡す。

```text
実装仕様書 v2.1に従って実装してください。

必ず以下を守ってください。

- 仕様にない機能を勝手に追加しない
- Client ComponentからPrismaを呼び出さない
- ClientからDBへ直接接続しない
- Server側でAuthorizationを行う
- Secretをコードへハードコードしない
- Production Secretをコードへ含めない
- Productionでprisma migrate devを実行しない
- Node.js Runtimeを基本とする
- テストコードを作成する
- CIでlint/typecheck/test/buildを実行できる状態にする
```

---

## 8. Neon Database

以下を用意する。

```text
Development DB
Staging DB
Production DB
```

Production DBと非Production DBを分離する。

接続先:

```text
Development → Development DB
Staging     → Staging DB
Production  → Production DB
```

Production DBの接続情報をローカル開発で使用しない。

---

## 9. Environment Variables

主要変数:

```text
DATABASE_URL
DIRECT_URL
AUTH_SECRET
AUTH_URL
OAuth Provider ID
OAuth Provider Secret
```

将来:

```text
SENTRY_DSN
GOOGLE_CALENDAR_CLIENT_ID
GOOGLE_CALENDAR_CLIENT_SECRET
THEME_PARK_API_KEY
AI_API_KEY
```

環境を分離する。

```text
Local      → Development
Preview    → Preview
Staging    → Staging
Production → Production
```

`.env.local`等のSecretをGitへCommitしない。

---

## 10. OAuth / Auth.js

利用するOAuth Providerを登録する。

環境ごとにRedirect URI / Callback URLを分離する。

```text
Development → localhost
Preview     → Vercel Preview URL
Staging     → Staging URL
Production  → 本番ドメイン
```

Production OAuth SecretをPreview / Developmentで使い回さない。

---

## 11. Vercel Project

GitHub RepositoryをVercelへ接続する。

```text
GitHub
 ↓
Vercel
 ↓
theme-park-scheduler
```

FrameworkはNext.js。

Runtimeは原則Node.js。

Edge Runtimeは必要性が明確な処理にのみ個別採用する。

---

## 12. Vercel Environment Variables

以下を環境ごとに登録する。

```text
DATABASE_URL
DIRECT_URL
AUTH_SECRET
AUTH_URL
OAuth Provider ID
OAuth Provider Secret
```

Production SecretをPreviewへ設定しない。

---

## 13. Preview Deploy

```text
feature/*
 ↓
Pull Request
 ↓
GitHub CI
 ↓
Vercel Preview
```

確認:

```text
[ ] Build成功
[ ] ページ表示
[ ] Login
[ ] DB接続
[ ] Schedule作成
[ ] Schedule保存
[ ] Schedule表示
```

問題があればStaging / Productionへ進まない。

---

## 14. GitHub Actions / CI

GeminiにCIを作成させる。

最低限:

```bash
pnpm install --frozen-lockfile
pnpm lint
pnpm typecheck
pnpm test
pnpm build
```

可能であればE2Eを追加する。

Pull RequestでCIを実行し、原則として失敗PRはmergeしない。

---

## 15. Staging

`develop`へmergeする。

```text
Pull Request
 ↓
CI
 ↓
develop
 ↓
Staging Deploy
```

Staging DBへ接続されていることを確認する。

Production DBへ接続されていた場合は、即停止して設定を修正する。

---

## 16. Prisma Migration

Development:

```bash
pnpm prisma migrate dev
```

Production:

```bash
pnpm prisma migrate deploy
```

Productionで`prisma migrate dev`は禁止。

MigrationはGit管理する。

DB変更はBackward Compatibleを原則とする。

---

## 17. Stagingテスト

最低限:

```text
[ ] Login / Logout
[ ] Schedule作成
[ ] Schedule編集
[ ] Schedule削除
[ ] ScheduleItem追加
[ ] 固定時間イベント
[ ] DPA
[ ] Priority Pass
[ ] 過去Schedule保護
[ ] バリデーション
[ ] エラー処理
[ ] Authorization
```

Authorization確認例:

```text
User A
 ↓
User BのSchedule
 ↓
アクセス拒否
```

---

## 18. Production公開前確認

```text
[ ] Production DB
[ ] Production Environment Variables
[ ] Production OAuth
[ ] Domain
[ ] HTTPS
[ ] Prisma Migration
[ ] Backup
[ ] Monitoring
[ ] Sentry
[ ] Rate Limit
[ ] CI
[ ] Rollback手順
```

---

## 19. Production Deploy

```text
develop
 ↓
Staging Test
 ↓
mainへMerge
 ↓
Vercel Production Deploy
```

Deploy後にSmoke Testを実行する。

---

## 20. Production Smoke Test

```text
[ ] トップページ
[ ] Login
[ ] Logout
[ ] Schedule一覧
[ ] Schedule作成
[ ] Schedule詳細
[ ] Schedule編集
[ ] アトラクション追加
[ ] 固定時間イベント追加
[ ] DPA追加
[ ] Priority Pass追加
[ ] Schedule保存
[ ] Authorization
```

---

## 21. 障害発生時

```text
障害発生
 ↓
影響範囲確認
 ↓
Vercel Log確認
 ↓
Sentry確認
 ↓
DB確認
 ↓
直前Deploy確認
 ↓
Rollback / Fix
 ↓
Smoke Test
```

DB Migrationを伴う場合は、ApplicationだけをRollbackしてよいか必ず確認する。

---

## 22. Rollback

VercelのDeployment単位で直前の正常版へ戻す。

DB変更がある場合は、

```text
Application
+
Database
```

の互換性を確認する。

---

## 23. 運用開始後

定期確認:

```text
Vercel
[ ] Error
[ ] Function使用量
[ ] Bandwidth

Neon
[ ] DB使用量
[ ] Connection
[ ] Storage

Sentry
[ ] Error
[ ] Error増加
[ ] 未処理Exception

GitHub
[ ] CI
[ ] Dependency Update
```

---

## 24. Secret管理

Geminiへ渡さないもの:

```text
AUTH_SECRET
OAuth Client Secret
DATABASE_URL
API Key
Production Credentials
```

Geminiへ共有するのは原則として、

```text
.env.example
変数名
用途
```

までとする。

例:

```env
DATABASE_URL=
AUTH_SECRET=
GOOGLE_CLIENT_ID=
GOOGLE_CLIENT_SECRET=
```

---

## 25. 実環境構築の完了条件

```text
[ ] GitHub Repository
[ ] Branch Strategy
[ ] Vercel Project
[ ] Development DB
[ ] Staging DB
[ ] Production DB
[ ] Environment Variables
[ ] OAuth
[ ] Domain
[ ] HTTPS
[ ] GitHub CI
[ ] Prisma Migration
[ ] Preview Deploy
[ ] Staging Deploy
[ ] Production Deploy
[ ] Smoke Test
[ ] Monitoring
[ ] Backup
[ ] Rollback手順確認
```

---

## 26. 作業順序

```text
STEP 1  GitHub準備
 ↓
STEP 2  Vercel Project準備
 ↓
STEP 3  Neon DB準備
 ↓
STEP 4  OAuth準備
 ↓
STEP 5  Gemini実装
 ↓
STEP 6  Local Test
 ↓
STEP 7  Preview Deploy
 ↓
STEP 8  Staging
 ↓
STEP 9  Production準備
 ↓
STEP 10 Production Deploy
 ↓
STEP 11 Smoke Test
 ↓
STEP 12 運用開始
```

---

## 27. 設計変更時のルール

本書は実環境構築手順であり、アプリケーション仕様を独自に変更する文書ではない。

機能変更:

```text
要件定義
 ↓
基本設計
 ↓
詳細設計
 ↓
実装仕様書
```

インフラ変更:

```text
インフラ・運用設計
 ↓
実装仕様書
 ↓
本書
```

仕様が不明な場合は推測して進めず、設計を更新してから実装する。
