This page describes MontyPay iOS SDK adapters.

# Adapters

Adapter maps the raw Payment Platform API Action to the native iOS SDK method.

All of the adapters listed in the AkuratecoAdapterFactory class.

For example, to acquire the SALE adapter, call the following function:

```
let factory = AkuratecoAdapterFactory()

let saleAdapter = factory.createSale()

```
he acquiring of each Adapter will check the MontyPaySDK initialization status.

The `fatalError("MontyPay SDK is not configured")` will be thrown in case of failed initialization.

This is the list of all possible MontyPay iOS SDK Adapters:

|Adapter|Description|
|----------|-----------|
|[AkuratecoSaleAdapter](https://github.com/MontypayApi/MontyPay-android-sdk/wiki/SALE)|	Creates SALE or AUTH transaction|
|[AkuratecoCaptureAdapter](https://github.com/MontypayApi/MontyPay-android-sdk/wiki/CAPTURE)|	Creates CAPTURE transaction|
|[AkuratecoCreditvoidAdapter](https://github.com/MontypayApi/MontyPay-android-sdk/wiki/CREDITVOID)|	Creates REVERSAL or REFUND transaction
|[AkuratecoGetTransactionStatusAdapter](https://github.com/MontypayApi/MontyPay-ios-sdk/wiki/GET_TRANS_STATUS)|	Gets status of the transaction in Payment Platform|
|[AkuratecoGetTransactionDetailsAdapter](https://github.com/MontypayApi/MontyPay-ios-sdk/wiki/GET_TRANS_DETAILS)|	Gets details of the order from Payment platform|
|[AkuratecoRecurringSaleAdapter](https://github.com/MontypayApi/MontyPay-ios-sdk/wiki/RECURRING_SALE)|	Creates SALE or AUTH transaction using previously used cardholder data|

[Go to Models](https://github.com/MontypayApi/MontyPay-ios-sdk/wiki/Models)

![](https://user-images.githubusercontent.com/85153851/122538050-daa12900-d02e-11eb-8fde-1ac24cb05521.png)
