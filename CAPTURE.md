This page describes MontyPay iOS SDK CAPTURE Adapter.

# Overview

CAPTURE request is used to submit previously authorized transaction (created by SALE request with parameter auth = Y).

Hold funds will be transferred to Merchants account.

![](https://user-images.githubusercontent.com/85153851/122538519-4f746300-d02f-11eb-9270-6fdf798e496b.gif)

# CAPTURE

1. The CAPTURE Adapter operation method based on the cardholder data:

```
/**
 * @param transactionId transaction ID in the Payment Platform. UUID format value.
 * @param payerEmail customer’s email. String up to 256 characters.
 * @param cardNumber the credit card number.
 * @param amount the amount for capture. Only one partial capture is allowed. Numbers in the form XXXX.XX (without leading zeros).
 * @param callback the [AkuratecoCaptureCallback].
 */
func execute(transactionId: String,
             payerEmail: String,
             cardNumber: String,
             amount: Double?,
             callback: @escaping AkuratecoCaptureCallback) -> URLSessionDataTas
```
2. The CAPTURE Adapter operation method based on the hash data:

```
/**
 * @param transactionId transaction ID in the Payment Platform. UUID format value.
 * @param hash special signature to validate your request to payment platform.
 * @param amount the amount for capture. Only one partial capture is allowed. Numbers in the form XXXX.XX (without leading zeros).
 * @param callback the [AkuratecoCaptureCallback].
 */
func execute(transactionId: String,
             hash: String,
             amount: Double?,
             callback: @escaping AkuratecoCaptureCallback) -> URLSessionDataTask
```

3. The `AkuratecoCaptureCallback` results:

|REsult|Description|
|-----------|---------|
|`AkuratecoCaptureResult.success`|	success result.|
|`AkuratecoCaptureResult.decline`|	result with the decline reason.|

[Go to CREDITVOID](https://github.com/MontypayApi/MontyPay-ios-sdk/wiki/CREDITVOID)

![](https://user-images.githubusercontent.com/85153851/122539035-d3c6e600-d02f-11eb-8af5-5314dc538f2f.png)