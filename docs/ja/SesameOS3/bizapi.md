---
title: WebSocket API
---
# WebSocket API

WebSocket API は、[Biz3（biz.candyhouse.co）](https://biz.candyhouse.co/) 管理コンソールがクラウドと通信するためのインターフェースです。デバイス管理、デバイス操作、メンバーと権限、入退室認証データ（カード / パスコード）、開発者設定などをこのインターフェースで行います。

::: info 説明
本ドキュメントは [Biz3 のソースコード](https://github.com/CANDY-HOUSE/biz.candyhouse.co)（`src/api`、`src/websocket`）をもとに作成しています。フィールドはクライアントが実際に送信・参照する内容に基づきます。サーバーはより多くのフィールドを返す場合があります。インターフェースは Biz3 の更新に伴い変わります。
:::

## 接続

| 項目 | 内容 |
| --- | --- |
| URL | `wss://websocket.candyhouse.co/public` |
| プロトコル | WebSocket（JSON テキストメッセージ） |

接続時にトークンをクエリパラメータで渡します：

```text
wss://websocket.candyhouse.co/public?token=<JWT>&lang=<言語>
```

| パラメータ | 説明 |
| --- | --- |
| `token` | 必須。ログインユーザーの Cognito ID トークン（JWT）。URL エンコードが必要 |
| `lang` | 表示言語（`ja`、`en`、`zh-CN`、`zh-TW` など）。サーバーからのメッセージはこの言語で返されます |

## 認証

CANDY HOUSE アカウントで Amazon Cognito（ユーザープール）にサインインし、取得した **ID トークン（JWT）** を `token` として接続します。JWT の `sub` がアカウント ID（Biz の `subUUID`）です。トークンの有効期限が切れたら更新して再接続します。

## API キーで接続 {#api-key}

サーバープログラムは、サインインせずに [RESTful API](./webapi.md) と同じ API キーで接続できます：

```text
wss://websocket.candyhouse.co/api?token=<API キー>&lang=<言語>
```

API キーは [開発者向けページ](https://biz.candyhouse.co/biz/developer) で取得します。API キーをアプリ内に保存しないでください。

メッセージ形式は以下と同じです。すべての ID（組織、デバイス、メンバー、グループ）は、API キーが属する組織のものである必要があります。

### 課金

- 送信したメッセージ 1 件につき API 呼び出し 1 回として数え、RESTful API と毎月の利用上限を共有します。
- 接続、ハートビート `biz3KeepAlive`、サーバーからの通知は数えません。
- `INVALID_REQUEST`、`NOT_ALLOWED`、`FORBIDDEN` で拒否されたメッセージは数えません。

### 制限

- 同時接続は 1 組織につき 20 本までです。超えた接続は HTTP 429、無効な API キーは HTTP 403 で拒否されます。
- 1 本の接続は最長 2 時間です。切断後は再接続してください。
- API キーを変更した場合は、新しいキーで再接続してください。

### エラー

拒否されたメッセージには `{"action", "op", "requestId", "code", "success": false, "reason", "message"}` を返します：

| `code` | `reason` | 意味 |
| --- | --- | --- |
| 400 | `INVALID_REQUEST` | メッセージが JSON ではない、または必要な ID がありません |
| 403 | `NOT_ALLOWED` | API キーでは利用できない操作です |
| 403 | `FORBIDDEN` | ID が API キーの属する組織のものではありません |
| 429 | `QUOTA_EXCEEDED` | 今月の API 呼び出し回数が利用上限を超えました |
| 502 | （空文字列） | クラウド内部のエラー。しばらくしてから再試行してください |

### 利用できる操作

| action | op |
| --- | --- |
| `biz3ManageDevice` | `getCompanyDevice`, `getDeviceStatus`, `add`, `del`, `updateName`, `updateRelayEnable`, `switchRecharge` |
| `biz3GetDeviceHistory` | `getHistory`, `getEnv`, `makeInvisible` |
| `biz3GetDeviceBatteryRecord` | `get`, `batch-get`, `makeInvisible` |
| `biz3GetDeviceEmployeeKeys` | `get`, `getLimited` |
| `biz3ManageEmployee` | `get` |
| `biz3ManageRole` | `get` |
| `biz3ManageEmployeeGroup` | すべて |
| `biz3ManageDeviceGroup` | すべて |
| `biz3ManageEmployeeDevice` | `get`, `add`, `del`, `group`, `updateGuestTag`, `generateQRToken` |
| `biz3ManageAccessCtlAuthData` | `getCards`, `getPasscodes`, `getCardsByStpDevice`, `postCards`, `postPasscodes`, `delCards`, `delPasscodes`, `clearCards`, `clearPasscodes` |
| `biz3IRRemote` | すべて |
| `biz3OperateIoT` | すべて |
| `biz3TriggerLocker` | すべて |
| `biz3InvokeWebAPIs` | すべて |

### セサミを Hub 3 に追加する

[`biz3OperateIoT`](./bizapi_control.md#biz3operateiot-cmd) でコマンド 101（追加）または 103（削除）を送信します。コマンドは Hub 3 の key-secret で署名し、Hub 3 自身が検証するため、Hub 3 を事前に組織へ登録する必要はありません。

Hub 3 が組織に登録されていない場合、クラウドが確認できるのはコマンドを送信したことまでで、Hub 3 の実行結果は返りません。追加できたかどうかは、Bluetooth で Hub 3 の状態を読み取って確認してください。

## メッセージ形式

### リクエスト

すべてのリクエストは 1 つの JSON メッセージです。`action` で API の種類、`op` で操作を指定し、残りはパラメータです：

```json
{
  "action": "biz3ManageDevice",
  "op": "getDeviceStatus",
  "deviceUUID": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx"
}
```

### レスポンス

サーバーは同じ `action`（および `op`）で結果を返します：

```json
{
  "action": "biz3ManageDevice",
  "op": "getDeviceStatus",
  "success": true,
  "data": {}
}
```

| フィールド | 説明 |
| --- | --- |
| `action` / `op` | リクエストと同じ。リクエストとの対応付けに使用 |
| `success` | 成功したかどうか |
| `data` | 返却データ。構造は各 API を参照 |
| `message` | 失敗時のエラーメッセージ（例：デバイス数の上限に達した場合は `Limit Exceeded`） |
| `code` | 結果コード。HTTP ステータスコードと同じ意味で、`200` は成功です（例：赤外線リモコン API の `406` はデータなし）。返さない API もあります |
| `reqContext` | サーバーが返すリクエストパラメータ（例：リクエストの `name`、`deviceUUID`）。レスポンスとリクエストの対応付けに使用できます |

一部の API（デバイス、デバイス履歴、メンバー、赤外線リモコンの一部の操作）は、リクエストの `requestId` をそのまま返すため、対応付けに使用できます。返されない場合、同じ `action` + `op` のレスポンスは送信順に対応します。

### サーバーからの通知

ある接続で取得したデータが変化すると、サーバーは同じ接続で新しい結果を送信します：

```json
{
  "action": "biz3Live",
  "request": "{\"action\":\"biz3ManageDevice\",\"op\":\"getDeviceStatus\",\"deviceUUID\":\"…\"}",
  "run": 1798432208000,
  "reply": {}
}
```

| フィールド | 説明 |
| --- | --- |
| `request` | 送信したリクエストの原文（文字列） |
| `run` | このリクエストの取得番号。増える一方です。受信済みの値より小さい場合は破棄してください |
| `reply` | 新しいレスポンス。形式はそのリクエストの通常のレスポンスと同じです |

すべての API が通知するわけではありません。不要な場合は無視してください。

## ハートビートと再接続

- 5 分ごとにハートビート `{"action": "biz3KeepAlive"}` を送信します。応答には `connectionId` が含まれます。3 秒以内に応答がなければ接続が無効になったとみなし、再接続します。
- 5 秒以内に接続が確立しない場合はタイムアウトとします。切断後は 1～10 秒のバックオフで再接続し、何度も失敗する場合はまずトークンの有効期限を確認します。
- 切断中に送信するメッセージはキューに入れ、再接続後に送信できます。アカウントを切り替えた後は、前のアカウントのメッセージを再送しないでください。

## API 一覧

| 分類 | action |
| --- | --- |
| [デバイスと履歴](./bizapi_devices.md) | [`biz3ManageDevice`](./bizapi_devices.md#biz3managedevice)、[`biz3GetDeviceHistory`](./bizapi_devices.md#biz3getdevicehistory)、[`biz3GetDeviceBatteryRecord`](./bizapi_devices.md#biz3getdevicebatteryrecord)、[`biz3GetDeviceEmployeeKeys`](./bizapi_devices.md#biz3getdeviceemployeekeys) |
| [デバイス操作](./bizapi_control.md) | [`biz3OperateIoT`](./bizapi_control.md#biz3operateiot)、[`biz3TriggerLocker`](./bizapi_control.md#biz3triggerlocker)、[`biz3InvokeWebAPIs`](./bizapi_control.md#biz3invokewebapis)、[`biz3Schedule`](./bizapi_control.md#biz3schedule)、[`biz3IRRemote`](./bizapi_control.md#biz3irremote)、[`biz3Face3Qr`](./bizapi_control.md#biz3face3qr) |
| [メンバーと権限](./bizapi_members.md) | [`biz3GetLoginUser`](./bizapi_members.md#biz3getloginuser)、[`biz3ManageCompany`](./bizapi_members.md#biz3managecompany)、[`biz3ManageEmployee`](./bizapi_members.md#biz3manageemployee)、[`biz3ManageEmployeeGroup`](./bizapi_members.md#biz3manageemployeegroup)、[`biz3ManageDeviceGroup`](./bizapi_members.md#biz3managedevicegroup)、[`biz3ManageEmployeeDevice`](./bizapi_members.md#biz3manageemployeedevice)、[`biz3ManageRole`](./bizapi_members.md#biz3managerole)、[`biz3ManageAccessCtlAuthData`](./bizapi_members.md#biz3manageaccessctlauthdata)|
