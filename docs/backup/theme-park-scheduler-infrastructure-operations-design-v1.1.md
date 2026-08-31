# テーマパーク・スケジューラー インフラ・運用設計書

- Version: **1.1**
- Status: **本番サービス向け・実装前確定案**
- Web Hosting: **Vercel**
- Database: **PostgreSQL / Neon**
- Repository: **GitHub**
- Framework: **Next.js App Router**
- Authentication: **Auth.js**
- ORM: **Prisma**
- Package Manager: **pnpm**
- Primary Timezone: **Asia/Tokyo**
- 作成日: 2026-08-27

---

## 1. 目的

本書は、本番サービスとして運用するためのインフラ構成、環境分離、CI/CD、DB運用、認証、Secrets、監視、バックアップ、障害対応、リリース手順を定義する。

要件定義・基本設計・詳細設計を補完する独立した設計書とし、実装時のインフラ上の判断基準とする。

## 2. 変更履歴

| Version | 内容 |
|---|---|
| 1.0 | Vercel + PostgreSQLを中心としたインフラ・運用方針を定義 |
| **1.1** | Vercel / Neon / GitHub / Auth.js / CI/CD / Environment Variables / Domain / Migration / Monitoring等を実装可能な粒度まで具体化 |

## 3. 採用アーキテクチャ

```text
Internet
   │ HTTPS
   ▼
Vercel
 ├─ Next.js App Router
 ├─ Server Actions
 ├─ Route Handlers
 ├─ Vercel Functions
 └─ CDN
   │
 Prisma
   │
   ▼
Neon PostgreSQL

GitHub
  ├─ Pull Request → CI → Vercel Preview
  ├─ develop → Staging
  └─ main → Production

Monitoring → Sentry（第一候補）

Future → Google Calendar / Theme Park Data / AI
```

Vercelを採用し、CloudFront + Lambda@Edge/ECS等は初期構成には採用しない。

## 4. Vercel Project / Runtime

Project名は原則 `theme-park-scheduler` とする。

RuntimeはVercel Functions / Node.js Runtimeを基本とする。

**Edge Runtimeは標準採用しない。** Edgeが明確に有効な処理のみ個別採用する。

理由:

- Prisma / PostgreSQLとの互換性を優先
- Node.jsライブラリ互換性を確保
- Edge固有制約を不要に増やさない

## 5. 環境構成

```text
Local Development
      ↓
Vercel Preview
      ↓
Staging
      ↓
Production
```

- Development: ローカル開発。Development DBのみ。
- Preview: PRごとの動作確認。非本番DBのみ。
- Staging: リリース候補確認。Staging DBのみ。
- Production: 一般ユーザー向け。Production DBのみ。

Production DBをDevelopment / Preview / Stagingから使用してはならない。

## 6. Git Branch / Deploy

```text
feature/* / fix/*
        ↓
Pull Request
        ├─ GitHub CI
        └─ Vercel Preview
        ↓
develop
        ↓
Staging
        ↓
確認
        ↓
main
        ↓
Production
```

- `main`: Production
- `develop`: Staging
- `feature/*`: 開発
- `fix/*`: 修正

## 7. GitHub CI

Pull Requestで最低限以下を実行する。

```bash
pnpm install --frozen-lockfile
pnpm lint
pnpm typecheck
pnpm test
pnpm build
```

可能であればE2EもCIに含める。

CI失敗PRは原則mergeしない。

## 8. Environment Variables

環境ごとにSecretを分離する。

主要変数:

```text
DATABASE_URL
DIRECT_URL
AUTH_SECRET
AUTH_URL
```

OAuth Provider:

```text
AUTH_<PROVIDER>_ID
AUTH_<PROVIDER>_SECRET
```

将来:

```text
GOOGLE_CALENDAR_CLIENT_ID
GOOGLE_CALENDAR_CLIENT_SECRET
SENTRY_DSN
THEME_PARK_API_KEY
AI_API_KEY
```

対応:

```text
Local      → Development
Preview    → Preview
Staging    → Staging
Production → Production
```

同一Secretを全環境で使い回さない。

## 9. Database

PostgreSQLを使用し、ProviderはNeonを第一候補とする。

最低3系統:

```text
Development DB
Staging DB
Production DB
```

アプリからのアクセス:

```text
Server Action / Route Handler
        ↓
Service
        ↓
Repository
        ↓
Prisma
        ↓
PostgreSQL
```

Client ComponentからDBへ直接アクセスしない。

## 10. Prisma

PrismaはRepository層で利用する。

```text
Server Action
   ↓
Service
   ↓
Repository
   ↓
Prisma
```

Service / Repository以外からPrisma Clientを直接呼び出さない。

## 11. Prisma Migration

Development:

```bash
pnpm prisma migrate dev
```

Production:

```bash
pnpm prisma migrate deploy
```

Productionで `migrate dev` を実行してはならない。

MigrationはGit管理する。

Productionへの反映:

```text
PR
 ↓
CI
 ↓
Staging Migration
 ↓
Staging Test
 ↓
Production Deploy
 ↓
Production Migration
```

Backward Compatibleな変更を原則とする。

## 12. DB Schema変更

破壊的変更を一度のDeployで行わない。

```text
新Column追加
 ↓
新旧Application対応
 ↓
データ移行
 ↓
旧Column利用停止
 ↓
後日削除
```

## 13. 過去スケジュール保護

Master Data変更によって既存Scheduleが変化しないようにする。

ScheduleItemにはSnapshotを保存する。

例:

```text
titleSnapshot
descriptionSnapshot
accessMethodSnapshot
startAt
endAt
```

Master Dataの変更・非公開化で既存ScheduleItemを自動更新しない。

Master Dataの非公開化は原則論理削除とする。

## 14. Authentication / Authorization

Auth.jsを使用する。

Server側でSessionを検証する。

Authorization:

```text
Session
 ↓
userId
 ↓
Schedule.userId
 ↓
許可 / 拒否
```

Client側だけでAuthorizationを判断してはならない。

## 15. OAuth環境分離

OAuth Provider設定を環境ごとに分離する。

```text
Development → localhost
Preview     → Vercel Preview URL
Staging     → Staging URL
Production  → 本番独自ドメイン
```

Redirect URI / Callback URLをProvider側へ登録する。

Production SecretをPreviewへ設定しない。

## 16. Domain / DNS / HTTPS

Productionは独自ドメインを利用する。

```text
https://<production-domain>
```

Vercelへ接続する。

`www`を利用する場合はCanonical Domainを1つに決定し、もう一方からリダイレクトする。

DNSはCloudflare等を利用可能とする。

ProductionはHTTPSのみとする。

## 17. Security

必須:

- HTTPS
- Server-side Authorization
- Zod Validation
- XSS対策
- SQL Injection対策
- CSRF対策
- Secret管理
- Secure Cookie
- HttpOnly Cookie
- SameSite Cookie

エラーResponseに以下を含めない。

```text
Stack Trace
SQL
Secret
DB接続情報
内部ファイルパス
```

## 18. Rate Limit

優先対象:

- Login関連
- Schedule作成
- ScheduleItem追加
- 公開API
- 外部API呼び出し

初期はアプリケーション側で必要最小限を実装する。

高トラフィック化時はRedis等の共有Rate Limit基盤を検討する。

## 19. Logging

ログには障害調査に必要な最小限の情報のみ記録する。

記録候補:

```text
requestId
userId（必要最小限）
action
errorCode
executionTime
environment
```

記録禁止:

```text
password
OAuth token
session secret
API secret
DB password
```

## 20. Error Monitoring

Sentryを第一候補とする。

監視対象:

- Server Error
- Server Action Error
- Unhandled Exception
- Database Error
- External API Error

Request ID / Error Codeからログと紐付けられるようにする。

## 21. Performance

- N+1 Queryを避ける
- 必要なColumnのみ取得する
- Paginationを必要な一覧に適用する
- DB Indexを適切に設定する
- Master Dataは必要に応じてCacheする
- ユーザー単位データのCacheによる情報漏洩を防止する

主要Index:

```text
Schedule.userId
Schedule.visitDate
ScheduleItem.scheduleId
ScheduleItem.startAt
Facility.themeParkId
Event.themeParkId
EventTimeSlot.eventId
```

## 22. Timezone

ThemeParkにTimezoneを保持し、ScheduleにもTimezoneを保存する。

DBのDateTimeはUTCを基本とする。

表示時にThemePark / ScheduleのTimezoneへ変換する。

日本のテーマパーク:

```text
Asia/Tokyo
```

## 23. Theme Park Master Data

管理対象:

```text
ThemePark
ParkArea
Facility
Event
EventTimeSlot
AccessMethod
ParkOperatingHour
```

初期:

```text
Admin
 ↓
管理画面
 ↓
Master Data
```

将来:

```text
Official Data
 ↓
Data Sync
 ↓
Validation
 ↓
Master DB
```

外部データを無条件で上書きしない。

## 24. DPA / Priority Pass

AccessMethodとして管理する。

```text
STANDBY
DPA
PRIORITY_PASS
```

制度変更に備えてScheduleItemへSnapshotを保存する。

初期サービスでは購入・取得処理そのものは実装しない。

## 25. Backup / Restore

Production DBはProviderのバックアップ機能を利用する。

重要データ:

```text
User
Schedule
ScheduleItem
```

バックアップだけでなく、復元可能性を定期確認する。

バックアップ保持期間・Point-in-Time Recovery等の詳細は、採用するNeonプランの確定時に最終決定する。

## 26. 障害対応

### Critical

- サイト全体利用不能
- DB接続不能
- ログイン不能

### High

- Schedule保存不能
- Schedule表示不能

### Medium

- 一部Master Data取得不能
- 外部API障害

### Low

- UI表示不具合
- 補助機能障害

基本フロー:

```text
検知
 ↓
影響範囲確認
 ↓
Sentry / Vercel Log確認
 ↓
Deployment確認
 ↓
DB確認
 ↓
Rollback / Fix
 ↓
復旧
 ↓
原因記録
 ↓
再発防止
```

## 27. Rollback

Vercel Deployment単位で直前の正常Deploymentへ戻せる構成とする。

DB Migrationを伴う変更ではApplicationだけをRollbackしてはならない場合がある。

そのためDB変更はBackward Compatibleを原則とする。

## 28. Production Release

```text
1. feature開発
2. Local Test
3. Pull Request
4. CI
5. Vercel Preview
6. Review
7. develop merge
8. Staging Test
9. Production Release確認
10. main merge
11. Production Deploy
12. Smoke Test
13. Monitoring確認
```

## 29. Production Smoke Test

最低限:

```text
[ ] トップページ
[ ] ログイン
[ ] ログアウト
[ ] スケジュール一覧
[ ] スケジュール作成
[ ] スケジュール詳細
[ ] アトラクション追加
[ ] 固定時間イベント追加
[ ] DPA追加
[ ] Priority Pass追加
[ ] スケジュール保存
[ ] スケジュール編集
```

## 30. Cost Management

主要コスト:

```text
Vercel
Neon
Domain
Monitoring
External API
```

監視対象:

- Function実行量
- DB使用量
- Bandwidth
- Storage
- 外部API利用量

ユーザー数増加時に月次コストを再評価する。

## 31. Scaling

初期:

```text
Vercel + Neon PostgreSQL
```

ユーザー増加時:

```text
DB Connection Pool
Cache
Rate Limit
Background Job
Queue
```

さらに大規模化した場合のみAWS等への移行を再評価する。

## 32. Native App拡張

Native App追加時:

```text
Web ─┐
     ├→ API → Application Service → Repository
App ─┘
```

Web用Server ActionsをNative Appから直接利用しない。

## 33. Google Calendar拡張

```text
Schedule
 ↓
Calendar Service
 ↓
Google Calendar Adapter
 ↓
Google Calendar API
```

OAuth TokenはServer側で管理する。

必要以上のCalendar情報をDBへ保存しない。

## 34. 本番公開前チェック

```text
Infrastructure
[ ] Vercel Project
[ ] Production
[ ] Preview
[ ] Staging
[ ] Production DB
[ ] Staging DB
[ ] Development DB
[ ] Domain
[ ] HTTPS

Secrets
[ ] Environment Variables
[ ] OAuth Secret分離
[ ] DB URL分離
[ ] Auth Secret分離

CI/CD
[ ] GitHub連携
[ ] PR CI
[ ] Preview Deploy
[ ] Staging Deploy
[ ] Production Deploy
[ ] Build成功

DB
[ ] Prisma Migration
[ ] Backup
[ ] Restore手順
[ ] Index
[ ] Connection設定

Security
[ ] Authentication
[ ] Authorization
[ ] Zod Validation
[ ] Rate Limit
[ ] Secret非公開
[ ] 本番Error非表示

Monitoring
[ ] Logging
[ ] Error Monitoring
[ ] Deployment確認

Release
[ ] Smoke Test
[ ] Rollback手順
[ ] 障害対応手順
```

## 35. 実装時のインフラ制約

Geminiによる実装では以下を禁止する。

### DB

- Client ComponentからPrismaを呼び出さない
- ClientからDBへ直接接続しない
- Productionで`prisma migrate dev`を実行しない
- Production DBをDevelopment / Stagingで使用しない

### Secret

- Secretをコードへハードコードしない
- SecretをGitへCommitしない
- Client ComponentへServer Secretを渡さない

### Runtime

- Edge Runtimeを全体へ適用しない
- Prisma / Node.js依存処理はNode.js Runtimeを使用する

### Authentication

- ClientだけでAuthorizationを判断しない
- Scheduleの所有者チェックをServer側で必ず行う

### Logging

- Token / Password / Secretをログへ出力しない

## 36. Definition of Done

```text
[ ] Vercel構成確定
[ ] DB構成確定
[ ] 環境分離確定
[ ] Environment Variables確定
[ ] Git Branch確定
[ ] CI/CD確定
[ ] Migration方針確定
[ ] OAuth環境分離確定
[ ] Domain方針確定
[ ] Backup方針確定
[ ] Monitoring方針確定
[ ] Rollback方針確定
[ ] Security方針確定
[ ] Smoke Test確定
```

## 37. 実環境構築時の順序

設計完了後、実際の環境構築では以下を行う。

```text
1. GitHub Repository作成 / 接続
2. Vercel Project作成
3. Neon Development DB作成
4. Neon Staging DB作成
5. Neon Production DB作成
6. Vercel Environment Variables設定
7. OAuth Provider設定
8. Domain設定
9. GitHub Actions設定
10. Prisma Migration
11. Preview Deploy
12. Staging Deploy
13. Production Deploy
14. Smoke Test
15. Monitoring確認
```

## 38. 設計体系

```text
01 要件定義 v2.0
        ↓
02 基本設計 v2.0
        ↓
03 詳細設計 v2.0
        ↓
04 インフラ・運用設計 v1.1
        ↓
05 実装仕様書 v2.1
        ↓
06 Geminiによる実装
        ↓
07 実環境構築
        ↓
08 Staging
        ↓
09 Production
```

インフラ・運用に関する実装判断は本書を基準とする。
