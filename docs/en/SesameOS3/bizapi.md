---
title: WebSocket API
---
# WebSocket API

The WebSocket API is the interface that the [Biz3 (biz.candyhouse.co)](https://biz.candyhouse.co/) management console uses to talk to the cloud: device management, device operations, members and permissions, access-control credentials (cards / passcodes), developer settings and more.

::: info Note
This document is compiled from the [Biz3 source code](https://github.com/CANDY-HOUSE/biz.candyhouse.co) (`src/api`, `src/websocket`). Fields reflect what the client actually sends and reads; the server may return more. The interface changes as Biz3 is updated.
:::

## Connection

| Item | Value |
| --- | --- |
| URL | `wss://websocket.candyhouse.co/public` |
| Protocol | WebSocket (JSON text messages) |

Pass the token as a query parameter when connecting:

```text
wss://websocket.candyhouse.co/public?token=<JWT>&lang=<language>
```

| Parameter | Description |
| --- | --- |
| `token` | Required. The signed-in user's Cognito ID Token (JWT), URL-encoded |
| `lang` | UI language such as `ja`, `en`, `zh-CN`, `zh-TW`; server messages are returned in this language |

## Authentication

Sign in with a CANDY HOUSE account through Amazon Cognito (user pool) and use the **ID Token (JWT)** as `token`. The JWT's `sub` is the account ID (`subUUID` in Biz). Refresh the token and reconnect when it expires.

## Connecting with an API key {#api-key}

A server program can connect without signing in, using the same API key as the [RESTful API](./webapi.md):

```text
wss://websocket.candyhouse.co/api?token=<API Key>&lang=<language>
```

Get the API key on the [Developer page](https://biz.candyhouse.co/biz/developer). Do not store the API key in an app.

The message format is the same as below. Every ID (organization, device, member, group) must belong to the organization that owns the API key.

### Billing

- Each message you send counts as 1 API call and shares the monthly quota with the RESTful API.
- Connecting, the heartbeat `biz3KeepAlive` and messages pushed by the server are not counted.
- Messages rejected with `INVALID_REQUEST`, `NOT_ALLOWED` or `FORBIDDEN` are not counted.

### Limits

- Up to 20 simultaneous connections per organization. Further connections are refused with HTTP 429; an invalid API key is refused with HTTP 403.
- A connection lasts at most 2 hours. Reconnect after it ends.
- After changing the API key, reconnect with the new one.

### Errors

A rejected message returns `{"action", "op", "requestId", "code", "success": false, "reason", "message"}`:

| `code` | `reason` | Meaning |
| --- | --- | --- |
| 400 | `INVALID_REQUEST` | The message is not JSON, or a required ID is missing |
| 403 | `NOT_ALLOWED` | This operation is not available with an API key |
| 403 | `FORBIDDEN` | An ID does not belong to the organization that owns the API key |
| 429 | `QUOTA_EXCEEDED` | The API calls this month have exceeded the quota |
| 502 | (empty string) | Internal cloud error; retry later |

### Available operations

| action | op |
| --- | --- |
| `biz3ManageDevice` | `getCompanyDevice`, `getDeviceStatus`, `add`, `del`, `updateName`, `updateRelayEnable`, `switchRecharge` |
| `biz3GetDeviceHistory` | `getHistory`, `getEnv`, `makeInvisible` |
| `biz3GetDeviceBatteryRecord` | `get`, `batch-get`, `makeInvisible` |
| `biz3GetDeviceEmployeeKeys` | `get`, `getLimited` |
| `biz3ManageEmployee` | `get` |
| `biz3ManageRole` | `get` |
| `biz3ManageEmployeeGroup` | All |
| `biz3ManageDeviceGroup` | All |
| `biz3ManageEmployeeDevice` | `get`, `add`, `del`, `group`, `updateGuestTag`, `generateQRToken` |
| `biz3ManageAccessCtlAuthData` | `getCards`, `getPasscodes`, `getCardsByStpDevice`, `postCards`, `postPasscodes`, `delCards`, `delPasscodes`, `clearCards`, `clearPasscodes` |
| `biz3IRRemote` | All |
| `biz3OperateIoT` | All |
| `biz3TriggerLocker` | All |
| `biz3InvokeWebAPIs` | All |

### Adding a Sesame to Hub 3

Send command 101 (add) or 103 (remove) with [`biz3OperateIoT`](./bizapi_control.md#biz3operateiot-cmd). The command is signed with the Hub 3's key-secret and verified by the Hub 3 itself, so the Hub 3 does not have to be registered in the organization first.

If the Hub 3 is not registered in the organization, the cloud can only confirm that the command was sent; the result from the Hub 3 is not returned. Read the Hub 3's state over Bluetooth to confirm that the Sesame was added.

## Message format

### Request

Every request is a single JSON message. `action` selects the API category, `op` selects the operation, and the remaining fields are parameters:

```json
{
  "action": "biz3ManageDevice",
  "op": "getDeviceStatus",
  "deviceUUID": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx"
}
```

### Response

The server replies with the same `action` (and `op`):

```json
{
  "action": "biz3ManageDevice",
  "op": "getDeviceStatus",
  "success": true,
  "data": {}
}
```

| Field | Description |
| --- | --- |
| `action` / `op` | Same as the request; used to match the request |
| `success` | Whether the request succeeded |
| `data` | Response data; see each API |
| `message` | Error message on failure, e.g. `Limit Exceeded` when the device limit is reached |
| `code` | Result code with the same meaning as an HTTP status; `200` is success (e.g. `406` from the IR remote APIs means no data). Not returned by every API |
| `reqContext` | Request parameters echoed back by the server (e.g. `name`, `deviceUUID` from the request); useful for matching a response to its request |

Some APIs (some operations of devices, device history, members and IR remotes) echo the `requestId` of the request, which you can use to match them. When it is not echoed, responses for the same `action` + `op` correspond to requests in the order they were sent.

### Server push

When data you have queried on a connection changes, the server pushes the new result on the same connection:

```json
{
  "action": "biz3Live",
  "request": "{\"action\":\"biz3ManageDevice\",\"op\":\"getDeviceStatus\",\"deviceUUID\":\"…\"}",
  "run": 1798432208000,
  "reply": {}
}
```

| Field | Description |
| --- | --- |
| `request` | The original request text you sent (string) |
| `run` | Query number of this request; it only increases. Discard the message if it is lower than one already received |
| `reply` | The new response, in the same format as a normal response to that request |

Not every API pushes updates. Ignore them if you do not need them.

## Heartbeat and reconnection

- Send a heartbeat `{"action": "biz3KeepAlive"}` every 5 minutes; the reply contains `connectionId`. If there is no reply within 3 seconds, treat the connection as dead and reconnect.
- A connection not established within 5 seconds is considered timed out. After a disconnect, reconnect with a 1–10 second backoff; after repeated failures, first check whether the token has expired.
- Messages to be sent while disconnected can be queued and sent after reconnecting; do not resend a previous account's messages after switching accounts.

## API list

| Category | action |
| --- | --- |
| [Devices and history](./bizapi_devices.md) | [`biz3ManageDevice`](./bizapi_devices.md#biz3managedevice), [`biz3GetDeviceHistory`](./bizapi_devices.md#biz3getdevicehistory), [`biz3GetDeviceBatteryRecord`](./bizapi_devices.md#biz3getdevicebatteryrecord), [`biz3GetDeviceEmployeeKeys`](./bizapi_devices.md#biz3getdeviceemployeekeys) |
| [Device operations](./bizapi_control.md) | [`biz3OperateIoT`](./bizapi_control.md#biz3operateiot), [`biz3TriggerLocker`](./bizapi_control.md#biz3triggerlocker), [`biz3InvokeWebAPIs`](./bizapi_control.md#biz3invokewebapis), [`biz3Schedule`](./bizapi_control.md#biz3schedule), [`biz3IRRemote`](./bizapi_control.md#biz3irremote), [`biz3Face3Qr`](./bizapi_control.md#biz3face3qr) |
| [Members and permissions](./bizapi_members.md) | [`biz3GetLoginUser`](./bizapi_members.md#biz3getloginuser), [`biz3ManageCompany`](./bizapi_members.md#biz3managecompany), [`biz3ManageEmployee`](./bizapi_members.md#biz3manageemployee), [`biz3ManageEmployeeGroup`](./bizapi_members.md#biz3manageemployeegroup), [`biz3ManageDeviceGroup`](./bizapi_members.md#biz3managedevicegroup), [`biz3ManageEmployeeDevice`](./bizapi_members.md#biz3manageemployeedevice), [`biz3ManageRole`](./bizapi_members.md#biz3managerole), [`biz3ManageAccessCtlAuthData`](./bizapi_members.md#biz3manageaccessctlauthdata)|
