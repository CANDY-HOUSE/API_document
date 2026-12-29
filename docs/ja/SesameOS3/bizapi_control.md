---
title: デバイス操作
---
# デバイス操作

接続方法とメッセージ形式は [WebSocket API](./bizapi.md) を参照してください。例はアカウントで接続する場合の書き方です。API キーで接続する場合は [`action` を書き換えてください](./bizapi.md#api-key-request)。すべてのメソッドの内容は[メソッド一覧](./bizapi.md#methods)にあります。

メソッド名の後の表示：<Badge type="tip" text="アカウント / API キー" /> はどちらの接続方法でも使えます。<Badge type="warning" text="アカウントのみ" /> はアカウントでの接続でのみ使えます。

## biz3OperateIoT {#biz3operateiot}

クラウド経由で Hub 3 または Sesame Touch などの認証機器にコマンドを送信する。

### cmd <Badge type="tip" text="アカウント / API キー" /> {#biz3operateiot-cmd}

Hub 3 にコマンドを送信する：セサミの追加 / 削除、ファームウェア更新、LED の明るさ、リレー、Matter ペアリング、WiFi 設定の消去。

**リクエスト**

| フィールド | 型 | 必須 | 説明 |
| --- | --- | --- | --- |
| `action` | `string` | はい | 固定値 'biz3OperateIoT' |
| `op` | `string` | はい | 固定値 'cmd' |
| `topic` | `string` | はい | 'wm2' + Hub 3 の番号 + 'cmd'。UUID が `00000000-055A-FD81-0D00-` で始まる Hub 3 は最後の区切り（12 桁）だけ、Hub 3 Pro は UUID 全体を使う |
| `payload` | `string (base64)` | はい | base64(署名 4 バイト ‖ cmd 1 バイト ‖ 対象デバイスの UUID 文字列 ‖ 追加データ)。署名は対象デバイスの秘密鍵で計算し、方法は [`biz3TriggerLocker`](#biz3triggerlocker-request) の `sign` と同じ。101 / 103 の対象デバイスは Hub 3。cmd と追加データは下の表を参照 |

```json
{
  "action": "biz3OperateIoT",
  "op": "cmd",
  "topic": "wm2xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxxcmd",
  "payload": "<base64(sign|cmd|device_id|extra)>"
}
```

**レスポンス**

| フィールド | 型 | 説明 |
| --- | --- | --- |
| `action` | `string` | 'biz3OperateIoT' |
| `op` | `number \| string` | デバイスが報告したコマンド番号 |
| `UUID` | `string (optional)` | 報告元デバイスの UUID。touch_id より優先 |
| `touch_id` | `string (optional)` | UUID が無い場合のデバイス識別子 |
| `data` | `object (optional)` | デバイスが報告したデータ |
| `data.progress` | `number (cmd 3)` | DFU 進捗（負値は接続/開始などの段階、完了/中断の値を含む） |
| `data.versionTag` | `string (cmd 3)` | 更新完了後の新ファームウェアバージョン |
| `data.UUID` | `string (cmd 3)` | 進捗を報告したデバイスの UUID |
| `data.ledDuty` | `number 0-255 (cmd 92)` | 現在の LED の明るさ（0～255） |
| `data.qrCode` | `string (cmd 137)` | Matter ペアリング QR コード内容 |
| `data.manualCode` | `string (cmd 137)` | Matter 手動ペアリングコード |
| `data.statusCode` | `number (cmd 153)` | ペアリングウィンドウを開いた結果。0 = 成功 |

::: info 補足
コマンド番号 cmd と追加データ：

| cmd | 動作 | 追加データ |
| --- | --- | --- |
| `3` | ファームウェア更新 | なし |
| `92` | LED の明るさの取得・設定 | 操作 1 バイト（1=設定、2=取得）‖ 明るさ 1 バイト（0～255） |
| `101` | セサミの追加 | セサミの UUID 16 バイト ‖ セサミの秘密鍵 16 バイト ‖ 名前の長さ 1 バイト ‖ 名前（UTF-8）‖ 製品種別 1 バイト ‖ Matter 製品種別 1 バイト |
| `103` | セサミの削除 | 101 と同じ |
| `137` | Matter ペアリングコードの取得 | なし |
| `153` | Matter ペアリングの受付を開始 | なし |
| `208` | リレーの開閉 | リレー番号 1 バイト（1 または 2）‖ 動作 1 バイト（0=オフ、1=オン） |
| `210` | WiFi 設定の消去 | なし |

- ファームウェアは固定長で検証します。セサミの鍵がない場合は 16 バイトの 0 で埋めないと、コマンドは無視されます。
- レスポンスの `op` は `cmd` ではなく、デバイスが報告したコマンド番号（数値）です。
- 組織に登録されていない Hub 3 に API キーで送信する場合、使えるのは 101 / 103 だけで（条件を満たす[オーナーの個人デバイス](./bizapi.md#personal-devices)を除く）、実行結果は届きません。[セサミを Hub 3 に追加する](./bizapi.md#add-to-hub3) を参照してください。
:::

### コマンド番号 (Sesame Touch) <Badge type="tip" text="アカウント / API キー" /> {#biz3operateiot-cmdcode-number-touch-pro}

Sesame Touch などの認証機器にカード・暗証番号のコマンドを送信する。`op` にはコマンド番号を指定する。

**リクエスト**

| フィールド | 型 | 必須 | 説明 |
| --- | --- | --- | --- |
| `action` | `string` | はい | 固定値 'biz3OperateIoT' |
| `op` | `number` | はい | コマンドコード（payload 先頭バイトと同じ）：109 カード取得、125 パスコード取得、114/130 カード/パスコードモード設定、140 カード追加、138 パスコード追加、108 カード削除、124 パスコード削除、107/123 カード/パスコード名称変更、137 パスコード値変更、182/184 カード/パスコード一括追加、183/185 カード/パスコード一括削除 |
| `topic` | `string` | はい | 'stp' + 認証デバイス UUID + 'cmd' |
| `payload` | `string (base64)` | はい | 先頭バイトはコード。109/125：コードのみ。114/130：[code, mode]、mode 0=認証 1=登録。140/138：41 バイト [code, 0xF0(USED), 種別(カード 0x80=IoT 追加 / パスコード 0x00), idLen, id を 16B に 0 埋め, nameUUIDLen(16), nameUUID 16B, 末尾 0×4]。108/124：[code, id バイト]。107/123：[code, idLen, id, 新 nameUUID 16B]。137：[code, 旧値長, 旧値, 新値]。182/184：分割 [code, offset 下位, offset 上位, total 下位, total 上位, データ...]、1 パケット最大 4910 バイト、データは (idLen, id, nameUUIDLen, nameUUID) の繰り返し。183/185：[code, (len, id)×N] |

```json
{
  "action": "biz3OperateIoT",
  "op": 109,
  "topic": "stpxxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxxcmd",
  "payload": "bQ=="
}
```

**レスポンス**

| フィールド | 型 | 説明 |
| --- | --- | --- |
| `action` | `string` | 'biz3OperateIoT' |
| `op` | `number \| string` | デバイスが報告したコマンド番号 |
| `UUID` | `string (optional)` | 報告元デバイスの UUID。touch_id より優先 |
| `touch_id` | `string (optional)` | UUID が無い場合のデバイス識別子 |
| `data` | `object (optional)` | デバイスが報告したデータ |
| `data.status` | `string (182/184) \| any (114)` | 一括追加の進み具合：`Ok` 完了、`Pending` 待機、`N/...` は N-1 バイト目から再送。コマンド 114 ではカード登録の状態 |
| `data.c` | `string (hex, 107)` | カード情報（16 進）。`cardID` などを含む |
| `data.p` | `string (hex, 123)` | 暗証番号の情報（16 進） |
| `data.stpUUID` | `string (110/126 notify)` | カードまたは暗証番号が変わった機器の UUID。受け取ったら一覧を再取得する |
| `data.reqContext` | `object {topic, payload} (183/185)` | 元のリクエストの `topic` と `payload`。機器と削除した ID を確認できる |
| `data.wifi_state / cards_num / fingerprints_num / keyboards_num` | `any / number (op 81 push)` | 機器の状態の通知：WiFi の状態と、カード・指紋・暗証番号の数 |

::: info 補足
- 140 / 138 の `nameUUID` は呼び出し側でランダムに生成します（UUID v4）。
- 109 / 125 は機器にデータを報告させるだけです。カードと暗証番号の一覧は [`biz3ManageAccessCtlAuthData`](./bizapi_members.md#biz3manageaccessctlauthdata) で取得してください。
- 137 は Hub 3 では Matter ペアリングコードの取得、認証機器では暗証番号の変更を意味します。
- 名前の変更（107 / 123）で約 15 秒応答がない場合は、機器と Hub 3 の接続を確認してください。
:::

## biz3TriggerLocker {#biz3triggerlocker}

遠隔で解錠・施錠・切り替え、または Bot の動作を実行する。

### `biz3TriggerLocker` <Badge type="tip" text="アカウント / API キー" /> {#biz3triggerlocker-request}

解錠・施錠・切り替え、または Bot の動作を実行する。`op` はなく、`cmd` で動作を指定する。

**リクエスト**

| フィールド | 型 | 必須 | 説明 |
| --- | --- | --- | --- |
| `action` | `string` | はい | 固定値 'biz3TriggerLocker' |
| `cmd` | `number` | いいえ | コマンドコード、既定 88。82 = 施錠、83 = 解錠、88 = トグル、89 = Bot クリック、170 + n = Bot スクリプト n 実行 |
| `sign` | `string (8 hex chars)` | はい | 小文字 16 進 8 文字。アルゴリズム Cmac.cmacTime(secretKey)：現在の Unix 秒を uint32 リトルエンディアン 4 バイトにし、0 バイト目（最下位）を捨てて 1〜3 バイト目の 3 バイトをメッセージとする。デバイス secretKey（16 進文字列→16 バイト、AES-128）で AES-CMAC（RFC 4493 のサブキー/パディング）を計算し、先頭 4 バイトを 16 進化。 |
| `history` | `string (base64)` | はい | base64(hex('000c' + ハイフンを除いた uuid))。uuid には操作者の `subUUID` を指定すると履歴にそのユーザーが表示される。ない場合は `ffffffff-ffff-ffff-ffff-ffffffffffff` |
| `device_id` | `string (UUID)` | はい | 対象 Sesame デバイス UUID |

```json
{
  "action": "biz3TriggerLocker",
  "cmd": 88,
  "sign": "xxxxxxxx",
  "history": "<base64(000c + uuid hex)>",
  "device_id": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx"
}
```

**レスポンス**

成功したかどうかは `success` で確認します。

::: info 補足
- ユーザー ID がない場合は `history` の uuid 部分をすべて `f` にします。履歴では未ログインユーザーとして表示されます。
- 実行後の状態（[`pubDeviceStateChange`](#biz3triggerlocker-pubdevicestatechange-server-push)）を受け取るには、先に同じ接続で [`getCompanyDevice`](./bizapi_devices.md#biz3managedevice-getcompanydevice) を呼び出してください。
:::

### pubDeviceStateChange <Badge type="tip" text="アカウント / API キー" /> {#biz3triggerlocker-pubdevicestatechange-server-push}

クラウドからの通知：デバイスの状態が変わった。

**通知の内容**

| フィールド | 型 | 説明 |
| --- | --- | --- |
| `op` | `string` | 'pubDeviceStateChange' |
| `data` | `object {deviceUUID, stateInfo?, ...}` | `deviceUUID` は変化したデバイス、`stateInfo` は変化した状態だけを含む |

## biz3InvokeWebAPIs {#biz3invokewebapis}

WebSocket から [RESTful API](./webapi.md) の状態取得・履歴取得・施解錠を呼び出す。

### webapi_ssm_shadow_get <Badge type="tip" text="アカウント / API キー" /> {#biz3invokewebapis-webapi-ssm-shadow-get}

デバイスの現在の状態を取得する。結果は RESTful API と同じ。

**リクエスト**

| フィールド | 型 | 必須 | 説明 |
| --- | --- | --- | --- |
| `action` | `string` | はい | 固定値 'biz3InvokeWebAPIs' |
| `apiKeyId` | `string` | アカウント接続時は必須 | 開発者 API キーの ID。API キーで接続する場合は省略可（クラウドが自動で補う） |
| `op` | `string` | はい | 'webapi_ssm_shadow_get' |
| `query` | `object {device_id: string}` | はい | 対象デバイス UUID |
| `body` | `object` | はい | 常に {} |

```json
{
  "action": "biz3InvokeWebAPIs",
  "op": "webapi_ssm_shadow_get",
  "apiKeyId": "xxxxxxxx",
  "query": {
    "device_id": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx"
  },
  "body": {}
}
```

**レスポンス**

| フィールド | 型 | 説明 |
| --- | --- | --- |
| `op` | `string` | リクエストと同じ |
| `data` | `any` | RESTful API の返却内容 |
| `code` | `number` | Web API の HTTP ステータス。[RESTful API](./webapi.md) を参照 |
| `success` | `boolean` | `code` が 200 のとき true |
| `reason` | `string` | 失敗時の理由コード（例：`QUOTA_EXCEEDED`、`NO_GATEWAY`）。ない場合は空文字列 |
| `message` | `string` | 失敗時の原文 |

### webapi_history_get <Badge type="tip" text="アカウント / API キー" /> {#biz3invokewebapis-webapi-history-get}

デバイスの操作履歴をページ単位で取得する。結果は RESTful API と同じ。

**リクエスト**

| フィールド | 型 | 必須 | 説明 |
| --- | --- | --- | --- |
| `action` | `string` | はい | 固定値 'biz3InvokeWebAPIs' |
| `apiKeyId` | `string` | アカウント接続時は必須 | 開発者 API キーの ID。API キーで接続する場合は省略可（クラウドが自動で補う） |
| `op` | `string` | はい | 'webapi_history_get' |
| `query` | `object {device_id: string, page: number, lg: number, isBiz: boolean}` | はい | `device_id` デバイス UUID；`page` ページ番号（0 から）；`lg` 1 ページの件数；`isBiz` は常に `true` |
| `body` | `object` | はい | 常に {} |

```json
{
  "action": "biz3InvokeWebAPIs",
  "op": "webapi_history_get",
  "apiKeyId": "xxxxxxxx",
  "query": {
    "device_id": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
    "page": 0,
    "lg": 5,
    "isBiz": true
  },
  "body": {}
}
```

**レスポンス**

| フィールド | 型 | 説明 |
| --- | --- | --- |
| `op` | `string` | リクエストと同じ |
| `data` | `any` | RESTful API の返却内容 |
| `code` | `number` | Web API の HTTP ステータス。[RESTful API](./webapi.md) を参照 |
| `success` | `boolean` | `code` が 200 のとき true |
| `reason` | `string` | 失敗時の理由コード（例：`QUOTA_EXCEEDED`、`NO_GATEWAY`）。ない場合は空文字列 |
| `message` | `string` | 失敗時の原文 |

### webapi_cmd_send <Badge type="tip" text="アカウント / API キー" /> {#biz3invokewebapis-webapi-cmd-send}

解錠・施錠・切り替え、または Bot の動作を実行する。結果は RESTful API と同じ。

**リクエスト**

| フィールド | 型 | 必須 | 説明 |
| --- | --- | --- | --- |
| `action` | `string` | はい | 固定値 'biz3InvokeWebAPIs' |
| `apiKeyId` | `string` | アカウント接続時は必須 | 開発者 API キーの ID。API キーで接続する場合は省略可（クラウドが自動で補う） |
| `op` | `string` | はい | 'webapi_cmd_send' |
| `body` | `object {cmd: number, history: string, sign: string, device_id: string}` | はい | `cmd`・`sign`・`device_id` は [`biz3TriggerLocker`](#biz3triggerlocker-request) と同じ；`history` = base64(hex('000c' + ハイフンを除いた `subUUID`)) |

```json
{
  "action": "biz3InvokeWebAPIs",
  "op": "webapi_cmd_send",
  "apiKeyId": "xxxxxxxx",
  "body": {
    "cmd": 88,
    "history": "<base64>",
    "sign": "xxxxxxxx",
    "device_id": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx"
  }
}
```

**レスポンス**

| フィールド | 型 | 説明 |
| --- | --- | --- |
| `op` | `string` | リクエストと同じ |
| `data` | `any` | RESTful API の返却内容 |
| `code` | `number` | Web API の HTTP ステータス。[RESTful API](./webapi.md) を参照 |
| `success` | `boolean` | `code` が 200 のとき true |
| `reason` | `string` | 失敗時の理由コード（例：`QUOTA_EXCEEDED`、`NO_GATEWAY`）。ない場合は空文字列 |
| `message` | `string` | 失敗時の原文 |

## biz3Schedule {#biz3schedule}

現在のユーザーの予約操作（時刻指定の施錠・解錠・ファーム更新など）の一覧取得と取消。

### getScheduleList <Badge type="warning" text="アカウントのみ" /> {#biz3schedule-getschedulelist}

現在のユーザーの予約一覧を取得。

**リクエスト**

| フィールド | 型 | 必須 | 説明 |
| --- | --- | --- | --- |
| `action` | `string` | はい | 固定値 'biz3Schedule' |
| `op` | `string` | はい | 'getScheduleList' |
| `userId` | `string (UUID)` | はい | 現在のユーザー `subUUID` |

```json
{
  "action": "biz3Schedule",
  "op": "getScheduleList",
  "userId": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx"
}
```

**レスポンス**

| フィールド | 型 | 説明 |
| --- | --- | --- |
| `data` | `array of {scheduleId, deviceName, action, displayTime}` | 予約の配列。scheduleId、deviceName、action（lock・unlock・upgrade_firmware など）、displayTime（'YYYY-MM-DD HH:mm'・'HH:mm' または任意の文字列） |

### cancelSchedule <Badge type="warning" text="アカウントのみ" /> {#biz3schedule-cancelschedule}

予約を 1 件取り消す。

**リクエスト**

| フィールド | 型 | 必須 | 説明 |
| --- | --- | --- | --- |
| `action` | `string` | はい | 固定値 'biz3Schedule' |
| `op` | `string` | はい | 'cancelSchedule' |
| `userId` | `string (UUID)` | はい | 現在のユーザー `subUUID` |
| `scheduleId` | `string` | はい | 取り消す予約の ID |

```json
{
  "action": "biz3Schedule",
  "op": "cancelSchedule",
  "userId": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
  "scheduleId": "xxxxxxxx"
}
```

**レスポンス**

成功したかどうかは `success` で確認します。

## biz3IRRemote {#biz3irremote}

Hub 3 赤外線リモコン：コードライブラリ検索、赤外線発射、リモコン・学習キーの CRUD、学習モードとデータ購読、Matter ブリッジ。

### getRemoteList <Badge type="tip" text="アカウント / API キー" /> {#biz3irremote-getremotelist}

赤外線種別ごとのリモコン機種一覧をページ単位で取得。

**リクエスト**

| フィールド | 型 | 必須 | 説明 |
| --- | --- | --- | --- |
| `action` | `string` | はい | 固定値 'biz3IRRemote' |
| `op` | `string` | はい | 'getRemoteList' |
| `type` | `string \| number` | はい | 赤外線種別：0x2000 テレビ、0x8000 扇風機、0xC000 エアコン、0xE000 照明、0xFE00 自己学習 |
| `companyID` | `string` | アカウント接続時は必須 | 会社 ID。API キーで接続する場合は省略可 |
| `pagination` | `object {page: number, pageSize: number}` | はい | ページ（1 始まり）とページサイズ（既定 200） |

```json
{
  "action": "biz3IRRemote",
  "op": "getRemoteList",
  "type": "8192",
  "companyID": "xxxxxxxx",
  "pagination": {
    "page": 1,
    "pageSize": 200
  }
}
```

**レスポンス**

| フィールド | 型 | 説明 |
| --- | --- | --- |
| `success` | `boolean` | 成功したかどうか |
| `code` | `number` | エラーコード。406 は無通知（データ無し、例：コード表にキーが無い） |
| `message` | `string` | エラーメッセージ |
| `data.data` | `array` | リモコン機種の配列（currentPage=1 なら置換、それ以外は追加） |
| `data.pagination` | `object {currentPage, pageSize, totalCount, hasMore}` | ページ情報。hasMore で追加読み込みを判定 |
| `data.dataVersion` | `string` | 一覧のデータバージョン。ページ取得中に変わった場合は、最初のページから取得し直してください |

### getRemoteListVersion <Badge type="tip" text="アカウント / API キー" /> {#biz3irremote-getremotelistversion}

リモコン機種一覧のデータバージョンを取得する。ローカルキャッシュが古いかどうかの判定に使う。

**リクエスト**

| フィールド | 型 | 必須 | 説明 |
| --- | --- | --- | --- |
| `action` | `string` | はい | 固定値 'biz3IRRemote' |
| `op` | `string` | はい | 'getRemoteListVersion' |
| `type` | `string \| number` | はい | 赤外線種別：0x2000 テレビ、0x8000 扇風機、0xC000 エアコン、0xE000 照明、0xFE00 自己学習 |
| `companyID` | `string` | アカウント接続時は必須 | 会社 ID。API キーで接続する場合は省略可 |
| `silent` | `boolean` | はい | 常に `true`。`reqContext.silent` でそのまま返る |

```json
{
  "action": "biz3IRRemote",
  "op": "getRemoteListVersion",
  "type": "8192",
  "companyID": "xxxxxxxx",
  "silent": true
}
```

**レスポンス**

| フィールド | 型 | 説明 |
| --- | --- | --- |
| `success` | `boolean` | 成功したかどうか |
| `code` | `number` | エラーコード。406 は無通知（データ無し、例：コード表にキーが無い） |
| `message` | `string` | エラーメッセージ |
| `data.dataVersion` | `string` | 最新データバージョン |
| `reqContext.silent` | `boolean` | silent フラグの返送 |

### searchRemoteList <Badge type="tip" text="アカウント / API キー" /> {#biz3irremote-searchremotelist}

キーワードで赤外線種別のリモコン機種を検索。

**リクエスト**

| フィールド | 型 | 必須 | 説明 |
| --- | --- | --- | --- |
| `action` | `string` | はい | 固定値 'biz3IRRemote' |
| `op` | `string` | はい | 'searchRemoteList' |
| `type` | `string \| number` | はい | 赤外線種別：0x2000 テレビ、0x8000 扇風機、0xC000 エアコン、0xE000 照明、0xFE00 自己学習 |
| `companyID` | `string` | アカウント接続時は必須 | 会社 ID。API キーで接続する場合は省略可 |
| `searchTerm` | `string` | はい | 検索キーワード。空にはできない |
| `pagination` | `object {page: 1, pageSize: 1000}` | はい | 常に 1 ページ目、最大 1000 件 |

```json
{
  "action": "biz3IRRemote",
  "op": "searchRemoteList",
  "type": "8192",
  "companyID": "xxxxxxxx",
  "searchTerm": "keyword",
  "pagination": {
    "page": 1,
    "pageSize": 1000
  }
}
```

**レスポンス**

| フィールド | 型 | 説明 |
| --- | --- | --- |
| `success` | `boolean` | 成功したかどうか |
| `code` | `number` | エラーコード。406 は無通知（データ無し、例：コード表にキーが無い） |
| `message` | `string` | エラーメッセージ |
| `data.data` | `array` | 検索結果の配列 |

### sendIR <Badge type="tip" text="アカウント / API キー" /> {#biz3irremote-sendir}

Hub 3 に赤外線コードを発射させる。

**リクエスト**

| フィールド | 型 | 必須 | 説明 |
| --- | --- | --- | --- |
| `action` | `string` | はい | 固定値 'biz3IRRemote' |
| `op` | `string` | はい | 'sendIR' |
| `deviceId` | `string (UUID)` | はい | Hub 3 デバイス UUID |
| `command` | `string` | はい | `remoteEmit`：16 進のコマンド文字列；`learnEmit`：学習キーの `keyUUID` |
| `operation` | `string` | はい | 'remoteEmit'（コードライブラリ）または 'learnEmit'（自己学習） |
| `irType` | `string \| number` | はい | リモコン type（getRemoteList.type 参照） |
| `companyID` | `string` | アカウント接続時は必須 | 会社 ID。API キーで接続する場合は省略可 |
| `irDeviceUUID` | `string` | はい | リモコン UUID。未保存なら空文字 |

```json
{
  "action": "biz3IRRemote",
  "op": "sendIR",
  "deviceId": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
  "command": "<hex>",
  "operation": "remoteEmit",
  "irType": "8192",
  "companyID": "xxxxxxxx",
  "irDeviceUUID": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx"
}
```

**レスポンス**

| フィールド | 型 | 説明 |
| --- | --- | --- |
| `success` | `boolean` | 成功したかどうか |
| `code` | `number` | エラーコード。406 は無通知（データ無し、例：コード表にキーが無い） |
| `message` | `string` | エラーメッセージ |
| `data` | `any` | ログのみ |

::: info 補足
`code` が 406 の場合、コード表にそのキーがありません。
:::

### updateRemoteState <Badge type="tip" text="アカウント / API キー" /> {#biz3irremote-updateremotestate}

リモコンの最後に送った状態（コマンド文字列）を保存。

**リクエスト**

| フィールド | 型 | 必須 | 説明 |
| --- | --- | --- | --- |
| `action` | `string` | はい | 固定値 'biz3IRRemote' |
| `op` | `string` | はい | 'updateRemoteState' |
| `deviceId` | `string (UUID)` | はい | Hub 3 デバイス UUID |
| `uuid` | `string (UUID)` | はい | リモコン UUID |
| `state` | `string` | はい | 最後に送ったコマンド文字列 |
| `companyID` | `string` | アカウント接続時は必須 | 会社 ID。API キーで接続する場合は省略可 |

```json
{
  "action": "biz3IRRemote",
  "op": "updateRemoteState",
  "deviceId": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
  "uuid": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
  "state": "<hex>",
  "companyID": "xxxxxxxx"
}
```

**レスポンス**

| フィールド | 型 | 説明 |
| --- | --- | --- |
| `success` | `boolean` | 成功したかどうか |
| `code` | `number` | エラーコード。406 は無通知（データ無し、例：コード表にキーが無い） |
| `message` | `string` | エラーメッセージ |

### addIRRemote <Badge type="tip" text="アカウント / API キー" /> {#biz3irremote-addirremote}

リモコンを Hub 3 に保存。

**リクエスト**

| フィールド | 型 | 必須 | 説明 |
| --- | --- | --- | --- |
| `action` | `string` | はい | 固定値 'biz3IRRemote' |
| `op` | `string` | はい | 'addIRRemote' |
| `remote` | `object {uuid, model, state, alias, code, type, deviceUUID, keys: []}` | はい | `uuid` は呼び出し側で生成；`model` / `alias` / `code` / `type` は選んだ機種の値；`state` は現在のコマンド文字列（自己学習リモコンは空文字列）；`deviceUUID` は Hub 3 の UUID；`keys` は常に `[]` |
| `companyID` | `string` | アカウント接続時は必須 | 会社 ID。API キーで接続する場合は省略可 |

```json
{
  "action": "biz3IRRemote",
  "op": "addIRRemote",
  "remote": {
    "uuid": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
    "model": "xxxx",
    "state": "",
    "alias": "xxxx",
    "code": 0,
    "type": "8192",
    "deviceUUID": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
    "keys": []
  },
  "companyID": "xxxxxxxx"
}
```

**レスポンス**

| フィールド | 型 | 説明 |
| --- | --- | --- |
| `success` | `boolean` | 成功したかどうか |
| `code` | `number` | エラーコード。406 は無通知（データ無し、例：コード表にキーが無い） |
| `message` | `string` | エラーメッセージ |

::: info 補足
Biz では、自己学習リモコン（`type` が 0xFE00）を除き、Hub 3 1 台につき 3 個までに制限しています。同じ上限にすることをおすすめします。
:::

### deleteIRRemote <Badge type="tip" text="アカウント / API キー" /> {#biz3irremote-deleteirremote}

Hub 3 からリモコンを削除。

**リクエスト**

| フィールド | 型 | 必須 | 説明 |
| --- | --- | --- | --- |
| `action` | `string` | はい | 固定値 'biz3IRRemote' |
| `op` | `string` | はい | 'deleteIRRemote' |
| `hub3DeviceId` | `string (UUID)` | はい | Hub 3 デバイス UUID |
| `uuid` | `string (UUID)` | はい | リモコン UUID |
| `companyID` | `string` | アカウント接続時は必須 | 会社 ID。API キーで接続する場合は省略可 |

```json
{
  "action": "biz3IRRemote",
  "op": "deleteIRRemote",
  "hub3DeviceId": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
  "uuid": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
  "companyID": "xxxxxxxx"
}
```

**レスポンス**

| フィールド | 型 | 説明 |
| --- | --- | --- |
| `success` | `boolean` | 成功したかどうか |
| `code` | `number` | エラーコード。406 は無通知（データ無し、例：コード表にキーが無い） |
| `message` | `string` | エラーメッセージ |

### duplicateIRRemote <Badge type="tip" text="アカウント / API キー" /> {#biz3irremote-duplicateirremote}

リモコンを複製（サーバーが新 UUID を生成。自己学習はキーと赤外線データも複製）。

**リクエスト**

| フィールド | 型 | 必須 | 説明 |
| --- | --- | --- | --- |
| `action` | `string` | はい | 固定値 'biz3IRRemote' |
| `op` | `string` | はい | 'duplicateIRRemote' |
| `hub3DeviceId` | `string (UUID)` | はい | Hub 3 デバイス UUID |
| `uuid` | `string (UUID)` | はい | 複製元リモコン UUID |
| `alias` | `string` | はい | 新しいリモコンの名前。空の場合は元の名前を使う |
| `companyID` | `string` | アカウント接続時は必須 | 会社 ID。API キーで接続する場合は省略可 |

```json
{
  "action": "biz3IRRemote",
  "op": "duplicateIRRemote",
  "hub3DeviceId": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
  "uuid": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
  "alias": "xxxx",
  "companyID": "xxxxxxxx"
}
```

**レスポンス**

| フィールド | 型 | 説明 |
| --- | --- | --- |
| `success` | `boolean` | 成功したかどうか |
| `code` | `number` | エラーコード。406 は無通知（データ無し、例：コード表にキーが無い） |
| `message` | `string` | エラーメッセージ |
| `data` | `object (new remote: uuid, alias, type, code, ... + duplicatedKeys, skippedKeys)` | 新しいリモコンオブジェクト。data.uuid が無ければ失敗扱い |
| `data.skippedKeys` | `number` | 複製できなかったキー数。>0 で警告 |

::: info 補足
新しいリモコンを Matter で使う場合は、続けて `addRemoteToMatter` を呼び出してください。
:::

### updateRemoteAlias <Badge type="tip" text="アカウント / API キー" /> {#biz3irremote-updateremotealias}

リモコンの別名を変更。

**リクエスト**

| フィールド | 型 | 必須 | 説明 |
| --- | --- | --- | --- |
| `action` | `string` | はい | 固定値 'biz3IRRemote' |
| `op` | `string` | はい | 'updateRemoteAlias' |
| `deviceId` | `string (UUID)` | はい | Hub 3 デバイス UUID |
| `uuid` | `string (UUID)` | はい | リモコン UUID |
| `alias` | `string` | はい | 新しい別名 |
| `companyID` | `string` | アカウント接続時は必須 | 会社 ID。API キーで接続する場合は省略可 |

```json
{
  "action": "biz3IRRemote",
  "op": "updateRemoteAlias",
  "deviceId": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
  "uuid": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
  "alias": "xxxx",
  "companyID": "xxxxxxxx"
}
```

**レスポンス**

| フィールド | 型 | 説明 |
| --- | --- | --- |
| `success` | `boolean` | 成功したかどうか |
| `code` | `number` | エラーコード。406 は無通知（データ無し、例：コード表にキーが無い） |
| `message` | `string` | エラーメッセージ |

### setRemoteKeyOrder <Badge type="tip" text="アカウント / API キー" /> {#biz3irremote-setremotekeyorder}

リモコンのキー順を保存。

**リクエスト**

| フィールド | 型 | 必須 | 説明 |
| --- | --- | --- | --- |
| `action` | `string` | はい | 固定値 'biz3IRRemote' |
| `op` | `string` | はい | 'setRemoteKeyOrder' |
| `deviceId` | `string (UUID)` | はい | Hub 3 デバイス UUID |
| `uuid` | `string (UUID)` | はい | リモコン UUID（保存済みであること） |
| `keyOrder` | `array of string` | はい | キー ID の順序。空配列で既定順に戻す |
| `companyID` | `string` | アカウント接続時は必須 | 会社 ID。API キーで接続する場合は省略可 |

```json
{
  "action": "biz3IRRemote",
  "op": "setRemoteKeyOrder",
  "deviceId": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
  "uuid": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
  "keyOrder": [
    "xxxx",
    "xxxx"
  ],
  "companyID": "xxxxxxxx"
}
```

**レスポンス**

| フィールド | 型 | 説明 |
| --- | --- | --- |
| `success` | `boolean` | 成功したかどうか |
| `code` | `number` | エラーコード。406 は無通知（データ無し、例：コード表にキーが無い） |
| `message` | `string` | エラーメッセージ |

### getRemoteKeyOrder <Badge type="tip" text="アカウント / API キー" /> {#biz3irremote-getremotekeyorder}

リモコンのキー順を取得。

**リクエスト**

| フィールド | 型 | 必須 | 説明 |
| --- | --- | --- | --- |
| `action` | `string` | はい | 固定値 'biz3IRRemote' |
| `op` | `string` | はい | 'getRemoteKeyOrder' |
| `deviceId` | `string (UUID)` | はい | Hub 3 デバイス UUID |
| `uuid` | `string (UUID)` | はい | リモコン UUID |
| `companyID` | `string` | アカウント接続時は必須 | 会社 ID。API キーで接続する場合は省略可 |

```json
{
  "action": "biz3IRRemote",
  "op": "getRemoteKeyOrder",
  "deviceId": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
  "uuid": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
  "companyID": "xxxxxxxx"
}
```

**レスポンス**

| フィールド | 型 | 説明 |
| --- | --- | --- |
| `success` | `boolean` | 成功したかどうか |
| `code` | `number` | エラーコード。406 は無通知（データ無し、例：コード表にキーが無い） |
| `message` | `string` | エラーメッセージ |
| `data` | `object {uuid, keyOrder: array of string}` | 記録が無ければ keyOrder は [] |

### getIRMode <Badge type="tip" text="アカウント / API キー" /> {#biz3irremote-getirmode}

Hub 3 の現在の赤外線モードを取得。

**リクエスト**

| フィールド | 型 | 必須 | 説明 |
| --- | --- | --- | --- |
| `action` | `string` | はい | 固定値 'biz3IRRemote' |
| `op` | `string` | はい | 'getIRMode' |
| `deviceId` | `string (UUID)` | はい | Hub 3 デバイス UUID |
| `companyID` | `string` | アカウント接続時は必須 | 会社 ID。API キーで接続する場合は省略可 |

```json
{
  "action": "biz3IRRemote",
  "op": "getIRMode",
  "deviceId": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
  "companyID": "xxxxxxxx"
}
```

**レスポンス**

| フィールド | 型 | 説明 |
| --- | --- | --- |
| `success` | `boolean` | 成功したかどうか |
| `code` | `number` | エラーコード。406 は無通知（データ無し、例：コード表にキーが無い） |
| `message` | `string` | エラーメッセージ |
| `data` | `object {ir_mode \| mode} \| number` | 0 = 制御、1 = 学習。`data.ir_mode`、`data.mode`、または `data` 自体が数値の場合がある |

### setIRMode <Badge type="tip" text="アカウント / API キー" /> {#biz3irremote-setirmode}

Hub 3 の赤外線モード（学習/制御）を設定。

**リクエスト**

| フィールド | 型 | 必須 | 説明 |
| --- | --- | --- | --- |
| `action` | `string` | はい | 固定値 'biz3IRRemote' |
| `op` | `string` | はい | 'setIRMode' |
| `deviceId` | `string (UUID)` | はい | Hub 3 デバイス UUID |
| `mode` | `number` | はい | 0 = CONTROL、1 = REGISTER/LEARN（赤外線信号の学習） |
| `companyID` | `string` | アカウント接続時は必須 | 会社 ID。API キーで接続する場合は省略可 |

```json
{
  "action": "biz3IRRemote",
  "op": "setIRMode",
  "deviceId": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
  "mode": 1,
  "companyID": "xxxxxxxx"
}
```

**レスポンス**

| フィールド | 型 | 説明 |
| --- | --- | --- |
| `success` | `boolean` | 成功したかどうか |
| `code` | `number` | エラーコード。406 は無通知（データ無し、例：コード表にキーが無い） |
| `message` | `string` | エラーメッセージ |

::: info 補足
学習が終わったら 0 に戻してください。
:::

### subscribeIRMode <Badge type="tip" text="アカウント / API キー" /> {#biz3irremote-subscribeirmode}

Hub 3 の赤外線モード変化通知を購読。

**リクエスト**

| フィールド | 型 | 必須 | 説明 |
| --- | --- | --- | --- |
| `action` | `string` | はい | 固定値 'biz3IRRemote' |
| `op` | `string` | はい | 'subscribeIRMode' |
| `topic` | `string` | はい | 'hub3/{deviceId}/ir/mode' |
| `deviceId` | `string (UUID)` | はい | Hub 3 デバイス UUID |
| `companyID` | `string` | アカウント接続時は必須 | 会社 ID。API キーで接続する場合は省略可 |

```json
{
  "action": "biz3IRRemote",
  "op": "subscribeIRMode",
  "topic": "hub3/xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx/ir/mode",
  "deviceId": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
  "companyID": "xxxxxxxx"
}
```

**レスポンス**

| フィールド | 型 | 説明 |
| --- | --- | --- |
| `success` | `boolean` | 成功したかどうか |
| `code` | `number` | エラーコード。406 は無通知（データ無し、例：コード表にキーが無い） |
| `message` | `string` | エラーメッセージ |

::: info 補足
変化は `subscribeIRModeRsp` で届きます。
:::

### subscribeIRModeRsp <Badge type="tip" text="アカウント / API キー" /> {#biz3irremote-subscribeirmodersp-server-push}

クラウドからの通知：Hub 3 の赤外線モードが変わった。

**通知の内容**

| フィールド | 型 | 説明 |
| --- | --- | --- |
| `success` | `boolean` | 成功したかどうか |
| `code` | `number` | エラーコード。406 は無通知（データ無し、例：コード表にキーが無い） |
| `message` | `string` | エラーメッセージ |
| `data.data.ir_mode` | `number` | 新モード（0 = CONTROL、1 = LEARN/REGISTER） |

### subscribeIRData <Badge type="tip" text="アカウント / API キー" /> {#biz3irremote-subscribeirdata}

Hub 3 が学習した赤外線データを購読。

**リクエスト**

| フィールド | 型 | 必須 | 説明 |
| --- | --- | --- | --- |
| `action` | `string` | はい | 固定値 'biz3IRRemote' |
| `op` | `string` | はい | 'subscribeIRData' |
| `topic` | `string` | はい | 'hub3/{deviceId}/ir/learned/data' |
| `deviceId` | `string (UUID)` | はい | Hub 3 デバイス UUID |
| `companyID` | `string` | アカウント接続時は必須 | 会社 ID。API キーで接続する場合は省略可 |

```json
{
  "action": "biz3IRRemote",
  "op": "subscribeIRData",
  "topic": "hub3/xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx/ir/learned/data",
  "deviceId": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
  "companyID": "xxxxxxxx"
}
```

**レスポンス**

| フィールド | 型 | 説明 |
| --- | --- | --- |
| `success` | `boolean` | 成功したかどうか |
| `code` | `number` | エラーコード。406 は無通知（データ無し、例：コード表にキーが無い） |
| `message` | `string` | エラーメッセージ |

::: info 補足
データは `subscribeIRDataRsp` で届きます。
:::

### subscribeIRDataRsp <Badge type="tip" text="アカウント / API キー" /> {#biz3irremote-subscribeirdatarsp-server-push}

クラウドからの通知：Hub 3 が赤外線データを学習した。

**通知の内容**

| フィールド | 型 | 説明 |
| --- | --- | --- |
| `success` | `boolean` | 成功したかどうか |
| `code` | `number` | エラーコード。406 は無通知（データ無し、例：コード表にキーが無い） |
| `message` | `string` | エラーメッセージ |
| `data.data` | `string (hex)` | 学習した赤外線データ。学習ページはこれでキーを作成（addIRCode）、照合ページは長さ ≤50 を空とみなして待機継続、それ以外は matchRemote に渡す |

### unsubscribeIRMode <Badge type="tip" text="アカウント / API キー" /> {#biz3irremote-unsubscribeirmode}

赤外線モード通知の購読解除。

**リクエスト**

| フィールド | 型 | 必須 | 説明 |
| --- | --- | --- | --- |
| `action` | `string` | はい | 固定値 'biz3IRRemote' |
| `op` | `string` | はい | 'unsubscribeIRMode' |
| `deviceId` | `string (UUID)` | はい | Hub 3 デバイス UUID |
| `topic` | `string` | はい | 'hub3/{deviceId}/ir/mode' |
| `companyID` | `string` | アカウント接続時は必須 | 会社 ID。API キーで接続する場合は省略可 |

```json
{
  "action": "biz3IRRemote",
  "op": "unsubscribeIRMode",
  "deviceId": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
  "topic": "hub3/xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx/ir/mode",
  "companyID": "xxxxxxxx"
}
```

**レスポンス**

| フィールド | 型 | 説明 |
| --- | --- | --- |
| `success` | `boolean` | 成功したかどうか |
| `code` | `number` | エラーコード。406 は無通知（データ無し、例：コード表にキーが無い） |
| `message` | `string` | エラーメッセージ |

### unsubscribeIRData <Badge type="tip" text="アカウント / API キー" /> {#biz3irremote-unsubscribeirdata}

学習データの購読解除。

**リクエスト**

| フィールド | 型 | 必須 | 説明 |
| --- | --- | --- | --- |
| `action` | `string` | はい | 固定値 'biz3IRRemote' |
| `op` | `string` | はい | 'unsubscribeIRData' |
| `deviceId` | `string (UUID)` | はい | Hub 3 デバイス UUID |
| `topic` | `string` | はい | 'hub3/{deviceId}/ir/learned/data' |
| `companyID` | `string` | アカウント接続時は必須 | 会社 ID。API キーで接続する場合は省略可 |

```json
{
  "action": "biz3IRRemote",
  "op": "unsubscribeIRData",
  "deviceId": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
  "topic": "hub3/xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx/ir/learned/data",
  "companyID": "xxxxxxxx"
}
```

**レスポンス**

| フィールド | 型 | 説明 |
| --- | --- | --- |
| `success` | `boolean` | 成功したかどうか |
| `code` | `number` | エラーコード。406 は無通知（データ無し、例：コード表にキーが無い） |
| `message` | `string` | エラーメッセージ |

### matchRemote <Badge type="tip" text="アカウント / API キー" /> {#biz3irremote-matchremote}

学習した赤外線波形をコードライブラリと照合。

**リクエスト**

| フィールド | 型 | 必須 | 説明 |
| --- | --- | --- | --- |
| `action` | `string` | はい | 固定値 'biz3IRRemote' |
| `op` | `string` | はい | 'matchRemote' |
| `irData` | `string (hex)` | はい | subscribeIRDataRsp で受信した赤外線データ |
| `irWaveLength` | `number` | はい | irData.length / 2（バイト数） |
| `irType` | `number` | はい | parseInt(remote.type) |
| `brandName` | `string` | はい | リモコンの model（ブランド） |
| `companyID` | `string` | アカウント接続時は必須 | 会社 ID。API キーで接続する場合は省略可 |

```json
{
  "action": "biz3IRRemote",
  "op": "matchRemote",
  "irData": "<hex>",
  "irWaveLength": 0,
  "irType": 8192,
  "brandName": "xxxx",
  "companyID": "xxxxxxxx"
}
```

**レスポンス**

| フィールド | 型 | 説明 |
| --- | --- | --- |
| `success` | `boolean` | 成功したかどうか |
| `code` | `number` | エラーコード。406 は無通知（データ無し、例：コード表にキーが無い） |
| `message` | `string` | エラーメッセージ |
| `data.matches` | `array of {controlType: {model, alias, direction}, companyCode: number, bestMatchPercentage: number}` | 照合結果。companyCode をリモコン code に、bestMatchPercentage を小数 2 桁の % で表示 |

### getIRCodes <Badge type="tip" text="アカウント / API キー" /> {#biz3irremote-getircodes}

自己学習リモコンのキー一覧を取得。

**リクエスト**

| フィールド | 型 | 必須 | 説明 |
| --- | --- | --- | --- |
| `action` | `string` | はい | 固定値 'biz3IRRemote' |
| `op` | `string` | はい | 'getIRCodes' |
| `hub3DeviceId` | `string (UUID)` | はい | Hub 3 デバイス UUID |
| `remoteId` | `string (UUID)` | はい | リモコン UUID |
| `companyID` | `string` | アカウント接続時は必須 | 会社 ID。API キーで接続する場合は省略可 |

```json
{
  "action": "biz3IRRemote",
  "op": "getIRCodes",
  "hub3DeviceId": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
  "remoteId": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
  "companyID": "xxxxxxxx"
}
```

**レスポンス**

| フィールド | 型 | 説明 |
| --- | --- | --- |
| `success` | `boolean` | 成功したかどうか |
| `code` | `number` | エラーコード。406 は無通知（データ無し、例：コード表にキーが無い） |
| `message` | `string` | エラーメッセージ |
| `data` | `array of {keyUUID, name, uuid, ...}` | キー配列。keyUUID キー ID、name 名称、uuid 所属リモコン UUID |

### addIRCode <Badge type="tip" text="アカウント / API キー" /> {#biz3irremote-addircode}

自己学習リモコンにキー（学習した赤外線データ付き）を追加。

**リクエスト**

| フィールド | 型 | 必須 | 説明 |
| --- | --- | --- | --- |
| `action` | `string` | はい | 固定値 'biz3IRRemote' |
| `op` | `string` | はい | 'addIRCode' |
| `irCode` | `object {keyUUID, name, uuid, deviceId, data}` | はい | `keyUUID` は呼び出し側で生成；`name` キー名；`uuid` リモコンの UUID；`deviceId` は Hub 3 の UUID；`data` 学習した赤外線データ（16 進） |
| `companyID` | `string` | アカウント接続時は必須 | 会社 ID。API キーで接続する場合は省略可 |

```json
{
  "action": "biz3IRRemote",
  "op": "addIRCode",
  "irCode": {
    "keyUUID": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
    "name": "",
    "uuid": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
    "deviceId": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
    "data": "<hex>"
  },
  "companyID": "xxxxxxxx"
}
```

**レスポンス**

| フィールド | 型 | 説明 |
| --- | --- | --- |
| `success` | `boolean` | 成功したかどうか |
| `code` | `number` | エラーコード。406 は無通知（データ無し、例：コード表にキーが無い） |
| `message` | `string` | エラーメッセージ |

::: info 補足
追加後は `setIRMode` で学習モードを終了してください。
:::

### updateIRCode <Badge type="tip" text="アカウント / API キー" /> {#biz3irremote-updateircode}

学習キーの名称を変更。

**リクエスト**

| フィールド | 型 | 必須 | 説明 |
| --- | --- | --- | --- |
| `action` | `string` | はい | 固定値 'biz3IRRemote' |
| `op` | `string` | はい | 'updateIRCode' |
| `hub3DeviceId` | `string (UUID)` | はい | Hub 3 デバイス UUID |
| `remoteId` | `string (UUID)` | はい | リモコン UUID |
| `keyUUID` | `string (UUID)` | はい | キー ID |
| `name` | `string` | はい | 新しい名称（前後空白除去、空不可） |
| `companyID` | `string` | アカウント接続時は必須 | 会社 ID。API キーで接続する場合は省略可 |

```json
{
  "action": "biz3IRRemote",
  "op": "updateIRCode",
  "hub3DeviceId": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
  "remoteId": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
  "keyUUID": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
  "name": "xxxx",
  "companyID": "xxxxxxxx"
}
```

**レスポンス**

| フィールド | 型 | 説明 |
| --- | --- | --- |
| `success` | `boolean` | 成功したかどうか |
| `code` | `number` | エラーコード。406 は無通知（データ無し、例：コード表にキーが無い） |
| `message` | `string` | エラーメッセージ |

### deleteIRCode <Badge type="tip" text="アカウント / API キー" /> {#biz3irremote-deleteircode}

学習キーを削除。

**リクエスト**

| フィールド | 型 | 必須 | 説明 |
| --- | --- | --- | --- |
| `action` | `string` | はい | 固定値 'biz3IRRemote' |
| `op` | `string` | はい | 'deleteIRCode' |
| `hub3DeviceId` | `string (UUID)` | はい | Hub 3 デバイス UUID |
| `remoteId` | `string (UUID)` | はい | リモコン UUID |
| `keyUUID` | `string (UUID)` | はい | キー ID |
| `companyID` | `string` | アカウント接続時は必須 | 会社 ID。API キーで接続する場合は省略可 |

```json
{
  "action": "biz3IRRemote",
  "op": "deleteIRCode",
  "hub3DeviceId": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
  "remoteId": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
  "keyUUID": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
  "companyID": "xxxxxxxx"
}
```

**レスポンス**

| フィールド | 型 | 説明 |
| --- | --- | --- |
| `success` | `boolean` | 成功したかどうか |
| `code` | `number` | エラーコード。406 は無通知（データ無し、例：コード表にキーが無い） |
| `message` | `string` | エラーメッセージ |

### addRemoteToMatter <Badge type="tip" text="アカウント / API キー" /> {#biz3irremote-addremotetomatter}

赤外線リモコンを ON/OFF の 2 動作で Matter デバイスとしてブリッジ。

**リクエスト**

| フィールド | 型 | 必須 | 説明 |
| --- | --- | --- | --- |
| `action` | `string` | はい | 固定値 'biz3IRRemote' |
| `op` | `string` | はい | 'addRemoteToMatter' |
| `hub3DeviceId` | `string (UUID)` | はい | Hub 3 デバイス UUID |
| `irDeviceType` | `string \| number` | はい | リモコン type |
| `cmdOn` | `string (hex)` | はい | 電源 ON コマンド文字列（コード源で最もカバー率の高い電源キーから生成） |
| `cmdOff` | `string (hex)` | はい | 電源 OFF コマンド文字列 |
| `irDeviceUUID` | `string (UUID)` | はい | リモコン UUID |
| `irDeviceName` | `string` | はい | リモコン別名 |
| `companyID` | `string` | アカウント接続時は必須 | 会社 ID。API キーで接続する場合は省略可 |

```json
{
  "action": "biz3IRRemote",
  "op": "addRemoteToMatter",
  "hub3DeviceId": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
  "irDeviceType": "8192",
  "cmdOn": "<hex>",
  "cmdOff": "<hex>",
  "irDeviceUUID": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
  "irDeviceName": "xxxx",
  "companyID": "xxxxxxxx"
}
```

**レスポンス**

| フィールド | 型 | 説明 |
| --- | --- | --- |
| `success` | `boolean` | 成功したかどうか |
| `code` | `number` | エラーコード。406 は無通知（データ無し、例：コード表にキーが無い） |
| `message` | `string` | エラーメッセージ |

## biz3Face3Qr {#biz3face3qr}

Face3 デバイス：紐付け済みデバイスの一覧、起動、映像視聴用の資格情報の取得。

### command <Badge type="warning" text="アカウントのみ" /> {#biz3face3qr-command}

Face3 デバイスにコマンドを送信する。現在はデバイスの起動に使う。

**リクエスト**

| フィールド | 型 | 必須 | 説明 |
| --- | --- | --- | --- |
| `action` | `string` | はい | 固定値 'biz3Face3Qr' |
| `op` | `string` | はい | 'command' |
| `deviceId` | `string` | はい | デバイス UUID |
| `cmd` | `string` | はい | コマンド名。現在は `face3Wake`（デバイスを起動して映像配信を開始）のみ |

```json
{
  "action": "biz3Face3Qr",
  "op": "command",
  "deviceId": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
  "cmd": "face3Wake"
}
```

**レスポンス**

| フィールド | 型 | 説明 |
| --- | --- | --- |
| `success` | `boolean` | 成否 |
| `code` | `any` | 結果コード |
| `message` | `string` | 失敗理由の文字列 |
| `data.deviceId` | `string` | デバイス UUID（リクエストと同じ） |
| `message (failure)` | `string` | device_offline、not_bound、device_identity_rejected、device_not_signable |

::: info 補足
このデバイスに紐付けられた人だけが操作できます。デバイスは普段スリープしており、成功はコマンドが届いたことだけを意味します。その後デバイスから op `streamState` で `{deviceId, state, reason}` が届きます。例えば `stopped` / `doorbell` は呼び出しの終了を表します。
:::

### list <Badge type="warning" text="アカウントのみ" /> {#biz3face3qr-list}

現在のユーザーにバインドされた Face3 デバイスを一覧。

**リクエスト**

| フィールド | 型 | 必須 | 説明 |
| --- | --- | --- | --- |
| `action` | `string` | はい | 固定値 'biz3Face3Qr' |
| `op` | `string` | はい | 'list' |

```json
{
  "action": "biz3Face3Qr",
  "op": "list"
}
```

**レスポンス**

| フィールド | 型 | 説明 |
| --- | --- | --- |
| `success` | `boolean` | 失敗時は既存一覧を保持 |
| `data.devices` | `array of {deviceUUID, deviceName, stateInfo, ...}` | バインド済みデバイスの配列 |

### live <Badge type="warning" text="アカウントのみ" /> {#biz3face3qr-live}

複数人での視聴 / 通話に使うルームの資格情報（LiveKit）を取得する。

**リクエスト**

| フィールド | 型 | 必須 | 説明 |
| --- | --- | --- | --- |
| `action` | `string` | はい | 固定値 'biz3Face3Qr' |
| `op` | `string` | はい | 'live' |
| `deviceId` | `string` | はい | デバイス UUID |

```json
{
  "action": "biz3Face3Qr",
  "op": "live",
  "deviceId": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx"
}
```

**レスポンス**

| フィールド | 型 | 説明 |
| --- | --- | --- |
| `success` | `boolean` | 成否 |
| `code` | `any` | 結果コード |
| `message` | `string` | 失敗理由の文字列 |
| `data.deviceId` | `string` | デバイス UUID（リクエストと同じ） |
| `data.url` | `string` | LiveKit サーバー URL |
| `data.token` | `string` | LiveKit アクセストークン。存在しなければ不可扱い |

::: info 補足
このデバイスに紐付けられた人だけが使用できます。取得に失敗した場合は `viewer` を使用できます。
:::

### viewer <Badge type="warning" text="アカウントのみ" /> {#biz3face3qr-viewer}

映像を個別に視聴するための一時的な資格情報（KVS WebRTC）を取得する。有効期間は 15 分。

**リクエスト**

| フィールド | 型 | 必須 | 説明 |
| --- | --- | --- | --- |
| `action` | `string` | はい | 固定値 'biz3Face3Qr' |
| `op` | `string` | はい | 'viewer' |
| `deviceId` | `string` | はい | デバイス UUID |

```json
{
  "action": "biz3Face3Qr",
  "op": "viewer",
  "deviceId": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx"
}
```

**レスポンス**

| フィールド | 型 | 説明 |
| --- | --- | --- |
| `success` | `boolean` | 成否 |
| `code` | `any` | 結果コード |
| `message` | `string` | 失敗理由の文字列 |
| `data.deviceId` | `string` | デバイス UUID（リクエストと同じ） |
| `data.channelArn` | `string` | KVS シグナリングチャネル ARN |
| `data.region` | `string` | AWS リージョン |
| `data.clientId` | `string` | 視聴側 clientId |
| `data.credentials` | `object {accessKeyId, secretAccessKey, sessionToken}` | AssumeRole で発行された一時資格情報 |
| `data.iceServers` | `array` | ICE サーバー一覧 |
| `message (failure)` | `string` | `channel_not_ready`（映像チャネルの準備中。しばらくして再試行）、`not_bound`、`invalid_device_id`、`not_authenticated`、`device_offline`、`device_identity_rejected`、`device_not_signable` |

::: info 補足
このデバイスに紐付けられた人だけが使用できます。先に `command` でデバイスを起動してください。
:::
