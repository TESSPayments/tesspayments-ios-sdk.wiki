<p>This page describes the integration process steps and general API information.</p>
<h2><a id="user-content-1-merchant-registration" class="anchor" aria-hidden="true" href="#1-merchant-registration"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M7.775 3.275a.75.75 0 001.06 1.06l1.25-1.25a2 2 0 112.83 2.83l-2.5 2.5a2 2 0 01-2.83 0 .75.75 0 00-1.06 1.06 3.5 3.5 0 004.95 0l2.5-2.5a3.5 3.5 0 00-4.95-4.95l-1.25 1.25zm-4.69 9.64a2 2 0 010-2.83l2.5-2.5a2 2 0 012.83 0 .75.75 0 001.06-1.06 3.5 3.5 0 00-4.95 0l-2.5 2.5a3.5 3.5 0 004.95 4.95l1.25-1.25a.75.75 0 00-1.06-1.06l-1.25 1.25a2 2 0 01-2.83 0z"></path></svg></a>1. Merchant registration</h2>
<p>Before you get an account to access Payment Platform, you must provide the following data to the Payment Platform administrator.</p>
<table role="table">
<thead>
<tr>
<th>Data</th>
<th>Description</th>
</tr>
</thead>
<tbody>
<tr>
<td>IP List</td>
<td>List of  your IP addresses, from which requests to Payment Platform will be sent Notification</td>
</tr>
<tr>
<td>URL</td>
<td>URL which will be receiving the notifications of the processing results of your request to Payment Platform</td>
</tr>
<tr>
<td>Contact Email</td>
<td>Email address of Responsible Person who will monitor transactions, conduct refunds, etc.</td>
</tr>
</tbody>
</table>
<blockquote>
<p>Note: Notification URL is mandatory if your account supports 3D-Secure. The length of Notification URL should not be more than 255 symbols.</p>
</blockquote>
<p>With all Payment Platform POST requests at Notification URL the Merchant must return the string "OK" if he successfully received data or return "ERROR".</p>
<p>You should get the following information from the administrator to begin working with the Payment Platform.</p>
<table role="table">
<thead>
<tr>
<th>Info</th>
<th>Description</th>
</tr>
</thead>
<tbody>
<tr>
<td>CLIENT_KEY</td>
<td>Unique key to identifying the account in Payment Platform (used as request parameter)</td>
</tr>
<tr>
<td>CLIENT_PASS</td>
<td>Password for Client authentication in Payment Platform (used for calculating hash parameter)</td>
</tr>
<tr>
<td>PAYMENT_URL</td>
<td>URL to request the Payment Platform</td>
</tr>
</tbody>
</table>
<p>What to do with this information? Follow the <a href="https://github.com/TESSPayments/tesspayments-ios-sdk/wiki/Setup">setup guide</a>.</p>
<h2><a id="user-content-2-brief-description-of-the-interaction-with-payment-platform" class="anchor" aria-hidden="true" href="#2-brief-description-of-the-interaction-with-payment-platform"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M7.775 3.275a.75.75 0 001.06 1.06l1.25-1.25a2 2 0 112.83 2.83l-2.5 2.5a2 2 0 01-2.83 0 .75.75 0 00-1.06 1.06 3.5 3.5 0 004.95 0l2.5-2.5a3.5 3.5 0 00-4.95-4.95l-1.25 1.25zm-4.69 9.64a2 2 0 010-2.83l2.5-2.5a2 2 0 012.83 0 .75.75 0 001.06-1.06 3.5 3.5 0 00-4.95 0l-2.5 2.5a3.5 3.5 0 004.95 4.95l1.25-1.25a.75.75 0 00-1.06-1.06l-1.25 1.25a2 2 0 01-2.83 0z"></path></svg></a>2. Brief description of the interaction with Payment Platform</h2>
<ol>
<li>
<p>For the transaction, you must send the server to server HTTPS POST request with fields listed below to Payment Platform URL (PAYMENT_URL). In response Payment Platform will return the JSON (<a href="http://json.org/" rel="nofollow">http://json.org/</a>) encoded string.</p>
</li>
<li>
<p>If your account supports 3D-Secure and credit card supports 3D-Secure, then Payment Platform will return the link to the 3D-Secure Access Control Server to perform 3D-Secure verification. In this case, you need to redirect the cardholder at this link. If there are also some parameters except the link in the result, you will need to redirect the cardholder at this link together with the parameters using the method of data transmitting indicated in the same result.</p>
</li>
<li>
<p>In the case of 3D-Secure after verification on the side of the 3D-Secure server, the owner of a credit card will come back to your site using the link you specify in the sale request, and Payment Platform will return the result of transaction processing to the Notification URL action.</p>
</li>
</ol>
<h2><a id="user-content-3-list-of-possible-actions-in-payment-platform" class="anchor" aria-hidden="true" href="#3-list-of-possible-actions-in-payment-platform"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M7.775 3.275a.75.75 0 001.06 1.06l1.25-1.25a2 2 0 112.83 2.83l-2.5 2.5a2 2 0 01-2.83 0 .75.75 0 00-1.06 1.06 3.5 3.5 0 004.95 0l2.5-2.5a3.5 3.5 0 00-4.95-4.95l-1.25 1.25zm-4.69 9.64a2 2 0 010-2.83l2.5-2.5a2 2 0 012.83 0 .75.75 0 001.06-1.06 3.5 3.5 0 00-4.95 0l-2.5 2.5a3.5 3.5 0 004.95 4.95l1.25-1.25a.75.75 0 00-1.06-1.06l-1.25 1.25a2 2 0 01-2.83 0z"></path></svg></a>3. List of possible actions in Payment Platform</h2>
<p>When you make request to Payment Platform, you need to specify action, that needs to be done. Possible actions are:</p>
<table role="table">
<thead>
<tr>
<th>Action</th>
<th>Description</th>
</tr>
</thead>
<tbody>
<tr>
<td>SALE</td>
<td>Creates SALE or AUTH transaction</td>
</tr>
<tr>
<td>CAPTURE</td>
<td>Creates CAPTURE transaction</td>
</tr>
<tr>
<td>CREDITVOID</td>
<td>Creates REVERSAL or REFUND transaction</td>
</tr>
<tr>
<td>GET_TRANS_STATUS</td>
<td>Gets status of the transaction in Payment Platform</td>
</tr>
<tr>
<td>GET_TRANS_DETAILS</td>
<td>Gets details of the order from Payment platform</td>
</tr>
<tr>
<td>RECURRING_SALE</td>
<td>Creates SALE or AUTH transaction using previously used cardholder data</td>
</tr>
</tbody>
</table>
<h2><a id="user-content-4-list-of-possible-transaction-results-and-statuses" class="anchor" aria-hidden="true" href="#4-list-of-possible-transaction-results-and-statuses"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M7.775 3.275a.75.75 0 001.06 1.06l1.25-1.25a2 2 0 112.83 2.83l-2.5 2.5a2 2 0 01-2.83 0 .75.75 0 00-1.06 1.06 3.5 3.5 0 004.95 0l2.5-2.5a3.5 3.5 0 00-4.95-4.95l-1.25 1.25zm-4.69 9.64a2 2 0 010-2.83l2.5-2.5a2 2 0 012.83 0 .75.75 0 001.06-1.06 3.5 3.5 0 00-4.95 0l-2.5 2.5a3.5 3.5 0 004.95 4.95l1.25-1.25a.75.75 0 00-1.06-1.06l-1.25 1.25a2 2 0 01-2.83 0z"></path></svg></a>4. List of possible transaction results and statuses</h2>
<p>Result – value that system returns on request. Possible results are:</p>
<table role="table">
<thead>
<tr>
<th>Result</th>
<th>Description</th>
</tr>
</thead>
<tbody>
<tr>
<td>SUCCESS</td>
<td>Action was successfully completed in Payment Platform</td>
</tr>
<tr>
<td>DECLINED</td>
<td>Result of unsuccessful action in Payment Platform</td>
</tr>
<tr>
<td>REDIRECT</td>
<td>Additional action required from requester (Redirect to 3ds)</td>
</tr>
<tr>
<td>ACCEPTED</td>
<td>Action was accepted by Payment Platform, but will be completed later</td>
</tr>
<tr>
<td>ERROR</td>
<td>Request has errors and was not validated by Payment Platform</td>
</tr>
</tbody>
</table>
<p>Status – actual status of transaction in Payment Platform. Possible statuses are:</p>
<table role="table">
<thead>
<tr>
<th>Status</th>
<th>Description</th>
</tr>
</thead>
<tbody>
<tr>
<td>3DS</td>
<td>The transaction awaits 3D-Secure validation</td>
</tr>
<tr>
<td>REDIRECT</td>
<td>The transaction is redirected</td>
</tr>
<tr>
<td>PENDING</td>
<td>The transaction awaits CAPTURE</td>
</tr>
<tr>
<td>SETTLED</td>
<td>Successful transaction</td>
</tr>
<tr>
<td>REVERSAL</td>
<td>Transaction for which reversal was made</td>
</tr>
<tr>
<td>REFUND</td>
<td>Transaction for which refund was made</td>
</tr>
<tr>
<td>CHARGEBACK</td>
<td>Transaction for which chargeback was made</td>
</tr>
<tr>
<td>DECLINED</td>
<td>Not successful transaction</td>
</tr>
</tbody>
</table>
<h4><a id="user-content-go-to-setup" class="anchor" aria-hidden="true" href="#go-to-setup"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M7.775 3.275a.75.75 0 001.06 1.06l1.25-1.25a2 2 0 112.83 2.83l-2.5 2.5a2 2 0 01-2.83 0 .75.75 0 00-1.06 1.06 3.5 3.5 0 004.95 0l2.5-2.5a3.5 3.5 0 00-4.95-4.95l-1.25 1.25zm-4.69 9.64a2 2 0 010-2.83l2.5-2.5a2 2 0 012.83 0 .75.75 0 001.06-1.06 3.5 3.5 0 00-4.95 0l-2.5 2.5a3.5 3.5 0 004.95 4.95l1.25-1.25a.75.75 0 00-1.06-1.06l-1.25 1.25a2 2 0 01-2.83 0z"></path></svg></a><a href="https://github.com/TESSPayments/tesspayments-ios-sdk/wiki/Setup">Go to Setup</a></h4>