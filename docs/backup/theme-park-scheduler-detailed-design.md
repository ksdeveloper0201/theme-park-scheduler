# テーマパーク・スケジューラー 詳細設計書

- 文書バージョン: v1.0
- 対応基本設計: v1.0
- 作成日: 2026-08-21
- 対象: MVP
- 想定実装: Next.js App Router / TypeScript / Auth.js / Prisma / PostgreSQL / Zod / React Hook Form / shadcn/ui / Tailwind CSS / dnd-kit
- 実装担当想定: Gemini Coding Agent
- 目的: Geminiが追加の設計判断を極力必要とせず実装できる粒度まで仕様を固定する

---

# 1. 実装ルール

- TypeScript strict modeを有効化する。
- DBアクセスはPrismaを使用する。
- UIからPrismaを直接呼び出さない。
- 書き込み処理はServer Action経由とする。
- Server Actionでは必ず認証・認可・Zod検証を行う。
- ビジネスルールはService Layerに集約する。
- テーマパーク名によるハードコード分岐を行わない。
- エラーをUIへ生の例外として返さない。
- Secretsや個人情報をログへ出力しない。

---

# 2. ディレクトリ構成

```text
src/
├── app/
│   ├── (auth)/login/page.tsx
│   ├── (main)/
│   │   ├── page.tsx
│   │   ├── schedules/
│   │   │   ├── page.tsx
│   │   │   ├── new/page.tsx
│   │   │   └── [id]/
│   │   │       ├── page.tsx
│   │   │       ├── edit/page.tsx
│   │   │       └── items/new/page.tsx
│   │   └── account/page.tsx
│   ├── admin/
│   │   ├── page.tsx
│   │   ├── parks/
│   │   └── facilities/
│   └── api/auth/[...nextauth]/route.ts
├── actions/
│   ├── schedule.actions.ts
│   ├── schedule-item.actions.ts
│   └── admin.actions.ts
├── components/
│   ├── layout/
│   ├── schedule/
│   ├── schedule-item/
│   ├── park/
│   └── ui/
├── lib/
│   ├── auth.ts
│   ├── prisma.ts
│   ├── errors.ts
│   ├── result.ts
│   ├── permissions.ts
│   └── validations/
├── services/
│   ├── schedule.service.ts
│   ├── schedule-item.service.ts
│   ├── park.service.ts
│   ├── facility.service.ts
│   └── access-method.service.ts
└── types/
    └── index.ts

prisma/
├── schema.prisma
└── seed.ts
```

---

# 3. DB詳細設計

## 3.1 Enum

```prisma
enum UserRole {
  USER
  ADMIN
}

enum ScheduleStatus {
  PLANNING
  CONFIRMED
  COMPLETED
}

enum ScheduleItemType {
  ATTRACTION
  SHOW
  PARADE
  MEAL
  RESTAURANT
  SHOP
  CHARACTER_GREETING
  REST
  OTHER
}

enum EventType {
  SHOW
  PARADE
  CHARACTER_GREETING
  OTHER
}
```

---

## 3.2 User

Auth.jsの標準Userにroleを追加する。

```prisma
model User {
  id            String     @id @default(cuid())
  name          String?
  email         String?    @unique
  emailVerified DateTime?
  image         String?
  role          UserRole   @default(USER)
  createdAt     DateTime   @default(now())
  updatedAt     DateTime   @updatedAt

  schedules     Schedule[]
  accounts      Account[]
  sessions      Session[]
}
```

Auth.js Adapterを利用する場合、Account / Session / VerificationToken等の標準モデルも追加する。

---

## 3.3 ThemePark

```prisma
model ThemePark {
  id             String              @id @default(cuid())
  name           String
  country        String              @default("JP")
  timezone       String              @default("Asia/Tokyo")
  isActive       Boolean             @default(true)
  createdAt      DateTime            @default(now())
  updatedAt      DateTime            @updatedAt

  areas          ParkArea[]
  attractions    Attraction[]
  events         Event[]
  restaurants    Restaurant[]
  accessMethods  AccessMethod[]
  operatingHours ParkOperatingHour[]
  schedules      Schedule[]

  @@index([isActive])
}
```

---

## 3.4 ParkArea

```prisma
model ParkArea {
  id           String       @id @default(cuid())
  parkId       String
  name         String
  isActive     Boolean      @default(true)
  createdAt    DateTime     @default(now())
  updatedAt    DateTime     @updatedAt

  park         ThemePark    @relation(fields: [parkId], references: [id], onDelete: Restrict)
  attractions  Attraction[]
  events       Event[]
  restaurants  Restaurant[]

  @@index([parkId])
  @@index([parkId, isActive])
}
```

---

## 3.5 Attraction

```prisma
model Attraction {
  id                     String          @id @default(cuid())
  parkId                 String
  areaId                 String?
  name                   String
  description            String?
  defaultDurationMinutes Int             @default(30)
  isActive               Boolean         @default(true)
  createdAt              DateTime        @default(now())
  updatedAt              DateTime        @updatedAt

  park                   ThemePark       @relation(fields: [parkId], references: [id], onDelete: Restrict)
  area                   ParkArea?       @relation(fields: [areaId], references: [id], onDelete: SetNull)
  scheduleItems          ScheduleItem[]

  @@index([parkId])
  @@index([areaId])
  @@index([parkId, isActive])
}
```

---

## 3.6 Event

Eventマスターと実際の公演枠を分離する。

```prisma
model Event {
  id                     String          @id @default(cuid())
  parkId                 String
  areaId                 String?
  name                   String
  type                   EventType
  description            String?
  fixedTime              Boolean         @default(false)
  defaultDurationMinutes Int             @default(30)
  isActive               Boolean         @default(true)
  createdAt              DateTime        @default(now())
  updatedAt              DateTime        @updatedAt

  park                   ThemePark       @relation(fields: [parkId], references: [id], onDelete: Restrict)
  area                   ParkArea?       @relation(fields: [areaId], references: [id], onDelete: SetNull)
  timeSlots              EventTimeSlot[]
  scheduleItems          ScheduleItem[]

  @@index([parkId])
  @@index([areaId])
  @@index([parkId, type, isActive])
}
```

---

## 3.7 EventTimeSlot

ショー・パレード等の具体的な公演時間を管理する。

```prisma
model EventTimeSlot {
  id          String         @id @default(cuid())
  eventId     String
  date        DateTime       @db.Date
  startAt     DateTime
  endAt       DateTime
  isActive    Boolean        @default(true)
  createdAt   DateTime       @default(now())
  updatedAt   DateTime       @updatedAt

  event       Event          @relation(fields: [eventId], references: [id], onDelete: Cascade)
  items       ScheduleItem[]

  @@index([eventId, date])
  @@index([date, startAt])
}
```

---

## 3.8 Restaurant

```prisma
model Restaurant {
  id                     String          @id @default(cuid())
  parkId                 String
  areaId                 String?
  name                   String
  description            String?
  defaultDurationMinutes Int             @default(60)
  isActive               Boolean         @default(true)
  createdAt              DateTime        @default(now())
  updatedAt              DateTime        @updatedAt

  park                   ThemePark       @relation(fields: [parkId], references: [id], onDelete: Restrict)
  area                   ParkArea?       @relation(fields: [areaId], references: [id], onDelete: SetNull)
  scheduleItems          ScheduleItem[]

  @@index([parkId])
  @@index([areaId])
  @@index([parkId, isActive])
}
```

---

## 3.9 AccessMethod

DPA・プライオリティパス等の利用方式。

```prisma
model AccessMethod {
  id            String         @id @default(cuid())
  parkId        String
  code          String
  name          String
  description   String?
  isActive      Boolean        @default(true)
  createdAt     DateTime       @default(now())
  updatedAt     DateTime       @updatedAt

  park          ThemePark      @relation(fields: [parkId], references: [id], onDelete: Restrict)
  scheduleItems ScheduleItem[]

  @@unique([parkId, code])
  @@index([parkId, isActive])
}
```

初期候補:

```text
STANDBY
DPA
PRIORITY_PASS
STANDBY_PASS
ENTRY_RECEPTION
PRIORITY_SEATING
MOBILE_ORDER
OTHER
```

---

## 3.10 ParkOperatingHour

```prisma
model ParkOperatingHour {
  id        String    @id @default(cuid())
  parkId    String
  date      DateTime  @db.Date
  openAt    DateTime
  closeAt   DateTime
  createdAt DateTime  @default(now())
  updatedAt DateTime  @updatedAt

  park      ThemePark @relation(fields: [parkId], references: [id], onDelete: Cascade)

  @@unique([parkId, date])
  @@index([date])
}
```

---

## 3.11 Schedule

```prisma
model Schedule {
  id        String         @id @default(cuid())
  userId    String
  parkId    String
  date      DateTime       @db.Date
  title     String
  status    ScheduleStatus @default(PLANNING)
  createdAt DateTime       @default(now())
  updatedAt DateTime       @updatedAt

  user      User           @relation(fields: [userId], references: [id], onDelete: Cascade)
  park      ThemePark      @relation(fields: [parkId], references: [id], onDelete: Restrict)
  items     ScheduleItem[]

  @@index([userId, date])
  @@index([userId, updatedAt])
  @@index([parkId, date])
}
```

---

## 3.12 ScheduleItem

```prisma
model ScheduleItem {
  id              String           @id @default(cuid())
  scheduleId      String
  type            ScheduleItemType
  title           String
  attractionId    String?
  eventId         String?
  eventTimeSlotId String?
  restaurantId    String?
  accessMethodId  String?
  startAt         DateTime
  endAt           DateTime
  fixedTime       Boolean          @default(false)
  notes           String?
  sortOrder       Int              @default(0)
  createdAt       DateTime         @default(now())
  updatedAt       DateTime         @updatedAt

  schedule        Schedule         @relation(fields: [scheduleId], references: [id], onDelete: Cascade)
  attraction      Attraction?      @relation(fields: [attractionId], references: [id], onDelete: Restrict)
  event           Event?           @relation(fields: [eventId], references: [id], onDelete: Restrict)
  eventTimeSlot   EventTimeSlot?   @relation(fields: [eventTimeSlotId], references: [id], onDelete: Restrict)
  restaurant      Restaurant?      @relation(fields: [restaurantId], references: [id], onDelete: Restrict)
  accessMethod    AccessMethod?    @relation(fields: [accessMethodId], references: [id], onDelete: Restrict)

  @@index([scheduleId, startAt])
  @@index([scheduleId, sortOrder])
  @@index([attractionId])
  @@index([eventId])
  @@index([eventTimeSlotId])
  @@index([restaurantId])
}
```

---

# 4. DB整合性ルール

DBだけでは表現しきれない条件をService Layerで保証する。

## 4.1 ATTRACTION

必須:

```text
attractionId
startAt
endAt
```

`eventId`、`eventTimeSlotId`、`restaurantId`はnull。

## 4.2 SHOW / PARADE / CHARACTER_GREETING

必須:

```text
eventId
eventTimeSlotId
startAt
endAt
```

`eventTimeSlot.eventId === eventId` を必須とする。

## 4.3 RESTAURANT

`restaurantId`必須。

## 4.4 MEAL

`restaurantId`は任意。

## 4.5 REST / SHOP / OTHER

施設参照は任意。

---

# 5. DB削除方針

| データ | 方針 |
|---|---|
| User | Cascade |
| Schedule | Cascade |
| ScheduleItem | Cascade |
| ThemePark | Restrict |
| ParkArea | SetNull / Restrict |
| Attraction | Restrict |
| Event | Restrict |
| Restaurant | Restrict |
| AccessMethod | Restrict |
| EventTimeSlot | Cascade |
| ParkOperatingHour | Cascade |

マスターデータは原則物理削除せず`isActive=false`とする。

---

# 6. Seed

開発環境では最低限、

```text
東京ディズニーランド
ユニバーサル・スタジオ・ジャパン
```

をThemeParkとして登録する。

各Parkについて動作確認用の、

- Area
- Attraction
- Event
- EventTimeSlot
- Restaurant
- AccessMethod
- OperatingHour

を少数登録する。

大量の実在データをMVPのSeedへハードコードしない。

---

# 7. 共通Result

```typescript
export type ActionResult<T> =
  | {
      success: true;
      data: T;
    }
  | {
      success: false;
      error: {
        code: ErrorCode;
        message: string;
        fieldErrors?: Record<string, string[]>;
      };
    };
```

ErrorCode:

```typescript
export const ErrorCode = {
  AUTHENTICATION_ERROR: "AUTHENTICATION_ERROR",
  AUTHORIZATION_ERROR: "AUTHORIZATION_ERROR",
  VALIDATION_ERROR: "VALIDATION_ERROR",
  NOT_FOUND_ERROR: "NOT_FOUND_ERROR",
  CONFLICT_ERROR: "CONFLICT_ERROR",
  BUSINESS_RULE_ERROR: "BUSINESS_RULE_ERROR",
  DATABASE_ERROR: "DATABASE_ERROR",
  INTERNAL_ERROR: "INTERNAL_ERROR",
} as const;
```

---

# 8. Zod

## 8.1 Schedule作成

```typescript
const createScheduleSchema = z.object({
  parkId: z.string().min(1),
  date: z.coerce.date(),
  title: z.string().trim().min(1).max(100),
});
```

## 8.2 Schedule更新

```typescript
const updateScheduleSchema = z.object({
  scheduleId: z.string().min(1),
  parkId: z.string().min(1),
  date: z.coerce.date(),
  title: z.string().trim().min(1).max(100),
  status: z.enum(["PLANNING", "CONFIRMED", "COMPLETED"]),
});
```

## 8.3 ScheduleItem共通

```typescript
const scheduleItemBaseSchema = z.object({
  scheduleId: z.string().min(1),
  type: z.enum([
    "ATTRACTION",
    "SHOW",
    "PARADE",
    "MEAL",
    "RESTAURANT",
    "SHOP",
    "CHARACTER_GREETING",
    "REST",
    "OTHER",
  ]),
  title: z.string().trim().min(1).max(100),
  startAt: z.coerce.date(),
  endAt: z.coerce.date(),
  notes: z.string().max(1000).optional(),
});
```

`startAt < endAt`をrefineで検証する。

ScheduleItemのtypeごとの参照先はdiscriminated unionで型安全にする。

---

# 9. 時間重複

重複条件:

```text
A.startAt < B.endAt
AND
A.endAt > B.startAt
```

境界一致は重複なし。

```text
09:00-10:00
10:00-11:00
```

は重複しない。

通常予定同士の重複はWarningとして扱う。

固定予定との重複は保存不可。

---

# 10. 営業時間

原則:

```text
openAt <= startAt
AND
endAt <= closeAt
```

ParkOperatingHourが存在する場合にチェックする。

ParkOperatingHourが未登録の場合はMVPでは保存可能とする。

---

# 11. 固定時間Event

以下を全て満たす。

```text
Event存在
↓
Event.fixedTime = true
↓
EventTimeSlot存在
↓
EventTimeSlot.eventId = Event.id
↓
Schedule.date = EventTimeSlot.date
↓
ScheduleItem.startAt = EventTimeSlot.startAt
↓
ScheduleItem.endAt = EventTimeSlot.endAt
```

固定時間イベントの自由な時刻編集は禁止する。

---

# 12. AccessMethod

AccessMethod指定時:

```text
存在する
AND
isActive = true
AND
parkId = Schedule.parkId
```

を満たす。

MVPではDPAやPRIORITY_PASSを「利用予定」として記録する。

購入・取得・公式アプリ操作・リアルタイム在庫取得は実装しない。

---

# 13. Server Actions

## Schedule

```text
createSchedule
updateSchedule
deleteSchedule
getSchedules
getSchedule
updateScheduleStatus
```

## ScheduleItem

```text
createScheduleItem
updateScheduleItem
deleteScheduleItem
reorderScheduleItems
```

## Master

```text
getThemeParks
getParkAreas
getAttractions
getEvents
getEventTimeSlots
getRestaurants
getAccessMethods
getParkOperatingHours
```

## Admin

```text
createThemePark
updateThemePark
createParkArea
updateParkArea
createAttraction
updateAttraction
createEvent
updateEvent
createEventTimeSlot
updateEventTimeSlot
createRestaurant
updateRestaurant
createAccessMethod
updateAccessMethod
updateParkOperatingHour
```

---

# 14. Server Action共通フロー

```text
Session取得
 ↓
認証確認
 ↓
Zod Validation
 ↓
Authorization
 ↓
対象データ存在確認
 ↓
Domain Validation
 ↓
Service
 ↓
Prisma
 ↓
revalidatePath
 ↓
ActionResult
```

---

# 15. createSchedule

Input:

```typescript
{
  parkId: string;
  date: Date | string;
  title: string;
}
```

処理:

1. Session取得
2. 未認証ならAUTHENTICATION_ERROR
3. Zod検証
4. ThemePark存在確認
5. ThemePark.isActive確認
6. Schedule作成
7. `/schedules`をrevalidate
8. IDを返却

Result:

```typescript
ActionResult<{ id: string }>
```

---

# 16. updateSchedule

処理:

1. Session
2. Validation
3. Schedule取得
4. 所有者確認
5. Park確認
6. 日付変更の場合、既存Itemの整合性確認
7. Update
8. revalidate
9. Result返却

---

# 17. deleteSchedule

処理:

1. Session
2. Schedule取得
3. 所有者確認
4. Delete
5. CascadeでScheduleItem削除
6. revalidate

---

# 18. getSchedule

取得:

```text
Schedule
 ├─ ThemePark
 └─ ScheduleItem
     ├─ Attraction
     ├─ Event
     ├─ EventTimeSlot
     ├─ Restaurant
     └─ AccessMethod
```

所有者チェックを行う。

---

# 19. createScheduleItem

処理:

```text
Session
 ↓
Validation
 ↓
Schedule取得
 ↓
所有者確認
 ↓
対象Master取得
 ↓
Park所属確認
 ↓
type/参照先整合性
 ↓
固定時間
 ↓
営業時間
 ↓
重複
 ↓
保存
 ↓
revalidate
```

---

# 20. updateScheduleItem

createと同じ検証を行う。

重複チェックでは更新対象自身を除外する。

---

# 21. deleteScheduleItem

1. Session
2. ScheduleItem取得
3. Schedule所有者確認
4. Delete
5. revalidate

---

# 22. reorderScheduleItems

Input:

```typescript
{
  scheduleId: string;
  itemIds: string[];
}
```

検証:

- 全IDが対象Schedule所属
- 重複IDなし
- 対象Scheduleの全Itemを網羅

Transaction内で0から再採番する。

---

# 23. Authorization

Schedule操作:

```text
schedule.userId === session.user.id
```

Admin操作:

```text
session.user.role === "ADMIN"
```

クライアントから送られたuserIdを認可判定に使用しない。

---

# 24. 画面コンポーネント

## Schedule一覧

```text
ScheduleListPage
 ├─ ScheduleHeader
 ├─ ScheduleList
 │   └─ ScheduleCard
 ├─ EmptyState
 └─ LoadingState
```

## Schedule詳細

```text
ScheduleDetailPage
 ├─ ScheduleHeader
 ├─ Timeline
 │   ├─ TimelineItem
 │   └─ FreeTimeBlock
 ├─ AddScheduleItemButton
 └─ ScheduleActionMenu
```

## 予定登録

```text
ScheduleItemForm
 ├─ ItemTypeSelect
 ├─ FacilitySelect
 ├─ AccessMethodSelect
 ├─ EventTimeSlotSelect
 ├─ StartTimeInput
 ├─ EndTimeInput
 ├─ NotesInput
 └─ SubmitButton
```

---

# 25. 予定登録UI

## ATTRACTION

```text
AttractionSelect
AccessMethodSelect
StartTime
EndTime
```

## SHOW / PARADE / CHARACTER_GREETING

```text
EventSelect
EventTimeSlotSelect
AccessMethodSelect
```

固定イベントではStart/Endをreadonlyにする。

## RESTAURANT

```text
RestaurantSelect
StartTime
EndTime
```

## MEAL

```text
RestaurantSelect optional
StartTime
EndTime
```

## REST / SHOP / OTHER

```text
Title
StartTime
EndTime
Notes
```

---

# 26. ドラッグ＆ドロップ

dnd-kitを利用する。

通常予定:

- 並び替え可能
- 時刻変更可能

固定時間イベント:

- 時刻変更不可
- 固定枠外への移動不可

実装コストが過大な場合でも、独自仕様へ変更せずPhase 2延期を選択する。

---

# 27. Schedule日付変更

日付変更時に既存ScheduleItemを自動移動しない。

既存Itemが新日付と不整合になる場合は変更を拒否する。

---

# 28. Schedule状態

```text
PLANNING → CONFIRMED → COMPLETED
```

MVPではCONFIRMEDも編集可能。

COMPLETEDは履歴として閲覧可能とし、編集は原則禁止する。

状態遷移の不正な逆戻りはService Layerで拒否する。

---

# 29. タイムライン

表示順:

```text
startAt ASC
sortOrder ASC
```

同一startAtの場合のみsortOrderを使用。

空き時間はFreeTimeBlockとして表示する。

---

# 30. sortOrder

初期:

```text
0, 1, 2, 3...
```

並び替え時は対象Schedule内で0から再採番する。

---

# 31. タイムゾーン

ThemePark.timezoneを基準とする。

日本のテーマパーク:

```text
Asia/Tokyo
```

DBではDateTimeを保存し、表示時にThemePark timezoneへ変換する。

Schedule.dateは`@db.Date`で時間を持たない。

---

# 32. 認証必須ページ

```text
/
/schedules/*
/account
/admin/*
```

未認証ユーザーは/loginへ誘導する。

Server Actionでも必ず再認証する。

---

# 33. エラー仕様

| Code | 用途 | UIメッセージ |
|---|---|---|
| AUTHENTICATION_ERROR | 未ログイン | ログインが必要です。 |
| AUTHORIZATION_ERROR | 権限不足 | この操作を実行する権限がありません。 |
| VALIDATION_ERROR | 入力不正 | 入力内容を確認してください。 |
| NOT_FOUND_ERROR | 対象なし | 指定されたデータが見つかりません。 |
| CONFLICT_ERROR | 時間重複等 | 他の予定と時間が重複しています。 |
| BUSINESS_RULE_ERROR | 固定時間等 | この操作は実行できません。 |
| DATABASE_ERROR | DB障害 | データの保存に失敗しました。時間をおいて再度お試しください。 |
| INTERNAL_ERROR | 想定外 | 予期しないエラーが発生しました。 |

内部詳細はログにのみ記録する。

---

# 34. UI状態

各画面で以下を実装する。

```text
Initial
Loading
Success
Empty
Error
Submitting
```

Submit中はボタンをdisabledにして二重送信を防止する。

---

# 35. 削除確認

Schedule削除:

```text
このスケジュールを削除しますか？

登録されている予定もすべて削除されます。

[キャンセル] [削除]
```

ScheduleItem削除:

```text
この予定を削除しますか？

[キャンセル] [削除]
```

---

# 36. キャッシュ・再検証

Schedule更新後:

```text
/schedules
/schedules/[id]
```

を必要に応じてrevalidateする。

マスターデータは読み取り中心のため、必要に応じてNext.jsのcache機構を使用する。

---

# 37. API

MVPでは独立REST APIを作成しない。

```text
Web
 ↓
Server Actions
 ↓
Service
 ↓
Prisma
```

将来:

```text
REST API
 ↓
Service
 ↓
Prisma
```

とする。

---

# 38. Google Calendar

MVP対象外。

将来ScheduleItemから以下をCalendar Eventへ変換する。

```text
title
startAt
endAt
notes
location
```

locationはMVPでは必須DBカラムにしない。

---

# 39. セキュリティ

- Server Actionで認証
- Server Actionで認可
- Zodで入力検証
- Prismaを使用
- SecretをClient Componentへ渡さない
- DATABASE_URLをNEXT_PUBLIC_にしない
- 個人情報・Token・パスワード等をログ出力しない

---

# 40. テスト

## Unit

- Zod
- 時間重複
- 営業時間
- 固定時間
- 所属チェック
- 状態遷移
- sortOrder

## Server Action

- 未認証
- 権限不足
- 不正入力
- 存在しないID
- 正常CRUD

## E2E

```text
ログイン
 ↓
Schedule作成
 ↓
Item追加
 ↓
詳細確認
 ↓
Item編集
 ↓
Item削除
 ↓
Schedule削除
```

---

# 41. 重要テストケース

| ID | テスト |
|---|---|
| TC-001 | 通常予定を登録できる |
| TC-002 | 固定時間Eventを正しい時間枠に登録できる |
| TC-003 | 固定時間Eventの時間を自由変更できない |
| TC-004 | 固定Eventと通常予定の重複を拒否する |
| TC-005 | 通常予定同士の重複で警告する |
| TC-006 | Disney ScheduleへUSJ施設を登録できない |
| TC-007 | 他ユーザーのScheduleを取得できない |
| TC-008 | USERがAdmin Actionを実行できない |
| TC-009 | 営業時間外の予定を登録できない |
| TC-010 | EventTimeSlotとScheduleの日付が異なる場合登録できない |
| TC-011 | 不正なtypeと参照IDの組み合わせを拒否する |
| TC-012 | AccessMethodのparkIdがScheduleと異なる場合拒否する |
| TC-013 | 更新対象自身を重複判定から除外する |
| TC-014 | sortOrderをTransactionで再採番する |
| TC-015 | 未認証でSchedule画面へアクセスすると/loginへ遷移する |

---

# 42. MVP対象外

- DPA購入・取得
- プライオリティパス自動取得
- 公式アプリ自動操作
- リアルタイム待ち時間API
- Google Calendar連携
- ネイティブアプリ
- AI自動スケジュール生成
- エリア間移動時間自動計算
- 複数人共同編集
- SNS共有
- 課金機能

---

# 43. 将来拡張

## DPA / Priority Pass取得状態

将来的に専用モデルを追加する。

```text
AccessReservation
- id
- scheduleItemId
- method
- status
- acquiredAt
- expiresAt
```

## 待ち時間

```text
AttractionWaitTime
```

## 移動時間

```text
AreaTravelTime
- fromAreaId
- toAreaId
- durationMinutes
```

## AI

```text
ScheduleGenerationRequest
ScheduleGenerationResult
```

## Google Calendar

```text
GoogleCalendarConnection
```

---

# 44. 実装順序

```text
Phase 1  プロジェクト初期設定
    ↓
Phase 2  Prisma / Migration / Seed
    ↓
Phase 3  Auth.js
    ↓
Phase 4  Result / Error / Validation
    ↓
Phase 5  Master Data
    ↓
Phase 6  Schedule CRUD
    ↓
Phase 7  ScheduleItem CRUD
    ↓
Phase 8  時間・固定時間・重複Validation
    ↓
Phase 9  タイムラインUI
    ↓
Phase 10 Admin
    ↓
Phase 11 Test
    ↓
Phase 12 UI/UX改善
```

---

# 45. Geminiへの実装指示

Geminiは本書を実装仕様として扱う。

仕様不足を発見した場合:

1. 既存仕様から合理的に導出できる場合は既存仕様を優先する。
2. 実装上必須で仕様に存在しない場合は変更候補として明示する。
3. 破壊的変更を独断で行わない。
4. MVP対象外を実装しない。
5. テーマパーク固有条件をハードコードしない。
6. Service Layerを経由せずDB操作しない。

---

# 46. 基本設計からの追加事項

詳細設計では、基本設計を実装可能にするため以下を追加した。

## EventTimeSlot

Eventだけでは同一イベントの複数公演時間を表現できないため追加。

```text
Event
 └─ EventTimeSlot
```

## ScheduleItem.eventTimeSlotId

固定時間イベントを具体的な公演枠へ紐付けるため追加。

## EventTimeSlotとScheduleのdate整合性

固定イベントはScheduleと同一日付の公演枠だけ選択可能。

---

# 47. 完了条件

- Prismaモデルが定義済み
- Enumが定義済み
- Relationが定義済み
- Index / Uniqueが定義済み
- Delete方針が定義済み
- ScheduleItem type別ルールが定義済み
- EventTimeSlotが定義済み
- AccessMethodが定義済み
- Zod方針が定義済み
- Server Action責務が定義済み
- Service責務が定義済み
- Error形式が定義済み
- 重複ルールが定義済み
- 固定時間ルールが定義済み
- 営業時間ルールが定義済み
- 認証・認可ルールが定義済み
- UIコンポーネント構成が定義済み
- テスト方針が定義済み
- Geminiへの実装ルールが定義済み

---

# 48. 次工程

詳細設計後は実装へ移行する。

```text
要件定義
 ↓
基本設計
 ↓
詳細設計 ← 本書
 ↓
Prisma Schema最終確認
 ↓
プロジェクト初期化
 ↓
Migration / Seed
 ↓
Auth.js
 ↓
Service / Server Actions
 ↓
UI
 ↓
Test
```

実装開始前に基本設計書と本詳細設計書の整合性を確認する。
