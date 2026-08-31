# テーマパーク・スケジューラー 基本設計書

- 文書バージョン: **v2.0**
- 対応要件定義: **v2.0**
- ステータス: 本番サービス向け再設計
- 作成日: 2026-08-25
- 想定技術: Next.js / TypeScript / Auth.js / Prisma / PostgreSQL / Zod / shadcn/ui

## 1. 目的

要件定義v2.0を実装可能なアーキテクチャへ落とし込み、MVPとして実装しつつ本番サービス化でDB・Domainを作り直さないことを目的とする。

詳細な型、Prisma Schema全文、SQL、関数単位の仕様は詳細設計で定義する。

## 2. システムアーキテクチャ

```text
Browser
  ↓
Next.js / React / shadcn/ui
  ↓
Server Actions
  ↓
Service Layer
  ↓
Domain Layer
  ↓
Repository Layer
  ↓
Prisma
  ↓
PostgreSQL
```

### レイヤー責務

- UI: 入力・表示・UX Validation。DBやDomain Ruleを直接扱わない。
- Server Action: 認証、Zod入力検証、Service呼び出し、Result変換。
- Service: ユースケースと複数Repositoryの調整。
- Domain: 固定時間、営業時間、重複、AccessMethod、Snapshot等の業務ルール。
- Repository: PrismaによるDBアクセスを担当。

## 3. データ領域

```text
Master Data
 ├─ ThemePark
 ├─ ParkArea
 ├─ Facility
 ├─ Event
 ├─ EventTimeSlot
 ├─ AccessMethod
 ├─ ParkOperatingHour
 └─ DataSource

User Schedule
 ├─ Schedule
 └─ ScheduleItem

Live Data（将来）
 ├─ WaitTime
 ├─ Closure
 └─ TemporaryChange
```

**Master Dataの更新で保存済みScheduleを直接更新しない。**

## 4. Master Data

### ThemePark

```text
id
code
name
timezone
isActive
createdAt
updatedAt
```

初期例: `TOKYO_DISNEYLAND`, `TOKYO_DISNEYSEA`, `USJ`

### ParkArea

```text
id
themeParkId
name
sortOrder
isActive
```

### Facility

```text
id
themeParkId
parkAreaId
type
name
description
isActive
version
createdAt
updatedAt
```

type例: `ATTRACTION`, `RESTAURANT`, `SHOP`, `OTHER`

### Event

```text
id
themeParkId
name
type
description
isActive
version
createdAt
updatedAt
```

type例: `SHOW`, `PARADE`, `CHARACTER_GREETING`, `OTHER`

### EventTimeSlot

```text
id
eventId
startAt
endAt
isActive
version
```

Eventは論理的なイベント、EventTimeSlotは具体的な公演時間を表す。Schedule登録時は具体的なTimeSlotを選択する。

### AccessMethod

```text
id
themeParkId
code
name
description
isActive
version
```

初期候補:

```text
STANDBY
DPA
PRIORITY_PASS
EXPRESS_PASS
ENTRY_RECEPTION
PRIORITY_SEATING
MOBILE_ORDER
OTHER
```

DPAやPriority Pass等をコードへ直接ハードコードしない。

### ParkOperatingHour

```text
id
themeParkId
date
openAt
closeAt
version
```

日付単位で管理する。将来`FacilityOperatingHour`を追加する。

### DataSource

```text
id
type
name
url
createdAt
updatedAt
```

type:

```text
MANUAL
OFFICIAL_API
OFFICIAL_SITE
PARTNER_API
OTHER
```

DataSourceは「情報の出典」、Versionは「情報の版」を表す。将来的に`fetchedAt`, `publishedAt`, `metadata`を追加可能とする。

## 5. Master Version

Master Dataは将来的な変更履歴を保持できる設計とする。

```text
Event
 ├─ version 1
 └─ version 2
```

ただしMVPで全Master Dataの完全なVersion管理は必須としない。Schedule側のSnapshotによってユーザーの計画を保護する。

## 6. Schedule

```text
id
userId
themeParkId
visitDate
title
status
timezone
createdAt
updatedAt
```

status:

```text
DRAFT
PLANNED
COMPLETED
ARCHIVED
```

Scheduleは1テーマパーク・1来園日を原則とする。

## 7. ScheduleItem

概念:

```text
id
scheduleId
type
masterId
masterType
eventTimeSlotId
titleSnapshot
descriptionSnapshot
startAt
endAt
timeMode
accessMethodId
accessMethodSnapshot
status
sortOrder
memo
createdAt
updatedAt
```

type:

```text
ATTRACTION
SHOW
PARADE
CHARACTER_GREETING
MEAL
RESTAURANT
SHOP
REST
OTHER
```

timeMode:

```text
FIXED
WINDOW
FLEXIBLE
```

- FIXED: 時刻変更不可。主にEventTimeSlot。
- WINDOW: 指定時間帯内で利用。DPA等を想定。
- FLEXIBLE: ユーザーが時間を設定。Meal/Rest等。

## 8. Snapshot

ScheduleItem作成時にユーザーへ表示する重要情報をSnapshot保存する。

例:

```text
masterId: facility_001
titleSnapshot: 美女と野獣
accessMethodSnapshot: DPA
startAt: 10:00
endAt: 11:00
```

Masterが変更されてもSnapshotはユーザー操作なしに変更しない。一方、Master IDは可能な限り保持し、将来差分検知できるようにする。

### 保護ルール

1. Master更新でScheduleItemを自動更新しない。
2. Snapshotを勝手に更新・削除しない。
3. Master IDを保持する。
4. 将来、MasterとSnapshotの差異を検知可能とする。

## 9. Live Data

将来のリアルタイム情報:

```text
WaitTime
Closure
TemporaryChange
```

Live DataはScheduleを書き換えず、画面上で最新情報として表示する。

## 10. 当日モード

優先表示:

1. 現在時刻
2. 次の予定
3. Fixed Time
4. AccessMethod
5. Live Data
6. メモ

将来、休止・待ち時間・移動時間を表示する。

## 11. ER概要

```text
User
 └─< Schedule
      ├─ ThemePark
      └─< ScheduleItem
           ├─ Facility
           ├─ Event
           ├─ EventTimeSlot
           └─ AccessMethod

ThemePark
 ├─< ParkArea
 ├─< Facility
 ├─< Event
 ├─< AccessMethod
 └─< ParkOperatingHour

Event
 └─< EventTimeSlot
```

## 12. 認証・認可

Auth.jsを使用する。

全Server Actionで:

```text
session exists
  ↓
userId取得
  ↓
resource ownership check
  ↓
Service
```

Scheduleは`Schedule.userId === session.user.id`をServer側で確認する。他ユーザーのリソースをID指定だけで操作できる実装は禁止。

## 13. Validation

3段階とする。

```text
Client Validation
  ↓
Zod Validation
  ↓
Domain Validation
  ↓
DB Constraint
```

Domainで検証する主な内容:

- 所有権
- ThemePark整合性
- EventTimeSlot整合性
- Fixed Time変更禁止
- `startAt < endAt`
- 営業時間
- TimeWindow
- 時間重複
- AccessMethod整合性
- Master Data存在確認

重複判定:

```text
A.start < B.end
AND
B.start < A.end
```

Fixed Timeとの重複は保存不可。通常予定同士は原則Warningとする。

## 14. Server Actions

### Schedule

```text
createSchedule()
getSchedules()
getSchedule()
updateSchedule()
deleteSchedule()
```

### ScheduleItem

```text
createScheduleItem()
updateScheduleItem()
deleteScheduleItem()
reorderScheduleItems()
```

### Master Data（Admin）

```text
createThemePark()
updateThemePark()
createFacility()
updateFacility()
createEvent()
updateEvent()
createEventTimeSlot()
updateEventTimeSlot()
createAccessMethod()
updateAccessMethod()
createParkOperatingHour()
updateParkOperatingHour()
```

詳細なInput/Outputは詳細設計で定義する。

## 15. Server Actionフロー

```text
Request
 ↓
Auth Check
 ↓
Zod Parse
 ↓
Service
 ↓
Authorization
 ↓
Domain Validation
 ↓
Transaction
 ↓
Repository
 ↓
Result
 ↓
UI
```

複数Entityを更新する処理はTransactionを利用する。

## 16. 画面構成

```text
/
├─ /login
├─ /schedules
├─ /schedules/new
├─ /schedules/[id]
└─ /schedules/[id]/edit
```

### Schedule一覧

表示:

- Title
- ThemePark
- VisitDate
- Status
- UpdatedAt

操作:

- 詳細
- 編集
- 削除
- 新規作成

### Schedule作成

```text
ThemePark
VisitDate
Title
```

### Schedule編集

```text
Header
 ├─ ThemePark
 ├─ VisitDate
 └─ Save

Timeline
 ├─ ScheduleItem
 ├─ ScheduleItem
 └─ ScheduleItem

Add Button
```

Mobileでは縦型Timelineを基本とする。

### ScheduleItem追加

Attraction / Show / Parade / Meal / Restaurant / Rest / Shop / Otherを選択。

Attraction:

```text
Facility
AccessMethod
Time
Duration
Memo
```

Event:

```text
Event
EventTimeSlot
Memo
```

Fixed Timeは時刻編集不可。

## 17. DPA / Priority Pass UI

例:

```text
施設: 美女と野獣
利用方式: DPA
利用時間: 10:00 - 11:00
メモ: ...
```

AccessMethodはMaster Dataから取得する。

MVPでは購入・取得を行わず、利用予定を管理する。

## 18. 状態遷移

### Schedule

```text
DRAFT
  │ Plan
  ↓
PLANNED
  │ Visit Complete
  ↓
COMPLETED
  │ Archive
  ↓
ARCHIVED
```

### ScheduleItem

```text
PLANNED
 ├─ Start → IN_PROGRESS
 ├─ Complete → COMPLETED
 ├─ Skip → SKIPPED
 └─ Cancel → CANCELLED
```

当日機能実装時に有効化する。

## 19. エラー設計

分類:

```text
AUTHENTICATION_ERROR
AUTHORIZATION_ERROR
VALIDATION_ERROR
NOT_FOUND_ERROR
CONFLICT_ERROR
BUSINESS_RULE_ERROR
DATABASE_ERROR
EXTERNAL_SERVICE_ERROR
INTERNAL_ERROR
```

内部例外をそのままUIへ返さない。

例:

```text
Internal:
Database connection failed

UI:
処理に失敗しました。時間をおいて再度お試しください。
```

## 20. Logging

ログへ出力しない:

- Password
- OAuth Token
- Session Token
- 不要な個人情報
- Secret

候補:

```text
requestId
userId（必要最小限）
action
resourceId
errorCode
timestamp
```

## 21. 外部API境界

```text
External API
  ↓
Adapter
  ↓
Normalizer
  ↓
Master Data Service
  ↓
DB
```

Domainが外部API SDKへ直接依存しない。

MVPでは外部APIを必須とせず、管理画面からのMaster登録を基本とする。

## 22. Google Calendar境界

将来:

```text
ScheduleItem
  ↓
CalendarMapper
  ↓
Google Calendar Adapter
  ↓
Google Calendar
```

MVPでは未実装。

## 23. AI境界

将来:

```text
User Requirements
  ↓
AI Adapter
  ↓
Schedule Proposal
  ↓
Domain Validation
  ↓
User Confirmation
  ↓
ScheduleService
```

AIからDBへ直接書き込まない。

## 24. 将来API化

MVP:

```text
Web → Server Actions → Service
```

将来:

```text
Web ─┐
Native App ─┤
AI ─────────┤→ API / Service → Domain → Repository → DB
Calendar ───┘
```

Service / Domainを共通利用する。

## 25. セキュリティ

- Auth.js認証
- Server Actionごとの認証確認
- Resource Ownership Check
- Zod Validation
- Secretは環境変数
- Admin Roleによる管理画面保護
- 公開・認証機能へのRate Limitを将来導入

## 26. MVP範囲

### 実装

- 認証
- ThemePark
- VisitDate
- Schedule
- ScheduleItem
- Attraction
- Event
- EventTimeSlot
- Meal
- Rest
- AccessMethod
- DPA / Priority Pass
- OperatingHour
- Snapshot
- 基本Validation
- Schedule CRUD
- Admin Master Data
- Mobile UI

### 将来

- Live Data
- Wait Time
- Closure
- 移動時間
- 自動再計算
- Google Calendar
- Group Sharing
- AI
- Native App
- Offline
- External API自動取得

## 27. 設計上の重要判断

1. ScheduleはMaster Dataそのものではなく、ユーザーの計画。
2. Master Data更新でScheduleを自動変更しない。
3. ScheduleItemはMaster ID + Snapshotを持つ。
4. Live DataはScheduleを書き換えない。
5. DPA / Priority PassはAccessMethodとして抽象化する。
6. Fixed / Window / Flexibleを分離する。
7. Server Actionは薄くし、Use CaseをServiceへ集約する。
8. PrismaをRepository Layerへ閉じ込める。
9. 外部APIはAdapter経由で利用する。
10. AIはDomain Validationを通過したProposalだけを反映する。

## 28. 詳細設計への引き継ぎ

詳細設計では以下を完全に定義する。

### DB
- Prisma Schema
- 全カラム
- Data Type
- Nullable
- Default
- Unique
- Index
- Foreign Key
- Cascade
- Enum

### Application
- Server Action Input/Output
- Zod Schema
- Service
- Repository
- Transaction境界

### Domain
- 重複判定
- Fixed Time判定
- Window判定
- Operating Hour判定
- Snapshot生成
- Master/Snapshot差分判定

### UI
- Component Tree
- Form
- Modal
- Timeline
- Loading
- Empty
- Error
- Responsive

### Test
- Unit
- Integration
- Server Action
- E2E

## 29. Gemini実装ルール

1. 要件定義v2.0を最上位仕様とする。
2. 本基本設計v2.0をアーキテクチャ仕様とする。
3. 詳細設計v2.0を実装仕様とする。
4. 仕様にない機能を勝手に追加しない。
5. UIからPrismaを直接呼ばない。
6. Server Actionへ複雑なDomain Logicを書かない。
7. Service Layerを利用する。
8. PrismaをRepository Layerに閉じ込める。
9. Client Validationだけに依存しない。
10. Schedule所有権をServer側で必ず検証する。
11. Master Data変更でScheduleを自動変更しない。
12. Snapshotを勝手に更新・削除しない。
13. AIや外部APIからDBへ直接書き込まない。
14. 既存テストを壊す変更を行わない。
15. 実装前に関連設計書を確認する。

## 30. 設計書の依存関係

```text
01_requirements_v2.md
        ↓
02_basic_design_v2.md
        ↓
03_detailed_design_v2.md
        ↓
04_implementation_spec_v2.md
        ↓
Coding
        ↓
Testing
```

上位仕様と下位仕様に矛盾が発生した場合、下位設計を勝手に変更せず上位仕様をレビューする。

## 31. 次工程

この基本設計v2.0を基準に、次は**詳細設計v2.0**を作成する。

詳細設計では、Prisma Schema、ER図、TypeScript型、Zod Schema、Server Actions、Service、Repository、Validation、Error Code、画面Component、状態遷移、Test Caseまで実装可能な粒度へ落とし込む。
