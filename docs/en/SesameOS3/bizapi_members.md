---
title: Members and Permissions
---
# Members and Permissions

See [WebSocket API](./bizapi.md) for how to connect and the message format. The examples are written for account connections; with an API key, [rewrite `action`](./bizapi.md#api-key-request). The [method list](./bizapi.md#methods) shows what every method does.

Labels after a method name: <Badge type="tip" text="Account / API key" /> works with both ways of connecting; <Badge type="warning" text="Account only" /> works only when connected with an account.

## biz3GetLoginUser {#biz3getloginuser}

Fetch the signed-in user's profile within a space (company) plus quotas.

### `biz3GetLoginUser` <Badge type="warning" text="Account only" /> {#biz3getloginuser-request}

Get the current user's role, accessible pages and quotas in a space (company). There is no `op`.

**Request**

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `email` | `string` | Yes | Space (company) ID, or the login email. For the personal space, use `ch_CandyhouseMobile`. |

```json
{
  "action": "biz3GetLoginUser",
  "email": "<companyID>"
}
```

**Response**

| Field | Type | Description |
| --- | --- | --- |
| `data.customerInfo` | `object` | The current user's information in this space; see below. |
| `data.customerInfo.companyID` | `string` | Space (company) ID, used by other methods. |
| `data.customerInfo.subUUID` | `string` | Current user's UUID. |
| `data.customerInfo.name` | `string` | Space name. |
| `data.customerInfo.employeeEmail` | `string` | Current user's email. |
| `data.customerInfo.employeeName` | `string` | Current user's display name. |
| `data.customerInfo.mainEmail` | `string` | Main email (used to prevent adding yourself as a member). |
| `data.customerInfo.tag` | `string[]` | Role names. If the first is `オーナー` (owner) or `マネージャー` (manager), all pages are accessible. |
| `data.customerInfo.access` | `string[]` | Accessible page names (e.g. 'ユーザー', 'デバイス（ドア・認証機器）', 'カード管理', '全体履歴', '開発者向け'). |
| `data.customerInfo.isSesameApp` | `boolean` | Whether this is a personal space. |
| `data.customerInfo.isAnonymous` | `boolean` | Whether this is an anonymous/guest session (used in the app). |
| `data.customerInfo.isRootUser` | `boolean` | Whether the user is the root user. |
| `data.customerInfo.envId` | `string` | Environment ID (used as historyTag inside the app). |
| `data.customerInfo.isCS` | `boolean` | Whether this is a customer-support account (controls menu items). |
| `data.quotas` | `object` | Quotas: `memberCount` for members and `lockCount` for devices. |

## biz3ManageCompany {#biz3managecompany}

List, create, delete and rename spaces (companies).

### get <Badge type="warning" text="Account only" /> {#biz3managecompany-get}

List all spaces the current user belongs to.

**Request**

No additional parameters.

```json
{
  "action": "biz3ManageCompany",
  "op": "get"
}
```

**Response**

| Field | Type | Description |
| --- | --- | --- |
| `success` | `boolean` | Whether the operation succeeded. |
| `data` | `array<object>` | Space list (used only when success is true). |
| `data[].companyID` | `string` | Space ID. |
| `data[].name` | `string` | Space name. |
| `data[].isSesameApp` | `boolean` | Whether it is a personal (Sesame App) space; decides navigation to '/' or '/biz' on switch. |
| `data[].feeLevel` | `object` | Plan information, including `level`, `isRootUser` and `subscriptionId`. |
| `data[].tag` | `string[]` | User's roles in that space (in personal-space mode used to check tag[0]==='オーナー'). |
| `data[].employeeEmail` | `string` | User's email in that space. |

### add <Badge type="warning" text="Account only" /> {#biz3managecompany-add}

Create a new space (company).

**Request**

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `name` | `string` | Yes | New space name. |
| `employeeEmail` | `string` | Yes | Creator's email (from customerInfo.employeeEmail). |
| `subUUID` | `string` | Yes | Creator's user UUID (from customerInfo.subUUID). |

```json
{
  "action": "biz3ManageCompany",
  "op": "add",
  "name": "New Office",
  "employeeEmail": "user@example.com",
  "subUUID": "00000000-0000-4000-8000-000000000001"
}
```

**Response**

| Field | Type | Description |
| --- | --- | --- |
| `success` | `boolean` | Whether the operation succeeded. |
| `data` | `object` | The created space, appended to the space list (same shape as get's data[]). |

### delete <Badge type="warning" text="Account only" /> {#biz3managecompany-delete}

Delete the current space.

**Request**

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `companyID` | `string` | Yes | ID of the space to delete (priorityCompany.companyID). |

```json
{
  "action": "biz3ManageCompany",
  "op": "delete",
  "companyID": "<companyID>"
}
```

**Response**

| Field | Type | Description |
| --- | --- | --- |
| `success` | `boolean` | Whether the operation succeeded. |
| `message` | `string` | Error message on failure. |
| `data.deletedCompanyId` | `string` | ID of the deleted space; removed from the list. |
| `data.curCompanyID` | `string` | ID of the space to switch to after deletion. |

### updateName <Badge type="warning" text="Account only" /> {#biz3managecompany-updatename}

Rename a space.

**Request**

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `obj` | `object` | Yes | Rename parameters. |
| `obj.companyID` | `string` | Yes | Space ID (priorityCompany.companyID). |
| `obj.name` | `string` | Yes | New name. |

```json
{
  "action": "biz3ManageCompany",
  "op": "updateName",
  "obj": {
    "companyID": "<companyID>",
    "name": "Renamed Office"
  }
}
```

**Response**

| Field | Type | Description |
| --- | --- | --- |
| `success` | `boolean` | Whether the operation succeeded. |
| `data.companyID` | `string` | ID of the renamed space. |
| `data.name` | `string` | New name. |

## biz3ManageEmployee {#biz3manageemployee}

Space members (contacts): list, add, update, delete, reorder, and current-user info.

### get <Badge type="tip" text="Account / API key" /> {#biz3manageemployee-get}

Get the member list of the space. Data arrives page by page as `pubEmployees`.

**Request**

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `companyID` | `string` | With an account | Company ID. Not needed when connected with an API key |

```json
{
  "action": "biz3ManageEmployee",
  "op": "get",
  "companyID": "<companyID>"
}
```

**Response**

| Field | Type | Description |
| --- | --- | --- |
| `(op 'get' reply)` | `-` | The direct reply has no member data; it arrives in `pubEmployees` below. |
| `pubEmployees: data.totalCount` | `number` | Total member count in the pushed message (op='pubEmployees'). |
| `pubEmployees: data.data.page` | `number` | Page number, from 1. |
| `pubEmployees: data.data.list` | `array<object>` | Member object: subUUID, employeeName, employeeEmail, tag (role names), department, phone, etc. |

### add <Badge type="warning" text="Account only" /> {#biz3manageemployee-add}

Add members to the space: by email/name (CSV bulk supported) or via a friend QR code.

**Request**

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `items` | `array<object>` | Yes | Members to add. |
| `items[].companyID` | `string` | Yes | Space ID. |
| `items[].employeeEmail` | `string` | No | Member email (required for email-based add; must differ from the owner's email). |
| `items[].employeeName` | `string` | No | Member name (required for email-based add). |
| `items[].tag` | `string[]` | No | Role names to assign (chosen from the role list on CSV import; 'ゲスト' excluded). |
| `items[].phone` | `string` | No | Phone (optional). |
| `items[].department` | `string` | No | Department (optional). |
| `items[].friendID` | `string` | No | Friend's user UUID (lowercase); used when adding via QR code or from the app, without email/name. |

```json
{
  "action": "biz3ManageEmployee",
  "op": "add",
  "items": [
    {
      "companyID": "<companyID>",
      "employeeEmail": "member@example.com",
      "employeeName": "Taro",
      "tag": [],
      "phone": "000-0000-0000",
      "department": "Sales"
    }
  ]
}
```

**Response**

| Field | Type | Description |
| --- | --- | --- |
| `success` | `boolean` | Whether the operation succeeded. |
| `message` | `string` | Error message on failure. |

::: info Note
`message` is `Limit Exceeded` when the member limit is reached, and `ユーザーは存在しません` when the user does not exist.
:::

### update <Badge type="warning" text="Account only" /> {#biz3manageemployee-update}

Update a member's profile (name/department/phone), or change the current user's own nickname.

**Request**

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `obj` | `object` | Yes | Update payload; contains companyID plus one of the two forms below. |
| `obj.companyID` | `string` | Yes | Space ID. |
| `obj.subUUID` | `string` | No | Form 1: target member UUID, sent with exactly one field to change. |
| `obj.employeeName` | `string` | No | Form 1: new name. |
| `obj.department` | `string` | No | Form 1: new department. |
| `obj.phone` | `string` | No | Form 1: new phone. |
| `obj.Name` | `string` | No | Form 2 (own nickname): always 'name'. |
| `obj.Value` | `string` | No | Form 2: new nickname. |

```json
{
  "action": "biz3ManageEmployee",
  "op": "update",
  "obj": {
    "companyID": "<companyID>",
    "subUUID": "00000000-0000-4000-8000-000000000002",
    "department": "Sales"
  }
}
```

**Response**

| Field | Type | Description |
| --- | --- | --- |
| `success` | `boolean` | Whether the operation succeeded. |

### delete <Badge type="warning" text="Account only" /> {#biz3manageemployee-delete}

Remove members from the space.

**Request**

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `items` | `array<object>` | Yes | Members to delete (full member objects from the list, or at least {subUUID, companyID}). |
| `items[].subUUID` | `string` | Yes | Member UUID. |
| `items[].companyID` | `string` | No | Space ID (passed explicitly in personal-space mode). |

```json
{
  "action": "biz3ManageEmployee",
  "op": "delete",
  "items": [
    {
      "subUUID": "00000000-0000-4000-8000-000000000002",
      "companyID": "<companyID>"
    }
  ]
}
```

**Response**

| Field | Type | Description |
| --- | --- | --- |
| `success` | `boolean` | Whether the operation succeeded. |
| `message` | `string` | Error message on failure. |

### order <Badge type="warning" text="Account only" /> {#biz3manageemployee-order}

Save the order of the member list.

**Request**

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `items` | `array<object>` | Yes | All contacts in the new order. |
| `items[].friendUUID` | `string` | Yes | The contact's subUUID. |
| `items[].rank` | `number` | Yes | Rank = -index (0, -1, -2 ...); higher sorts first. |

```json
{
  "action": "biz3ManageEmployee",
  "op": "order",
  "items": [
    {
      "friendUUID": "00000000-0000-4000-8000-000000000001",
      "rank": 0
    },
    {
      "friendUUID": "00000000-0000-4000-8000-000000000002",
      "rank": -1
    }
  ]
}
```

**Response**

| Field | Type | Description |
| --- | --- | --- |
| `success` | `boolean` | Whether the operation succeeded. |

### currentInfo <Badge type="warning" text="Account only" /> {#biz3manageemployee-currentinfo}

Get the signed-in user's own profile (nickname, email, recent logins).

**Request**

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `excludeLogins` | `boolean` | No | When true, recent-login records are not needed (only sent when true). |

```json
{
  "action": "biz3ManageEmployee",
  "op": "currentInfo",
  "excludeLogins": true
}
```

**Response**

| Field | Type | Description |
| --- | --- | --- |
| `success` | `boolean` | Whether the operation succeeded. |
| `data.name` | `string` | Nickname. |
| `data.email` | `string` | Email. |
| `data.sub` | `string` | User ID. |
| `data.recentLogins` | `string[]` | Recent logins. Each entry is a JSON string that parses to an array of single-key objects, including `model` and `collectedAt` (time). |

## biz3ManageEmployeeGroup {#biz3manageemployeegroup}

Manage user groups and their bindings to device groups (group keys).

### getGroups <Badge type="tip" text="Account / API key" /> {#biz3manageemployeegroup-getgroups}

List all user groups in the space.

**Request**

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `cid` | `string` | With an account | Company ID. Not needed when connected with an API key |

```json
{
  "action": "biz3ManageEmployeeGroup",
  "op": "getGroups",
  "cid": "<companyID>"
}
```

**Response**

| Field | Type | Description |
| --- | --- | --- |
| `data` | `array<object>` | User group list. |
| `data[].gid` | `string` | User group ID. |
| `data[].name` | `string` | Group name. |
| `data[].uuids` | `string[]` | subUUIDs of the group's members. |
| `data[].deviceGroups` | `string[]` | gids of the bound device groups. |

### add <Badge type="tip" text="Account / API key" /> {#biz3manageemployeegroup-add}

Create a user group.

**Request**

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `obj` | `object` | Yes | New group parameters. |
| `obj.cid` | `string` | With an account | Company ID. Not needed when connected with an API key |
| `obj.name` | `string` | Yes | Group name. |
| `obj.uuids` | `string[]` | Yes | subUUIDs of the initial members. |

```json
{
  "action": "biz3ManageEmployeeGroup",
  "op": "add",
  "obj": {
    "cid": "<companyID>",
    "name": "Team A",
    "uuids": [
      "00000000-0000-4000-8000-000000000001",
      "00000000-0000-4000-8000-000000000002"
    ]
  }
}
```

**Response**

| Field | Type | Description |
| --- | --- | --- |
| `data` | `object` | The created group, appended to the group list (same shape as getGroups data[]). |

### update <Badge type="tip" text="Account / API key" /> {#biz3manageemployeegroup-update}

Rename a user group.

**Request**

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `obj` | `object` | Yes | Update parameters. |
| `obj.cid` | `string` | With an account | Company ID. Not needed when connected with an API key |
| `obj.gid` | `string` | Yes | User group ID. |
| `obj.name` | `string` | Yes | New group name. |

```json
{
  "action": "biz3ManageEmployeeGroup",
  "op": "update",
  "obj": {
    "cid": "<companyID>",
    "gid": "<gid>",
    "name": "Team B"
  }
}
```

**Response**

| Field | Type | Description |
| --- | --- | --- |
| `success` | `boolean` | Whether the operation succeeded. |

### deleteGroups <Badge type="tip" text="Account / API key" /> {#biz3manageemployeegroup-deletegroups}

Delete user groups in bulk.

**Request**

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `cid` | `string` | With an account | Company ID. Not needed when connected with an API key |
| `objs` | `string[]` | Yes | gids of the groups to delete (plain string array). |

```json
{
  "action": "biz3ManageEmployeeGroup",
  "op": "deleteGroups",
  "cid": "<companyID>",
  "objs": [
    "<gid>"
  ]
}
```

**Response**

| Field | Type | Description |
| --- | --- | --- |
| `success` | `boolean` | Whether it succeeded. |

::: info Note
`objs` is an array of strings and `cid` is at the top level. The device-group `deleteGroups` uses a different format.
:::

### addBindUser <Badge type="tip" text="Account / API key" /> {#biz3manageemployeegroup-addbinduser}

Add members to a user group.

**Request**

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `cid` | `string` | With an account | Company ID. Not needed when connected with an API key |
| `gid` | `string` | Yes | User group ID. |
| `uuids` | `string[]` | Yes | subUUIDs of the group's current members (before the addition). |
| `items` | `array<object>` | Yes | Members to add (full member objects from the member list, including subUUID). |

```json
{
  "action": "biz3ManageEmployeeGroup",
  "op": "addBindUser",
  "cid": "<companyID>",
  "gid": "<gid>",
  "uuids": [
    "00000000-0000-4000-8000-000000000001"
  ],
  "items": [
    {
      "subUUID": "00000000-0000-4000-8000-000000000002",
      "employeeName": "Taro",
      "employeeEmail": "member@example.com"
    }
  ]
}
```

**Response**

| Field | Type | Description |
| --- | --- | --- |
| `success` | `boolean` | Whether the operation succeeded. |

### removeBindUser <Badge type="tip" text="Account / API key" /> {#biz3manageemployeegroup-removebinduser}

Remove members from a user group.

**Request**

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `cid` | `string` | With an account | Company ID. Not needed when connected with an API key |
| `gid` | `string` | Yes | User group ID. |
| `uuids` | `string[]` | Yes | subUUIDs of the group's current members (before removal). |
| `items` | `array<{subUUID: string}>` | Yes | Members to remove, subUUID only. |

```json
{
  "action": "biz3ManageEmployeeGroup",
  "op": "removeBindUser",
  "cid": "<companyID>",
  "gid": "<gid>",
  "uuids": [
    "00000000-0000-4000-8000-000000000001",
    "00000000-0000-4000-8000-000000000002"
  ],
  "items": [
    {
      "subUUID": "00000000-0000-4000-8000-000000000002"
    }
  ]
}
```

**Response**

| Field | Type | Description |
| --- | --- | --- |
| `success` | `boolean` | Whether the operation succeeded. |

### getBindDeviceGroup <Badge type="tip" text="Account / API key" /> {#biz3manageemployeegroup-getbinddevicegroup}

Get the device-group keys (group keys) granted to a user group.

**Request**

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `gid` | `string` | Yes | User group ID. |

```json
{
  "action": "biz3ManageEmployeeGroup",
  "op": "getBindDeviceGroup",
  "gid": "<gid>"
}
```

**Response**

| Field | Type | Description |
| --- | --- | --- |
| `data` | `array<object>` | Binding records. |
| `data[].mid` | `string` | User (member) group ID. |
| `data[].did` | `string` | Device group ID. |
| `data[].keyLevel` | `number\|string` | Key level: 0=owner, 1=manager, 2=guest. |
| `data[].startTime` | `number` | Validity start (Unix seconds); empty means always available. |
| `data[].endTime` | `number` | Validity end (Unix seconds). |

### removeBindDeviceGroup <Badge type="tip" text="Account / API key" /> {#biz3manageemployeegroup-removebinddevicegroup}

Revoke a group key between a user group and a device group.

**Request**

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `cid` | `string` | With an account | Company ID. Not needed when connected with an API key |
| `mid` | `string` | Yes | User group ID. |
| `did` | `string` | Yes | Device group ID. |
| `keyLevel` | `number\|string` | Yes | Key level of the binding (from getBindDeviceGroup). |

```json
{
  "action": "biz3ManageEmployeeGroup",
  "op": "removeBindDeviceGroup",
  "cid": "<companyID>",
  "mid": "<gid>",
  "did": "<deviceGroupGid>",
  "keyLevel": 1
}
```

**Response**

| Field | Type | Description |
| --- | --- | --- |
| `success` | `boolean` | Whether the operation succeeded. |

## biz3ManageDeviceGroup {#biz3managedevicegroup}

Manage device (door) groups and their bindings to user groups (group keys).

### getGroups <Badge type="tip" text="Account / API key" /> {#biz3managedevicegroup-getgroups}

List all device groups in the space.

**Request**

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `cid` | `string` | With an account | Company ID. Not needed when connected with an API key |

```json
{
  "action": "biz3ManageDeviceGroup",
  "op": "getGroups",
  "cid": "<companyID>"
}
```

**Response**

| Field | Type | Description |
| --- | --- | --- |
| `data` | `array<object>` | Device group list. |
| `data[].gid` | `string` | Device group ID. |
| `data[].name` | `string` | Group name. |
| `data[].uuids` | `string[]` | deviceUUIDs in the group. |
| `data[].employeeGroups` | `string[]` | gids of bound user groups. |

### add <Badge type="tip" text="Account / API key" /> {#biz3managedevicegroup-add}

Create a device group.

**Request**

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `obj` | `object` | Yes | New group parameters. |
| `obj.name` | `string` | Yes | Group name. |
| `obj.cid` | `string` | With an account | Company ID. Not needed when connected with an API key |
| `obj.uuids` | `string[]` | Yes | deviceUUIDs of the initial devices. |

```json
{
  "action": "biz3ManageDeviceGroup",
  "op": "add",
  "obj": {
    "name": "1F Doors",
    "cid": "<companyID>",
    "uuids": [
      "11111111-1111-4111-8111-111111111111",
      "11111111-1111-4111-8111-111111111112"
    ]
  }
}
```

**Response**

| Field | Type | Description |
| --- | --- | --- |
| `success` | `boolean` | Whether it succeeded. |

### update <Badge type="tip" text="Account / API key" /> {#biz3managedevicegroup-update}

Rename a device group.

**Request**

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `obj` | `object` | Yes | Update parameters. |
| `obj.cid` | `string` | With an account | Company ID. Not needed when connected with an API key |
| `obj.gid` | `string` | Yes | Device group ID. |
| `obj.name` | `string` | Yes | New group name. |

```json
{
  "action": "biz3ManageDeviceGroup",
  "op": "update",
  "obj": {
    "cid": "<companyID>",
    "gid": "<deviceGroupGid>",
    "name": "2F Doors"
  }
}
```

**Response**

| Field | Type | Description |
| --- | --- | --- |
| `success` | `boolean` | Whether the operation succeeded. |

### deleteGroups <Badge type="tip" text="Account / API key" /> {#biz3managedevicegroup-deletegroups}

Delete device groups in bulk.

**Request**

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `objs` | `array<{gid: string, cid: string}>` | Yes | Groups to delete; each has `gid` and `cid` (company ID; not needed when connected with an API key). |

```json
{
  "action": "biz3ManageDeviceGroup",
  "op": "deleteGroups",
  "objs": [
    {
      "gid": "<deviceGroupGid>",
      "cid": "<companyID>"
    }
  ]
}
```

**Response**

| Field | Type | Description |
| --- | --- | --- |
| `success` | `boolean` | Whether it succeeded. |

::: info Note
`objs` is an array of objects and `cid` is inside each object. The user-group `deleteGroups` uses a different format.
:::

### addBindDevice <Badge type="tip" text="Account / API key" /> {#biz3managedevicegroup-addbinddevice}

Add devices to a device group.

**Request**

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `cid` | `string` | With an account | Company ID. Not needed when connected with an API key |
| `gid` | `string` | Yes | Device group ID. |
| `uuids` | `string[]` | Yes | deviceUUIDs currently in the group (before the addition). |
| `items` | `array<object>` | Yes | Devices to add (full device objects from the device list, e.g. deviceUUID, deviceName, deviceModel, secretKey, keyLevel, stateInfo). |

```json
{
  "action": "biz3ManageDeviceGroup",
  "op": "addBindDevice",
  "cid": "<companyID>",
  "gid": "<deviceGroupGid>",
  "uuids": [
    "11111111-1111-4111-8111-111111111111"
  ],
  "items": [
    {
      "deviceUUID": "11111111-1111-4111-8111-111111111112",
      "deviceName": "Front door",
      "deviceModel": "<deviceModel>",
      "secretKey": "<secretKeyHex>",
      "keyLevel": 0
    }
  ]
}
```

**Response**

| Field | Type | Description |
| --- | --- | --- |
| `success` | `boolean` | Whether it succeeded. |

::: info Note
Take the device objects in `items` from the response of [`biz3ManageDevice`](./bizapi_devices.md#biz3managedevice).
:::

### removeBindDevice <Badge type="tip" text="Account / API key" /> {#biz3managedevicegroup-removebinddevice}

Remove devices from a device group.

**Request**

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `cid` | `string` | With an account | Company ID. Not needed when connected with an API key |
| `gid` | `string` | Yes | Device group ID. |
| `uuids` | `string[]` | Yes | deviceUUIDs currently in the group (before removal). |
| `items` | `array<{deviceUUID: string, secretKey: string}>` | Yes | Devices to remove, with only deviceUUID and secretKey. |

```json
{
  "action": "biz3ManageDeviceGroup",
  "op": "removeBindDevice",
  "cid": "<companyID>",
  "gid": "<deviceGroupGid>",
  "uuids": [
    "11111111-1111-4111-8111-111111111111",
    "11111111-1111-4111-8111-111111111112"
  ],
  "items": [
    {
      "deviceUUID": "11111111-1111-4111-8111-111111111112",
      "secretKey": "<secretKeyHex>"
    }
  ]
}
```

**Response**

| Field | Type | Description |
| --- | --- | --- |
| `success` | `boolean` | Whether it succeeded. |

### getBindUserGroup <Badge type="tip" text="Account / API key" /> {#biz3managedevicegroup-getbindusergroup}

Get the user groups that hold group keys for a device group.

**Request**

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `gid` | `string` | Yes | Device group ID. |

```json
{
  "action": "biz3ManageDeviceGroup",
  "op": "getBindUserGroup",
  "gid": "<deviceGroupGid>"
}
```

**Response**

| Field | Type | Description |
| --- | --- | --- |
| `data` | `array<object>` | Binding records. |
| `data[].mid` | `string` | User group ID. |
| `data[].keyLevel` | `number\|string` | Key level: 0=owner, 1=manager, 2=guest. |
| `data[].startTime` | `number` | Validity start (Unix seconds); empty means always available. |
| `data[].endTime` | `number` | Validity end (Unix seconds). |

### removeBindUserGroup <Badge type="tip" text="Account / API key" /> {#biz3managedevicegroup-removebindusergroup}

Revoke a group key between a device group and a user group.

**Request**

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `cid` | `string` | With an account | Company ID. Not needed when connected with an API key |
| `mid` | `string` | Yes | User group ID. |
| `did` | `string` | Yes | Device group ID. |
| `keyLevel` | `number\|string` | Yes | Key level of the binding (from getBindUserGroup). |

```json
{
  "action": "biz3ManageDeviceGroup",
  "op": "removeBindUserGroup",
  "cid": "<companyID>",
  "mid": "<gid>",
  "did": "<deviceGroupGid>",
  "keyLevel": 1
}
```

**Response**

| Field | Type | Description |
| --- | --- | --- |
| `success` | `boolean` | Whether it succeeded. |

## biz3ManageEmployeeDevice {#biz3manageemployeedevice}

Member device keys: share, revoke, list, share by group, guest-key labels and share QR codes.

### add <Badge type="tip" text="Account / API key" /> {#biz3manageemployeedevice-add}

Share device keys with one or more members (one item per member x device pair).

**Request**

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `items` | `array<object>` | Yes | Keys to share; one item per member × device pair. |
| `items[].subUUID` | `string` | Yes | UUID of the member receiving the key. |
| `items[].deviceUUID` | `string` | Yes | Device UUID. |
| `items[].keyLevel` | `number` | Yes | Key level: 0=owner, 1=manager, 2=guest. |
| `items[].deviceModel` | `string` | No | Device model (from the device list). |
| `items[].deviceName` | `string` | No | Device name (from the device list). |
| `items[].keyIndex` | `string` | No | Key index (from the device list). |
| `items[].secretKey` | `string` | No | Device secret key (from the device list). For keyLevel=2 the server generates a new guest key ID instead. |
| `items[].sesame2PublicKey` | `string` | No | Device public key (from the device list). |
| `items[].startTime` | `number` | No | Guest key start time (Unix seconds); used only when keyLevel=2. Omit for no limit. |
| `items[].endTime` | `number` | No | Guest key end time (Unix seconds); used only when keyLevel=2. Omit for no limit. |
| `items[].keyName` | `string` | No | Guest key name; used only when keyLevel=2. Defaults to the current timestamp. |
| `items[].historyTag` | `string` | No | History tag for the guest key; used only when keyLevel=2. |

```json
{
  "action": "biz3ManageEmployeeDevice",
  "op": "add",
  "items": [
    {
      "subUUID": "00000000-0000-4000-8000-000000000002",
      "deviceUUID": "11111111-1111-4111-8111-111111111111",
      "keyLevel": 2,
      "deviceModel": "sesame_5",
      "deviceName": "Front door",
      "keyIndex": "<keyIndex>",
      "secretKey": "<secretKey>",
      "sesame2PublicKey": "<sesame2PublicKey>",
      "startTime": 1700000000,
      "endTime": 1700086400
    }
  ]
}
```

**Response**

| Field | Type | Description |
| --- | --- | --- |
| `success` | `boolean` | Whether the operation succeeded. |

::: info Note
Only someone who holds an owner key can share an owner key (`keyLevel` 0). Guest keys cannot be shared further.
:::

### del <Badge type="tip" text="Account / API key" /> {#biz3manageemployeedevice-del}

Revoke a member's device key, or delete a guest key.

**Request**

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `deviceUUID` | `string` | Yes | Device UUID. |
| `subUUID` | `string` | No | Form 1: UUID of the member whose key is revoked. |
| `guestKeyId` | `string` | No | Form 2: guest key ID (used when the user entry has a guestKeyId). |
| `randomTag` | `string` | No | Required with form 2: first 8 hex chars of AES-CMAC(device secretKey, bytes 1..3 of the little-endian 4-byte current Unix time). |

```json
{
  "action": "biz3ManageEmployeeDevice",
  "op": "del",
  "subUUID": "00000000-0000-4000-8000-000000000002",
  "deviceUUID": "11111111-1111-4111-8111-111111111111"
}
```

**Response**

| Field | Type | Description |
| --- | --- | --- |
| `success` | `boolean` | Whether the operation succeeded. |

### get <Badge type="tip" text="Account / API key" /> {#biz3manageemployeedevice-get}

List all device keys held by a member.

**Request**

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `subUUID` | `string` | Yes | Member UUID. |

```json
{
  "action": "biz3ManageEmployeeDevice",
  "op": "get",
  "subUUID": "00000000-0000-4000-8000-000000000002"
}
```

**Response**

| Field | Type | Description |
| --- | --- | --- |
| `success` | `boolean` | Whether the operation succeeded. |
| `data` | `array<object>` | Key list. |
| `data[].deviceUUID` | `string` | Device UUID. |
| `data[].subUUID` | `string` | Holder UUID. |
| `data[].keyLevel` | `number\|string` | Key level: 0=owner, 1=manager, 2=guest. |
| `data[].startAt` | `number` | Validity start (Unix seconds); temporary key when both startAt and endAt are set. |
| `data[].endAt` | `number` | Validity end (Unix seconds). |

### group <Badge type="tip" text="Account / API key" /> {#biz3manageemployeedevice-group}

Share the keys of one or more device groups with a user group (group key).

**Request**

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `companyID` | `string` | With an account | Company ID. Not needed when connected with an API key |
| `keyLevel` | `string` | Yes | Key level as a string: '0'=owner, '1'=manager, '2'=guest. |
| `members` | `string[]` | Yes | subUUIDs of the user group's members. |
| `devices` | `string[]` | Yes | Deduplicated deviceUUIDs of all devices in the selected device groups. |
| `mid` | `string` | Yes | User group gid. |
| `dids` | `string[]` | Yes | gids of the selected device groups. |
| `startTime` | `number\|string` | No | Only when keyLevel='2': temporary-use start (Unix seconds), empty string for always-available. |
| `endTime` | `number\|string` | No | Only when keyLevel='2': temporary-use end (Unix seconds), empty string for always-available. |

```json
{
  "action": "biz3ManageEmployeeDevice",
  "op": "group",
  "companyID": "<companyID>",
  "keyLevel": "2",
  "members": [
    "00000000-0000-4000-8000-000000000001",
    "00000000-0000-4000-8000-000000000002"
  ],
  "devices": [
    "11111111-1111-4111-8111-111111111111",
    "11111111-1111-4111-8111-111111111112"
  ],
  "mid": "<gid>",
  "dids": [
    "<deviceGroupGid>"
  ],
  "startTime": "",
  "endTime": ""
}
```

**Response**

| Field | Type | Description |
| --- | --- | --- |
| `success` | `boolean` | Whether it succeeded. |

### updateGuestTag <Badge type="tip" text="Account / API key" /> {#biz3manageemployeedevice-updateguesttag}

Rename (relabel) a guest key.

**Request**

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `deviceUUID` | `string` | Yes | Device UUID. |
| `guestKeyId` | `string` | Yes | Guest key ID. |
| `keyName` | `string` | Yes | New name. |

```json
{
  "action": "biz3ManageEmployeeDevice",
  "op": "updateGuestTag",
  "deviceUUID": "11111111-1111-4111-8111-111111111111",
  "guestKeyId": "<guestKeyId>",
  "keyName": "Visitor"
}
```

**Response**

| Field | Type | Description |
| --- | --- | --- |
| `success` | `boolean` | Whether the operation succeeded. |

### generateQRToken <Badge type="tip" text="Account / API key" /> {#biz3manageemployeedevice-generateqrtoken}

Generate a QR-code token for sharing a device key.

**Request**

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `deviceUUID` | `string` | Yes | Device UUID. |
| `keyLevel` | `number` | Yes | Key level: 0=owner, 1=manager, 2=guest. It cannot be higher than your own. |
| `guestKeyId` | `string` | No | Guest key ID when sharing an existing guest key. |
| `name` | `string` | No | Key name when sharing an existing guest key. |
| `isSecure` | `boolean` | No | Sent as false only when secure mode is turned off; omitted means secure. |

```json
{
  "action": "biz3ManageEmployeeDevice",
  "op": "generateQRToken",
  "deviceUUID": "11111111-1111-4111-8111-111111111111",
  "keyLevel": 2
}
```

**Response**

| Field | Type | Description |
| --- | --- | --- |
| `success` | `boolean` | Whether the operation succeeded. |
| `data.qrToken` | `string` | Content of the QR code (a URL). |

### redeemQRToken <Badge type="warning" text="Account only" /> {#biz3manageemployeedevice-redeemqrtoken}

Redeem a scanned QR-code URL on the server for the actual device-key content.

**Request**

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `qrToken` | `string` | Yes | The QR-code URL that was scanned. |

```json
{
  "action": "biz3ManageEmployeeDevice",
  "op": "redeemQRToken",
  "qrToken": "https://example.com/qr?t=..."
}
```

**Response**

| Field | Type | Description |
| --- | --- | --- |
| `success` | `boolean` | Whether the operation succeeded. |
| `message` | `string` | Error message on failure. |
| `data` | `string` | Redeemed URL whose 'sk' parameter is base64 device-key data (first byte = product type, followed by secretKey, public key, keyIndex, etc.). |

::: info Note
The cloud adds the device to the account when the token is redeemed; you do not need to add it again.
:::

## biz3ManageRole {#biz3managerole}

Manage space roles and the pages each role may access.

### get <Badge type="tip" text="Account / API key" /> {#biz3managerole-get}

List all roles in the space.

**Request**

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `companyID` | `string` | With an account | Company ID. Not needed when connected with an API key |

```json
{
  "action": "biz3ManageRole",
  "op": "get",
  "companyID": "<companyID>"
}
```

**Response**

| Field | Type | Description |
| --- | --- | --- |
| `success` | `boolean` | Whether the operation succeeded. |
| `message` | `string` | Error message on failure. |
| `data` | `array<object>` | Role list. |
| `data[].tag` | `string` | Role name; built-in roles are 'オーナー', 'マネージャー', 'ゲスト'. |
| `data[].access` | `string[]` | Accessible page names. |
| `data[].companyID` | `string` | Space ID. |

::: info Note
Owners and managers can always access all pages.
:::

### post <Badge type="warning" text="Account only" /> {#biz3managerole-post}

Create a role or overwrite an existing role's accessible pages.

**Request**

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `companyID` | `string` | Yes | Space ID. |
| `tag` | `string` | Yes | Role name. |
| `access` | `string[]` | Yes | Accessible page names, from: 'ユーザー', 'デバイス（ドア・認証機器）', 'カード管理', '全体履歴', '開発者向け'. |

```json
{
  "action": "biz3ManageRole",
  "op": "post",
  "companyID": "<companyID>",
  "tag": "Staff",
  "access": [
    "ユーザー",
    "カード管理"
  ]
}
```

**Response**

| Field | Type | Description |
| --- | --- | --- |
| `success` | `boolean` | Whether the operation succeeded. |
| `message` | `string` | Error message on failure. |

::: info Note
An existing role is overwritten entirely, so send the complete role object.
:::

### delete <Badge type="warning" text="Account only" /> {#biz3managerole-delete}

Delete a role.

**Request**

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `companyID` | `string` | Yes | Space ID. |
| `tag` | `string` | Yes | Role name to delete. |

```json
{
  "action": "biz3ManageRole",
  "op": "delete",
  "companyID": "<companyID>",
  "tag": "Staff",
  "access": [
    "ユーザー"
  ]
}
```

**Response**

| Field | Type | Description |
| --- | --- | --- |
| `success` | `boolean` | Whether the operation succeeded. |
| `message` | `string` | Error message on failure. |

## biz3ManageAccessCtlAuthData {#biz3manageaccessctlauthdata}

Manage card and passcode data stored in the cloud (auth devices such as Sesame Touch). To read or write the device itself, use [`biz3OperateIoT`](./bizapi_control.md#biz3operateiot-cmdcode-number-touch-pro).

### getCards <Badge type="tip" text="Account / API key" /> {#biz3manageaccessctlauthdata-getcards}

Get the cards currently on auth devices. Data arrives per device, page by page, as `pubCardLinkedIDs`.

**Request**

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `obj` | `object` | Yes | Query parameters. |
| `obj.devices` | `string` | Yes | Comma-separated auth-device deviceUUIDs. |

```json
{
  "action": "biz3ManageAccessCtlAuthData",
  "op": "getCards",
  "obj": {
    "devices": "11111111-1111-4111-8111-111111111111,11111111-1111-4111-8111-111111111112"
  }
}
```

**Response**

| Field | Type | Description |
| --- | --- | --- |
| `(op 'getCards' reply)` | `-` | The direct reply only marks loading as done; no fields read. |
| `pubCardLinkedIDs: data.deviceUUID` | `string` | Auth-device UUID of the push (op='pubCardLinkedIDs'). |
| `pubCardLinkedIDs: data.page` | `number` | Page number; 1 replaces that device's list, others append. |
| `pubCardLinkedIDs: data.list` | `array<object>` | Cards: `cardID`, `name`, `nameUUID`, `cardType`, `deviceID` (auth-device UUID), `subUUID` (owning member). |

::: info Note
Deleted cards are not included; use `getCardsByStpDevice` for those.
:::

### getPasscodes <Badge type="tip" text="Account / API key" /> {#biz3manageaccessctlauthdata-getpasscodes}

Get the passcodes currently on auth devices. Data arrives per device, page by page, as `pubPasscodeLinkedIDs`.

**Request**

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `obj` | `object` | Yes | Query parameters. |
| `obj.devices` | `string` | Yes | Comma-separated auth-device deviceUUIDs. |

```json
{
  "action": "biz3ManageAccessCtlAuthData",
  "op": "getPasscodes",
  "obj": {
    "devices": "11111111-1111-4111-8111-111111111111"
  }
}
```

**Response**

| Field | Type | Description |
| --- | --- | --- |
| `(op 'getPasscodes' reply)` | `-` | The direct reply only marks loading as done. |
| `pubPasscodeLinkedIDs: data.deviceUUID` | `string` | Auth-device UUID of the push. |
| `pubPasscodeLinkedIDs: data.page` | `number` | Page number; 1 replaces, others append. |
| `pubPasscodeLinkedIDs: data.list` | `array<object>` | Passcodes: `passwordID`, `name`, `nameUUID`, `passwordType`, `deviceID` (auth-device UUID). |

### getCardsByStpDevice <Badge type="tip" text="Account / API key" /> {#biz3manageaccessctlauthdata-getcardsbystpdevice}

Get every card ever registered on an auth device, including deleted ones, page by page.

**Request**

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `obj` | `object` | Yes | Query parameters. |
| `obj.stpDeviceUUID` | `string` | Yes | Auth-device UUID. |
| `obj.lastKey` | `string\|null` | No | Paging cursor; null for the first page, then the previous response's lastKey. |
| `obj.pageSize` | `number` | No | Page size, default 500. |

```json
{
  "action": "biz3ManageAccessCtlAuthData",
  "op": "getCardsByStpDevice",
  "obj": {
    "stpDeviceUUID": "11111111-1111-4111-8111-111111111111",
    "lastKey": null,
    "pageSize": 500
  }
}
```

**Response**

| Field | Type | Description |
| --- | --- | --- |
| `success` | `boolean` | Whether the operation succeeded. |
| `message` | `string` | Error message on failure. |
| `data.list` | `array<object>` | Card records; the export reads cardID, cardNameUUID, name and timestamp. |
| `data.lastKey` | `string\|null` | Opaque cursor; empty means no more pages. |
| `data.total` | `number` | Total number. |

::: info Note
Each card is returned once (deduplicated by `cardID`).
:::

### updateCardName <Badge type="tip" text="Account / API key" /> {#biz3manageaccessctlauthdata-updatecardname}

Set a card's name.

**Request**

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `obj` | `object` | Yes | Card parameters. |
| `obj.cardID` | `string` | Yes | Card ID (hex string). |
| `obj.name` | `string` | Yes | Card name. |
| `obj.cardNameUUID` | `string` | Yes | Card name UUID (UUID v4). |
| `obj.timestamp` | `number` | Yes | Current time in milliseconds. |
| `obj.cardType` | `string` | Yes | Card type (may be an empty string). |
| `obj.stpDeviceUUID` | `string` | Yes | Auth-device UUID. |
| `obj.ownerSubUUID` | `string` | No | Owning member UUID (included in the new-card flow). |

```json
{
  "action": "biz3ManageAccessCtlAuthData",
  "op": "updateCardName",
  "obj": {
    "cardID": "0123456789ABCDEF",
    "name": "Card 1",
    "cardNameUUID": "00000000-0000-4000-8000-000000000001",
    "timestamp": 1700000000000,
    "cardType": "02",
    "stpDeviceUUID": "11111111-1111-4111-8111-111111111111"
  }
}
```

**Response**

| Field | Type | Description |
| --- | --- | --- |
| `success` | `boolean` | Whether the operation succeeded. |
| `reqContext` | `object` | The `obj` of the request, returned as is. |

::: info Note
If the existing `nameUUID` is not a UUID v4, first write a new UUID to the device with command 107 of [`biz3OperateIoT`](./bizapi_control.md#biz3operateiot-cmdcode-number-touch-pro).
:::

### updatePasscodeName <Badge type="tip" text="Account / API key" /> {#biz3manageaccessctlauthdata-updatepasscodename}

Set a passcode's name.

**Request**

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `obj` | `object` | Yes | Passcode parameters. |
| `obj.keyBoardPassCode` | `string` | Yes | Passcode ID (each digit encoded as two hex chars, e.g. 123 -> '010203'). |
| `obj.name` | `string` | Yes | Passcode name. |
| `obj.keyBoardPassCodeNameUUID` | `string` | Yes | Passcode name UUID (UUID v4). |
| `obj.timestamp` | `number` | Yes | Current time in milliseconds. |
| `obj.type` | `string` | Yes | Passcode type (may be empty). |
| `obj.stpDeviceUUID` | `string` | Yes | Auth-device UUID. |

```json
{
  "action": "biz3ManageAccessCtlAuthData",
  "op": "updatePasscodeName",
  "obj": {
    "keyBoardPassCode": "010203040506",
    "name": "Front desk",
    "keyBoardPassCodeNameUUID": "00000000-0000-4000-8000-000000000001",
    "timestamp": 1700000000000,
    "type": "",
    "stpDeviceUUID": "11111111-1111-4111-8111-111111111111"
  }
}
```

**Response**

| Field | Type | Description |
| --- | --- | --- |
| `success` | `boolean` | Whether the operation succeeded. |
| `reqContext` | `object` | The `obj` of the request, returned as is. |

::: info Note
If the existing `nameUUID` is not a UUID v4, first write a new UUID to the device with command 123 of [`biz3OperateIoT`](./bizapi_control.md#biz3operateiot-cmdcode-number-touch-pro).
:::

### updateCardOwner <Badge type="warning" text="Account only" /> {#biz3manageaccessctlauthdata-updatecardowner}

Set or clear the member who owns a card.

**Request**

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `obj` | `object` | Yes | Parameters (the new-card flow sends the same full object as updateCardName). |
| `obj.cardID` | `string` | Yes | Card ID. |
| `obj.ownerSubUUID` | `string` | Yes | `subUUID` of the owning member; an empty string clears it. |

```json
{
  "action": "biz3ManageAccessCtlAuthData",
  "op": "updateCardOwner",
  "obj": {
    "cardID": "0123456789ABCDEF",
    "ownerSubUUID": "00000000-0000-4000-8000-000000000002"
  }
}
```

**Response**

| Field | Type | Description |
| --- | --- | --- |
| `reqContext.cardID` | `string` | Echoed card ID. |
| `reqContext.ownerSubUUID` | `string` | `subUUID` of the owning member, same as in the request. |

### postCards <Badge type="tip" text="Account / API key" /> {#biz3manageaccessctlauthdata-postcards}

Save cards already written to the device to the cloud.

**Request**

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `deviceUUID` | `string` | Yes | Auth-device UUID. |
| `list` | `array<object>` | Yes | Card list (must not be empty). |
| `list[].cardID` | `string` | Yes | Card ID (hex). |
| `list[].name` | `string` | Yes | Card name (CSV 'カード名'/name column). |
| `list[].nameUUID` | `string` | Yes | UUID of the name, generated by the caller (lowercase, hyphenated). |
| `list[].cardType` | `string` | Yes | Card type, default '02'. |
| `list[].memberID` | `string` | No | Member subUUID matched from the CSV 'ユーザー' column. |

```json
{
  "action": "biz3ManageAccessCtlAuthData",
  "op": "postCards",
  "deviceUUID": "11111111-1111-4111-8111-111111111111",
  "list": [
    {
      "cardID": "0123456789ABCDEF",
      "name": "Card 1",
      "nameUUID": "00000000-0000-4000-8000-000000000001",
      "cardType": "02"
    }
  ]
}
```

**Response**

| Field | Type | Description |
| --- | --- | --- |
| `success` | `boolean` | Whether it succeeded. |

::: info Note
First write to the device with command 140 / 182 of [`biz3OperateIoT`](./bizapi_control.md#biz3operateiot-cmdcode-number-touch-pro), then call this once it succeeds.
:::

### postPasscodes <Badge type="tip" text="Account / API key" /> {#biz3manageaccessctlauthdata-postpasscodes}

Save passcodes already written to the device to the cloud.

**Request**

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `deviceUUID` | `string` | Yes | Auth-device UUID. |
| `list` | `array<object>` | Yes | Passcode list (must not be empty). |
| `list[].passwordID` | `string` | Yes | Passcode ID (each digit as two hex chars, uppercase). |
| `list[].name` | `string` | Yes | Passcode name (CSV '暗証番号名' column). |
| `list[].nameUUID` | `string` | Yes | UUID of the name, generated by the caller (lowercase, hyphenated). |

```json
{
  "action": "biz3ManageAccessCtlAuthData",
  "op": "postPasscodes",
  "deviceUUID": "11111111-1111-4111-8111-111111111111",
  "list": [
    {
      "passwordID": "010203040506",
      "name": "Front desk",
      "nameUUID": "00000000-0000-4000-8000-000000000001"
    }
  ]
}
```

**Response**

| Field | Type | Description |
| --- | --- | --- |
| `success` | `boolean` | Whether it succeeded. |

::: info Note
First write to the device with command 138 / 184 of [`biz3OperateIoT`](./bizapi_control.md#biz3operateiot-cmdcode-number-touch-pro), then call this once it succeeds.
:::

### delCards <Badge type="tip" text="Account / API key" /> {#biz3manageaccessctlauthdata-delcards}

Delete the cloud data for cards already deleted on the device.

**Request**

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `items` | `array<{deviceID: string, cardID: string}>` | Yes | Cards to delete; deviceID is the auth-device UUID (cut from the IoT topic 'stp&lt;uuid>cmd'). |

```json
{
  "action": "biz3ManageAccessCtlAuthData",
  "op": "delCards",
  "items": [
    {
      "deviceID": "11111111-1111-4111-8111-111111111111",
      "cardID": "0123456789ABCDEF"
    }
  ]
}
```

**Response**

| Field | Type | Description |
| --- | --- | --- |
| `success` | `boolean` | Whether it succeeded. |

### delPasscodes <Badge type="tip" text="Account / API key" /> {#biz3manageaccessctlauthdata-delpasscodes}

Delete the cloud data for passcodes already deleted on the device.

**Request**

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `items` | `array<{deviceID: string, passwordID: string}>` | Yes | Passcodes to delete; deviceID is the auth-device UUID. |

```json
{
  "action": "biz3ManageAccessCtlAuthData",
  "op": "delPasscodes",
  "items": [
    {
      "deviceID": "11111111-1111-4111-8111-111111111111",
      "passwordID": "010203040506"
    }
  ]
}
```

**Response**

| Field | Type | Description |
| --- | --- | --- |
| `success` | `boolean` | Whether it succeeded. |

### clearCards <Badge type="tip" text="Account / API key" /> {#biz3manageaccessctlauthdata-clearcards}

Clear an auth device's card data in the cloud, before reading it from the device again.

**Request**

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `obj` | `object` | Yes | Parameters. |
| `obj.devices` | `string` | Yes | A single auth-device UUID. |

```json
{
  "action": "biz3ManageAccessCtlAuthData",
  "op": "clearCards",
  "obj": {
    "devices": "11111111-1111-4111-8111-111111111111"
  }
}
```

**Response**

| Field | Type | Description |
| --- | --- | --- |
| `success` | `boolean` | Whether it succeeded. |

::: info Note
Only the cloud data is cleared; the device keeps its own. Then use command 109 of [`biz3OperateIoT`](./bizapi_control.md#biz3operateiot-cmdcode-number-touch-pro) to make the device report again. The device must be online.
:::

### clearPasscodes <Badge type="tip" text="Account / API key" /> {#biz3manageaccessctlauthdata-clearpasscodes}

Clear an auth device's passcode data in the cloud, before reading it from the device again.

**Request**

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `obj` | `object` | Yes | Parameters. |
| `obj.devices` | `string` | Yes | A single auth-device UUID. |

```json
{
  "action": "biz3ManageAccessCtlAuthData",
  "op": "clearPasscodes",
  "obj": {
    "devices": "11111111-1111-4111-8111-111111111111"
  }
}
```

**Response**

| Field | Type | Description |
| --- | --- | --- |
| `success` | `boolean` | Whether it succeeded. |

::: info Note
Only the cloud data is cleared; the device keeps its own. Then use command 125 of [`biz3OperateIoT`](./bizapi_control.md#biz3operateiot-cmdcode-number-touch-pro) to make the device report again. The device must be online.
:::
