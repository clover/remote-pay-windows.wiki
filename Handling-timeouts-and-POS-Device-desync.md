# Handling timeouts and POS/Device desync
**Table of Contents**
* [Handling Timeouts](#handling-timeouts)
  * [Identifying a Timeout](#identifying-a-timeout)
  * [Close the Timed Out Screen](#close-the-timed-out-screen)
* [POS / Device Desync](#pos--device-desync)
  * [Retrieve the Device Status](#retrieve-the-device-status)
  * [Resend the Last Message](#resend-the-last-message)
* [Reset the Device](#reset-the-device)
---------------------

## Assumptions

This article assumes the POS application has properly defined and initialized `connector` and `listener` variables.

```csharp
ICloverConnector connector = ...;
ICloverConnectorListener listener = ...;
connector.AddCloverConnectorListener(listener);
connector.InitializeConnection();
```

## Handling Timeouts

> **Scenario:**<br/>
> `connector.Sale(SaleRequest)` was called requiring user interaction to complete the sale.<br/>
> :warning: The user did not complete the sale in time and a `TIMED OUT` screen is displayed.<br/>
> :clock4: The device waits on the `TIMED OUT` screen waiting for the `OK` button to be pressed.

### Identifying a Timeout

During a timeout the `listener.OnDeviceActivityStart` method will be called with:

```js
{
  "EventState": 7, // DeviceEventState.TIMED_OUT
  "Code": 0,
  "Message": "Timed out",
  "Options": null,
  "InputOptions": [
    {
      "keyPress": 40, // KeyPress.ENTER
      "description": "OK"
    }
  ]
}
```

Additionally when the timeout is closed, the `listener.OnDeviceActivityEnd` method will be called with the same data.

### Close the Timed Out Screen

Use `connector.InvokeInputOption` to press the `OK` button.

```csharp
connector.InvokeInputOption(new InputOption {
  description = "OK",
  keyPress = KeyPress.ENTER
});
```

## POS / Device Desync

> **Scenario:**<br/>
> `connector.Sale(SaleRequest)` was called for a sale that requires payment confirmation.<br/>
> :warning: The POS application is interrupted or restarts without accepting or rejecting the payment.<br/>
> :clock4: The device waits for either `connector.AcceptPayment(Payment)` or `connector.RejectPayment(Payment)` to be called.

### Retrieve the Device Status

Use `connector.RetrieveDeviceStatus` to retrieve the last device status.

```csharp
connector.RetrieveDeviceStatus(new RetrieveDeviceStatusRequest());
```

The `listener.OnRetrieveDeviceStatusResponse` method will be called with:

```js
{
  "State": 3, // ExternalDeviceState.WAITING_FOR_CUSTOMER
  "Data": {
    "ExternalPaymentId": "JnUR1E2Qi9uTWziIVCm6YGGOopHeghk5",
    "CustomActivityId": null
  },
  "Success": true,
  "Result": 0, // ResponseCode.SUCCESS
  "Reason": null,
  "Message": null
}
```

### Resend the Last Message

The `connector.RetrieveDeviceStatus` method can also be used in order to replay the last device message.

```csharp
connector.RetrieveDeviceStatus(new RetrieveDeviceStatusRequest {
  sendLastMessage = true
});
```

The `listener.OnConfirmPaymentRequest` method will be called allowing the POS application to either invoke `connector.AcceptPayment` or `connector.RejectPayment`.

## Reset the Device

Use `connector.ResetDevice` to reset the device.

```csharp
connector.ResetDevice();
```