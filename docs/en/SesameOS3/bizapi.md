---
title: WebSocket API
---
# WebSocket API

Manage and operate SESAME devices over one long-lived connection: send a JSON message to call a method, and the cloud pushes a message when a device's status changes. The [Biz website](https://biz.candyhouse.co/) uses the same interface.

How to use it:

1. [Choose how to connect](#choose): sign in with an account, or use an API key.
2. Send and receive messages in the [message format](#messages). With an API key, requests are [written differently](#api-key-request).
3. Find the method you need in the [method list](#methods).

## Choose how to connect {#choose}

| | Option 1: account | Option 2: API key |
| --- | --- | --- |
| Best for | Programs whose users sign in with their own CANDY HOUSE account | Server programs; users do not sign in |
| Address | Ends with `/public` | Ends with `/api` |
| Value of `token` | The ID token (JWT) obtained by signing in | The API key |
| Data you can use | Data the account has permission for | Data of the organization the API key belongs to and, under certain conditions, [the owner's personal devices](#personal-devices) |
| Methods you can use | All | Those marked ✅ under "API key" in the [method list](#methods) |
| Cost | Not counted as API calls | 1 call per message, sharing the monthly quota with the [RESTful API](./webapi.md) |

The two kinds of `token` are not interchangeable.

## Option 1: connect with an account {#account}

1. Sign in with a CANDY HOUSE account through Amazon Cognito to get an ID token (JWT).
2. Connect with it:

```text
wss://websocket.candyhouse.co/public?token=<ID token>&lang=<language>
```

- `token` must be URL-encoded. The `sub` of the JWT is the account ID, called `subUUID` in the methods.
- `lang` can be `ja`, `en`, `zh-CN` or `zh-TW`. Messages from the cloud use this language.
- When the ID token expires, refresh it and reconnect.
- Calling the RESTful API with `biz3InvokeWebAPIs` still counts as API calls.

## Option 2: connect with an API key {#api-key}

1. Get the API key on the [developer page](https://biz.candyhouse.co/biz/developer) of Biz. It is the same key as for the RESTful API.
2. Connect from your server:

```text
wss://websocket.candyhouse.co/api?token=<API key>&lang=<language>
```

```js
// Node.js 22 or later, no extra library needed
const url = `wss://websocket.candyhouse.co/api?token=${encodeURIComponent(process.env.SESAME_API_KEY)}&lang=en`;
const ws = new WebSocket(url);

ws.onopen = () => {
  // Get one device's status
  ws.send(JSON.stringify({ action: "api", target: "biz3ManageDevice", op: "getDeviceStatus", deviceUUID: "XXXXXXXX-XXXX-XXXX-XXXX-XXXXXXXXXXXX" }));
  // Send a heartbeat every 5 minutes to keep the connection open
  setInterval(() => ws.send(JSON.stringify({ action: "biz3KeepAlive" })), 5 * 60 * 1000);
};

// Both responses and pushes arrive here
ws.onmessage = ({ data }) => console.log(JSON.parse(data));
```

::: warning
Do not store the API key in an app. Connect from your own server.
:::

### What you can do {#api-key-usage}

| Goal | Method |
| --- | --- |
| Get the device list and receive status changes | [`getCompanyDevice`](./bizapi_devices.md#biz3managedevice-getcompanydevice) |
| Get the list of the owner's personal devices ([conditions apply](#personal-devices)) | [`getUserDevice`](./bizapi_devices.md#biz3managedevice-getuserdevice) |
| Get the status of one device | [`getDeviceStatus`](./bizapi_devices.md#biz3managedevice-getdevicestatus) |
| Unlock or lock | [`biz3TriggerLocker`](./bizapi_control.md#biz3triggerlocker-request); the `secretKey` it needs is in the device list |
| Get the operation history | [`getHistory`](./bizapi_devices.md#biz3getdevicehistory-gethistory) |
| Manage cards and passcodes | [`biz3ManageAccessCtlAuthData`](./bizapi_members.md#biz3manageaccessctlauthdata) |
| Share a key with a member | [`add` of `biz3ManageEmployeeDevice`](./bizapi_members.md#biz3manageemployeedevice-add) |
| Add a Sesame to a Hub 3 | [Steps](#add-to-hub3) |

For everything else, see the methods marked ✅ in the [method list](#methods).

### The owner's personal devices {#personal-devices}

Devices the owner holds personally and has not registered to the organization can be used only when no one else can see this API key. In Biz, that means no one other than the owner:

- is a manager; or
- has a role that allows the developer page.

| | Conditions met | Conditions not met |
| --- | --- | --- |
| The personal device list, `getUserDevice` | Available | Returns `FORBIDDEN` |
| Methods that need only a device UUID, such as getting the status or history and managing cards | Also work with personal devices | Work only with devices registered to the organization |
| Methods that need `companyID` or `cid`, such as device groups | Work only with devices registered to the organization | Work only with devices registered to the organization |

When data about a personal device changes, the new result does not arrive as `biz3Live`; fetch it again.

To use a device regardless of these conditions, register it to the organization: in Biz, switch to the organization, open the "Doors" or "Access readers" page, choose "+" → "Personally registered devices", and select the device.

::: warning
- Anyone you give the API key to may be able to operate all of your personal devices.
- People who could see the API key may still have a copy after they leave or their role changes. Change the API key.
:::

### Data you can use

Every company, device, member and group in a message must belong to the organization of the API key; otherwise `FORBIDDEN` is returned. The following differ:

- `biz3TriggerLocker`, and the commands that add a Sesame to or remove it from a Hub 3: the device verifies the signature with its own key, so it does not need to be registered in the organization.
- [The owner's personal devices](#personal-devices): can be used when the conditions are met.
- `biz3InvokeWebAPIs`: same rules as the RESTful API.
- `get`, `add` and `del` of `biz3ManageEmployeeDevice`: the organization owner's own keys cannot be used.

Leave out `companyID` and `cid`: the cloud fills in the API key's organization. See [Common IDs](#ids) for where to get the other IDs.

### Billing and limits

| Item | Details |
| --- | --- |
| Counted as 1 call | Each message you send |
| Not counted | Connecting, heartbeats, pushes from the cloud, and messages rejected with `INVALID_REQUEST`, `NOT_ALLOWED` or `FORBIDDEN` |
| Simultaneous connections | Up to 20 per organization; beyond that the connection is refused (HTTP 429) |
| Invalid API key | The connection is refused (HTTP 403) |
| After changing the API key | The old key no longer works; reconnect with the new one |

### Errors

When a message is rejected, `success` is `false` and `reason` tells you why:

| `code` | `reason` | Meaning |
| --- | --- | --- |
| 400 | `INVALID_REQUEST` | A required ID is missing, or the format is wrong |
| 403 | `NOT_ALLOWED` | This method cannot be called with an API key, or `target` is missing |
| 403 | `FORBIDDEN` | An ID does not belong to the organization of the API key, or the conditions for using [personal devices](#personal-devices) are not met |
| 429 | `QUOTA_EXCEEDED` | This month's calls exceed the quota |
| 502 | (empty string) | Internal cloud error; try again later |

### Add a Sesame to a Hub 3 {#add-to-hub3}

1. Have the UUID and secret key of both the Hub 3 and the Sesame ready. Neither needs to be registered in the organization.
2. Send command 101 (add) with [`biz3OperateIoT`](./bizapi_control.md#biz3operateiot-cmd). To remove, use 103.
3. Check the result. If the Hub 3 is not registered in the organization, the cloud can only tell you that the command was sent. Read the Hub 3's status over Bluetooth to confirm that the Sesame was added.

## Message format {#messages}

### Request

`action` selects the interface and `op` the method; the rest are parameters:

```json
{
  "action": "biz3ManageDevice",
  "op": "getDeviceStatus",
  "deviceUUID": "XXXXXXXX-XXXX-XXXX-XXXX-XXXXXXXXXXXX"
}
```

#### When connected with an API key {#api-key-request}

Always set `action` to `api` and put the original `action` in `target`. The other parameters stay the same:

```json
{
  "action": "api",
  "target": "biz3ManageDevice",
  "op": "getDeviceStatus",
  "deviceUUID": "XXXXXXXX-XXXX-XXXX-XXXX-XXXXXXXXXXXX"
}
```

All examples in these documents are written for account connections. With an API key, rewrite them as shown above. Only the heartbeat `biz3KeepAlive` stays as it is. If you send the original form, it is not handled as an API key request and you cannot get the data.

### Response

The cloud returns the result with the same `action` and `op`:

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

| Field | Description |
| --- | --- |
| `action` / `op` | Same as the request. With an API key, `action` is the `target` of the request |
| `success` | Whether it succeeded |
| `code` | Result code with the meaning of an HTTP status code; `200` is success. Some methods omit it |
| `message` | Error message on failure |
| `data` | Returned data; see each method |
| `reqContext` | The request's parameters, returned as is. Some methods omit it |
| `requestId` | If the request has a `requestId`, it is returned as is, so you can match them. Some methods omit it; then responses with the same `action` + `op` follow the order of sending |

Lists such as devices, members and cards can be long, so they arrive page by page with a different `op`. For example, the data of `getCompanyDevice` arrives as `PubedCompanyDevice`. Each method's description says so.

### Common IDs {#ids}

| ID | Meaning | Where to get it |
| --- | --- | --- |
| `companyID` (`cid` in the group methods) | ID of the company. "Company", "space" and "organization" mean the same thing in this document | Not needed when connected with an API key. With an account, call [`get` of `biz3ManageCompany`](./bizapi_members.md#biz3managecompany-get) |
| `deviceUUID` (`deviceId` or `device_id` in some methods) | UUID of the device | [`getCompanyDevice`](./bizapi_devices.md#biz3managedevice-getcompanydevice) |
| `subUUID` | ID of the user | [`get` of `biz3ManageEmployee`](./bizapi_members.md#biz3manageemployee-get) |
| `gid` | ID of the user group or device group | `getGroups` of each group type |

### Pushes from the cloud

There are two kinds. Ignore them if you do not need them.

**Something changed**: for example, [`pubDeviceStateChange`](./bizapi_control.md#biz3triggerlocker-pubdevicestatechange-server-push) arrives when a lock's status changes. To receive lock status changes, first call [`getCompanyDevice`](./bizapi_devices.md#biz3managedevice-getcompanydevice) once. All pushes are in the [method list](#push).

**Data you fetched was updated**: the new result arrives as `biz3Live`, so you do not need to fetch it again. Not every method supports this.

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
| `request` | The request you sent (a string). With an API key, it is in the form before rewriting |
| `run` | Fetch number, which only increases. Discard the message if it is smaller than one you already received |
| `reply` | The new response, in the same format as the normal response to that request |

### Keep the connection open

- **Heartbeat**: send `{"action": "biz3KeepAlive"}` every 5 minutes. If there is no reply within 3 seconds, treat the connection as lost and reconnect.
- **Maximum duration**: a connection is closed after at most 2 hours. Reconnect.
- **Reconnecting**: increase the interval gradually from 1 to 10 seconds. If it keeps failing, first check that `token` is valid.
- **Resuming pushes**: after reconnecting, fetch the data once more to keep receiving pushes.

## Method list {#methods}

With option 1 (account) you can use every method. With option 2 (API key) you can use only those marked ✅ under **API key**. Click a method to see its parameters and return values.

### Devices `biz3ManageDevice` {#m-biz3managedevice}

| Method (`op`) | What it does | API key |
| --- | --- | :---: |
| [`getUserDevice`](./bizapi_devices.md#biz3managedevice-getuserdevice) | Fetch all device keys personally held by the signed-in user. With an API key, those of the organization's owner ([conditions apply](#personal-devices)) | ✅ |
| [`getCompanyDevice`](./bizapi_devices.md#biz3managedevice-getcompanydevice) | Get all devices registered to the company. This connection then receives their status changes | ✅ |
| [`add`](./bizapi_devices.md#biz3managedevice-add) | Register (or update) one or more device keys to the company | ✅ |
| [`del`](./bizapi_devices.md#biz3managedevice-del) | Remove device keys from the company | ✅ |
| [`updateName`](./bizapi_devices.md#biz3managedevice-updatename) | Rename a device on the user's key | ✅ |
| [`updateRelayEnable`](./bizapi_devices.md#biz3managedevice-updaterelayenable) | Enable or disable each relay of a Hub 3 LTE | ✅ |
| [`updateDeviceOrderKey`](./bizapi_devices.md#biz3managedevice-updatedeviceorderkey) | Change a device's position in the device list | — |
| [`notifyList`](./bizapi_devices.md#biz3managedevice-notifylist) | Get whether push notifications are on for each device, for a phone's push token | — |
| [`notifyManage`](./bizapi_devices.md#biz3managedevice-notifymanage) | Turn push notifications for a device on or off, for a phone's push token | — |
| [`switchRecharge`](./bizapi_devices.md#biz3managedevice-switchrecharge) | Set whether the device uses a rechargeable battery (affects battery level calculation) | ✅ |
| [`getDeviceStatus`](./bizapi_devices.md#biz3managedevice-getdevicestatus) | Get one device's details and current status | ✅ |

### Operation history `biz3GetDeviceHistory` {#m-biz3getdevicehistory}

| Method (`op`) | What it does | API key |
| --- | --- | :---: |
| [`getHistory`](./bizapi_devices.md#biz3getdevicehistory-gethistory) | Fetch paged operation history for one or more devices | ✅ |
| [`getEnv`](./bizapi_devices.md#biz3getdevicehistory-getenv) | Get the environment data captured with a history record | ✅ |
| [`makeInvisible`](./bizapi_devices.md#biz3getdevicehistory-makeinvisible) | Hide a history record so that it no longer appears in results | ✅ |

### Battery `biz3GetDeviceBatteryRecord` {#m-biz3getdevicebatteryrecord}

| Method (`op`) | What it does | API key |
| --- | --- | :---: |
| [`get`](./bizapi_devices.md#biz3getdevicebatteryrecord-get) | Get a device's latest battery voltage and level | ✅ |
| [`batch-get`](./bizapi_devices.md#biz3getdevicebatteryrecord-batch-get) | Get a device's battery voltage and level records, page by page | ✅ |
| [`makeInvisible`](./bizapi_devices.md#biz3getdevicebatteryrecord-makeinvisible) | Hide a battery record so that it no longer appears in results | ✅ |

### Key holders of a device `biz3GetDeviceEmployeeKeys` {#m-biz3getdeviceemployeekeys}

| Method (`op`) | What it does | API key |
| --- | --- | :---: |
| [`get`](./bizapi_devices.md#biz3getdeviceemployeekeys-get) | Get everyone who holds a key to the device, including guest keys | ✅ |
| [`getLimited`](./bizapi_devices.md#biz3getdeviceemployeekeys-getlimited) | Get only the first N key holders | ✅ |

### Unlock / lock `biz3TriggerLocker` {#m-biz3triggerlocker}

| Method (`op`) | What it does | API key |
| --- | --- | :---: |
| [(no `op`)](./bizapi_control.md#biz3triggerlocker-request) | Unlock, lock or toggle a device, or run a Bot action. `cmd` selects the action | ✅ |

### Hub 3 and auth-device commands `biz3OperateIoT` {#m-biz3operateiot}

| Method (`op`) | What it does | API key |
| --- | --- | :---: |
| [`cmd`](./bizapi_control.md#biz3operateiot-cmd) | Send a command to a Hub 3: add / remove a Sesame, update firmware, LED brightness, relay, Matter pairing, clear WiFi | ✅ |
| [Command code, e.g. `109`](./bizapi_control.md#biz3operateiot-cmdcode-number-touch-pro) | Send card or passcode commands to an auth device such as Sesame Touch. `op` is the command code itself | ✅ |

### Call the RESTful API `biz3InvokeWebAPIs` {#m-biz3invokewebapis}

| Method (`op`) | What it does | API key |
| --- | --- | :---: |
| [`webapi_ssm_shadow_get`](./bizapi_control.md#biz3invokewebapis-webapi-ssm-shadow-get) | Get a device's current status. Same result as the RESTful API | ✅ |
| [`webapi_history_get`](./bizapi_control.md#biz3invokewebapis-webapi-history-get) | Get a device's operation history, page by page. Same result as the RESTful API | ✅ |
| [`webapi_cmd_send`](./bizapi_control.md#biz3invokewebapis-webapi-cmd-send) | Unlock, lock or toggle a device, or run a Bot action. Same result as the RESTful API | ✅ |

### IR remotes `biz3IRRemote` {#m-biz3irremote}

| Method (`op`) | What it does | API key |
| --- | --- | :---: |
| [`getRemoteList`](./bizapi_control.md#biz3irremote-getremotelist) | Get the paginated remote model list for an IR type | ✅ |
| [`getRemoteListVersion`](./bizapi_control.md#biz3irremote-getremotelistversion) | Get the data version of the remote model list, to check whether a local cache is out of date | ✅ |
| [`searchRemoteList`](./bizapi_control.md#biz3irremote-searchremotelist) | Search remote models of an IR type by keyword | ✅ |
| [`sendIR`](./bizapi_control.md#biz3irremote-sendir) | Make the Hub 3 emit an IR code | ✅ |
| [`updateRemoteState`](./bizapi_control.md#biz3irremote-updateremotestate) | Save the remote's last sent state (command string) | ✅ |
| [`addIRRemote`](./bizapi_control.md#biz3irremote-addirremote) | Save a remote to a Hub 3 | ✅ |
| [`deleteIRRemote`](./bizapi_control.md#biz3irremote-deleteirremote) | Delete a remote from a Hub 3 | ✅ |
| [`duplicateIRRemote`](./bizapi_control.md#biz3irremote-duplicateirremote) | Duplicate a remote (server generates a new UUID; self-learned remotes also copy keys and IR data) | ✅ |
| [`updateRemoteAlias`](./bizapi_control.md#biz3irremote-updateremotealias) | Rename a remote | ✅ |
| [`setRemoteKeyOrder`](./bizapi_control.md#biz3irremote-setremotekeyorder) | Save the remote's key order | ✅ |
| [`getRemoteKeyOrder`](./bizapi_control.md#biz3irremote-getremotekeyorder) | Get the remote's key order | ✅ |
| [`getIRMode`](./bizapi_control.md#biz3irremote-getirmode) | Get the Hub 3's current IR mode | ✅ |
| [`setIRMode`](./bizapi_control.md#biz3irremote-setirmode) | Set the Hub 3's IR mode (learn/control) | ✅ |
| [`subscribeIRMode`](./bizapi_control.md#biz3irremote-subscribeirmode) | Subscribe to the Hub 3's IR mode change notifications | ✅ |
| [`subscribeIRData`](./bizapi_control.md#biz3irremote-subscribeirdata) | Subscribe to IR data learned by the Hub 3 | ✅ |
| [`unsubscribeIRMode`](./bizapi_control.md#biz3irremote-unsubscribeirmode) | Unsubscribe from IR mode notifications | ✅ |
| [`unsubscribeIRData`](./bizapi_control.md#biz3irremote-unsubscribeirdata) | Unsubscribe from learned IR data | ✅ |
| [`matchRemote`](./bizapi_control.md#biz3irremote-matchremote) | Match learned IR waveform data against the code library | ✅ |
| [`getIRCodes`](./bizapi_control.md#biz3irremote-getircodes) | Get the key list of a self-learned remote | ✅ |
| [`addIRCode`](./bizapi_control.md#biz3irremote-addircode) | Add a key (with learned IR data) to a self-learned remote | ✅ |
| [`updateIRCode`](./bizapi_control.md#biz3irremote-updateircode) | Rename a learned key | ✅ |
| [`deleteIRCode`](./bizapi_control.md#biz3irremote-deleteircode) | Delete a learned key | ✅ |
| [`addRemoteToMatter`](./bizapi_control.md#biz3irremote-addremotetomatter) | Bridge an IR remote to Matter as an on/off device | ✅ |

### Scheduled operations `biz3Schedule` {#m-biz3schedule}

| Method (`op`) | What it does | API key |
| --- | --- | :---: |
| [`getScheduleList`](./bizapi_control.md#biz3schedule-getschedulelist) | Get the current user's schedule list | — |
| [`cancelSchedule`](./bizapi_control.md#biz3schedule-cancelschedule) | Cancel one scheduled task | — |

### Face3 `biz3Face3Qr` {#m-biz3face3qr}

| Method (`op`) | What it does | API key |
| --- | --- | :---: |
| [`command`](./bizapi_control.md#biz3face3qr-command) | Send a command to a Face3 device, currently used to wake it | — |
| [`list`](./bizapi_control.md#biz3face3qr-list) | List Face3 devices bound to the current user | — |
| [`live`](./bizapi_control.md#biz3face3qr-live) | Get room credentials for multi-viewer / multi-party calls (LiveKit) | — |
| [`viewer`](./bizapi_control.md#biz3face3qr-viewer) | Get temporary credentials for watching video directly (KVS WebRTC), valid for 15 minutes | — |

### Members `biz3ManageEmployee` {#m-biz3manageemployee}

| Method (`op`) | What it does | API key |
| --- | --- | :---: |
| [`get`](./bizapi_members.md#biz3manageemployee-get) | Get the member list of the space. Data arrives page by page as `pubEmployees` | ✅ |
| [`add`](./bizapi_members.md#biz3manageemployee-add) | Add members to the space: by email/name (CSV bulk supported) or via a friend QR code | — |
| [`update`](./bizapi_members.md#biz3manageemployee-update) | Update a member's profile (name/department/phone), or change the current user's own nickname | — |
| [`delete`](./bizapi_members.md#biz3manageemployee-delete) | Remove members from the space | — |
| [`order`](./bizapi_members.md#biz3manageemployee-order) | Save the order of the member list | — |
| [`currentInfo`](./bizapi_members.md#biz3manageemployee-currentinfo) | Get the signed-in user's own profile (nickname, email, recent logins) | — |

### Roles `biz3ManageRole` {#m-biz3managerole}

| Method (`op`) | What it does | API key |
| --- | --- | :---: |
| [`get`](./bizapi_members.md#biz3managerole-get) | List all roles in the space | ✅ |
| [`post`](./bizapi_members.md#biz3managerole-post) | Create a role or overwrite an existing role's accessible pages | — |
| [`delete`](./bizapi_members.md#biz3managerole-delete) | Delete a role | — |

### Members' keys `biz3ManageEmployeeDevice` {#m-biz3manageemployeedevice}

| Method (`op`) | What it does | API key |
| --- | --- | :---: |
| [`add`](./bizapi_members.md#biz3manageemployeedevice-add) | Share device keys with one or more members (one item per member x device pair) | ✅ |
| [`del`](./bizapi_members.md#biz3manageemployeedevice-del) | Revoke a member's device key, or delete a guest key | ✅ |
| [`get`](./bizapi_members.md#biz3manageemployeedevice-get) | List all device keys held by a member | ✅ |
| [`group`](./bizapi_members.md#biz3manageemployeedevice-group) | Share the keys of one or more device groups with a user group (group key) | ✅ |
| [`updateGuestTag`](./bizapi_members.md#biz3manageemployeedevice-updateguesttag) | Rename (relabel) a guest key | ✅ |
| [`generateQRToken`](./bizapi_members.md#biz3manageemployeedevice-generateqrtoken) | Generate a QR-code token for sharing a device key | ✅ |
| [`redeemQRToken`](./bizapi_members.md#biz3manageemployeedevice-redeemqrtoken) | Redeem a scanned QR-code URL on the server for the actual device-key content | — |

### User groups `biz3ManageEmployeeGroup` {#m-biz3manageemployeegroup}

| Method (`op`) | What it does | API key |
| --- | --- | :---: |
| [`getGroups`](./bizapi_members.md#biz3manageemployeegroup-getgroups) | List all user groups in the space | ✅ |
| [`add`](./bizapi_members.md#biz3manageemployeegroup-add) | Create a user group | ✅ |
| [`update`](./bizapi_members.md#biz3manageemployeegroup-update) | Rename a user group | ✅ |
| [`deleteGroups`](./bizapi_members.md#biz3manageemployeegroup-deletegroups) | Delete user groups in bulk | ✅ |
| [`addBindUser`](./bizapi_members.md#biz3manageemployeegroup-addbinduser) | Add members to a user group | ✅ |
| [`removeBindUser`](./bizapi_members.md#biz3manageemployeegroup-removebinduser) | Remove members from a user group | ✅ |
| [`getBindDeviceGroup`](./bizapi_members.md#biz3manageemployeegroup-getbinddevicegroup) | Get the device-group keys (group keys) granted to a user group | ✅ |
| [`removeBindDeviceGroup`](./bizapi_members.md#biz3manageemployeegroup-removebinddevicegroup) | Revoke a group key between a user group and a device group | ✅ |

### Device groups `biz3ManageDeviceGroup` {#m-biz3managedevicegroup}

| Method (`op`) | What it does | API key |
| --- | --- | :---: |
| [`getGroups`](./bizapi_members.md#biz3managedevicegroup-getgroups) | List all device groups in the space | ✅ |
| [`add`](./bizapi_members.md#biz3managedevicegroup-add) | Create a device group | ✅ |
| [`update`](./bizapi_members.md#biz3managedevicegroup-update) | Rename a device group | ✅ |
| [`deleteGroups`](./bizapi_members.md#biz3managedevicegroup-deletegroups) | Delete device groups in bulk | ✅ |
| [`addBindDevice`](./bizapi_members.md#biz3managedevicegroup-addbinddevice) | Add devices to a device group | ✅ |
| [`removeBindDevice`](./bizapi_members.md#biz3managedevicegroup-removebinddevice) | Remove devices from a device group | ✅ |
| [`getBindUserGroup`](./bizapi_members.md#biz3managedevicegroup-getbindusergroup) | Get the user groups that hold group keys for a device group | ✅ |
| [`removeBindUserGroup`](./bizapi_members.md#biz3managedevicegroup-removebindusergroup) | Revoke a group key between a device group and a user group | ✅ |

### Cards and passcodes `biz3ManageAccessCtlAuthData` {#m-biz3manageaccessctlauthdata}

| Method (`op`) | What it does | API key |
| --- | --- | :---: |
| [`getCards`](./bizapi_members.md#biz3manageaccessctlauthdata-getcards) | Get the cards currently on auth devices. Data arrives per device, page by page, as `pubCardLinkedIDs` | ✅ |
| [`getPasscodes`](./bizapi_members.md#biz3manageaccessctlauthdata-getpasscodes) | Get the passcodes currently on auth devices. Data arrives per device, page by page, as `pubPasscodeLinkedIDs` | ✅ |
| [`getCardsByStpDevice`](./bizapi_members.md#biz3manageaccessctlauthdata-getcardsbystpdevice) | Get every card ever registered on an auth device, including deleted ones, page by page | ✅ |
| [`updateCardName`](./bizapi_members.md#biz3manageaccessctlauthdata-updatecardname) | Set a card's name | ✅ |
| [`updatePasscodeName`](./bizapi_members.md#biz3manageaccessctlauthdata-updatepasscodename) | Set a passcode's name | ✅ |
| [`updateCardOwner`](./bizapi_members.md#biz3manageaccessctlauthdata-updatecardowner) | Set or clear the member who owns a card | — |
| [`postCards`](./bizapi_members.md#biz3manageaccessctlauthdata-postcards) | Save cards already written to the device to the cloud | ✅ |
| [`postPasscodes`](./bizapi_members.md#biz3manageaccessctlauthdata-postpasscodes) | Save passcodes already written to the device to the cloud | ✅ |
| [`delCards`](./bizapi_members.md#biz3manageaccessctlauthdata-delcards) | Delete the cloud data for cards already deleted on the device | ✅ |
| [`delPasscodes`](./bizapi_members.md#biz3manageaccessctlauthdata-delpasscodes) | Delete the cloud data for passcodes already deleted on the device | ✅ |
| [`clearCards`](./bizapi_members.md#biz3manageaccessctlauthdata-clearcards) | Clear an auth device's card data in the cloud, before reading it from the device again | ✅ |
| [`clearPasscodes`](./bizapi_members.md#biz3manageaccessctlauthdata-clearpasscodes) | Clear an auth device's passcode data in the cloud, before reading it from the device again | ✅ |

### Current user `biz3GetLoginUser` {#m-biz3getloginuser}

| Method (`op`) | What it does | API key |
| --- | --- | :---: |
| [(no `op`)](./bizapi_members.md#biz3getloginuser-request) | Get the current user's role, accessible pages and quotas in a space (company) | — |

### Spaces (companies) `biz3ManageCompany` {#m-biz3managecompany}

| Method (`op`) | What it does | API key |
| --- | --- | :---: |
| [`get`](./bizapi_members.md#biz3managecompany-get) | List all spaces the current user belongs to | — |
| [`add`](./bizapi_members.md#biz3managecompany-add) | Create a new space (company) | — |
| [`delete`](./bizapi_members.md#biz3managecompany-delete) | Delete the current space | — |
| [`updateName`](./bizapi_members.md#biz3managecompany-updatename) | Rename a space | — |

### Pushes from the cloud {#push}

| Push (`op`) | Meaning | API key |
| --- | --- | :---: |
| [`pubDeviceStateChange`](./bizapi_control.md#biz3triggerlocker-pubdevicestatechange-server-push) | a device's status changed | ✅ |
| [`subscribeIRModeRsp`](./bizapi_control.md#biz3irremote-subscribeirmodersp-server-push) | the Hub 3's IR mode changed | ✅ |
| [`subscribeIRDataRsp`](./bizapi_control.md#biz3irremote-subscribeirdatarsp-server-push) | the Hub 3 learned IR data | ✅ |
