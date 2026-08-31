# テーマパーク・スケジューラー 要件定義書

- 文書バージョン: **v2.0**
- 前バージョン: v1.0
- 作成日: 2026-08-24
- ステータス: **本番サービス目線レビュー・修正版**
- 想定技術: Next.js / TypeScript / Auth.js / Prisma / PostgreSQL / Zod / shadcn/ui
- 方針: 本番を見据えて設計し、実装はMVPから段階的に行う

---

## 1. v1.0レビュー結論

v1.0はMVPとして十分な土台がある。一方、本番サービス化を前提にすると、DB・Domain・外部連携の設計を後から作り直す可能性があるため、v2.0では以下を明確化する。

| 項目 | v2.0での方針 |
|---|---|
| サービス | 単なる予定表ではなくテーマパークPlanning Service |
| 時間 | Fixed Time / Time Window / Operating Hourを分離 |
| Event | EventとEventTimeSlotを分離 |
| DPA等 | AccessMethodとして抽象化 |
| 過去Schedule | マスターデータ変更から保護 |
| 当日利用 | 当日モードを本番要件化 |
| 外部API | Adapter等で本体Domainから分離 |
| API | MVPはServer Actions、将来API化可能なService境界 |
| AI | Domain Validationを必須化 |
| オフライン | 当日閲覧を将来機能として考慮 |
| 共有 | Owner / Memberを考慮 |

---

# 2. サービス概要

テーマパークへの来園者が、来園日に「何を・いつ・どの利用方式で・どの順番で体験するか」を計画し、保存・確認・当日利用できるWebアプリを提供する。

> **テーマパーク固有の時間・施設・イベント・利用方式・営業時間を考慮して1日の行動計画を作るプランニングサービス**

を目指す。

将来的には、移動時間、待ち時間、休止情報、AI最適化、Google Calendar、共有、ネイティブアプリへ拡張する。

---

# 3. 対象ユーザー

### 一般ユーザー
- ログイン
- テーマパーク・来園日選択
- 施設・イベント登録
- 利用方式設定
- Schedule作成・保存・編集・削除
- 当日のSchedule確認

### 将来のグループユーザー
- VIEW / EDIT権限で家族・友人と共有

### 管理者
- テーマパーク、施設、イベント、営業時間等のマスターデータ管理

---

# 4. 対象テーマパーク

初期対象:
- 東京ディズニーランド
- 東京ディズニーシー
- ユニバーサル・スタジオ・ジャパン

テーマパーク名や固有仕様をアプリケーションコードへハードコードしない。国内外のテーマパークを追加できるデータ駆動設計とする。

---

# 5. 用語定義

| 用語 | 定義 |
|---|---|
| ThemePark | テーマパーク |
| ParkArea | パーク内エリア |
| Facility | アトラクション、レストラン等の施設 |
| Attraction | アトラクション |
| Event | ショー、パレード、グリーティング等 |
| EventTimeSlot | Eventの具体的な公演時間 |
| Restaurant | レストラン |
| Schedule | 1日分の計画 |
| ScheduleItem | Schedule内の個々の予定 |
| AccessMethod | 施設・イベントを利用する方式 |
| Fixed Time | 開始・終了時刻が固定された予定 |
| Time Window | 利用可能な時間帯 |
| Operating Hour | パーク・施設の営業可能時間 |
| DPA | ディズニー・プレミアアクセス等 |
| Priority Pass | プライオリティパス等 |
| Live Data | 待ち時間・休止情報等のリアルタイム情報 |
| Master Data | サービスが利用する基礎データ |

---

# 6. Schedule基本要件

Scheduleは原則として**1テーマパーク・1来園日単位**とする。

```text
Schedule
 ├─ User
 ├─ ThemePark
 ├─ VisitDate
 └─ ScheduleItems
       ├─ Attraction
       ├─ Event
       ├─ Restaurant / Meal
       ├─ Rest
       ├─ Shop
       └─ Other
```

ScheduleItemは施設そのものではなく、「その日にユーザーが行う予定」を表す。

---

# 7. 時間モデル

本番サービスでは以下を分離する。

### Fixed Time
開始・終了時刻が固定された予定。ユーザーは自由に変更できない。

### Time Window
指定された時間帯の中で利用する予定。例: DPAの利用可能枠。

### Operating Hour
パークまたは施設が営業している時間。

これらを単一の`fixedTime`だけで表現しない。

---

# 8. 機能要件

## FR-001 認証

Auth.jsを利用する。

- ログイン / ログアウト
- 認証状態取得
- 認証ユーザーによるSchedule作成
- 自分のScheduleのみ参照・更新・削除
- Server側で所有権を検証

将来Google / Apple等のOAuth Providerを追加可能とする。

## FR-002 テーマパーク選択

Schedule作成時にThemeParkを選択する。ThemeParkはDBマスターとして管理する。

## FR-003 来園日

Scheduleに来園日を設定する。日時はThemeParkのtimezoneを基準とする。

## FR-004 パーク営業時間

日付単位で営業時間を管理する。ScheduleItem作成・更新時に営業時間との整合性を検証する。

## FR-005 Schedule作成

最低限以下を保持する。

- User
- ThemePark
- VisitDate
- Title
- Status
- ScheduleItems
- CreatedAt
- UpdatedAt

## FR-006 ScheduleItem種別

- Attraction
- Show
- Parade
- CharacterGreeting
- Meal
- Restaurant
- Shop
- Rest
- Other

## FR-007 アトラクション

アトラクションをScheduleへ登録し、AccessMethodを指定できる。

## FR-008 Event

Show / Parade / Character Greeting等をScheduleへ登録する。

Eventは複数のEventTimeSlotを持てる。

```text
Event
 ├─ 11:00 - 11:30
 ├─ 14:00 - 14:30
 └─ 16:30 - 17:00
```

Schedule登録時は具体的なEventTimeSlotを選択する。

## FR-009 固定時間

Fixed TimeのScheduleItemは自由な時刻変更を禁止する。EventTimeSlot等を基準として時刻を確定する。

## FR-010 DPA

DPAはSchedule上の利用方式として扱う。

MVPでは購入・取得そのものは行わず、**利用予定の管理**を行う。

管理対象:
- 対象施設
- AccessMethod
- 利用予定時刻またはTime Window
- メモ

将来状態:
`PLANNED / ACQUIRED / USED / CANCELLED / SOLD_OUT`

DPA取得・購入連携は、公式API等の正式な手段と利用規約上の許可がある場合のみ検討する。

## FR-011 Priority Pass等

プライオリティパス等をAccessMethodとして扱う。サービス名をコードへ固定しない。

## FR-012 AccessMethod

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

利用可能な方式はテーマパーク・施設・Eventとの関連で管理する。

## FR-013 レストラン・食事

レストラン指定あり/なし、開始時刻、終了時刻、メモを管理する。

将来、予約・モバイルオーダー・優先案内・営業時間へ拡張する。

## FR-014 通常予定

通常予定は開始・終了時刻を設定できる。所要時間から終了時刻を算出する方式も基本設計で決定する。

## FR-015 時間重複

- Fixed Timeとの不正な重複: 保存不可
- 通常予定同士: 原則Warning
- 同時刻に並行して存在できる予定の扱いは基本設計で確定

重複判定はService Layerへ集約する。

## FR-016 営業時間検証

パーク営業時間外のScheduleItemは保存・更新を拒否する。将来は施設営業時間も対象とする。

## FR-017 実行可能性

「時間重複なし」と「実際に移動可能」は別概念とする。MVPは時間・営業時間を検証し、将来Planning Engineで移動時間を考慮する。

## FR-018 移動時間

将来、施設・エリア間の`From / To / Duration`を管理する。

## FR-019 待ち時間

将来、`Facility / ObservedAt / WaitMinutes / DataSource`を管理する。MVPではリアルタイム取得しない。

## FR-020 空き時間

Schedule上の空き時間を表示し、将来おすすめ候補へ拡張する。

## FR-021 Schedule編集

追加、削除、時刻変更、利用方式変更、メモ変更、並び替えを可能とする。Fixed Timeの時刻変更は禁止。

## FR-022 Schedule状態

候補:
`DRAFT / PLANNED / COMPLETED / ARCHIVED`

MVPではDRAFT / PLANNEDを中心に利用する。

## FR-023 ScheduleItem状態

将来:
`PLANNED / IN_PROGRESS / COMPLETED / SKIPPED / CANCELLED`

MVPでは必要最小限とし、詳細は基本設計で確定する。

## FR-024 当日モード

計画モードと当日モードを区別する。

当日モードでは現在時刻、次の予定、完了予定、固定時間、AccessMethod、メモを優先表示する。

## FR-025 当日変更

待ち時間増加、施設休止、Event変更、食事時間変更、ユーザー都合等を手動変更できる。将来、自動再計算・代替案提示を追加する。

---

# 9. マスターデータ

基本:
```text
ThemePark
ParkArea
Facility
Attraction
Event
EventTimeSlot
Restaurant
AccessMethod
ParkOperatingHour
```

将来:
```text
FacilityOperatingHour
Closure
WaitTime
AccessRule
DataSource
```

---

# 10. 過去Schedule保護

本番サービスでは、マスターデータ変更によって過去Scheduleが壊れてはならない。

具体方式は基本設計で確定する。

候補:
- Snapshot
- Version
- validFrom / validTo
- Master + ScheduleItem Snapshot

---

# 11. Data Source

テーマパーク情報の出典を管理可能とする。

```text
MANUAL
OFFICIAL_API
OFFICIAL_SITE
PARTNER_API
OTHER
```

MVPは管理画面からの手動登録を基本とする。

---

# 12. 外部API / 外部データ

将来連携:
- 営業時間
- Event時間
- 施設情報
- 休止情報
- 待ち時間
- AccessMethod
- TimeWindow

外部連携はAdapter等で本体Domainから分離する。

外部サービス障害時も保存済みScheduleを可能な限り利用できること。

非公式APIや無許可スクレイピングを前提にしない。

---

# 13. Backend / API

MVPでは独立REST APIを必須としない。

```text
UI
 ↓
Server Action
 ↓
Service
 ↓
Repository / Prisma
 ↓
PostgreSQL
```

将来:

```text
Web / Native App / AI / Google Calendar
                ↓
          API / Service
                ↓
              Domain
                ↓
                DB
```

Domain LogicをUIへ実装しない。

---

# 14. Google Calendar

将来ScheduleItemをGoogle Calendar Eventへ変換する。

変換対象:
- title
- startAt
- endAt
- description
- location

MVPでは未実装。

---

# 15. ネイティブアプリ

将来React Native / Expo等へ展開する。Web UIとBackend / Domainを分離する。

---

# 16. PWA / オフライン

テーマパーク内の通信不安定を考慮し、将来、当日Schedule・次の予定・重要情報をオフライン閲覧可能とする。

完全なオフライン編集・同期は後段階。

---

# 17. グループ共有

将来:

```text
Schedule
 ├─ Owner
 └─ Members
```

権限:
`VIEW / EDIT`

MVPでは未実装。

---

# 18. AIスケジューリング

将来:

```text
User Requirements
 ↓
AI
 ↓
Schedule Proposal
 ↓
Domain Validation
 ↓
User Confirmation
 ↓
Schedule Save
```

AIから直接DBを更新してはならない。

最適化候補:
- 体験数最大化
- 待ち時間最小化
- 移動時間最小化
- 特定施設優先
- 固定Event優先
- 食事・休憩優先
- DPA等利用
- 予算
- ゆったり

---

# 19. 非機能要件

## NFR-001 モバイルファースト
Mobile → Tablet → Desktopの順で最適化。

## NFR-002 パフォーマンス
モバイル通信環境でも主要画面を快適に利用できる。

## NFR-003 セキュリティ
- Server側認証・認可
- Schedule所有権確認
- Zod入力検証
- Secret管理
- Rate Limit等の悪用対策
- Token / 個人情報をログへ出力しない

## NFR-004 データ整合性
- Schedule / ScheduleItem参照整合性
- ThemePark所属整合性
- Event / EventTimeSlot所属整合性
- AccessMethod所属整合性
- `startAt < endAt`
- 不正日時拒否
- Fixed Timeの時刻変更禁止

## NFR-005 Timezone
ThemePark.timezoneを基準とする。DB保存・画面表示方式は基本設計で統一する。

## NFR-006 エラー
内部例外をユーザーへ直接返さない。エラーコードとユーザー向けメッセージを分離する。

## NFR-007 可用性
外部データ取得失敗時も保存済みScheduleを可能な限り利用できる。

## NFR-008 バックアップ
本番DBはバックアップ・復旧可能な構成とする。

## NFR-009 監視
Server / DB / Auth / Authorization / External API / Server Actionのエラーを監視可能とする。

## NFR-010 規約・権利
テーマパーク名称、画像、ロゴ、施設情報、営業時間、待ち時間等について利用規約・API規約・著作権・商標等を確認する。

---

# 20. 管理画面

管理者のみ利用可能。

対象:
- ThemePark
- ParkArea
- Facility
- Attraction
- Event
- EventTimeSlot
- Restaurant
- AccessMethod
- ParkOperatingHour

将来:
- FacilityOperatingHour
- Closure
- WaitTime
- DataSource
- Version / Validity

---

# 21. MVPスコープ

## 必須
- 認証
- ThemePark選択
- 来園日
- Schedule作成
- Attraction
- Show
- Parade
- Meal
- Restaurant
- Rest
- Fixed Time
- EventTimeSlot
- AccessMethod
- DPA / PriorityPass等の利用方式登録
- 時間重複検知
- 営業時間チェック
- Schedule保存
- Schedule一覧
- Schedule詳細
- Schedule編集
- Schedule削除
- モバイルファーストUI
- 管理用マスターデータ

## 初期リリース対象外
- DPA購入
- PriorityPass取得
- 公式アプリ自動操作
- リアルタイム待ち時間
- AI自動作成
- 自動ルート最適化
- Google Calendar
- ネイティブアプリ
- グループ共有
- 完全オフライン編集
- 自動データ取得

---

# 22. 本番サービス拡張

### Phase 2
当日モード強化 / 施設営業時間 / 移動時間 / PWA / オフライン閲覧 / Schedule再計算

### Phase 3
Google Calendar / グループ共有 / リアルタイム待ち時間 / 休止情報

### Phase 4
AI Schedule生成 / AI最適化 / 自動ルート最適化

### Phase 5
React Native / Expo / ネイティブアプリ

---

# 23. 本番サービス設計原則

1. **データ駆動:** テーマパーク固有仕様をハードコードしない。
2. **Domain分離:** ビジネスルールをUIへ実装しない。
3. **DB直接操作禁止:** UIからPrismaを直接呼び出さない。
4. **Server Validation:** クライアントValidationだけを信頼しない。
5. **AI直接更新禁止:** AI結果はDomain Validationとユーザー確認を経て保存する。
6. **外部連携分離:** 外部APIの障害・仕様変更を本体Domainへ波及させない。
7. **過去データ保護:** マスターデータ変更で過去Scheduleを壊さない。
8. **将来API化:** Web UIにDomain Logicを依存させない。

---

# 24. MVP完成条件

1. ログインできる
2. テーマパークを選択できる
3. 来園日を設定できる
4. Scheduleを作成できる
5. Attractionを追加できる
6. Show / Paradeを追加できる
7. Meal / Restaurantを追加できる
8. Rest等を追加できる
9. Fixed Timeを設定できる
10. EventTimeSlotを選択できる
11. DPA / PriorityPass等をAccessMethodとして設定できる
12. 時間重複を検知できる
13. 固定時間との不正な重複を防止できる
14. 営業時間外の予定を防止できる
15. Scheduleを保存できる
16. 保存Scheduleを一覧表示できる
17. タイムライン表示できる
18. 編集・削除できる
19. 他ユーザーのScheduleを操作できない
20. モバイルで利用できる
21. 管理者がマスターデータを管理できる

---

# 25. 下流設計

本書v2.0を正式な上位仕様とする。

```text
01_requirements_v2.md
        ↓
02_basic_design_v2.md
        ↓
03_detailed_design_v2.md
        ↓
04_implementation_spec_v2.md
        ↓
Gemini implementation
```

下流設計で要件変更が必要になった場合は、必ず要件定義へ戻って更新する。

---

# 26. 基本設計で確定する事項

1. Domain Model
2. ERモデル
3. Prisma Schema
4. Schedule / ScheduleItem
5. Event / EventTimeSlot
6. AccessMethod
7. OperatingHour
8. Snapshot / Version方式
9. 認証・認可
10. Server Actions
11. Service / Repository責務
12. Validation境界
13. Error設計
14. 画面構成
15. 状態遷移
16. 将来API境界

---

## レビュー結論

**v1.0 → v2.0への更新は必要。**

特に、時間モデル、EventTimeSlot、DPA / PriorityPass、過去Schedule保護、当日モード、外部連携境界、AI Validation、認可・エラー・監視を明確化した。

**このv2.0を基準に、本番サービス向け基本設計v2.0へ進む。**
