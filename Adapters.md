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

<h4><a id="user-content-go-to-models" class="anchor" aria-hidden="true" href="#go-to-models"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M7.775 3.275a.75.75 0 001.06 1.06l1.25-1.25a2 2 0 112.83 2.83l-2.5 2.5a2 2 0 01-2.83 0 .75.75 0 00-1.06 1.06 3.5 3.5 0 004.95 0l2.5-2.5a3.5 3.5 0 00-4.95-4.95l-1.25 1.25zm-4.69 9.64a2 2 0 010-2.83l2.5-2.5a2 2 0 012.83 0 .75.75 0 001.06-1.06 3.5 3.5 0 00-4.95 0l-2.5 2.5a3.5 3.5 0 004.95 4.95l1.25-1.25a.75.75 0 00-1.06-1.06l-1.25 1.25a2 2 0 01-2.83 0z"></path></svg></a><a href="https://github.com/TESSPayments/tesspayments-ios-sdk/wiki/Models">Go to Models</a></h4>