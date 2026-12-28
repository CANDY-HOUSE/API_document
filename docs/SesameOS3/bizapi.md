---
title: WebSocket API
---
# WebSocket API

WebSocket API 是 [Biz3（biz.candyhouse.co）](https://biz.candyhouse.co/) 管理控制台与云端通信所用的接口：设备管理、设备操作、成员与权限、门禁认证数据（卡片 / 密码）、开发者设置等都通过它完成。

::: info 说明
本文档根据 [Biz3 源码](https://github.com/CANDY-HOUSE/biz.candyhouse.co)（`src/api`、`src/websocket`）整理，字段以客户端代码实际发送和读取的内容为准；服务端可能返回更多字段。接口随 Biz3 更新而变化。
:::

## 连接

| 项目 | 内容 |
| --- | --- |
| 地址 | `wss://websocket.candyhouse.co/public` |
| 协议 | WebSocket（JSON 文本消息） |

连接时把令牌放在查询参数中：

```text
wss://websocket.candyhouse.co/public?token=<JWT>&lang=<语言>
```

| 参数 | 说明 |
| --- | --- |
| `token` | 必填。登录用户的 Cognito ID Token（JWT），需 URL 编码 |
| `lang` | 界面语言，如 `ja`、`en`、`zh-CN`、`zh-TW`，服务端返回的提示文字使用该语言 |

## 认证

使用 CANDY HOUSE 账号通过 Amazon Cognito（用户池）登录，取得 **ID Token（JWT）**，作为 `token` 连接。JWT 的 `sub` 即账号 ID（Biz 中的 `subUUID`）。令牌过期后需要刷新并重新连接。

## 用 API Key 连接 {#api-key}

服务器程序可以不登录账号，直接用 [RESTful API](./webapi.md) 的同一把 API Key 连接：

```text
wss://websocket.candyhouse.co/api?token=<API Key>&lang=<语言>
```

API Key 在 [开发者页](https://biz.candyhouse.co/biz/developer) 取得。请不要把 API Key 存在 APP 里。

消息格式与下文相同，所有编号（组织、设备、成员、分组）都必须属于 API Key 所属的组织。

### 计费

- 每发送一条消息计 1 次 API 调用，与 RESTful API 共用每月额度。
- 建立连接、心跳 `biz3KeepAlive`、服务端推送的消息不计次。
- 因 `INVALID_REQUEST`、`NOT_ALLOWED`、`FORBIDDEN` 被拒绝的消息不计次。

### 限制

- 每个组织最多同时 20 条连接。超过时连接被拒绝（HTTP 429）；API Key 无效时为 HTTP 403。
- 一条连接最长 2 小时，到期后请重新连接。
- 更换 API Key 后请用新的 Key 重新连接。

### 错误

消息被拒绝时返回 `{"action", "op", "requestId", "code", "success": false, "reason", "message"}`：

| `code` | `reason` | 含义 |
| --- | --- | --- |
| 400 | `INVALID_REQUEST` | 消息不是 JSON，或缺少必要的编号 |
| 403 | `NOT_ALLOWED` | 这个操作不能用 API Key 调用 |
| 403 | `FORBIDDEN` | 编号不属于 API Key 所属的组织 |
| 429 | `QUOTA_EXCEEDED` | 本月的 API 调用次数已超过额度 |
| 502 | （空字符串） | 云端内部错误，可稍后重试 |

### 可用的操作

| action | op |
| --- | --- |
| `biz3ManageDevice` | `getCompanyDevice`, `getDeviceStatus`, `add`, `del`, `updateName`, `updateRelayEnable`, `switchRecharge` |
| `biz3GetDeviceHistory` | `getHistory`, `getEnv`, `makeInvisible` |
| `biz3GetDeviceBatteryRecord` | `get`, `batch-get`, `makeInvisible` |
| `biz3GetDeviceEmployeeKeys` | `get`, `getLimited` |
| `biz3ManageEmployee` | `get` |
| `biz3ManageRole` | `get` |
| `biz3ManageEmployeeGroup` | 全部 |
| `biz3ManageDeviceGroup` | 全部 |
| `biz3ManageEmployeeDevice` | `get`, `add`, `del`, `group`, `updateGuestTag`, `generateQRToken` |
| `biz3ManageAccessCtlAuthData` | `getCards`, `getPasscodes`, `getCardsByStpDevice`, `postCards`, `postPasscodes`, `delCards`, `delPasscodes`, `clearCards`, `clearPasscodes` |
| `biz3IRRemote` | 全部 |
| `biz3OperateIoT` | 全部 |
| `biz3TriggerLocker` | 全部 |
| `biz3InvokeWebAPIs` | 全部 |

### 把芝麻添加到 Hub 3

用 [`biz3OperateIoT`](./bizapi_control.md#biz3operateiot-cmd) 发送命令 101（添加）或 103（删除）。命令用 Hub 3 的 key-secret 签名，由 Hub 3 自己核对，所以 Hub 3 不需要先登记到组织里。

Hub 3 没有登记到组织时，云端只能确认命令已发出，不会送回 Hub 3 的执行结果。请用蓝牙读取 Hub 3 的状态来确认是否添加成功。

## 消息格式

### 请求

所有请求都是一条 JSON 消息，用 `action` 区分接口类别，用 `op` 区分具体操作，其余为参数：

```json
{
  "action": "biz3ManageDevice",
  "op": "getDeviceStatus",
  "deviceUUID": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx"
}
```

### 响应

服务端以同一个 `action`（及 `op`）返回结果：

```json
{
  "action": "biz3ManageDevice",
  "op": "getDeviceStatus",
  "success": true,
  "data": {}
}
```

| 字段 | 说明 |
| --- | --- |
| `action` / `op` | 与请求相同，用于匹配请求 |
| `success` | 是否成功 |
| `data` | 返回数据，结构见各接口 |
| `message` | 失败时的错误信息，例如设备数达到上限时为 `Limit Exceeded` |
| `code` | 结果码，与 HTTP 状态码含义相同，`200` 为成功（例如红外遥控接口的 `406` 表示数据为空）。部分接口不返回 |
| `reqContext` | 服务端回传的请求参数（例如请求中的 `name`、`deviceUUID`），可用于把响应对应回请求 |

部分接口（设备、设备历史、成员、红外遥控的部分操作）会原样带回请求中的 `requestId`，可用来对应请求。没有带回时，同一 `action` + `op` 的响应按发送顺序对应。

### 主动推送

用某条连接查询过的数据发生变化时，服务端会用同一条连接推送新的结果：

```json
{
  "action": "biz3Live",
  "request": "{\"action\":\"biz3ManageDevice\",\"op\":\"getDeviceStatus\",\"deviceUUID\":\"…\"}",
  "run": 1798432208000,
  "reply": {}
}
```

| 字段 | 说明 |
| --- | --- |
| `request` | 当初发送的请求原文（字符串） |
| `run` | 这份请求的查询编号，只增不减。比已收到的小时应丢弃 |
| `reply` | 新的响应，格式与该请求的普通响应相同 |

不是所有接口都会推送。不需要时忽略即可。

## 心跳与重连

- 每 5 分钟发送一次心跳 `{"action": "biz3KeepAlive"}`；服务端回复中含 `connectionId`。3 秒内没有回复时视为连接失效，应重新连接。
- 连接 5 秒内未建立视为超时。断开后按 1～10 秒退避重连；多次失败时先检查令牌是否过期。
- 断线期间待发送的消息可以排队，重连后补发；切换账号后不要补发旧账号的消息。

## 接口一览

| 分类 | action |
| --- | --- |
| [设备与历史](./bizapi_devices.md) | [`biz3ManageDevice`](./bizapi_devices.md#biz3managedevice)、[`biz3GetDeviceHistory`](./bizapi_devices.md#biz3getdevicehistory)、[`biz3GetDeviceBatteryRecord`](./bizapi_devices.md#biz3getdevicebatteryrecord)、[`biz3GetDeviceEmployeeKeys`](./bizapi_devices.md#biz3getdeviceemployeekeys) |
| [设备操作](./bizapi_control.md) | [`biz3OperateIoT`](./bizapi_control.md#biz3operateiot)、[`biz3TriggerLocker`](./bizapi_control.md#biz3triggerlocker)、[`biz3InvokeWebAPIs`](./bizapi_control.md#biz3invokewebapis)、[`biz3Schedule`](./bizapi_control.md#biz3schedule)、[`biz3IRRemote`](./bizapi_control.md#biz3irremote)、[`biz3Face3Qr`](./bizapi_control.md#biz3face3qr) |
| [成员与权限](./bizapi_members.md) | [`biz3GetLoginUser`](./bizapi_members.md#biz3getloginuser)、[`biz3ManageCompany`](./bizapi_members.md#biz3managecompany)、[`biz3ManageEmployee`](./bizapi_members.md#biz3manageemployee)、[`biz3ManageEmployeeGroup`](./bizapi_members.md#biz3manageemployeegroup)、[`biz3ManageDeviceGroup`](./bizapi_members.md#biz3managedevicegroup)、[`biz3ManageEmployeeDevice`](./bizapi_members.md#biz3manageemployeedevice)、[`biz3ManageRole`](./bizapi_members.md#biz3managerole)、[`biz3ManageAccessCtlAuthData`](./bizapi_members.md#biz3manageaccessctlauthdata)|
