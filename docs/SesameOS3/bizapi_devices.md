---
title: 设备与历史
---
# 设备与历史

先看 [WebSocket API](./bizapi.md) 了解连接方式和消息格式。示例是账号登录的写法，用 API Key 连接时请[换写 `action`](./bizapi.md#api-key-request)。全部方法的用途见[方法一览](./bizapi.md#methods)。

方法名后的标记：<Badge type="tip" text="账号 / API Key" /> 两种连接方式都能用，<Badge type="warning" text="仅账号" /> 只能用账号登录的连接。

## biz3ManageDevice {#biz3managedevice}

设备管理：获取个人/公司设备列表、添加/移除设备、改名、继电器使能、排序、推送通知设置、充电电池开关、获取单设备状态。

### getUserDevice <Badge type="tip" text="账号 / API Key" /> {#biz3managedevice-getuserdevice}

获取当前登录用户个人持有的所有设备钥匙。用 API Key 连接时，取得的是组织所有者的个人设备，需要[满足条件](./bizapi.md#personal-devices)。

**请求**

无额外参数。

```json
{
  "action": "biz3ManageDevice",
  "op": "getUserDevice"
}
```

**响应**

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `op` | `string ("PubedUserDevice")` | 数据以 op=PubedUserDevice 的推送消息分页返回，而不是 op=getUserDevice。 |
| `data.totalPage` | `number (integer)` | 总页数。 |
| `data.data.page` | `number (integer, 1-based)` | 当前页码，从 1 开始。 |
| `data.data.list` | `array of device objects` | 本页的设备。 |

::: info 说明
数据分页返回。请收齐第 1 页到 `totalPage` 后再使用，缺页或 `deviceUUID` 重复时重新获取。
:::

### getCompanyDevice <Badge type="tip" text="账号 / API Key" /> {#biz3managedevice-getcompanydevice}

获取公司下登记的全部设备。获取后，这条连接会收到这些设备的状态变化。

**请求**

| 字段 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| `companyID` | `string` | 账号登录时必填 | 公司 ID。用 API Key 连接时不用填 |

```json
{
  "action": "biz3ManageDevice",
  "op": "getCompanyDevice",
  "companyID": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx"
}
```

**响应**

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `op` | `string ("PubedCompanyDevice")` | 数据以 op=PubedCompanyDevice 的推送消息分页返回。 |
| `data.totalPage` | `number (integer)` | 总页数。 |
| `data.data.page` | `number (integer, 1-based)` | 当前页码，从 1 开始。 |
| `data.data.list` | `array of device objects` | 本页的设备，包含状态 `stateInfo` 和排序用的 `orderKey`。 |

::: info 说明
分页方式与 `getUserDevice` 相同。状态变化以 [`pubDeviceStateChange`](./bizapi_control.md#biz3triggerlocker-pubdevicestatechange-server-push) 推送。重新连接后需要再获取一次，才会继续收到推送。
:::

### add <Badge type="tip" text="账号 / API Key" /> {#biz3managedevice-add}

将一个或多个设备钥匙登记（或更新）到公司。

**请求**

| 字段 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| `companyID` | `string` | 账号登录时必填 | 公司 ID。用 API Key 连接时不用填 |
| `items` | `array of objects` | 是 | 设备钥匙对象数组。由二维码解析时字段为 {secretKey(hex), keyIndex(hex), sesame2PublicKey(hex), keyLevel(number), deviceModel(string), deviceName(string), deviceUUID(string, 大写)}；其他调用方直接传入 getUserDevice/getCompanyDevice 返回的设备对象，或 App 原生侧返回的钥匙对象。 |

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

**响应**

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `success` | `boolean` | 是否成功。 |
| `message` | `string` | 失败信息；为 "Limit Exceeded" 时表示设备数达到套餐上限。 |

::: info 说明
- 调用者必须是设备的所有者。
- 设备数量受套餐限制，超过时 `message` 为 `Limit Exceeded`。
- 对已登记的设备再次调用会更新它的信息。
:::

### del <Badge type="tip" text="账号 / API Key" /> {#biz3managedevice-del}

从公司中移除设备钥匙。

**请求**

| 字段 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| `companyID` | `string` | 账号登录时必填 | 公司 ID。用 API Key 连接时不用填 |
| `items` | `array of {deviceUUID: string, subUUID: string}` | 是 | 要移除的钥匙列表，每项为设备 UUID 与持有者 subUUID。 |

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

**响应**

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `success` | `boolean` | 是否成功。 |
| `message` | `string` | 失败信息。 |

::: info 说明
只是从公司中移除，不会重置设备。
:::

### updateName <Badge type="tip" text="账号 / API Key" /> {#biz3managedevice-updatename}

修改设备在用户钥匙上的显示名称。

**请求**

| 字段 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| `obj.subUUID` | `string` | 是 | 当前用户的 subUUID。 |
| `obj.deviceUUID` | `string` | 是 | 设备 UUID。 |
| `obj.deviceName` | `string` | 是 | 新名称（非空）。 |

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

**响应**

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `success` | `boolean` | 是否成功。 |
| `reqContext.deviceUUID` | `string` | 设备 UUID，与请求相同。 |
| `reqContext.deviceName` | `string` | 新名称，与请求相同。 |

::: info 说明
参数放在 `obj` 里，不在最外层。
:::

### updateRelayEnable <Badge type="tip" text="账号 / API Key" /> {#biz3managedevice-updaterelayenable}

设置 Hub 3 LTE 每一路继电器是否启用。

**请求**

| 字段 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| `obj.deviceUUID` | `string` | 是 | Hub 3 设备 UUID。 |
| `obj.enable1` | `number (0\|1)` | 否 | 第 1 路继电器使能，1=启用，0=停用。 |
| `obj.enable2` | `number (0\|1)` | 否 | 第 2 路继电器使能，1=启用，0=停用。 |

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

**响应**

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `success` | `boolean` | 是否成功。 |

::: info 说明
只传要改的那一路。读取时，`stateInfo.relayInfo.enableN` 缺失表示启用。
:::

### updateDeviceOrderKey <Badge type="warning" text="仅账号" /> {#biz3managedevice-updatedeviceorderkey}

调整某个设备在设备列表中的位置。

**请求**

| 字段 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| `obj.subUUID` | `string` | 是 | 被移动设备钥匙的 subUUID。 |
| `obj.deviceUUID` | `string` | 是 | 被移动设备的 UUID。 |
| `obj.prevKey` | `string` | 否 | 新位置前一个设备的 orderKey；移到最前时为空。 |
| `obj.nextKey` | `string` | 否 | 新位置后一个设备的 orderKey；移到最后时为空。 |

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

**响应**

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `success` | `boolean` | 是否成功。新的 `orderKey` 请重新获取设备列表取得。 |

::: info 说明
`orderKey` 由云端生成，从设备列表取得。
:::

### notifyList <Badge type="warning" text="仅账号" /> {#biz3managedevice-notifylist}

查询每个设备是否开启了推送通知（按手机的推送令牌）。

**请求**

| 字段 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| `companyID` | `string` | 是 | 公司 ID。 |
| `pushToken` | `string` | 是 | App 原生侧提供的推送令牌。 |

```json
{
  "action": "biz3ManageDevice",
  "op": "notifyList",
  "companyID": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
  "pushToken": "<push-token>"
}
```

**响应**

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `success` | `boolean` | 是否成功。 |
| `message` | `string` | 失败信息。 |
| `data[].deviceUUID` | `string` | 设备 UUID。 |
| `data[].deviceName` | `string` | 设备名称。 |
| `data[].enablePush` | `boolean` | 该设备推送是否开启。 |

### notifyManage <Badge type="warning" text="仅账号" /> {#biz3managedevice-notifymanage}

开启或关闭某个设备的推送通知（按手机的推送令牌）。

**请求**

| 字段 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| `companyID` | `string` | 是 | 公司 ID。 |
| `pushToken` | `string` | 是 | 推送令牌。 |
| `deviceUUID` | `string` | 是 | 设备 UUID。 |
| `enablePush` | `boolean` | 是 | true=开启推送，false=关闭。 |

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

**响应**

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `success` | `boolean` | 是否成功。 |
| `message` | `string` | 失败信息。 |

### switchRecharge <Badge type="tip" text="账号 / API Key" /> {#biz3managedevice-switchrecharge}

设置设备是否使用充电电池（影响电量计算）。

**请求**

| 字段 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| `deviceUUID` | `string` | 是 | 设备 UUID。 |
| `isRechargeBattery` | `number (0\|1)` | 是 | 1=充电电池，0=普通电池。 |

```json
{
  "action": "biz3ManageDevice",
  "op": "switchRecharge",
  "deviceUUID": "XXXXXXXX-XXXX-XXXX-XXXX-XXXXXXXXXXXX",
  "isRechargeBattery": 1
}
```

**响应**

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `success` | `boolean` | 是否成功。 |

::: info 说明
当前设置见设备的 `stateInfo.isRechargeBattery`。
:::

### getDeviceStatus <Badge type="tip" text="账号 / API Key" /> {#biz3managedevice-getdevicestatus}

获取单个设备的详情和当前状态。

**请求**

| 字段 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| `deviceUUID` | `string` | 是 | 设备 UUID。 |

```json
{
  "action": "biz3ManageDevice",
  "op": "getDeviceStatus",
  "deviceUUID": "XXXXXXXX-XXXX-XXXX-XXXX-XXXXXXXXXXXX"
}
```

**响应**

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `data` | `array of device objects` | 数组，`data[0]` 是设备详情；空数组表示没有数据。 |

::: info 说明
查询 Hub 3 或 WiFi 模块时，这条连接还会收到它和它所连芝麻的状态变化（[`pubDeviceStateChange`](./bizapi_control.md#biz3triggerlocker-pubdevicestatechange-server-push)）。查询门锁不会，需要时请用 `getCompanyDevice`。
:::

## biz3GetDeviceHistory {#biz3getdevicehistory}

设备操作历史：分页获取历史、获取某条历史的环境快照、隐藏某条历史。

### getHistory <Badge type="tip" text="账号 / API Key" /> {#biz3getdevicehistory-gethistory}

分页获取一个或多个设备的操作历史。

**请求**

| 字段 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| `companyID` | `string` | 账号登录时必填 | 公司 ID。用 API Key 连接时不用填 |
| `list` | `array of objects` | 是 | 查询目标。单设备查询时为 [{deviceUUID: string, lastKey: number\|null}]；全部设备查询时每项为 {deviceId: string, lastKey: number\|null}（注意键名为 deviceId）。lastKey 为上一页最后一条记录的 timestamp，首页为 null。 |
| `pageSize` | `number \| null` | 否 | 每页条数；默认发送 null（服务端默认值），CSV/Excel 导出时为 100。 |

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

**响应**

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `data` | `array of history records (single-device form)` | 单设备查询时为历史记录数组；空数组表示没有更多。 |
| `data[].device_id` | `string` | 设备 UUID。 |
| `data[].timestamp` | `number` | 记录时间，毫秒。也用作下一页的 `lastKey`。 |
| `data[].type` | `number` | 历史事件类型，例如开锁、上锁。 |
| `data[].history_tag` | `string (base64) \| object of byte values` | 操作者或钥匙的名称，Base64 编码的 UTF-8 文本（也可能是字节对象）。手动操作时没有。 |
| `data[].record_id` | `number \| string` | 记录 ID（用作列表 key）。 |
| `data[].via` | `unknown` | 操作方式（仅在 CSV 导出表头中引用）。 |
| `data[].botHistoryMode` | `string ('script'\|'widget'\|'manual')` | Bot2/Bot3 历史的触发方式：脚本、小组件点击、手动点击。 |
| `data[].botAlias` | `string` | Bot 脚本别名（botHistoryMode=script 时显示）。 |
| `data[].botViaType` | `unknown` | Bot 触发途径类型，传给显示组件。 |
| `data.items` | `array of history records (multi-device form)` | 全部设备查询时的合并历史记录（字段同上）。 |
| `data.deviceLastKeys` | `object {deviceUUID: lastKey}` | 各设备的下一页 lastKey，下次请求时回填到 list。 |
| `data.hasMore` | `boolean` | 是否还有更多记录。 |

::: info 说明
返回形式由 `list` 第一项的键名决定：

- `deviceUUID`：只查这一个设备，`data` 是数组。
- `deviceId`：合并查询多个设备，`data` 是 `{items, deviceLastKeys, hasMore}`。
:::

### getEnv <Badge type="tip" text="账号 / API Key" /> {#biz3getdevicehistory-getenv}

获取某条历史记录发生时的环境数据。

**请求**

| 字段 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| `deviceUUID` | `string` | 是 | 设备 UUID（取自记录的 device_id）。 |
| `timestamp` | `number` | 是 | 历史记录的 timestamp。 |

```json
{
  "action": "biz3GetDeviceHistory",
  "op": "getEnv",
  "deviceUUID": "XXXXXXXX-XXXX-XXXX-XXXX-XXXXXXXXXXXX",
  "timestamp": 1700000000000
}
```

**响应**

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `data` | `array of single-key objects [{key: value}, ...] \| JSON string` | 环境快照：由单键对象组成的数组，每项的键为指标名、值为数值/字符串/数组；也可能直接是 JSON 字符串。缺失时视为 {}（无数据）。 |

### makeInvisible <Badge type="tip" text="账号 / API Key" /> {#biz3getdevicehistory-makeinvisible}

隐藏一条历史记录，之后查询不再显示。

**请求**

| 字段 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| `deviceUUID` | `string` | 是 | 设备 UUID（取自记录的 device_id）。 |
| `timestamp` | `number` | 是 | 要隐藏的记录的 timestamp。 |

```json
{
  "action": "biz3GetDeviceHistory",
  "op": "makeInvisible",
  "deviceUUID": "XXXXXXXX-XXXX-XXXX-XXXX-XXXXXXXXXXXX",
  "timestamp": 1700000000000
}
```

**响应**

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `success` | `boolean` | 是否成功。 |

## biz3GetDeviceBatteryRecord {#biz3getdevicebatteryrecord}

设备电池电压记录：分页获取与隐藏单条记录。

### get <Badge type="tip" text="账号 / API Key" /> {#biz3getdevicebatteryrecord-get}

获取设备最新的电池电压和电量。

**请求**

| 字段 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| `deviceUUID` | `string` | 是 | 设备 UUID。 |

```json
{
  "action": "biz3GetDeviceBatteryRecord",
  "op": "get",
  "deviceUUID": "XXXXXXXX-XXXX-XXXX-XXXX-XXXXXXXXXXXX"
}
```

**响应**

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `data.batteryPercentage` | `number` | 电量百分比。没有电池记录时不返回。 |
| `data.batteryVoltage` | `number` | 电池电压，单位 V。没有电池记录时不返回。 |
| `data.isRechargeBattery` | `boolean \| number` | 是否使用充电电池。 |

### batch-get <Badge type="tip" text="账号 / API Key" /> {#biz3getdevicebatteryrecord-batch-get}

分页获取设备的电池电压和电量记录。

**请求**

| 字段 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| `deviceUUID` | `string` | 是 | 设备 UUID。 |
| `lastEvaluatedKey` | `any \| null` | 否 | 分页游标，原样回传上一次响应中的 data.lastEvaluatedKey；首页为 null。 |
| `pageSize` | `number` | 是 | 每页条数：App 内为 50，网页为 100。 |

```json
{
  "action": "biz3GetDeviceBatteryRecord",
  "op": "batch-get",
  "deviceUUID": "XXXXXXXX-XXXX-XXXX-XXXX-XXXXXXXXXXXX",
  "lastEvaluatedKey": null,
  "pageSize": 100
}
```

**响应**

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `data.records` | `array of objects` | 电池记录数组（缺失时视为空）。 |
| `data.records[].ts` | `number` | 记录时间，Unix 秒。 |
| `data.records[].light` | `number` | 轻负载电压，单位 mV。 |
| `data.records[].heavy` | `number` | 重负载电压，单位 mV；-1 表示无此值。 |
| `data.records[].lightPercentage` | `number` | 轻负载电压对应的电量百分比。 |
| `data.records[].heavyPercentage` | `number` | 重负载电压对应的电量百分比。 |
| `data.lastEvaluatedKey` | `any \| null` | 下一页游标；为空表示没有更多数据。 |

::: info 说明
后面的页是更早的记录。WiFi 模块没有电池记录。
:::

### makeInvisible <Badge type="tip" text="账号 / API Key" /> {#biz3getdevicebatteryrecord-makeinvisible}

隐藏一条电池记录，之后查询不再显示。

**请求**

| 字段 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| `deviceUUID` | `string` | 是 | 设备 UUID。 |
| `timestamp_second` | `number` | 是 | 要隐藏的记录的 ts（Unix 秒）。 |

```json
{
  "action": "biz3GetDeviceBatteryRecord",
  "op": "makeInvisible",
  "deviceUUID": "XXXXXXXX-XXXX-XXXX-XXXX-XXXXXXXXXXXX",
  "timestamp_second": 1700000000
}
```

**响应**

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `success` | `boolean` | 是否成功。 |
| `data.timestamp_second` | `number` | 被隐藏记录的时间，与请求相同。 |

## biz3GetDeviceEmployeeKeys {#biz3getdeviceemployeekeys}

获取某设备的所有钥匙持有者（员工与访客钥匙）。

### get <Badge type="tip" text="账号 / API Key" /> {#biz3getdeviceemployeekeys-get}

获取持有某设备钥匙的全部人员，包含访客钥匙。

**请求**

| 字段 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| `companyID` | `string` | 账号登录时必填 | 公司 ID。用 API Key 连接时不用填 |
| `deviceUUID` | `string` | 是 | 设备 UUID。 |
| `limit` | `number (0) \| undefined` | 否 | 为 0 或未传时 op 为 get（管理模式传 0，其他刷新场景不传）。 |

```json
{
  "action": "biz3GetDeviceEmployeeKeys",
  "op": "get",
  "companyID": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
  "deviceUUID": "XXXXXXXX-XXXX-XXXX-XXXX-XXXXXXXXXXXX",
  "limit": 0
}
```

**响应**

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `data` | `array of objects` | 钥匙持有者列表。 |
| `data[].subUUID` | `string` | 持有者用户的 subUUID（访客钥匙本身可能没有）。 |
| `data[].keyLevel` | `number` | 0=所有者，1=管理者，2=访客。 |
| `data[].startAt` | `number` | 访客钥匙（keyLevel=2）有效期开始，Unix 秒。 |
| `data[].endAt` | `number` | 访客钥匙有效期结束，Unix 秒；与 startAt 都缺失时显示为常时可用。 |
| `data[].employeeName` | `string` | 用户名。访客钥匙可能是时间戳形式的名称。 |
| `data[].employeeEmail` | `string` | 用户邮箱（可选）。 |
| `data[].guestKeyId` | `string` | 访客钥匙 ID；非空表示这是一把访客钥匙。 |
| `data[].secretKey` | `string` | 与某把访客钥匙的 `guestKeyId` 相同时，表示这个人是通过那把访客钥匙获得的。 |
| `hasMore` | `boolean` | 顶层字段：是否还有更多持有者未返回。 |

### getLimited <Badge type="tip" text="账号 / API Key" /> {#biz3getdeviceemployeekeys-getlimited}

只获取前 N 个钥匙持有者。

**请求**

| 字段 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| `companyID` | `string` | 账号登录时必填 | 公司 ID。用 API Key 连接时不用填 |
| `deviceUUID` | `string` | 是 | 设备 UUID。 |
| `limit` | `number (>0)` | 是 | 最多返回几条。 |

```json
{
  "action": "biz3GetDeviceEmployeeKeys",
  "op": "getLimited",
  "companyID": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
  "deviceUUID": "XXXXXXXX-XXXX-XXXX-XXXX-XXXXXXXXXXXX",
  "limit": 5
}
```

**响应**

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `data` | `array of objects` | 钥匙持有者列表，字段同 op=get。 |
| `hasMore` | `boolean` | 还有更多持有者时为 `true`。与 `data` 同级。 |
