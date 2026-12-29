---
title: 成员与权限
---
# 成员与权限

先看 [WebSocket API](./bizapi.md) 了解连接方式和消息格式。示例是账号登录的写法，用 API Key 连接时请[换写 `action`](./bizapi.md#api-key-request)。全部方法的用途见[方法一览](./bizapi.md#methods)。

方法名后的标记：<Badge type="tip" text="账号 / API Key" /> 两种连接方式都能用，<Badge type="warning" text="仅账号" /> 只能用账号登录的连接。

## biz3GetLoginUser {#biz3getloginuser}

获取当前登录用户在指定空间（公司）中的身份信息与配额。

### `biz3GetLoginUser` <Badge type="warning" text="仅账号" /> {#biz3getloginuser-request}

获取当前用户在某个空间（公司）中的角色、可访问页面和配额。没有 `op`。

**请求**

| 字段 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| `email` | `string` | 是 | 空间（公司）ID，或登录邮箱。个人空间填 `ch_CandyhouseMobile`。 |

```json
{
  "action": "biz3GetLoginUser",
  "email": "<companyID>"
}
```

**响应**

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `data.customerInfo` | `object` | 当前用户在该空间的信息，见下。 |
| `data.customerInfo.companyID` | `string` | 空间（公司）ID，其他方法会用到。 |
| `data.customerInfo.subUUID` | `string` | 当前用户的用户 UUID。 |
| `data.customerInfo.name` | `string` | 空间名称。 |
| `data.customerInfo.employeeEmail` | `string` | 当前用户邮箱。 |
| `data.customerInfo.employeeName` | `string` | 当前用户名称。 |
| `data.customerInfo.mainEmail` | `string` | 主邮箱（添加成员时用于防止添加自己）。 |
| `data.customerInfo.tag` | `string[]` | 角色名。第一项为 `オーナー`（所有者）或 `マネージャー`（管理者）时可以访问全部页面。 |
| `data.customerInfo.access` | `string[]` | 可访问页面名列表（如 'ユーザー'、'デバイス（ドア・認証機器）'、'カード管理'、'全体履歴'、'開発者向け'）。 |
| `data.customerInfo.isSesameApp` | `boolean` | 是否为个人空间。 |
| `data.customerInfo.isAnonymous` | `boolean` | 是否为匿名/访客会话（App 内使用）。 |
| `data.customerInfo.isRootUser` | `boolean` | 是否为根用户。 |
| `data.customerInfo.envId` | `string` | 环境 ID（App 内作为 historyTag 使用）。 |
| `data.customerInfo.isCS` | `boolean` | 是否为客服账号（控制菜单显示）。 |
| `data.quotas` | `object` | 配额。`memberCount` 为成员上限，`lockCount` 为设备上限。 |

## biz3ManageCompany {#biz3managecompany}

空间（公司）的列表、创建、删除与改名。

### get <Badge type="warning" text="仅账号" /> {#biz3managecompany-get}

获取当前用户所属的全部空间列表。

**请求**

无额外参数。

```json
{
  "action": "biz3ManageCompany",
  "op": "get"
}
```

**响应**

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `success` | `boolean` | 操作是否成功。 |
| `data` | `array<object>` | 空间列表（仅 success 为 true 时使用）。 |
| `data[].companyID` | `string` | 空间 ID。 |
| `data[].name` | `string` | 空间名称。 |
| `data[].isSesameApp` | `boolean` | 是否为个人（Sesame App）空间；切换时决定跳转到 '/' 还是 '/biz'。 |
| `data[].feeLevel` | `object` | 套餐信息，包含 `level`、`isRootUser`、`subscriptionId`。 |
| `data[].tag` | `string[]` | 该空间中的角色（个人空间模式下用于判断 tag[0]==='オーナー'）。 |
| `data[].employeeEmail` | `string` | 该空间中的用户邮箱。 |

### add <Badge type="warning" text="仅账号" /> {#biz3managecompany-add}

新建一个空间（公司）。

**请求**

| 字段 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| `name` | `string` | 是 | 新空间名称。 |
| `employeeEmail` | `string` | 是 | 创建者邮箱（取自 customerInfo.employeeEmail）。 |
| `subUUID` | `string` | 是 | 创建者用户 UUID（取自 customerInfo.subUUID）。 |

```json
{
  "action": "biz3ManageCompany",
  "op": "add",
  "name": "New Office",
  "employeeEmail": "user@example.com",
  "subUUID": "00000000-0000-4000-8000-000000000001"
}
```

**响应**

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `success` | `boolean` | 操作是否成功。 |
| `data` | `object` | 新建的空间对象，直接追加到空间列表（结构同 get 的 data[]）。 |

### delete <Badge type="warning" text="仅账号" /> {#biz3managecompany-delete}

删除当前空间。

**请求**

| 字段 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| `companyID` | `string` | 是 | 要删除的空间 ID（priorityCompany 的 companyID）。 |

```json
{
  "action": "biz3ManageCompany",
  "op": "delete",
  "companyID": "<companyID>"
}
```

**响应**

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `success` | `boolean` | 操作是否成功。 |
| `message` | `string` | 失败时的错误信息。 |
| `data.deletedCompanyId` | `string` | 已删除的空间 ID，从列表移除。 |
| `data.curCompanyID` | `string` | 删除后应切换到的空间 ID。 |

### updateName <Badge type="warning" text="仅账号" /> {#biz3managecompany-updatename}

修改空间名称。

**请求**

| 字段 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| `obj` | `object` | 是 | 改名参数。 |
| `obj.companyID` | `string` | 是 | 空间 ID（priorityCompany 的 companyID）。 |
| `obj.name` | `string` | 是 | 新名称。 |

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

**响应**

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `success` | `boolean` | 操作是否成功。 |
| `data.companyID` | `string` | 被改名的空间 ID。 |
| `data.name` | `string` | 新名称。 |

## biz3ManageEmployee {#biz3manageemployee}

空间成员（联系人）的增删改查、排序与当前用户信息。

### get <Badge type="tip" text="账号 / API Key" /> {#biz3manageemployee-get}

获取空间的成员列表。数据通过 `pubEmployees` 分页返回。

**请求**

| 字段 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| `companyID` | `string` | 账号登录时必填 | 公司 ID。用 API Key 连接时不用填 |

```json
{
  "action": "biz3ManageEmployee",
  "op": "get",
  "companyID": "<companyID>"
}
```

**响应**

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `(op 'get' reply)` | `-` | 直接回复里没有成员数据，成员数据在下面的 `pubEmployees` 里。 |
| `pubEmployees: data.totalCount` | `number` | 推送消息（op='pubEmployees'）中的成员总数。 |
| `pubEmployees: data.data.page` | `number` | 页码，从 1 开始。 |
| `pubEmployees: data.data.list` | `array<object>` | 成员对象：subUUID、employeeName、employeeEmail、tag（角色名数组）、department、phone 等。 |

### add <Badge type="warning" text="仅账号" /> {#biz3manageemployee-add}

向空间添加成员：按邮箱/姓名添加（可 CSV 批量），或通过好友 QR 码添加。

**请求**

| 字段 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| `items` | `array<object>` | 是 | 要添加的成员数组。 |
| `items[].companyID` | `string` | 是 | 空间 ID。 |
| `items[].employeeEmail` | `string` | 否 | 成员邮箱（按邮箱添加时必填；不可与所有者邮箱相同）。 |
| `items[].employeeName` | `string` | 否 | 成员名称（按邮箱添加时必填）。 |
| `items[].tag` | `string[]` | 否 | 分配的角色名数组（CSV 导入时从角色列表选择，不含 'ゲスト'）。 |
| `items[].phone` | `string` | 否 | 电话（可选）。 |
| `items[].department` | `string` | 否 | 所属部门（可选）。 |
| `items[].friendID` | `string` | 否 | 好友的用户 UUID（小写）；通过 QR 码或 App 添加联系人时使用，此时不带邮箱/姓名。 |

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

**响应**

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `success` | `boolean` | 操作是否成功。 |
| `message` | `string` | 失败时的错误信息。 |

::: info 说明
`message` 为 `Limit Exceeded` 表示超过成员上限，为 `ユーザーは存在しません` 表示用户不存在。
:::

### update <Badge type="warning" text="仅账号" /> {#biz3manageemployee-update}

更新成员资料（名称/部门/电话），或修改当前用户自己的昵称。

**请求**

| 字段 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| `obj` | `object` | 是 | 更新内容；包含 companyID 及以下两种形式之一。 |
| `obj.companyID` | `string` | 是 | 空间 ID。 |
| `obj.subUUID` | `string` | 否 | 形式一：目标成员 UUID，同时只带一个要修改的字段。 |
| `obj.employeeName` | `string` | 否 | 形式一：新名称。 |
| `obj.department` | `string` | 否 | 形式一：新部门。 |
| `obj.phone` | `string` | 否 | 形式一：新电话。 |
| `obj.Name` | `string` | 否 | 形式二（修改自己的昵称）：固定为 'name'。 |
| `obj.Value` | `string` | 否 | 形式二：新昵称。 |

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

**响应**

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `success` | `boolean` | 操作是否成功。 |

### delete <Badge type="warning" text="仅账号" /> {#biz3manageemployee-delete}

从空间删除成员。

**请求**

| 字段 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| `items` | `array<object>` | 是 | 要删除的成员对象数组（列表中的完整成员对象，或至少 {subUUID, companyID}）。 |
| `items[].subUUID` | `string` | 是 | 成员 UUID。 |
| `items[].companyID` | `string` | 否 | 空间 ID（个人空间模式下显式传入）。 |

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

**响应**

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `success` | `boolean` | 操作是否成功。 |
| `message` | `string` | 失败时的错误信息。 |

### order <Badge type="warning" text="仅账号" /> {#biz3manageemployee-order}

保存成员列表的排列顺序。

**请求**

| 字段 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| `items` | `array<object>` | 是 | 按新顺序排列的全部联系人。 |
| `items[].friendUUID` | `string` | 是 | 联系人的 subUUID。 |
| `items[].rank` | `number` | 是 | 排序值 = -索引（0, -1, -2 ...），越大越靠前。 |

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

**响应**

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `success` | `boolean` | 操作是否成功。 |

### currentInfo <Badge type="warning" text="仅账号" /> {#biz3manageemployee-currentinfo}

获取当前登录用户自己的资料（昵称、邮箱、最近登录记录）。

**请求**

| 字段 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| `excludeLogins` | `boolean` | 否 | 为 true 时不需要最近登录记录（只在需要时附带）。 |

```json
{
  "action": "biz3ManageEmployee",
  "op": "currentInfo",
  "excludeLogins": true
}
```

**响应**

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `success` | `boolean` | 操作是否成功。 |
| `data.name` | `string` | 昵称。 |
| `data.email` | `string` | 邮箱。 |
| `data.sub` | `string` | 用户 ID。 |
| `data.recentLogins` | `string[]` | 最近的登录记录。每项是 JSON 字符串，解析后为单键对象的数组，包含 `model`（机型）和 `collectedAt`（时间）。 |

## biz3ManageEmployeeGroup {#biz3manageemployeegroup}

用户组的管理，以及用户组与设备组（组钥匙）的绑定关系。

### getGroups <Badge type="tip" text="账号 / API Key" /> {#biz3manageemployeegroup-getgroups}

获取空间内的全部用户组。

**请求**

| 字段 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| `cid` | `string` | 账号登录时必填 | 公司 ID。用 API Key 连接时不用填 |

```json
{
  "action": "biz3ManageEmployeeGroup",
  "op": "getGroups",
  "cid": "<companyID>"
}
```

**响应**

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `data` | `array<object>` | 用户组列表。 |
| `data[].gid` | `string` | 用户组 ID。 |
| `data[].name` | `string` | 用户组名称。 |
| `data[].uuids` | `string[]` | 组内成员的 subUUID 列表。 |
| `data[].deviceGroups` | `string[]` | 已绑定的设备组 gid 列表。 |

### add <Badge type="tip" text="账号 / API Key" /> {#biz3manageemployeegroup-add}

新建用户组。

**请求**

| 字段 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| `obj` | `object` | 是 | 新组参数。 |
| `obj.cid` | `string` | 账号登录时必填 | 公司 ID。用 API Key 连接时不用填 |
| `obj.name` | `string` | 是 | 组名。 |
| `obj.uuids` | `string[]` | 是 | 初始成员的 subUUID 列表。 |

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

**响应**

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `data` | `object` | 新建的用户组对象，直接追加到用户组列表（结构同 getGroups 的 data[]）。 |

### update <Badge type="tip" text="账号 / API Key" /> {#biz3manageemployeegroup-update}

修改用户组名称。

**请求**

| 字段 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| `obj` | `object` | 是 | 更新参数。 |
| `obj.cid` | `string` | 账号登录时必填 | 公司 ID。用 API Key 连接时不用填 |
| `obj.gid` | `string` | 是 | 用户组 ID。 |
| `obj.name` | `string` | 是 | 新组名。 |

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

**响应**

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `success` | `boolean` | 操作是否成功。 |

### deleteGroups <Badge type="tip" text="账号 / API Key" /> {#biz3manageemployeegroup-deletegroups}

批量删除用户组。

**请求**

| 字段 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| `cid` | `string` | 账号登录时必填 | 公司 ID。用 API Key 连接时不用填 |
| `objs` | `string[]` | 是 | 要删除的用户组 gid 列表（纯字符串数组）。 |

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

**响应**

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `success` | `boolean` | 是否成功。 |

::: info 说明
`objs` 是字符串数组，`cid` 在最外层。设备组的 `deleteGroups` 格式不同，请注意区分。
:::

### addBindUser <Badge type="tip" text="账号 / API Key" /> {#biz3manageemployeegroup-addbinduser}

向用户组添加成员。

**请求**

| 字段 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| `cid` | `string` | 账号登录时必填 | 公司 ID。用 API Key 连接时不用填 |
| `gid` | `string` | 是 | 用户组 ID。 |
| `uuids` | `string[]` | 是 | 该组当前已有成员的 subUUID 列表（添加前的状态）。 |
| `items` | `array<object>` | 是 | 要加入的成员对象（成员列表中的完整对象，含 subUUID 等）。 |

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

**响应**

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `success` | `boolean` | 操作是否成功。 |

### removeBindUser <Badge type="tip" text="账号 / API Key" /> {#biz3manageemployeegroup-removebinduser}

从用户组移除成员。

**请求**

| 字段 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| `cid` | `string` | 账号登录时必填 | 公司 ID。用 API Key 连接时不用填 |
| `gid` | `string` | 是 | 用户组 ID。 |
| `uuids` | `string[]` | 是 | 该组当前已有成员的 subUUID 列表（移除前）。 |
| `items` | `array<{subUUID: string}>` | 是 | 要移除的成员，仅含 subUUID。 |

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

**响应**

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `success` | `boolean` | 操作是否成功。 |

### getBindDeviceGroup <Badge type="tip" text="账号 / API Key" /> {#biz3manageemployeegroup-getbinddevicegroup}

获取某用户组被授予的设备组钥匙（组钥匙）。

**请求**

| 字段 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| `gid` | `string` | 是 | 用户组 ID。 |

```json
{
  "action": "biz3ManageEmployeeGroup",
  "op": "getBindDeviceGroup",
  "gid": "<gid>"
}
```

**响应**

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `data` | `array<object>` | 绑定记录列表。 |
| `data[].mid` | `string` | 用户组 ID（member group）。 |
| `data[].did` | `string` | 设备组 ID（device group）。 |
| `data[].keyLevel` | `number\|string` | 钥匙等级：0=所有者、1=管理者、2=访客。 |
| `data[].startTime` | `number` | 有效期开始（Unix 秒）；为空表示常时可用。 |
| `data[].endTime` | `number` | 有效期结束（Unix 秒）。 |

### removeBindDeviceGroup <Badge type="tip" text="账号 / API Key" /> {#biz3manageemployeegroup-removebinddevicegroup}

解除用户组与某设备组之间的组钥匙。

**请求**

| 字段 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| `cid` | `string` | 账号登录时必填 | 公司 ID。用 API Key 连接时不用填 |
| `mid` | `string` | 是 | 用户组 ID。 |
| `did` | `string` | 是 | 设备组 ID。 |
| `keyLevel` | `number\|string` | 是 | 该绑定记录的钥匙等级（取自 getBindDeviceGroup）。 |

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

**响应**

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `success` | `boolean` | 操作是否成功。 |

## biz3ManageDeviceGroup {#biz3managedevicegroup}

设备组（门组）的管理，以及设备组与用户组（组钥匙）的绑定关系。

### getGroups <Badge type="tip" text="账号 / API Key" /> {#biz3managedevicegroup-getgroups}

获取空间内的全部设备组。

**请求**

| 字段 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| `cid` | `string` | 账号登录时必填 | 公司 ID。用 API Key 连接时不用填 |

```json
{
  "action": "biz3ManageDeviceGroup",
  "op": "getGroups",
  "cid": "<companyID>"
}
```

**响应**

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `data` | `array<object>` | 设备组列表。 |
| `data[].gid` | `string` | 设备组 ID。 |
| `data[].name` | `string` | 设备组名称。 |
| `data[].uuids` | `string[]` | 组内设备的 deviceUUID 列表。 |
| `data[].employeeGroups` | `string[]` | 已绑定的用户组 gid 列表。 |

### add <Badge type="tip" text="账号 / API Key" /> {#biz3managedevicegroup-add}

新建设备组。

**请求**

| 字段 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| `obj` | `object` | 是 | 新组参数。 |
| `obj.name` | `string` | 是 | 组名。 |
| `obj.cid` | `string` | 账号登录时必填 | 公司 ID。用 API Key 连接时不用填 |
| `obj.uuids` | `string[]` | 是 | 初始设备的 deviceUUID 列表。 |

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

**响应**

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `success` | `boolean` | 是否成功。 |

### update <Badge type="tip" text="账号 / API Key" /> {#biz3managedevicegroup-update}

修改设备组名称。

**请求**

| 字段 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| `obj` | `object` | 是 | 更新参数。 |
| `obj.cid` | `string` | 账号登录时必填 | 公司 ID。用 API Key 连接时不用填 |
| `obj.gid` | `string` | 是 | 设备组 ID。 |
| `obj.name` | `string` | 是 | 新组名。 |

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

**响应**

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `success` | `boolean` | 操作是否成功。 |

### deleteGroups <Badge type="tip" text="账号 / API Key" /> {#biz3managedevicegroup-deletegroups}

批量删除设备组。

**请求**

| 字段 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| `objs` | `array<{gid: string, cid: string}>` | 是 | 要删除的设备组，每项含 `gid` 和 `cid`（公司 ID，用 API Key 连接时不用填）。 |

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

**响应**

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `success` | `boolean` | 是否成功。 |

::: info 说明
`objs` 是对象数组，`cid` 在每个对象里。用户组的 `deleteGroups` 格式不同，请注意区分。
:::

### addBindDevice <Badge type="tip" text="账号 / API Key" /> {#biz3managedevicegroup-addbinddevice}

向设备组添加设备。

**请求**

| 字段 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| `cid` | `string` | 账号登录时必填 | 公司 ID。用 API Key 连接时不用填 |
| `gid` | `string` | 是 | 设备组 ID。 |
| `uuids` | `string[]` | 是 | 该组当前已有设备的 deviceUUID 列表（添加前）。 |
| `items` | `array<object>` | 是 | 要加入的设备对象（设备列表中的完整对象，如 deviceUUID、deviceName、deviceModel、secretKey、keyLevel、stateInfo 等）。 |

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

**响应**

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `success` | `boolean` | 是否成功。 |

::: info 说明
`items` 里的设备对象取自 [`biz3ManageDevice`](./bizapi_devices.md#biz3managedevice) 的返回。
:::

### removeBindDevice <Badge type="tip" text="账号 / API Key" /> {#biz3managedevicegroup-removebinddevice}

从设备组移除设备。

**请求**

| 字段 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| `cid` | `string` | 账号登录时必填 | 公司 ID。用 API Key 连接时不用填 |
| `gid` | `string` | 是 | 设备组 ID。 |
| `uuids` | `string[]` | 是 | 该组当前已有设备的 deviceUUID 列表（移除前）。 |
| `items` | `array<{deviceUUID: string, secretKey: string}>` | 是 | 要移除的设备，仅含 deviceUUID 与 secretKey。 |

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

**响应**

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `success` | `boolean` | 是否成功。 |

### getBindUserGroup <Badge type="tip" text="账号 / API Key" /> {#biz3managedevicegroup-getbindusergroup}

获取某设备组授予了组钥匙的用户组。

**请求**

| 字段 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| `gid` | `string` | 是 | 设备组 ID。 |

```json
{
  "action": "biz3ManageDeviceGroup",
  "op": "getBindUserGroup",
  "gid": "<deviceGroupGid>"
}
```

**响应**

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `data` | `array<object>` | 绑定记录列表。 |
| `data[].mid` | `string` | 用户组 ID。 |
| `data[].keyLevel` | `number\|string` | 钥匙等级：0=所有者、1=管理者、2=访客。 |
| `data[].startTime` | `number` | 有效期开始（Unix 秒）；为空表示常时可用。 |
| `data[].endTime` | `number` | 有效期结束（Unix 秒）。 |

### removeBindUserGroup <Badge type="tip" text="账号 / API Key" /> {#biz3managedevicegroup-removebindusergroup}

解除设备组与某用户组之间的组钥匙。

**请求**

| 字段 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| `cid` | `string` | 账号登录时必填 | 公司 ID。用 API Key 连接时不用填 |
| `mid` | `string` | 是 | 用户组 ID。 |
| `did` | `string` | 是 | 设备组 ID。 |
| `keyLevel` | `number\|string` | 是 | 该绑定记录的钥匙等级（取自 getBindUserGroup）。 |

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

**响应**

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `success` | `boolean` | 是否成功。 |

## biz3ManageEmployeeDevice {#biz3manageemployeedevice}

成员的设备钥匙：分享、撤销、查询、按组分享、访客钥匙标签与分享 QR 码。

### add <Badge type="tip" text="账号 / API Key" /> {#biz3manageemployeedevice-add}

把设备钥匙分享给一个或多个成员（成员×设备 的组合逐条列出）。

**请求**

| 字段 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| `items` | `array<object>` | 是 | 要分享的钥匙，每项对应一个「成员 × 设备」。 |
| `items[].subUUID` | `string` | 是 | 接收钥匙的成员 UUID。 |
| `items[].deviceUUID` | `string` | 是 | 设备 UUID。 |
| `items[].keyLevel` | `number` | 是 | 钥匙等级：0=所有者（オーナー）、1=管理者（マネージャー）、2=访客（ゲスト）。 |
| `items[].deviceModel` | `string` | 否 | 设备型号（取自设备列表）。 |
| `items[].deviceName` | `string` | 否 | 设备名称（取自设备列表）。 |
| `items[].keyIndex` | `string` | 否 | 钥匙索引（取自设备列表）。 |
| `items[].secretKey` | `string` | 否 | 设备密钥（取自设备列表）。keyLevel=2 时服务端会改为生成新的访客钥匙 ID。 |
| `items[].sesame2PublicKey` | `string` | 否 | 设备公钥（取自设备列表）。 |
| `items[].startTime` | `number` | 否 | 访客钥匙的生效开始时间（Unix 秒），仅 keyLevel=2 时使用；不填则不限。 |
| `items[].endTime` | `number` | 否 | 访客钥匙的生效结束时间（Unix 秒），仅 keyLevel=2 时使用；不填则不限。 |
| `items[].keyName` | `string` | 否 | 访客钥匙名称，仅 keyLevel=2 时使用；不填则用当前时间戳。 |
| `items[].historyTag` | `string` | 否 | 访客钥匙的历史记录标签，仅 keyLevel=2 时使用。 |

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

**响应**

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `success` | `boolean` | 操作是否成功。 |

::: info 说明
持有所有者钥匙的人才能分享所有者钥匙（`keyLevel` 为 0）。访客钥匙不能再分享。
:::

### del <Badge type="tip" text="账号 / API Key" /> {#biz3manageemployeedevice-del}

撤销成员的设备钥匙，或删除访客钥匙。

**请求**

| 字段 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| `deviceUUID` | `string` | 是 | 设备 UUID。 |
| `subUUID` | `string` | 否 | 形式一：要撤销钥匙的成员 UUID。 |
| `guestKeyId` | `string` | 否 | 形式二：访客钥匙 ID（用户带 guestKeyId 时使用）。 |
| `randomTag` | `string` | 否 | 形式二必填：用设备 secretKey 对当前 Unix 秒（小端 4 字节的第 1~3 字节）做 AES-CMAC 后取前 8 个十六进制字符。 |

```json
{
  "action": "biz3ManageEmployeeDevice",
  "op": "del",
  "subUUID": "00000000-0000-4000-8000-000000000002",
  "deviceUUID": "11111111-1111-4111-8111-111111111111"
}
```

**响应**

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `success` | `boolean` | 操作是否成功。 |

### get <Badge type="tip" text="账号 / API Key" /> {#biz3manageemployeedevice-get}

获取某成员持有的全部设备钥匙。

**请求**

| 字段 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| `subUUID` | `string` | 是 | 成员 UUID。 |

```json
{
  "action": "biz3ManageEmployeeDevice",
  "op": "get",
  "subUUID": "00000000-0000-4000-8000-000000000002"
}
```

**响应**

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `success` | `boolean` | 操作是否成功。 |
| `data` | `array<object>` | 钥匙列表。 |
| `data[].deviceUUID` | `string` | 设备 UUID。 |
| `data[].subUUID` | `string` | 持有者 UUID。 |
| `data[].keyLevel` | `number\|string` | 钥匙等级：0=所有者（オーナー）、1=管理者（マネージャー）、2=访客（ゲスト）。 |
| `data[].startAt` | `number` | 有效期开始（Unix 秒）；与 endAt 都有值时为临时钥匙。 |
| `data[].endAt` | `number` | 有效期结束（Unix 秒）。 |

### group <Badge type="tip" text="账号 / API Key" /> {#biz3manageemployeedevice-group}

把一组设备组的钥匙分享给一个用户组（组钥匙）。

**请求**

| 字段 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| `companyID` | `string` | 账号登录时必填 | 公司 ID。用 API Key 连接时不用填 |
| `keyLevel` | `string` | 是 | 钥匙等级字符串：'0'=所有者、'1'=管理者、'2'=访客。 |
| `members` | `string[]` | 是 | 用户组成员的 subUUID 列表。 |
| `devices` | `string[]` | 是 | 所选设备组中全部设备的 deviceUUID（去重）。 |
| `mid` | `string` | 是 | 用户组 gid。 |
| `dids` | `string[]` | 是 | 所选设备组 gid 列表。 |
| `startTime` | `number\|string` | 否 | 仅 keyLevel='2' 时发送：临时使用开始（Unix 秒），常时使用为空字符串。 |
| `endTime` | `number\|string` | 否 | 仅 keyLevel='2' 时发送：临时使用结束（Unix 秒），常时使用为空字符串。 |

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

**响应**

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `success` | `boolean` | 是否成功。 |

### updateGuestTag <Badge type="tip" text="账号 / API Key" /> {#biz3manageemployeedevice-updateguesttag}

修改访客钥匙的显示名称（标签）。

**请求**

| 字段 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| `deviceUUID` | `string` | 是 | 设备 UUID。 |
| `guestKeyId` | `string` | 是 | 访客钥匙 ID。 |
| `keyName` | `string` | 是 | 新名称。 |

```json
{
  "action": "biz3ManageEmployeeDevice",
  "op": "updateGuestTag",
  "deviceUUID": "11111111-1111-4111-8111-111111111111",
  "guestKeyId": "<guestKeyId>",
  "keyName": "Visitor"
}
```

**响应**

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `success` | `boolean` | 操作是否成功。 |

### generateQRToken <Badge type="tip" text="账号 / API Key" /> {#biz3manageemployeedevice-generateqrtoken}

生成用于分享设备钥匙的 QR 码 token。

**请求**

| 字段 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| `deviceUUID` | `string` | 是 | 设备 UUID。 |
| `keyLevel` | `number` | 是 | 钥匙等级：0=所有者、1=管理者、2=访客。不能高于自己的等级。 |
| `guestKeyId` | `string` | 否 | 分享已有访客钥匙时的访客钥匙 ID。 |
| `name` | `string` | 否 | 分享已有访客钥匙时的钥匙名称。 |
| `isSecure` | `boolean` | 否 | 仅在关闭安全模式时发送 false；省略即为安全模式。 |

```json
{
  "action": "biz3ManageEmployeeDevice",
  "op": "generateQRToken",
  "deviceUUID": "11111111-1111-4111-8111-111111111111",
  "keyLevel": 2
}
```

**响应**

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `success` | `boolean` | 操作是否成功。 |
| `data.qrToken` | `string` | 二维码的内容（URL）。 |

### redeemQRToken <Badge type="warning" text="仅账号" /> {#biz3manageemployeedevice-redeemqrtoken}

用扫描到的 QR 码 URL 向服务器兑换真实的设备钥匙内容。

**请求**

| 字段 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| `qrToken` | `string` | 是 | 扫描得到的二维码 URL。 |

```json
{
  "action": "biz3ManageEmployeeDevice",
  "op": "redeemQRToken",
  "qrToken": "https://example.com/qr?t=..."
}
```

**响应**

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `success` | `boolean` | 操作是否成功。 |
| `message` | `string` | 失败时的错误信息。 |
| `data` | `string` | 兑换后的 URL，其 'sk' 参数为 base64 的设备钥匙数据（首字节为产品类型，后续含 secretKey、公钥、keyIndex 等）。 |

::: info 说明
兑换时云端已经把设备加入到账号，不需要再添加。
:::

## biz3ManageRole {#biz3managerole}

空间角色（ロール）及其可访问页面的管理。

### get <Badge type="tip" text="账号 / API Key" /> {#biz3managerole-get}

获取空间内的全部角色。

**请求**

| 字段 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| `companyID` | `string` | 账号登录时必填 | 公司 ID。用 API Key 连接时不用填 |

```json
{
  "action": "biz3ManageRole",
  "op": "get",
  "companyID": "<companyID>"
}
```

**响应**

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `success` | `boolean` | 操作是否成功。 |
| `message` | `string` | 失败时的错误信息。 |
| `data` | `array<object>` | 角色列表。 |
| `data[].tag` | `string` | 角色名；内置角色为 'オーナー'、'マネージャー'、'ゲスト'。 |
| `data[].access` | `string[]` | 可访问页面名列表。 |
| `data[].companyID` | `string` | 空间 ID。 |

::: info 说明
所有者和管理者固定可以访问全部页面。
:::

### post <Badge type="warning" text="仅账号" /> {#biz3managerole-post}

新建角色或覆盖已有角色的可访问页面。

**请求**

| 字段 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| `companyID` | `string` | 是 | 空间 ID。 |
| `tag` | `string` | 是 | 角色名。 |
| `access` | `string[]` | 是 | 可访问页面名列表，取值来自：'ユーザー'、'デバイス（ドア・認証機器）'、'カード管理'、'全体履歴'、'開発者向け'。 |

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

**响应**

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `success` | `boolean` | 操作是否成功。 |
| `message` | `string` | 失败时的错误信息。 |

::: info 说明
修改已有角色时会整个覆盖，请传完整的角色对象。
:::

### delete <Badge type="warning" text="仅账号" /> {#biz3managerole-delete}

删除角色。

**请求**

| 字段 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| `companyID` | `string` | 是 | 空间 ID。 |
| `tag` | `string` | 是 | 要删除的角色名。 |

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

**响应**

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `success` | `boolean` | 操作是否成功。 |
| `message` | `string` | 失败时的错误信息。 |

## biz3ManageAccessCtlAuthData {#biz3manageaccessctlauthdata}

管理云端保存的卡片和密码数据（Sesame Touch 等认证设备）。设备本身的读写用 [`biz3OperateIoT`](./bizapi_control.md#biz3operateiot-cmdcode-number-touch-pro)。

### getCards <Badge type="tip" text="账号 / API Key" /> {#biz3manageaccessctlauthdata-getcards}

获取认证设备上当前的卡片。数据通过 `pubCardLinkedIDs` 按设备分页返回。

**请求**

| 字段 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| `obj` | `object` | 是 | 查询参数。 |
| `obj.devices` | `string` | 是 | 以逗号分隔的认证设备 deviceUUID。 |

```json
{
  "action": "biz3ManageAccessCtlAuthData",
  "op": "getCards",
  "obj": {
    "devices": "11111111-1111-4111-8111-111111111111,11111111-1111-4111-8111-111111111112"
  }
}
```

**响应**

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `(op 'getCards' reply)` | `-` | 直接回复仅用于标记加载完成，不读取字段。 |
| `pubCardLinkedIDs: data.deviceUUID` | `string` | 推送（op='pubCardLinkedIDs'）所属的认证设备 UUID。 |
| `pubCardLinkedIDs: data.page` | `number` | 页码；1 表示替换该设备的列表，其余追加。 |
| `pubCardLinkedIDs: data.list` | `array<object>` | 卡片：`cardID`、`name` 名称、`nameUUID`、`cardType` 类型、`deviceID` 认证设备 UUID、`subUUID` 持有成员。 |

::: info 说明
已删除的卡片不包含在内，需要时用 `getCardsByStpDevice`。
:::

### getPasscodes <Badge type="tip" text="账号 / API Key" /> {#biz3manageaccessctlauthdata-getpasscodes}

获取认证设备上当前的密码。数据通过 `pubPasscodeLinkedIDs` 按设备分页返回。

**请求**

| 字段 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| `obj` | `object` | 是 | 查询参数。 |
| `obj.devices` | `string` | 是 | 以逗号分隔的认证设备 deviceUUID。 |

```json
{
  "action": "biz3ManageAccessCtlAuthData",
  "op": "getPasscodes",
  "obj": {
    "devices": "11111111-1111-4111-8111-111111111111"
  }
}
```

**响应**

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `(op 'getPasscodes' reply)` | `-` | 直接回复仅用于标记加载完成。 |
| `pubPasscodeLinkedIDs: data.deviceUUID` | `string` | 推送所属的认证设备 UUID。 |
| `pubPasscodeLinkedIDs: data.page` | `number` | 页码；1 表示替换，其余追加。 |
| `pubPasscodeLinkedIDs: data.list` | `array<object>` | 密码：`passwordID`、`name` 名称、`nameUUID`、`passwordType` 类型、`deviceID` 认证设备 UUID。 |

### getCardsByStpDevice <Badge type="tip" text="账号 / API Key" /> {#biz3manageaccessctlauthdata-getcardsbystpdevice}

分页获取某认证设备登记过的全部卡片，包含已删除的。

**请求**

| 字段 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| `obj` | `object` | 是 | 查询参数。 |
| `obj.stpDeviceUUID` | `string` | 是 | 认证设备 UUID。 |
| `obj.lastKey` | `string\|null` | 否 | 分页游标；首页为 null，之后传上次响应的 lastKey。 |
| `obj.pageSize` | `number` | 否 | 每页数量，默认 500。 |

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

**响应**

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `success` | `boolean` | 操作是否成功。 |
| `message` | `string` | 失败时的错误信息。 |
| `data.list` | `array<object>` | 卡片记录；导出时读取 cardID、cardNameUUID、name、timestamp。 |
| `data.lastKey` | `string\|null` | 不透明游标；为空表示已取完。 |
| `data.total` | `number` | 总数。 |

::: info 说明
同一张卡片只返回一次（按 `cardID` 去重）。
:::

### updateCardName <Badge type="tip" text="账号 / API Key" /> {#biz3manageaccessctlauthdata-updatecardname}

设置卡片的名称。

**请求**

| 字段 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| `obj` | `object` | 是 | 卡片参数。 |
| `obj.cardID` | `string` | 是 | 卡片 ID（十六进制字符串）。 |
| `obj.name` | `string` | 是 | 卡片名称。 |
| `obj.cardNameUUID` | `string` | 是 | 卡片名称 UUID（UUID v4）。 |
| `obj.timestamp` | `number` | 是 | 当前时间，毫秒。 |
| `obj.cardType` | `string` | 是 | 卡片类型（可能为空字符串）。 |
| `obj.stpDeviceUUID` | `string` | 是 | 认证设备 UUID。 |
| `obj.ownerSubUUID` | `string` | 否 | 持有成员 UUID（新卡片登记流程中会附带）。 |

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

**响应**

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `success` | `boolean` | 操作是否成功。 |
| `reqContext` | `object` | 请求中的 `obj` 原样返回。 |

::: info 说明
现有的 `nameUUID` 不是 UUID v4 时，请先用 [`biz3OperateIoT`](./bizapi_control.md#biz3operateiot-cmdcode-number-touch-pro) 的命令 107 把新的 UUID 写入设备，再调用。
:::

### updatePasscodeName <Badge type="tip" text="账号 / API Key" /> {#biz3manageaccessctlauthdata-updatepasscodename}

设置密码的名称。

**请求**

| 字段 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| `obj` | `object` | 是 | 密码参数。 |
| `obj.keyBoardPassCode` | `string` | 是 | 密码 ID（每位数字编码为两位十六进制，如 123 -> '010203'）。 |
| `obj.name` | `string` | 是 | 密码名称。 |
| `obj.keyBoardPassCodeNameUUID` | `string` | 是 | 密码名称 UUID（UUID v4）。 |
| `obj.timestamp` | `number` | 是 | 当前时间，毫秒。 |
| `obj.type` | `string` | 是 | 密码类型（可能为空字符串）。 |
| `obj.stpDeviceUUID` | `string` | 是 | 认证设备 UUID。 |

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

**响应**

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `success` | `boolean` | 操作是否成功。 |
| `reqContext` | `object` | 请求中的 `obj` 原样返回。 |

::: info 说明
现有的 `nameUUID` 不是 UUID v4 时，请先用 [`biz3OperateIoT`](./bizapi_control.md#biz3operateiot-cmdcode-number-touch-pro) 的命令 123 把新的 UUID 写入设备，再调用。
:::

### updateCardOwner <Badge type="warning" text="仅账号" /> {#biz3manageaccessctlauthdata-updatecardowner}

设置或解除卡片的持有成员。

**请求**

| 字段 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| `obj` | `object` | 是 | 参数（新卡片登记流程中会发送与 updateCardName 相同的完整对象）。 |
| `obj.cardID` | `string` | 是 | 卡片 ID。 |
| `obj.ownerSubUUID` | `string` | 是 | 持有成员的 `subUUID`；空字符串表示解除绑定。 |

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

**响应**

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `reqContext.cardID` | `string` | 回显的卡片 ID。 |
| `reqContext.ownerSubUUID` | `string` | 持有成员的 `subUUID`，与请求相同。 |

### postCards <Badge type="tip" text="账号 / API Key" /> {#biz3manageaccessctlauthdata-postcards}

把已写入设备的卡片保存到云端。

**请求**

| 字段 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| `deviceUUID` | `string` | 是 | 认证设备 UUID。 |
| `list` | `array<object>` | 是 | 卡片列表（不能为空）。 |
| `list[].cardID` | `string` | 是 | 卡片 ID（十六进制）。 |
| `list[].name` | `string` | 是 | 卡片名称（CSV 'カード名'/name 列）。 |
| `list[].nameUUID` | `string` | 是 | 名称的 UUID，由调用方生成（小写、带连字符）。 |
| `list[].cardType` | `string` | 是 | 卡片类型，默认 '02'。 |
| `list[].memberID` | `string` | 否 | CSV 'ユーザー' 列匹配到的成员 subUUID。 |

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

**响应**

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `success` | `boolean` | 是否成功。 |

::: info 说明
请先用 [`biz3OperateIoT`](./bizapi_control.md#biz3operateiot-cmdcode-number-touch-pro) 的命令 140 / 182 写入设备，成功后再调用。
:::

### postPasscodes <Badge type="tip" text="账号 / API Key" /> {#biz3manageaccessctlauthdata-postpasscodes}

把已写入设备的密码保存到云端。

**请求**

| 字段 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| `deviceUUID` | `string` | 是 | 认证设备 UUID。 |
| `list` | `array<object>` | 是 | 密码列表（不能为空）。 |
| `list[].passwordID` | `string` | 是 | 密码 ID（每位数字编码为两位十六进制，大写）。 |
| `list[].name` | `string` | 是 | 密码名称（CSV '暗証番号名' 列）。 |
| `list[].nameUUID` | `string` | 是 | 名称的 UUID，由调用方生成（小写、带连字符）。 |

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

**响应**

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `success` | `boolean` | 是否成功。 |

::: info 说明
请先用 [`biz3OperateIoT`](./bizapi_control.md#biz3operateiot-cmdcode-number-touch-pro) 的命令 138 / 184 写入设备，成功后再调用。
:::

### delCards <Badge type="tip" text="账号 / API Key" /> {#biz3manageaccessctlauthdata-delcards}

设备上删除卡片后，删除云端对应的数据。

**请求**

| 字段 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| `items` | `array<{deviceID: string, cardID: string}>` | 是 | 要删除的卡片；deviceID 为认证设备 UUID（从 IoT topic 'stp&lt;uuid>cmd' 截取）。 |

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

**响应**

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `success` | `boolean` | 是否成功。 |

### delPasscodes <Badge type="tip" text="账号 / API Key" /> {#biz3manageaccessctlauthdata-delpasscodes}

设备上删除密码后，删除云端对应的数据。

**请求**

| 字段 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| `items` | `array<{deviceID: string, passwordID: string}>` | 是 | 要删除的密码；deviceID 为认证设备 UUID。 |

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

**响应**

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `success` | `boolean` | 是否成功。 |

### clearCards <Badge type="tip" text="账号 / API Key" /> {#biz3manageaccessctlauthdata-clearcards}

清空云端保存的某认证设备的卡片数据，用于重新从设备读取。

**请求**

| 字段 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| `obj` | `object` | 是 | 参数。 |
| `obj.devices` | `string` | 是 | 单个认证设备 UUID。 |

```json
{
  "action": "biz3ManageAccessCtlAuthData",
  "op": "clearCards",
  "obj": {
    "devices": "11111111-1111-4111-8111-111111111111"
  }
}
```

**响应**

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `success` | `boolean` | 是否成功。 |

::: info 说明
只清空云端的数据，设备上的不变。之后用 [`biz3OperateIoT`](./bizapi_control.md#biz3operateiot-cmdcode-number-touch-pro) 的命令 109 让设备重新上报，设备需要在线。
:::

### clearPasscodes <Badge type="tip" text="账号 / API Key" /> {#biz3manageaccessctlauthdata-clearpasscodes}

清空云端保存的某认证设备的密码数据，用于重新从设备读取。

**请求**

| 字段 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| `obj` | `object` | 是 | 参数。 |
| `obj.devices` | `string` | 是 | 单个认证设备 UUID。 |

```json
{
  "action": "biz3ManageAccessCtlAuthData",
  "op": "clearPasscodes",
  "obj": {
    "devices": "11111111-1111-4111-8111-111111111111"
  }
}
```

**响应**

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `success` | `boolean` | 是否成功。 |

::: info 说明
只清空云端的数据，设备上的不变。之后用 [`biz3OperateIoT`](./bizapi_control.md#biz3operateiot-cmdcode-number-touch-pro) 的命令 125 让设备重新上报，设备需要在线。
:::
