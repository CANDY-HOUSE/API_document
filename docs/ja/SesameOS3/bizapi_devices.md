---
title: デバイスと履歴
---
# デバイスと履歴

接続方法とメッセージ形式は [WebSocket API](./bizapi.md) を参照してください。例はアカウントで接続する場合の書き方です。API キーで接続する場合は [`action` を書き換えてください](./bizapi.md#api-key-request)。すべてのメソッドの内容は[メソッド一覧](./bizapi.md#methods)にあります。

メソッド名の後の表示：<Badge type="tip" text="アカウント / API キー" /> はどちらの接続方法でも使えます。<Badge type="warning" text="アカウントのみ" /> はアカウントでの接続でのみ使えます。

## biz3ManageDevice {#biz3managedevice}

デバイス管理：個人／会社デバイス一覧の取得、デバイスの追加・削除、名称変更、リレー有効化、並び順、プッシュ通知設定、充電池スイッチ、単体デバイス状態の取得。

### getUserDevice <Badge type="tip" text="アカウント / API キー" /> {#biz3managedevice-getuserdevice}

ログイン中ユーザーが個人で保有するすべてのデバイス鍵を取得する。API キーで接続する場合は、組織のオーナーの個人デバイスを取得します。[条件](./bizapi.md#personal-devices)を満たす必要があります。

**リクエスト**

追加パラメータはありません。

```json
{
  "action": "biz3ManageDevice",
  "op": "getUserDevice"
}
```

**レスポンス**

| フィールド | 型 | 説明 |
| --- | --- | --- |
| `op` | `string ("PubedUserDevice")` | データは op=getUserDevice ではなく op=PubedUserDevice のプッシュメッセージとしてページ単位で届く。 |
| `data.totalPage` | `number (integer)` | 総ページ数。 |
| `data.data.page` | `number (integer, 1-based)` | 現在のページ番号（1 始まり）。 |
| `data.data.list` | `array of device objects` | このページのデバイス。 |

::: info 補足
データはページ単位で届きます。1 ページ目から `totalPage` まで揃えてから使用し、欠けや `deviceUUID` の重複があれば取得し直してください。
:::

### getCompanyDevice <Badge type="tip" text="アカウント / API キー" /> {#biz3managedevice-getcompanydevice}

会社に登録済みの全デバイスを取得する。取得後、この接続でこれらのデバイスの状態変化を受け取る。

**リクエスト**

| フィールド | 型 | 必須 | 説明 |
| --- | --- | --- | --- |
| `companyID` | `string` | アカウント接続時は必須 | 会社 ID。API キーで接続する場合は省略可 |

```json
{
  "action": "biz3ManageDevice",
  "op": "getCompanyDevice",
  "companyID": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx"
}
```

**レスポンス**

| フィールド | 型 | 説明 |
| --- | --- | --- |
| `op` | `string ("PubedCompanyDevice")` | データは op=PubedCompanyDevice のプッシュメッセージとしてページ単位で届く。 |
| `data.totalPage` | `number (integer)` | 総ページ数。 |
| `data.data.page` | `number (integer, 1-based)` | 現在のページ番号（1 始まり）。 |
| `data.data.list` | `array of device objects` | このページのデバイス。状態 `stateInfo` と並び順の `orderKey` を含む。 |

::: info 補足
ページの扱いは `getUserDevice` と同じです。状態変化は [`pubDeviceStateChange`](./bizapi_control.md#biz3triggerlocker-pubdevicestatechange-server-push) で届きます。再接続後は、もう一度取得すると通知が再開します。
:::

### add <Badge type="tip" text="アカウント / API キー" /> {#biz3managedevice-add}

1 つ以上のデバイス鍵を会社に登録（または更新）する。

**リクエスト**

| フィールド | 型 | 必須 | 説明 |
| --- | --- | --- | --- |
| `companyID` | `string` | アカウント接続時は必須 | 会社 ID。API キーで接続する場合は省略可 |
| `items` | `array of objects` | はい | デバイス鍵オブジェクトの配列。QR コードから解析した場合は {secretKey（hex）, keyIndex（hex）, sesame2PublicKey（hex）, keyLevel（number）, deviceModel（string）, deviceName（string）, deviceUUID（string、大文字）}。他の呼び出し元は getUserDevice/getCompanyDevice のデバイスオブジェクト、またはネイティブアプリが返す鍵オブジェクトをそのまま渡す。 |

```json
{
  "action": "biz3ManageDevice",
  "op": "add",
  "companyID": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
  "items": [
    {
      "deviceUUID": "XXXXXXXX-XXXX-XXXX-XXXX-XXXXXXXXXXXX",
      "deviceName": "Front door",
      "deviceModel": "sesame_5",
      "keyLevel": 0,
      "secretKey": "<hex>",
      "keyIndex": "<hex>",
      "sesame2PublicKey": "<hex>"
    }
  ]
}
```

**レスポンス**

| フィールド | 型 | 説明 |
| --- | --- | --- |
| `success` | `boolean` | 成功したかどうか。 |
| `message` | `string` | 失敗メッセージ。"Limit Exceeded" はプランのデバイス数上限に達したことを示す。 |

::: info 補足
- 呼び出す人がデバイスのオーナーである必要があります。
- デバイス数にはプランごとの上限があり、超えると `message` が `Limit Exceeded` になります。
- 登録済みのデバイスに対して再度呼び出すと、情報が更新されます。
:::

### del <Badge type="tip" text="アカウント / API キー" /> {#biz3managedevice-del}

会社からデバイス鍵を削除する。

**リクエスト**

| フィールド | 型 | 必須 | 説明 |
| --- | --- | --- | --- |
| `companyID` | `string` | アカウント接続時は必須 | 会社 ID。API キーで接続する場合は省略可 |
| `items` | `array of {deviceUUID: string, subUUID: string}` | はい | 削除する鍵の一覧。各項目はデバイス UUID と保持者の subUUID。 |

```json
{
  "action": "biz3ManageDevice",
  "op": "del",
  "companyID": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
  "items": [
    {
      "deviceUUID": "XXXXXXXX-XXXX-XXXX-XXXX-XXXXXXXXXXXX",
      "subUUID": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx"
    }
  ]
}
```

**レスポンス**

| フィールド | 型 | 説明 |
| --- | --- | --- |
| `success` | `boolean` | 成功したかどうか。 |
| `message` | `string` | 失敗メッセージ。 |

::: info 補足
会社から外すだけで、デバイス自体はリセットされません。
:::

### updateName <Badge type="tip" text="アカウント / API キー" /> {#biz3managedevice-updatename}

ユーザーの鍵上のデバイス表示名を変更する。

**リクエスト**

| フィールド | 型 | 必須 | 説明 |
| --- | --- | --- | --- |
| `obj.subUUID` | `string` | はい | 現在のユーザーの subUUID。 |
| `obj.deviceUUID` | `string` | はい | デバイス UUID。 |
| `obj.deviceName` | `string` | はい | 新しい名称（空でないこと）。 |

```json
{
  "action": "biz3ManageDevice",
  "op": "updateName",
  "obj": {
    "subUUID": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
    "deviceUUID": "XXXXXXXX-XXXX-XXXX-XXXX-XXXXXXXXXXXX",
    "deviceName": "New name"
  }
}
```

**レスポンス**

| フィールド | 型 | 説明 |
| --- | --- | --- |
| `success` | `boolean` | 成功したかどうか。 |
| `reqContext.deviceUUID` | `string` | デバイス UUID（リクエストと同じ）。 |
| `reqContext.deviceName` | `string` | 新しい名前（リクエストと同じ）。 |

::: info 補足
パラメータは最上位ではなく `obj` の中に入れます。
:::

### updateRelayEnable <Badge type="tip" text="アカウント / API キー" /> {#biz3managedevice-updaterelayenable}

Hub 3 LTE の各リレーを有効にするかどうかを設定する。

**リクエスト**

| フィールド | 型 | 必須 | 説明 |
| --- | --- | --- | --- |
| `obj.deviceUUID` | `string` | はい | Hub 3 のデバイス UUID。 |
| `obj.enable1` | `number (0\|1)` | いいえ | リレー 1 の有効化：1=有効、0=無効。 |
| `obj.enable2` | `number (0\|1)` | いいえ | リレー 2 の有効化：1=有効、0=無効。 |

```json
{
  "action": "biz3ManageDevice",
  "op": "updateRelayEnable",
  "obj": {
    "deviceUUID": "XXXXXXXX-XXXX-XXXX-XXXX-XXXXXXXXXXXX",
    "enable1": 1
  }
}
```

**レスポンス**

| フィールド | 型 | 説明 |
| --- | --- | --- |
| `success` | `boolean` | 成功したかどうか。 |

::: info 補足
変更するリレーだけを指定します。取得時に `stateInfo.relayInfo.enableN` がない場合は有効を意味します。
:::

### updateDeviceOrderKey <Badge type="warning" text="アカウントのみ" /> {#biz3managedevice-updatedeviceorderkey}

デバイス一覧でのデバイスの並び位置を変更する。

**リクエスト**

| フィールド | 型 | 必須 | 説明 |
| --- | --- | --- | --- |
| `obj.subUUID` | `string` | はい | 移動したデバイス鍵の subUUID。 |
| `obj.deviceUUID` | `string` | はい | 移動したデバイスの UUID。 |
| `obj.prevKey` | `string` | いいえ | 新しい位置の直前のデバイスの orderKey。先頭に移動した場合は無し。 |
| `obj.nextKey` | `string` | いいえ | 新しい位置の直後のデバイスの orderKey。末尾に移動した場合は無し。 |

```json
{
  "action": "biz3ManageDevice",
  "op": "updateDeviceOrderKey",
  "obj": {
    "subUUID": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
    "deviceUUID": "XXXXXXXX-XXXX-XXXX-XXXX-XXXXXXXXXXXX",
    "prevKey": "<orderKey>",
    "nextKey": "<orderKey>"
  }
}
```

**レスポンス**

| フィールド | 型 | 説明 |
| --- | --- | --- |
| `success` | `boolean` | 成功したかどうか。新しい `orderKey` はデバイス一覧を再取得して確認する。 |

::: info 補足
`orderKey` はクラウドが生成します。デバイス一覧から取得してください。
:::

### notifyList <Badge type="warning" text="アカウントのみ" /> {#biz3managedevice-notifylist}

スマートフォンのプッシュトークンごとに、各デバイスの通知がオンかどうかを取得する。

**リクエスト**

| フィールド | 型 | 必須 | 説明 |
| --- | --- | --- | --- |
| `companyID` | `string` | はい | 会社 ID。 |
| `pushToken` | `string` | はい | ネイティブアプリが提供するプッシュトークン。 |

```json
{
  "action": "biz3ManageDevice",
  "op": "notifyList",
  "companyID": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
  "pushToken": "<push-token>"
}
```

**レスポンス**

| フィールド | 型 | 説明 |
| --- | --- | --- |
| `success` | `boolean` | 成功したかどうか。 |
| `message` | `string` | 失敗メッセージ。 |
| `data[].deviceUUID` | `string` | デバイス UUID。 |
| `data[].deviceName` | `string` | デバイス名。 |
| `data[].enablePush` | `boolean` | そのデバイスのプッシュが有効かどうか。 |

### notifyManage <Badge type="warning" text="アカウントのみ" /> {#biz3managedevice-notifymanage}

スマートフォンのプッシュトークンごとに、デバイスの通知をオンまたはオフにする。

**リクエスト**

| フィールド | 型 | 必須 | 説明 |
| --- | --- | --- | --- |
| `companyID` | `string` | はい | 会社 ID。 |
| `pushToken` | `string` | はい | プッシュトークン。 |
| `deviceUUID` | `string` | はい | デバイス UUID。 |
| `enablePush` | `boolean` | はい | true=プッシュ有効、false=無効。 |

```json
{
  "action": "biz3ManageDevice",
  "op": "notifyManage",
  "companyID": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
  "pushToken": "<push-token>",
  "deviceUUID": "XXXXXXXX-XXXX-XXXX-XXXX-XXXXXXXXXXXX",
  "enablePush": true
}
```

**レスポンス**

| フィールド | 型 | 説明 |
| --- | --- | --- |
| `success` | `boolean` | 成功したかどうか。 |
| `message` | `string` | 失敗メッセージ。 |

### switchRecharge <Badge type="tip" text="アカウント / API キー" /> {#biz3managedevice-switchrecharge}

デバイスが充電池を使うかどうかを設定する（電池残量の計算に影響）。

**リクエスト**

| フィールド | 型 | 必須 | 説明 |
| --- | --- | --- | --- |
| `deviceUUID` | `string` | はい | デバイス UUID。 |
| `isRechargeBattery` | `number (0\|1)` | はい | 1=充電池、0=通常の電池。 |

```json
{
  "action": "biz3ManageDevice",
  "op": "switchRecharge",
  "deviceUUID": "XXXXXXXX-XXXX-XXXX-XXXX-XXXXXXXXXXXX",
  "isRechargeBattery": 1
}
```

**レスポンス**

| フィールド | 型 | 説明 |
| --- | --- | --- |
| `success` | `boolean` | 成功したかどうか。 |

::: info 補足
現在の設定はデバイスの `stateInfo.isRechargeBattery` で確認できます。
:::

### getDeviceStatus <Badge type="tip" text="アカウント / API キー" /> {#biz3managedevice-getdevicestatus}

1 台のデバイスの詳細と現在の状態を取得する。

**リクエスト**

| フィールド | 型 | 必須 | 説明 |
| --- | --- | --- | --- |
| `deviceUUID` | `string` | はい | デバイス UUID。 |

```json
{
  "action": "biz3ManageDevice",
  "op": "getDeviceStatus",
  "deviceUUID": "XXXXXXXX-XXXX-XXXX-XXXX-XXXXXXXXXXXX"
}
```

**レスポンス**

| フィールド | 型 | 説明 |
| --- | --- | --- |
| `data` | `array of device objects` | 配列。`data[0]` がデバイスの詳細。空配列はデータなし。 |

::: info 補足
Hub 3 または WiFi モジュールを取得した場合は、そのデバイスと接続中のセサミの状態変化もこの接続に届きます（[`pubDeviceStateChange`](./bizapi_control.md#biz3triggerlocker-pubdevicestatechange-server-push)）。錠を取得しても届かないため、必要な場合は `getCompanyDevice` を使ってください。
:::

## biz3GetDeviceHistory {#biz3getdevicehistory}

デバイス操作履歴：履歴のページ取得、履歴レコードの環境スナップショット取得、レコードの非表示化。

### getHistory <Badge type="tip" text="アカウント / API キー" /> {#biz3getdevicehistory-gethistory}

1 つ以上のデバイスの操作履歴をページ単位で取得する。

**リクエスト**

| フィールド | 型 | 必須 | 説明 |
| --- | --- | --- | --- |
| `companyID` | `string` | アカウント接続時は必須 | 会社 ID。API キーで接続する場合は省略可 |
| `list` | `array of objects` | はい | 取得対象。単一デバイス：[{deviceUUID: string, lastKey: number\|null}]。全デバイス：各項目は {deviceId: string, lastKey: number\|null}（キー名が deviceId である点に注意）。lastKey は前ページ最後のレコードの timestamp、初回は null。 |
| `pageSize` | `number \| null` | いいえ | 1 ページの件数。既定は null（サーバー既定値）、CSV/Excel 出力時は 100。 |

```json
{
  "action": "biz3GetDeviceHistory",
  "op": "getHistory",
  "companyID": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
  "list": [
    {
      "deviceUUID": "XXXXXXXX-XXXX-XXXX-XXXX-XXXXXXXXXXXX",
      "lastKey": null
    }
  ],
  "pageSize": null
}
```

**レスポンス**

| フィールド | 型 | 説明 |
| --- | --- | --- |
| `data` | `array of history records (single-device form)` | 単一デバイスの場合は履歴レコードの配列。空配列はこれ以上無いことを示す。 |
| `data[].device_id` | `string` | デバイス UUID。 |
| `data[].timestamp` | `number` | 記録時刻（ミリ秒）。次ページの `lastKey` にも使う。 |
| `data[].type` | `number` | 履歴の種類（解錠、施錠など）。 |
| `data[].history_tag` | `string (base64) \| object of byte values` | 操作者または鍵の名前。Base64 エンコードした UTF-8 テキスト（バイトのオブジェクトの場合もある）。手動操作の場合はない。 |
| `data[].record_id` | `number \| string` | レコード ID（リストの key に使用）。 |
| `data[].via` | `unknown` | 操作方法（CSV 出力の列としてのみ参照）。 |
| `data[].botHistoryMode` | `string ('script'\|'widget'\|'manual')` | Bot2/Bot3 履歴のトリガー方式：スクリプト、ウィジェットクリック、手動クリック。 |
| `data[].botAlias` | `string` | Bot スクリプトの別名（botHistoryMode=script のとき表示）。 |
| `data[].botViaType` | `unknown` | Bot のトリガー経路種別。表示コンポーネントに渡される。 |
| `data.items` | `array of history records (multi-device form)` | 全デバイス取得時の統合された履歴レコード（フィールドは上記と同じ）。 |
| `data.deviceLastKeys` | `object {deviceUUID: lastKey}` | デバイスごとの次ページ lastKey。次回リクエストで list に戻す。 |
| `data.hasMore` | `boolean` | さらにレコードがあるかどうか。 |

::: info 補足
返却形式は `list` の最初の要素のキー名で決まります：

- `deviceUUID`：そのデバイスだけを取得し、`data` は配列です。
- `deviceId`：複数のデバイスをまとめて取得し、`data` は `{items, deviceLastKeys, hasMore}` です。
:::

### getEnv <Badge type="tip" text="アカウント / API キー" /> {#biz3getdevicehistory-getenv}

履歴が記録された時点の環境データを取得する。

**リクエスト**

| フィールド | 型 | 必須 | 説明 |
| --- | --- | --- | --- |
| `deviceUUID` | `string` | はい | デバイス UUID（レコードの device_id から）。 |
| `timestamp` | `number` | はい | 履歴レコードの timestamp。 |

```json
{
  "action": "biz3GetDeviceHistory",
  "op": "getEnv",
  "deviceUUID": "XXXXXXXX-XXXX-XXXX-XXXX-XXXXXXXXXXXX",
  "timestamp": 1700000000000
}
```

**レスポンス**

| フィールド | 型 | 説明 |
| --- | --- | --- |
| `data` | `array of single-key objects [{key: value}, ...] \| JSON string` | 環境スナップショット：単一キーのオブジェクトの配列で、キーが指標名、値が数値／文字列／配列。JSON 文字列の場合もある。無い場合は {}（データ無し）として扱う。 |

### makeInvisible <Badge type="tip" text="アカウント / API キー" /> {#biz3getdevicehistory-makeinvisible}

履歴を 1 件非表示にする。以後の取得結果には表示されない。

**リクエスト**

| フィールド | 型 | 必須 | 説明 |
| --- | --- | --- | --- |
| `deviceUUID` | `string` | はい | デバイス UUID（レコードの device_id から）。 |
| `timestamp` | `number` | はい | 非表示にするレコードの timestamp。 |

```json
{
  "action": "biz3GetDeviceHistory",
  "op": "makeInvisible",
  "deviceUUID": "XXXXXXXX-XXXX-XXXX-XXXX-XXXXXXXXXXXX",
  "timestamp": 1700000000000
}
```

**レスポンス**

| フィールド | 型 | 説明 |
| --- | --- | --- |
| `success` | `boolean` | 成功したかどうか。 |

## biz3GetDeviceBatteryRecord {#biz3getdevicebatteryrecord}

デバイスの電池電圧記録：ページ取得とレコードの非表示化。

### get <Badge type="tip" text="アカウント / API キー" /> {#biz3getdevicebatteryrecord-get}

デバイスの最新の電池電圧と残量を取得する。

**リクエスト**

| フィールド | 型 | 必須 | 説明 |
| --- | --- | --- | --- |
| `deviceUUID` | `string` | はい | デバイス UUID。 |

```json
{
  "action": "biz3GetDeviceBatteryRecord",
  "op": "get",
  "deviceUUID": "XXXXXXXX-XXXX-XXXX-XXXX-XXXXXXXXXXXX"
}
```

**レスポンス**

| フィールド | 型 | 説明 |
| --- | --- | --- |
| `data.batteryPercentage` | `number` | 電池残量（%）。電池の記録がない場合は返らない。 |
| `data.batteryVoltage` | `number` | 電池電圧（V）。電池の記録がない場合は返らない。 |
| `data.isRechargeBattery` | `boolean \| number` | 充電池を使っているかどうか。 |

### batch-get <Badge type="tip" text="アカウント / API キー" /> {#biz3getdevicebatteryrecord-batch-get}

デバイスの電池電圧と残量の記録をページ単位で取得する。

**リクエスト**

| フィールド | 型 | 必須 | 説明 |
| --- | --- | --- | --- |
| `deviceUUID` | `string` | はい | デバイス UUID。 |
| `lastEvaluatedKey` | `any \| null` | いいえ | ページングカーソル。前回レスポンスの data.lastEvaluatedKey をそのまま返す。初回は null。 |
| `pageSize` | `number` | はい | 1 ページの件数：アプリ内は 50、Web は 100。 |

```json
{
  "action": "biz3GetDeviceBatteryRecord",
  "op": "batch-get",
  "deviceUUID": "XXXXXXXX-XXXX-XXXX-XXXX-XXXXXXXXXXXX",
  "lastEvaluatedKey": null,
  "pageSize": 100
}
```

**レスポンス**

| フィールド | 型 | 説明 |
| --- | --- | --- |
| `data.records` | `array of objects` | 電池記録の配列（無い場合は空とみなす）。 |
| `data.records[].ts` | `number` | 記録時刻（Unix 秒）。 |
| `data.records[].light` | `number` | 軽負荷時の電圧（mV）。 |
| `data.records[].heavy` | `number` | 重負荷時電圧（mV）。-1 は値無し。 |
| `data.records[].lightPercentage` | `number` | 軽負荷電圧に対応する電池残量（%）。 |
| `data.records[].heavyPercentage` | `number` | 重負荷電圧に対応する電池残量（%）。 |
| `data.lastEvaluatedKey` | `any \| null` | 次ページのカーソル。空ならこれ以上データ無し。 |

::: info 補足
次のページほど古い記録です。WiFi モジュールには電池の記録がありません。
:::

### makeInvisible <Badge type="tip" text="アカウント / API キー" /> {#biz3getdevicebatteryrecord-makeinvisible}

電池の記録を 1 件非表示にする。以後の取得結果には表示されない。

**リクエスト**

| フィールド | 型 | 必須 | 説明 |
| --- | --- | --- | --- |
| `deviceUUID` | `string` | はい | デバイス UUID。 |
| `timestamp_second` | `number` | はい | 非表示にするレコードの ts（Unix 秒）。 |

```json
{
  "action": "biz3GetDeviceBatteryRecord",
  "op": "makeInvisible",
  "deviceUUID": "XXXXXXXX-XXXX-XXXX-XXXX-XXXXXXXXXXXX",
  "timestamp_second": 1700000000
}
```

**レスポンス**

| フィールド | 型 | 説明 |
| --- | --- | --- |
| `success` | `boolean` | 成功したかどうか。 |
| `data.timestamp_second` | `number` | 非表示にした記録の時刻（リクエストと同じ）。 |

## biz3GetDeviceEmployeeKeys {#biz3getdeviceemployeekeys}

デバイスの全鍵保持者（従業員とゲスト鍵）を取得する。

### get <Badge type="tip" text="アカウント / API キー" /> {#biz3getdeviceemployeekeys-get}

デバイスの鍵を持つ全員を取得する。ゲスト鍵も含む。

**リクエスト**

| フィールド | 型 | 必須 | 説明 |
| --- | --- | --- | --- |
| `companyID` | `string` | アカウント接続時は必須 | 会社 ID。API キーで接続する場合は省略可 |
| `deviceUUID` | `string` | はい | デバイス UUID。 |
| `limit` | `number (0) \| undefined` | いいえ | 0 または未指定で op=get となる（管理モードは 0、その他の再取得では省略）。 |

```json
{
  "action": "biz3GetDeviceEmployeeKeys",
  "op": "get",
  "companyID": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
  "deviceUUID": "XXXXXXXX-XXXX-XXXX-XXXX-XXXXXXXXXXXX",
  "limit": 0
}
```

**レスポンス**

| フィールド | 型 | 説明 |
| --- | --- | --- |
| `data` | `array of objects` | 鍵保持者の一覧。 |
| `data[].subUUID` | `string` | 保持者の subUUID（ゲスト鍵そのものの項目には無い場合がある）。 |
| `data[].keyLevel` | `number` | 0=オーナー、1=マネージャー、2=ゲスト。 |
| `data[].startAt` | `number` | ゲスト鍵（keyLevel=2）の有効期間開始（Unix 秒）。 |
| `data[].endAt` | `number` | ゲスト鍵の有効期間終了（Unix 秒）。startAt/endAt が無ければ常時利用として表示。 |
| `data[].employeeName` | `string` | ユーザー名。ゲスト鍵ではタイムスタンプ形式の場合がある。 |
| `data[].employeeEmail` | `string` | ユーザーのメールアドレス（任意）。 |
| `data[].guestKeyId` | `string` | ゲスト鍵 ID。空でなければゲスト鍵の項目。 |
| `data[].secretKey` | `string` | あるゲスト鍵の `guestKeyId` と一致する場合、その人はそのゲスト鍵で取得したことを表す。 |
| `hasMore` | `boolean` | トップレベル：返却分以外にさらに保持者がいるかどうか。 |

### getLimited <Badge type="tip" text="アカウント / API キー" /> {#biz3getdeviceemployeekeys-getlimited}

鍵の保持者を先頭 N 件だけ取得する。

**リクエスト**

| フィールド | 型 | 必須 | 説明 |
| --- | --- | --- | --- |
| `companyID` | `string` | アカウント接続時は必須 | 会社 ID。API キーで接続する場合は省略可 |
| `deviceUUID` | `string` | はい | デバイス UUID。 |
| `limit` | `number (>0)` | はい | 返却する最大件数。 |

```json
{
  "action": "biz3GetDeviceEmployeeKeys",
  "op": "getLimited",
  "companyID": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
  "deviceUUID": "XXXXXXXX-XXXX-XXXX-XXXX-XXXXXXXXXXXX",
  "limit": 5
}
```

**レスポンス**

| フィールド | 型 | 説明 |
| --- | --- | --- |
| `data` | `array of objects` | 鍵保持者の一覧。フィールドは op=get と同じ。 |
| `hasMore` | `boolean` | さらに保持者がいる場合は `true`。`data` と同じ階層。 |
