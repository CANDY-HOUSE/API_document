---
title: RESTful API
---
# RESTful API

## API 介紹

爲了使用 Sesame RESTful API，你需要獲取`API KEY`，API 能做的事情包括：

- 獲取 Sesame 的狀態
- 獲取 Sesame 的歷史
- RESTful API 解鎖
- 簽發一次性密碼（OTP）

## 獲取`API KEY`的方式如下：[SESAME Biz [開發者頁]](https://biz.candyhouse.co/biz/developer)

## API 接口文檔

## 1、获取 Sesame 的状态

```c
    GET: 'https://app.candyhouse.co/api/sesame2/{sesame2_uuid}'
    Parameters: (name = 'x-api-key'), (location = 'header'), (des = 'your api-key')
    ;(name = 'sesame2_uuid'), (location = 'path'), (des = 'sesame UUID')

```

#### Response

```c

{
   "isRechargeBattery":false,          // 是否为充电电池
   "batteryPercentage":94,             // 电池电量 94%
   "batteryVoltage":5.869,             // 电池电压，单位：伏特（V）
   "position":11,                      // Sesame 设备的角度，360˚ 为 1024
   "CHSesame2Status":"locked",         // locked | unlocked。不在上锁范围内时都是 unlocked
   "timestamp":1598523693,             // Sesame 状态更新的时间。从 1970/1/1 00:00:00 起的秒数
   "wm2State":true,                    // 是否连接着 Hub 3 或 WiFi 模块 2
   "wm2UUID":"00000000-055A-FD81-0D00-XXXXXXXXXXXX" // 所连接的 Hub 3 或 WiFi 模块 2 的 UUID，没有连接时为空字符串
}

```

云端还没有收到过设备状态时，只返回 `isRechargeBattery`、`batteryPercentage`、`batteryVoltage` 和 `wm2State`（`false`）。

## 2、获取 Sesame 的历史

```c

    GET: 'https://app.candyhouse.co/api/sesame2/488ABAAB-164F-7A86-595F-DDD778CB86C3/history?page=0&lg=2'
    Parameters: (name = 'x-api-key'), (location = 'header'), (des = 'your api-key')
    ;(name = 'sesame2_uuid'), (location = 'path')
    ;(name = 'page'),
    (location = 'query'),
    (des =
        '页码，从 0 开始，按从新到旧排列。每页的条数由 lg 决定。')
    ;(name = 'lg'),
    (location = 'query'),
    (des = '每页的历史条数，省略时为 10。')

```

#### Response

```c

[
  {
    type: 2,
    timeStamp: 1597492862000, // 从 1970/1/1 00:00:00 起的毫秒数
    historyTag: '44OJ44Op44GI44KC44KT', // 操作者或钥匙的名称，Base64 编码
    recordID: 255, // 不连续（将来计划改为连续）。在 Sesame 设备重启之前是该条历史的唯一 ID，从小到大
    parameter: null, // 计划解析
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
    1 bleLock.                Sesame 设备收到了上锁的 BLE 命令。
    2 bleUnLock.              Sesame 设备收到了开锁的 BLE 命令。
    3 timeChanged.            Sesame 设备的内部时钟已校准。
    4 autoLockUpdated.        自动上锁的设置已变更。
    5 mechSettingUpdated.     上锁 / 开锁角度的设置已变更。
    6 autoLock.               Sesame 设备已自动上锁。
    7 manualLocked.           手动上锁（从下方情况 2 或情况 3 变为情况 1 时）
    8 manualUnlocked.         手动开锁（从下方情况 1 或情况 3 变为情况 2 时）
    9 manualElse.             旋钮从开锁范围或上锁范围移出时（从下方情况 1 变为情况 3，或从情况 2 变为情况 3 时）
   10 driveLocked.            电机已确实上锁。
   11 driveUnlocked.          电机已确实开锁。
   12 driveFailed.            电机在上锁 / 开锁过程中失败。
   13 bleAdvParameterUpdated. Sesame 设备发出的 BLE 广播的 Interval 和 TXPower 设置已变更。
   14 wm2Lock.                经由 WiFi 模块上锁了 Sesame 设备。
   15 wm2Unlock.              经由 WiFi 模块开锁了 Sesame 设备。
   16 webLock.                经由 RESTful API 上锁了 Sesame 设备。
   17 webUnlock.              经由 RESTful API 开锁了 Sesame 设备。
   90 doorOpen.               开合传感器检测到门打开。
   91 doorClose.              开合传感器检测到门关闭。
  170～179 runScript0～9.     Bot2 / Bot3 执行了脚本 0～9。


补充 1：目前状态只有以下 3 种。
  ＜情况 1：上锁＞
    旋钮在上锁范围内时，
    上锁　1
    开锁　0
  ＜情况 2：开锁＞
    旋钮在开锁范围内时，
    上锁　0
    开锁　1
  ＜情况 3：其他（※目前在 UI 上显示为「开锁」）＞
    旋钮在以上两个范围之外时，
    上锁　0
    开锁　0
```

#### 查询接口的错误

「获取 Sesame 的状态」和「获取 Sesame 的历史」失败时返回对应的 HTTP 状态：

| HTTP 状态 | `error` | 含义 |
| --- | --- | --- |
| 400 | — | 缺少设备 UUID |
| 401 / 403 | `API_KEY_MISSING` 或无 | 没有 `x-api-key`，或 `x-api-key` 无效 |
| 429 | `QUOTA_EXCEEDED` | 本月的 API 调用次数已超过额度 |
| 500 | — | 服务器内部错误，可稍后重试 |
| 502 | （空字符串） | 云端内部错误，`message` 是原文 |

每次请求都计入 API 调用次数。

## 3、通过 RESTful API 开锁

用 Sesame 的密钥和时间戳，AES-CMAC 签名。向与 Hub 3 或 WiFi 模块 2 相连的 Sesame 请求开锁。

- REST 图式
- 获取 Sesame 的状态
- 命令代码列表
  - case lock = 82:關鎖
  - case unlock = 83:開鎖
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
- AES-CMAC 使用方法

#### REST 图式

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
    name = "cmd", location = "body",des="开关锁命令代码"
    name = "history", location = "body",des="历史"
    name = "sign", location = "body",des="签名"
```

#### Response

指令已送出时回 HTTP `200`，body 是 `{"statusCode": 200}`。Hub 回报离线时指令照样送出，回 HTTP `201`，body 是 `{"statusCode": 201}`：指令可能没有送到，请提示用户设备可能离线。失败时回对应的 HTTP 状态，body 是 `{"statusCode": <HTTP 状态>, "error": "<原因码>", "message": "<原文>"}`。body 里的 `statusCode` 与 HTTP 状态相同，两者都可以用来判断成败。

| HTTP 状态 | `error` | 含义 |
| --- | --- | --- |
| 200 | — | 指令已送出给 Hub |
| 201 | — | Hub 回报离线。指令照样送出（回报的状态可能不准），但可能没有送到，请提示用户设备可能离线 |
| 400 | `INVALID_REQUEST` | body 不是 JSON，或缺少 `device_id`、`sign` |
| 401 / 403 | `API_KEY_MISSING` 或无 | 没有 `x-api-key`，或 `x-api-key` 无效 |
| 404 | `NO_GATEWAY` | 这台设备没有连接 Hub，无法远程操作 |
| 429 | `QUOTA_EXCEEDED` | 本月的 API 调用次数已超过额度 |
| 502 | `SHADOW_READ_FAILED` | 读取设备状态失败，可稍后重试 |
| 502 | `PUBLISH_FAILED` | 指令发布失败，可稍后重试 |
| 502 | （空字符串） | 云端内部错误。`message` 是出错的函数自己给的原文 |

```json
// 404
{"statusCode": 404, "error": "NO_GATEWAY", "message": "No gateway is linked to this device"}
```

#### AES-CMAC 使用方法

1. 加密方式：AESCMAC(`key`, `message`)
2. `key` 是用 getkey 获取的 Sesame 钥匙 **_key-secret_**
3. `message` 是时间戳 (SECONDS SINCE JAN 01 1970. (UTC)) --> 2.uint32 (little endian) --> 3.remove most-significant byte

代码用例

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

cmd = 88  # 88/82/83 = toggle/lock/unlock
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
# 鍵の操作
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

## 4、签发一次性密码（OTP）

为刷卡机（有数字键盘的 Sesame Touch / Sesame Face 系列）签发一次性的 12 位数字密码（一次请求签发一个）。把号码发给访客、保洁人员等，对方在刷卡机的键盘上输入 12 位数字后按 ✓ 即可开锁。

- 每个号码**只能用一次**，用过即失效。
- 同一台刷卡机**每小时最多签发 10 个、每天最多 100 个**（与 Biz 上签发的合计），超过时返回 429。请在快要使用时才签发，不要提前大量签发。
- 刷卡机**离线校验**号码：签发时刷卡机不需要联网，也不需要 WiFi 模块。
- 号码按顺序编号（`count`）。刷卡机只认**比已经用过的最大编号更大**的号码：一个号码被使用后，同一台刷卡机上编号比它小、还没用过的号码全部失效。同一台刷卡机的号码发给多个人时，请让他们按签发顺序使用。
- 在刷卡机上**连续输错 10 次** 12 位数字，一次性密码会被锁定 1 小时：这期间输对的号码也开不了锁（号码不会被消耗，解除后还能用）。卡片、指纹、人脸、掌静脉、普通的数字密码不受影响，用其中任意一种开一次门，锁定就立即解除。锁定时刷卡机响一长声。
- 用一次性密码开锁时，开锁历史显示为「名称（一次性 #编号）」；没有名称时显示「一次性密码 #编号」。
- 刷卡机需要升级到支持一次性密码的固件。

#### REST 图式

```javascript
POST: "https://app.candyhouse.co/api/otp/issue"
BODY: {
        device_id: device_id,
        sign: sign,
        label: label
}
Parameters:
    name = "x-api-key", location = "header", des="your api-key"
    name = "device_id", location = "body", des="刷卡机的设备UUID（不是锁的 UUID）"
    name = "sign", location = "body", des="签名，用刷卡机的 key-secret 计算"
    name = "label", location = "body", des="名称（可选，最长 64 个字符），显示在开锁历史里，例如 清扫 12/05"
```

`sign` 的算法与「3、通过 RESTful API 开锁」相同（见上面的「AES-CMAC 使用方法」），区别只有一点：`key` 用的是**刷卡机**的 key-secret，不是锁的。可以传完整的 AES-CMAC 结果，也可以只传前 4 个字节（8 位十六进制）。时间戳与服务器时间相差几分钟以内都有效。

#### Response

```javascript
{
  "items": [
    {
      "passcode": "005793208269",  // 12 位号码。发给使用者时可以写成 0057-9320-8269，分隔符不用输入
      "count": 57,                 // 编号，开锁历史里显示的就是它
      "nameUUID": "c0458642-488f-408b-b90f-04616cb9b03c"  // 这个号码在开锁历史标签里的 UUID
    }
  ]
}
```

失败时返回对应的 HTTP 状态码，body 为 `{ "error": "原因" }`：

| 状态码 | 原因 |
| --- | --- |
| 400 | 参数不正确，或 `device_id` 不是刷卡机 |
| 401 / 403 | 没有 `x-api-key`、`x-api-key` 无效，或 `sign` 不正确 |
| 404 | 找不到设备，或设备没有可用的密钥 |
| 429 | 超出 API 调用额度，或签发太频繁：同一台刷卡机每小时最多 10 个、每天最多 100 个（与 Biz 上签发的合计）。此时 body 另有 `retryAfter`：还要等多少秒才能再签发 |
| 500 | 服务器内部错误 |

每次请求都计入 API 调用次数（包括失败的请求）。

代码用例

```python
import time, json, requests
from Crypto.Hash import CMAC
from Crypto.Cipher import AES

device_id = '5A3F7C21-9B4E-4D8A-A6C1-0E2F4B7D9C35'  # 刷卡机的设备UUID
secret_key = '2ebc2c087c1501480834538ff72139bc'     # 刷卡机的 key-secret
api_key = 'SrSOEY9mBe6Ndl7bwyVPs5TsTPFTEq9tra8Occad'

# sign：与开锁相同。时间戳（秒）写成 uint32 小端 4 字节，去掉第 1 个字节后做 AES-CMAC
ts = int(time.time())
cmac = CMAC.new(bytes.fromhex(secret_key), ciphermod=AES)
cmac.update(ts.to_bytes(4, byteorder='little')[1:4])
sign = cmac.hexdigest()

url = 'https://app.candyhouse.co/api/otp/issue'
body = {
    'device_id': device_id,
    'sign': sign,
    'label': '清扫 12/05'
}
res = requests.post(url, json.dumps(body), headers={'x-api-key': api_key})
print(res.status_code, res.text)
# 200 {"items":[{"passcode":"005793208269","count":57,"nameUUID":"c0458642-488f-408b-b90f-04616cb9b03c"}]}
```

## 5、查询一次性密码的状态

查这台刷卡机签发过的号码，以及每个号码是否已经使用。签发、被使用时也可以用 [Webhook](./webhook.md) 接收通知。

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
    name = "device_id", location = "body", des="刷卡机的设备UUID（不是锁的 UUID）"
    name = "sign", location = "body", des="签名，与签发相同"
    name = "limit", location = "body", des="一页的条数（可选，默认 50，最多 200）"
    name = "lastKey", location = "body", des="取下一页时，填上一次响应里的 lastKey（可选）"
```

#### Response

```javascript
{
  "items": [
    { "count": 58, "passcode": "005841307726", "label": "清扫 12/06", "status": "unused" },
    { "count": 57, "passcode": "005793208269", "label": "清扫 12/05", "status": "used" },
    { "count": 56, "passcode": "005610954482", "label": "", "status": "expired" }
  ],
  "lastKey": null  // 不为 null 时还有下一页，把它放进下一次请求的 lastKey
}
```

按编号从大到小排列。`status`：`unused` 未使用、`used` 已使用、`expired` 已失效（有编号更大的号码被用过）。号码被使用后，要等开锁历史经 Hub 3 或手机 APP 上传到云端，状态才会变成 `used`。刷卡机重新注册后编号从 1 重新开始，之前的号码不再返回。

失败时的状态码与签发相同，每次请求同样计入 API 调用次数。
