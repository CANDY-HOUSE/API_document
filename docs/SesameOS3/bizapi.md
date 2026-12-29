---
title: WebSocket API
---
# WebSocket API

通过一条长连接管理和操作 SESAME 设备：发一条 JSON 消息调用一个方法，设备状态变化时云端主动推送。[Biz 网页](https://biz.candyhouse.co/)用的也是这套接口。

使用步骤：

1. [选择连接方式](#choose)：用账号登录，或者用 API Key。
2. 按[消息格式](#messages)收发消息。用 API Key 连接时，请求要[换一种写法](#api-key-request)。
3. 在[方法一览](#methods)里找到需要的方法。

## 选择连接方式 {#choose}

| | 方式一：账号登录 | 方式二：API Key |
| --- | --- | --- |
| 适合 | 使用者自己登录 CANDY HOUSE 账号的程序 | 服务器程序，使用者不用登录 |
| 地址 | 以 `/public` 结尾 | 以 `/api` 结尾 |
| `token` 填什么 | 登录后取得的 ID Token（JWT） | API Key |
| 能操作的数据 | 这个账号有权限的数据 | API Key 所属组织的数据。满足条件时，还有[所有者的个人设备](#personal-devices) |
| 能用的方法 | 全部 | [方法一览](#methods)中 API Key 一栏为 ✅ 的方法 |
| 费用 | 不计入 API 调用次数 | 每条消息计 1 次，与 [RESTful API](./webapi.md) 共用每月额度 |

两种方式的 `token` 不能混用。

## 方式一：用账号登录连接 {#account}

1. 用 CANDY HOUSE 账号通过 Amazon Cognito 登录，取得 ID Token（JWT）。
2. 用它连接：

```text
wss://websocket.candyhouse.co/public?token=<ID Token>&lang=<语言>
```

- `token` 需要 URL 编码。JWT 里的 `sub` 就是账号 ID，即各方法中的 `subUUID`。
- `lang` 可选 `ja`、`en`、`zh-CN`、`zh-TW`，云端返回的提示文字使用该语言。
- ID Token 过期后，刷新并重新连接。
- 用 `biz3InvokeWebAPIs` 调用 RESTful API 时，仍会计入 API 调用次数。

## 方式二：用 API Key 连接 {#api-key}

1. 在 Biz 的[开发者页](https://biz.candyhouse.co/biz/developer)取得 API Key，与 RESTful API 是同一把。
2. 从你的服务器连接：

```text
wss://websocket.candyhouse.co/api?token=<API Key>&lang=<语言>
```

```js
// Node.js 22 以上，不用安装其他库
const url = `wss://websocket.candyhouse.co/api?token=${encodeURIComponent(process.env.SESAME_API_KEY)}&lang=zh-CN`;
const ws = new WebSocket(url);

ws.onopen = () => {
  // 查询一台设备的状态
  ws.send(JSON.stringify({ action: "api", target: "biz3ManageDevice", op: "getDeviceStatus", deviceUUID: "XXXXXXXX-XXXX-XXXX-XXXX-XXXXXXXXXXXX" }));
  // 每 5 分钟发一次心跳，保持连接
  setInterval(() => ws.send(JSON.stringify({ action: "biz3KeepAlive" })), 5 * 60 * 1000);
};

// 响应和推送都从这里收到
ws.onmessage = ({ data }) => console.log(JSON.parse(data));
```

::: warning 注意
不要把 API Key 存在 APP 里，请从自己的服务器连接。
:::

### 能做什么 {#api-key-usage}

| 想做的事 | 方法 |
| --- | --- |
| 取得设备清单，并接收状态变化 | [`getCompanyDevice`](./bizapi_devices.md#biz3managedevice-getcompanydevice) |
| 取得所有者的个人设备清单（[有条件](#personal-devices)） | [`getUserDevice`](./bizapi_devices.md#biz3managedevice-getuserdevice) |
| 查询一台设备的状态 | [`getDeviceStatus`](./bizapi_devices.md#biz3managedevice-getdevicestatus) |
| 开锁、上锁 | [`biz3TriggerLocker`](./bizapi_control.md#biz3triggerlocker-request)，所需的 `secretKey` 在设备清单里 |
| 查询操作历史 | [`getHistory`](./bizapi_devices.md#biz3getdevicehistory-gethistory) |
| 管理卡片、密码 | [`biz3ManageAccessCtlAuthData`](./bizapi_members.md#biz3manageaccessctlauthdata) |
| 给成员分享钥匙 | [`biz3ManageEmployeeDevice` 的 `add`](./bizapi_members.md#biz3manageemployeedevice-add) |
| 把芝麻添加到 Hub 3 | [添加步骤](#add-to-hub3) |

其余见[方法一览](#methods)中标 ✅ 的方法。

### 所有者的个人设备 {#personal-devices}

所有者个人持有、没有登记到组织的设备，只有在没有别人能看到这把 API Key 时才能操作。也就是在 Biz 里，除「群主」（所有者）外：

- 没有人是「管理员」；
- 没有人的角色勾选了「开发者」页面。

| | 满足条件 | 不满足条件 |
| --- | --- | --- |
| 个人设备清单 `getUserDevice` | 可以取得 | 返回 `FORBIDDEN` |
| 只需要设备 UUID 的方法，例如查询状态、历史，管理卡片 | 个人设备也可以用 | 只能用登记在组织里的设备 |
| 需要 `companyID` 或 `cid` 的方法，例如设备分组 | 只能用登记在组织里的设备 | 只能用登记在组织里的设备 |

个人设备的内容有变化时，云端不会用 `biz3Live` 送来新的结果，请重新查询。

想让设备不受这个条件限制，请把它登记到组织：在 Biz 切换到该组织，打开「门」或「认证设备」页，点「＋」→「个人注册设备」，选择设备。

::: warning 注意
- 把 API Key 交给别人，对方就可能操作你的全部个人设备。
- 能看到 API Key 的人离开或更改角色后，手上可能还留着它。请更换 API Key。
:::

### 可以操作的数据

消息里的公司、设备、成员、分组都必须属于 API Key 所属的组织，否则返回 `FORBIDDEN`。以下情况不同：

- `biz3TriggerLocker`，以及给 Hub 3 添加 / 删除芝麻的命令：由设备用密钥核对签名，设备不必先登记到组织。
- [所有者的个人设备](#personal-devices)：满足条件时可以操作。
- `biz3InvokeWebAPIs`：与 RESTful API 的规则相同。
- `biz3ManageEmployeeDevice` 的 `get`、`add`、`del`：不能操作组织所有者本人的钥匙。

`companyID` 和 `cid` 不用填，云端会自动填入 API Key 所属的组织。其他编号从哪里取得，见[常用编号](#ids)。

### 计费和限制

| 项目 | 内容 |
| --- | --- |
| 计 1 次 | 每发送一条消息 |
| 不计次 | 建立连接、心跳、云端推送，以及因 `INVALID_REQUEST`、`NOT_ALLOWED`、`FORBIDDEN` 被拒绝的消息 |
| 同时连接数 | 每个组织最多 20 条，超过时拒绝连接（HTTP 429） |
| API Key 无效 | 拒绝连接（HTTP 403） |
| 更换 API Key 后 | 旧的 API Key 不能再使用，请用新的重新连接 |

### 错误

消息被拒绝时，`success` 为 `false`，原因在 `reason` 里：

| `code` | `reason` | 含义 |
| --- | --- | --- |
| 400 | `INVALID_REQUEST` | 缺少必要的编号，或格式不对 |
| 403 | `NOT_ALLOWED` | 这个方法不能用 API Key 调用，或没有写 `target` |
| 403 | `FORBIDDEN` | 编号不属于 API Key 所属的组织，或者不满足操作[个人设备](#personal-devices)的条件 |
| 429 | `QUOTA_EXCEEDED` | 本月的调用次数已超过额度 |
| 502 | （空字符串） | 云端内部错误，可稍后重试 |

### 把芝麻添加到 Hub 3 {#add-to-hub3}

1. 准备 Hub 3 和芝麻各自的 UUID 与密钥。两者都不必先登记到组织。
2. 用 [`biz3OperateIoT`](./bizapi_control.md#biz3operateiot-cmd) 发送命令 101（添加）。删除用 103。
3. 确认结果。Hub 3 没有登记到组织时，云端只能告诉你命令已发出，请用蓝牙读取 Hub 3 的状态，确认是否添加成功。

## 消息格式 {#messages}

### 请求

用 `action` 选择接口，用 `op` 选择方法，其余是参数：

```json
{
  "action": "biz3ManageDevice",
  "op": "getDeviceStatus",
  "deviceUUID": "XXXXXXXX-XXXX-XXXX-XXXX-XXXXXXXXXXXX"
}
```

#### 用 API Key 连接时 {#api-key-request}

`action` 固定写 `api`，原来的 `action` 改写到 `target`，其余参数不变：

```json
{
  "action": "api",
  "target": "biz3ManageDevice",
  "op": "getDeviceStatus",
  "deviceUUID": "XXXXXXXX-XXXX-XXXX-XXXX-XXXXXXXXXXXX"
}
```

文档中的示例都是账号登录的写法，用 API Key 时请照此换写。只有心跳 `biz3KeepAlive` 不用换。直接发送原来的写法时，云端不会按 API Key 处理，取不到数据。

### 响应

云端用相同的 `action` 和 `op` 返回结果：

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

| 字段 | 说明 |
| --- | --- |
| `action` / `op` | 与请求相同。用 API Key 连接时，`action` 是请求里的 `target` |
| `success` | 是否成功 |
| `code` | 结果码，含义与 HTTP 状态码相同，`200` 为成功。部分方法不返回 |
| `message` | 失败时的错误信息 |
| `data` | 返回的数据，见各方法的说明 |
| `reqContext` | 请求中的参数，原样返回。部分方法不返回 |
| `requestId` | 请求里带了 `requestId` 时原样返回，可用来对应请求。部分方法不返回，此时同一 `action` + `op` 的响应按发送顺序对应 |

设备、成员、卡片等清单可能很长，会用另一个 `op` 分页返回，例如 `getCompanyDevice` 的数据在 `PubedCompanyDevice` 里。各方法的说明中有写明。

### 常用编号 {#ids}

| 编号 | 含义 | 从哪里取得 |
| --- | --- | --- |
| `companyID`（分组的方法里叫 `cid`） | 公司的 ID。文档中的「公司」「空间」「组织」是同一个东西 | 用 API Key 连接时不用填。用账号登录连接时，调用 [`biz3ManageCompany` 的 `get`](./bizapi_members.md#biz3managecompany-get) |
| `deviceUUID`（部分方法里叫 `deviceId`、`device_id`） | 设备的 UUID | [`getCompanyDevice`](./bizapi_devices.md#biz3managedevice-getcompanydevice) |
| `subUUID` | 用户的 ID | [`biz3ManageEmployee` 的 `get`](./bizapi_members.md#biz3manageemployee-get) |
| `gid` | 用户组或设备组的 ID | 用户组、设备组各自的 `getGroups` |

### 云端推送

有两种推送，不需要时忽略即可。

**设备等发生变化**：例如门锁状态变化时收到 [`pubDeviceStateChange`](./bizapi_control.md#biz3triggerlocker-pubdevicestatechange-server-push)。要接收门锁的状态变化，请先调用一次 [`getCompanyDevice`](./bizapi_devices.md#biz3managedevice-getcompanydevice)。全部推送见[方法一览](#push)。

**查询过的数据有更新**：云端把新的结果用 `biz3Live` 送来，不用重新查询。并非所有方法都支持。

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
| `request` | 当初发送的请求（字符串）。用 API Key 连接时，是换写之前的格式 |
| `run` | 查询编号，只增不减。比已收到的小时请丢弃 |
| `reply` | 新的响应，格式与该请求的普通响应相同 |

### 保持连接

- **心跳**：每 5 分钟发送 `{"action": "biz3KeepAlive"}`。3 秒内没有回复时视为已断开，请重新连接。
- **最长时间**：一条连接最长 2 小时，到期会断开，请重新连接。
- **重新连接**：间隔从 1 秒逐渐增加到 10 秒。连续失败时，先检查 `token` 是否有效。
- **恢复推送**：重新连接后，需要重新查询一次才会继续收到推送。

## 方法一览 {#methods}

方式一（账号登录）可以使用全部方法。方式二（API Key）只能使用 **API Key** 一栏为 ✅ 的方法。点击方法名查看参数和返回值。

### 设备管理 `biz3ManageDevice` {#m-biz3managedevice}

| 方法（`op`） | 作用 | API Key |
| --- | --- | :---: |
| [`getUserDevice`](./bizapi_devices.md#biz3managedevice-getuserdevice) | 获取当前登录用户个人持有的所有设备钥匙。用 API Key 时是组织所有者的，[有条件](#personal-devices) | ✅ |
| [`getCompanyDevice`](./bizapi_devices.md#biz3managedevice-getcompanydevice) | 获取公司下登记的全部设备。获取后，这条连接会收到这些设备的状态变化 | ✅ |
| [`add`](./bizapi_devices.md#biz3managedevice-add) | 将一个或多个设备钥匙登记（或更新）到公司 | ✅ |
| [`del`](./bizapi_devices.md#biz3managedevice-del) | 从公司中移除设备钥匙 | ✅ |
| [`updateName`](./bizapi_devices.md#biz3managedevice-updatename) | 修改设备在用户钥匙上的显示名称 | ✅ |
| [`updateRelayEnable`](./bizapi_devices.md#biz3managedevice-updaterelayenable) | 设置 Hub 3 LTE 每一路继电器是否启用 | ✅ |
| [`updateDeviceOrderKey`](./bizapi_devices.md#biz3managedevice-updatedeviceorderkey) | 调整某个设备在设备列表中的位置 | — |
| [`notifyList`](./bizapi_devices.md#biz3managedevice-notifylist) | 查询每个设备是否开启了推送通知（按手机的推送令牌） | — |
| [`notifyManage`](./bizapi_devices.md#biz3managedevice-notifymanage) | 开启或关闭某个设备的推送通知（按手机的推送令牌） | — |
| [`switchRecharge`](./bizapi_devices.md#biz3managedevice-switchrecharge) | 设置设备是否使用充电电池（影响电量计算） | ✅ |
| [`getDeviceStatus`](./bizapi_devices.md#biz3managedevice-getdevicestatus) | 获取单个设备的详情和当前状态 | ✅ |

### 操作历史 `biz3GetDeviceHistory` {#m-biz3getdevicehistory}

| 方法（`op`） | 作用 | API Key |
| --- | --- | :---: |
| [`getHistory`](./bizapi_devices.md#biz3getdevicehistory-gethistory) | 分页获取一个或多个设备的操作历史 | ✅ |
| [`getEnv`](./bizapi_devices.md#biz3getdevicehistory-getenv) | 获取某条历史记录发生时的环境数据 | ✅ |
| [`makeInvisible`](./bizapi_devices.md#biz3getdevicehistory-makeinvisible) | 隐藏一条历史记录，之后查询不再显示 | ✅ |

### 电量 `biz3GetDeviceBatteryRecord` {#m-biz3getdevicebatteryrecord}

| 方法（`op`） | 作用 | API Key |
| --- | --- | :---: |
| [`get`](./bizapi_devices.md#biz3getdevicebatteryrecord-get) | 获取设备最新的电池电压和电量 | ✅ |
| [`batch-get`](./bizapi_devices.md#biz3getdevicebatteryrecord-batch-get) | 分页获取设备的电池电压和电量记录 | ✅ |
| [`makeInvisible`](./bizapi_devices.md#biz3getdevicebatteryrecord-makeinvisible) | 隐藏一条电池记录，之后查询不再显示 | ✅ |

### 设备的钥匙持有者 `biz3GetDeviceEmployeeKeys` {#m-biz3getdeviceemployeekeys}

| 方法（`op`） | 作用 | API Key |
| --- | --- | :---: |
| [`get`](./bizapi_devices.md#biz3getdeviceemployeekeys-get) | 获取持有某设备钥匙的全部人员，包含访客钥匙 | ✅ |
| [`getLimited`](./bizapi_devices.md#biz3getdeviceemployeekeys-getlimited) | 只获取前 N 个钥匙持有者 | ✅ |

### 开锁 / 上锁 `biz3TriggerLocker` {#m-biz3triggerlocker}

| 方法（`op`） | 作用 | API Key |
| --- | --- | :---: |
| [（没有 `op`）](./bizapi_control.md#biz3triggerlocker-request) | 开锁、上锁、切换，或执行 Bot 动作，用 `cmd` 指定动作 | ✅ |

### Hub 3 和认证设备的命令 `biz3OperateIoT` {#m-biz3operateiot}

| 方法（`op`） | 作用 | API Key |
| --- | --- | :---: |
| [`cmd`](./bizapi_control.md#biz3operateiot-cmd) | 向 Hub 3 发送命令：添加 / 删除芝麻、固件升级、LED 亮度、继电器、Matter 配网、清除 WiFi | ✅ |
| [命令码，如 `109`](./bizapi_control.md#biz3operateiot-cmdcode-number-touch-pro) | 向 Sesame Touch 等认证设备发送卡片、密码命令。`op` 直接填命令码 | ✅ |

### 调用 RESTful API `biz3InvokeWebAPIs` {#m-biz3invokewebapis}

| 方法（`op`） | 作用 | API Key |
| --- | --- | :---: |
| [`webapi_ssm_shadow_get`](./bizapi_control.md#biz3invokewebapis-webapi-ssm-shadow-get) | 取得设备当前状态，结果与 RESTful API 相同 | ✅ |
| [`webapi_history_get`](./bizapi_control.md#biz3invokewebapis-webapi-history-get) | 分页取得设备的操作历史，结果与 RESTful API 相同 | ✅ |
| [`webapi_cmd_send`](./bizapi_control.md#biz3invokewebapis-webapi-cmd-send) | 开锁、上锁、切换，或执行 Bot 动作，结果与 RESTful API 相同 | ✅ |

### 红外遥控 `biz3IRRemote` {#m-biz3irremote}

| 方法（`op`） | 作用 | API Key |
| --- | --- | :---: |
| [`getRemoteList`](./bizapi_control.md#biz3irremote-getremotelist) | 分页取得某红外类型的遥控器型号列表 | ✅ |
| [`getRemoteListVersion`](./bizapi_control.md#biz3irremote-getremotelistversion) | 查询遥控器型号列表的数据版本，用来判断本地缓存是否过期 | ✅ |
| [`searchRemoteList`](./bizapi_control.md#biz3irremote-searchremotelist) | 按关键词搜索某红外类型的遥控器型号 | ✅ |
| [`sendIR`](./bizapi_control.md#biz3irremote-sendir) | 让 Hub 3 发射一个红外码 | ✅ |
| [`updateRemoteState`](./bizapi_control.md#biz3irremote-updateremotestate) | 保存遥控器最后一次发送的状态（命令串） | ✅ |
| [`addIRRemote`](./bizapi_control.md#biz3irremote-addirremote) | 把一个遥控器保存到 Hub 3 | ✅ |
| [`deleteIRRemote`](./bizapi_control.md#biz3irremote-deleteirremote) | 从 Hub 3 删除一个遥控器 | ✅ |
| [`duplicateIRRemote`](./bizapi_control.md#biz3irremote-duplicateirremote) | 复制遥控器（服务器生成新 UUID；自学习遥控器同时复制按键与红外数据） | ✅ |
| [`updateRemoteAlias`](./bizapi_control.md#biz3irremote-updateremotealias) | 修改遥控器别名 | ✅ |
| [`setRemoteKeyOrder`](./bizapi_control.md#biz3irremote-setremotekeyorder) | 保存遥控器按键排序 | ✅ |
| [`getRemoteKeyOrder`](./bizapi_control.md#biz3irremote-getremotekeyorder) | 取得遥控器按键排序 | ✅ |
| [`getIRMode`](./bizapi_control.md#biz3irremote-getirmode) | 取得 Hub 3 当前红外模式 | ✅ |
| [`setIRMode`](./bizapi_control.md#biz3irremote-setirmode) | 设置 Hub 3 红外模式（学习/控制） | ✅ |
| [`subscribeIRMode`](./bizapi_control.md#biz3irremote-subscribeirmode) | 订阅 Hub 3 红外模式变化通知 | ✅ |
| [`subscribeIRData`](./bizapi_control.md#biz3irremote-subscribeirdata) | 订阅 Hub 3 学习到的红外数据 | ✅ |
| [`unsubscribeIRMode`](./bizapi_control.md#biz3irremote-unsubscribeirmode) | 取消红外模式订阅 | ✅ |
| [`unsubscribeIRData`](./bizapi_control.md#biz3irremote-unsubscribeirdata) | 取消学习数据订阅 | ✅ |
| [`matchRemote`](./bizapi_control.md#biz3irremote-matchremote) | 用学习到的红外波形匹配码库中的遥控器型号 | ✅ |
| [`getIRCodes`](./bizapi_control.md#biz3irremote-getircodes) | 取得自学习遥控器的按键列表 | ✅ |
| [`addIRCode`](./bizapi_control.md#biz3irremote-addircode) | 为自学习遥控器新增一个按键（含学习到的红外数据） | ✅ |
| [`updateIRCode`](./bizapi_control.md#biz3irremote-updateircode) | 修改自学习按键名称 | ✅ |
| [`deleteIRCode`](./bizapi_control.md#biz3irremote-deleteircode) | 删除自学习按键 | ✅ |
| [`addRemoteToMatter`](./bizapi_control.md#biz3irremote-addremotetomatter) | 把红外遥控器以开/关两个动作桥接为 Matter 设备 | ✅ |

### 定时操作 `biz3Schedule` {#m-biz3schedule}

| 方法（`op`） | 作用 | API Key |
| --- | --- | :---: |
| [`getScheduleList`](./bizapi_control.md#biz3schedule-getschedulelist) | 取得当前用户的定时任务列表 | — |
| [`cancelSchedule`](./bizapi_control.md#biz3schedule-cancelschedule) | 取消一个定时任务 | — |

### Face3 `biz3Face3Qr` {#m-biz3face3qr}

| 方法（`op`） | 作用 | API Key |
| --- | --- | :---: |
| [`command`](./bizapi_control.md#biz3face3qr-command) | 向 Face3 设备发送命令，目前用于唤醒设备 | — |
| [`list`](./bizapi_control.md#biz3face3qr-list) | 列出当前登录用户绑定的 Face3 设备 | — |
| [`live`](./bizapi_control.md#biz3face3qr-live) | 取得多人观看 / 多方通话用的房间凭证（LiveKit） | — |
| [`viewer`](./bizapi_control.md#biz3face3qr-viewer) | 取得单独观看视频用的临时凭证（KVS WebRTC），有效 15 分钟 | — |

### 成员 `biz3ManageEmployee` {#m-biz3manageemployee}

| 方法（`op`） | 作用 | API Key |
| --- | --- | :---: |
| [`get`](./bizapi_members.md#biz3manageemployee-get) | 获取空间的成员列表。数据通过 `pubEmployees` 分页返回 | ✅ |
| [`add`](./bizapi_members.md#biz3manageemployee-add) | 向空间添加成员：按邮箱/姓名添加（可 CSV 批量），或通过好友 QR 码添加 | — |
| [`update`](./bizapi_members.md#biz3manageemployee-update) | 更新成员资料（名称/部门/电话），或修改当前用户自己的昵称 | — |
| [`delete`](./bizapi_members.md#biz3manageemployee-delete) | 从空间删除成员 | — |
| [`order`](./bizapi_members.md#biz3manageemployee-order) | 保存成员列表的排列顺序 | — |
| [`currentInfo`](./bizapi_members.md#biz3manageemployee-currentinfo) | 获取当前登录用户自己的资料（昵称、邮箱、最近登录记录） | — |

### 角色 `biz3ManageRole` {#m-biz3managerole}

| 方法（`op`） | 作用 | API Key |
| --- | --- | :---: |
| [`get`](./bizapi_members.md#biz3managerole-get) | 获取空间内的全部角色 | ✅ |
| [`post`](./bizapi_members.md#biz3managerole-post) | 新建角色或覆盖已有角色的可访问页面 | — |
| [`delete`](./bizapi_members.md#biz3managerole-delete) | 删除角色 | — |

### 成员的钥匙 `biz3ManageEmployeeDevice` {#m-biz3manageemployeedevice}

| 方法（`op`） | 作用 | API Key |
| --- | --- | :---: |
| [`add`](./bizapi_members.md#biz3manageemployeedevice-add) | 把设备钥匙分享给一个或多个成员（成员×设备 的组合逐条列出） | ✅ |
| [`del`](./bizapi_members.md#biz3manageemployeedevice-del) | 撤销成员的设备钥匙，或删除访客钥匙 | ✅ |
| [`get`](./bizapi_members.md#biz3manageemployeedevice-get) | 获取某成员持有的全部设备钥匙 | ✅ |
| [`group`](./bizapi_members.md#biz3manageemployeedevice-group) | 把一组设备组的钥匙分享给一个用户组（组钥匙） | ✅ |
| [`updateGuestTag`](./bizapi_members.md#biz3manageemployeedevice-updateguesttag) | 修改访客钥匙的显示名称（标签） | ✅ |
| [`generateQRToken`](./bizapi_members.md#biz3manageemployeedevice-generateqrtoken) | 生成用于分享设备钥匙的 QR 码 token | ✅ |
| [`redeemQRToken`](./bizapi_members.md#biz3manageemployeedevice-redeemqrtoken) | 用扫描到的 QR 码 URL 向服务器兑换真实的设备钥匙内容 | — |

### 用户组 `biz3ManageEmployeeGroup` {#m-biz3manageemployeegroup}

| 方法（`op`） | 作用 | API Key |
| --- | --- | :---: |
| [`getGroups`](./bizapi_members.md#biz3manageemployeegroup-getgroups) | 获取空间内的全部用户组 | ✅ |
| [`add`](./bizapi_members.md#biz3manageemployeegroup-add) | 新建用户组 | ✅ |
| [`update`](./bizapi_members.md#biz3manageemployeegroup-update) | 修改用户组名称 | ✅ |
| [`deleteGroups`](./bizapi_members.md#biz3manageemployeegroup-deletegroups) | 批量删除用户组 | ✅ |
| [`addBindUser`](./bizapi_members.md#biz3manageemployeegroup-addbinduser) | 向用户组添加成员 | ✅ |
| [`removeBindUser`](./bizapi_members.md#biz3manageemployeegroup-removebinduser) | 从用户组移除成员 | ✅ |
| [`getBindDeviceGroup`](./bizapi_members.md#biz3manageemployeegroup-getbinddevicegroup) | 获取某用户组被授予的设备组钥匙（组钥匙） | ✅ |
| [`removeBindDeviceGroup`](./bizapi_members.md#biz3manageemployeegroup-removebinddevicegroup) | 解除用户组与某设备组之间的组钥匙 | ✅ |

### 设备组 `biz3ManageDeviceGroup` {#m-biz3managedevicegroup}

| 方法（`op`） | 作用 | API Key |
| --- | --- | :---: |
| [`getGroups`](./bizapi_members.md#biz3managedevicegroup-getgroups) | 获取空间内的全部设备组 | ✅ |
| [`add`](./bizapi_members.md#biz3managedevicegroup-add) | 新建设备组 | ✅ |
| [`update`](./bizapi_members.md#biz3managedevicegroup-update) | 修改设备组名称 | ✅ |
| [`deleteGroups`](./bizapi_members.md#biz3managedevicegroup-deletegroups) | 批量删除设备组 | ✅ |
| [`addBindDevice`](./bizapi_members.md#biz3managedevicegroup-addbinddevice) | 向设备组添加设备 | ✅ |
| [`removeBindDevice`](./bizapi_members.md#biz3managedevicegroup-removebinddevice) | 从设备组移除设备 | ✅ |
| [`getBindUserGroup`](./bizapi_members.md#biz3managedevicegroup-getbindusergroup) | 获取某设备组授予了组钥匙的用户组 | ✅ |
| [`removeBindUserGroup`](./bizapi_members.md#biz3managedevicegroup-removebindusergroup) | 解除设备组与某用户组之间的组钥匙 | ✅ |

### 卡片和密码 `biz3ManageAccessCtlAuthData` {#m-biz3manageaccessctlauthdata}

| 方法（`op`） | 作用 | API Key |
| --- | --- | :---: |
| [`getCards`](./bizapi_members.md#biz3manageaccessctlauthdata-getcards) | 获取认证设备上当前的卡片。数据通过 `pubCardLinkedIDs` 按设备分页返回 | ✅ |
| [`getPasscodes`](./bizapi_members.md#biz3manageaccessctlauthdata-getpasscodes) | 获取认证设备上当前的密码。数据通过 `pubPasscodeLinkedIDs` 按设备分页返回 | ✅ |
| [`getCardsByStpDevice`](./bizapi_members.md#biz3manageaccessctlauthdata-getcardsbystpdevice) | 分页获取某认证设备登记过的全部卡片，包含已删除的 | ✅ |
| [`updateCardName`](./bizapi_members.md#biz3manageaccessctlauthdata-updatecardname) | 设置卡片的名称 | ✅ |
| [`updatePasscodeName`](./bizapi_members.md#biz3manageaccessctlauthdata-updatepasscodename) | 设置密码的名称 | ✅ |
| [`updateCardOwner`](./bizapi_members.md#biz3manageaccessctlauthdata-updatecardowner) | 设置或解除卡片的持有成员 | — |
| [`postCards`](./bizapi_members.md#biz3manageaccessctlauthdata-postcards) | 把已写入设备的卡片保存到云端 | ✅ |
| [`postPasscodes`](./bizapi_members.md#biz3manageaccessctlauthdata-postpasscodes) | 把已写入设备的密码保存到云端 | ✅ |
| [`delCards`](./bizapi_members.md#biz3manageaccessctlauthdata-delcards) | 设备上删除卡片后，删除云端对应的数据 | ✅ |
| [`delPasscodes`](./bizapi_members.md#biz3manageaccessctlauthdata-delpasscodes) | 设备上删除密码后，删除云端对应的数据 | ✅ |
| [`clearCards`](./bizapi_members.md#biz3manageaccessctlauthdata-clearcards) | 清空云端保存的某认证设备的卡片数据，用于重新从设备读取 | ✅ |
| [`clearPasscodes`](./bizapi_members.md#biz3manageaccessctlauthdata-clearpasscodes) | 清空云端保存的某认证设备的密码数据，用于重新从设备读取 | ✅ |

### 当前用户 `biz3GetLoginUser` {#m-biz3getloginuser}

| 方法（`op`） | 作用 | API Key |
| --- | --- | :---: |
| [（没有 `op`）](./bizapi_members.md#biz3getloginuser-request) | 获取当前用户在某个空间（公司）中的角色、可访问页面和配额 | — |

### 空间（公司） `biz3ManageCompany` {#m-biz3managecompany}

| 方法（`op`） | 作用 | API Key |
| --- | --- | :---: |
| [`get`](./bizapi_members.md#biz3managecompany-get) | 获取当前用户所属的全部空间列表 | — |
| [`add`](./bizapi_members.md#biz3managecompany-add) | 新建一个空间（公司） | — |
| [`delete`](./bizapi_members.md#biz3managecompany-delete) | 删除当前空间 | — |
| [`updateName`](./bizapi_members.md#biz3managecompany-updatename) | 修改空间名称 | — |

### 云端推送 {#push}

| 推送（`op`） | 含义 | API Key |
| --- | --- | :---: |
| [`pubDeviceStateChange`](./bizapi_control.md#biz3triggerlocker-pubdevicestatechange-server-push) | 某个设备的状态变了 | ✅ |
| [`subscribeIRModeRsp`](./bizapi_control.md#biz3irremote-subscribeirmodersp-server-push) | Hub 3 的红外模式变了 | ✅ |
| [`subscribeIRDataRsp`](./bizapi_control.md#biz3irremote-subscribeirdatarsp-server-push) | Hub 3 学习到了红外数据 | ✅ |
