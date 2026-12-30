---
title: 206. BLE TX Power
---
# 206. BLE TX Power（Bluetooth 送信出力）

スマートフォンから Bluetooth 送信出力設定(item_code:206)コマンドと 1 バイトの設定値を送信します。Sesame デバイスは成功を返し、設定値をフラッシュメモリに保存して、現在の設定値を通知します。

ドアと枠の密閉性が高いと Bluetooth の電波が弱まり、ドアの外側にある Sesame Touch などのデバイスと内側のロックとの接続が切れやすくなります。この設定により、ユーザーが送信出力を調整して Bluetooth 接続を安定させることができます。

現在の設定値を読み出すコマンドはありません。現在の設定値は Sesame デバイスからの通知でのみ取得できます。

## シーケンス図

```mermaid
sequenceDiagram
Sesame->>APP: 登録またはログインの完了後に通知 {SSM3_ITEM_CODE_BLE_TX_POWER_SETTING(206),現在の設定値}
APP->>Sesame: {SSM3_ITEM_CODE_BLE_TX_POWER_SETTING(206),tx_power}
Sesame-->>APP: コマンド成功
Sesame->>APP: 通知 {SSM3_ITEM_CODE_BLE_TX_POWER_SETTING(206),実際に適用された設定値}
```

## スマートフォンから送信するデータ

| バイト |    1     |       0        |
| ------ | :------: | :------------: |
| データ | tx_power | アイテムコード |

アイテムコード: SSM3_ITEM_CODE_BLE_TX_POWER_SETTING (206)

tx_power: 符号付き 8 ビット整数(int8_t)、単位は dBm です。設定できる値は機種によって異なります。「対応デバイスと設定できる値」を参照してください。

## Sesame からの返信

| バイト |        2         |       1        |     0      |
| ------ | :--------------: | :------------: | :--------: |
| データ |       res        | アイテムコード |   タイプ   |
| 説明   | コマンド処理状態 |    指令番号    | プッシュ型 |

タイプ: SSM2_OP_CODE_RESPONSE (0x07)

アイテムコード: SSM3_ITEM_CODE_BLE_TX_POWER_SETTING (206)

res: CMD_RESULT_SUCCESS (0x00)

Sesame デバイスは設定値を検査する前に成功を返すため、設定値が範囲外でも res は CMD_RESULT_SUCCESS になり、エラーコードは返りません。範囲外の設定値は、その機種の初期値に置き換えられます。実際に適用された設定値は、続いて届く通知で確認してください。

## Sesame が通知する内容

| バイト |      2       |       1        |     0      |
| ------ | :----------: | :------------: | :--------: |
| データ |   tx_power   | アイテムコード |   タイプ   |
| 説明   | 現在の設定値 |    指令番号    | プッシュ型 |

タイプ: SSM2_OP_CODE_PUBLISH (0x08)

アイテムコード: SSM3_ITEM_CODE_BLE_TX_POWER_SETTING (206)

tx_power: 符号付き 8 ビット整数(int8_t)、単位は dBm です。

通知されるタイミングは次のとおりです。

- 登録の完了後
- ログインの完了後
- 設定コマンドを受信して設定値を適用した後

## 設定値の動作

- 設定値はフラッシュメモリに保存され、電源を切っても保持されます。
- 再起動は不要です。Sesame デバイスが Bluetooth アドバタイズを再開始し、新しい送信出力が有効になります。
- tx_power は設定値です。実際の無線出力は機種ごとのハードウェアに依存し、設定値より低くなる場合があります。

## 対応デバイスと設定できる値

| デバイス | 設定できる値 (dBm) | 初期値 (dBm) |
| -------- | :----------------: | :----------: |
| Sesame 5、Sesame 5 Pro、Sesame 5 US、Sesame Bike 2、Sesame Bot 2、Sesame Bot 3 | -4 ~ 20 | -4 |
| Sesame 6、Sesame 6 Pro | -4、-1 ~ 14、20 | -4 |
| Sesame Bike 3 | -4、-1 ~ 20 | -4 |
| Sesame Touch、Sesame Touch Pro、Sesame Touch 2、Sesame Touch 2 Pro、Sesame Face 1 シリーズ、Sesame Face 2 シリーズ | 0 ~ 20 | 0 |
| Remote、Remote nano、Open Sensor | 0 ~ 20 | 0 |

- Sesame 6、Sesame 6 Pro は、表にない値を受信すると、それ以下で最も近い値に切り下げます。15 ~ 19 は 14 に、-3 と -2 は -4 になります。Sesame Bike 3 も同様に、-3 と -2 は -4 になります。通知されるのは切り下げ後の値です。
- Hub 3、WiFi Module 2、および SesameOS2 のデバイス（Sesame 3、Sesame 4、Sesame Bot 1、Sesame Bike 1）は、このコマンドに対応していません。
- 古いファームウェアはこのコマンドに対応しておらず、アイテムコード 206 の通知も行いません。

## 設定値を受信する前の値 21

SDK の `bleTxPower` の初期値は 21 です（iOS: `CHDeviceUnsetBleTxPowerValue`、Android: `CHDevices.UNSET_BLE_TX_POWER_VALUE`）。これは、Sesame デバイスからまだ設定値が通知されていないことを表します。21 は設定できる値ではありません。ログイン後も `bleTxPower` が 21 のままの場合は、ファームウェアがこのコマンドに対応していないものとして扱ってください。デモアプリは `bleTxPower` が 21 の間は設定コマンドを送信せず、-4 ~ 20 の値のみを受け付けます。

## SDK の関数

|            | iOS | Android |
| ---------- | --- | ------- |
| 設定       | `setBleTxPower(txPower: UInt8, result: @escaping (CHResult<CHEmpty>))` | `setBleTxPower(txPower: Byte, result: CHResult<CHEmpty>)` |
| 現在の値   | `bleTxPower: UInt8` | `bleTxPower: Byte` |
| 通知の受信 | `onBleTxPowerReceive(device: CHDevice, txPower: UInt8)` | `onBleTxPowerReceive(device: CHDevices, txPower: Byte)` |

iOS の `txPower` の型は `UInt8` です。負の値は `UInt8(bitPattern: Int8(value))` で渡し、読み取るときは `Int8(bitPattern: device.bleTxPower)` で符号付きに戻してください。

## iOS、Android、ファームウェア 例

### Android の例

```kotlin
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

### iOS の例

```swift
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

### ファームウェアの例

```c
static void tell_mobile_ble_tx_power_setting(mobile_app_t *mobile) {
    ble_tx_buf[0] = SSM2_OP_CODE_PUBLISH;
    ble_tx_buf[1] = SSM3_ITEM_CODE_BLE_TX_POWER_SETTING;
    ble_tx_buf[2] = adv_env.adv_txpwr_intv.tx_pwr;
    talk_to_mobile(mobile, SSM2_SEG_PARSING_TYPE_CIPHERTEXT, ble_tx_buf, 3);
}
```
