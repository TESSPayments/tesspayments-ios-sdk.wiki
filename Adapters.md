This page describes the TESS Payments iOS SDK adapters.

# Adapters
Adapter maps the raw Payment Platform API Action to the native iOS SDK method.

All of the adapters listed in the AkuratecoAdapterFactory class.

For example, to acquire the SALE adapter, call the following function:

`let factory = AkuratecoAdapterFactory()`

`let saleAdapter = factory.createSale()`

The acquiring of each Adapter will check the AkuratecoSDK initialization status.

The `fatalError("Akurateko SDK is not configured")` will be thrown in case of failed initialization.

This is the list of all possible Akurateco iOS SDK Adapters:

<table role="table">
<thead>
<tr>
<th>Adapter</th>
<th>Description</th>
</tr>
</thead>
<tbody>
<tr>
<td><a href="https://github.com/akurateco/akurateco-ios-sdk/wiki/SALE"><code>AkuratecoSaleAdapter</code></a></td>
<td>Creates SALE or AUTH transaction</td>
</tr>
<tr>
<td><a href="https://github.com/akurateco/akurateco-ios-sdk/wiki/CAPTURE"><code>AkuratecoCaptureAdapter</code></a></td>
<td>Creates CAPTURE transaction</td>
</tr>
<tr>
<td><a href="https://github.com/akurateco/akurateco-ios-sdk/wiki/CREDITVOID"><code>AkuratecoCreditvoidAdapter</code></a></td>
<td>Creates REVERSAL or REFUND transaction</td>
</tr>
<tr>
<td><a href="https://github.com/akurateco/akurateco-ios-sdk/wiki/GET_TRANS_STATUS"><code>AkuratecoGetTransactionStatusAdapter</code></a></td>
<td>Gets status of the transaction in Payment Platform</td>
</tr>
<tr>
<td><a href="https://github.com/akurateco/akurateco-ios-sdk/wiki/GET_TRANS_DETAILS"><code>AkuratecoGetTransactionDetailsAdapter</code></a></td>
<td>Gets details of the order from Payment platform</td>
</tr>
<tr>
<td><a href="https://github.com/akurateco/akurateco-ios-sdk/wiki/RECURRING_SALE"><code>AkuratecoRecurringSaleAdapter</code></a></td>
<td>Creates SALE or AUTH transaction using previously used cardholder data</td>
</tr>
</tbody>
</table>