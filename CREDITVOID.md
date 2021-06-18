This page describes MontyPay iOS SDK CREDITVOID Adapter.

# Overview

CREDITVOID request is used to complete both REFUND and REVERSAL transactions:

* REVERSAL transaction is used to cancel hold from funds on card account, previously authorized by AUTH transaction.

* REFUND transaction is used to return funds to card account, previously submitted by SALE or CAPTURE transactions.

![](https://user-images.githubusercontent.com/85153851/122539398-3ae49a80-d030-11eb-9689-ea9bac2f8e3b.gif)

# CREDITVOID

1. The CREDITVOID Adapter operation method based on the cardholder data:

```
/**
 * @param transactionId transaction ID in the Payment Platform. UUID format value.
 * @param payerEmail customer’s email. String up to 256 characters.
 * @param cardNumber the credit card number.
 * @param amount the amount for capture. Only one partial capture is allowed. Numbers in the form XXXX.XX (without leading zeros).
 * @param callback the [AkuratecoCreditvoidCallback].
 */
func execute(transactionId: String,
             payerEmail: String,
             cardNumber: String,
             amount: Double?,
             callback: @escaping AkuratecoCreditvoidCallback) -> URLSessionDataTask
```

2. The CREDITVOID Adapter operation method based on the hash data:

```
/**
 * @param transactionId transaction ID in the Payment Platform. UUID format value.
 * @param hash special signature to validate your request to payment platform.
 * @param amount the amount for capture. Only one partial capture is allowed. Numbers in the form XXXX.XX (without leading zeros).
 * @param callback the [AkuratecoCreditvoidCallback].
 */
func execute(transactionId: String,
             hash: String,
             amount: Double?,
             callback: @escaping AkuratecoCreditvoidCallback) -> URLSessionDataTask

```
3. The `AkuratecoCreditvoidCallback` results:

|Resut|Description|
|-----------|----------|
|`AkuratecoCreditvoidResult.success`|	success result.|

[Go to GET_TRANS_STATUS](https://github.com/MontypayApi/MontyPay-ios-sdk/wiki/GET_TRANS_STATUS)

![](https://user-images.githubusercontent.com/85153851/122539922-cc540c80-d030-11eb-86ba-290bd796d752.png)