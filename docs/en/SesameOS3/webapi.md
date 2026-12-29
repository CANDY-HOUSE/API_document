---
title: RESTful API
---
# RESTful API

## API Introduction

To use Sesame RESTful API, you need to acquire an `API KEY`. The API can do the following:

- Get the status of Sesame
- Get the history of Sesame
- Unlock with RESTful API
- Issue one-time passcodes (OTP)

## The method to get `API KEY` is as follows: [SESAME Biz [Developer page]](https://biz.candyhouse.co/biz/developer)

## API interface documentation

## 1、Get the status of Sesame

```c
    GET: 'https://app.candyhouse.co/api/sesame2/{sesame2_uuid}'
    Parameters: (name = 'x-api-key'), (location = 'header'), (des = 'your api-key')
    ;(name = 'sesame2_uuid'), (location = 'path'), (des = 'sesame UUID')

```

#### Response

```c

{
   "isRechargeBattery":false,          // Whether the battery is rechargeable
   "batteryPercentage":94,             // Battery level 94%
   "batteryVoltage":5.869,             // Battery voltage, unit: Volt (V)
   "position":11,                      // Sesame device angle, 360˚ is 1024
   "CHSesame2Status":"locked",         // locked | unlocked. Anything outside the lock range is unlocked
   "timestamp":1598523693,             // Time when the Sesame state was updated, in seconds from 1970/1/1 00:00:00
   "wm2State":true,                    // Whether it is connected to a Hub 3 or WiFi Module 2
   "wm2UUID":"00000000-055A-FD81-0D00-XXXXXXXXXXXX" // UUID of the connected Hub 3 or WiFi Module 2; empty string when not connected
}

```

If the cloud has never received a state from the device, only `isRechargeBattery`, `batteryPercentage`, `batteryVoltage` and `wm2State` (`false`) are returned.

## 2、Get the history of Sesame

```c

    GET: 'https://app.candyhouse.co/api/sesame2/488ABAAB-164F-7A86-595F-DDD778CB86C3/history?page=0&lg=2'
    Parameters: (name = 'x-api-key'), (location = 'header'), (des = 'your api-key')
    ;(name = 'sesame2_uuid'), (location = 'path')
    ;(name = 'page'),
    (location = 'query'),
    (des =
        'Page number, starting from 0, in new → old order. The page size is set by lg.')
    ;(name = 'lg'),
    (location = 'query'),
    (des = 'Number of history records per page. 10 if omitted.')

```

#### Response

```c

[
  {
    type: 2,
    timeStamp: 1597492862000, // Milliseconds from 1970/1/1 00:00:00
    historyTag: '44OJ44Op44GI44KC44KT', // Name of the operator or key, Base64-encoded
    recordID: 255, // Not continuous (planning to modify to be continuous in the future), unique ID of the current history until the Sesame device restarts, small→big
    parameter: null, // planned for analysis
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
    1 bleLock.                The Sesame device received a BLE lock command.
    2 bleUnLock.              The Sesame device received a BLE unlock command.
    3 timeChanged.            The Sesame device's internal clock was calibrated.
    4 autoLockUpdated.        The auto-lock setting was changed.
    5 mechSettingUpdated.     The lock / unlock angle setting was changed.
    6 autoLock.               The Sesame device auto-locked.
    7 manualLocked.           Locked manually (changed from case 2 or case 3 below to case 1)
    8 manualUnlocked.         Unlocked manually (changed from case 1 or case 3 below to case 2)
    9 manualElse.             The thumb turn moved out of the unlock or lock range (changed from case 1 to case 3, or from case 2 to case 3 below)
   10 driveLocked.            The motor locked successfully.
   11 driveUnlocked.          The motor unlocked successfully.
   12 driveFailed.            The motor failed while locking / unlocking.
   13 bleAdvParameterUpdated. The Interval and TXPower settings of the Sesame device's BLE advertising were changed.
   14 wm2Lock.                The Sesame device was locked via the WiFi module.
   15 wm2Unlock.              The Sesame device was unlocked via the WiFi module.
   16 webLock.                The Sesame device was locked via the RESTful API.
   17 webUnlock.              The Sesame device was unlocked via the RESTful API.
   90 doorOpen.               The open/close sensor detected that the door opened.
   91 doorClose.              The open/close sensor detected that the door closed.
  170-179 runScript0-9.       Bot2 / Bot3 ran script 0-9.


Note 1: Currently there are only the following 3 states.
  <Case 1: Locked>
    When the thumb turn is within the lock range:
    locked    1
    unlocked  0
  <Case 2: Unlocked>
    When the thumb turn is within the unlock range:
    locked    0
    unlocked  1
  <Case 3: Other (* currently shown as "Unlocked" in the UI)>
    When the thumb turn is outside both ranges above:
    locked    0
    unlocked  0
```

#### Errors of the query endpoints

When "Get the status of Sesame" or "Get the history of Sesame" fails, the matching HTTP status is returned:

| HTTP status | `error` | Meaning |
| --- | --- | --- |
| 400 | — | The device UUID is missing |
| 401 / 403 | `API_KEY_MISSING` or none | `x-api-key` is missing or invalid |
| 429 | `QUOTA_EXCEEDED` | The API calls this month have exceeded the quota |
| 500 | — | Internal server error; retry later |
| 502 | (empty string) | Internal cloud error. `message` is the original text |

Every request counts toward the API calls.

## 3、Unlock with RESTful API

Use Sesame's key and timestamp to sign with AES-CMAC. Request to unlock Sesame connected to a Hub 3 or WiFi Module 2.

- REST scheme
- Get the status of Sesame
- Command code list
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
- How to use AES-CMAC

#### REST scheme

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
    name = "cmd", location = "body",des="Lock / unlock command code"
    name = "history", location = "body",des="History"
    name = "sign", location = "body",des="Signature"
```

#### Response

When the command has been sent, the reply is HTTP `200` with body `{"statusCode": 200}`. When the Hub reports itself offline the command is still sent and the reply is HTTP `201` with body `{"statusCode": 201}`: the command may not have arrived, so tell the user the device may be offline. On failure the reply carries the matching HTTP status and the body is `{"statusCode": <HTTP status>, "error": "<reason code>", "message": "<original text>"}`. `statusCode` inside the body equals the HTTP status; either can be used to judge success.

| HTTP status | `error` | Meaning |
| --- | --- | --- |
| 200 | — | The command was sent to the Hub |
| 201 | — | The Hub reports itself offline. The command is still sent (the reported state may be wrong) but may not have arrived; tell the user the device may be offline |
| 400 | `INVALID_REQUEST` | The body is not JSON, or `device_id` or `sign` is missing |
| 401 / 403 | `API_KEY_MISSING` or none | `x-api-key` is missing or invalid |
| 404 | `NO_GATEWAY` | This device is not connected to a Hub, so it cannot be operated remotely |
| 429 | `QUOTA_EXCEEDED` | The API calls this month have exceeded the quota |
| 502 | `SHADOW_READ_FAILED` | Reading the device state failed; retry later |
| 502 | `PUBLISH_FAILED` | Publishing the command failed; retry later |
| 502 | (empty string) | Internal cloud error. `message` is the original text from the function that failed |

```json
// 404
{"statusCode": 404, "error": "NO_GATEWAY", "message": "No gateway is linked to this device"}
```

#### How to use AES-CMAC

1. Encryption: AESCMAC(`key`, `message`)
2. `key` is the Sesame key **_key-secret_** obtained with getkey
3. `message` is the timestamp (SECONDS SINCE JAN 01 1970. (UTC)) --> 2.uint32 (little endian) --> 3.remove most-significant byte

Code example:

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
# Key operations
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

## 4、Issue one-time passcodes (OTP)

Issue a one-time 12-digit passcode (one per request) for an access reader (Sesame Touch / Sesame Face models with a numeric keypad). Send a passcode to a guest or a cleaner; they enter the 12 digits on the keypad of the access reader and press ✓ to unlock.

- Each passcode works **only once**.
- For one access reader you can issue **up to 10 passcodes per hour and 100 per day** (passcodes issued in Biz count too); beyond that the API returns 429. Issue a passcode shortly before it is needed rather than many in advance.
- The access reader verifies passcodes **offline**: it does not need to be online when a passcode is issued, and no WiFi Module is required.
- Passcodes are numbered in order (`count`). The access reader only accepts passcodes with a number **greater than the highest one already used**: once a passcode is used, every unused passcode of the same access reader with a smaller number stops working. If you give passcodes of the same access reader to several people, have them use the passcodes in the order they were issued.
- After **10 wrong 12-digit entries in a row** on the access reader, one-time passcodes are locked for 1 hour: during that time even a correct passcode does not unlock (it is not consumed and still works afterwards). Cards, fingerprints, face, palm vein and regular passcodes are not affected, and unlocking once with any of them lifts the lock immediately. While locked, the access reader gives one long beep.
- When a one-time passcode unlocks a Sesame, the history shows "Name (One-time #number)", or "One-time passcode #number" if no name was given.
- The access reader must be updated to firmware that supports one-time passcodes.

#### REST scheme

```javascript
POST: "https://app.candyhouse.co/api/otp/issue"
BODY: {
        device_id: device_id,
        sign: sign,
        label: label
}
Parameters:
    name = "x-api-key", location = "header", des="your api-key"
    name = "device_id", location = "body", des="device UUID of the access reader (not the UUID of the lock)"
    name = "sign", location = "body", des="signature, computed with the key-secret of the access reader"
    name = "label", location = "body", des="name (optional, up to 64 characters), shown in the history, e.g. Cleaning 12/05"
```

`sign` is computed the same way as in "3、Unlock with RESTful API" (see "How to use AES-CMAC" above), with one difference: `key` is the key-secret of the **access reader**, not of the lock. You can send the full AES-CMAC result or only its first 4 bytes (8 hex digits). The timestamp is accepted if it is within a few minutes of the server time.

#### Response

```javascript
{
  "items": [
    {
      "passcode": "005793208269",  // 12 digits. You can write it as 0057-9320-8269 for readability; the separators are not entered
      "count": 57,                 // sequence number, the one shown in the history
      "nameUUID": "c0458642-488f-408b-b90f-04616cb9b03c"  // UUID of this passcode in the history tag
    }
  ]
}
```

On failure, the HTTP status code is set and the body is `{ "error": "reason" }`:

| Status | Reason |
| --- | --- |
| 400 | Invalid parameters, or `device_id` is not an access reader |
| 401 / 403 | `x-api-key` is missing or invalid, or `sign` is wrong |
| 404 | The device was not found, or it has no usable key |
| 429 | API quota exceeded, or too many passcodes issued: up to 10 per hour and 100 per day for one access reader (passcodes issued in Biz count too). In this case the body also has `retryAfter`: the number of seconds until the next passcode can be issued |
| 500 | Internal server error |

Every request counts toward your API usage, including failed ones.

Example

```python
import time, json, requests
from Crypto.Hash import CMAC
from Crypto.Cipher import AES

device_id = '5A3F7C21-9B4E-4D8A-A6C1-0E2F4B7D9C35'  # device UUID of the access reader
secret_key = '2ebc2c087c1501480834538ff72139bc'     # key-secret of the access reader
api_key = 'SrSOEY9mBe6Ndl7bwyVPs5TsTPFTEq9tra8Occad'

# sign: same as unlocking. Write the timestamp (seconds) as a little-endian uint32, drop the first byte, then AES-CMAC
ts = int(time.time())
cmac = CMAC.new(bytes.fromhex(secret_key), ciphermod=AES)
cmac.update(ts.to_bytes(4, byteorder='little')[1:4])
sign = cmac.hexdigest()

url = 'https://app.candyhouse.co/api/otp/issue'
body = {
    'device_id': device_id,
    'sign': sign,
    'label': 'Cleaning 12/05'
}
res = requests.post(url, json.dumps(body), headers={'x-api-key': api_key})
print(res.status_code, res.text)
# 200 {"items":[{"passcode":"005793208269","count":57,"nameUUID":"c0458642-488f-408b-b90f-04616cb9b03c"}]}
```

## 5、Look up the status of one-time passcodes

Returns the passcodes issued for this access reader and whether each one has been used. You can also be notified of issue and use through the [Webhook](./webhook.md).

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
    name = "device_id", location = "body", des="device UUID of the access reader (not the UUID of the lock)"
    name = "sign", location = "body", des="signature, same as for issuing"
    name = "limit", location = "body", des="items per page (optional, default 50, up to 200)"
    name = "lastKey", location = "body", des="to get the next page, pass the lastKey of the previous response (optional)"
```

#### Response

```javascript
{
  "items": [
    { "count": 58, "passcode": "005841307726", "label": "Cleaning 12/06", "status": "unused" },
    { "count": 57, "passcode": "005793208269", "label": "Cleaning 12/05", "status": "used" },
    { "count": 56, "passcode": "005610954482", "label": "", "status": "expired" }
  ],
  "lastKey": null  // if not null there is another page; pass it as lastKey in the next request
}
```

Sorted by number, largest first. `status`: `unused`, `used`, or `expired` (a passcode with a larger number has been used). After a passcode is used, its status becomes `used` only once the unlock history reaches the cloud through a Hub 3 or the smartphone app. After the access reader is registered again, numbering restarts from 1 and earlier passcodes are no longer returned.

Failures use the same status codes as issuing, and every request counts toward your API usage.
