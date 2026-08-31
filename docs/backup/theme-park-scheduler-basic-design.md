# テーマパーク・スケジューラー 基本設計書

- 文書バージョン: v1.0
- 対応要件定義: v1.0
- 作成日: 2026-08-21
- 対象: MVP
- 想定技術: Next.js / TypeScript / Auth.js / Prisma / PostgreSQL / Zod / React Hook Form / shadcn/ui / Tailwind CSS
- 目的: 要件定義をシステム構成・機能構成・データ構造・画面構成へ落とし込み、詳細設計と実装の基準とする

---

# 1. 基本設計の目的

本書では、要件定義で定義したテーマパーク・スケジューラーを実現するためのシステム全体構成を定義する。

本書では「どのような構造で実現するか」を定義し、具体的なコード、完全なPrisma Schema、Server Actionの詳細な引数・戻り値、細かなバリデーションルール等は詳細設計で定義する。

仕様に存在しない機能を実装時に独自追加しない。

---

# 2. システム概要

テーマパークへの来園日に対して、アトラクション、ショー、パレード、食事、休憩等を時間軸に沿って配置し、1日の行動計画を作成・保存・確認できるWebアプリとする。

DPA、プライオリティパス等のテーマパーク固有の利用方式は `AccessMethod` として抽象化し、サービス変更やテーマパーク追加に対応可能な構造とする。

---

# 3. システム構成

```text
Web Browser
    ↓ HTTPS
Next.js App Router
    ├─ Server Components
    ├─ Client Components
    └─ Server Actions
             ↓
       Service Layer
             ↓
          Prisma
             ↓
       PostgreSQL

Auth.js
  └─ Authentication / Session
```

## 3.1 レイヤー

### Presentation Layer

- 画面表示
- ユーザー入力
- UI状態管理
- Server Action呼び出し

DBへ直接アクセスしない。

### Server Action Layer

- Session取得
- 認証・認可確認
- Zodによる入力検証
- Service呼び出し
- 結果返却
- 必要に応じた再検証

### Service Layer

- ビジネスロジック
- Schedule整合性
- 時間重複
- 固定時間制約
- 営業時間
- テーマパーク所属チェック
- 所有者チェック
- DB処理の組み合わせ

UIに依存しない。

### Data Access Layer

Prisma経由でPostgreSQLへアクセスする。

---

# 4. 認証・認可

## 4.1 認証

Auth.jsを使用する。

## 4.2 ユーザーロール

```text
USER
ADMIN
```

`User.role` で管理する。

## 4.3 一般ユーザー

- 自分のSchedule作成
- 自分のSchedule閲覧
- 自分のSchedule編集
- 自分のSchedule削除

## 4.4 管理者

- マスターデータ管理
- 営業時間管理
- 管理画面利用

## 4.5 認可

Schedule操作時は、対象Scheduleの `userId` がログインユーザーのIDと一致することをServer側で確認する。

クライアントから送られたユーザーIDを信頼しない。

---

# 5. ドメインモデル

```text
User
 └─ Schedule
      └─ ScheduleItem
           ├─ Attraction
           ├─ Event
           ├─ Restaurant
           └─ AccessMethod

ThemePark
 ├─ ParkArea
 ├─ Attraction
 ├─ Event
 ├─ Restaurant
 ├─ AccessMethod
 └─ ParkOperatingHour
```

---

# 6. DB基本設計

## 6.1 User

```text
User
- id
- name
- email
- image
- role
- createdAt
- updatedAt
```

`role`:

```text
USER
ADMIN
```

Auth.jsが必要とする認証関連テーブルはAuth.jsの採用方式に合わせて追加する。

---

## 6.2 ThemePark

```text
ThemePark
- id
- name
- country
- timezone
- isActive
- createdAt
- updatedAt
```

テーマパーク名をコードへハードコードしない。

---

## 6.3 ParkArea

```text
ParkArea
- id
- parkId
- name
- isActive
- createdAt
- updatedAt
```

Relation:

```text
ThemePark 1 ─── N ParkArea
```

---

## 6.4 Attraction

```text
Attraction
- id
- parkId
- areaId
- name
- description
- defaultDurationMinutes
- isActive
- createdAt
- updatedAt
```

Relation:

```text
ThemePark 1 ─── N Attraction
ParkArea  1 ─── N Attraction
```

---

## 6.5 Event

ショー、パレード、キャラクターグリーティング等。

```text
Event
- id
- parkId
- areaId
- name
- type
- description
- fixedTime
- defaultDurationMinutes
- isActive
- createdAt
- updatedAt
```

`type`:

```text
SHOW
PARADE
CHARACTER_GREETING
OTHER
```

---

## 6.6 Restaurant

```text
Restaurant
- id
- parkId
- areaId
- name
- description
- defaultDurationMinutes
- isActive
- createdAt
- updatedAt
```

---

## 6.7 AccessMethod

施設・イベントの利用方式。

```text
AccessMethod
- id
- parkId
- code
- name
- description
- isActive
- createdAt
- updatedAt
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

AccessMethodはThemeParkに紐付け、テーマパークごとに利用可能な方式を管理する。

---

## 6.8 ParkOperatingHour

```text
ParkOperatingHour
- id
- parkId
- date
- openAt
- closeAt
- createdAt
- updatedAt
```

同一テーマパーク・同一日付は原則1件。

---

## 6.9 Schedule

```text
Schedule
- id
- userId
- parkId
- date
- title
- status
- createdAt
- updatedAt
```

`status`:

```text
PLANNING
CONFIRMED
COMPLETED
```

Relation:

```text
User      1 ─── N Schedule
ThemePark 1 ─── N Schedule
Schedule  1 ─── N ScheduleItem
```

---

## 6.10 ScheduleItem

Scheduleの中心モデル。

```text
ScheduleItem
- id
- scheduleId
- type
- title
- attractionId
- eventId
- restaurantId
- accessMethodId
- startAt
- endAt
- fixedTime
- notes
- sortOrder
- createdAt
- updatedAt
```

`type`:

```text
ATTRACTION
SHOW
PARADE
MEAL
RESTAURANT
SHOP
CHARACTER_GREETING
REST
OTHER
```

### typeと参照先

| type | 参照先 |
|---|---|
| ATTRACTION | attractionId |
| SHOW | eventId |
| PARADE | eventId |
| CHARACTER_GREETING | eventId |
| MEAL | restaurantId 任意 |
| RESTAURANT | restaurantId |
| SHOP | なし |
| REST | なし |
| OTHER | なし |

詳細なRequired/Nullable条件は詳細設計で確定する。

---

# 7. ScheduleItemの時間モデル

DBには `startAt` と `endAt` を保存する。

所要時間は原則、

```text
endAt - startAt
```

から算出する。

これによりタイムライン表示、重複判定、Google Calendar連携を容易にする。

---

# 8. 固定時間イベント

Eventの `fixedTime=true` を固定時間イベントとする。

例:

```text
Event
パレード
fixedTime = true

ScheduleItem
11:30 - 12:00
fixedTime = true
```

基本ルール:

- 固定時間イベントの時刻は自由変更不可
- 指定された時間枠にのみ配置可能
- 他予定との重複不可
- UI上で固定時間であることを表示

---

# 9. DPA・プライオリティパス等

MVPでは、DPA等を「利用方式を指定した予定」として扱う。

```text
Facility/Event
    ↓
AccessMethod = DPA
    ↓
ScheduleItem
```

MVP対象:

- DPAを選択
- 利用時間を指定
- ScheduleItemとして保存
- タイムライン表示

MVP対象外:

- DPA購入
- DPA取得
- 公式アプリ操作
- リアルタイム在庫取得

将来的に取得状態を管理する場合は、ScheduleItemまたは専用モデルへ状態を追加する。

---

# 10. ER概念図

```text
User
 │
 └── 1:N ── Schedule
              │
              ├── N:1 ── ThemePark
              │
              └── 1:N ── ScheduleItem
                             │
                             ├── N:1 ── Attraction
                             ├── N:1 ── Event
                             ├── N:1 ── Restaurant
                             └── N:1 ── AccessMethod

ThemePark
 ├── 1:N ── ParkArea
 ├── 1:N ── Attraction
 ├── 1:N ── Event
 ├── 1:N ── Restaurant
 ├── 1:N ── AccessMethod
 └── 1:N ── ParkOperatingHour
```

---

# 11. 画面一覧

| ID | 画面 | URL | 認証 |
|---|---|---|---|
| SCR-001 | ログイン | `/login` | 不要 |
| SCR-002 | ホーム | `/` | 必須 |
| SCR-003 | スケジュール一覧 | `/schedules` | 必須 |
| SCR-004 | スケジュール作成 | `/schedules/new` | 必須 |
| SCR-005 | スケジュール詳細 | `/schedules/[id]` | 必須 |
| SCR-006 | スケジュール編集 | `/schedules/[id]/edit` | 必須 |
| SCR-007 | 予定追加 | `/schedules/[id]/items/new` | 必須 |
| SCR-008 | アカウント | `/account` | 必須 |
| SCR-009 | 管理画面 | `/admin` | ADMIN |
| SCR-010 | パーク管理 | `/admin/parks` | ADMIN |
| SCR-011 | 施設管理 | `/admin/facilities` | ADMIN |

---

# 12. 画面基本仕様

## SCR-001 ログイン

目的: Auth.jsによるログイン。

未認証ユーザーが認証必須ページへアクセスした場合はログインへ誘導する。

---

## SCR-002 ホーム

表示:

- 新規スケジュール作成
- 保存済みスケジュール
- 次回来園予定

主要操作:

```text
[新しいスケジュールを作成]
```

---

## SCR-003 スケジュール一覧

表示:

- タイトル
- テーマパーク
- 日付
- ステータス
- 更新日時

操作:

- 詳細
- 編集
- 削除
- 新規作成

---

## SCR-004 スケジュール作成

入力:

- テーマパーク
- 日付
- タイトル

テーマパークは `isActive=true` のものだけ表示する。

作成成功後、スケジュール詳細へ遷移する。

---

## SCR-005 スケジュール詳細

モバイルファーストのタイムラインを表示する。

例:

```text
09:00
入園

09:30
美女と野獣
DPA
10:00まで

11:30
パレード
固定時間
12:00まで

12:30
昼食
```

操作:

- 予定追加
- 予定編集
- 予定削除
- 並び替え
- スケジュール編集
- ステータス変更

---

## SCR-006 スケジュール編集

編集対象:

- タイトル
- 日付
- ステータス

日付変更時には既存ScheduleItemとの整合性を再検証する。

---

## SCR-007 予定追加

入力フロー:

```text
1. 種類
2. 対象
3. 利用方式
4. 時刻
5. メモ
6. 登録
```

### 種類

```text
アトラクション
ショー
パレード
食事
レストラン
ショップ
キャラクターグリーティング
休憩
その他
```

種類に応じて選択可能な対象を変更する。

---

# 13. タイムラインUI

ScheduleItemはカード形式で表示する。

### 通常

```text
09:30
美女と野獣
30分
```

### 固定時間

```text
11:30
パレード
11:30 - 12:00
🔒 固定時間
```

### DPA

```text
10:30
美女と野獣
DPA
10:30 - 11:30
```

隣接予定との間に空き時間がある場合、空き時間として表示する。

---

# 14. ドラッグ＆ドロップ

dnd-kitを使用する。

通常予定:

- 並び替え可能
- 時刻変更可能

固定時間イベント:

- 固定時刻変更不可
- 固定枠外への移動不可

MVPでは、実装コストが過大になる場合はドラッグ＆ドロップをPhase 2へ延期し、時刻編集による並び替えを優先する。

---

# 15. 管理画面

管理対象:

```text
ThemePark
ParkArea
Attraction
Event
Restaurant
AccessMethod
ParkOperatingHour
```

操作:

- 一覧
- 新規作成
- 編集
- 有効/無効切替

マスターデータは原則として物理削除せず `isActive=false` を使用する。

---

# 16. 画面遷移

```text
/login
  ↓
/
  ├── /schedules
  │      ├── /schedules/new
  │      └── /schedules/[id]
  │               ├── /edit
  │               └── /items/new
  │
  └── /account
```

管理者:

```text
/
 ↓
/admin
 ├── /admin/parks
 └── /admin/facilities
```

---

# 17. Schedule状態

```text
PLANNING
   │
   │ 確定
   ▼
CONFIRMED
   │
   │ 完了
   ▼
COMPLETED
```

## PLANNING

- 編集可
- 予定追加可
- 予定削除可

## CONFIRMED

MVPでは編集可能とする。

UI上は「確定済み」と表示する。

## COMPLETED

履歴として閲覧可能とする。

編集可否は詳細設計で確定するが、基本方針として編集制限を設ける。

---

# 18. バリデーション基本方針

バリデーションは以下の順で実施する。

```text
Client UX Validation
        ↓
Zod
        ↓
Server Action
        ↓
Service Business Validation
```

クライアントの検証結果を信頼しない。

Server Actionで必ず再検証する。

---

# 19. 基本バリデーション

## Schedule

- parkId: 必須
- date: 必須・有効な日付
- title: 必須・1〜100文字
- status: 定義済み値のみ

## ScheduleItem

- scheduleId: 必須
- type: 定義済み値のみ
- title: 必須・1〜100文字
- startAt: 有効な日時
- endAt: 有効な日時
- startAt < endAt
- notes: 最大1000文字

---

# 20. 所属チェック

ScheduleのThemeParkと、ScheduleItemの対象データのThemeParkが一致すること。

例:

```text
Schedule.parkId = DISNEY
Attraction.parkId = USJ
```

は登録不可。

AccessMethodについても、

```text
AccessMethod.parkId = Schedule.parkId
```

を必須とする。

---

# 21. 時間重複

### 固定予定との重複

保存不可。

### 通常予定同士の重複

警告表示後、ユーザーが確認した場合は保存可能とする。

---

# 22. 営業時間

ScheduleItemの時間は原則としてParkOperatingHourの営業時間内とする。

営業時間外の場合はエラーとする。

ただし、ParkOperatingHourが登録されていない場合の扱いは詳細設計で明確化する。

---

# 23. Server Actions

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

## Master Read

```text
getThemeParks
getParkAreas
getAttractions
getEvents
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
createRestaurant
updateRestaurant
createAccessMethod
updateAccessMethod
updateParkOperatingHour
```

各Actionの引数、Zod Schema、戻り値、エラーコードは詳細設計で定義する。

---

# 24. Server Action処理フロー

書き込み系Actionは原則以下の順序。

```text
1. Session取得
2. 認証確認
3. Zod Validation
4. Authorization
5. Domain Validation
6. Service呼び出し
7. DB更新
8. revalidatePath
9. Result返却
```

---

# 25. Service Layer

## ScheduleService

- Schedule作成
- Schedule取得
- Schedule更新
- Schedule削除
- 所有者確認
- 状態変更

## ScheduleItemService

- 作成
- 更新
- 削除
- 並び替え
- 重複チェック
- 固定時間チェック
- 営業時間チェック
- 所属チェック

## ParkService

- テーマパーク取得
- エリア取得
- 営業時間取得

## FacilityService

- アトラクション取得
- イベント取得
- レストラン取得

## AccessMethodService

- 利用方式取得
- パークとの関連性確認

---

# 26. エラー分類

```text
AUTHENTICATION_ERROR
AUTHORIZATION_ERROR
VALIDATION_ERROR
NOT_FOUND_ERROR
CONFLICT_ERROR
BUSINESS_RULE_ERROR
DATABASE_ERROR
INTERNAL_ERROR
```

UIにはユーザーが理解できるメッセージを表示し、内部エラー詳細はログへ記録する。

---

# 27. エラー表示

## 未認証

```text
ログインが必要です。
```

## 権限不足

```text
この操作を実行する権限がありません。
```

## 不存在

```text
指定されたデータが見つかりません。
```

## 入力不正

```text
入力内容を確認してください。
```

## 時間重複

```text
他の予定と時間が重複しています。
```

## 固定時間違反

```text
固定時間の予定はこの時間に変更できません。
```

## DBエラー

```text
データの保存に失敗しました。
時間をおいて再度お試しください。
```

## 予期しないエラー

```text
予期しないエラーが発生しました。
```

---

# 28. Result形式

Server Actionの結果は共通Result形式を基本とする。

成功:

```typescript
{
  success: true,
  data: ...
}
```

失敗:

```typescript
{
  success: false,
  error: {
    code: "VALIDATION_ERROR",
    message: "入力内容を確認してください。",
    fieldErrors: ...
  }
}
```

完全な型定義は詳細設計で確定する。

---

# 29. トランザクション

以下ではPrisma Transactionを利用する。

- Scheduleと関連データの同時作成
- ScheduleItemの一括並び替え
- 複数レコードの一括更新
- 複数マスターデータを同時更新する処理

---

# 30. キャッシュ・再検証

マスターデータは必要に応じてキャッシュする。

Schedule更新後は関連ページを再検証する。

主な対象:

```text
/schedules
/schedules/[id]
```

---

# 31. API方針

MVPでは独立REST APIを作成しない。

```text
Web
 ↓
Server Actions
 ↓
Service Layer
 ↓
Prisma
```

とする。

Service LayerをUIから独立させ、将来APIからも同じServiceを呼び出せる構造とする。

---

# 32. 将来API

ネイティブアプリ化時に以下を追加する。

```text
GET    /api/v1/schedules
POST   /api/v1/schedules
GET    /api/v1/schedules/:id
PATCH  /api/v1/schedules/:id
DELETE /api/v1/schedules/:id

POST   /api/v1/schedules/:id/items
PATCH  /api/v1/schedule-items/:id
DELETE /api/v1/schedule-items/:id
```

API仕様はネイティブアプリ化フェーズで詳細設計する。

---

# 33. 外部連携方針

## Google Calendar

MVP対象外。

ScheduleItemの以下をCalendar Eventへ変換できる構造とする。

```text
title
startAt
endAt
notes
location
```

## テーマパーク公式API

MVP対象外。

公式に利用可能なAPIが存在する場合のみ連携を検討する。

非公式APIや利用規約に抵触する取得方法を前提にしない。

---

# 34. モバイルUI

モバイルを最優先する。

```text
Mobile
 ↓
Tablet
 ↓
Desktop
```

Bottom Navigationを基本とする。

```text
ホーム
スケジュール
＋
パーク
アカウント
```

---

# 35. UI状態

各画面で最低限以下を考慮する。

```text
Initial
Loading
Success
Empty
Error
Submitting
```

例:

```text
Schedule List
├── Loading
├── Success
├── Empty
└── Error
```

---

# 36. テーマパーク固有仕様

アプリケーションコードへテーマパーク名による条件分岐を直接追加しない。

避ける例:

```typescript
if (park.name === "東京ディズニーランド") {
  ...
}
```

基本的には、

```text
ThemePark
 ↓
AccessMethod
 ↓
Facility / Event
 ↓
ScheduleItem
```

のデータ駆動で表現する。

複雑なテーマパーク固有ルールが必要になった場合は、将来的に `ParkRule` 等を追加する。

---

# 37. 将来拡張

## AI

将来的に以下をAIへ入力可能にする。

```text
Park
Date
Operating Hours
Desired Attractions
Desired Events
Meals
Access Methods
Fixed Events
User Preferences
Travel Time
```

AIはScheduleItemの候補を生成し、アプリ側でバリデーションした上で保存する。

AIが直接DBへアクセスする設計にはしない。

## 移動時間

将来的に、

```text
ParkArea
  ↓
TravelTime
  ├── fromAreaId
  ├── toAreaId
  └── durationMinutes
```

を追加できる構造とする。

MVPでは実装しない。

## ネイティブアプリ

React Native / Expoを将来的に採用する。

Service Layerを独立させ、Webとネイティブアプリでバックエンドを共有できるようにする。

---

# 38. 基本設計上の確定事項

1. ScheduleItemをスケジュールの中心モデルとする。
2. テーマパーク固有の利用方式はAccessMethodとして抽象化する。
3. DPA等はMVPでは利用予定の登録までとし、購入・取得処理は行わない。
4. 固定時間イベントはfixedTimeで管理する。
5. ScheduleItemはstartAt/endAtを保存する。
6. 時間重複チェックはService Layerで行う。
7. Schedule所有者をUser IDで管理する。
8. 管理者はUser.roleで判定する。
9. MVPはServer Actionsを使用する。
10. MVPでは独立REST APIを作成しない。
11. 将来API化できるようService Layerを独立させる。
12. UIからPrismaを直接呼び出さない。
13. 入力値はZodで検証する。
14. マスターデータは原則isActiveによる論理無効化を行う。
15. モバイルファーストとする。
16. テーマパーク固有仕様は可能な限りデータ駆動で実装する。

---

# 39. 詳細設計への引き継ぎ

次工程では以下を確定する。

## DB詳細設計

- Prisma Schema
- 全カラムの型
- Enum
- Nullable / Required
- Relation
- Index
- Unique制約
- Foreign Key
- Delete Cascade
- Seed Data

## 画面詳細設計

- コンポーネント構成
- フォーム項目
- UI状態
- ボタン操作
- モーダル
- エラーメッセージ
- レスポンシブ仕様

## Server Action詳細設計

- ActionごとのInput
- Zod Schema
- 認証
- 認可
- Service呼び出し
- Result型
- Error Code
- revalidatePath

## ドメイン詳細設計

- ScheduleItem typeごとのルール
- AccessMethod利用条件
- 固定時間
- 重複判定
- 営業時間判定
- DPA等の時間枠
- Schedule状態遷移

## テスト詳細設計

- Unit Test
- Server Action Test
- Integration Test
- E2E Test
- 認証・認可
- バリデーション
- 時間重複
- 固定時間
- 所属チェック

---

# 40. 開発工程

```text
要件定義
   ↓
基本設計 ← 本書
   ↓
詳細設計
   ↓
Prisma Schema確定
   ↓
実装ルール確定
   ↓
Geminiによる実装
   ↓
テスト
   ↓
設計・コードレビュー
```

---

# 41. 基本設計完了条件

以下を満たした時点で基本設計完了とする。

- システム構成が確定
- 技術スタックが確定
- レイヤー構成が確定
- 認証・認可方針が確定
- 主要ドメインモデルが定義済み
- DB主要エンティティとRelationが定義済み
- 主要画面とURLが定義済み
- 画面遷移が定義済み
- Schedule / ScheduleItemの基本構造が確定
- DPA等の利用方式の基本方針が確定
- Server Actionsの責務が定義済み
- エラー分類が定義済み
- API化方針が確定
- 詳細設計への引き継ぎ事項が明確
