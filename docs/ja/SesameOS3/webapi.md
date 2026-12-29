---
title: RESTful API
---
# RESTful API

## API 介紹

Sesame RESTful API を利用するためには、`API KEY`が必要です。API を使用して以下のことができます：

- Sesame のステータスを取得
- Sesame の履歴を取得
- RESTful API で解錠
- ワンタイム暗証番号（OTP）の発行

## `API KEY`の取得方法はこちら：[SESAME Biz [開発者向けページ]](https://biz.candyhouse.co/biz/developer)

## API インターフェースドキュメント

## 1、Sesame ステータスの取得

```c
    GET: 'https://app.candyhouse.co/api/sesame2/{sesame2_uuid}'
    Parameters: (name = 'x-api-key'), (location = 'header'), (des = 'your api-key')
                (name = 'sesame2_uuid'), (location = 'path'), (des = 'sesame UUID')

```

#### レスポンス

```c

{
   "isRechargeBattery":false,          // 充電式電池かどうか
   "batteryPercentage":94,             // バッテリー残量94%
   "batteryVoltage":5.869,             // バッテリー電圧、単位：ボルト(V)
   "position":11,                      // セサミデバイスの角度、360度は1024となる
   "CHSesame2Status":"locked",         // locked | unlocked。施錠の範囲外はすべて unlocked
   "timestamp":1598523693,             // セサミの状態が更新された時刻。1970/1/1 00:00:00 からの秒数
   "wm2State":true,                    // Hub 3 または WiFi モジュール 2 に接続されているかどうか
   "wm2UUID":"00000000-055A-FD81-0D00-XXXXXXXXXXXX" // 接続先の Hub 3 または WiFi モジュール 2 の UUID。未接続の場合は空文字列
}

```

クラウドがデバイスの状態を一度も受信していない場合は、`isRechargeBattery`、`batteryPercentage`、`batteryVoltage`、`wm2State`（`false`）のみを返します。

## 2、Sesame 履歴の取得

```c

    GET: 'https://app.candyhouse.co/api/sesame2/488ABAAB-164F-7A86-595F-DDD778CB86C3/history?page=0&lg=2'
    Parameters: (name = 'x-api-key'), (location = 'header'), (des = 'your api-key')
                (name = 'sesame2_uuid'), (location = 'path')
                (name = 'page'), (location = 'query'),
                (des = 'ページ番号。0 から始まり、新しいものから順に並びます。1 ページの件数は lg で指定します。')
                (name = 'lg'), (location = 'query'),
                (des = '1 ページの履歴件数。省略時は 10。')

```

#### レスポンス

```c

[
  {
    type: 2,
    timeStamp: 1597492862000, // 1970/1/1 00:00:00 からのミリ秒数
    historyTag: '44OJ44Op44GI44KC44KT', // 操作者または鍵の名前（Base64 エンコード）
    recordID: 255, // 非連続（将来的には連続になる予定）、セサミデバイスが再起動するまでの履歴の一意のID、 小→大
    parameter: null, // 解析予定
  },
  {
    type: 11,
    timeStamp: 1597492864000,
    historyTag: null,
    recordID: 256,
    parameter: null,
  },
]

```

```c
type :

    0 none.
    1 bleLock.                セサミデバイスが 施錠のBLEコマンド を受付ました。
    2 bleUnLock.              セサミデバイスが 解錠のBLEコマンド を受付ました。
    3 timeChanged.            セサミデバイスの内部時計が校正された。
    4 autoLockUpdated.        オートロックの設定が変更されました。
    5 mechSettingUpdated.     施解錠角度の設定が変更されました。
    6 autoLock.               セサミデバイスがオートロックしました。
    7 manualLocked.           手動で施錠 (下記  ケース2またケース3 から ケース1 になった場合 )
    8 manualUnlocked.         手動で解錠 (下記  ケース1またケース3 から ケース2 になった場合 )
    9 manualElse.             解錠の範囲または施錠の範囲から、サムターンに動きがあった場合（下記 　ケース１からケース３になった場合、またはケース２からケース３になった場合）
   10 driveLocked.            モーターが確実に施錠しました。
   11 driveUnlocked.          モーターが確実に解錠しました。
   12 driveFailed.            モーターが施解錠の途中に失敗しました。
   13 bleAdvParameterUpdated. セサミデバイスが発信しているBLEアドバタイシング の Interval と TXPower の設定が変更されました。
   14 wm2Lock.                Wifiモジュールを経由してセサミデバイスを施錠しました。
   15 wm2Unlock.              Wifiモジュールを経由してセサミデバイスを解錠しました。
   16 webLock.                RESTful API を経由してセサミデバイスを施錠しました。
   17 webUnlock.              RESTful API を経由してセサミデバイスを解錠しました。
   90 doorOpen.               開閉センサーがドアの開放を検知しました。
   91 doorClose.              開閉センサーがドアの閉鎖を検知しました。
  170～179 runScript0～9.     Bot2 / Bot3 がスクリプト 0～9 を実行しました。


補足１：現時点では状態は以下の３つのみとなっています。
  ＜ケース１：施錠＞
    サムターンが施錠の範囲にある場合、
    施錠　1
    解錠　0　
  ＜ケース２：解錠＞
    サムターンが解錠の範囲にある場合、
    施錠　0
    解錠　1
  ＜ケース３：それ以外（※現時点では「解錠」とUI上で表示しています。 ＞
    サムターンが以上の２範囲以外にある場合、
    施錠　0
    解錠　0
```

#### 取得 API のエラー

「Sesame ステータスの取得」「Sesame 履歴の取得」が失敗した場合は、対応する HTTP ステータスを返します：

| HTTP ステータス | `error` | 意味 |
| --- | --- | --- |
| 400 | — | デバイスの UUID がありません |
| 401 / 403 | `API_KEY_MISSING` またはなし | `x-api-key` がない、または無効です |
| 429 | `QUOTA_EXCEEDED` | 今月の API 呼び出し回数が利用上限を超えました |
| 500 | — | サーバー内部エラー。しばらくしてから再試行してください |
| 502 | （空文字列） | クラウド内部のエラー。`message` は原文です |

すべてのリクエストが API 呼び出し回数に含まれます。

## 3、RESTful API で開錠

Sesame の秘密鍵とタイムスタンプを使用し、AES-CMAC で署名。Hub 3 または WiFi モジュール 2 に接続されている Sesame に対して開錠をリクエスト。

- REST スキーマ
- Sesame ステータスの取得
- コマンドコードリスト
  - case lock = 82
  - case unlock = 83
  - case toggle = 88
  - code for Bot2 / Bot3
    - case RUN_SCRIPT_0 = 170
    - case RUN_SCRIPT_1 = 171
    - case RUN_SCRIPT_2 = 172
    - case RUN_SCRIPT_3 = 173
    - case RUN_SCRIPT_4 = 174
    - case RUN_SCRIPT_5 = 175
    - case RUN_SCRIPT_6 = 176
    - case RUN_SCRIPT_7 = 177
    - case RUN_SCRIPT_8 = 178
    - case RUN_SCRIPT_9 = 179
- AES-CMAC の使用方法

#### REST スキーマ

```javascript
POST: "https://app.candyhouse.co/api/sesame2/${sesame_id}/cmd"
BODY: {
        cmd: cmd,
        history: base64_history,
        sign: sign
}
Parameters:
    name = "x-api-key", location = "header",des="your api-key"
    name = "sesame2_uuid", location = "path"
    name = "cmd", location = "body",des="開閉コマンドコード"
    name = "history", location = "body",des="履歴"
    name = "sign", location = "body",des="署名"
```

#### レスポンス

コマンドを送信できた場合は HTTP `200`、body は `{"statusCode": 200}` です。Hub がオフラインと報告している場合もコマンドは送信し、HTTP `201`、body は `{"statusCode": 201}` を返します。コマンドが届いていない可能性があるため、デバイスがオフラインの可能性がある旨を利用者に表示してください。失敗した場合は対応する HTTP ステータスを返し、body は `{"statusCode": <HTTP ステータス>, "error": "<理由コード>", "message": "<原文>"}` です。body 内の `statusCode` は HTTP ステータスと同じ値で、どちらでも成否を判定できます。

| HTTP ステータス | `error` | 意味 |
| --- | --- | --- |
| 200 | — | コマンドを Hub に送信しました |
| 201 | — | Hub がオフラインと報告しています。コマンドは送信しますが（報告された状態が正しくない場合があるため）、届いていない可能性があります。デバイスがオフラインの可能性がある旨を利用者に表示してください |
| 400 | `INVALID_REQUEST` | body が JSON ではない、または `device_id`・`sign` がありません |
| 401 / 403 | `API_KEY_MISSING` またはなし | `x-api-key` がない、または無効です |
| 404 | `NO_GATEWAY` | このデバイスは Hub に接続されていないため、遠隔操作できません |
| 429 | `QUOTA_EXCEEDED` | 今月の API 呼び出し回数が利用上限を超えました |
| 502 | `SHADOW_READ_FAILED` | デバイス状態の読み取りに失敗しました。しばらくしてから再試行してください |
| 502 | `PUBLISH_FAILED` | コマンドの送信に失敗しました。しばらくしてから再試行してください |
| 502 | （空文字列） | クラウド内部のエラー。`message` はエラーを起こした関数自身の原文です |

```json
// 404
{"statusCode": 404, "error": "NO_GATEWAY", "message": "No gateway is linked to this device"}
```

#### AES-CMAC の使用方法

1. 暗号化の使用,AESCMAC(`key`, `message`)
1. `key` は getkey で 取得した **_key-secret_** とのセサミの鍵
1. `message` は タイムスタンプ (SECONDS SINCE JAN 01 1970. (UTC)) --> 2.uint32 (little endian) --> 3.remove most-significant byte

コード例

```c

const axios = require('axios')
const aesCmac = require('node-aes-cmac').aesCmac

let wm2_cmd = async () => {
  let sesame_id = '3DE4DE72-AAF9-25C1-8D0F-C9E019BB060C'
  let key_secret_hex = 'a13d4b890111676ba8fb36ece7e94f7d'
  let cmd = 88 //(toggle:88,lock:82,unlock:83)
  let base64_history = Buffer.from('test2').toString('base64')

  let sign = generateRandomTag(key_secret_hex)
  let after_cmd = await axios({
    method: 'post',
    url: `https://app.candyhouse.co/api/sesame2/${sesame_id}/cmd`,
    headers: { 'x-api-key': `M10YD4NKnP3BzIraDzINg9vcjOzEc2uP3DWb2HJn` },
    data: {
      cmd: cmd,
      history: base64_history,
      sign: sign,
    },
  })
}

function generateRandomTag(secret) {
  // * key:key-secret_hex to data
  let key = Buffer.from(secret, 'hex')

  // message
  // 1. timestamp  (SECONDS SINCE JAN 01 1970. (UTC))  // 1621854456905
  // 2. timestamp to uint32  (little endian)   //f888ab60
  // 3. remove most-significant byte    //0x88ab60
  const date = Math.floor(Date.now() / 1000)
  const dateDate = Buffer.allocUnsafe(4)
  dateDate.writeUInt32LE(date)
  const message = Buffer.from(dateDate.slice(1, 4))

  return aesCmac(key, message)
}

wm2_cmd()

```

```c

import datetime, base64, requests, json
from Crypto.Hash import CMAC
from Crypto.Cipher import AES

uuid = '3DE4DE72-AAF9-25C1-8D0F-C9E019BB060C'
secret_key = '2ebc2c087c1501480834538ff72139bc'
api_key = 'SrSOEY9mBe6Ndl7bwyVPs5TsTPFTEq9tra8Occad'

cmd = 88  // 88/82/83 = toggle/lock/unlock
history = 'test5'
base64_history = base64.b64encode(bytes(history, 'utf-8')).decode()

print(base64_history)
headers = {'x-api-key': api_key}
cmac = CMAC.new(bytes.fromhex(secret_key), ciphermod=AES)

ts = int(datetime.datetime.now().timestamp())
message = ts.to_bytes(4, byteorder='little')
message = message.hex()[2:8]
cmac = CMAC.new(bytes.fromhex(secret_key), ciphermod=AES)

cmac.update(bytes.fromhex(message))
sign = cmac.hexdigest()
// 鍵の操作
url = f'https://app.candyhouse.co/api/sesame2/{uuid}/cmd'
body = {
    'cmd': cmd,
    'history': base64_history,
    'sign': sign
}
res = requests.post(url, json.dumps(body), headers=headers)
print(res.status_code, res.text)

# certifi==2021.5.30
# chardet==4.0.0
# clr==1.0.3
# idna==2.10
# Naked==0.1.31
# pycryptodome==3.4.3
# PyYAML==5.4.1
# requests==2.25.1
# urllib3==1.26.6

```

## 4、ワンタイム暗証番号（OTP）の発行

認証機器（数字キーパッド付きの Sesame Touch / Sesame Face シリーズ）用に、1回だけ使える12桁の暗証番号を発行します（1回のリクエストで1つ）。番号をゲストや清掃スタッフなどに渡すと、相手は認証機器のキーパッドで12桁の数字を入力して ✓ を押すだけで解錠できます。

- 各番号は**1回だけ**使えます。
- 認証機器1台につき、発行できるのは**1時間に10個、1日に100個まで**です（Biz での発行と合算）。超えると 429 が返ります。番号は使う直前に発行し、まとめて先に発行しないでください。
- 番号の照合は認証機器が**オフライン**で行います。発行時に認証機器がオンラインである必要はなく、WiFi モジュールも不要です。
- 番号には発行順の連番（`count`）が付きます。認証機器が受け付けるのは、**すでに使われた最大の連番より大きい**番号だけです。ある番号が使われると、同じ認証機器の、それより連番が小さい未使用の番号はすべて無効になります。同じ認証機器の番号を複数の人に渡す場合は、発行順に使ってもらってください。
- 認証機器で 12 桁の番号を **10 回連続で間違える**と、ワンタイム暗証番号は 1 時間ロックされます。その間は正しい番号を入力しても解錠できません（番号は消費されず、解除後に使えます）。カード・指紋・顔・手のひら静脈・通常の暗証番号には影響がなく、いずれかで一度解錠するとロックはすぐに解除されます。ロック中は認証機器が長く 1 回鳴ります。
- ワンタイム暗証番号で解錠すると、履歴には「名前（ワンタイム #番号）」と表示されます。名前がない場合は「ワンタイム暗証番号 #番号」です。
- 認証機器を、ワンタイム暗証番号に対応したファームウェアに更新する必要があります。

#### REST スキーマ

```javascript
POST: "https://app.candyhouse.co/api/otp/issue"
BODY: {
        device_id: device_id,
        sign: sign,
        label: label
}
Parameters:
    name = "x-api-key", location = "header", des="your api-key"
    name = "device_id", location = "body", des="認証機器のデバイス UUID（鍵の UUID ではありません）"
    name = "sign", location = "body", des="署名。認証機器の key-secret で計算します"
    name = "label", location = "body", des="名前（任意、64文字まで）。履歴に表示されます。例：清掃 12/05"
```

`sign` の計算方法は「3、RESTful API で開錠」と同じです（上の「AES-CMAC の使用方法」を参照）。違いは1点だけで、`key` には鍵ではなく**認証機器**の key-secret を使います。AES-CMAC の結果全体を送っても、先頭4バイト（16進数8桁）だけを送っても構いません。タイムスタンプは、サーバーの時刻との差が数分以内であれば有効です。

#### レスポンス

```javascript
{
  "items": [
    {
      "passcode": "005793208269",  // 12桁の番号。利用者に渡すときは 0057-9320-8269 のように書けます（区切り文字は入力不要）
      "count": 57,                 // 連番。履歴に表示される番号です
      "nameUUID": "c0458642-488f-408b-b90f-04616cb9b03c"  // 履歴タグでこの番号を表す UUID
    }
  ]
}
```

失敗した場合は HTTP ステータスコードが設定され、ボディは `{ "error": "理由" }` です。

| ステータス | 理由 |
| --- | --- |
| 400 | パラメータが正しくない、または `device_id` が認証機器ではない |
| 401 / 403 | `x-api-key` がない・無効、または `sign` が正しくない |
| 404 | デバイスが見つからない、または使用できるキーがない |
| 429 | API の利用上限を超えた、または発行回数の上限に達した（認証機器1台につき1時間に10個、1日に100個まで。Biz での発行と合算）。この場合、ボディに `retryAfter`（次に発行できるまでの秒数）が含まれます |
| 500 | サーバー内部エラー |

失敗したリクエストも含め、すべてのリクエストが API の利用回数に加算されます。

コード例

```python
import time, json, requests
from Crypto.Hash import CMAC
from Crypto.Cipher import AES

device_id = '5A3F7C21-9B4E-4D8A-A6C1-0E2F4B7D9C35'  # 認証機器のデバイス UUID
secret_key = '2ebc2c087c1501480834538ff72139bc'     # 認証機器の key-secret
api_key = 'SrSOEY9mBe6Ndl7bwyVPs5TsTPFTEq9tra8Occad'

# sign：開錠と同じ。タイムスタンプ（秒）を uint32 リトルエンディアンの4バイトにし、先頭の1バイトを除いて AES-CMAC
ts = int(time.time())
cmac = CMAC.new(bytes.fromhex(secret_key), ciphermod=AES)
cmac.update(ts.to_bytes(4, byteorder='little')[1:4])
sign = cmac.hexdigest()

url = 'https://app.candyhouse.co/api/otp/issue'
body = {
    'device_id': device_id,
    'sign': sign,
    'label': '清掃 12/05'
}
res = requests.post(url, json.dumps(body), headers={'x-api-key': api_key})
print(res.status_code, res.text)
# 200 {"items":[{"passcode":"005793208269","count":57,"nameUUID":"c0458642-488f-408b-b90f-04616cb9b03c"}]}
```

## 5、ワンタイム暗証番号の状態の照会

この認証機器で発行した番号と、それぞれが使用済みかどうかを取得します。発行・使用の通知は [Webhook](./webhook.md) でも受け取れます。

```javascript
POST: "https://app.candyhouse.co/api/otp/list"
BODY: {
        device_id: device_id,
        sign: sign,
        limit: limit,
        lastKey: lastKey
}
Parameters:
    name = "x-api-key", location = "header", des="your api-key"
    name = "device_id", location = "body", des="認証機器のデバイス UUID（鍵の UUID ではありません）"
    name = "sign", location = "body", des="署名。発行と同じです"
    name = "limit", location = "body", des="1ページの件数（任意、既定値 50、最大 200）"
    name = "lastKey", location = "body", des="次のページを取得するとき、前回のレスポンスの lastKey を指定します（任意）"
```

#### レスポンス

```javascript
{
  "items": [
    { "count": 58, "passcode": "005841307726", "label": "清掃 12/06", "status": "unused" },
    { "count": 57, "passcode": "005793208269", "label": "清掃 12/05", "status": "used" },
    { "count": 56, "passcode": "005610954482", "label": "", "status": "expired" }
  ],
  "lastKey": null  // null でなければ次のページがあります。次のリクエストの lastKey に指定してください
}
```

連番の大きい順に並びます。`status`：`unused` 未使用、`used` 使用済み、`expired` 無効（より大きい連番の番号が使われた）。番号が使われても、解錠履歴が Hub 3 またはスマートフォンアプリ経由でクラウドに届くまでは `used` になりません。認証機器を再登録すると連番は 1 から始まり、それ以前の番号は返されません。

失敗時のステータスコードは発行と同じです。リクエストごとに API の呼び出し回数にカウントされます。
