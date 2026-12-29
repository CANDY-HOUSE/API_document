---
title: Devices and History
---
# Devices and History

See [WebSocket API](./bizapi.md) for how to connect and the message format. The examples are written for account connections; with an API key, [rewrite `action`](./bizapi.md#api-key-request). The [method list](./bizapi.md#methods) shows what every method does.

Labels after a method name: <Badge type="tip" text="Account / API key" /> works with both ways of connecting; <Badge type="warning" text="Account only" /> works only when connected with an account.

## biz3ManageDevice {#biz3managedevice}

Device management: list personal/company devices, add/remove devices, rename, relay enable, ordering, push-notification settings, rechargeable-battery switch, and single-device status.

### getUserDevice <Badge type="tip" text="Account / API key" /> {#biz3managedevice-getuserdevice}

Fetch all device keys personally held by the signed-in user. When connected with an API key, this gets the personal devices of the organization's owner; [conditions](./bizapi.md#personal-devices) apply.

**Request**

No additional parameters.

```json
{
  "action": "biz3ManageDevice",
  "op": "getUserDevice"
}
```

**Response**

| Field | Type | Description |
| --- | --- | --- |
| `op` | `string ("PubedUserDevice")` | Data arrives as pushed messages with op=PubedUserDevice (paged), not op=getUserDevice. |
| `data.totalPage` | `number (integer)` | Total number of pages. |
| `data.data.page` | `number (integer, 1-based)` | Current page number, starting at 1. |
| `data.data.list` | `array of device objects` | Devices on this page. |

::: info Note
Data arrives in pages. Use it only after collecting pages 1 to `totalPage`; fetch again if a page is missing or a `deviceUUID` is repeated.
:::

### getCompanyDevice <Badge type="tip" text="Account / API key" /> {#biz3managedevice-getcompanydevice}

Get all devices registered to the company. This connection then receives their status changes.

**Request**

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `companyID` | `string` | With an account | Company ID. Not needed when connected with an API key |

```json
{
  "action": "biz3ManageDevice",
  "op": "getCompanyDevice",
  "companyID": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx"
}
```

**Response**

| Field | Type | Description |
| --- | --- | --- |
| `op` | `string ("PubedCompanyDevice")` | Data arrives as pushed messages with op=PubedCompanyDevice (paged). |
| `data.totalPage` | `number (integer)` | Total number of pages. |
| `data.data.page` | `number (integer, 1-based)` | Current page number, starting at 1. |
| `data.data.list` | `array of device objects` | Devices on this page, including the status `stateInfo` and `orderKey` for ordering. |

::: info Note
Paging works as in `getUserDevice`. Status changes arrive as [`pubDeviceStateChange`](./bizapi_control.md#biz3triggerlocker-pubdevicestatechange-server-push). After reconnecting, call this again to keep receiving them.
:::

### add <Badge type="tip" text="Account / API key" /> {#biz3managedevice-add}

Register (or update) one or more device keys to the company.

**Request**

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `companyID` | `string` | With an account | Company ID. Not needed when connected with an API key |
| `items` | `array of objects` | Yes | Array of device-key objects. When parsed from a QR code: {secretKey (hex), keyIndex (hex), sesame2PublicKey (hex), keyLevel (number), deviceModel (string), deviceName (string), deviceUUID (string, upper-case)}; other callers pass device objects from getUserDevice/getCompanyDevice, or key objects returned by the native app. |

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

**Response**

| Field | Type | Description |
| --- | --- | --- |
| `success` | `boolean` | Whether it succeeded. |
| `message` | `string` | Failure message; "Limit Exceeded" means the plan's device limit was reached. |

::: info Note
- The caller must be an owner of the device.
- The number of devices is limited by the plan; beyond it `message` is `Limit Exceeded`.
- Calling it again for a registered device updates its information.
:::

### del <Badge type="tip" text="Account / API key" /> {#biz3managedevice-del}

Remove device keys from the company.

**Request**

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `companyID` | `string` | With an account | Company ID. Not needed when connected with an API key |
| `items` | `array of {deviceUUID: string, subUUID: string}` | Yes | Keys to remove; each item is the device UUID and the holder's subUUID. |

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

**Response**

| Field | Type | Description |
| --- | --- | --- |
| `success` | `boolean` | Whether it succeeded. |
| `message` | `string` | Failure message. |

::: info Note
This only removes the device from the company; it does not reset the device.
:::

### updateName <Badge type="tip" text="Account / API key" /> {#biz3managedevice-updatename}

Rename a device on the user's key.

**Request**

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `obj.subUUID` | `string` | Yes | Current user's subUUID. |
| `obj.deviceUUID` | `string` | Yes | Device UUID. |
| `obj.deviceName` | `string` | Yes | New name (non-empty). |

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

**Response**

| Field | Type | Description |
| --- | --- | --- |
| `success` | `boolean` | Whether it succeeded. |
| `reqContext.deviceUUID` | `string` | Device UUID, same as in the request. |
| `reqContext.deviceName` | `string` | New name, same as in the request. |

::: info Note
Parameters go inside `obj`, not at the top level.
:::

### updateRelayEnable <Badge type="tip" text="Account / API key" /> {#biz3managedevice-updaterelayenable}

Enable or disable each relay of a Hub 3 LTE.

**Request**

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `obj.deviceUUID` | `string` | Yes | Hub 3 device UUID. |
| `obj.enable1` | `number (0\|1)` | No | Relay channel 1 enable: 1=on, 0=off. |
| `obj.enable2` | `number (0\|1)` | No | Relay channel 2 enable: 1=on, 0=off. |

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

**Response**

| Field | Type | Description |
| --- | --- | --- |
| `success` | `boolean` | Whether it succeeded. |

::: info Note
Send only the relay you want to change. When reading, a missing `stateInfo.relayInfo.enableN` means enabled.
:::

### updateDeviceOrderKey <Badge type="warning" text="Account only" /> {#biz3managedevice-updatedeviceorderkey}

Change a device's position in the device list.

**Request**

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `obj.subUUID` | `string` | Yes | subUUID of the moved device key. |
| `obj.deviceUUID` | `string` | Yes | UUID of the moved device. |
| `obj.prevKey` | `string` | No | orderKey of the device now before it; absent when moved to the top. |
| `obj.nextKey` | `string` | No | orderKey of the device now after it; absent when moved to the end. |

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

**Response**

| Field | Type | Description |
| --- | --- | --- |
| `success` | `boolean` | Whether it succeeded. Fetch the device list again to get the new `orderKey`. |

::: info Note
`orderKey` is generated by the cloud; take it from the device list.
:::

### notifyList <Badge type="warning" text="Account only" /> {#biz3managedevice-notifylist}

Get whether push notifications are on for each device, for a phone's push token.

**Request**

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `companyID` | `string` | Yes | Company ID. |
| `pushToken` | `string` | Yes | Push token supplied by the native app. |

```json
{
  "action": "biz3ManageDevice",
  "op": "notifyList",
  "companyID": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
  "pushToken": "<push-token>"
}
```

**Response**

| Field | Type | Description |
| --- | --- | --- |
| `success` | `boolean` | Whether it succeeded. |
| `message` | `string` | Failure message. |
| `data[].deviceUUID` | `string` | Device UUID. |
| `data[].deviceName` | `string` | Device name. |
| `data[].enablePush` | `boolean` | Whether push is enabled for the device. |

### notifyManage <Badge type="warning" text="Account only" /> {#biz3managedevice-notifymanage}

Turn push notifications for a device on or off, for a phone's push token.

**Request**

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `companyID` | `string` | Yes | Company ID. |
| `pushToken` | `string` | Yes | Push token. |
| `deviceUUID` | `string` | Yes | Device UUID. |
| `enablePush` | `boolean` | Yes | true=enable push, false=disable. |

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

**Response**

| Field | Type | Description |
| --- | --- | --- |
| `success` | `boolean` | Whether it succeeded. |
| `message` | `string` | Failure message. |

### switchRecharge <Badge type="tip" text="Account / API key" /> {#biz3managedevice-switchrecharge}

Set whether the device uses a rechargeable battery (affects battery level calculation).

**Request**

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `deviceUUID` | `string` | Yes | Device UUID. |
| `isRechargeBattery` | `number (0\|1)` | Yes | 1=rechargeable battery, 0=regular battery. |

```json
{
  "action": "biz3ManageDevice",
  "op": "switchRecharge",
  "deviceUUID": "XXXXXXXX-XXXX-XXXX-XXXX-XXXXXXXXXXXX",
  "isRechargeBattery": 1
}
```

**Response**

| Field | Type | Description |
| --- | --- | --- |
| `success` | `boolean` | Whether it succeeded. |

::: info Note
The current setting is in the device's `stateInfo.isRechargeBattery`.
:::

### getDeviceStatus <Badge type="tip" text="Account / API key" /> {#biz3managedevice-getdevicestatus}

Get one device's details and current status.

**Request**

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `deviceUUID` | `string` | Yes | Device UUID. |

```json
{
  "action": "biz3ManageDevice",
  "op": "getDeviceStatus",
  "deviceUUID": "XXXXXXXX-XXXX-XXXX-XXXX-XXXXXXXXXXXX"
}
```

**Response**

| Field | Type | Description |
| --- | --- | --- |
| `data` | `array of device objects` | An array; `data[0]` is the device detail. An empty array means no data. |

::: info Note
For a Hub 3 or WiFi module, this connection also receives status changes of that device and the Sesames connected to it ([`pubDeviceStateChange`](./bizapi_control.md#biz3triggerlocker-pubdevicestatechange-server-push)). Fetching a lock does not do this; use `getCompanyDevice` if you need it.
:::

## biz3GetDeviceHistory {#biz3getdevicehistory}

Device operation history: paged history retrieval, environment snapshot of a record, and hiding a record.

### getHistory <Badge type="tip" text="Account / API key" /> {#biz3getdevicehistory-gethistory}

Fetch paged operation history for one or more devices.

**Request**

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `companyID` | `string` | With an account | Company ID. Not needed when connected with an API key |
| `list` | `array of objects` | Yes | Query targets. Single-device: [{deviceUUID: string, lastKey: number\|null}]; all-devices: each item is {deviceId: string, lastKey: number\|null} (note the key name deviceId). lastKey is the timestamp of the last record of the previous page, null for the first page. |
| `pageSize` | `number \| null` | No | Page size; null by default (server default), 100 when exporting CSV/Excel. |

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

**Response**

| Field | Type | Description |
| --- | --- | --- |
| `data` | `array of history records (single-device form)` | For single-device queries, an array of history records; empty means no more. |
| `data[].device_id` | `string` | Device UUID. |
| `data[].timestamp` | `number` | Record time in milliseconds. Also used as the next page's `lastKey`. |
| `data[].type` | `number` | History event type, such as unlock or lock. |
| `data[].history_tag` | `string (base64) \| object of byte values` | Name of the operator or key: Base64-encoded UTF-8 text (may also be an object of bytes). Absent for manual operation. |
| `data[].record_id` | `number \| string` | Record ID (used as a list key). |
| `data[].via` | `unknown` | Operation method (referenced only as a CSV export column). |
| `data[].botHistoryMode` | `string ('script'\|'widget'\|'manual')` | Bot2/Bot3 history trigger mode: script, widget click, manual click. |
| `data[].botAlias` | `string` | Bot script alias (shown when botHistoryMode=script). |
| `data[].botViaType` | `unknown` | Bot trigger-via type, passed to the display component. |
| `data.items` | `array of history records (multi-device form)` | Merged history records for all-devices queries (same fields as above). |
| `data.deviceLastKeys` | `object {deviceUUID: lastKey}` | Per-device next-page lastKey, fed back into list on the next request. |
| `data.hasMore` | `boolean` | Whether more records exist. |

::: info Note
The key name in the first item of `list` decides the response form:

- `deviceUUID`: only this device is queried and `data` is an array.
- `deviceId`: several devices are merged and `data` is `{items, deviceLastKeys, hasMore}`.
:::

### getEnv <Badge type="tip" text="Account / API key" /> {#biz3getdevicehistory-getenv}

Get the environment data captured with a history record.

**Request**

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `deviceUUID` | `string` | Yes | Device UUID (from the record's device_id). |
| `timestamp` | `number` | Yes | The history record's timestamp. |

```json
{
  "action": "biz3GetDeviceHistory",
  "op": "getEnv",
  "deviceUUID": "XXXXXXXX-XXXX-XXXX-XXXX-XXXXXXXXXXXX",
  "timestamp": 1700000000000
}
```

**Response**

| Field | Type | Description |
| --- | --- | --- |
| `data` | `array of single-key objects [{key: value}, ...] \| JSON string` | Environment snapshot: an array of single-key objects, each key a metric name and value a number/string/array; may also be a JSON string. Treated as {} (no data) when missing. |

### makeInvisible <Badge type="tip" text="Account / API key" /> {#biz3getdevicehistory-makeinvisible}

Hide a history record so that it no longer appears in results.

**Request**

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `deviceUUID` | `string` | Yes | Device UUID (from the record's device_id). |
| `timestamp` | `number` | Yes | timestamp of the record to hide. |

```json
{
  "action": "biz3GetDeviceHistory",
  "op": "makeInvisible",
  "deviceUUID": "XXXXXXXX-XXXX-XXXX-XXXX-XXXXXXXXXXXX",
  "timestamp": 1700000000000
}
```

**Response**

| Field | Type | Description |
| --- | --- | --- |
| `success` | `boolean` | Whether it succeeded. |

## biz3GetDeviceBatteryRecord {#biz3getdevicebatteryrecord}

Device battery voltage records: paged retrieval and hiding a record.

### get <Badge type="tip" text="Account / API key" /> {#biz3getdevicebatteryrecord-get}

Get a device's latest battery voltage and level.

**Request**

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `deviceUUID` | `string` | Yes | Device UUID. |

```json
{
  "action": "biz3GetDeviceBatteryRecord",
  "op": "get",
  "deviceUUID": "XXXXXXXX-XXXX-XXXX-XXXX-XXXXXXXXXXXX"
}
```

**Response**

| Field | Type | Description |
| --- | --- | --- |
| `data.batteryPercentage` | `number` | Battery level in percent. Omitted when there is no battery record. |
| `data.batteryVoltage` | `number` | Battery voltage in V. Omitted when there is no battery record. |
| `data.isRechargeBattery` | `boolean \| number` | Whether a rechargeable battery is used. |

### batch-get <Badge type="tip" text="Account / API key" /> {#biz3getdevicebatteryrecord-batch-get}

Get a device's battery voltage and level records, page by page.

**Request**

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `deviceUUID` | `string` | Yes | Device UUID. |
| `lastEvaluatedKey` | `any \| null` | No | Pagination cursor: pass back the previous response's data.lastEvaluatedKey unchanged; null for the first page. |
| `pageSize` | `number` | Yes | Page size: 50 in the app, 100 on the web. |

```json
{
  "action": "biz3GetDeviceBatteryRecord",
  "op": "batch-get",
  "deviceUUID": "XXXXXXXX-XXXX-XXXX-XXXX-XXXXXXXXXXXX",
  "lastEvaluatedKey": null,
  "pageSize": 100
}
```

**Response**

| Field | Type | Description |
| --- | --- | --- |
| `data.records` | `array of objects` | Battery records (treated as empty when missing). |
| `data.records[].ts` | `number` | Record time, Unix seconds. |
| `data.records[].light` | `number` | Light-load voltage in mV. |
| `data.records[].heavy` | `number` | Heavy-load voltage in mV; -1 means not available. |
| `data.records[].lightPercentage` | `number` | Battery percentage corresponding to the light-load voltage. |
| `data.records[].heavyPercentage` | `number` | Battery percentage corresponding to the heavy-load voltage. |
| `data.lastEvaluatedKey` | `any \| null` | Next-page cursor; empty means no more data. |

::: info Note
Later pages hold older records. WiFi modules have no battery records.
:::

### makeInvisible <Badge type="tip" text="Account / API key" /> {#biz3getdevicebatteryrecord-makeinvisible}

Hide a battery record so that it no longer appears in results.

**Request**

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `deviceUUID` | `string` | Yes | Device UUID. |
| `timestamp_second` | `number` | Yes | ts of the record to hide (Unix seconds). |

```json
{
  "action": "biz3GetDeviceBatteryRecord",
  "op": "makeInvisible",
  "deviceUUID": "XXXXXXXX-XXXX-XXXX-XXXX-XXXXXXXXXXXX",
  "timestamp_second": 1700000000
}
```

**Response**

| Field | Type | Description |
| --- | --- | --- |
| `success` | `boolean` | Whether it succeeded. |
| `data.timestamp_second` | `number` | Time of the hidden record, same as in the request. |

## biz3GetDeviceEmployeeKeys {#biz3getdeviceemployeekeys}

Get all key holders (employees and guest keys) of a device.

### get <Badge type="tip" text="Account / API key" /> {#biz3getdeviceemployeekeys-get}

Get everyone who holds a key to the device, including guest keys.

**Request**

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `companyID` | `string` | With an account | Company ID. Not needed when connected with an API key |
| `deviceUUID` | `string` | Yes | Device UUID. |
| `limit` | `number (0) \| undefined` | No | 0 or omitted selects op=get (manage mode sends 0; other refreshes omit it). |

```json
{
  "action": "biz3GetDeviceEmployeeKeys",
  "op": "get",
  "companyID": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
  "deviceUUID": "XXXXXXXX-XXXX-XXXX-XXXX-XXXXXXXXXXXX",
  "limit": 0
}
```

**Response**

| Field | Type | Description |
| --- | --- | --- |
| `data` | `array of objects` | List of key holders. |
| `data[].subUUID` | `string` | Holder's subUUID (a guest key entry itself may lack it). |
| `data[].keyLevel` | `number` | 0=owner, 1=manager, 2=guest. |
| `data[].startAt` | `number` | Validity start for guest keys (keyLevel=2), Unix seconds. |
| `data[].endAt` | `number` | Validity end for guest keys, Unix seconds; if startAt/endAt are absent it is shown as always valid. |
| `data[].employeeName` | `string` | User name. For guest keys it may look like a timestamp. |
| `data[].employeeEmail` | `string` | User email (optional). |
| `data[].guestKeyId` | `string` | Guest key ID; non-empty means the entry is a guest key. |
| `data[].secretKey` | `string` | If it equals a guest key's `guestKeyId`, this person got access through that guest key. |
| `hasMore` | `boolean` | Top-level: whether more holders exist beyond those returned. |

### getLimited <Badge type="tip" text="Account / API key" /> {#biz3getdeviceemployeekeys-getlimited}

Get only the first N key holders.

**Request**

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `companyID` | `string` | With an account | Company ID. Not needed when connected with an API key |
| `deviceUUID` | `string` | Yes | Device UUID. |
| `limit` | `number (>0)` | Yes | Maximum number to return. |

```json
{
  "action": "biz3GetDeviceEmployeeKeys",
  "op": "getLimited",
  "companyID": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
  "deviceUUID": "XXXXXXXX-XXXX-XXXX-XXXX-XXXXXXXXXXXX",
  "limit": 5
}
```

**Response**

| Field | Type | Description |
| --- | --- | --- |
| `data` | `array of objects` | Key holders; same fields as op=get. |
| `hasMore` | `boolean` | `true` when there are more holders. Same level as `data`. |
