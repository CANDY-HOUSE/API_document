---
title: WebSocket API
---
# WebSocket API

1 本の常時接続で SESAME デバイスを管理・操作します。JSON メッセージを 1 件送るとメソッドが 1 つ実行され、デバイスの状態が変わるとクラウドから通知が届きます。[Biz の Web ページ](https://biz.candyhouse.co/)も同じインターフェースを使っています。

使い方：

1. [接続方法を選ぶ](#choose)：アカウントでサインインするか、API キーを使います。
2. [メッセージ形式](#messages)に従って送受信します。API キーで接続する場合は、リクエストの[書き方が変わります](#api-key-request)。
3. [メソッド一覧](#methods)から必要なメソッドを探します。

## 接続方法を選ぶ {#choose}

| | 方法 1：アカウント | 方法 2：API キー |
| --- | --- | --- |
| 向いている用途 | 利用者自身が CANDY HOUSE アカウントでサインインするプログラム | サーバープログラム。利用者のサインインは不要 |
| 接続先 | 末尾が `/public` | 末尾が `/api` |
| `token` に指定する値 | サインインして取得した ID トークン（JWT） | API キー |
| 操作できるデータ | そのアカウントに権限があるデータ | API キーが属する組織のデータ。条件を満たす場合は[オーナーの個人デバイス](#personal-devices)も可 |
| 使えるメソッド | すべて | [メソッド一覧](#methods)の「API キー」欄が ✅ のメソッド |
| 料金 | API 呼び出し回数に含まれません | メッセージ 1 件につき 1 回。[RESTful API](./webapi.md) と毎月の利用上限を共有 |

`token` は接続方法ごとに異なり、入れ替えて使うことはできません。

## 方法 1：アカウントで接続 {#account}

1. CANDY HOUSE アカウントで Amazon Cognito にサインインし、ID トークン（JWT）を取得します。
2. そのトークンで接続します：

```text
wss://websocket.candyhouse.co/public?token=<ID トークン>&lang=<言語>
```

- `token` は URL エンコードが必要です。JWT の `sub` がアカウント ID で、各メソッドの `subUUID` にあたります。
- `lang` には `ja`、`en`、`zh-CN`、`zh-TW` を指定できます。クラウドからのメッセージはこの言語で返されます。
- ID トークンの有効期限が切れたら、更新して再接続してください。
- `biz3InvokeWebAPIs` で RESTful API を呼び出す場合は、API 呼び出し回数に含まれます。

## 方法 2：API キーで接続 {#api-key}

1. Biz の[開発者向けページ](https://biz.candyhouse.co/biz/developer)で API キーを取得します。RESTful API と同じキーです。
2. 自社のサーバーから接続します：

```text
wss://websocket.candyhouse.co/api?token=<API キー>&lang=<言語>
```

```js
// Node.js 22 以降。追加のライブラリは不要です
const url = `wss://websocket.candyhouse.co/api?token=${encodeURIComponent(process.env.SESAME_API_KEY)}&lang=ja`;
const ws = new WebSocket(url);

ws.onopen = () => {
  // デバイス 1 台の状態を取得する
  ws.send(JSON.stringify({ action: "api", target: "biz3ManageDevice", op: "getDeviceStatus", deviceUUID: "XXXXXXXX-XXXX-XXXX-XXXX-XXXXXXXXXXXX" }));
  // 5 分ごとにハートビートを送り、接続を維持する
  setInterval(() => ws.send(JSON.stringify({ action: "biz3KeepAlive" })), 5 * 60 * 1000);
};

// レスポンスも通知もここで受け取る
ws.onmessage = ({ data }) => console.log(JSON.parse(data));
```

::: warning 注意
API キーをアプリ内に保存しないでください。自社のサーバーから接続してください。
:::

### できること {#api-key-usage}

| やりたいこと | メソッド |
| --- | --- |
| デバイス一覧を取得し、状態変化を受け取る | [`getCompanyDevice`](./bizapi_devices.md#biz3managedevice-getcompanydevice) |
| オーナーの個人デバイス一覧を取得する（[条件あり](#personal-devices)） | [`getUserDevice`](./bizapi_devices.md#biz3managedevice-getuserdevice) |
| 1 台のデバイスの状態を取得する | [`getDeviceStatus`](./bizapi_devices.md#biz3managedevice-getdevicestatus) |
| 解錠・施錠する | [`biz3TriggerLocker`](./bizapi_control.md#biz3triggerlocker-request)。必要な `secretKey` はデバイス一覧に含まれます |
| 操作履歴を取得する | [`getHistory`](./bizapi_devices.md#biz3getdevicehistory-gethistory) |
| カード・パスワードを管理する | [`biz3ManageAccessCtlAuthData`](./bizapi_members.md#biz3manageaccessctlauthdata) |
| メンバーに鍵を共有する | [`biz3ManageEmployeeDevice` の `add`](./bizapi_members.md#biz3manageemployeedevice-add) |
| セサミを Hub 3 に追加する | [追加の手順](#add-to-hub3) |

そのほかは、[メソッド一覧](#methods)で ✅ が付いたメソッドを参照してください。

### オーナーの個人デバイス {#personal-devices}

オーナーが個人で保有し、組織に登録していないデバイスは、ほかの誰もこの API キーを見られない場合に限り操作できます。つまり、Biz でオーナー以外に次の人がいないことが条件です：

- 「マネージャー」のメンバー
- 「開発者向け」ページを許可したロールのメンバー

| | 条件を満たす場合 | 満たさない場合 |
| --- | --- | --- |
| 個人デバイス一覧 `getUserDevice` | 取得できます | `FORBIDDEN` が返ります |
| デバイス UUID だけを指定するメソッド（状態・履歴の取得、カードの管理など） | 個人デバイスにも使えます | 組織に登録したデバイスだけに使えます |
| `companyID` または `cid` が必要なメソッド（デバイスグループなど） | 組織に登録したデバイスだけに使えます | 組織に登録したデバイスだけに使えます |

個人デバイスの内容が変わっても、新しい結果は `biz3Live` で届きません。取得し直してください。

この条件に関係なく使うには、デバイスを組織に登録します。Biz でその組織に切り替え、「ドア」または「認証機器」ページの「＋」→「個人で登録済のデバイス」からデバイスを選んでください。

::: warning 注意
- API キーをほかの人に渡すと、その人があなたの個人デバイスをすべて操作できる可能性があります。
- API キーを見られる人が退職したりロールが変わったりしても、キーを控えている可能性があります。API キーを変更してください。
:::

### 操作できるデータ

メッセージに含まれる会社・デバイス・メンバー・グループは、すべて API キーが属する組織のものである必要があります。それ以外の場合は `FORBIDDEN` が返ります。ただし、次のものは扱いが異なります：

- `biz3TriggerLocker`、および Hub 3 へのセサミの追加 / 削除コマンド：デバイスが鍵で署名を検証するため、デバイスを事前に組織へ登録する必要はありません。
- [オーナーの個人デバイス](#personal-devices)：条件を満たす場合に操作できます。
- `biz3InvokeWebAPIs`：RESTful API と同じ規則です。
- `biz3ManageEmployeeDevice` の `get`、`add`、`del`：組織のオーナー本人の鍵は操作できません。

`companyID` と `cid` は省略できます。API キーが属する組織をクラウドが自動で補います。その他の ID の取得方法は[よく使う ID](#ids) を参照してください。

### 課金と制限

| 項目 | 内容 |
| --- | --- |
| 1 回として数えるもの | 送信したメッセージ 1 件ごと |
| 数えないもの | 接続、ハートビート、クラウドからの通知、および `INVALID_REQUEST`、`NOT_ALLOWED`、`FORBIDDEN` で拒否されたメッセージ |
| 同時接続数 | 1 組織につき 20 本まで。超えた接続は拒否されます（HTTP 429） |
| API キーが無効 | 接続は拒否されます（HTTP 403） |
| API キーを変更した後 | 古い API キーは使えません。新しいキーで再接続してください |

### エラー

メッセージが拒否されると `success` が `false` になり、`reason` に理由が入ります：

| `code` | `reason` | 意味 |
| --- | --- | --- |
| 400 | `INVALID_REQUEST` | 必要な ID がない、または形式が正しくありません |
| 403 | `NOT_ALLOWED` | API キーでは使えないメソッドです、または `target` がありません |
| 403 | `FORBIDDEN` | ID が API キーの属する組織のものではない、または[個人デバイス](#personal-devices)を操作する条件を満たしていません |
| 429 | `QUOTA_EXCEEDED` | 今月の呼び出し回数が利用上限を超えました |
| 502 | （空文字列） | クラウド内部のエラーです。しばらくしてから再試行してください |

### セサミを Hub 3 に追加する {#add-to-hub3}

1. Hub 3 とセサミ、それぞれの UUID と秘密鍵を用意します。どちらも事前に組織へ登録する必要はありません。
2. [`biz3OperateIoT`](./bizapi_control.md#biz3operateiot-cmd) でコマンド 101（追加）を送信します。削除は 103 です。
3. 結果を確認します。Hub 3 が組織に登録されていない場合、クラウドから分かるのはコマンドを送信したことまでです。Bluetooth で Hub 3 の状態を読み取り、追加できたかどうかを確認してください。

## メッセージ形式 {#messages}

### リクエスト

`action` でインターフェース、`op` でメソッドを選びます。残りはパラメータです：

```json
{
  "action": "biz3ManageDevice",
  "op": "getDeviceStatus",
  "deviceUUID": "XXXXXXXX-XXXX-XXXX-XXXX-XXXXXXXXXXXX"
}
```

#### API キーで接続する場合 {#api-key-request}

`action` は常に `api` とし、元の `action` を `target` に書きます。残りのパラメータは変わりません：

```json
{
  "action": "api",
  "target": "biz3ManageDevice",
  "op": "getDeviceStatus",
  "deviceUUID": "XXXXXXXX-XXXX-XXXX-XXXX-XXXXXXXXXXXX"
}
```

このドキュメントの例は、すべてアカウントで接続する場合の書き方です。API キーを使う場合は、上のように書き換えてください。ハートビート `biz3KeepAlive` だけは書き換え不要です。元の書き方のまま送信すると、API キーのリクエストとして処理されず、データを取得できません。

### レスポンス

クラウドは同じ `action` と `op` で結果を返します：

```json
{
  "action": "biz3ManageDevice",
  "op": "getDeviceStatus",
  "code": 200,
  "success": true,
  "message": "",
  "data": []
}
```

| フィールド | 説明 |
| --- | --- |
| `action` / `op` | リクエストと同じ。API キーで接続した場合、`action` はリクエストの `target` です |
| `success` | 成功したかどうか |
| `code` | 結果コード。HTTP ステータスコードと同じ意味で、`200` は成功。返さないメソッドもあります |
| `message` | 失敗時のエラーメッセージ |
| `data` | 返却データ。各メソッドの説明を参照 |
| `reqContext` | リクエストのパラメータがそのまま返ります。返さないメソッドもあります |
| `requestId` | リクエストに `requestId` を付けるとそのまま返り、対応付けに使えます。返さないメソッドでは、同じ `action` + `op` のレスポンスが送信順に対応します |

デバイス、メンバー、カードなどの一覧は長くなることがあるため、別の `op` でページごとに届きます。例えば `getCompanyDevice` のデータは `PubedCompanyDevice` で届きます。詳しくは各メソッドの説明に記載しています。

### よく使う ID {#ids}

| ID | 意味 | 取得方法 |
| --- | --- | --- |
| `companyID`（グループのメソッドでは `cid`） | 会社の ID。本ドキュメントの「会社」「スペース」「組織」は同じものを指します | API キーで接続する場合は省略可。アカウントで接続する場合は、[`biz3ManageCompany` の `get`](./bizapi_members.md#biz3managecompany-get) を呼び出す |
| `deviceUUID`（一部のメソッドでは `deviceId`、`device_id`） | デバイスの UUID | [`getCompanyDevice`](./bizapi_devices.md#biz3managedevice-getcompanydevice) |
| `subUUID` | ユーザーの ID | [`biz3ManageEmployee` の `get`](./bizapi_members.md#biz3manageemployee-get) |
| `gid` | ユーザーグループまたはデバイスグループの ID | それぞれの `getGroups` |

### クラウドからの通知

通知は 2 種類あります。不要な場合は無視してください。

**デバイスなどの変化**：例えば錠の状態が変わると [`pubDeviceStateChange`](./bizapi_control.md#biz3triggerlocker-pubdevicestatechange-server-push) が届きます。錠の状態変化を受け取るには、先に [`getCompanyDevice`](./bizapi_devices.md#biz3managedevice-getcompanydevice) を 1 回呼び出してください。すべての通知は[メソッド一覧](#push)にあります。

**取得したデータの更新**：新しい結果が `biz3Live` で届くため、取得し直す必要はありません。対応していないメソッドもあります。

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
| `request` | 送信したリクエスト（文字列）。API キーで接続した場合は、書き換える前の形式です |
| `run` | 取得番号。増える一方です。受信済みの値より小さい場合は破棄してください |
| `reply` | 新しいレスポンス。形式はそのリクエストの通常のレスポンスと同じです |

### 接続の維持

- **ハートビート**：5 分ごとに `{"action": "biz3KeepAlive"}` を送信します。3 秒以内に応答がなければ切断とみなし、再接続してください。
- **最長時間**：1 本の接続は最長 2 時間で切断されます。再接続してください。
- **再接続**：間隔を 1 秒から 10 秒まで徐々に延ばします。失敗が続く場合は、まず `token` が有効かどうかを確認してください。
- **通知の再開**：再接続後は、もう一度取得すると通知が再開します。

## メソッド一覧 {#methods}

方法 1（アカウント）ではすべてのメソッドを使えます。方法 2（API キー）で使えるのは、**API キー** 欄が ✅ のメソッドだけです。メソッド名をクリックすると、パラメータと返却値を確認できます。

### デバイス管理 `biz3ManageDevice` {#m-biz3managedevice}

| メソッド（`op`） | 内容 | API キー |
| --- | --- | :---: |
| [`getUserDevice`](./bizapi_devices.md#biz3managedevice-getuserdevice) | ログイン中ユーザーが個人で保有するすべてのデバイス鍵を取得する。API キーの場合は組織のオーナーのもの（[条件あり](#personal-devices)） | ✅ |
| [`getCompanyDevice`](./bizapi_devices.md#biz3managedevice-getcompanydevice) | 会社に登録済みの全デバイスを取得する。取得後、この接続でこれらのデバイスの状態変化を受け取る | ✅ |
| [`add`](./bizapi_devices.md#biz3managedevice-add) | 1 つ以上のデバイス鍵を会社に登録（または更新）する | ✅ |
| [`del`](./bizapi_devices.md#biz3managedevice-del) | 会社からデバイス鍵を削除する | ✅ |
| [`updateName`](./bizapi_devices.md#biz3managedevice-updatename) | ユーザーの鍵上のデバイス表示名を変更する | ✅ |
| [`updateRelayEnable`](./bizapi_devices.md#biz3managedevice-updaterelayenable) | Hub 3 LTE の各リレーを有効にするかどうかを設定する | ✅ |
| [`updateDeviceOrderKey`](./bizapi_devices.md#biz3managedevice-updatedeviceorderkey) | デバイス一覧でのデバイスの並び位置を変更する | — |
| [`notifyList`](./bizapi_devices.md#biz3managedevice-notifylist) | スマートフォンのプッシュトークンごとに、各デバイスの通知がオンかどうかを取得する | — |
| [`notifyManage`](./bizapi_devices.md#biz3managedevice-notifymanage) | スマートフォンのプッシュトークンごとに、デバイスの通知をオンまたはオフにする | — |
| [`switchRecharge`](./bizapi_devices.md#biz3managedevice-switchrecharge) | デバイスが充電池を使うかどうかを設定する（電池残量の計算に影響） | ✅ |
| [`getDeviceStatus`](./bizapi_devices.md#biz3managedevice-getdevicestatus) | 1 台のデバイスの詳細と現在の状態を取得する | ✅ |

### 操作履歴 `biz3GetDeviceHistory` {#m-biz3getdevicehistory}

| メソッド（`op`） | 内容 | API キー |
| --- | --- | :---: |
| [`getHistory`](./bizapi_devices.md#biz3getdevicehistory-gethistory) | 1 つ以上のデバイスの操作履歴をページ単位で取得する | ✅ |
| [`getEnv`](./bizapi_devices.md#biz3getdevicehistory-getenv) | 履歴が記録された時点の環境データを取得する | ✅ |
| [`makeInvisible`](./bizapi_devices.md#biz3getdevicehistory-makeinvisible) | 履歴を 1 件非表示にする。以後の取得結果には表示されない | ✅ |

### 電池残量 `biz3GetDeviceBatteryRecord` {#m-biz3getdevicebatteryrecord}

| メソッド（`op`） | 内容 | API キー |
| --- | --- | :---: |
| [`get`](./bizapi_devices.md#biz3getdevicebatteryrecord-get) | デバイスの最新の電池電圧と残量を取得する | ✅ |
| [`batch-get`](./bizapi_devices.md#biz3getdevicebatteryrecord-batch-get) | デバイスの電池電圧と残量の記録をページ単位で取得する | ✅ |
| [`makeInvisible`](./bizapi_devices.md#biz3getdevicebatteryrecord-makeinvisible) | 電池の記録を 1 件非表示にする。以後の取得結果には表示されない | ✅ |

### デバイスの鍵の保持者 `biz3GetDeviceEmployeeKeys` {#m-biz3getdeviceemployeekeys}

| メソッド（`op`） | 内容 | API キー |
| --- | --- | :---: |
| [`get`](./bizapi_devices.md#biz3getdeviceemployeekeys-get) | デバイスの鍵を持つ全員を取得する。ゲスト鍵も含む | ✅ |
| [`getLimited`](./bizapi_devices.md#biz3getdeviceemployeekeys-getlimited) | 鍵の保持者を先頭 N 件だけ取得する | ✅ |

### 解錠 / 施錠 `biz3TriggerLocker` {#m-biz3triggerlocker}

| メソッド（`op`） | 内容 | API キー |
| --- | --- | :---: |
| [（`op` なし）](./bizapi_control.md#biz3triggerlocker-request) | 解錠・施錠・切り替え、または Bot の動作を実行する。`cmd` で動作を指定する | ✅ |

### Hub 3・認証機器のコマンド `biz3OperateIoT` {#m-biz3operateiot}

| メソッド（`op`） | 内容 | API キー |
| --- | --- | :---: |
| [`cmd`](./bizapi_control.md#biz3operateiot-cmd) | Hub 3 にコマンドを送信する：セサミの追加 / 削除、ファームウェア更新、LED の明るさ、リレー、Matter ペアリング、WiFi 設定の消去 | ✅ |
| [コマンド番号（例：`109`）](./bizapi_control.md#biz3operateiot-cmdcode-number-touch-pro) | Sesame Touch などの認証機器にカード・暗証番号のコマンドを送信する。`op` にはコマンド番号を指定する | ✅ |

### RESTful API の呼び出し `biz3InvokeWebAPIs` {#m-biz3invokewebapis}

| メソッド（`op`） | 内容 | API キー |
| --- | --- | :---: |
| [`webapi_ssm_shadow_get`](./bizapi_control.md#biz3invokewebapis-webapi-ssm-shadow-get) | デバイスの現在の状態を取得する。結果は RESTful API と同じ | ✅ |
| [`webapi_history_get`](./bizapi_control.md#biz3invokewebapis-webapi-history-get) | デバイスの操作履歴をページ単位で取得する。結果は RESTful API と同じ | ✅ |
| [`webapi_cmd_send`](./bizapi_control.md#biz3invokewebapis-webapi-cmd-send) | 解錠・施錠・切り替え、または Bot の動作を実行する。結果は RESTful API と同じ | ✅ |

### 赤外線リモコン `biz3IRRemote` {#m-biz3irremote}

| メソッド（`op`） | 内容 | API キー |
| --- | --- | :---: |
| [`getRemoteList`](./bizapi_control.md#biz3irremote-getremotelist) | 赤外線種別ごとのリモコン機種一覧をページ単位で取得 | ✅ |
| [`getRemoteListVersion`](./bizapi_control.md#biz3irremote-getremotelistversion) | リモコン機種一覧のデータバージョンを取得する。ローカルキャッシュが古いかどうかの判定に使う | ✅ |
| [`searchRemoteList`](./bizapi_control.md#biz3irremote-searchremotelist) | キーワードで赤外線種別のリモコン機種を検索 | ✅ |
| [`sendIR`](./bizapi_control.md#biz3irremote-sendir) | Hub 3 に赤外線コードを発射させる | ✅ |
| [`updateRemoteState`](./bizapi_control.md#biz3irremote-updateremotestate) | リモコンの最後に送った状態（コマンド文字列）を保存 | ✅ |
| [`addIRRemote`](./bizapi_control.md#biz3irremote-addirremote) | リモコンを Hub 3 に保存 | ✅ |
| [`deleteIRRemote`](./bizapi_control.md#biz3irremote-deleteirremote) | Hub 3 からリモコンを削除 | ✅ |
| [`duplicateIRRemote`](./bizapi_control.md#biz3irremote-duplicateirremote) | リモコンを複製（サーバーが新 UUID を生成。自己学習はキーと赤外線データも複製） | ✅ |
| [`updateRemoteAlias`](./bizapi_control.md#biz3irremote-updateremotealias) | リモコンの別名を変更 | ✅ |
| [`setRemoteKeyOrder`](./bizapi_control.md#biz3irremote-setremotekeyorder) | リモコンのキー順を保存 | ✅ |
| [`getRemoteKeyOrder`](./bizapi_control.md#biz3irremote-getremotekeyorder) | リモコンのキー順を取得 | ✅ |
| [`getIRMode`](./bizapi_control.md#biz3irremote-getirmode) | Hub 3 の現在の赤外線モードを取得 | ✅ |
| [`setIRMode`](./bizapi_control.md#biz3irremote-setirmode) | Hub 3 の赤外線モード（学習/制御）を設定 | ✅ |
| [`subscribeIRMode`](./bizapi_control.md#biz3irremote-subscribeirmode) | Hub 3 の赤外線モード変化通知を購読 | ✅ |
| [`subscribeIRData`](./bizapi_control.md#biz3irremote-subscribeirdata) | Hub 3 が学習した赤外線データを購読 | ✅ |
| [`unsubscribeIRMode`](./bizapi_control.md#biz3irremote-unsubscribeirmode) | 赤外線モード通知の購読解除 | ✅ |
| [`unsubscribeIRData`](./bizapi_control.md#biz3irremote-unsubscribeirdata) | 学習データの購読解除 | ✅ |
| [`matchRemote`](./bizapi_control.md#biz3irremote-matchremote) | 学習した赤外線波形をコードライブラリと照合 | ✅ |
| [`getIRCodes`](./bizapi_control.md#biz3irremote-getircodes) | 自己学習リモコンのキー一覧を取得 | ✅ |
| [`addIRCode`](./bizapi_control.md#biz3irremote-addircode) | 自己学習リモコンにキー（学習した赤外線データ付き）を追加 | ✅ |
| [`updateIRCode`](./bizapi_control.md#biz3irremote-updateircode) | 学習キーの名称を変更 | ✅ |
| [`deleteIRCode`](./bizapi_control.md#biz3irremote-deleteircode) | 学習キーを削除 | ✅ |
| [`addRemoteToMatter`](./bizapi_control.md#biz3irremote-addremotetomatter) | 赤外線リモコンを ON/OFF の 2 動作で Matter デバイスとしてブリッジ | ✅ |

### 予約操作 `biz3Schedule` {#m-biz3schedule}

| メソッド（`op`） | 内容 | API キー |
| --- | --- | :---: |
| [`getScheduleList`](./bizapi_control.md#biz3schedule-getschedulelist) | 現在のユーザーの予約一覧を取得 | — |
| [`cancelSchedule`](./bizapi_control.md#biz3schedule-cancelschedule) | 予約を 1 件取り消す | — |

### Face3 `biz3Face3Qr` {#m-biz3face3qr}

| メソッド（`op`） | 内容 | API キー |
| --- | --- | :---: |
| [`command`](./bizapi_control.md#biz3face3qr-command) | Face3 デバイスにコマンドを送信する。現在はデバイスの起動に使う | — |
| [`list`](./bizapi_control.md#biz3face3qr-list) | 現在のユーザーにバインドされた Face3 デバイスを一覧 | — |
| [`live`](./bizapi_control.md#biz3face3qr-live) | 複数人での視聴 / 通話に使うルームの資格情報（LiveKit）を取得する | — |
| [`viewer`](./bizapi_control.md#biz3face3qr-viewer) | 映像を個別に視聴するための一時的な資格情報（KVS WebRTC）を取得する。有効期間は 15 分 | — |

### メンバー `biz3ManageEmployee` {#m-biz3manageemployee}

| メソッド（`op`） | 内容 | API キー |
| --- | --- | :---: |
| [`get`](./bizapi_members.md#biz3manageemployee-get) | スペースのメンバー一覧を取得する。データは `pubEmployees` でページ単位に届く | ✅ |
| [`add`](./bizapi_members.md#biz3manageemployee-add) | スペースにメンバーを追加する。メール／名前指定（CSV 一括可）またはフレンド QR コード経由 | — |
| [`update`](./bizapi_members.md#biz3manageemployee-update) | メンバー情報（名前／所属／電話）を更新、または自分のニックネームを変更する | — |
| [`delete`](./bizapi_members.md#biz3manageemployee-delete) | スペースからメンバーを削除する | — |
| [`order`](./bizapi_members.md#biz3manageemployee-order) | メンバー一覧の並び順を保存する | — |
| [`currentInfo`](./bizapi_members.md#biz3manageemployee-currentinfo) | ログインユーザー自身のプロフィール（ニックネーム・メール・最近のログイン）を取得する | — |

### ロール `biz3ManageRole` {#m-biz3managerole}

| メソッド（`op`） | 内容 | API キー |
| --- | --- | :---: |
| [`get`](./bizapi_members.md#biz3managerole-get) | スペース内の全ロールを取得する | ✅ |
| [`post`](./bizapi_members.md#biz3managerole-post) | ロールを作成、または既存ロールの閲覧可能ページを上書きする | — |
| [`delete`](./bizapi_members.md#biz3managerole-delete) | ロールを削除する | — |

### メンバーの鍵 `biz3ManageEmployeeDevice` {#m-biz3manageemployeedevice}

| メソッド（`op`） | 内容 | API キー |
| --- | --- | :---: |
| [`add`](./bizapi_members.md#biz3manageemployeedevice-add) | デバイス鍵を 1 人以上のメンバーに共有する（メンバー×デバイスの組ごとに 1 要素） | ✅ |
| [`del`](./bizapi_members.md#biz3manageemployeedevice-del) | メンバーのデバイス鍵を取り消す、またはゲスト鍵を削除する | ✅ |
| [`get`](./bizapi_members.md#biz3manageemployeedevice-get) | メンバーが持つ全デバイス鍵を取得する | ✅ |
| [`group`](./bizapi_members.md#biz3manageemployeedevice-group) | 1 つ以上のデバイスグループの鍵をユーザーグループに共有する（グループ鍵） | ✅ |
| [`updateGuestTag`](./bizapi_members.md#biz3manageemployeedevice-updateguesttag) | ゲスト鍵の表示名（タグ）を変更する | ✅ |
| [`generateQRToken`](./bizapi_members.md#biz3manageemployeedevice-generateqrtoken) | デバイス鍵共有用の QR コードトークンを生成する | ✅ |
| [`redeemQRToken`](./bizapi_members.md#biz3manageemployeedevice-redeemqrtoken) | 読み取った QR コード URL をサーバーで引き換え、実際のデバイス鍵情報を得る | — |

### ユーザーグループ `biz3ManageEmployeeGroup` {#m-biz3manageemployeegroup}

| メソッド（`op`） | 内容 | API キー |
| --- | --- | :---: |
| [`getGroups`](./bizapi_members.md#biz3manageemployeegroup-getgroups) | スペース内の全ユーザーグループを取得する | ✅ |
| [`add`](./bizapi_members.md#biz3manageemployeegroup-add) | ユーザーグループを作成する | ✅ |
| [`update`](./bizapi_members.md#biz3manageemployeegroup-update) | ユーザーグループ名を変更する | ✅ |
| [`deleteGroups`](./bizapi_members.md#biz3manageemployeegroup-deletegroups) | ユーザーグループを一括削除する | ✅ |
| [`addBindUser`](./bizapi_members.md#biz3manageemployeegroup-addbinduser) | ユーザーグループにメンバーを追加する | ✅ |
| [`removeBindUser`](./bizapi_members.md#biz3manageemployeegroup-removebinduser) | ユーザーグループからメンバーを外す | ✅ |
| [`getBindDeviceGroup`](./bizapi_members.md#biz3manageemployeegroup-getbinddevicegroup) | ユーザーグループに付与されたデバイスグループ鍵（グループ鍵）を取得する | ✅ |
| [`removeBindDeviceGroup`](./bizapi_members.md#biz3manageemployeegroup-removebinddevicegroup) | ユーザーグループとデバイスグループ間のグループ鍵を解除する | ✅ |

### デバイスグループ `biz3ManageDeviceGroup` {#m-biz3managedevicegroup}

| メソッド（`op`） | 内容 | API キー |
| --- | --- | :---: |
| [`getGroups`](./bizapi_members.md#biz3managedevicegroup-getgroups) | スペース内の全デバイスグループを取得する | ✅ |
| [`add`](./bizapi_members.md#biz3managedevicegroup-add) | デバイスグループを作成する | ✅ |
| [`update`](./bizapi_members.md#biz3managedevicegroup-update) | デバイスグループ名を変更する | ✅ |
| [`deleteGroups`](./bizapi_members.md#biz3managedevicegroup-deletegroups) | デバイスグループを一括削除する | ✅ |
| [`addBindDevice`](./bizapi_members.md#biz3managedevicegroup-addbinddevice) | デバイスグループにデバイスを追加する | ✅ |
| [`removeBindDevice`](./bizapi_members.md#biz3managedevicegroup-removebinddevice) | デバイスグループからデバイスを外す | ✅ |
| [`getBindUserGroup`](./bizapi_members.md#biz3managedevicegroup-getbindusergroup) | デバイスグループのグループ鍵を持つユーザーグループを取得する | ✅ |
| [`removeBindUserGroup`](./bizapi_members.md#biz3managedevicegroup-removebindusergroup) | デバイスグループとユーザーグループ間のグループ鍵を解除する | ✅ |

### カードと暗証番号 `biz3ManageAccessCtlAuthData` {#m-biz3manageaccessctlauthdata}

| メソッド（`op`） | 内容 | API キー |
| --- | --- | :---: |
| [`getCards`](./bizapi_members.md#biz3manageaccessctlauthdata-getcards) | 認証機器の現在のカードを取得する。データは `pubCardLinkedIDs` で機器ごとにページ単位で届く | ✅ |
| [`getPasscodes`](./bizapi_members.md#biz3manageaccessctlauthdata-getpasscodes) | 認証機器の現在の暗証番号を取得する。データは `pubPasscodeLinkedIDs` で機器ごとにページ単位で届く | ✅ |
| [`getCardsByStpDevice`](./bizapi_members.md#biz3manageaccessctlauthdata-getcardsbystpdevice) | 認証機器に登録されたことのあるすべてのカードを、削除済みも含めてページ単位で取得する | ✅ |
| [`updateCardName`](./bizapi_members.md#biz3manageaccessctlauthdata-updatecardname) | カードの名前を設定する | ✅ |
| [`updatePasscodeName`](./bizapi_members.md#biz3manageaccessctlauthdata-updatepasscodename) | 暗証番号の名前を設定する | ✅ |
| [`updateCardOwner`](./bizapi_members.md#biz3manageaccessctlauthdata-updatecardowner) | カードの所有メンバーを設定・解除する | — |
| [`postCards`](./bizapi_members.md#biz3manageaccessctlauthdata-postcards) | 機器に書き込み済みのカードをクラウドに保存する | ✅ |
| [`postPasscodes`](./bizapi_members.md#biz3manageaccessctlauthdata-postpasscodes) | 機器に書き込み済みの暗証番号をクラウドに保存する | ✅ |
| [`delCards`](./bizapi_members.md#biz3manageaccessctlauthdata-delcards) | 機器でカードを削除した後、クラウド側の対応するデータを削除する | ✅ |
| [`delPasscodes`](./bizapi_members.md#biz3manageaccessctlauthdata-delpasscodes) | 機器で暗証番号を削除した後、クラウド側の対応するデータを削除する | ✅ |
| [`clearCards`](./bizapi_members.md#biz3manageaccessctlauthdata-clearcards) | クラウドに保存された認証機器のカードデータをすべて消去する。機器から読み直すときに使う | ✅ |
| [`clearPasscodes`](./bizapi_members.md#biz3manageaccessctlauthdata-clearpasscodes) | クラウドに保存された認証機器の暗証番号データをすべて消去する。機器から読み直すときに使う | ✅ |

### 現在のユーザー `biz3GetLoginUser` {#m-biz3getloginuser}

| メソッド（`op`） | 内容 | API キー |
| --- | --- | :---: |
| [（`op` なし）](./bizapi_members.md#biz3getloginuser-request) | あるスペース（会社）における現在のユーザーのロール、閲覧可能ページ、上限を取得する | — |

### スペース（会社） `biz3ManageCompany` {#m-biz3managecompany}

| メソッド（`op`） | 内容 | API キー |
| --- | --- | :---: |
| [`get`](./bizapi_members.md#biz3managecompany-get) | 現在ユーザーが所属する全スペースを取得する | — |
| [`add`](./bizapi_members.md#biz3managecompany-add) | 新しいスペース（会社）を作成する | — |
| [`delete`](./bizapi_members.md#biz3managecompany-delete) | 現在のスペースを削除する | — |
| [`updateName`](./bizapi_members.md#biz3managecompany-updatename) | スペース名を変更する | — |

### クラウドからの通知 {#push}

| 通知（`op`） | 内容 | API キー |
| --- | --- | :---: |
| [`pubDeviceStateChange`](./bizapi_control.md#biz3triggerlocker-pubdevicestatechange-server-push) | デバイスの状態が変わった | ✅ |
| [`subscribeIRModeRsp`](./bizapi_control.md#biz3irremote-subscribeirmodersp-server-push) | Hub 3 の赤外線モードが変わった | ✅ |
| [`subscribeIRDataRsp`](./bizapi_control.md#biz3irremote-subscribeirdatarsp-server-push) | Hub 3 が赤外線データを学習した | ✅ |
