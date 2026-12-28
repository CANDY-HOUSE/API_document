---
title: 设备操作
---
# 设备操作

先看 [WebSocket API](./bizapi.md) 了解连接方式和消息格式。全部方法的用途见[方法一览](./bizapi.md#methods)。

方法名后的标记：<Badge type="tip" text="账号 / API Key" /> 两种连接方式都能用，<Badge type="warning" text="仅账号" /> 只能用账号登录的连接。

## biz3OperateIoT {#biz3operateiot}

通过云端向 Hub 3 或 Sesame Touch 等认证设备发送命令。

### cmd <Badge type="tip" text="账号 / API Key" /> {#biz3operateiot-cmd}

向 Hub 3 发送命令：添加 / 删除芝麻、固件升级、LED 亮度、继电器、Matter 配网、清除 WiFi。

**请求**

| 字段 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| `action` | `string` | 是 | 固定为 'biz3OperateIoT' |
| `op` | `string` | 是 | 固定为 'cmd' |
| `topic` | `string` | 是 | 'wm2' + Hub 3 的编号 + 'cmd'。UUID 以 `00000000-055A-FD81-0D00-` 开头的 Hub 3 只取最后一段（12 位），Hub 3 Pro 取完整的 UUID |
| `payload` | `string (base64)` | 是 | base64(签名 4 字节 ‖ cmd 1 字节 ‖ 目标设备的 UUID 字符串 ‖ 附加数据)。签名用目标设备的密钥计算，算法与 [`biz3TriggerLocker`](#biz3triggerlocker-request) 的 `sign` 相同。101 / 103 的目标设备是 Hub 3。cmd 和附加数据见下表 |

```json
{
  "action": "biz3OperateIoT",
  "op": "cmd",
  "topic": "wm2xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxxcmd",
  "payload": "<base64(sign|cmd|device_id|extra)>"
}
```

**响应**

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `action` | `string` | 'biz3OperateIoT' |
| `op` | `number \| string` | 设备回报的命令码 |
| `UUID` | `string (optional)` | 上报设备 UUID；与 touch_id 二选一，优先 UUID |
| `touch_id` | `string (optional)` | 无 UUID 时用作设备标识 |
| `data` | `object (optional)` | 设备回报的数据 |
| `data.progress` | `number (cmd 3)` | 固件升级进度（负数为连接/启动等阶段，含完成/中止标记） |
| `data.versionTag` | `string (cmd 3)` | 升级完成后的新固件版本 |
| `data.UUID` | `string (cmd 3)` | 上报进度的设备 UUID |
| `data.ledDuty` | `number 0-255 (cmd 92)` | 当前 LED 亮度，0～255 |
| `data.qrCode` | `string (cmd 137)` | Matter 配网二维码内容 |
| `data.manualCode` | `string (cmd 137)` | Matter 手动配对码 |
| `data.statusCode` | `number (cmd 153)` | 打开配网窗口结果，0 = 成功 |

::: info 说明
命令码 cmd 和附加数据：

| cmd | 作用 | 附加数据 |
| --- | --- | --- |
| `3` | 固件升级 | 无 |
| `92` | 读取或设置 LED 亮度 | 操作 1 字节（1=设置，2=读取）‖ 亮度 1 字节（0～255） |
| `101` | 添加芝麻 | 芝麻的 UUID 16 字节 ‖ 芝麻的密钥 16 字节 ‖ 名称长度 1 字节 ‖ 名称（UTF-8）‖ 产品种类 1 字节 ‖ Matter 产品种类 1 字节 |
| `103` | 删除芝麻 | 与 101 相同 |
| `137` | 取得 Matter 配对码 | 无 |
| `153` | 打开 Matter 配网窗口 | 无 |
| `208` | 继电器开关 | 继电器编号 1 字节（1 或 2）‖ 动作 1 字节（0=关，1=开） |
| `210` | 清除 WiFi 设置 | 无 |

- 固件按固定长度校验：芝麻没有钥匙时，要补 16 个字节的 0，否则命令会被忽略。
- 响应的 `op` 是设备回报的命令码（数字），不是 `cmd`。
- 用 API Key 向没有登记到组织的 Hub 3 发送时，只能用 101 / 103，而且收不到执行结果，见[把芝麻添加到 Hub 3](./bizapi.md#add-to-hub3)。
:::

### 命令码 (Sesame Touch) <Badge type="tip" text="账号 / API Key" /> {#biz3operateiot-cmdcode-number-touch-pro}

向 Sesame Touch 等认证设备发送卡片、密码命令。`op` 直接填命令码。

**请求**

| 字段 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| `action` | `string` | 是 | 固定为 'biz3OperateIoT' |
| `op` | `number` | 是 | 命令码，与 payload 第 1 字节相同：109 卡片取得、125 密码取得、114/130 卡片/密码模式设置、140 卡片添加、138 密码添加、108 卡片删除、124 密码删除、107/123 卡片/密码改名、137 密码值修改、182/184 卡片/密码批量添加、183/185 卡片/密码批量删除 |
| `topic` | `string` | 是 | 'stp' + 认证设备 UUID + 'cmd' |
| `payload` | `string (base64)` | 是 | 第 1 字节为命令码。109/125：仅命令码。114/130：[code, mode]，mode 0=验证 1=录入。140/138：41 字节 [code, 0xF0(USED), 类型(卡 0x80 表示 IoT 添加 / 密码 0x00), idLen, id 补零至 16B, nameUUIDLen(16), nameUUID 16B, 末尾 4 字节 0]。108/124：[code, id 字节]。107/123：[code, idLen, id, 新 nameUUID 16B]。137：[code, 旧值长度, 旧值, 新值]。182/184：分片 [code, offset 低, offset 高, total 低, total 高, 数据...]，单包上限 4910 字节，数据为重复的 (idLen, id, nameUUIDLen, nameUUID)。183/185：[code, (len, id)×N] |

```json
{
  "action": "biz3OperateIoT",
  "op": 109,
  "topic": "stpxxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxxcmd",
  "payload": "bQ=="
}
```

**响应**

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `action` | `string` | 'biz3OperateIoT' |
| `op` | `number \| string` | 设备回报的命令码 |
| `UUID` | `string (optional)` | 上报设备 UUID；与 touch_id 二选一，优先 UUID |
| `touch_id` | `string (optional)` | 无 UUID 时用作设备标识 |
| `data` | `object (optional)` | 设备回报的数据 |
| `data.status` | `string (182/184) \| any (114)` | 批量添加的进度：`Ok` 完成，`Pending` 等待，`N/...` 表示从第 N-1 字节处重发。命令 114 时为录卡状态 |
| `data.c` | `string (hex, 107)` | 卡片信息（hex），包含 `cardID` 等 |
| `data.p` | `string (hex, 123)` | 密码信息（hex） |
| `data.stpUUID` | `string (110/126 notify)` | 卡片或密码发生变化的设备 UUID，收到后请重新获取列表 |
| `data.reqContext` | `object {topic, payload} (183/185)` | 原请求的 `topic` 和 `payload`，可从中得到设备和被删除的 ID |
| `data.wifi_state / cards_num / fingerprints_num / keyboards_num` | `any / number (op 81 push)` | 设备状态推送：WiFi 状态，以及卡片、指纹、密码的数量 |

::: info 说明
- 140 / 138 的 `nameUUID` 由调用方随机生成（UUID v4）。
- 109 / 125 只让设备上报数据，卡片和密码列表请用 [`biz3ManageAccessCtlAuthData`](./bizapi_members.md#biz3manageaccessctlauthdata) 获取。
- 137 对 Hub 3 表示取得 Matter 配对码，对认证设备表示修改密码。
- 改名（107 / 123）约 15 秒没有回报时，请检查设备与 Hub 3 的连接。
:::

## biz3TriggerLocker {#biz3triggerlocker}

远程开锁、上锁、切换，或执行 Bot 动作。

### `biz3TriggerLocker` <Badge type="tip" text="账号 / API Key" /> {#biz3triggerlocker-request}

开锁、上锁、切换，或执行 Bot 动作。没有 `op`，用 `cmd` 指定动作。

**请求**

| 字段 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| `action` | `string` | 是 | 固定为 'biz3TriggerLocker' |
| `cmd` | `number` | 否 | 命令码，缺省 88。82 = 上锁，83 = 开锁，88 = 切换（toggle），89 = Bot 点击，170 + n = 执行 Bot 第 n 号脚本 |
| `sign` | `string (8 hex chars)` | 是 | 8 位小写十六进制串。算法 Cmac.cmacTime(secretKey)：取当前 Unix 秒数，按 uint32 小端写成 4 字节，丢弃第 0 字节（最低位），取第 1–3 字节共 3 字节作为消息；以设备 secretKey（十六进制串 → 16 字节，AES-128）计算 AES-CMAC（RFC 4493 子密钥/填充），结果取前 4 字节转十六进制。 |
| `history` | `string (base64)` | 是 | base64(hex('000c' + uuid 去掉连字符))。uuid 填操作者的 `subUUID`，历史中会显示该用户；没有时填 `ffffffff-ffff-ffff-ffff-ffffffffffff` |
| `device_id` | `string (UUID)` | 是 | 目标 Sesame 设备 UUID |

```json
{
  "action": "biz3TriggerLocker",
  "cmd": 88,
  "sign": "xxxxxxxx",
  "history": "<base64(000c + uuid hex)>",
  "device_id": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx"
}
```

**响应**

是否成功看 `success`。

::: info 说明
- 没有用户 ID 时，`history` 的 uuid 部分全部填 `f`，历史中显示为未登录用户。
- 要收到执行后的设备状态（[`pubDeviceStateChange`](#biz3triggerlocker-pubdevicestatechange-server-push)），请先在同一条连接调用 [`getCompanyDevice`](./bizapi_devices.md#biz3managedevice-getcompanydevice)。
:::

### pubDeviceStateChange <Badge type="tip" text="账号 / API Key" /> {#biz3triggerlocker-pubdevicestatechange-server-push}

云端推送：某个设备的状态变了。

**推送内容**

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `op` | `string` | 'pubDeviceStateChange' |
| `data` | `object {deviceUUID, stateInfo?, ...}` | `deviceUUID` 是发生变化的设备，`stateInfo` 只包含变化的状态 |

## biz3InvokeWebAPIs {#biz3invokewebapis}

在 WebSocket 里调用 [RESTful API](./webapi.md) 的取状态、取历史、开关锁。

### webapi_ssm_shadow_get <Badge type="tip" text="账号 / API Key" /> {#biz3invokewebapis-webapi-ssm-shadow-get}

取得设备当前状态，结果与 RESTful API 相同。

**请求**

| 字段 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| `action` | `string` | 是 | 固定为 'biz3InvokeWebAPIs' |
| `apiKeyId` | `string` | 账号登录时必填 | 开发者 API Key 的 ID。用 API Key 连接时不用填，云端会自动填入 |
| `op` | `string` | 是 | 'webapi_ssm_shadow_get' |
| `query` | `object {device_id: string}` | 是 | 目标设备 UUID |
| `body` | `object` | 是 | 固定为 {} |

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

**响应**

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `op` | `string` | 与请求相同 |
| `data` | `any` | RESTful API 返回的内容 |
| `code` | `number` | Web API 的 HTTP 状态，见 [RESTful API](./webapi.md) |
| `success` | `boolean` | `code` 为 200 时是 true |
| `reason` | `string` | 失败时的原因码，例如 `QUOTA_EXCEEDED`、`NO_GATEWAY`；没有时为空字符串 |
| `message` | `string` | 失败时的原文 |

### webapi_history_get <Badge type="tip" text="账号 / API Key" /> {#biz3invokewebapis-webapi-history-get}

分页取得设备的操作历史，结果与 RESTful API 相同。

**请求**

| 字段 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| `action` | `string` | 是 | 固定为 'biz3InvokeWebAPIs' |
| `apiKeyId` | `string` | 账号登录时必填 | 开发者 API Key 的 ID。用 API Key 连接时不用填，云端会自动填入 |
| `op` | `string` | 是 | 'webapi_history_get' |
| `query` | `object {device_id: string, page: number, lg: number, isBiz: boolean}` | 是 | `device_id` 设备 UUID；`page` 页码，从 0 开始；`lg` 每页条数；`isBiz` 固定 `true` |
| `body` | `object` | 是 | 固定为 {} |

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

**响应**

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `op` | `string` | 与请求相同 |
| `data` | `any` | RESTful API 返回的内容 |
| `code` | `number` | Web API 的 HTTP 状态，见 [RESTful API](./webapi.md) |
| `success` | `boolean` | `code` 为 200 时是 true |
| `reason` | `string` | 失败时的原因码，例如 `QUOTA_EXCEEDED`、`NO_GATEWAY`；没有时为空字符串 |
| `message` | `string` | 失败时的原文 |

### webapi_cmd_send <Badge type="tip" text="账号 / API Key" /> {#biz3invokewebapis-webapi-cmd-send}

开锁、上锁、切换，或执行 Bot 动作，结果与 RESTful API 相同。

**请求**

| 字段 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| `action` | `string` | 是 | 固定为 'biz3InvokeWebAPIs' |
| `apiKeyId` | `string` | 账号登录时必填 | 开发者 API Key 的 ID。用 API Key 连接时不用填，云端会自动填入 |
| `op` | `string` | 是 | 'webapi_cmd_send' |
| `query` | `undefined` | 否 | 不发送 |
| `body` | `object {cmd: number, history: string, sign: string, device_id: string}` | 是 | `cmd`、`sign`、`device_id` 与 [`biz3TriggerLocker`](#biz3triggerlocker-request) 相同；`history` = base64(hex('000c' + 用户 `subUUID` 去掉连字符)) |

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

**响应**

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `op` | `string` | 与请求相同 |
| `data` | `any` | RESTful API 返回的内容 |
| `code` | `number` | Web API 的 HTTP 状态，见 [RESTful API](./webapi.md) |
| `success` | `boolean` | `code` 为 200 时是 true |
| `reason` | `string` | 失败时的原因码，例如 `QUOTA_EXCEEDED`、`NO_GATEWAY`；没有时为空字符串 |
| `message` | `string` | 失败时的原文 |

## biz3Schedule {#biz3schedule}

查询与取消当前用户的定时操作（如定时上锁/开锁/固件升级）。

### getScheduleList <Badge type="warning" text="仅账号" /> {#biz3schedule-getschedulelist}

取得当前用户的定时任务列表。

**请求**

| 字段 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| `action` | `string` | 是 | 固定为 'biz3Schedule' |
| `op` | `string` | 是 | 'getScheduleList' |
| `userId` | `string (UUID)` | 是 | 当前用户 subUUID；为空时不发送 |

```json
{
  "action": "biz3Schedule",
  "op": "getScheduleList",
  "userId": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx"
}
```

**响应**

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `data` | `array of {scheduleId, deviceName, action, displayTime}` | 定时任务数组；scheduleId 任务 ID，deviceName 设备名，action 动作（如 lock、unlock、upgrade_firmware，其他值按驼峰/下划线拆词显示），displayTime 显示时间（'YYYY-MM-DD HH:mm'、'HH:mm' 或任意文字） |

### cancelSchedule <Badge type="warning" text="仅账号" /> {#biz3schedule-cancelschedule}

取消一个定时任务。

**请求**

| 字段 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| `action` | `string` | 是 | 固定为 'biz3Schedule' |
| `op` | `string` | 是 | 'cancelSchedule' |
| `userId` | `string (UUID)` | 是 | 当前用户 subUUID；为空时不发送 |
| `scheduleId` | `string` | 是 | 要取消的任务 ID |

```json
{
  "action": "biz3Schedule",
  "op": "cancelSchedule",
  "userId": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
  "scheduleId": "xxxxxxxx"
}
```

**响应**

是否成功看 `success`。

## biz3IRRemote {#biz3irremote}

Hub 3 红外遥控器：码库查询、发射红外码、遥控器与自学习按键的增删改、学习模式与数据订阅、Matter 桥接。

### getRemoteList <Badge type="tip" text="账号 / API Key" /> {#biz3irremote-getremotelist}

分页取得某红外类型的遥控器型号列表。

**请求**

| 字段 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| `action` | `string` | 是 | 固定为 'biz3IRRemote' |
| `op` | `string` | 是 | 'getRemoteList' |
| `type` | `string \| number` | 是 | 红外类型：0x2000 电视、0x8000 风扇、0xC000 空调、0xE000 灯、0xFE00 自学习 |
| `companyID` | `string` | 是 | 当前公司 ID（customerInfo.companyID） |
| `pagination` | `object {page: number, pageSize: number}` | 是 | 页码（从 1 开始）与每页数量（默认 200） |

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

**响应**

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `success` | `boolean` | 是否成功 |
| `code` | `number` | 错误码；406 静默处理（数据为空，如码表中无该键） |
| `message` | `string` | 错误信息 |
| `data.data` | `array` | 遥控器型号数组（currentPage=1 时替换，否则追加） |
| `data.pagination` | `object {currentPage, pageSize, totalCount, hasMore}` | 分页信息；hasMore 决定是否继续加载 |
| `data.dataVersion` | `string` | 列表数据版本，用于本地缓存校验；翻页途中版本变化则整体重载 |

### getRemoteListVersion <Badge type="tip" text="账号 / API Key" /> {#biz3irremote-getremotelistversion}

查询遥控器型号列表的数据版本，用来判断本地缓存是否过期。

**请求**

| 字段 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| `action` | `string` | 是 | 固定为 'biz3IRRemote' |
| `op` | `string` | 是 | 'getRemoteListVersion' |
| `type` | `string \| number` | 是 | 红外类型：0x2000 电视、0x8000 风扇、0xC000 空调、0xE000 灯、0xFE00 自学习 |
| `companyID` | `string` | 是 | 当前公司 ID（customerInfo.companyID） |
| `silent` | `boolean` | 是 | 固定 `true`，会在 `reqContext.silent` 中原样返回 |

```json
{
  "action": "biz3IRRemote",
  "op": "getRemoteListVersion",
  "type": "8192",
  "companyID": "xxxxxxxx",
  "silent": true
}
```

**响应**

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `success` | `boolean` | 是否成功 |
| `code` | `number` | 错误码；406 静默处理（数据为空，如码表中无该键） |
| `message` | `string` | 错误信息 |
| `data.dataVersion` | `string` | 最新数据版本 |
| `reqContext.silent` | `boolean` | 静默标记回传 |

### searchRemoteList <Badge type="tip" text="账号 / API Key" /> {#biz3irremote-searchremotelist}

按关键词搜索某红外类型的遥控器型号。

**请求**

| 字段 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| `action` | `string` | 是 | 固定为 'biz3IRRemote' |
| `op` | `string` | 是 | 'searchRemoteList' |
| `type` | `string \| number` | 是 | 红外类型：0x2000 电视、0x8000 风扇、0xC000 空调、0xE000 灯、0xFE00 自学习 |
| `companyID` | `string` | 是 | 当前公司 ID（customerInfo.companyID） |
| `searchTerm` | `string` | 是 | 搜索关键词，不能为空 |
| `pagination` | `object {page: 1, pageSize: 1000}` | 是 | 固定第 1 页，最多 1000 条 |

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

**响应**

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `success` | `boolean` | 是否成功 |
| `code` | `number` | 错误码；406 静默处理（数据为空，如码表中无该键） |
| `message` | `string` | 错误信息 |
| `data.data` | `array` | 搜索结果数组 |

### sendIR <Badge type="tip" text="账号 / API Key" /> {#biz3irremote-sendir}

让 Hub 3 发射一个红外码。

**请求**

| 字段 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| `action` | `string` | 是 | 固定为 'biz3IRRemote' |
| `op` | `string` | 是 | 'sendIR' |
| `deviceId` | `string (UUID)` | 是 | Hub 3 设备 UUID |
| `command` | `string` | 是 | `remoteEmit`：十六进制命令串；`learnEmit`：自学习按键的 `keyUUID` |
| `operation` | `string` | 是 | 'remoteEmit'（码库遥控器）或 'learnEmit'（自学习遥控器） |
| `irType` | `string \| number` | 是 | 遥控器 type（见 getRemoteList.type） |
| `companyID` | `string` | 是 | 当前公司 ID（customerInfo.companyID） |
| `irDeviceUUID` | `string` | 是 | 遥控器 UUID；未保存的遥控器为空串 |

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

**响应**

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `success` | `boolean` | 是否成功 |
| `code` | `number` | 错误码；406 静默处理（数据为空，如码表中无该键） |
| `message` | `string` | 错误信息 |
| `data` | `any` | 仅记录日志 |

::: info 说明
`code` 为 406 表示码表里没有这个键。
:::

### updateRemoteState <Badge type="tip" text="账号 / API Key" /> {#biz3irremote-updateremotestate}

保存遥控器最后一次发送的状态（命令串）。

**请求**

| 字段 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| `action` | `string` | 是 | 固定为 'biz3IRRemote' |
| `op` | `string` | 是 | 'updateRemoteState' |
| `deviceId` | `string (UUID)` | 是 | Hub 3 设备 UUID |
| `uuid` | `string (UUID)` | 是 | 遥控器 UUID |
| `state` | `string` | 是 | 最后发送的命令串 |
| `companyID` | `string` | 是 | 当前公司 ID（customerInfo.companyID） |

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

**响应**

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `success` | `boolean` | 是否成功 |
| `code` | `number` | 错误码；406 静默处理（数据为空，如码表中无该键） |
| `message` | `string` | 错误信息 |

### addIRRemote <Badge type="tip" text="账号 / API Key" /> {#biz3irremote-addirremote}

把一个遥控器保存到 Hub 3。

**请求**

| 字段 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| `action` | `string` | 是 | 固定为 'biz3IRRemote' |
| `op` | `string` | 是 | 'addIRRemote' |
| `remote` | `object {uuid, model, state, alias, code, type, deviceUUID, keys: []}` | 是 | `uuid` 由调用方生成；`model` / `alias` / `code` / `type` 取自所选型号；`state` 当前命令串，自学习遥控器为空串；`deviceUUID` 为 Hub 3 的 UUID；`keys` 固定为 `[]` |
| `companyID` | `string` | 是 | 当前公司 ID（customerInfo.companyID） |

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

**响应**

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `success` | `boolean` | 是否成功 |
| `code` | `number` | 错误码；406 静默处理（数据为空，如码表中无该键） |
| `message` | `string` | 错误信息 |

::: info 说明
除自学习遥控器（`type` 为 0xFE00）外，Biz 限制每台 Hub 3 最多保存 3 个，建议采用相同的上限。
:::

### deleteIRRemote <Badge type="tip" text="账号 / API Key" /> {#biz3irremote-deleteirremote}

从 Hub 3 删除一个遥控器。

**请求**

| 字段 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| `action` | `string` | 是 | 固定为 'biz3IRRemote' |
| `op` | `string` | 是 | 'deleteIRRemote' |
| `hub3DeviceId` | `string (UUID)` | 是 | Hub 3 设备 UUID |
| `uuid` | `string (UUID)` | 是 | 遥控器 UUID |
| `companyID` | `string` | 是 | 当前公司 ID（customerInfo.companyID） |

```json
{
  "action": "biz3IRRemote",
  "op": "deleteIRRemote",
  "hub3DeviceId": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
  "uuid": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
  "companyID": "xxxxxxxx"
}
```

**响应**

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `success` | `boolean` | 是否成功 |
| `code` | `number` | 错误码；406 静默处理（数据为空，如码表中无该键） |
| `message` | `string` | 错误信息 |

### duplicateIRRemote <Badge type="tip" text="账号 / API Key" /> {#biz3irremote-duplicateirremote}

复制遥控器（服务器生成新 UUID；自学习遥控器同时复制按键与红外数据）。

**请求**

| 字段 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| `action` | `string` | 是 | 固定为 'biz3IRRemote' |
| `op` | `string` | 是 | 'duplicateIRRemote' |
| `hub3DeviceId` | `string (UUID)` | 是 | Hub 3 设备 UUID |
| `uuid` | `string (UUID)` | 是 | 源遥控器 UUID |
| `alias` | `string` | 是 | 新遥控器的名称，为空时沿用原遥控器的名称 |
| `companyID` | `string` | 是 | 当前公司 ID（customerInfo.companyID） |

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

**响应**

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `success` | `boolean` | 是否成功 |
| `code` | `number` | 错误码；406 静默处理（数据为空，如码表中无该键） |
| `message` | `string` | 错误信息 |
| `data` | `object (new remote: uuid, alias, type, code, ... + duplicatedKeys, skippedKeys)` | 新遥控器对象；data.uuid 必须存在才算成功 |
| `data.skippedKeys` | `number` | 未能复制的按键数，>0 时提示警告 |

::: info 说明
新遥控器如需在 Matter 中使用，请再调用 `addRemoteToMatter`。
:::

### updateRemoteAlias <Badge type="tip" text="账号 / API Key" /> {#biz3irremote-updateremotealias}

修改遥控器别名。

**请求**

| 字段 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| `action` | `string` | 是 | 固定为 'biz3IRRemote' |
| `op` | `string` | 是 | 'updateRemoteAlias' |
| `deviceId` | `string (UUID)` | 是 | Hub 3 设备 UUID |
| `uuid` | `string (UUID)` | 是 | 遥控器 UUID |
| `alias` | `string` | 是 | 新别名 |
| `companyID` | `string` | 是 | 当前公司 ID（customerInfo.companyID） |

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

**响应**

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `success` | `boolean` | 是否成功 |
| `code` | `number` | 错误码；406 静默处理（数据为空，如码表中无该键） |
| `message` | `string` | 错误信息 |

### setRemoteKeyOrder <Badge type="tip" text="账号 / API Key" /> {#biz3irremote-setremotekeyorder}

保存遥控器按键排序。

**请求**

| 字段 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| `action` | `string` | 是 | 固定为 'biz3IRRemote' |
| `op` | `string` | 是 | 'setRemoteKeyOrder' |
| `deviceId` | `string (UUID)` | 是 | Hub 3 设备 UUID |
| `uuid` | `string (UUID)` | 是 | 遥控器 UUID（必须已保存） |
| `keyOrder` | `array of string` | 是 | 按键 ID 顺序；空数组表示恢复默认 |
| `companyID` | `string` | 是 | 当前公司 ID（customerInfo.companyID） |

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

**响应**

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `success` | `boolean` | 是否成功 |
| `code` | `number` | 错误码；406 静默处理（数据为空，如码表中无该键） |
| `message` | `string` | 错误信息 |

### getRemoteKeyOrder <Badge type="tip" text="账号 / API Key" /> {#biz3irremote-getremotekeyorder}

取得遥控器按键排序。

**请求**

| 字段 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| `action` | `string` | 是 | 固定为 'biz3IRRemote' |
| `op` | `string` | 是 | 'getRemoteKeyOrder' |
| `deviceId` | `string (UUID)` | 是 | Hub 3 设备 UUID |
| `uuid` | `string (UUID)` | 是 | 遥控器 UUID |
| `companyID` | `string` | 是 | 当前公司 ID（customerInfo.companyID） |

```json
{
  "action": "biz3IRRemote",
  "op": "getRemoteKeyOrder",
  "deviceId": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
  "uuid": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
  "companyID": "xxxxxxxx"
}
```

**响应**

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `success` | `boolean` | 是否成功 |
| `code` | `number` | 错误码；406 静默处理（数据为空，如码表中无该键） |
| `message` | `string` | 错误信息 |
| `data` | `object {uuid, keyOrder: array of string}` | 无记录时 keyOrder 为 [] |

### getIRMode <Badge type="tip" text="账号 / API Key" /> {#biz3irremote-getirmode}

取得 Hub 3 当前红外模式。

**请求**

| 字段 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| `action` | `string` | 是 | 固定为 'biz3IRRemote' |
| `op` | `string` | 是 | 'getIRMode' |
| `deviceId` | `string (UUID)` | 是 | Hub 3 设备 UUID |
| `companyID` | `string` | 是 | 当前公司 ID（customerInfo.companyID） |

```json
{
  "action": "biz3IRRemote",
  "op": "getIRMode",
  "deviceId": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
  "companyID": "xxxxxxxx"
}
```

**响应**

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `success` | `boolean` | 是否成功 |
| `code` | `number` | 错误码；406 静默处理（数据为空，如码表中无该键） |
| `message` | `string` | 错误信息 |
| `data` | `object {ir_mode \| mode} \| number` | 0 = 控制，1 = 学习。可能在 `data.ir_mode`、`data.mode` 中，或者 `data` 直接就是数字 |

### setIRMode <Badge type="tip" text="账号 / API Key" /> {#biz3irremote-setirmode}

设置 Hub 3 红外模式（学习/控制）。

**请求**

| 字段 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| `action` | `string` | 是 | 固定为 'biz3IRRemote' |
| `op` | `string` | 是 | 'setIRMode' |
| `deviceId` | `string (UUID)` | 是 | Hub 3 设备 UUID |
| `mode` | `number` | 是 | 0 = CONTROL，1 = REGISTER/LEARN（学习红外信号） |
| `companyID` | `string` | 是 | 当前公司 ID（customerInfo.companyID） |

```json
{
  "action": "biz3IRRemote",
  "op": "setIRMode",
  "deviceId": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
  "mode": 1,
  "companyID": "xxxxxxxx"
}
```

**响应**

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `success` | `boolean` | 是否成功 |
| `code` | `number` | 错误码；406 静默处理（数据为空，如码表中无该键） |
| `message` | `string` | 错误信息 |

::: info 说明
学习结束后请设回 0。
:::

### subscribeIRMode <Badge type="tip" text="账号 / API Key" /> {#biz3irremote-subscribeirmode}

订阅 Hub 3 红外模式变化通知。

**请求**

| 字段 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| `action` | `string` | 是 | 固定为 'biz3IRRemote' |
| `op` | `string` | 是 | 'subscribeIRMode' |
| `topic` | `string` | 是 | 'hub3/{deviceId}/ir/mode' |
| `deviceId` | `string (UUID)` | 是 | Hub 3 设备 UUID |
| `companyID` | `string` | 是 | 当前公司 ID（customerInfo.companyID） |

```json
{
  "action": "biz3IRRemote",
  "op": "subscribeIRMode",
  "topic": "hub3/xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx/ir/mode",
  "deviceId": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
  "companyID": "xxxxxxxx"
}
```

**响应**

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `success` | `boolean` | 是否成功 |
| `code` | `number` | 错误码；406 静默处理（数据为空，如码表中无该键） |
| `message` | `string` | 错误信息 |

::: info 说明
变化以 `subscribeIRModeRsp` 推送。
:::

### subscribeIRModeRsp <Badge type="tip" text="账号 / API Key" /> {#biz3irremote-subscribeirmodersp-server-push}

云端推送：Hub 3 的红外模式变了。

**推送内容**

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `success` | `boolean` | 是否成功 |
| `code` | `number` | 错误码；406 静默处理（数据为空，如码表中无该键） |
| `message` | `string` | 错误信息 |
| `data.data.ir_mode` | `number` | 新模式（0 = CONTROL，1 = LEARN/REGISTER） |

### subscribeIRData <Badge type="tip" text="账号 / API Key" /> {#biz3irremote-subscribeirdata}

订阅 Hub 3 学习到的红外数据。

**请求**

| 字段 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| `action` | `string` | 是 | 固定为 'biz3IRRemote' |
| `op` | `string` | 是 | 'subscribeIRData' |
| `topic` | `string` | 是 | 'hub3/{deviceId}/ir/learned/data' |
| `deviceId` | `string (UUID)` | 是 | Hub 3 设备 UUID |
| `companyID` | `string` | 是 | 当前公司 ID（customerInfo.companyID） |

```json
{
  "action": "biz3IRRemote",
  "op": "subscribeIRData",
  "topic": "hub3/xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx/ir/learned/data",
  "deviceId": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
  "companyID": "xxxxxxxx"
}
```

**响应**

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `success` | `boolean` | 是否成功 |
| `code` | `number` | 错误码；406 静默处理（数据为空，如码表中无该键） |
| `message` | `string` | 错误信息 |

::: info 说明
数据以 `subscribeIRDataRsp` 推送。
:::

### subscribeIRDataRsp <Badge type="tip" text="账号 / API Key" /> {#biz3irremote-subscribeirdatarsp-server-push}

云端推送：Hub 3 学习到了红外数据。

**推送内容**

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `success` | `boolean` | 是否成功 |
| `code` | `number` | 错误码；406 静默处理（数据为空，如码表中无该键） |
| `message` | `string` | 错误信息 |
| `data.data` | `string (hex)` | 学习到的红外数据；自学习页以此创建按键（addIRCode），匹配页长度 ≤50 视为空并继续等待，否则交给 matchRemote |

### unsubscribeIRMode <Badge type="tip" text="账号 / API Key" /> {#biz3irremote-unsubscribeirmode}

取消红外模式订阅。

**请求**

| 字段 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| `action` | `string` | 是 | 固定为 'biz3IRRemote' |
| `op` | `string` | 是 | 'unsubscribeIRMode' |
| `deviceId` | `string (UUID)` | 是 | Hub 3 设备 UUID |
| `topic` | `string` | 是 | 'hub3/{deviceId}/ir/mode' |
| `companyID` | `string` | 是 | 当前公司 ID（customerInfo.companyID） |

```json
{
  "action": "biz3IRRemote",
  "op": "unsubscribeIRMode",
  "deviceId": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
  "topic": "hub3/xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx/ir/mode",
  "companyID": "xxxxxxxx"
}
```

**响应**

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `success` | `boolean` | 是否成功 |
| `code` | `number` | 错误码；406 静默处理（数据为空，如码表中无该键） |
| `message` | `string` | 错误信息 |

### unsubscribeIRData <Badge type="tip" text="账号 / API Key" /> {#biz3irremote-unsubscribeirdata}

取消学习数据订阅。

**请求**

| 字段 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| `action` | `string` | 是 | 固定为 'biz3IRRemote' |
| `op` | `string` | 是 | 'unsubscribeIRData' |
| `deviceId` | `string (UUID)` | 是 | Hub 3 设备 UUID |
| `topic` | `string` | 是 | 'hub3/{deviceId}/ir/learned/data' |
| `companyID` | `string` | 是 | 当前公司 ID（customerInfo.companyID） |

```json
{
  "action": "biz3IRRemote",
  "op": "unsubscribeIRData",
  "deviceId": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
  "topic": "hub3/xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx/ir/learned/data",
  "companyID": "xxxxxxxx"
}
```

**响应**

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `success` | `boolean` | 是否成功 |
| `code` | `number` | 错误码；406 静默处理（数据为空，如码表中无该键） |
| `message` | `string` | 错误信息 |

### matchRemote <Badge type="tip" text="账号 / API Key" /> {#biz3irremote-matchremote}

用学习到的红外波形匹配码库中的遥控器型号。

**请求**

| 字段 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| `action` | `string` | 是 | 固定为 'biz3IRRemote' |
| `op` | `string` | 是 | 'matchRemote' |
| `irData` | `string (hex)` | 是 | subscribeIRDataRsp 收到的红外数据 |
| `irWaveLength` | `number` | 是 | irData.length / 2（字节数） |
| `irType` | `number` | 是 | parseInt(remote.type) |
| `brandName` | `string` | 是 | 遥控器 model（品牌/型号） |
| `companyID` | `string` | 是 | 当前公司 ID（customerInfo.companyID） |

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

**响应**

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `success` | `boolean` | 是否成功 |
| `code` | `number` | 错误码；406 静默处理（数据为空，如码表中无该键） |
| `message` | `string` | 错误信息 |
| `data.matches` | `array of {controlType: {model, alias, direction}, companyCode: number, bestMatchPercentage: number}` | 匹配结果；companyCode 作为遥控器 code，bestMatchPercentage 以两位小数百分比显示 |

### getIRCodes <Badge type="tip" text="账号 / API Key" /> {#biz3irremote-getircodes}

取得自学习遥控器的按键列表。

**请求**

| 字段 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| `action` | `string` | 是 | 固定为 'biz3IRRemote' |
| `op` | `string` | 是 | 'getIRCodes' |
| `hub3DeviceId` | `string (UUID)` | 是 | Hub 3 设备 UUID |
| `remoteId` | `string (UUID)` | 是 | 遥控器 UUID |
| `companyID` | `string` | 是 | 当前公司 ID（customerInfo.companyID） |

```json
{
  "action": "biz3IRRemote",
  "op": "getIRCodes",
  "hub3DeviceId": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
  "remoteId": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
  "companyID": "xxxxxxxx"
}
```

**响应**

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `success` | `boolean` | 是否成功 |
| `code` | `number` | 错误码；406 静默处理（数据为空，如码表中无该键） |
| `message` | `string` | 错误信息 |
| `data` | `array of {keyUUID, name, uuid, ...}` | 按键数组；keyUUID 按键 ID，name 名称，uuid 所属遥控器 UUID |

### addIRCode <Badge type="tip" text="账号 / API Key" /> {#biz3irremote-addircode}

为自学习遥控器新增一个按键（含学习到的红外数据）。

**请求**

| 字段 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| `action` | `string` | 是 | 固定为 'biz3IRRemote' |
| `op` | `string` | 是 | 'addIRCode' |
| `irCode` | `object {keyUUID, name, uuid, deviceId, data}` | 是 | `keyUUID` 由调用方生成；`name` 按键名称；`uuid` 遥控器 UUID；`deviceId` 为 Hub 3 的 UUID；`data` 学习到的红外数据（hex） |
| `companyID` | `string` | 是 | 当前公司 ID（customerInfo.companyID） |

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

**响应**

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `success` | `boolean` | 是否成功 |
| `code` | `number` | 错误码；406 静默处理（数据为空，如码表中无该键） |
| `message` | `string` | 错误信息 |

::: info 说明
添加后请用 `setIRMode` 退出学习模式。
:::

### updateIRCode <Badge type="tip" text="账号 / API Key" /> {#biz3irremote-updateircode}

修改自学习按键名称。

**请求**

| 字段 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| `action` | `string` | 是 | 固定为 'biz3IRRemote' |
| `op` | `string` | 是 | 'updateIRCode' |
| `hub3DeviceId` | `string (UUID)` | 是 | Hub 3 设备 UUID |
| `remoteId` | `string (UUID)` | 是 | 遥控器 UUID |
| `keyUUID` | `string (UUID)` | 是 | 按键 ID |
| `name` | `string` | 是 | 新名称（去除首尾空白，不能为空） |
| `companyID` | `string` | 是 | 当前公司 ID（customerInfo.companyID） |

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

**响应**

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `success` | `boolean` | 是否成功 |
| `code` | `number` | 错误码；406 静默处理（数据为空，如码表中无该键） |
| `message` | `string` | 错误信息 |

### deleteIRCode <Badge type="tip" text="账号 / API Key" /> {#biz3irremote-deleteircode}

删除自学习按键。

**请求**

| 字段 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| `action` | `string` | 是 | 固定为 'biz3IRRemote' |
| `op` | `string` | 是 | 'deleteIRCode' |
| `hub3DeviceId` | `string (UUID)` | 是 | Hub 3 设备 UUID |
| `remoteId` | `string (UUID)` | 是 | 遥控器 UUID |
| `keyUUID` | `string (UUID)` | 是 | 按键 ID |
| `companyID` | `string` | 是 | 当前公司 ID（customerInfo.companyID） |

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

**响应**

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `success` | `boolean` | 是否成功 |
| `code` | `number` | 错误码；406 静默处理（数据为空，如码表中无该键） |
| `message` | `string` | 错误信息 |

### addRemoteToMatter <Badge type="tip" text="账号 / API Key" /> {#biz3irremote-addremotetomatter}

把红外遥控器以开/关两个动作桥接为 Matter 设备。

**请求**

| 字段 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| `action` | `string` | 是 | 固定为 'biz3IRRemote' |
| `op` | `string` | 是 | 'addRemoteToMatter' |
| `hub3DeviceId` | `string (UUID)` | 是 | Hub 3 设备 UUID |
| `irDeviceType` | `string \| number` | 是 | 遥控器 type |
| `cmdOn` | `string (hex)` | 是 | 开机命令串（按码源挑选覆盖率最高的电源键生成） |
| `cmdOff` | `string (hex)` | 是 | 关机命令串 |
| `irDeviceUUID` | `string (UUID)` | 是 | 遥控器 UUID |
| `irDeviceName` | `string` | 是 | 遥控器别名 |
| `companyID` | `string` | 是 | 当前公司 ID（customerInfo.companyID） |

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

**响应**

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `success` | `boolean` | 是否成功 |
| `code` | `number` | 错误码；406 静默处理（数据为空，如码表中无该键） |
| `message` | `string` | 错误信息 |

## biz3Face3Qr {#biz3face3qr}

Face3 设备：列出已绑定的设备、唤醒、取得视频观看凭证。

### command <Badge type="warning" text="仅账号" /> {#biz3face3qr-command}

向 Face3 设备发送命令，目前用于唤醒设备。

**请求**

| 字段 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| `action` | `string` | 是 | 固定为 'biz3Face3Qr' |
| `op` | `string` | 是 | 'command' |
| `deviceId` | `string` | 是 | 设备 UUID |
| `cmd` | `string` | 是 | 命令名。目前只有 `face3Wake`（唤醒设备，开始推送视频） |

```json
{
  "action": "biz3Face3Qr",
  "op": "command",
  "deviceId": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
  "cmd": "face3Wake"
}
```

**响应**

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `success` | `boolean` | 是否成功 |
| `code` | `any` | 结果码 |
| `message` | `string` | 失败原因字符串 |
| `data.deviceId` | `string` | 设备 UUID，与请求相同 |
| `message (failure)` | `string` | device_offline、not_bound、device_identity_rejected、device_not_signable |

::: info 说明
只有绑定过这台设备的人能操作。设备平时休眠，成功只表示命令已经送到；设备随后以 op `streamState` 推送 `{deviceId, state, reason}`，例如 `stopped` / `doorbell` 表示门铃挂断。
:::

### list <Badge type="warning" text="仅账号" /> {#biz3face3qr-list}

列出当前登录用户绑定的 Face3 设备。

**请求**

| 字段 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| `action` | `string` | 是 | 固定为 'biz3Face3Qr' |
| `op` | `string` | 是 | 'list' |

```json
{
  "action": "biz3Face3Qr",
  "op": "list"
}
```

**响应**

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `success` | `boolean` | 失败时保留旧列表不清空 |
| `data.devices` | `array of {deviceUUID, deviceName, stateInfo, ...}` | 已绑定设备数组 |

### live <Badge type="warning" text="仅账号" /> {#biz3face3qr-live}

取得多人观看 / 多方通话用的房间凭证（LiveKit）。

**请求**

| 字段 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| `action` | `string` | 是 | 固定为 'biz3Face3Qr' |
| `op` | `string` | 是 | 'live' |
| `deviceId` | `string` | 是 | 设备 UUID |

```json
{
  "action": "biz3Face3Qr",
  "op": "live",
  "deviceId": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx"
}
```

**响应**

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `success` | `boolean` | 是否成功 |
| `code` | `any` | 结果码 |
| `message` | `string` | 失败原因字符串 |
| `data.deviceId` | `string` | 设备 UUID，与请求相同 |
| `data.url` | `string` | LiveKit 服务器 URL |
| `data.token` | `string` | LiveKit 访问 token；存在才视为可用 |

::: info 说明
只有绑定过这台设备的人能使用。取得失败时可以改用 `viewer`。
:::

### viewer <Badge type="warning" text="仅账号" /> {#biz3face3qr-viewer}

取得单独观看视频用的临时凭证（KVS WebRTC），有效 15 分钟。

**请求**

| 字段 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| `action` | `string` | 是 | 固定为 'biz3Face3Qr' |
| `op` | `string` | 是 | 'viewer' |
| `deviceId` | `string` | 是 | 设备 UUID |

```json
{
  "action": "biz3Face3Qr",
  "op": "viewer",
  "deviceId": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx"
}
```

**响应**

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `success` | `boolean` | 是否成功 |
| `code` | `any` | 结果码 |
| `message` | `string` | 失败原因字符串 |
| `data.deviceId` | `string` | 设备 UUID，与请求相同 |
| `data.channelArn` | `string` | KVS 信令频道 ARN |
| `data.region` | `string` | AWS 区域 |
| `data.clientId` | `string` | 观看端 clientId |
| `data.credentials` | `object {accessKeyId, secretAccessKey, sessionToken}` | AssumeRole 签发的临时凭证 |
| `data.iceServers` | `array` | ICE 服务器列表 |
| `message (failure)` | `string` | `channel_not_ready`（视频频道还没准备好，请稍后重试）、`not_bound`、`invalid_device_id`、`not_authenticated`、`device_offline`、`device_identity_rejected`、`device_not_signable` |

::: info 说明
只有绑定过这台设备的人能使用。请先用 `command` 唤醒设备。
:::
