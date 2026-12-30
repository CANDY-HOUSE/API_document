---
title: 206. BLE TX Power
---
# 206. BLE TX Power (Bluetooth Transmit Power)

The phone sends the Bluetooth transmit power setting command (item_code:206) with a 1-byte value. The Sesame device returns success, stores the value in flash memory, and publishes the current value.

When a door seals tightly against its frame, the Bluetooth signal is weakened, and a device outside the door such as Sesame Touch tends to lose its connection to the lock inside. This setting lets the user adjust the transmit power to keep the Bluetooth connection stable.

There is no command to read the current value. The current value is only published by the Sesame device.

## Sequence Diagram

```mermaid
sequenceDiagram
Sesame->>APP: publish after registration or login {SSM3_ITEM_CODE_BLE_TX_POWER_SETTING(206),current value}
APP->>Sesame: {SSM3_ITEM_CODE_BLE_TX_POWER_SETTING(206),tx_power}
Sesame-->>APP: command success
Sesame->>APP: publish {SSM3_ITEM_CODE_BLE_TX_POWER_SETTING(206),applied value}
```

## Data Sent by Mobile Phone

| Byte |    1     |     0     |
| ---- | :------: | :-------: |
| Data | tx_power | item code |

item code : SSM3_ITEM_CODE_BLE_TX_POWER_SETTING (206)

tx_power : signed 8-bit integer (int8_t), in dBm. The allowed values differ by model; see "Supported Devices and Allowed Values".

## Response from Sesame

| Byte        |            2             |       1        |     0     |
| ----------- | :----------------------: | :------------: | :-------: |
| Data        |           res            |   item_code    |   type    |
| Description | Command processing state | Command number | Push type |

type : SSM2_OP_CODE_RESPONSE (0x07)

item code : SSM3_ITEM_CODE_BLE_TX_POWER_SETTING (206)

res : CMD_RESULT_SUCCESS (0x00)

The Sesame device returns success before it checks the value, so res is CMD_RESULT_SUCCESS even when the value is out of range; there is no error code. An out-of-range value is replaced by the default value of the model. Use the publish that follows to learn the value actually applied.

## Publish from Sesame

| Byte        |       2       |       1        |     0     |
| ----------- | :-----------: | :------------: | :-------: |
| Data        |   tx_power    |   item_code    |   type    |
| Description | Current value | Command number | Push type |

type : SSM2_OP_CODE_PUBLISH (0x08)

item code : SSM3_ITEM_CODE_BLE_TX_POWER_SETTING (206)

tx_power : signed 8-bit integer (int8_t), in dBm.

The Sesame device publishes this:

- after registration completes
- after login completes
- after it receives the setting command and applies the value

## Behaviour of the Setting

- The value is stored in flash memory and is kept after power is removed.
- No reboot is needed. The Sesame device restarts Bluetooth advertising and the new transmit power takes effect.
- tx_power is a setting value. The actual radio output depends on the hardware of each model and can be lower than the setting value.

## Supported Devices and Allowed Values

| Device | Allowed values (dBm) | Default (dBm) |
| ------ | :------------------: | :-----------: |
| Sesame 5, Sesame 5 Pro, Sesame 5 US, Sesame Bike 2, Sesame Bot 2, Sesame Bot 3 | -4 to 20 | -4 |
| Sesame 6, Sesame 6 Pro | -4, -1 to 14, 20 | -4 |
| Sesame Bike 3 | -4, -1 to 20 | -4 |
| Sesame Touch, Sesame Touch Pro, Sesame Touch 2, Sesame Touch 2 Pro, Sesame Face 1 series, Sesame Face 2 series | 0 to 20 | 0 |
| Remote, Remote nano, Open Sensor | 0 to 20 | 0 |

- When Sesame 6 or Sesame 6 Pro receives a value that is not in the table, it rounds down to the nearest allowed value: 15 to 19 become 14, and -3 and -2 become -4. Sesame Bike 3 does the same: -3 and -2 become -4. The publish carries the rounded value.
- Hub 3, WiFi Module 2 and the SesameOS2 devices (Sesame 3, Sesame 4, Sesame Bot 1, Sesame Bike 1) do not support this command.
- Older firmware does not support this command and does not publish item code 206.

## The Value 21 Before Any Publish

In the SDK, `bleTxPower` starts at 21 (iOS: `CHDeviceUnsetBleTxPowerValue`, Android: `CHDevices.UNSET_BLE_TX_POWER_VALUE`), which means the Sesame device has not published a value yet. 21 is not an allowed value. If `bleTxPower` is still 21 after login, treat the firmware as not supporting this command. The demo app does not send the setting command while `bleTxPower` is 21, and accepts only values from -4 to 20.

## SDK Functions

|               | iOS | Android |
| ------------- | --- | ------- |
| Set           | `setBleTxPower(txPower: UInt8, result: @escaping (CHResult<CHEmpty>))` | `setBleTxPower(txPower: Byte, result: CHResult<CHEmpty>)` |
| Current value | `bleTxPower: UInt8` | `bleTxPower: Byte` |
| Publish callback | `onBleTxPowerReceive(device: CHDevice, txPower: UInt8)` | `onBleTxPowerReceive(device: CHDevices, txPower: Byte)` |

On iOS the type of `txPower` is `UInt8`. Pass a negative value as `UInt8(bitPattern: Int8(value))`, and read it back with `Int8(bitPattern: device.bleTxPower)`.

## iOS, Android, Firmware Examples

### Android Example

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

### iOS Example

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

### Firmware Example

```jsx | pure
static void tell_mobile_ble_tx_power_setting(mobile_app_t *mobile) {
    ble_tx_buf[0] = SSM2_OP_CODE_PUBLISH;
    ble_tx_buf[1] = SSM3_ITEM_CODE_BLE_TX_POWER_SETTING;
    ble_tx_buf[2] = adv_env.adv_txpwr_intv.tx_pwr;
    talk_to_mobile(mobile, SSM2_SEG_PARSING_TYPE_CIPHERTEXT, ble_tx_buf, 3);
}
```
