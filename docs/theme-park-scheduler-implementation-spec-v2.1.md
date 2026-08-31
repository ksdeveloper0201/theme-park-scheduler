# テーマパーク・スケジューラー 実装前確定仕様書

- Version: **v2.1**
- Status: **Gemini実装投入用・本番インフラ統合版**
- 対応: 要件定義 v2.0 / 基本設計 v2.0 / 詳細設計 v2.0 / インフラ・運用設計 v1.1
- 前バージョン: v2.0
- 作成日: 2026-08-27

## 1. 目的

本書は詳細設計 v2.0 の項番72で定義した「実装開始前に必要な成果物」を具体化し、Geminiへ段階的に実装を依頼できる状態にするための仕様書である。

仕様の優先順位は以下とする。

```text
要件定義
 ↓
基本設計
 ↓
詳細設計
 ↓
本書
 ↓
実装タスク
```

本書で具体化した内容は、実装時の具体仕様として扱う。

---

# 2. 技術構成

| 項目 | 採用 |
|---|---|
| Framework | Next.js App Router |
| Language | TypeScript |
| UI | React |
| UI Library | shadcn/ui |
| CSS | Tailwind CSS |
| Authentication | Auth.js |
| ORM | Prisma |
| DB | PostgreSQL |
| Validation | Zod |
| Unit/Integration Test | Vitest |
| Component Test | Testing Library |
| E2E | Playwright |
| Package Manager | pnpm |

## 2.1 アーキテクチャ

```text
React UI
 ↓
Server Actions
 ↓
Application Service
 ↓
Domain / Validation
 ↓
Repository Interface
 ↓
Prisma Repository
 ↓
PostgreSQL
```

外部サービスはAdapterを介して接続する。

```text
Official Data / Google Calendar / AI
 ↓
Adapter
 ↓
Service
 ↓
Domain
```

UIやDomainからPrismaを直接呼び出してはならない。

---

# 3. DB設計

## 3.1 User

Auth.jsの標準Adapterモデルを利用する。

```prisma
model User {
  id            String    @id @default(cuid())
  name          String?
  email         String?   @unique
  emailVerified DateTime?
  image         String?
  role          UserRole  @default(USER)

  accounts      Account[]
  sessions      Session[]
  schedules     Schedule[]

  createdAt     DateTime  @default(now())
  updatedAt     DateTime  @updatedAt

  @@index([role])
}
```

## 3.2 ThemePark

```prisma
model ThemePark {
  id            String               @id @default(cuid())
  code          String               @unique
  name          String
  timezone      String
  isActive      Boolean              @default(true)
  version       Int                  @default(1)

  parkAreas     ParkArea[]
  facilities    Facility[]
  events        Event[]
  accessMethods AccessMethod[]
  operatingHours ParkOperatingHour[]
  schedules     Schedule[]

  createdAt     DateTime             @default(now())
  updatedAt     DateTime             @updatedAt
}
```

## 3.3 ParkArea

```prisma
model ParkArea {
  id          String    @id @default(cuid())
  themeParkId String
  name        String
  sortOrder   Int       @default(0)
  isActive    Boolean   @default(true)

  themePark   ThemePark @relation(fields: [themeParkId], references: [id], onDelete: Restrict)
  facilities  Facility[]

  createdAt   DateTime  @default(now())
  updatedAt   DateTime  @updatedAt

  @@index([themeParkId, sortOrder])
}
```

## 3.4 Facility

```prisma
model Facility {
  id          String       @id @default(cuid())
  themeParkId String
  parkAreaId  String?
  type        FacilityType
  name        String
  description String?
  isActive    Boolean      @default(true)
  version     Int          @default(1)
  dataSourceId String?

  themePark   ThemePark    @relation(fields: [themeParkId], references: [id], onDelete: Restrict)
  parkArea    ParkArea?    @relation(fields: [parkAreaId], references: [id], onDelete: Restrict)
  dataSource  DataSource?  @relation(fields: [dataSourceId], references: [id], onDelete: SetNull)

  createdAt   DateTime      @default(now())
  updatedAt   DateTime      @updatedAt

  @@index([themeParkId, type, isActive])
  @@index([parkAreaId])
}
```

## 3.5 Event

ショー、パレード等の論理イベント。

```prisma
model Event {
  id          String       @id @default(cuid())
  themeParkId String
  name        String
  type        EventType
  description String?
  isActive    Boolean      @default(true)
  version     Int          @default(1)
  dataSourceId String?

  themePark   ThemePark    @relation(fields: [themeParkId], references: [id], onDelete: Restrict)
  timeSlots   EventTimeSlot[]
  dataSource  DataSource?  @relation(fields: [dataSourceId], references: [id], onDelete: SetNull)

  createdAt   DateTime     @default(now())
  updatedAt   DateTime     @updatedAt

  @@index([themeParkId, type, isActive])
}
```

## 3.6 EventTimeSlot

```prisma
model EventTimeSlot {
  id          String    @id @default(cuid())
  eventId     String
  startAt     DateTime
  endAt       DateTime
  isActive    Boolean   @default(true)
  version     Int       @default(1)
  dataSourceId String?

  event       Event     @relation(fields: [eventId], references: [id], onDelete: Restrict)
  dataSource  DataSource? @relation(fields: [dataSourceId], references: [id], onDelete: SetNull)

  scheduleItems ScheduleItem[]

  createdAt   DateTime  @default(now())
  updatedAt   DateTime  @updatedAt

  @@index([eventId, startAt])
}
```

## 3.7 AccessMethod

DPA、プライオリティパス等をMasterとして管理する。

```prisma
model AccessMethod {
  id          String   @id @default(cuid())
  themeParkId String
  code        String
  name        String
  description String?
  isActive    Boolean  @default(true)
  version     Int      @default(1)
  dataSourceId String?

  themePark   ThemePark @relation(fields: [themeParkId], references: [id], onDelete: Restrict)
  dataSource  DataSource? @relation(fields: [dataSourceId], references: [id], onDelete: SetNull)

  createdAt   DateTime @default(now())
  updatedAt   DateTime @updatedAt

  @@unique([themeParkId, code])
  @@index([themeParkId, isActive])
}
```

## 3.8 ParkOperatingHour

```prisma
model ParkOperatingHour {
  id          String   @id @default(cuid())
  themeParkId String
  date        DateTime @db.Date
  openAt      DateTime
  closeAt     DateTime
  version     Int      @default(1)
  dataSourceId String?

  themePark   ThemePark @relation(fields: [themeParkId], references: [id], onDelete: Restrict)
  dataSource  DataSource? @relation(fields: [dataSourceId], references: [id], onDelete: SetNull)

  createdAt   DateTime @default(now())
  updatedAt   DateTime @updatedAt

  @@unique([themeParkId, date])
}
```

`openAt` / `closeAt`はThemeParkのtimezoneを基準として扱い、DBではUTC DateTimeとして保存する。

## 3.9 DataSource

```prisma
model DataSource {
  id             String   @id @default(cuid())
  type           DataSourceType
  name           String
  url            String?

  facilities     Facility[]
  events         Event[]
  eventTimeSlots EventTimeSlot[]
  accessMethods  AccessMethod[]
  operatingHours ParkOperatingHour[]

  createdAt      DateTime @default(now())
  updatedAt      DateTime @updatedAt
}
```

## 3.10 Schedule

```prisma
model Schedule {
  id          String         @id @default(cuid())
  userId      String
  themeParkId String
  visitDate   DateTime       @db.Date
  title       String         @db.VarChar(100)
  status      ScheduleStatus @default(DRAFT)
  timezone    String

  user        User           @relation(fields: [userId], references: [id], onDelete: Cascade)
  themePark   ThemePark      @relation(fields: [themeParkId], references: [id], onDelete: Restrict)
  items       ScheduleItem[]

  createdAt   DateTime       @default(now())
  updatedAt   DateTime       @updatedAt

  @@index([userId, visitDate])
  @@index([userId, updatedAt])
}
```

## 3.11 ScheduleItem

```prisma
model ScheduleItem {
  id                   String                  @id @default(cuid())
  scheduleId           String
  type                 ScheduleItemType
  masterType           ScheduleItemMasterType
  masterId             String?
  eventTimeSlotId      String?

  titleSnapshot        String
  descriptionSnapshot  String?
  accessMethodSnapshot String?

  startAt              DateTime?
  endAt                DateTime?

  timeMode             ScheduleItemTimeMode
  status               ScheduleItemStatus      @default(PLANNED)
  sortOrder             Int                     @default(0)
  memo                 String?                 @db.VarChar(500)

  schedule             Schedule                @relation(fields: [scheduleId], references: [id], onDelete: Cascade)
  eventTimeSlot        EventTimeSlot?          @relation(fields: [eventTimeSlotId], references: [id], onDelete: Restrict)

  createdAt             DateTime                @default(now())
  updatedAt             DateTime                @updatedAt

  @@index([scheduleId, startAt])
  @@index([scheduleId, sortOrder])
  @@index([masterId])
}
```

`masterId`は多態的参照のためDB Foreign Keyを設定しない。

---

# 4. Enum

```prisma
enum UserRole {
  USER
  ADMIN
}

enum FacilityType {
  ATTRACTION
  RESTAURANT
  SHOP
  OTHER
}

enum EventType {
  SHOW
  PARADE
  CHARACTER_GREETING
  OTHER
}

enum DataSourceType {
  MANUAL
  OFFICIAL_API
  OFFICIAL_SITE
  PARTNER_API
  OTHER
}

enum ScheduleStatus {
  DRAFT
  PLANNED
  COMPLETED
  ARCHIVED
}

enum ScheduleItemType {
  ATTRACTION
  SHOW
  PARADE
  CHARACTER_GREETING
  MEAL
  RESTAURANT
  SHOP
  REST
  OTHER
}

enum ScheduleItemMasterType {
  FACILITY
  EVENT
  NONE
}

enum ScheduleItemTimeMode {
  FIXED
  WINDOW
  FLEXIBLE
}

enum ScheduleItemStatus {
  PLANNED
  IN_PROGRESS
  COMPLETED
  SKIPPED
  CANCELLED
}
```

---

# 5. ER構造

```text
User
 └──< Schedule
       ├── ThemePark
       └──< ScheduleItem
              └── EventTimeSlot
                    └── Event
                          └── ThemePark

ThemePark
 ├──< ParkArea
 ├──< Facility
 ├──< Event
 ├──< AccessMethod
 ├──< ParkOperatingHour
 └──< Schedule

DataSource
 ├──< Facility
 ├──< Event
 ├──< EventTimeSlot
 ├──< AccessMethod
 └──< ParkOperatingHour
```

---

# 6. Domain Type

```ts
export type Schedule = {
  id: string;
  userId: string;
  themeParkId: string;
  visitDate: string;
  title: string;
  status: ScheduleStatus;
  timezone: string;
  createdAt: Date;
  updatedAt: Date;
};

export type ScheduleItem = {
  id: string;
  scheduleId: string;
  type: ScheduleItemType;
  masterType: ScheduleItemMasterType;
  masterId: string | null;
  eventTimeSlotId: string | null;

  titleSnapshot: string;
  descriptionSnapshot: string | null;
  accessMethodSnapshot: string | null;

  startAt: Date | null;
  endAt: Date | null;

  timeMode: ScheduleItemTimeMode;
  status: ScheduleItemStatus;
  sortOrder: number;
  memo: string | null;

  createdAt: Date;
  updatedAt: Date;
};
```

---

# 7. Zod Validation

## 7.1 Schedule作成

```ts
const createScheduleSchema = z.object({
  themeParkId: z.string().min(1),
  visitDate: z.string().date(),
  title: z.string().trim().min(1).max(100),
});
```

## 7.2 Schedule更新

```ts
const updateScheduleSchema = z.object({
  scheduleId: z.string().min(1),
  title: z.string().trim().min(1).max(100).optional(),
  visitDate: z.string().date().optional(),
  status: z.enum([
    "DRAFT",
    "PLANNED",
    "COMPLETED",
    "ARCHIVED",
  ]).optional(),
});
```

ThemePark変更は許可しない。

## 7.3 ScheduleItem作成

```ts
const createScheduleItemSchema = z.object({
  scheduleId: z.string().min(1),
  type: z.enum([
    "ATTRACTION",
    "SHOW",
    "PARADE",
    "CHARACTER_GREETING",
    "MEAL",
    "RESTAURANT",
    "SHOP",
    "REST",
    "OTHER",
  ]),
  masterType: z.enum(["FACILITY", "EVENT", "NONE"]),
  masterId: z.string().optional(),
  eventTimeSlotId: z.string().optional(),
  accessMethodId: z.string().optional(),
  startAt: z.string().datetime().optional(),
  endAt: z.string().datetime().optional(),
  memo: z.string().max(500).optional(),
});
```

## 7.4 Conditional Validation

Event:

```text
masterType = EVENT
masterId required
eventTimeSlotId required
timeMode = FIXED
```

Attraction:

```text
masterType = FACILITY
masterId required
```

Meal / Rest / Other:

```text
masterType = NONE
masterId = null
eventTimeSlotId = null
```

---

# 8. Server Actions

| Action | 認証 | 権限 | 用途 |
|---|---|---|---|
| createSchedule | 必須 | USER | Schedule作成 |
| getSchedules | 必須 | USER | 一覧 |
| getSchedule | 必須 | 所有者 | 詳細 |
| updateSchedule | 必須 | 所有者 | 更新 |
| deleteSchedule | 必須 | 所有者 | 削除 |
| createScheduleItem | 必須 | 所有者 | 項目追加 |
| updateScheduleItem | 必須 | 所有者 | 項目更新 |
| deleteScheduleItem | 必須 | 所有者 | 項目削除 |
| reorderScheduleItems | 必須 | 所有者 | 並び替え |
| completeScheduleItem | 必須 | 所有者 | 完了 |
| skipScheduleItem | 必須 | 所有者 | スキップ |
| adminCreateFacility | 必須 | ADMIN | Master作成 |
| adminUpdateFacility | 必須 | ADMIN | Master更新 |
| adminCreateEvent | 必須 | ADMIN | Event作成 |
| adminUpdateEvent | 必須 | ADMIN | Event更新 |
| adminCreateEventTimeSlot | 必須 | ADMIN | 時間枠作成 |
| adminUpdateEventTimeSlot | 必須 | ADMIN | 時間枠更新 |
| adminCreateAccessMethod | 必須 | ADMIN | 利用方式作成 |
| adminUpdateAccessMethod | 必須 | ADMIN | 利用方式更新 |
| adminCreateOperatingHour | 必須 | ADMIN | 営業時間作成 |
| adminUpdateOperatingHour | 必須 | ADMIN | 営業時間更新 |

Server ActionからPrismaを直接呼び出さない。

---

# 9. Service Interface

```ts
interface ScheduleService {
  create(input: CreateScheduleInput, userId: string): Promise<Result<Schedule>>;
  findById(scheduleId: string, userId: string): Promise<Result<ScheduleDetail>>;
  findByUser(userId: string): Promise<Result<Schedule[]>>;
  update(input: UpdateScheduleInput, userId: string): Promise<Result<Schedule>>;
  delete(scheduleId: string, userId: string): Promise<Result<void>>;
}
```

```ts
interface ScheduleItemService {
  create(
    input: CreateScheduleItemInput,
    userId: string
  ): Promise<Result<ScheduleItem>>;

  update(
    input: UpdateScheduleItemInput,
    userId: string
  ): Promise<Result<ScheduleItem>>;

  delete(
    scheduleItemId: string,
    userId: string
  ): Promise<Result<void>>;

  reorder(
    input: ReorderScheduleItemsInput,
    userId: string
  ): Promise<Result<void>>;
}
```

---

# 10. Repository Interface

```ts
interface ScheduleRepository {
  findById(id: string): Promise<Schedule | null>;
  findByIdWithItems(id: string): Promise<ScheduleDetail | null>;
  findByUserId(userId: string): Promise<Schedule[]>;
  create(data: CreateScheduleData): Promise<Schedule>;
  update(id: string, data: UpdateScheduleData): Promise<Schedule>;
  delete(id: string): Promise<void>;
}
```

```ts
interface ScheduleItemRepository {
  findById(id: string): Promise<ScheduleItem | null>;
  findByScheduleId(scheduleId: string): Promise<ScheduleItem[]>;
  create(data: CreateScheduleItemData): Promise<ScheduleItem>;
  update(id: string, data: UpdateScheduleItemData): Promise<ScheduleItem>;
  delete(id: string): Promise<void>;
  bulkUpdateOrder(items: ReorderItem[]): Promise<void>;
}
```

---

# 11. Ownership Check

Schedule系操作では必ず所有者確認を行う。

```ts
async function requireScheduleOwner(
  scheduleId: string,
  userId: string
): Promise<Schedule> {
  const schedule = await scheduleRepository.findById(scheduleId);

  if (!schedule) {
    throw new AppError("SCHEDULE_NOT_FOUND");
  }

  if (schedule.userId !== userId) {
    throw new AppError("FORBIDDEN");
  }

  return schedule;
}
```

存在しない場合と他人のデータの場合をUI上で区別しない。

---

# 12. Planning Validation

## 12.1 Time Range

```text
startAt < endAt
```

違反:

```text
INVALID_TIME_RANGE
```

## 12.2 Fixed Time

Fixedの場合:

```text
EventTimeSlot.startAt === ScheduleItem.startAt
EventTimeSlot.endAt === ScheduleItem.endAt
```

違反:

```text
INVALID_FIXED_TIME
```

## 12.3 営業時間

```text
startAt >= openAt
AND
endAt <= closeAt
```

違反:

```text
OUTSIDE_OPERATING_HOUR
```

OperatingHourが存在しない場合はこのValidationをスキップする。

## 12.4 重複

```ts
const overlap =
  a.startAt < b.endAt &&
  b.startAt < a.endAt;
```

Fixed予定との重複:

```text
ERROR
```

Flexible同士:

```text
WARNING
```

MVPではWarningだけで保存を拒否しない。

---

# 13. Snapshot仕様

ScheduleItem作成時に以下をコピーする。

```text
Facility/Event name
Description
AccessMethod name
予定時間
```

保存後はMasterを変更してもSnapshotを自動更新しない。

例:

```text
Master:
14:00 → 14:30

既存Schedule:
14:00
```

既存Scheduleは14:00のまま。

Masterの非公開化も既存Scheduleには影響させない。

---

# 14. DPA / Priority Pass

DPAやプライオリティパスはAccessMethodとして扱う。

例:

```text
Disneyland
 ├─ STANDBY
 ├─ DPA
 └─ PRIORITY_PASS

USJ
 ├─ STANDBY
 └─ EXPRESS_PASS
```

MVPでは購入・取得処理そのものは実装しない。

実装対象:

```text
利用方式の選択
↓
ScheduleItemへの記録
↓
Snapshot保存
↓
予定上で表示
```

---

# 15. UI仕様

## Schedule一覧

```text
ScheduleListPage
 ├─ PageHeader
 ├─ CreateScheduleButton
 ├─ ScheduleList
 │   └─ ScheduleCard
 │       ├─ ThemeParkBadge
 │       ├─ VisitDate
 │       ├─ StatusBadge
 │       └─ UpdatedAt
 └─ EmptyState
```

## Schedule編集

```text
ScheduleEditPage
 ├─ ScheduleHeader
 │   ├─ ThemePark
 │   ├─ VisitDate
 │   └─ SaveStatus
 ├─ Timeline
 │   └─ ScheduleItemCard
 │       ├─ Time
 │       ├─ Title
 │       ├─ TypeBadge
 │       ├─ AccessMethodBadge
 │       ├─ Memo
 │       └─ ItemMenu
 └─ AddScheduleItemButton
```

## 追加Dialog

```text
AddScheduleItemDialog
 ├─ TypeSelector
 ├─ FacilitySelector / EventSelector
 ├─ EventTimeSlotSelector
 ├─ AccessMethodSelector
 ├─ TimeSelector
 ├─ MemoInput
 └─ SubmitButton
```

Eventの場合は時間をEventTimeSlotから自動設定し、手動変更不可。

---

# 16. 状態遷移

## Schedule

```text
DRAFT
 ↓ plan
PLANNED
 ↓ complete
COMPLETED
 ↓ archive
ARCHIVED
```

MVPでは以下を禁止:

```text
ARCHIVED → DRAFT
COMPLETED → DRAFT
```

## ScheduleItem

```text
PLANNED
 ├─→ IN_PROGRESS
 ├─→ COMPLETED
 ├─→ SKIPPED
 └─→ CANCELLED
```

完了系状態からPLANNEDへの戻しはMVPでは許可しない。

---

# 17. Error Code

```ts
export const ErrorCode = {
  AUTH_REQUIRED: "AUTH_REQUIRED",
  FORBIDDEN: "FORBIDDEN",
  VALIDATION_FAILED: "VALIDATION_FAILED",
  RESOURCE_NOT_FOUND: "RESOURCE_NOT_FOUND",

  SCHEDULE_NOT_FOUND: "SCHEDULE_NOT_FOUND",
  SCHEDULE_ITEM_NOT_FOUND: "SCHEDULE_ITEM_NOT_FOUND",

  THEME_PARK_NOT_FOUND: "THEME_PARK_NOT_FOUND",
  FACILITY_NOT_FOUND: "FACILITY_NOT_FOUND",
  EVENT_NOT_FOUND: "EVENT_NOT_FOUND",
  EVENT_TIME_SLOT_NOT_FOUND: "EVENT_TIME_SLOT_NOT_FOUND",
  ACCESS_METHOD_NOT_FOUND: "ACCESS_METHOD_NOT_FOUND",

  OUTSIDE_OPERATING_HOUR: "OUTSIDE_OPERATING_HOUR",
  INVALID_FIXED_TIME: "INVALID_FIXED_TIME",
  INVALID_TIME_RANGE: "INVALID_TIME_RANGE",
  SCHEDULE_CONFLICT: "SCHEDULE_CONFLICT",
  MASTER_DATA_MISMATCH: "MASTER_DATA_MISMATCH",

  DATABASE_ERROR: "DATABASE_ERROR",
  EXTERNAL_SERVICE_ERROR: "EXTERNAL_SERVICE_ERROR",
  INTERNAL_ERROR: "INTERNAL_ERROR",
} as const;
```

UIメッセージはユーザー向けの安全な文言に変換する。DBエラーやStack Traceを表示しない。

---

# 18. テスト仕様

## Schedule

```text
SCH-001 Schedule作成
SCH-002 Schedule一覧取得
SCH-003 Schedule詳細取得
SCH-004 Schedule更新
SCH-005 Schedule削除
SCH-006 他ユーザーScheduleへのアクセス拒否
SCH-007 ThemePark変更拒否
SCH-008 不正タイトル拒否
```

## ScheduleItem

```text
ITEM-001 Attraction追加
ITEM-002 Meal追加
ITEM-003 Rest追加
ITEM-004 Event追加
ITEM-005 EventTimeSlot選択
ITEM-006 Fixed Time変更拒否
ITEM-007 更新
ITEM-008 削除
ITEM-009 並び替え
ITEM-010 他Scheduleへの追加拒否
```

## AccessMethod

```text
ACCESS-001 STANDBY
ACCESS-002 DPA
ACCESS-003 PRIORITY_PASS
ACCESS-004 存在しないAccessMethod拒否
ACCESS-005 他ThemeParkのAccessMethod拒否
```

## Snapshot

```text
SNAP-001 Facility名Snapshot
SNAP-002 AccessMethod名Snapshot
SNAP-003 Master名変更後もSnapshot維持
SNAP-004 EventTimeSlot変更後も既存予定維持
SNAP-005 Facility非公開後も既存Schedule表示
```

---

# 19. E2E

## E2E-001 基本利用

```text
ログイン
 ↓
Schedule一覧
 ↓
新規作成
 ↓
ThemePark選択
 ↓
来園日選択
 ↓
作成
 ↓
Attraction追加
 ↓
保存
 ↓
再読み込み
 ↓
表示確認
```

## E2E-002 Fixed Event

```text
Event選択
 ↓
EventTimeSlot選択
 ↓
追加
 ↓
編集
```

期待:

```text
時間変更UI disabled
```

## E2E-003 DPA

```text
Attraction
 ↓
DPA
 ↓
時間設定
 ↓
保存
```

期待:

```text
DPA表示
```

## E2E-004 Snapshot

```text
ScheduleItem作成
 ↓
Master更新
 ↓
Schedule表示
```

期待:

```text
保存時点Snapshot表示
```

## E2E-005 Authorization

```text
User AでSchedule作成
 ↓
User BでSchedule IDへアクセス
```

期待:

```text
FORBIDDEN
```

---

# 20. Gemini実装タスク

## Task 01 Project Setup

Next.js / TypeScript / Tailwind / shadcn/ui / ESLint / Prettier / Vitest / Playwrightを設定。

完了条件:

```text
pnpm lint
pnpm typecheck
pnpm test
```

成功。

## Task 02 Prisma / Database

対象:

```text
User
ThemePark
ParkArea
Facility
Event
EventTimeSlot
AccessMethod
ParkOperatingHour
DataSource
Schedule
ScheduleItem
```

migrationとseedを作成。

## Task 03 Auth.js

```text
login
session
USER / ADMIN
```

を実装。

## Task 04 Master Data

```text
ThemePark
Facility
Event
EventTimeSlot
AccessMethod
OperatingHour
```

の取得・管理を実装。

inactiveデータは新規ScheduleItemに選択できない。

## Task 05 Repository

```text
ScheduleRepository
ScheduleItemRepository
ThemeParkRepository
FacilityRepository
EventRepository
AccessMethodRepository
```

を実装。

PrismaはRepository層に限定する。

## Task 06 Domain Validation

```text
time range
fixed time
operating hour
conflict
master consistency
snapshot
```

をUnit Test先行で実装。

## Task 07 Schedule Service

```text
create
find
update
delete
```

を実装。

Ownership Checkを必須とする。

## Task 08 ScheduleItem Service

```text
create
update
delete
reorder
```

を実装。

Snapshot、AccessMethod、Fixed Time、Conflictを含める。

## Task 09 Server Actions

Server Actionは認証、入力Validation、Service呼び出し、Result返却に限定する。

## Task 10 Schedule UI

```text
Schedule List
Schedule Create
Schedule Detail
Schedule Edit
```

をMobile Firstで実装。

## Task 11 ScheduleItem UI

```text
Attraction
Event
Meal
Rest
Shop
Other
```

を実装。

## Task 12 DPA / Priority Pass

AccessMethod Masterから選択し、ScheduleItemへSnapshot保存。

購入・取得APIは実装しない。

## Task 13 Snapshot Protection

Master変更・非公開化後も既存ScheduleItemが変化しないことをテスト。

## Task 14 Admin

AdminのみMaster Dataを管理可能にする。

## Task 15 Test

Unit / Integration / E2Eを完成させる。

---

# 21. Geminiへの依頼テンプレート

```text
以下の設計書を仕様として実装してください。

【参照仕様】
- 要件定義 v2.0
- 基本設計 v2.0
- 詳細設計 v2.0
- 実装前確定仕様書 v2.0

【今回のTask】
Task XX: XXXXX

【実装範囲】
設計書に定義された今回のTaskだけを実装してください。

【禁止事項】
- 仕様外機能の追加
- 勝手なDB設計変更
- 勝手なライブラリ追加
- Server ActionからPrisma直接呼び出し
- Client側だけの認証・認可
- Snapshotの自動更新
- 既存テストの削除
- anyの乱用
- 不要なリファクタリング

【完了条件】
Taskの完了条件をすべて満たしてください。

【テスト】
実装した機能に対応するUnit / Integration / E2E Testを追加してください。

実装後に以下を報告してください。

1. 変更ファイル一覧
2. 実装内容
3. テスト結果
4. lint結果
5. typecheck結果
6. 未解決事項
7. 設計変更が発生した場合は変更理由
```

---

# 22. Definition of Done

各Taskについて:

```text
実装
 ↓
Format
 ↓
Lint
 ↓
Type Check
 ↓
Unit Test
 ↓
Integration Test
 ↓
対象E2E
 ↓
Review
```

すべて成功してから次Taskへ進む。

---

# 23. MVP完了条件

```text
[ ] Login
[ ] ThemePark選択
[ ] VisitDate選択
[ ] Schedule CRUD
[ ] Attraction
[ ] Show
[ ] Parade
[ ] Meal
[ ] Rest
[ ] Shop
[ ] DPA
[ ] Priority Pass
[ ] EventTimeSlot
[ ] Fixed Time
[ ] Operating Hour
[ ] Conflict Detection
[ ] Snapshot
[ ] Ownership Check
[ ] Admin Master Data
[ ] Mobile First
[ ] Error Handling
[ ] Unit Test
[ ] Integration Test
[ ] E2E Test
```

---

# 24. 非機能要件

## Security

- 認証必須
- 所有権チェック
- Admin権限チェック
- Zod Validation
- SecretをGitへコミットしない
- OAuth Tokenをログ出力しない
- Stack Traceをユーザーへ返さない

## Performance

MVP目標:

```text
Schedule一覧: 1〜2秒程度
Schedule詳細: 1〜2秒程度
ScheduleItem追加: 1秒程度
```

N+1 Queryを避ける。

## Reliability

Master Dataの外部取得が一時停止しても、保存済みScheduleはSnapshotを利用して表示可能とする。

---

# 25. 将来拡張

MVPでは実装しない。

```text
WaitTime
Closure
TemporaryChange
TravelTime
GroupMember
SharedSchedule
GoogleCalendarEvent
AIProposal
ExternalDataSync
```

将来API化:

```text
Web
 ─┐
Native App
 ├──→ API
AI
 ┘     ↓
     Service
       ↓
     Domain
       ↓
     Repository
```

Google Calendar:

```text
ScheduleItem
 ↓
GoogleCalendarMapper
 ↓
GoogleCalendarAdapter
 ↓
Google Calendar API
```

AI:

```text
入力条件
 ↓
AI
 ↓
Schedule Proposal
 ↓
Domain Validation
 ↓
User Confirmation
 ↓
ScheduleService
```

---

# 26. 仕様変更ルール

変更要求が発生した場合:

```text
変更要求
 ↓
要件定義への影響確認
 ↓
基本設計への影響確認
 ↓
詳細設計への影響確認
 ↓
本書更新
 ↓
Test Case更新
 ↓
Gemini Task更新
 ↓
実装
```

コードを先に変更しない。

---

# 27. 実装開始前チェック

```text
[ ] 要件定義 v2.0確認
[ ] 基本設計 v2.0確認
[ ] 詳細設計 v2.0確認
[ ] 本書 v2.0確認
[ ] Prisma Schema確認
[ ] Migration方針確認
[ ] Auth.js方針確認
[ ] Seed方針確認
[ ] Test方針確認
[ ] Gemini Task分割確認
```

---

# 28. 最終設計原則

本システムの中心は以下とする。

```text
Master Data
    ↓ 選択
ScheduleItem
    ├─ Master ID
    ├─ Snapshot
    ├─ Time
    └─ AccessMethod Snapshot
```

Master Dataは「現在のテーマパーク情報」。

ScheduleItemは「ユーザーが保存した当時の計画」。

この2つを混同しない。

Master Dataが後から変更されても、既存ScheduleItemを自動変更しない。

---

# 29. 次工程

```text
Task 01 Project Setup
 ↓
Task 02 Prisma / DB
 ↓
Task 03 Auth.js
 ↓
Task 04 Master Data
 ↓
Task 05 Repository
 ↓
Task 06 Domain Validation
 ↓
Task 07 Schedule Service
 ↓
Task 08 ScheduleItem Service
 ↓
Task 09 Server Actions
 ↓
Task 10 Schedule UI
 ↓
Task 11 ScheduleItem UI
 ↓
Task 12 DPA / Priority Pass
 ↓
Task 13 Snapshot Protection
 ↓
Task 14 Admin
 ↓
Task 15 Test
```

Geminiには一度に全システムを実装させず、Task単位で実装・テスト・確認を行う。

---

# 27. 本番インフラ・運用仕様

本章はインフラ・運用設計 v1.1を実装仕様書へ統合したものである。

## 27.1 採用構成

```text
User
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

Sentry → Error Monitoring
```

初期本番ではCloudFront + Lambda@Edge/ECS等を採用しない。

## 27.2 Runtime

原則Node.js Runtimeを使用する。

Edge Runtimeは必要性が明確な処理にのみ個別採用する。

Prisma / PostgreSQLへ接続する処理はNode.js Runtimeを使用する。

## 27.3 環境

```text
Local Development → Development DB
Vercel Preview     → 非本番DB
Staging            → Staging DB
Production         → Production DB
```

Production DBをDevelopment / Preview / Stagingで使用してはならない。

## 27.4 Git / Deploy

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

## 27.5 CI

Pull Requestでは最低限以下を実行する。

```bash
pnpm install --frozen-lockfile
pnpm lint
pnpm typecheck
pnpm test
pnpm build
```

可能であればPlaywrightによるE2Eも実行する。

CI失敗PRは原則mergeしない。

## 27.6 Environment Variables

必須:

```text
DATABASE_URL
DIRECT_URL
AUTH_SECRET
AUTH_URL
```

OAuth Provider利用時:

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

環境ごとにSecretを分離する。

```text
Local      → Development
Preview    → Preview
Staging    → Staging
Production → Production
```

Secretをソースコードへハードコードしてはならない。

## 27.7 Database

PostgreSQL / Neonを採用する。

最低3系統:

```text
Development DB
Staging DB
Production DB
```

DBアクセスは以下に限定する。

```text
Server Action / Route Handler
        ↓
Application Service
        ↓
Repository
        ↓
Prisma
        ↓
PostgreSQL
```

Client ComponentからPrisma / DBを直接利用してはならない。

## 27.8 Prisma Migration

Development:

```bash
pnpm prisma migrate dev
```

Production:

```bash
pnpm prisma migrate deploy
```

Productionで `prisma migrate dev` を実行してはならない。

MigrationはGit管理する。

Production Migrationは原則Backward Compatibleとする。

破壊的変更は以下の段階方式を採用する。

```text
新Column追加
 ↓
新旧Application対応
 ↓
データ移行
 ↓
旧Column停止
 ↓
後日削除
```

## 27.9 Authentication / Authorization

Auth.jsを使用する。

Schedule系操作では必ずServer側で所有者確認を行う。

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

OAuth設定はDevelopment / Preview / Staging / Productionで分離する。

## 27.10 Domain / HTTPS

Productionは独自ドメインを使用する。

```text
https://<production-domain>
```

HTTPSのみを許可する。

`www`を利用する場合はCanonical Domainを1つに決定する。

## 27.11 Logging

障害調査に必要な最小限の情報のみ記録する。

```text
requestId
userId（必要最小限）
action
errorCode
executionTime
environment
```

以下をログへ出力してはならない。

```text
password
OAuth token
session secret
API secret
DB password
```

## 27.12 Error Monitoring

Sentryを第一候補とする。

監視対象:

- Server Error
- Server Action Error
- Unhandled Exception
- Database Error
- External API Error

Request ID / Error Codeで追跡可能な構成とする。

## 27.13 Rate Limit

優先対象:

- Login関連
- Schedule作成
- ScheduleItem追加
- 公開API
- 外部API呼び出し

高トラフィック化時はRedis等の共有Rate Limit基盤を検討する。

## 27.14 Backup / Restore

Production DBはProviderのバックアップ機能を利用する。

重要データ:

```text
User
Schedule
ScheduleItem
```

バックアップだけでなく復元可能性を定期確認する。

Neonの保持期間・Point-in-Time Recovery等は契約プラン確定時に最終確認する。

## 27.15 Rollback

Vercel Deployment単位で直前の正常DeploymentへRollback可能な運用とする。

ただしDB Migrationを伴う変更はApplicationのみRollbackしてはならない場合がある。

そのためDB変更はBackward Compatibleを原則とする。

## 27.16 Production Smoke Test

Deploy後に最低限以下を確認する。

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

## 27.17 インフラ実装禁止事項

Geminiは以下を実装してはならない。

- Client ComponentからPrismaを呼び出す
- ClientからDBへ直接接続する
- Productionで`prisma migrate dev`を実行する
- Production DBをDevelopment / Stagingで使用する
- Secretをコードへハードコードする
- SecretをGitへCommitする
- Server SecretをClientへ渡す
- Edge Runtimeをアプリ全体へ適用する
- ClientだけでAuthorizationを判断する
- Token / Password / Secretをログへ出力する

---

# 28. 実装・デプロイ時のDefinition of Done

## 28.1 アプリケーション

```text
[ ] 要件定義v2.0を満たす
[ ] 基本設計v2.0と一致する
[ ] 詳細設計v2.0と一致する
[ ] DB設計と一致する
[ ] Server Actionsが仕様どおり
[ ] ValidationがServer側でも実行される
[ ] Error Codeが仕様どおり
[ ] Testが通過する
```

## 28.2 インフラ

```text
[ ] Vercel Project
[ ] Development / Preview / Staging / Production
[ ] Development DB
[ ] Staging DB
[ ] Production DB
[ ] Environment Variables分離
[ ] GitHub CI
[ ] Prisma Migration
[ ] OAuth環境分離
[ ] Domain / HTTPS
[ ] Error Monitoring
[ ] Backup
[ ] Rollback手順
[ ] Smoke Test
```

---

# 29. Geminiへの実装ルール

Geminiは本書を実装仕様として使用する。

実装時に仕様にない機能を独自追加してはならない。

仕様上不明な点が見つかった場合は、推測で実装せず、以下の優先順位で確認する。

```text
要件定義
 ↓
基本設計
 ↓
詳細設計
 ↓
本書
 ↓
ユーザー確認
```

既存仕様と矛盾する実装案を採用してはならない。

## 29.1 実装単位

一度にアプリ全体を実装せず、以下の単位で実装する。

```text
1. Project / Infrastructure Base
2. Authentication
3. Database / Prisma
4. Master Data
5. Schedule CRUD
6. ScheduleItem
7. Fixed Time / EventTimeSlot
8. AccessMethod
9. Validation / Conflict Detection
10. UI / Responsive
11. Admin
12. Test
13. Preview Deploy
14. Staging
15. Production
```

各単位でテストを実施し、既存機能を壊していないことを確認してから次へ進む。

---

# 30. 最終設計体系

```text
01 要件定義 v2.0
        ↓
02 基本設計 v2.0
        ↓
03 詳細設計 v2.0
        ↓
04 インフラ・運用設計 v1.1
        ↓
05 実装仕様書 v2.1 ← 本書
        ↓
06 Gemini実装
        ↓
07 CI / Preview
        ↓
08 Staging
        ↓
09 Production
```

本書v2.1は、アプリケーション実装仕様と本番インフラ制約を統合した「Gemini実装投入用の統合仕様書」とする。
