---
title: Device Operations
---
# Device Operations

See [WebSocket API](./bizapi.md) for how to connect and the message format. The examples are written for account connections; with an API key, [rewrite `action`](./bizapi.md#api-key-request). The [method list](./bizapi.md#methods) shows what every method does.

Labels after a method name: <Badge type="tip" text="Account / API key" /> works with both ways of connecting; <Badge type="warning" text="Account only" /> works only when connected with an account.

## biz3OperateIoT {#biz3operateiot}

Send commands to a Hub 3 or an auth device such as Sesame Touch through the cloud.

### cmd <Badge type="tip" text="Account / API key" /> {#biz3operateiot-cmd}

Send a command to a Hub 3: add / remove a Sesame, update firmware, LED brightness, relay, Matter pairing, clear WiFi.

**Request**

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `action` | `string` | Yes | Always 'biz3OperateIoT' |
| `op` | `string` | Yes | Always 'cmd' |
| `topic` | `string` | Yes | 'wm2' + the Hub 3's ID + 'cmd'. For a Hub 3 whose UUID starts with `00000000-055A-FD81-0D00-`, use only the last segment (12 digits); for a Hub 3 Pro, use the full UUID |
| `payload` | `string (base64)` | Yes | base64(signature, 4 bytes ‖ cmd, 1 byte ‖ target device's UUID string ‖ extra data). The signature uses the target device's secret key and is computed like `sign` of [`biz3TriggerLocker`](#biz3triggerlocker-request). For 101 / 103 the target device is the Hub 3. See the table below for cmd and extra data |

```json
{
  "action": "biz3OperateIoT",
  "op": "cmd",
  "topic": "wm2xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxxcmd",
  "payload": "<base64(sign|cmd|device_id|extra)>"
}
```

**Response**

| Field | Type | Description |
| --- | --- | --- |
| `action` | `string` | 'biz3OperateIoT' |
| `op` | `number \| string` | Command code reported by the device |
| `UUID` | `string (optional)` | Reporting device UUID; UUID takes precedence over touch_id |
| `touch_id` | `string (optional)` | Used as the device id when UUID is absent |
| `data` | `object (optional)` | Data reported by the device |
| `data.progress` | `number (cmd 3)` | DFU progress (negative values are connecting/starting phases; includes completed/aborted markers) |
| `data.versionTag` | `string (cmd 3)` | New firmware version after the update completes |
| `data.UUID` | `string (cmd 3)` | UUID of the device reporting progress |
| `data.ledDuty` | `number 0-255 (cmd 92)` | Current LED brightness, 0-255 |
| `data.qrCode` | `string (cmd 137)` | Matter pairing QR code payload |
| `data.manualCode` | `string (cmd 137)` | Matter manual pairing code |
| `data.statusCode` | `number (cmd 153)` | Result of opening the pairing window; 0 = success |

::: info Note
Command codes (cmd) and extra data:

| cmd | Action | Extra data |
| --- | --- | --- |
| `3` | Update firmware | None |
| `92` | Get or set LED brightness | Operation, 1 byte (1=set, 2=get) ‖ brightness, 1 byte (0-255) |
| `101` | Add a Sesame | Sesame UUID, 16 bytes ‖ Sesame secret key, 16 bytes ‖ name length, 1 byte ‖ name (UTF-8) ‖ product type, 1 byte ‖ Matter product type, 1 byte |
| `103` | Remove a Sesame | Same as 101 |
| `137` | Get the Matter pairing code | None |
| `153` | Open the Matter pairing window | None |
| `208` | Switch a relay | Relay number, 1 byte (1 or 2) ‖ action, 1 byte (0=off, 1=on) |
| `210` | Clear the WiFi settings | None |

- The firmware checks a fixed length: if the Sesame has no key, pad with 16 zero bytes, otherwise the command is ignored.
- `op` in the response is the command code reported by the device (a number), not `cmd`.
- With an API key, a Hub 3 that is not registered in the organization accepts only 101 / 103 (except [the owner's personal devices](./bizapi.md#personal-devices) when the conditions are met), and no result is returned. See [Add a Sesame to a Hub 3](./bizapi.md#add-to-hub3).
:::

### Command code (Sesame Touch) <Badge type="tip" text="Account / API key" /> {#biz3operateiot-cmdcode-number-touch-pro}

Send card or passcode commands to an auth device such as Sesame Touch. `op` is the command code itself.

**Request**

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `action` | `string` | Yes | Always 'biz3OperateIoT' |
| `op` | `number` | Yes | Command code, equal to payload byte 0: 109 get cards, 125 get passcodes, 114/130 card/passcode mode set, 140 add card, 138 add passcode, 108 delete card, 124 delete passcode, 107/123 card/passcode rename, 137 change passcode value, 182/184 batch add cards/passcodes, 183/185 batch delete cards/passcodes |
| `topic` | `string` | Yes | 'stp' + auth device UUID + 'cmd' |
| `payload` | `string (base64)` | Yes | Byte 0 is the code. 109/125: code only. 114/130: [code, mode], mode 0=verify 1=enroll. 140/138: 41 bytes [code, 0xF0 (USED), type (card 0x80 = added from IoT / passcode 0x00), idLen, id zero-padded to 16B, nameUUIDLen (16), nameUUID 16B, 4 trailing zero bytes]. 108/124: [code, id bytes]. 107/123: [code, idLen, id, new nameUUID 16B]. 137: [code, oldLen, old, new]. 182/184: chunked [code, offsetLo, offsetHi, totalLo, totalHi, data...], max 4910 bytes per packet; data is repeated (idLen, id, nameUUIDLen, nameUUID). 183/185: [code, (len, id)×N] |

```json
{
  "action": "biz3OperateIoT",
  "op": 109,
  "topic": "stpxxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxxcmd",
  "payload": "bQ=="
}
```

**Response**

| Field | Type | Description |
| --- | --- | --- |
| `action` | `string` | 'biz3OperateIoT' |
| `op` | `number \| string` | Command code reported by the device |
| `UUID` | `string (optional)` | Reporting device UUID; UUID takes precedence over touch_id |
| `touch_id` | `string (optional)` | Used as the device id when UUID is absent |
| `data` | `object (optional)` | Data reported by the device |
| `data.status` | `string (182/184) \| any (114)` | Progress of a batch add: `Ok` done, `Pending` wait, `N/...` resend from byte N-1. For command 114, the card enrollment status |
| `data.c` | `string (hex, 107)` | Card information (hex), including `cardID` |
| `data.p` | `string (hex, 123)` | Passcode information (hex) |
| `data.stpUUID` | `string (110/126 notify)` | UUID of the device whose cards or passcodes changed; fetch the list again |
| `data.reqContext` | `object {topic, payload} (183/185)` | `topic` and `payload` of the original request, from which you can get the device and the deleted IDs |
| `data.wifi_state / cards_num / fingerprints_num / keyboards_num` | `any / number (op 81 push)` | Device status push: WiFi state and the numbers of cards, fingerprints and passcodes |

::: info Note
- For 140 / 138, the caller generates `nameUUID` at random (UUID v4).
- 109 / 125 only make the device report its data; get the card and passcode lists with [`biz3ManageAccessCtlAuthData`](./bizapi_members.md#biz3manageaccessctlauthdata).
- 137 means "get the Matter pairing code" on a Hub 3 and "change a passcode" on an auth device.
- If a rename (107 / 123) gets no report within about 15 seconds, check the connection between the device and the Hub 3.
:::

## biz3TriggerLocker {#biz3triggerlocker}

Remotely unlock, lock or toggle a device, or run a Bot action.

### `biz3TriggerLocker` <Badge type="tip" text="Account / API key" /> {#biz3triggerlocker-request}

Unlock, lock or toggle a device, or run a Bot action. There is no `op`; `cmd` selects the action.

**Request**

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `action` | `string` | Yes | Always 'biz3TriggerLocker' |
| `cmd` | `number` | No | Command code, default 88. 82 = lock, 83 = unlock, 88 = toggle, 89 = Bot click, 170 + n = run Bot script n |
| `sign` | `string (8 hex chars)` | Yes | 8 lowercase hex chars. Algorithm Cmac.cmacTime(secretKey): take current Unix seconds, write as uint32 little-endian (4 bytes), drop byte 0 (least significant) and use bytes 1–3 (3 bytes) as the message; compute AES-CMAC (RFC 4493 subkeys/padding) with the device secretKey (hex string → 16 bytes, AES-128); output the first 4 bytes as hex. |
| `history` | `string (base64)` | Yes | base64(hex('000c' + uuid without hyphens)). Use the operator's `subUUID` as uuid so the history shows that user; if there is none, use `ffffffff-ffff-ffff-ffff-ffffffffffff` |
| `device_id` | `string (UUID)` | Yes | Target Sesame device UUID |

```json
{
  "action": "biz3TriggerLocker",
  "cmd": 88,
  "sign": "xxxxxxxx",
  "history": "<base64(000c + uuid hex)>",
  "device_id": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx"
}
```

**Response**

Check `success` for the result.

::: info Note
- Without a user ID, fill the uuid part of `history` with `f`; the history then shows a user who is not signed in.
- To receive the resulting status ([`pubDeviceStateChange`](#biz3triggerlocker-pubdevicestatechange-server-push)), first call [`getCompanyDevice`](./bizapi_devices.md#biz3managedevice-getcompanydevice) on the same connection.
:::

### pubDeviceStateChange <Badge type="tip" text="Account / API key" /> {#biz3triggerlocker-pubdevicestatechange-server-push}

Pushed by the cloud: a device's status changed.

**Content**

| Field | Type | Description |
| --- | --- | --- |
| `op` | `string` | 'pubDeviceStateChange' |
| `data` | `object {deviceUUID, stateInfo?, ...}` | `deviceUUID` is the device that changed; `stateInfo` holds only the changed status |

## biz3InvokeWebAPIs {#biz3invokewebapis}

Call the status, history and lock / unlock functions of the [RESTful API](./webapi.md) over WebSocket.

### webapi_ssm_shadow_get <Badge type="tip" text="Account / API key" /> {#biz3invokewebapis-webapi-ssm-shadow-get}

Get a device's current status. Same result as the RESTful API.

**Request**

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `action` | `string` | Yes | Always 'biz3InvokeWebAPIs' |
| `apiKeyId` | `string` | With an account | ID of the developer API key. Not needed when connected with an API key; the cloud fills it in |
| `op` | `string` | Yes | 'webapi_ssm_shadow_get' |
| `query` | `object {device_id: string}` | Yes | Target device UUID |
| `body` | `object` | Yes | Always {} |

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

**Response**

| Field | Type | Description |
| --- | --- | --- |
| `op` | `string` | Same as the request |
| `data` | `any` | What the RESTful API returned |
| `code` | `number` | HTTP status of the Web API; see [RESTful API](./webapi.md) |
| `success` | `boolean` | true when `code` is 200 |
| `reason` | `string` | Reason code on failure, e.g. `QUOTA_EXCEEDED`, `NO_GATEWAY`; empty string when there is none |
| `message` | `string` | Original text on failure |

### webapi_history_get <Badge type="tip" text="Account / API key" /> {#biz3invokewebapis-webapi-history-get}

Get a device's operation history, page by page. Same result as the RESTful API.

**Request**

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `action` | `string` | Yes | Always 'biz3InvokeWebAPIs' |
| `apiKeyId` | `string` | With an account | ID of the developer API key. Not needed when connected with an API key; the cloud fills it in |
| `op` | `string` | Yes | 'webapi_history_get' |
| `query` | `object {device_id: string, page: number, lg: number, isBiz: boolean}` | Yes | `device_id` device UUID; `page` page number, from 0; `lg` records per page; `isBiz` always `true` |
| `body` | `object` | Yes | Always {} |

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

**Response**

| Field | Type | Description |
| --- | --- | --- |
| `op` | `string` | Same as the request |
| `data` | `any` | What the RESTful API returned |
| `code` | `number` | HTTP status of the Web API; see [RESTful API](./webapi.md) |
| `success` | `boolean` | true when `code` is 200 |
| `reason` | `string` | Reason code on failure, e.g. `QUOTA_EXCEEDED`, `NO_GATEWAY`; empty string when there is none |
| `message` | `string` | Original text on failure |

### webapi_cmd_send <Badge type="tip" text="Account / API key" /> {#biz3invokewebapis-webapi-cmd-send}

Unlock, lock or toggle a device, or run a Bot action. Same result as the RESTful API.

**Request**

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `action` | `string` | Yes | Always 'biz3InvokeWebAPIs' |
| `apiKeyId` | `string` | With an account | ID of the developer API key. Not needed when connected with an API key; the cloud fills it in |
| `op` | `string` | Yes | 'webapi_cmd_send' |
| `body` | `object {cmd: number, history: string, sign: string, device_id: string}` | Yes | `cmd`, `sign` and `device_id` are the same as in [`biz3TriggerLocker`](#biz3triggerlocker-request); `history` = base64(hex('000c' + the user's `subUUID` without hyphens)) |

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

**Response**

| Field | Type | Description |
| --- | --- | --- |
| `op` | `string` | Same as the request |
| `data` | `any` | What the RESTful API returned |
| `code` | `number` | HTTP status of the Web API; see [RESTful API](./webapi.md) |
| `success` | `boolean` | true when `code` is 200 |
| `reason` | `string` | Reason code on failure, e.g. `QUOTA_EXCEEDED`, `NO_GATEWAY`; empty string when there is none |
| `message` | `string` | Original text on failure |

## biz3Schedule {#biz3schedule}

List and cancel the current user's scheduled operations (e.g. timed lock/unlock/firmware upgrade).

### getScheduleList <Badge type="warning" text="Account only" /> {#biz3schedule-getschedulelist}

Get the current user's schedule list.

**Request**

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `action` | `string` | Yes | Always 'biz3Schedule' |
| `op` | `string` | Yes | 'getScheduleList' |
| `userId` | `string (UUID)` | Yes | Current user's `subUUID` |

```json
{
  "action": "biz3Schedule",
  "op": "getScheduleList",
  "userId": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx"
}
```

**Response**

| Field | Type | Description |
| --- | --- | --- |
| `data` | `array of {scheduleId, deviceName, action, displayTime}` | Array of schedules; scheduleId, deviceName, action (e.g. lock, unlock, upgrade_firmware), displayTime ('YYYY-MM-DD HH:mm', 'HH:mm' or free text) |

### cancelSchedule <Badge type="warning" text="Account only" /> {#biz3schedule-cancelschedule}

Cancel one scheduled task.

**Request**

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `action` | `string` | Yes | Always 'biz3Schedule' |
| `op` | `string` | Yes | 'cancelSchedule' |
| `userId` | `string (UUID)` | Yes | Current user's `subUUID` |
| `scheduleId` | `string` | Yes | ID of the schedule to cancel |

```json
{
  "action": "biz3Schedule",
  "op": "cancelSchedule",
  "userId": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
  "scheduleId": "xxxxxxxx"
}
```

**Response**

Check `success` for the result.

## biz3IRRemote {#biz3irremote}

Hub 3 IR remotes: code-library lookup, IR emission, CRUD of remotes and learned keys, learn mode and data subscriptions, Matter bridging.

### getRemoteList <Badge type="tip" text="Account / API key" /> {#biz3irremote-getremotelist}

Get the paginated remote model list for an IR type.

**Request**

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `action` | `string` | Yes | Always 'biz3IRRemote' |
| `op` | `string` | Yes | 'getRemoteList' |
| `type` | `string \| number` | Yes | IR type: 0x2000 TV, 0x8000 fan, 0xC000 air conditioner, 0xE000 light, 0xFE00 self-learning |
| `companyID` | `string` | With an account | Company ID. Not needed when connected with an API key |
| `pagination` | `object {page: number, pageSize: number}` | Yes | Page (1-based) and page size (default 200) |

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

**Response**

| Field | Type | Description |
| --- | --- | --- |
| `success` | `boolean` | Whether it succeeded |
| `code` | `number` | Error code; 406 is handled silently (empty data, e.g. key missing in code table) |
| `message` | `string` | Error message |
| `data.data` | `array` | Remote model array (replaces the list when currentPage=1, otherwise appends) |
| `data.pagination` | `object {currentPage, pageSize, totalCount, hasMore}` | Pagination; hasMore controls further loading |
| `data.dataVersion` | `string` | List data version. If it changes while paging, fetch again from the first page |

### getRemoteListVersion <Badge type="tip" text="Account / API key" /> {#biz3irremote-getremotelistversion}

Get the data version of the remote model list, to check whether a local cache is out of date.

**Request**

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `action` | `string` | Yes | Always 'biz3IRRemote' |
| `op` | `string` | Yes | 'getRemoteListVersion' |
| `type` | `string \| number` | Yes | IR type: 0x2000 TV, 0x8000 fan, 0xC000 air conditioner, 0xE000 light, 0xFE00 self-learning |
| `companyID` | `string` | With an account | Company ID. Not needed when connected with an API key |
| `silent` | `boolean` | Yes | Always `true`; returned as is in `reqContext.silent` |

```json
{
  "action": "biz3IRRemote",
  "op": "getRemoteListVersion",
  "type": "8192",
  "companyID": "xxxxxxxx",
  "silent": true
}
```

**Response**

| Field | Type | Description |
| --- | --- | --- |
| `success` | `boolean` | Whether it succeeded |
| `code` | `number` | Error code; 406 is handled silently (empty data, e.g. key missing in code table) |
| `message` | `string` | Error message |
| `data.dataVersion` | `string` | Latest data version |
| `reqContext.silent` | `boolean` | Echoed silent flag |

### searchRemoteList <Badge type="tip" text="Account / API key" /> {#biz3irremote-searchremotelist}

Search remote models of an IR type by keyword.

**Request**

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `action` | `string` | Yes | Always 'biz3IRRemote' |
| `op` | `string` | Yes | 'searchRemoteList' |
| `type` | `string \| number` | Yes | IR type: 0x2000 TV, 0x8000 fan, 0xC000 air conditioner, 0xE000 light, 0xFE00 self-learning |
| `companyID` | `string` | With an account | Company ID. Not needed when connected with an API key |
| `searchTerm` | `string` | Yes | Search keyword; must not be empty |
| `pagination` | `object {page: 1, pageSize: 1000}` | Yes | Always page 1, up to 1000 items |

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

**Response**

| Field | Type | Description |
| --- | --- | --- |
| `success` | `boolean` | Whether it succeeded |
| `code` | `number` | Error code; 406 is handled silently (empty data, e.g. key missing in code table) |
| `message` | `string` | Error message |
| `data.data` | `array` | Search result array |

### sendIR <Badge type="tip" text="Account / API key" /> {#biz3irremote-sendir}

Make the Hub 3 emit an IR code.

**Request**

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `action` | `string` | Yes | Always 'biz3IRRemote' |
| `op` | `string` | Yes | 'sendIR' |
| `deviceId` | `string (UUID)` | Yes | Hub 3 device UUID |
| `command` | `string` | Yes | `remoteEmit`: hex command string; `learnEmit`: `keyUUID` of the learned key |
| `operation` | `string` | Yes | 'remoteEmit' (code-library remote) or 'learnEmit' (self-learned remote) |
| `irType` | `string \| number` | Yes | Remote type (see getRemoteList.type) |
| `companyID` | `string` | With an account | Company ID. Not needed when connected with an API key |
| `irDeviceUUID` | `string` | Yes | Remote UUID; empty string for an unsaved remote |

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

**Response**

| Field | Type | Description |
| --- | --- | --- |
| `success` | `boolean` | Whether it succeeded |
| `code` | `number` | Error code; 406 is handled silently (empty data, e.g. key missing in code table) |
| `message` | `string` | Error message |
| `data` | `any` | Logged only |

::: info Note
`code` 406 means the code table has no such key.
:::

### updateRemoteState <Badge type="tip" text="Account / API key" /> {#biz3irremote-updateremotestate}

Save the remote's last sent state (command string).

**Request**

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `action` | `string` | Yes | Always 'biz3IRRemote' |
| `op` | `string` | Yes | 'updateRemoteState' |
| `deviceId` | `string (UUID)` | Yes | Hub 3 device UUID |
| `uuid` | `string (UUID)` | Yes | Remote UUID |
| `state` | `string` | Yes | Last sent command string |
| `companyID` | `string` | With an account | Company ID. Not needed when connected with an API key |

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

**Response**

| Field | Type | Description |
| --- | --- | --- |
| `success` | `boolean` | Whether it succeeded |
| `code` | `number` | Error code; 406 is handled silently (empty data, e.g. key missing in code table) |
| `message` | `string` | Error message |

### addIRRemote <Badge type="tip" text="Account / API key" /> {#biz3irremote-addirremote}

Save a remote to a Hub 3.

**Request**

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `action` | `string` | Yes | Always 'biz3IRRemote' |
| `op` | `string` | Yes | 'addIRRemote' |
| `remote` | `object {uuid, model, state, alias, code, type, deviceUUID, keys: []}` | Yes | `uuid` is generated by the caller; `model` / `alias` / `code` / `type` come from the chosen model; `state` is the current command string, empty for self-learned remotes; `deviceUUID` is the Hub 3 UUID; `keys` is always `[]` |
| `companyID` | `string` | With an account | Company ID. Not needed when connected with an API key |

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

**Response**

| Field | Type | Description |
| --- | --- | --- |
| `success` | `boolean` | Whether it succeeded |
| `code` | `number` | Error code; 406 is handled silently (empty data, e.g. key missing in code table) |
| `message` | `string` | Error message |

::: info Note
Except for self-learned remotes (`type` 0xFE00), Biz allows at most 3 per Hub 3. We recommend using the same limit.
:::

### deleteIRRemote <Badge type="tip" text="Account / API key" /> {#biz3irremote-deleteirremote}

Delete a remote from a Hub 3.

**Request**

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `action` | `string` | Yes | Always 'biz3IRRemote' |
| `op` | `string` | Yes | 'deleteIRRemote' |
| `hub3DeviceId` | `string (UUID)` | Yes | Hub 3 device UUID |
| `uuid` | `string (UUID)` | Yes | Remote UUID |
| `companyID` | `string` | With an account | Company ID. Not needed when connected with an API key |

```json
{
  "action": "biz3IRRemote",
  "op": "deleteIRRemote",
  "hub3DeviceId": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
  "uuid": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
  "companyID": "xxxxxxxx"
}
```

**Response**

| Field | Type | Description |
| --- | --- | --- |
| `success` | `boolean` | Whether it succeeded |
| `code` | `number` | Error code; 406 is handled silently (empty data, e.g. key missing in code table) |
| `message` | `string` | Error message |

### duplicateIRRemote <Badge type="tip" text="Account / API key" /> {#biz3irremote-duplicateirremote}

Duplicate a remote (server generates a new UUID; self-learned remotes also copy keys and IR data).

**Request**

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `action` | `string` | Yes | Always 'biz3IRRemote' |
| `op` | `string` | Yes | 'duplicateIRRemote' |
| `hub3DeviceId` | `string (UUID)` | Yes | Hub 3 device UUID |
| `uuid` | `string (UUID)` | Yes | Source remote UUID |
| `alias` | `string` | Yes | Name of the new remote; when empty, the original name is used |
| `companyID` | `string` | With an account | Company ID. Not needed when connected with an API key |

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

**Response**

| Field | Type | Description |
| --- | --- | --- |
| `success` | `boolean` | Whether it succeeded |
| `code` | `number` | Error code; 406 is handled silently (empty data, e.g. key missing in code table) |
| `message` | `string` | Error message |
| `data` | `object (new remote: uuid, alias, type, code, ... + duplicatedKeys, skippedKeys)` | New remote object; success requires data.uuid |
| `data.skippedKeys` | `number` | Number of keys that could not be copied; >0 shows a warning |

::: info Note
To use the new remote with Matter, also call `addRemoteToMatter`.
:::

### updateRemoteAlias <Badge type="tip" text="Account / API key" /> {#biz3irremote-updateremotealias}

Rename a remote.

**Request**

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `action` | `string` | Yes | Always 'biz3IRRemote' |
| `op` | `string` | Yes | 'updateRemoteAlias' |
| `deviceId` | `string (UUID)` | Yes | Hub 3 device UUID |
| `uuid` | `string (UUID)` | Yes | Remote UUID |
| `alias` | `string` | Yes | New alias |
| `companyID` | `string` | With an account | Company ID. Not needed when connected with an API key |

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

**Response**

| Field | Type | Description |
| --- | --- | --- |
| `success` | `boolean` | Whether it succeeded |
| `code` | `number` | Error code; 406 is handled silently (empty data, e.g. key missing in code table) |
| `message` | `string` | Error message |

### setRemoteKeyOrder <Badge type="tip" text="Account / API key" /> {#biz3irremote-setremotekeyorder}

Save the remote's key order.

**Request**

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `action` | `string` | Yes | Always 'biz3IRRemote' |
| `op` | `string` | Yes | 'setRemoteKeyOrder' |
| `deviceId` | `string (UUID)` | Yes | Hub 3 device UUID |
| `uuid` | `string (UUID)` | Yes | Remote UUID (must already be saved) |
| `keyOrder` | `array of string` | Yes | Key IDs in order; empty array restores default order |
| `companyID` | `string` | With an account | Company ID. Not needed when connected with an API key |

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

**Response**

| Field | Type | Description |
| --- | --- | --- |
| `success` | `boolean` | Whether it succeeded |
| `code` | `number` | Error code; 406 is handled silently (empty data, e.g. key missing in code table) |
| `message` | `string` | Error message |

### getRemoteKeyOrder <Badge type="tip" text="Account / API key" /> {#biz3irremote-getremotekeyorder}

Get the remote's key order.

**Request**

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `action` | `string` | Yes | Always 'biz3IRRemote' |
| `op` | `string` | Yes | 'getRemoteKeyOrder' |
| `deviceId` | `string (UUID)` | Yes | Hub 3 device UUID |
| `uuid` | `string (UUID)` | Yes | Remote UUID |
| `companyID` | `string` | With an account | Company ID. Not needed when connected with an API key |

```json
{
  "action": "biz3IRRemote",
  "op": "getRemoteKeyOrder",
  "deviceId": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
  "uuid": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
  "companyID": "xxxxxxxx"
}
```

**Response**

| Field | Type | Description |
| --- | --- | --- |
| `success` | `boolean` | Whether it succeeded |
| `code` | `number` | Error code; 406 is handled silently (empty data, e.g. key missing in code table) |
| `message` | `string` | Error message |
| `data` | `object {uuid, keyOrder: array of string}` | keyOrder is [] when no record exists |

### getIRMode <Badge type="tip" text="Account / API key" /> {#biz3irremote-getirmode}

Get the Hub 3's current IR mode.

**Request**

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `action` | `string` | Yes | Always 'biz3IRRemote' |
| `op` | `string` | Yes | 'getIRMode' |
| `deviceId` | `string (UUID)` | Yes | Hub 3 device UUID |
| `companyID` | `string` | With an account | Company ID. Not needed when connected with an API key |

```json
{
  "action": "biz3IRRemote",
  "op": "getIRMode",
  "deviceId": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
  "companyID": "xxxxxxxx"
}
```

**Response**

| Field | Type | Description |
| --- | --- | --- |
| `success` | `boolean` | Whether it succeeded |
| `code` | `number` | Error code; 406 is handled silently (empty data, e.g. key missing in code table) |
| `message` | `string` | Error message |
| `data` | `object {ir_mode \| mode} \| number` | 0 = control, 1 = learn. It may be in `data.ir_mode` or `data.mode`, or `data` itself may be the number |

### setIRMode <Badge type="tip" text="Account / API key" /> {#biz3irremote-setirmode}

Set the Hub 3's IR mode (learn/control).

**Request**

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `action` | `string` | Yes | Always 'biz3IRRemote' |
| `op` | `string` | Yes | 'setIRMode' |
| `deviceId` | `string (UUID)` | Yes | Hub 3 device UUID |
| `mode` | `number` | Yes | 0 = CONTROL, 1 = REGISTER/LEARN (capture IR signals) |
| `companyID` | `string` | With an account | Company ID. Not needed when connected with an API key |

```json
{
  "action": "biz3IRRemote",
  "op": "setIRMode",
  "deviceId": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
  "mode": 1,
  "companyID": "xxxxxxxx"
}
```

**Response**

| Field | Type | Description |
| --- | --- | --- |
| `success` | `boolean` | Whether it succeeded |
| `code` | `number` | Error code; 406 is handled silently (empty data, e.g. key missing in code table) |
| `message` | `string` | Error message |

::: info Note
Set it back to 0 when learning is finished.
:::

### subscribeIRMode <Badge type="tip" text="Account / API key" /> {#biz3irremote-subscribeirmode}

Subscribe to the Hub 3's IR mode change notifications.

**Request**

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `action` | `string` | Yes | Always 'biz3IRRemote' |
| `op` | `string` | Yes | 'subscribeIRMode' |
| `topic` | `string` | Yes | 'hub3/{deviceId}/ir/mode' |
| `deviceId` | `string (UUID)` | Yes | Hub 3 device UUID |
| `companyID` | `string` | With an account | Company ID. Not needed when connected with an API key |

```json
{
  "action": "biz3IRRemote",
  "op": "subscribeIRMode",
  "topic": "hub3/xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx/ir/mode",
  "deviceId": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
  "companyID": "xxxxxxxx"
}
```

**Response**

| Field | Type | Description |
| --- | --- | --- |
| `success` | `boolean` | Whether it succeeded |
| `code` | `number` | Error code; 406 is handled silently (empty data, e.g. key missing in code table) |
| `message` | `string` | Error message |

::: info Note
Changes arrive as `subscribeIRModeRsp`.
:::

### subscribeIRModeRsp <Badge type="tip" text="Account / API key" /> {#biz3irremote-subscribeirmodersp-server-push}

Pushed by the cloud: the Hub 3's IR mode changed.

**Content**

| Field | Type | Description |
| --- | --- | --- |
| `success` | `boolean` | Whether it succeeded |
| `code` | `number` | Error code; 406 is handled silently (empty data, e.g. key missing in code table) |
| `message` | `string` | Error message |
| `data.data.ir_mode` | `number` | New mode (0 = CONTROL, 1 = LEARN/REGISTER) |

### subscribeIRData <Badge type="tip" text="Account / API key" /> {#biz3irremote-subscribeirdata}

Subscribe to IR data learned by the Hub 3.

**Request**

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `action` | `string` | Yes | Always 'biz3IRRemote' |
| `op` | `string` | Yes | 'subscribeIRData' |
| `topic` | `string` | Yes | 'hub3/{deviceId}/ir/learned/data' |
| `deviceId` | `string (UUID)` | Yes | Hub 3 device UUID |
| `companyID` | `string` | With an account | Company ID. Not needed when connected with an API key |

```json
{
  "action": "biz3IRRemote",
  "op": "subscribeIRData",
  "topic": "hub3/xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx/ir/learned/data",
  "deviceId": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
  "companyID": "xxxxxxxx"
}
```

**Response**

| Field | Type | Description |
| --- | --- | --- |
| `success` | `boolean` | Whether it succeeded |
| `code` | `number` | Error code; 406 is handled silently (empty data, e.g. key missing in code table) |
| `message` | `string` | Error message |

::: info Note
Data arrives as `subscribeIRDataRsp`.
:::

### subscribeIRDataRsp <Badge type="tip" text="Account / API key" /> {#biz3irremote-subscribeirdatarsp-server-push}

Pushed by the cloud: the Hub 3 learned IR data.

**Content**

| Field | Type | Description |
| --- | --- | --- |
| `success` | `boolean` | Whether it succeeded |
| `code` | `number` | Error code; 406 is handled silently (empty data, e.g. key missing in code table) |
| `message` | `string` | Error message |
| `data.data` | `string (hex)` | Learned IR data; the learn page creates a key from it (addIRCode); the match page treats length ≤50 as empty and keeps waiting, otherwise passes it to matchRemote |

### unsubscribeIRMode <Badge type="tip" text="Account / API key" /> {#biz3irremote-unsubscribeirmode}

Unsubscribe from IR mode notifications.

**Request**

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `action` | `string` | Yes | Always 'biz3IRRemote' |
| `op` | `string` | Yes | 'unsubscribeIRMode' |
| `deviceId` | `string (UUID)` | Yes | Hub 3 device UUID |
| `topic` | `string` | Yes | 'hub3/{deviceId}/ir/mode' |
| `companyID` | `string` | With an account | Company ID. Not needed when connected with an API key |

```json
{
  "action": "biz3IRRemote",
  "op": "unsubscribeIRMode",
  "deviceId": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
  "topic": "hub3/xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx/ir/mode",
  "companyID": "xxxxxxxx"
}
```

**Response**

| Field | Type | Description |
| --- | --- | --- |
| `success` | `boolean` | Whether it succeeded |
| `code` | `number` | Error code; 406 is handled silently (empty data, e.g. key missing in code table) |
| `message` | `string` | Error message |

### unsubscribeIRData <Badge type="tip" text="Account / API key" /> {#biz3irremote-unsubscribeirdata}

Unsubscribe from learned IR data.

**Request**

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `action` | `string` | Yes | Always 'biz3IRRemote' |
| `op` | `string` | Yes | 'unsubscribeIRData' |
| `deviceId` | `string (UUID)` | Yes | Hub 3 device UUID |
| `topic` | `string` | Yes | 'hub3/{deviceId}/ir/learned/data' |
| `companyID` | `string` | With an account | Company ID. Not needed when connected with an API key |

```json
{
  "action": "biz3IRRemote",
  "op": "unsubscribeIRData",
  "deviceId": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
  "topic": "hub3/xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx/ir/learned/data",
  "companyID": "xxxxxxxx"
}
```

**Response**

| Field | Type | Description |
| --- | --- | --- |
| `success` | `boolean` | Whether it succeeded |
| `code` | `number` | Error code; 406 is handled silently (empty data, e.g. key missing in code table) |
| `message` | `string` | Error message |

### matchRemote <Badge type="tip" text="Account / API key" /> {#biz3irremote-matchremote}

Match learned IR waveform data against the code library.

**Request**

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `action` | `string` | Yes | Always 'biz3IRRemote' |
| `op` | `string` | Yes | 'matchRemote' |
| `irData` | `string (hex)` | Yes | IR data received from subscribeIRDataRsp |
| `irWaveLength` | `number` | Yes | irData.length / 2 (byte count) |
| `irType` | `number` | Yes | parseInt(remote.type) |
| `brandName` | `string` | Yes | Remote model (brand) |
| `companyID` | `string` | With an account | Company ID. Not needed when connected with an API key |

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

**Response**

| Field | Type | Description |
| --- | --- | --- |
| `success` | `boolean` | Whether it succeeded |
| `code` | `number` | Error code; 406 is handled silently (empty data, e.g. key missing in code table) |
| `message` | `string` | Error message |
| `data.matches` | `array of {controlType: {model, alias, direction}, companyCode: number, bestMatchPercentage: number}` | Match results; companyCode becomes the remote code, bestMatchPercentage is shown as a percentage with 2 decimals |

### getIRCodes <Badge type="tip" text="Account / API key" /> {#biz3irremote-getircodes}

Get the key list of a self-learned remote.

**Request**

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `action` | `string` | Yes | Always 'biz3IRRemote' |
| `op` | `string` | Yes | 'getIRCodes' |
| `hub3DeviceId` | `string (UUID)` | Yes | Hub 3 device UUID |
| `remoteId` | `string (UUID)` | Yes | Remote UUID |
| `companyID` | `string` | With an account | Company ID. Not needed when connected with an API key |

```json
{
  "action": "biz3IRRemote",
  "op": "getIRCodes",
  "hub3DeviceId": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
  "remoteId": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
  "companyID": "xxxxxxxx"
}
```

**Response**

| Field | Type | Description |
| --- | --- | --- |
| `success` | `boolean` | Whether it succeeded |
| `code` | `number` | Error code; 406 is handled silently (empty data, e.g. key missing in code table) |
| `message` | `string` | Error message |
| `data` | `array of {keyUUID, name, uuid, ...}` | Key array; keyUUID key id, name, uuid owning remote UUID |

### addIRCode <Badge type="tip" text="Account / API key" /> {#biz3irremote-addircode}

Add a key (with learned IR data) to a self-learned remote.

**Request**

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `action` | `string` | Yes | Always 'biz3IRRemote' |
| `op` | `string` | Yes | 'addIRCode' |
| `irCode` | `object {keyUUID, name, uuid, deviceId, data}` | Yes | `keyUUID` is generated by the caller; `name` key name; `uuid` remote UUID; `deviceId` Hub 3 UUID; `data` learned IR data (hex) |
| `companyID` | `string` | With an account | Company ID. Not needed when connected with an API key |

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

**Response**

| Field | Type | Description |
| --- | --- | --- |
| `success` | `boolean` | Whether it succeeded |
| `code` | `number` | Error code; 406 is handled silently (empty data, e.g. key missing in code table) |
| `message` | `string` | Error message |

::: info Note
Afterwards, leave learn mode with `setIRMode`.
:::

### updateIRCode <Badge type="tip" text="Account / API key" /> {#biz3irremote-updateircode}

Rename a learned key.

**Request**

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `action` | `string` | Yes | Always 'biz3IRRemote' |
| `op` | `string` | Yes | 'updateIRCode' |
| `hub3DeviceId` | `string (UUID)` | Yes | Hub 3 device UUID |
| `remoteId` | `string (UUID)` | Yes | Remote UUID |
| `keyUUID` | `string (UUID)` | Yes | Key ID |
| `name` | `string` | Yes | New name (trimmed, non-empty) |
| `companyID` | `string` | With an account | Company ID. Not needed when connected with an API key |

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

**Response**

| Field | Type | Description |
| --- | --- | --- |
| `success` | `boolean` | Whether it succeeded |
| `code` | `number` | Error code; 406 is handled silently (empty data, e.g. key missing in code table) |
| `message` | `string` | Error message |

### deleteIRCode <Badge type="tip" text="Account / API key" /> {#biz3irremote-deleteircode}

Delete a learned key.

**Request**

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `action` | `string` | Yes | Always 'biz3IRRemote' |
| `op` | `string` | Yes | 'deleteIRCode' |
| `hub3DeviceId` | `string (UUID)` | Yes | Hub 3 device UUID |
| `remoteId` | `string (UUID)` | Yes | Remote UUID |
| `keyUUID` | `string (UUID)` | Yes | Key ID |
| `companyID` | `string` | With an account | Company ID. Not needed when connected with an API key |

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

**Response**

| Field | Type | Description |
| --- | --- | --- |
| `success` | `boolean` | Whether it succeeded |
| `code` | `number` | Error code; 406 is handled silently (empty data, e.g. key missing in code table) |
| `message` | `string` | Error message |

### addRemoteToMatter <Badge type="tip" text="Account / API key" /> {#biz3irremote-addremotetomatter}

Bridge an IR remote to Matter as an on/off device.

**Request**

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `action` | `string` | Yes | Always 'biz3IRRemote' |
| `op` | `string` | Yes | 'addRemoteToMatter' |
| `hub3DeviceId` | `string (UUID)` | Yes | Hub 3 device UUID |
| `irDeviceType` | `string \| number` | Yes | Remote type |
| `cmdOn` | `string (hex)` | Yes | Power-on command string (built from the best-covered power key for the code source) |
| `cmdOff` | `string (hex)` | Yes | Power-off command string |
| `irDeviceUUID` | `string (UUID)` | Yes | Remote UUID |
| `irDeviceName` | `string` | Yes | Remote alias |
| `companyID` | `string` | With an account | Company ID. Not needed when connected with an API key |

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

**Response**

| Field | Type | Description |
| --- | --- | --- |
| `success` | `boolean` | Whether it succeeded |
| `code` | `number` | Error code; 406 is handled silently (empty data, e.g. key missing in code table) |
| `message` | `string` | Error message |

## biz3Face3Qr {#biz3face3qr}

Face3 devices: list bound devices, wake them, and get credentials for watching video.

### command <Badge type="warning" text="Account only" /> {#biz3face3qr-command}

Send a command to a Face3 device, currently used to wake it.

**Request**

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `action` | `string` | Yes | Always 'biz3Face3Qr' |
| `op` | `string` | Yes | 'command' |
| `deviceId` | `string` | Yes | Device UUID |
| `cmd` | `string` | Yes | Command name. Currently only `face3Wake` (wake the device and start streaming video) |

```json
{
  "action": "biz3Face3Qr",
  "op": "command",
  "deviceId": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
  "cmd": "face3Wake"
}
```

**Response**

| Field | Type | Description |
| --- | --- | --- |
| `success` | `boolean` | Success flag |
| `code` | `any` | Result code |
| `message` | `string` | Failure reason string |
| `data.deviceId` | `string` | Device UUID, same as in the request |
| `message (failure)` | `string` | device_offline, not_bound, device_identity_rejected, device_not_signable |

::: info Note
Only people bound to the device can use this. The device normally sleeps, so success only means the command was delivered; the device then pushes `{deviceId, state, reason}` with op `streamState`. For example, `stopped` / `doorbell` means the doorbell call ended.
:::

### list <Badge type="warning" text="Account only" /> {#biz3face3qr-list}

List Face3 devices bound to the current user.

**Request**

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `action` | `string` | Yes | Always 'biz3Face3Qr' |
| `op` | `string` | Yes | 'list' |

```json
{
  "action": "biz3Face3Qr",
  "op": "list"
}
```

**Response**

| Field | Type | Description |
| --- | --- | --- |
| `success` | `boolean` | On failure the existing list is kept |
| `data.devices` | `array of {deviceUUID, deviceName, stateInfo, ...}` | Bound device array |

### live <Badge type="warning" text="Account only" /> {#biz3face3qr-live}

Get room credentials for multi-viewer / multi-party calls (LiveKit).

**Request**

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `action` | `string` | Yes | Always 'biz3Face3Qr' |
| `op` | `string` | Yes | 'live' |
| `deviceId` | `string` | Yes | Device UUID |

```json
{
  "action": "biz3Face3Qr",
  "op": "live",
  "deviceId": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx"
}
```

**Response**

| Field | Type | Description |
| --- | --- | --- |
| `success` | `boolean` | Success flag |
| `code` | `any` | Result code |
| `message` | `string` | Failure reason string |
| `data.deviceId` | `string` | Device UUID, same as in the request |
| `data.url` | `string` | LiveKit server URL |
| `data.token` | `string` | LiveKit access token; required for success |

::: info Note
Only people bound to the device can use this. If it fails, use `viewer` instead.
:::

### viewer <Badge type="warning" text="Account only" /> {#biz3face3qr-viewer}

Get temporary credentials for watching video directly (KVS WebRTC), valid for 15 minutes.

**Request**

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `action` | `string` | Yes | Always 'biz3Face3Qr' |
| `op` | `string` | Yes | 'viewer' |
| `deviceId` | `string` | Yes | Device UUID |

```json
{
  "action": "biz3Face3Qr",
  "op": "viewer",
  "deviceId": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx"
}
```

**Response**

| Field | Type | Description |
| --- | --- | --- |
| `success` | `boolean` | Success flag |
| `code` | `any` | Result code |
| `message` | `string` | Failure reason string |
| `data.deviceId` | `string` | Device UUID, same as in the request |
| `data.channelArn` | `string` | KVS signaling channel ARN |
| `data.region` | `string` | AWS region |
| `data.clientId` | `string` | Viewer clientId |
| `data.credentials` | `object {accessKeyId, secretAccessKey, sessionToken}` | Temporary credentials issued via AssumeRole |
| `data.iceServers` | `array` | ICE server list |
| `message (failure)` | `string` | `channel_not_ready` (the video channel is not ready; retry later), `not_bound`, `invalid_device_id`, `not_authenticated`, `device_offline`, `device_identity_rejected`, `device_not_signable` |

::: info Note
Only people bound to the device can use this. Wake the device with `command` first.
:::
