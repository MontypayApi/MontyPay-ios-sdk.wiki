This page describes MontyPay iOS SDK GET_TRANS_STATUS Adapter.

# Overview

Gets order status from Payment Platform.

![](https://user-images.githubusercontent.com/85153851/122552503-104e0e00-d03f-11eb-8a2f-ab030b80fb4f.gif)

# ** GET_TRANS_STATUS**

1. The GET_TRANS_STATUS Adapter operation method based on the cardholder data:

```
/**
 * @param transactionId transaction ID in the Payment Platform. UUID format value.
 * @param payerEmail customer’s email. String up to 256 characters.
 * @param cardNumber the credit card number.
 * @param callback the [AkuratecoGetTransactionStatusCallback].
 */
func execute(transactionId: String,
             payerEmail: String,
             cardNumber: String,
             callback: @escaping AkuratecoGetTransactionStatusCallback) -> URLSessionDataTask

```

2. The GET_TRANS_STATUS Adapter operation method based on the hash data:

```
/**
 * @param transactionId transaction ID in the Payment Platform. UUID format value.
 * @param hash special signature to validate your request to payment platform.
 * @param callback the [AkuratecoGetTransactionStatusCallback].
 */
func execute(transactionId: String,
             hash: String,
             callback: @escaping AkuratecoGetTransactionStatusCallback) -> URLSessionDataTask


```

3. The `AkuratecoGetTransactionStatusCallback` results:

|Result|Description|
|----------|----------|
|`AkuratecoGetTransactionStatusResult.success`|success result.|

[Got to TRANS_DETAILS](https://github.com/MontypayApi/MontyPay-ios-sdk/wiki/TRANS_DETAILS)

![](https://user-images.githubusercontent.com/85153851/122539922-cc540c80-d030-11eb-86ba-290bd796d752.png)