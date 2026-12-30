---
title: 206. BLE TX Power
---
# 206. BLE TX Power 藍牙發射功率

手機送出藍牙發射功率設定(item_code:206)指令及 1 個位元組的設定值，Sesame 裝置回傳成功、把設定值寫入快閃記憶體，並主動推送目前的設定值。

門與牆的密封較好時，藍牙訊號會被削弱，門外的 Sesame Touch 等裝置與門內的鎖容易斷線。這個設定讓使用者自行調整發射功率，以維持藍牙連線。

沒有讀取目前設定值的指令，目前的設定值只會由 Sesame 裝置主動推送。

## 循序圖

```mermaid
sequenceDiagram
Sesame->>APP: 註冊或登入完成後推送 {SSM3_ITEM_CODE_BLE_TX_POWER_SETTING(206),目前的設定值}
APP->>Sesame: {SSM3_ITEM_CODE_BLE_TX_POWER_SETTING(206),tx_power}
Sesame-->>APP: 命令成功
Sesame->>APP: 推送 {SSM3_ITEM_CODE_BLE_TX_POWER_SETTING(206),實際套用的設定值}
```

## 手機送出資料

| Byte |    1     |     0     |
| ---- | :------: | :-------: |
| Data | tx_power | item code |

item code : SSM3_ITEM_CODE_BLE_TX_POWER_SETTING (206)

tx_power : 有號 8 位元整數(int8_t)，單位 dBm。可設定的範圍依機種而異，詳見「支援的裝置與可設定的值」。

## Sesame 回傳內容

| Byte |      2       |     1     |    0     |
| ---- | :----------: | :-------: | :------: |
| Data |     res      | item_code |   type   |
| 說明 | 命令處裡狀態 | 指令編號  | 推送類型 |

type : SSM2_OP_CODE_RESPONSE (0x07)

item code : SSM3_ITEM_CODE_BLE_TX_POWER_SETTING (206)

res : CMD_RESULT_SUCCESS (0x00)

Sesame 裝置在檢查設定值之前就回傳成功，因此設定值超出範圍時 res 仍然是 CMD_RESULT_SUCCESS，沒有錯誤碼。超出範圍的設定值會被換成該機種的預設值。實際套用的設定值請以之後的推送內容為準。

## Sesame 推送內容

| Byte |     2      |     1     |    0     |
| ---- | :--------: | :-------: | :------: |
| Data |  tx_power  | item_code |   type   |
| 說明 | 目前的設定值 | 指令編號  | 推送類型 |

type : SSM2_OP_CODE_PUBLISH (0x08)

item code : SSM3_ITEM_CODE_BLE_TX_POWER_SETTING (206)

tx_power : 有號 8 位元整數(int8_t)，單位 dBm。

推送時機：

- 註冊完成後
- 登入完成後
- 收到設定指令並套用之後

## 設定值的行為

- 設定值寫入快閃記憶體，斷電後仍然保留。
- 不需要重新啟動。Sesame 裝置會重新開始藍牙廣播，新的發射功率隨即生效。
- tx_power 是設定值，實際的無線輸出取決於各機種的硬體，可能低於設定值。

## 支援的裝置與可設定的值

| 裝置 | 可設定的值 (dBm) | 預設值 (dBm) |
| ---- | :--------------: | :----------: |
| Sesame 5、Sesame 5 Pro、Sesame 5 US、Sesame Bike 2、Sesame Bot 2、Sesame Bot 3 | -4 ~ 20 | -4 |
| Sesame 6、Sesame 6 Pro | -4、-1 ~ 14、20 | -4 |
| Sesame Bike 3 | -4、-1 ~ 20 | -4 |
| Sesame Touch、Sesame Touch Pro、Sesame Touch 2、Sesame Touch 2 Pro、Sesame Face 1 系列、Sesame Face 2 系列 | 0 ~ 20 | 0 |
| Remote、Remote nano、Open Sensor | 0 ~ 20 | 0 |

- Sesame 6、Sesame 6 Pro 收到表中沒有的值時，會往下取到最接近的值：15 ~ 19 變成 14，-3 與 -2 變成 -4。Sesame Bike 3 也一樣：-3 與 -2 變成 -4。推送內容是取整之後的值。
- Hub 3、WiFi Module 2，以及 SesameOS2 的裝置（Sesame 3、Sesame 4、Sesame Bot 1、Sesame Bike 1）不支援這個指令。
- 舊版韌體不支援這個指令，也不會推送 item code 206。

## 尚未收到設定值時的 21

SDK 的 `bleTxPower` 初始值是 21（iOS：`CHDeviceUnsetBleTxPowerValue`，Android：`CHDevices.UNSET_BLE_TX_POWER_VALUE`），表示 Sesame 裝置還沒有推送過設定值。21 不是可設定的值。登入之後 `bleTxPower` 仍然是 21 時，可以視為韌體不支援這個指令。Demo App 在 `bleTxPower` 是 21 時不送出設定指令，而且只接受 -4 ~ 20 的值。

## SDK 的函式

|          | iOS | Android |
| -------- | --- | ------- |
| 設定     | `setBleTxPower(txPower: UInt8, result: @escaping (CHResult<CHEmpty>))` | `setBleTxPower(txPower: Byte, result: CHResult<CHEmpty>)` |
| 目前的值 | `bleTxPower: UInt8` | `bleTxPower: Byte` |
| 推送通知 | `onBleTxPowerReceive(device: CHDevice, txPower: UInt8)` | `onBleTxPowerReceive(device: CHDevices, txPower: Byte)` |

iOS 的 `txPower` 型別是 `UInt8`，負數請以 `UInt8(bitPattern: Int8(value))` 傳入，讀取時以 `Int8(bitPattern: device.bleTxPower)` 還原。

## iOS、Android、韌體範例

### Android 範例

```java
    override fun setBleTxPower(txPower: Byte, result: CHResult<CHEmpty>) {
        if (!isBleAvailable(result)) return
        sendCommand(SesameOS3Payload(SesameItemCode.SSM3_ITEM_CODE_BLE_TX_POWER_SETTING.value, byteArrayOf(txPower)), DeviceSegmentType.cipher) { response ->
            if (response.cmdResultCode == SesameResultCode.success.value) {
                bleTxPower = txPower
                result(Result.success(CHResultState.CHResultStateBLE(CHEmpty())))
            } else {
                result(Result.failure(NSError(response.cmdResultCode.toString(), "CBCentralManager", response.cmdResultCode.toInt())))
            }
        }
    }
```

### iOS 範例

```jsx | pure
    func setBleTxPower(txPower: UInt8, result: @escaping (CHResult<CHEmpty>)) {
        if !isBleAvailable(result) { return }

        sendCommand(.init(.SSM3_ITEM_CODE_BLE_TX_POWER_SETTING, Data([txPower]))) { responsePayload in
            if responsePayload.cmdResultCode == .success {
                result(.success(CHResultStateBLE(input: CHEmpty())))
            } else {
                result(.failure(self.errorFromResultCode(responsePayload.cmdResultCode)))
            }
        }
    }
```

### 韌體範例

```jsx | pure
static void tell_mobile_ble_tx_power_setting(mobile_app_t *mobile) {
    ble_tx_buf[0] = SSM2_OP_CODE_PUBLISH;
    ble_tx_buf[1] = SSM3_ITEM_CODE_BLE_TX_POWER_SETTING;
    ble_tx_buf[2] = adv_env.adv_txpwr_intv.tx_pwr;
    talk_to_mobile(mobile, SSM2_SEG_PARSING_TYPE_CIPHERTEXT, ble_tx_buf, 3);
}
```
