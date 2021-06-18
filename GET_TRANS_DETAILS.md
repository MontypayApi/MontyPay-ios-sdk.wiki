This page describes MontyPay iOS SDK GET_TRANS_DETAILS Adapter.

# **Overview**

Gets all history of transactions by the order.

![](https://user-images.githubusercontent.com/85153851/122551919-4d65d080-d03e-11eb-8494-b6446c283170.gif)

# **GET_TRANS_DETAILS**

1. The GET_TRANS_DETAILS Adapter operation method based on the cardholder data:

```

/**
 * @param transactionId transaction ID in the Payment Platform. UUID format value.
 * @param payerEmail customer’s email. String up to 256 characters.
 * @param cardNumber the credit card number.
 * @param callback the [AkuratecoGetTransactionDetailsCallback].
 */
func execute(transactionId: String,
             payerEmail: String,
             cardNumber: String,
             callback: @escaping AkuratecoGetTransactionDetailsCallback) -> URLSessionDataTask
```

2. The GET_TRANS_DETAILS Adapter operation method based on the hash data:

```
/**
 * @param transactionId transaction ID in the Payment Platform. UUID format value.
 * @param hash special signature to validate your request to payment platform.
 * @param callback the [AkuratecoGetTransactionDetailsCallback].
 */
func execute(transactionId: String,
             hash: String,
             callback: @escaping AkuratecoGetTransactionDetailsCallback) -> URLSessionDataTask
```

3. The `AkuratecoGetTransactionDetailsCallback` results:

|Result|Description|
|--------|---------|
|`AkuratecoGetTransactionDetailsResult.success`|	success result.|

[Go to RECURRING_SALE](https://github.com/MontypayApi/MontyPay-ios-sdk/wiki/RECURRING_SALE)

![](https://user-images.githubusercontent.com/85153851/122539922-cc540c80-d030-11eb-86ba-290bd796d752.png)