# テーマパーク・スケジューラー インフラ・運用設計書

- Version: 1.0
- Status: 本番サービス向け
- Hosting: Vercel
- Database: PostgreSQL（Neonを第一候補）
- Repository: GitHub
- Framework: Next.js App Router
- Authentication: Auth.js
- ORM: Prisma
- 作成日: 2026-08-27

## 1. 目的

本書は、本番サービスとして運用するためのインフラ構成、環境分離、CI/CD、DB運用、セキュリティ、監視、バックアップ、障害対応、リリース手順を定義する。

アプリケーションの要件・基本設計・詳細設計を補完する独立した設計書とする。

## 2. 採用構成

```text
Internet
   │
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
PostgreSQL（Neon）

GitHub ── CI/CD ──→ Vercel

将来:
Google Calendar / テーマパーク公式データ / AI
```

### 方針

- WebホスティングはVercel。
- Next.jsはApp Router。
- Server-side処理はVercel Functionsを基本とする。
- Edge Runtimeは必要な処理だけ個別採用する。
- DBはPostgreSQL。
- DB ProviderはNeonを第一候補とする。
- UIからDBへ直接アクセスしない。
- PrismaはRepository層に限定する。

CloudFront + Lambda@Edge/ECS等は初期構成には採用しない。

## 3. 環境

```text
Development → Staging → Production
```

### Development

ローカル開発・Unit Test・Integration Test用。本番データは禁止。

### Staging

PR確認、E2E、本番前確認用。本番DB・本番Secretを使用しない。

### Production

一般ユーザー向け。本番DBと本番Secretを専用化する。

## 4. Git / Deploy

```text
feature/*
   ↓
Pull Request
   ↓
CI + Vercel Preview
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

Branch:

- `main`: Production
- `develop`: Staging
- `feature/*`: 開発
- `fix/*`: 修正

PRでは原則以下を実行する。

```bash
pnpm install --frozen-lockfile
pnpm lint
pnpm typecheck
pnpm test
pnpm build
```

## 5. DB Migration

Prisma Migrateを使用する。

開発:

```bash
pnpm prisma migrate dev
```

Production:

```bash
pnpm prisma migrate deploy
```

Productionで`migrate dev`は禁止。

MigrationはGit管理する。

破壊的変更は以下のような段階的Migrationを原則とする。

```text
新Column追加
 ↓
アプリ対応
 ↓
データ移行
 ↓
旧Column停止
 ↓
後日削除
```

## 6. DB Backup / Restore

Production DBはProviderの自動バックアップ機能を利用する。

最重要データ:

- User
- Schedule
- ScheduleItem

「バックアップが存在する」だけでなく、定期的に復元可能性を確認する。

## 7. 過去スケジュール保護

ScheduleItemにはMaster DataのSnapshotを保持する。

Master変更後も既存ScheduleItemを自動更新しない。

保護対象:

- `titleSnapshot`
- `descriptionSnapshot`
- `accessMethodSnapshot`
- `startAt`
- `endAt`

Master Dataの非公開化は原則論理削除とし、既存Scheduleは表示可能とする。

## 8. Secret管理

SecretはVercel / GitHubのEnvironment Variables等で管理する。

Gitへ以下をコミットしない。

```text
.env
.env.local
.env.production
OAuth Secret
Database Password
Auth Secret
API Key
```

主要変数:

```text
DATABASE_URL
DIRECT_URL
AUTH_SECRET
AUTH_URL
OAUTH_CLIENT_ID
OAUTH_CLIENT_SECRET
```

将来:

```text
GOOGLE_CALENDAR_CLIENT_ID
GOOGLE_CALENDAR_CLIENT_SECRET
THEME_PARK_API_KEY
AI_API_KEY
```

Development / Preview / ProductionでSecretを分離する。

## 9. Authentication / Authorization

Auth.jsを使用。

Server側で認証状態を確認し、Schedule操作では必ず所有者を検証する。

```text
Authentication
 ↓
User ID
 ↓
Schedule.userId
 ↓
許可 / 拒否
```

Client側だけで認可してはならない。

## 10. Security

必須:

- HTTPS
- Secure Cookie
- HttpOnly Cookie
- SameSite Cookie
- Server-side Authorization
- Zod Validation
- XSS対策
- SQL Injection対策
- Secret管理
- CSRF対策

Client ValidationはUX目的とし、Server Actionでも必ずZod Validationする。

ユーザーへ以下を返さない。

- Stack Trace
- SQL
- DB接続情報
- Secret
- 内部ファイルパス

## 11. Rate Limit

本番公開後、以下を優先してRate Limit対象とする。

- Login関連
- Schedule作成
- ScheduleItem追加
- 外部API呼び出し
- 公開API

初期はアプリ構成に適した方式で実装し、負荷増大時にRedis等を検討する。

## 12. Logging

個人情報・Secretをログへ出力しない。

許可:

```text
request ID
user ID（必要最小限）
action
error code
execution time
environment
```

禁止:

```text
OAuth token
password
session secret
DB password
```

## 13. Error Monitoring

本番エラー監視にはSentryを第一候補とする。

監視対象:

- Server Error
- Server Action Error
- Unhandled Exception
- Database Error
- External API Error

Request IDとError Codeから追跡できるようにする。

## 14. Performance

- N+1 Queryを避ける。
- 必要なデータのみ取得する。
- 適切なDB Indexを設定する。
- Master Dataは必要に応じてCacheする。
- Schedule / ScheduleItemはユーザー単位のデータであるため、Cacheによる情報漏洩を防止する。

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

## 15. Timezone

ThemeParkごとにTimezoneを保持する。

ScheduleにもTimezoneを保存する。

DBのDateTimeはUTCを基本とし、表示時にThemePark/ScheduleのTimezoneへ変換する。

例:

```text
Asia/Tokyo
```

## 16. Domain / DNS

本番は独自ドメインを利用する。

```text
example.com
www.example.com
```

Vercelへ接続する。

DNSはCloudflare等を利用可能とする。CloudFrontを採用しなくてもCloudflare DNSは利用できる。

## 17. 外部サービス

将来:

```text
Google Calendar
テーマパーク公式データ
AI
```

外部APIはAdapterを介して利用する。

```text
Service
 ↓
Adapter Interface
 ↓
Provider Adapter
```

Provider変更でDomain層を変更しない。

## 18. テーマパークMaster Data運用

対象:

- ThemePark
- ParkArea
- Facility
- Event
- EventTimeSlot
- AccessMethod
- ParkOperatingHour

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

外部データを無条件に上書きしない。

## 19. DPA / Priority Pass

AccessMethodとして管理する。

例:

```text
STANDBY
DPA
PRIORITY_PASS
```

制度変更に備え、ScheduleItemにはAccessMethodのSnapshotを保存する。

購入・取得処理そのものは初期実装しない。

## 20. 障害対応

重大度:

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
Monitoring / Log確認
 ↓
Vercel Deployment確認
 ↓
DB確認
 ↓
Rollback / Fix
 ↓
復旧
 ↓
原因・再発防止記録
```

## 21. Rollback

VercelのDeployment単位で直前の正常Deploymentへ戻せる構成とする。

DB Migrationを伴う変更はApplication Rollbackだけでは復旧できない場合があるため、Backward CompatibleなMigrationを原則とする。

## 22. Release手順

```text
1. feature開発
2. Unit Test
3. Pull Request
4. CI
5. Preview確認
6. developへmerge
7. Staging確認
8. mainへmerge
9. Production Deploy
10. Smoke Test
11. Monitoring確認
```

Smoke Test:

```text
トップページ
Login
Schedule一覧
Schedule作成
Schedule詳細
ScheduleItem追加
Schedule保存
Logout
```

## 23. Cost Management

初期はServerless / Managed Service中心とする。

主要コスト:

```text
Vercel
PostgreSQL
Domain
Monitoring
External API
```

ユーザー数・DB使用量・Function実行量・Bandwidth・外部API利用量を定期的に確認する。

## 24. Scaling

初期:

```text
Vercel + Managed PostgreSQL
```

ユーザー増加時:

```text
Connection Pool
Cache
Rate Limit
Background Job
Queue
```

大規模化した場合のみAWS等への移行を再評価する。

## 25. Native App拡張

ネイティブアプリ追加時はAPI層を追加する。

```text
Web ─┐
     ├→ API → Application Service → Repository
App ─┘
```

WebのServer ActionsをNative Appから直接利用する設計にはしない。

## 26. Google Calendar拡張

```text
Schedule
 ↓
Calendar Service
 ↓
Google Calendar Adapter
 ↓
Google Calendar API
```

OAuth TokenはServer側で管理し、不要なCalendar情報を保存しない。

## 27. 本番公開前チェック

```text
[ ] Vercel Production
[ ] Vercel Preview
[ ] Staging
[ ] Production DB
[ ] Staging DB
[ ] Environment Variables分離
[ ] GitHub連携
[ ] CI
[ ] Production Deploy
[ ] DB Migration
[ ] Backup
[ ] Restore手順
[ ] Domain
[ ] HTTPS
[ ] Auth
[ ] Authorization
[ ] Error Monitoring
[ ] Logging
[ ] Rate Limit
[ ] Rollback
[ ] Smoke Test
[ ] 障害対応手順
```

## 28. 最終構成

```text
                         User
                           │ HTTPS
                           ▼
                    ┌──────────────┐
                    │    Vercel    │
                    │              │
                    │ Next.js      │
                    │ App Router   │
                    │ Server Action│
                    │ Functions    │
                    │ CDN          │
                    └──────┬───────┘
                           │
                         Prisma
                           │
                           ▼
                    ┌──────────────┐
                    │     Neon     │
                    │  PostgreSQL  │
                    └──────────────┘

GitHub ── CI / PR ──→ Vercel

Sentry ── Error / Performance Monitoring

Future:
Google Calendar / Theme Park Data / AI
```

## 29. 設計変更ルール

以下の場合は本設計を再評価する。

- ユーザー数が大幅増加
- DB負荷増大
- Vercelコスト増大
- 外部API利用量増大
- 高可用性要件追加
- Native App追加
- Google Calendar連携追加
- AI機能追加
- テーマパーク情報の自動同期追加
- 法務・個人情報要件追加

変更時は以下の順で影響確認する。

```text
要件定義
 ↓
基本設計
 ↓
詳細設計
 ↓
インフラ・運用設計
 ↓
実装仕様
```

## 30. 次工程

```text
要件定義 v2.0
 ↓
基本設計 v2.0
 ↓
詳細設計 v2.0
 ↓
インフラ・運用設計 v1.0
 ↓
実装仕様書 v2.0
 ↓
Gemini実装
```

インフラに関する本番実装基準は本書を参照する。
