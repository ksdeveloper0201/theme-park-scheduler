# テーマパーク・スケジューラー 詳細設計書

- 文書バージョン: **v2.0**
- 対応要件定義: **v2.0**
- 対応基本設計: **v2.0**
- ステータス: 本番サービス向け実装仕様
- 作成日: 2026-08-25
- 想定実装: Next.js / TypeScript / Auth.js / Prisma / PostgreSQL / Zod / shadcn/ui
- 実装担当: Geminiを想定

---

# 1. 本書の位置付け

本書は、要件定義v2.0および基本設計v2.0を、実装可能な粒度へ具体化した詳細設計書である。

Geminiが本書を参照して実装できることを目的とする。

優先順位:

```text
要件定義
  ↓
基本設計
  ↓
本詳細設計
  ↓
実装
```

下位仕様に矛盾がある場合は、勝手に実装で解決せず、上位仕様を確認する。

---

# 2. 実装原則

## 2.1 原則

1. Server側を信頼境界とする。
2. Client Validationだけで安全性を担保しない。
3. PrismaをUIから直接呼び出さない。
4. Server Actionへ複雑なDomain Logicを書かない。
5. Service LayerにUse Caseを集約する。
6. Repository LayerにDBアクセスを閉じ込める。
7. ScheduleとMaster Dataを分離する。
8. 保存済みScheduleをMaster更新で自動変更しない。
9. ScheduleItemはSnapshotを保持する。
10. DPA / Priority Pass等はAccessMethodとして扱う。
11. AI・外部APIからDBへ直接書き込まない。
12. 時刻はUTC保存を基本とし、ThemeParkのTimezoneで表示する。
13. 重要な更新はTransactionで処理する。
14. 認可はServer側で必ず行う。
15. エラーは内部実装情報をUIへ漏らさない。

---

# 3. 推奨ディレクトリ構成

```text
src/
├─ app/
│  ├─ (public)/
│  ├─ (auth)/
│  ├─ (app)/
│  │  ├─ schedules/
│  │  └─ ...
│  └─ api/
│
├─ actions/
│  ├─ schedule/
│  ├─ schedule-item/
│  └─ admin/
│
├─ components/
│  ├─ schedule/
│  ├─ schedule-item/
│  ├─ master/
│  └─ ui/
│
├─ domain/
│  ├─ schedule/
│  ├─ schedule-item/
│  ├─ planning/
│  ├─ master-data/
│  └─ shared/
│
├─ services/
│  ├─ schedule/
│  ├─ schedule-item/
│  ├─ planning/
│  └─ master-data/
│
├─ repositories/
│  ├─ schedule/
│  ├─ schedule-item/
│  ├─ theme-park/
│  ├─ facility/
│  ├─ event/
│  └─ access-method/
│
├─ lib/
│  ├─ auth/
│  ├─ db/
│  ├─ errors/
│  ├─ result/
│  └─ time/
│
├─ schemas/
│  ├─ schedule.ts
│  ├─ schedule-item.ts
│  └─ master-data.ts
│
└─ types/
```

---

# 4. DB設計

## 4.1 DB方針

DBはPostgreSQLを使用する。

主キーはUUIDを基本とする。

```text
id: String @id @default(uuid())
```

日時:

- DB上はUTC基準
- ThemeParkのTimezoneを保持
- UIではThemePark Timezoneへ変換

日付のみ:

- 来園日は`Date`相当のdate-onlyとして扱う
- 時刻付き日時と混同しない

---

# 5. User

Auth.jsが管理する認証ユーザーを使用する。

概念:

```text
User
├─ id
├─ name
├─ email
├─ image
├─ role
├─ createdAt
└─ updatedAt
```

role:

```text
USER
ADMIN
```

Auth.js Adapter利用時はAuth.js標準テーブル構成に合わせる。

---

# 6. ThemePark

```text
ThemePark
├─ id
├─ code
├─ name
├─ timezone
├─ isActive
├─ version
├─ createdAt
└─ updatedAt
```

制約:

```text
code UNIQUE
```

例:

```text
TOKYO_DISNEYLAND
TOKYO_DISNEYSEA
USJ
```

---

# 7. ParkArea

```text
ParkArea
├─ id
├─ themeParkId
├─ name
├─ sortOrder
├─ isActive
├─ createdAt
└─ updatedAt
```

Index:

```text
(themeParkId, sortOrder)
```

---

# 8. Facility

```text
Facility
├─ id
├─ themeParkId
├─ parkAreaId
├─ type
├─ name
├─ description
├─ isActive
├─ version
├─ dataSourceId
├─ createdAt
└─ updatedAt
```

type:

```text
ATTRACTION
RESTAURANT
SHOP
OTHER
```

Index:

```text
(themeParkId, type, isActive)
(parkAreaId)
```

---

# 9. Event

```text
Event
├─ id
├─ themeParkId
├─ name
├─ type
├─ description
├─ isActive
├─ version
├─ dataSourceId
├─ createdAt
└─ updatedAt
```

type:

```text
SHOW
PARADE
CHARACTER_GREETING
OTHER
```

Index:

```text
(themeParkId, type, isActive)
```

---

# 10. EventTimeSlot

```text
EventTimeSlot
├─ id
├─ eventId
├─ startAt
├─ endAt
├─ isActive
├─ version
├─ dataSourceId
├─ createdAt
└─ updatedAt
```

制約:

```text
startAt < endAt
```

Index:

```text
(eventId, startAt)
```

---

# 11. AccessMethod

```text
AccessMethod
├─ id
├─ themeParkId
├─ code
├─ name
├─ description
├─ isActive
├─ version
├─ dataSourceId
├─ createdAt
└─ updatedAt
```

制約:

```text
(themeParkId, code) UNIQUE
```

例:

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

---

# 12. ParkOperatingHour

```text
ParkOperatingHour
├─ id
├─ themeParkId
├─ date
├─ openAt
├─ closeAt
├─ version
├─ dataSourceId
├─ createdAt
└─ updatedAt
```

制約:

```text
(themeParkId, date) UNIQUE
```

営業時間が日付を跨ぐ仕様はMVPでは許可しない。

---

# 13. DataSource

```text
DataSource
├─ id
├─ type
├─ name
├─ url
├─ createdAt
└─ updatedAt
```

type:

```text
MANUAL
OFFICIAL_API
OFFICIAL_SITE
PARTNER_API
OTHER
```

`url`はnullable。

MVPでは管理者が手動登録する。

---

# 14. Schedule

```text
Schedule
├─ id
├─ userId
├─ themeParkId
├─ visitDate
├─ title
├─ status
├─ timezone
├─ createdAt
└─ updatedAt
```

status:

```text
DRAFT
PLANNED
COMPLETED
ARCHIVED
```

Index:

```text
(userId, visitDate)
(userId, updatedAt)
```

所有権:

```text
Schedule.userId === session.user.id
```

---

# 15. ScheduleItem

```text
ScheduleItem
├─ id
├─ scheduleId
├─ type
├─ masterType
├─ masterId
├─ eventTimeSlotId
├─ titleSnapshot
├─ descriptionSnapshot
├─ accessMethodSnapshot
├─ startAt
├─ endAt
├─ timeMode
├─ status
├─ sortOrder
├─ memo
├─ createdAt
└─ updatedAt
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

masterType:

```text
FACILITY
EVENT
NONE
```

timeMode:

```text
FIXED
WINDOW
FLEXIBLE
```

status:

```text
PLANNED
IN_PROGRESS
COMPLETED
SKIPPED
CANCELLED
```

Index:

```text
(scheduleId, startAt)
(scheduleId, sortOrder)
(scheduleId)
(masterId)
```

---

# 16. Snapshot設計

Snapshot対象:

```text
titleSnapshot
descriptionSnapshot
accessMethodSnapshot
startAt
endAt
```

EventTimeSlotを利用する場合、選択した時間もScheduleItemに保持する。

重要:

```text
Master Data
    ↓ 更新
ScheduleItem
    ↓
変更しない
```

Master IDは参照用として残す。

---

# 17. DBリレーション

```text
User 1 ─── N Schedule

ThemePark 1 ─── N ParkArea
ThemePark 1 ─── N Facility
ThemePark 1 ─── N Event
ThemePark 1 ─── N AccessMethod
ThemePark 1 ─── N ParkOperatingHour

Event 1 ─── N EventTimeSlot

Schedule 1 ─── N ScheduleItem

Facility 1 ─── N ScheduleItem（論理参照）
Event 1 ─── N ScheduleItem（論理参照）
AccessMethod 1 ─── N ScheduleItem（論理参照）
```

ScheduleItemのMaster参照は、将来Masterが削除・非公開化されても過去Scheduleを表示できるよう、物理Cascade Deleteに依存しない。

---

# 18. Prisma Schema方針

Enum:

```text
ThemeParkCode
FacilityType
EventType
AccessMethodType
ScheduleStatus
ScheduleItemType
ScheduleItemMasterType
ScheduleItemTimeMode
ScheduleItemStatus
DataSourceType
UserRole
```

ただし、将来追加・変更される可能性が高いMaster Dataの種類はDB Enumへ固定しすぎない。

特にAccessMethodはテーブルデータとして管理する。

---

# 19. 時刻設計

## 保存

UTCを基本とする。

## 表示

```text
ThemePark.timezone
```

を使用して変換。

例:

```text
ThemePark.timezone = Asia/Tokyo
```

Schedule作成時にユーザーの端末Timezoneをそのまま信頼しない。

---

# 20. Schedule作成仕様

Input:

```text
themeParkId
visitDate
title
```

処理:

```text
Auth Check
 ↓
Zod
 ↓
ThemePark存在確認
 ↓
ThemePark Active確認
 ↓
visitDate妥当性確認
 ↓
Schedule作成
 ↓
timezoneをThemeParkから取得
```

Schedule作成直後:

```text
status = DRAFT
```

---

# 21. Schedule更新仕様

更新可能:

```text
title
status
```

ThemePark変更:

MVPでは禁止。

理由:

ScheduleItemとの整合性が崩れるため。

ThemeParkを変更したい場合:

```text
新規Schedule作成
```

とする。

VisitDate変更:

MVPでは許可するが、既存ScheduleItemの時刻整合性を再検証する。

---

# 22. Schedule削除

論理削除ではなく、MVPではSchedule自体を物理削除する。

ただし、

```text
Schedule
 └─ ScheduleItem
```

はTransaction内で同時削除する。

将来監査要件が必要になった場合はsoft deleteへ変更可能とする。

---

# 23. ScheduleItem追加

Input:

```text
scheduleId
type
masterId?
eventTimeSlotId?
accessMethodId?
startAt
endAt
memo?
```

処理:

```text
Auth
 ↓
Schedule ownership
 ↓
Zod
 ↓
Master存在確認
 ↓
MasterとThemePark一致確認
 ↓
TimeMode決定
 ↓
Snapshot生成
 ↓
Domain Validation
 ↓
Create
```

---

# 24. Attraction追加

例:

```text
type = ATTRACTION
masterType = FACILITY
masterId = facilityId
```

AccessMethod:

```text
STANDBY
DPA
PRIORITY_PASS
...
```

Snapshot:

```text
titleSnapshot = Facility.name
accessMethodSnapshot = AccessMethod.name
```

---

# 25. Event追加

Eventの場合:

```text
type = SHOW / PARADE / CHARACTER_GREETING
masterType = EVENT
masterId = eventId
eventTimeSlotId = selectedSlotId
timeMode = FIXED
```

選択したEventTimeSlotの時間をScheduleItemへコピーする。

ユーザーはFixed Timeを自由変更できない。

---

# 26. DPA / Priority Pass

MVPでは「取得・購入」機能ではなく、ユーザーのスケジュール上の利用予定として管理する。

例:

```text
type = ATTRACTION
accessMethod = DPA
timeMode = WINDOW
startAt = 10:00
endAt = 11:00
```

将来、公式データと連携する場合もScheduleItemのSnapshotを勝手に変更しない。

---

# 27. Window Validation

Window:

```text
startAt <= plannedAt <= endAt
```

を基本ルールとする。

MVPではScheduleItemの`startAt/endAt`自体を利用枠として扱う。

---

# 28. Fixed Time Validation

EventTimeSlotから生成されたScheduleItemは:

```text
ScheduleItem.startAt === EventTimeSlot.startAt
ScheduleItem.endAt === EventTimeSlot.endAt
```

であること。

更新時に時刻変更を受け付けない。

---

# 29. Operating Hour Validation

来園日:

```text
Schedule.visitDate
```

に対応するParkOperatingHourが存在する場合、予定時間が営業時間内であることを検証する。

基本:

```text
item.startAt >= openAt
item.endAt <= closeAt
```

営業時間外予定:

```text
BUSINESS_RULE_ERROR
```

MVPでは営業時間データが存在しない場合、営業時間チェックをスキップする。

---

# 30. 重複Validation

重複条件:

```text
A.startAt < B.endAt
AND
B.startAt < A.endAt
```

### Fixedとの重複

保存不可。

### Flexible同士

Warning扱いを基本とする。

### Windowとの重複

基本的にWarning。ただし同一施設の同一時間帯等、明らかに矛盾する場合はError。

---

# 31. ScheduleItem更新

更新可能:

```text
memo
startAt
endAt
accessMethod
```

ただし、

```text
FIXED
```

の場合は時間変更禁止。

Master名の直接更新は禁止。

Master変更はMaster Data側で行う。

Snapshotは既存Scheduleの保護のため、原則更新しない。

---

# 32. ScheduleItem削除

所有権:

```text
Schedule.userId === session.user.id
```

を確認。

削除はTransactionで実施する。

---

# 33. 並び順

ScheduleItemは`sortOrder`を持つ。

基本表示順:

```text
sortOrder ASC
```

新規追加時:

```text
最大sortOrder + 1
```

並び替え:

```text
reorderScheduleItems()
```

で一括更新する。

Transactionを使用する。

---

# 34. Server Action共通仕様

全Action:

```text
1. session取得
2. 未認証ならAuthentication Error
3. Zod parse
4. Service呼び出し
5. Result返却
```

Service内で:

```text
Authorization
Business Rule
Repository
```

を実施する。

---

# 35. Result型

Server Actionの戻り値は例外をUIへそのまま返さず、統一Result形式を使用する。

```text
Success<T>
{
  success: true,
  data: T
}

Failure
{
  success: false,
  error: {
    code: ErrorCode,
    message: string
  }
}
```

内部stack traceは返さない。

---

# 36. Error Code

```text
AUTH_REQUIRED
FORBIDDEN
VALIDATION_FAILED
RESOURCE_NOT_FOUND
SCHEDULE_NOT_FOUND
SCHEDULE_ITEM_NOT_FOUND
THEME_PARK_NOT_FOUND
FACILITY_NOT_FOUND
EVENT_NOT_FOUND
EVENT_TIME_SLOT_NOT_FOUND
ACCESS_METHOD_NOT_FOUND
OPERATING_HOUR_NOT_FOUND
INVALID_FIXED_TIME
OUTSIDE_OPERATING_HOUR
SCHEDULE_CONFLICT
INVALID_TIME_RANGE
MASTER_DATA_MISMATCH
DATABASE_ERROR
EXTERNAL_SERVICE_ERROR
INTERNAL_ERROR
```

---

# 37. ScheduleService

責務:

```text
createSchedule
getSchedule
getSchedules
updateSchedule
deleteSchedule
changeScheduleStatus
```

禁止:

- UI依存
- React依存
- Prisma直接呼び出し

---

# 38. ScheduleItemService

責務:

```text
createItem
updateItem
deleteItem
reorderItems
completeItem
skipItem
cancelItem
```

---

# 39. PlanningValidationService

責務:

```text
validateTimeRange()
validateOperatingHour()
validateFixedTime()
detectConflict()
validateAccessMethod()
validateMasterConsistency()
```

---

# 40. MasterDataService

責務:

```text
getThemeParks()
getFacilities()
getEvents()
getEventTimeSlots()
getAccessMethods()
getOperatingHour()
```

Admin:

```text
create/update
```

も担当可能。

---

# 41. Repository Interface

例:

```text
ScheduleRepository
  findById()
  findByUserId()
  create()
  update()
  delete()

ScheduleItemRepository
  findById()
  findByScheduleId()
  create()
  update()
  delete()
  bulkUpdateOrder()
```

RepositoryはDomain ObjectまたはDTOを返す。

Prisma ModelをUIへ漏らさない。

---

# 42. Admin認可

Master Data更新は:

```text
session.user.role === ADMIN
```

を必須とする。

ClientでAdmin UIを隠すだけでは不十分。

Server Actionで必ず再確認する。

---

# 43. 画面ルート

```text
/
 /login
 /schedules
 /schedules/new
 /schedules/[id]
 /schedules/[id]/edit
 /admin
 /admin/theme-parks
 /admin/facilities
 /admin/events
 /admin/access-methods
 /admin/operating-hours
```

Admin画面はMVPで必要最小限とする。

---

# 44. Schedule一覧画面仕様

表示:

```text
ThemePark
Title
VisitDate
Status
UpdatedAt
```

操作:

```text
新規作成
詳細
編集
削除
```

Empty:

```text
「まだスケジュールがありません」
```

---

# 45. Schedule作成画面仕様

Form:

```text
ThemePark Select
VisitDate Input
Title Input
```

Validation:

```text
ThemePark required
VisitDate required
Title 1〜100 characters
```

成功:

```text
/schedules/[id]/edit
```

へ遷移。

---

# 46. Schedule編集画面仕様

構成:

```text
Header
Timeline
Add Item
Save Indicator
```

Mobile First:

```text
width 100%
vertical timeline
sticky action area
```

ScheduleItemはカード表示。

---

# 47. ScheduleItemカード

表示:

```text
Time
Title
Type
AccessMethod
Memo
Status
```

例:

```text
10:00 - 11:00
美女と野獣
ATTRACTION
DPA
```

Fixed:

```text
🔒 Fixed
```

等の視覚表現を可能とする。

---

# 48. Add Item Modal

Step 1:

```text
予定種別
```

Step 2:

```text
対象
```

Step 3:

```text
時間
```

Step 4:

```text
AccessMethod / Memo
```

複雑化する場合はStep形式を採用する。

---

# 49. Event選択UI

```text
Event
 ↓
EventTimeSlot一覧
 ↓
11:00 - 11:30
14:00 - 14:30
16:30 - 17:00
```

TimeSlot選択後:

```text
startAt
endAt
```

を自動設定。

ユーザーは変更不可。

---

# 50. 当日モード画面

URL例:

```text
/schedules/[id]/today
```

表示:

```text
現在時刻
現在の予定
NEXT
その次
Live Data
```

予定は時刻順で表示。

過去予定は折りたたみ可能とする。

---

# 51. Loading / Empty / Error

全主要画面に以下を用意する。

```text
Loading
Empty
Error
```

Server Action実行中:

```text
Button disabled
Loading indicator
```

二重送信を防止する。

---

# 52. Zod Schema

## CreateSchedule

```text
themeParkId: uuid
visitDate: date
title: string(1..100)
```

## UpdateSchedule

```text
scheduleId: uuid
title?: string(1..100)
status?: ScheduleStatus
visitDate?: date
```

## CreateScheduleItem

```text
scheduleId: uuid
type: ScheduleItemType
masterType: MasterType
masterId?: uuid
eventTimeSlotId?: uuid
accessMethodId?: uuid
startAt: datetime
endAt: datetime
memo?: string(max 500)
```

詳細なrefine条件はDomain Validationで実施する。

---

# 53. Inputの条件付きValidation

### Event

```text
masterType = EVENT
masterId required
eventTimeSlotId required
timeMode = FIXED
```

### Attraction

```text
masterType = FACILITY
masterId required
```

### Meal / Rest / Other

```text
masterType = NONE
masterId optional
```

不整合なら:

```text
MASTER_DATA_MISMATCH
```

---

# 54. テスト設計

## Unit Test

対象:

```text
PlanningValidationService
Snapshot generator
Time utility
Conflict detector
```

最低限:

- start < end
- start == end
- start > end
- Fixed Time一致
- Fixed Time不一致
- 営業時間内
- 営業時間外
- 重複あり
- 重複なし
- Window内
- Window外

---

# 55. Service Test

### ScheduleService

- 未認証
- 他ユーザー
- 正常作成
- 更新
- 削除
- ThemePark変更拒否

### ScheduleItemService

- 正常追加
- Master不一致
- EventTimeSlot不一致
- Fixed Time変更拒否
- Snapshot生成
- 所有権エラー

---

# 56. Repository Test

DBを利用して:

- Create
- Find
- Update
- Delete
- Relation
- Transaction
- Unique Constraint

を確認する。

---

# 57. E2E Test

最低限:

## Case 1

```text
Login
 ↓
Schedule作成
 ↓
Attraction追加
 ↓
保存
 ↓
再表示
```

## Case 2

```text
Event追加
 ↓
EventTimeSlot選択
 ↓
時間変更を試行
 ↓
拒否
```

## Case 3

```text
DPA追加
 ↓
保存
 ↓
再表示
```

## Case 4

```text
Master Data更新
 ↓
既存Schedule表示
 ↓
Snapshotが変化していない
```

## Case 5

```text
User A
 ↓
User BのSchedule IDへアクセス
 ↓
拒否
```

---

# 58. 特に重要な回帰テスト

以下は本番サービス化後も必須とする。

```text
Master更新
→既存Scheduleが変わらない

EventTimeSlot変更
→既存Fixed Scheduleが変わらない

AccessMethod変更
→既存Snapshotが変わらない

Facility非公開
→既存Scheduleが表示できる

外部API障害
→保存済みScheduleが表示できる
```

---

# 59. Transaction境界

以下はTransaction:

```text
createSchedule + initial items
deleteSchedule + items
reorderScheduleItems
Master Data update + related time slots
```

Master更新については、既存ScheduleItemのSnapshotを更新しないこと。

---

# 60. Concurrency

MVPでは楽観的ロックを必須としない。

ただし、本番拡張時に:

```text
updatedAt
version
```

を利用したOptimistic Lockを導入可能とする。

将来Group Sharingを実装する場合は必須検討。

---

# 61. Master Data削除

物理削除は原則禁止。

```text
isActive = false
```

による非公開化を基本とする。

理由:

既存ScheduleのMaster ID参照を壊さないため。

---

# 62. Schedule表示時のMaster欠損

Masterが非公開化・削除済みでも:

```text
titleSnapshot
startAt
endAt
accessMethodSnapshot
```

を使ってScheduleを表示する。

Master情報が取得できなくてもSchedule表示自体は失敗させない。

---

# 63. MasterとSnapshotの差分検知

MVPではUI通知まで必須としない。

ただし構造上、

```text
ScheduleItem.masterId
ScheduleItem.titleSnapshot
Master.version
```

を利用して将来差分検知できるようにする。

将来:

```text
⚠ 情報が更新されています
[最新情報を確認]
```

を追加する。

---

# 64. 外部データ取り込み

将来:

```text
Official API / Official Site
       ↓
Adapter
       ↓
Normalizer
       ↓
MasterDataService
       ↓
DB
```

取り込み時に既存Scheduleを更新しない。

---

# 65. Google Calendar連携

将来の処理:

```text
Schedule
 ↓
ScheduleItem
 ↓
Calendar Event DTO
 ↓
Google Calendar API
```

Calendar側のEvent IDを将来保持可能とする。

ただしMVPのDBにGoogle専用カラムを大量追加しない。

---

# 66. AIスケジュール生成

将来Input:

```text
VisitDate
Desired Attractions
Shows
Parades
Meals
Priority
Constraints
```

AI出力:

```text
Schedule Proposal
```

Proposalを:

```text
PlanningValidationService
```

で検証。

その後ユーザー確認。

```text
Confirm
 ↓
ScheduleService
 ↓
DB
```

AIが直接DBを書き込むことは禁止。

---

# 67. Native App対応

Web専用実装へDomain Ruleを埋め込まない。

将来:

```text
Next.js
React Native
Flutter
```

などからService/APIを利用できるようにする。

---

# 68. 実装順序

推奨順:

```text
1. Project Setup
2. DB / Prisma
3. Auth.js
4. Master Data
5. Repository
6. Domain Validation
7. Schedule Service
8. Schedule Item Service
9. Server Actions
10. Schedule UI
11. Event / Fixed Time
12. DPA / Priority Pass
13. Snapshot
14. Admin UI
15. Test
16. E2E
```

---

# 69. Geminiへの実装単位

一度に全機能を実装させない。

推奨:

```text
Task 01: DB + Prisma
Task 02: Auth
Task 03: Master Data
Task 04: Schedule CRUD
Task 05: ScheduleItem
Task 06: Fixed Event
Task 07: AccessMethod
Task 08: Snapshot Protection
Task 09: UI refinement
Task 10: Test
```

各Task完了時に:

```text
lint
typecheck
unit test
integration test
```

を実行する。

---

# 70. 実装完了Definition

MVP完成条件:

- ログインできる
- テーマパークを選択できる
- 来園日を設定できる
- Scheduleを保存できる
- 保存済みScheduleを表示できる
- Attractionを追加できる
- Show / Paradeを追加できる
- EventTimeSlotを選択できる
- Fixed Timeを変更できない
- Meal / Restを追加できる
- DPA / Priority Passを設定できる
- 営業時間を検証できる
- 重複を検知できる
- Snapshotを保存できる
- Master Data変更でScheduleが変わらない
- 他ユーザーのScheduleを操作できない
- エラーが適切に表示される
- Unit / Integration / E2E Testが通る
- Mobile UIで利用できる

---

# 71. 仕様変更時のルール

仕様変更が発生した場合:

```text
要件定義
 ↓
基本設計
 ↓
詳細設計
 ↓
実装
```

の順に影響範囲を確認する。

例えば、

```text
DPA仕様変更
```

なら:

```text
Requirements
 ↓
AccessMethod
 ↓
ScheduleItem
 ↓
Zod
 ↓
Service
 ↓
UI
 ↓
Test
```

を確認する。

実装だけを先に変更しない。

---

# 72. 次工程

本書をもって、基本的な実装仕様を確定する。

次に必要なのは、実装開始前の以下の成果物である。

1. `prisma/schema.prisma`の完全版
2. ER図
3. TypeScript Domain Types
4. 全Zod Schema
5. Server Action仕様表
6. Service Interface
7. Repository Interface
8. Error Code一覧
9. 画面Component仕様
10. テストケース一覧
11. Gemini向け実装タスク仕様書

これらを作成後、実装へ進む。

---

# 73. Gemini実装時の最重要ルール

```text
【絶対ルール】

Master DataとUser Scheduleを混同しない。

Master Dataが更新されても、
既存ScheduleItemのSnapshotを変更しない。

ScheduleItemの時間を、
Master Dataから毎回再計算して表示しない。

ScheduleItemには保存時点の
Snapshot情報を保持する。

外部API・AIからDBへ直接書き込まない。

すべてのユーザー所有リソースについて
Server側でOwnership Checkを行う。
```

このルールは、本システムのデータ整合性における最重要事項である。
