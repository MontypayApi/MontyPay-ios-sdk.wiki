This page describes MontyPay iOS SDK SALE Adapter.

# Overview

Payment Platform supports two main operation type: Single Message System (SMS) and Dual Message System (DMS).

* SMS is represented by SALE transaction. It is used for authorization and capture at a time. This operation is commonly used for immediate payments.

* DMS is represented by AUTH and CAPTURE transactions. AUTH is used for authorization only, without capture. This operation used to hold the funds on card account (for example to check card validity).

SALE request is used to make both SALE and AUTH transactions.

If you want to make AUTH transaction, you need to use parameter auth with value Y.

If you want to send a payment for the specific sub-account (channel), you need to use channel_id, that specified in your Payment Platform account settings.

![](https://user-images.githubusercontent.com/85153851/122555519-10500d00-d043-11eb-8cf2-9ab472f9c63e.gif)

# SALE

1. The SALE Adapter operation method:

```
/**
 * @param termUrl3ds URL to which Customer should be returned after 3D-Secure. String up to 1024 characters.
 * @param auth indicates that transaction must be only authenticated, but not captured (AUTH or SALE).
 * @param callback the [AkuratecoSaleCallback].
 */
func execute(order: AkuratecoSaleOrder,
             card: AkuratecoCard,
             payer: AkuratecoPayer,
             termUrl3ds: String,
             options: AkuratecoSaleOptions? = nil,
             auth: Bool,
             callback: @escaping AkuratecoSaleCallback) -> URLSessionDataTask
```
If your account supports 3D-Secure, transaction result will be sent to your Notification URL.

2. The `AkuratecoSaleCallback` results:

|REsut|Description|
|---------|----------|
|`AkuratecoSaleResult.success`|	success result.|
|`AkuratecoSaleResult.decline`|	result with the decline reason.|
|`AkuratecoSaleResult.recurring`|	result with the recurring parameters.|
|`AkuratecoSaleResult.secure3D`|	result with the redirect parameters.|

[Go to CAPTURE](https://github.com/MontypayApi/MontyPay-ios-sdk/wiki/CAPTURE)

![](https://user-images.githubusercontent.com/85153851/122539922-cc540c80-d030-11eb-86ba-290bd796d752.png)