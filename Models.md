<p>This page describes the TESS Payments iOS SDK Models.</p>
<h2><a id="user-content-response" class="anchor" aria-hidden="true" href="#response"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M7.775 3.275a.75.75 0 001.06 1.06l1.25-1.25a2 2 0 112.83 2.83l-2.5 2.5a2 2 0 01-2.83 0 .75.75 0 00-1.06 1.06 3.5 3.5 0 004.95 0l2.5-2.5a3.5 3.5 0 00-4.95-4.95l-1.25 1.25zm-4.69 9.64a2 2 0 010-2.83l2.5-2.5a2 2 0 012.83 0 .75.75 0 001.06-1.06 3.5 3.5 0 00-4.95 0l-2.5 2.5a3.5 3.5 0 004.95 4.95l1.25-1.25a.75.75 0 00-1.06-1.06l-1.25 1.25a2 2 0 01-2.83 0z"></path></svg></a>Response</h2>
<h3><a id="user-content-1-akuratecoresponse" class="anchor" aria-hidden="true" href="#1-akuratecoresponse"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M7.775 3.275a.75.75 0 001.06 1.06l1.25-1.25a2 2 0 112.83 2.83l-2.5 2.5a2 2 0 01-2.83 0 .75.75 0 00-1.06 1.06 3.5 3.5 0 004.95 0l2.5-2.5a3.5 3.5 0 00-4.95-4.95l-1.25 1.25zm-4.69 9.64a2 2 0 010-2.83l2.5-2.5a2 2 0 012.83 0 .75.75 0 001.06-1.06 3.5 3.5 0 00-4.95 0l-2.5 2.5a3.5 3.5 0 004.95 4.95l1.25-1.25a.75.75 0 00-1.06-1.06l-1.25 1.25a2 2 0 01-2.83 0z"></path></svg></a>1. <code>AkuratecoResponse</code>
</h3>
<table role="table">
<thead>
<tr>
<th>Case</th>
<th>Description</th>
</tr>
</thead>
<tbody>
<tr>
<td>result</td>
<td>The custom success result callback.</td>
</tr>
<tr>
<td>error</td>
<td>The custom error result callback.</td>
</tr>
<tr>
<td>failure</td>
<td>The unhandled exception callback.</td>
</tr>
</tbody>
</table>
<h3><a id="user-content-2-akuratecoresult" class="anchor" aria-hidden="true" href="#2-akuratecoresult"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M7.775 3.275a.75.75 0 001.06 1.06l1.25-1.25a2 2 0 112.83 2.83l-2.5 2.5a2 2 0 01-2.83 0 .75.75 0 00-1.06 1.06 3.5 3.5 0 004.95 0l2.5-2.5a3.5 3.5 0 00-4.95-4.95l-1.25 1.25zm-4.69 9.64a2 2 0 010-2.83l2.5-2.5a2 2 0 012.83 0 .75.75 0 001.06-1.06 3.5 3.5 0 00-4.95 0l-2.5 2.5a3.5 3.5 0 004.95 4.95l1.25-1.25a.75.75 0 00-1.06-1.06l-1.25 1.25a2 2 0 01-2.83 0z"></path></svg></a>2. <code>AkuratecoResult</code>
</h3>
<p>Basically, it is a <code>enum</code> with the different types of a result model inside.</p>
<h3><a id="user-content-3-akuratecoerror" class="anchor" aria-hidden="true" href="#3-akuratecoerror"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M7.775 3.275a.75.75 0 001.06 1.06l1.25-1.25a2 2 0 112.83 2.83l-2.5 2.5a2 2 0 01-2.83 0 .75.75 0 00-1.06 1.06 3.5 3.5 0 004.95 0l2.5-2.5a3.5 3.5 0 00-4.95-4.95l-1.25 1.25zm-4.69 9.64a2 2 0 010-2.83l2.5-2.5a2 2 0 012.83 0 .75.75 0 001.06-1.06 3.5 3.5 0 00-4.95 0l-2.5 2.5a3.5 3.5 0 004.95 4.95l1.25-1.25a.75.75 0 00-1.06-1.06l-1.25 1.25a2 2 0 01-2.83 0z"></path></svg></a>3. <code>AkuratecoError</code>
</h3>
<p>The payment error data model. <a href="https://github.com/TESSPayments/tesspayments-ios-sdk/wiki/Errors">Read more about errors</a>.</p>
<h2><a id="user-content-request" class="anchor" aria-hidden="true" href="#request"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M7.775 3.275a.75.75 0 001.06 1.06l1.25-1.25a2 2 0 112.83 2.83l-2.5 2.5a2 2 0 01-2.83 0 .75.75 0 00-1.06 1.06 3.5 3.5 0 004.95 0l2.5-2.5a3.5 3.5 0 00-4.95-4.95l-1.25 1.25zm-4.69 9.64a2 2 0 010-2.83l2.5-2.5a2 2 0 012.83 0 .75.75 0 001.06-1.06 3.5 3.5 0 00-4.95 0l-2.5 2.5a3.5 3.5 0 004.95 4.95l1.25-1.25a.75.75 0 00-1.06-1.06l-1.25 1.25a2 2 0 01-2.83 0z"></path></svg></a>Request</h2>
<h3><a id="user-content-1-akuratecocard" class="anchor" aria-hidden="true" href="#1-akuratecocard"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M7.775 3.275a.75.75 0 001.06 1.06l1.25-1.25a2 2 0 112.83 2.83l-2.5 2.5a2 2 0 01-2.83 0 .75.75 0 00-1.06 1.06 3.5 3.5 0 004.95 0l2.5-2.5a3.5 3.5 0 00-4.95-4.95l-1.25 1.25zm-4.69 9.64a2 2 0 010-2.83l2.5-2.5a2 2 0 012.83 0 .75.75 0 001.06-1.06 3.5 3.5 0 00-4.95 0l-2.5 2.5a3.5 3.5 0 004.95 4.95l1.25-1.25a.75.75 0 00-1.06-1.06l-1.25 1.25a2 2 0 01-2.83 0z"></path></svg></a>1. <code>AkuratecoCard</code>
</h3>
<table role="table">
<thead>
<tr>
<th>Field</th>
<th>Description</th>
</tr>
</thead>
<tbody>
<tr>
<td>number</td>
<td>The credit card number.</td>
</tr>
<tr>
<td>expireMonth</td>
<td>The month of expiry of the credit card. Month in form XX.</td>
</tr>
<tr>
<td>expireYear</td>
<td>The year of the expiry of the credit card. Year in the form XXXX.</td>
</tr>
<tr>
<td>cvv</td>
<td>The CVV/CVC2 credit card verification code. 3-4 symbols.</td>
</tr>
</tbody>
</table>
<p>Before the request, a card will be automatically validated and formatted.</p>
<p>To use the testing environment, please use <a href="https://github.com/TESSPayments/tesspayments-ios-sdk/wiki/Testing">test cards</a>.</p>
<h3><a id="user-content-2-akuratecorecurringoptions" class="anchor" aria-hidden="true" href="#2-akuratecorecurringoptions"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M7.775 3.275a.75.75 0 001.06 1.06l1.25-1.25a2 2 0 112.83 2.83l-2.5 2.5a2 2 0 01-2.83 0 .75.75 0 00-1.06 1.06 3.5 3.5 0 004.95 0l2.5-2.5a3.5 3.5 0 00-4.95-4.95l-1.25 1.25zm-4.69 9.64a2 2 0 010-2.83l2.5-2.5a2 2 0 012.83 0 .75.75 0 001.06-1.06 3.5 3.5 0 00-4.95 0l-2.5 2.5a3.5 3.5 0 004.95 4.95l1.25-1.25a.75.75 0 00-1.06-1.06l-1.25 1.25a2 2 0 01-2.83 0z"></path></svg></a>2. <code>AkuratecoRecurringOptions</code>
</h3>
<table role="table">
<thead>
<tr>
<th>Field</th>
<th>Description</th>
</tr>
</thead>
<tbody>
<tr>
<td>firstTransactionId</td>
<td>Transaction ID of the primary transaction in the Payment Platform. UUID format value.</td>
</tr>
<tr>
<td>token</td>
<td>Value obtained during the primary transaction. UUID format value.</td>
</tr>
</tbody>
</table>
<h3><a id="user-content-3-akuratecosaleoptions" class="anchor" aria-hidden="true" href="#3-akuratecosaleoptions"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M7.775 3.275a.75.75 0 001.06 1.06l1.25-1.25a2 2 0 112.83 2.83l-2.5 2.5a2 2 0 01-2.83 0 .75.75 0 00-1.06 1.06 3.5 3.5 0 004.95 0l2.5-2.5a3.5 3.5 0 00-4.95-4.95l-1.25 1.25zm-4.69 9.64a2 2 0 010-2.83l2.5-2.5a2 2 0 012.83 0 .75.75 0 001.06-1.06 3.5 3.5 0 00-4.95 0l-2.5 2.5a3.5 3.5 0 004.95 4.95l1.25-1.25a.75.75 0 00-1.06-1.06l-1.25 1.25a2 2 0 01-2.83 0z"></path></svg></a>3. <code>AkuratecoSaleOptions</code>
</h3>
<table role="table">
<thead>
<tr>
<th>Field</th>
<th>Description</th>
</tr>
</thead>
<tbody>
<tr>
<td>channelId</td>
<td>Payment channel (Sub-account). String up to 16 characters.</td>
</tr>
<tr>
<td>recurringInit</td>
<td>Initialization of the transaction with possible following recurring.</td>
</tr>
</tbody>
</table>
<h3><a id="user-content-4-akuratecoorder" class="anchor" aria-hidden="true" href="#4-akuratecoorder"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M7.775 3.275a.75.75 0 001.06 1.06l1.25-1.25a2 2 0 112.83 2.83l-2.5 2.5a2 2 0 01-2.83 0 .75.75 0 00-1.06 1.06 3.5 3.5 0 004.95 0l2.5-2.5a3.5 3.5 0 00-4.95-4.95l-1.25 1.25zm-4.69 9.64a2 2 0 010-2.83l2.5-2.5a2 2 0 012.83 0 .75.75 0 001.06-1.06 3.5 3.5 0 00-4.95 0l-2.5 2.5a3.5 3.5 0 004.95 4.95l1.25-1.25a.75.75 0 00-1.06-1.06l-1.25 1.25a2 2 0 01-2.83 0z"></path></svg></a>4. <code>AkuratecoOrder</code>
</h3>
<table role="table">
<thead>
<tr>
<th>Field</th>
<th>Description</th>
</tr>
</thead>
<tbody>
<tr>
<td>id</td>
<td>Transaction ID in the Merchants system. String up to 255 characters.</td>
</tr>
<tr>
<td>amount</td>
<td>The amount of the transaction. Numbers in the form XXXX.XX (without leading zeros).</td>
</tr>
<tr>
<td>description</td>
<td>Description of the transaction (product name). String up to 1024 characters.</td>
</tr>
<tr>
<td>currency</td>
<td>The currency. 3-letter code.</td>
</tr>
</tbody>
</table>
<h3><a id="user-content-5-akuratecopayer" class="anchor" aria-hidden="true" href="#5-akuratecopayer"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M7.775 3.275a.75.75 0 001.06 1.06l1.25-1.25a2 2 0 112.83 2.83l-2.5 2.5a2 2 0 01-2.83 0 .75.75 0 00-1.06 1.06 3.5 3.5 0 004.95 0l2.5-2.5a3.5 3.5 0 00-4.95-4.95l-1.25 1.25zm-4.69 9.64a2 2 0 010-2.83l2.5-2.5a2 2 0 012.83 0 .75.75 0 001.06-1.06 3.5 3.5 0 00-4.95 0l-2.5 2.5a3.5 3.5 0 004.95 4.95l1.25-1.25a.75.75 0 00-1.06-1.06l-1.25 1.25a2 2 0 01-2.83 0z"></path></svg></a>5. <code>AkuratecoPayer</code>
</h3>
<table role="table">
<thead>
<tr>
<th>Field</th>
<th>Description</th>
</tr>
</thead>
<tbody>
<tr>
<td>firstName</td>
<td>Customer’s name. String up to 32 characters.</td>
</tr>
<tr>
<td>lastName</td>
<td>Customer’s surname. String up to 32 characters.</td>
</tr>
<tr>
<td>address</td>
<td>Customer’s address. String up to 255 characters.</td>
</tr>
<tr>
<td>country</td>
<td>Customer’s country. 2-letter code.</td>
</tr>
<tr>
<td>city</td>
<td>Customer’s city. String up to 32 characters.</td>
</tr>
<tr>
<td>zip</td>
<td>ZIP-code of the Customer. String up to 32 characters.</td>
</tr>
<tr>
<td>email</td>
<td>Customer’s email. String up to 256 characters.</td>
</tr>
<tr>
<td>phone</td>
<td>Customer’s phone. String up to 32 characters.</td>
</tr>
<tr>
<td>ip</td>
<td>IP-address of the Customer. XXX.XXX.XXX.XXX.</td>
</tr>
<tr>
<td>options</td>
<td>The optional <code>AkuratecoPayerOptions</code>.</td>
</tr>
</tbody>
</table>
<h3><a id="user-content-6-akuratecopayeroptions" class="anchor" aria-hidden="true" href="#6-akuratecopayeroptions"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M7.775 3.275a.75.75 0 001.06 1.06l1.25-1.25a2 2 0 112.83 2.83l-2.5 2.5a2 2 0 01-2.83 0 .75.75 0 00-1.06 1.06 3.5 3.5 0 004.95 0l2.5-2.5a3.5 3.5 0 00-4.95-4.95l-1.25 1.25zm-4.69 9.64a2 2 0 010-2.83l2.5-2.5a2 2 0 012.83 0 .75.75 0 001.06-1.06 3.5 3.5 0 00-4.95 0l-2.5 2.5a3.5 3.5 0 004.95 4.95l1.25-1.25a.75.75 0 00-1.06-1.06l-1.25 1.25a2 2 0 01-2.83 0z"></path></svg></a>6. <code>AkuratecoPayerOptions</code>
</h3>
<table role="table">
<thead>
<tr>
<th>Field</th>
<th>Description</th>
</tr>
</thead>
<tbody>
<tr>
<td>middleName</td>
<td>Customer’s middle name. String up to 32 characters.</td>
</tr>
<tr>
<td>birthdate</td>
<td>Customer’s birthday. Format: yyyy-MM-dd, e.g. 1970-02-17.</td>
</tr>
<tr>
<td>address2</td>
<td>The adjoining road or locality of the сustomer’s address. String up to 255 characters.</td>
</tr>
<tr>
<td>state</td>
<td>Customer’s state. String up to 32 characters.</td>
</tr>
</tbody>
</table>
<h3><a id="user-content-7-hash" class="anchor" aria-hidden="true" href="#7-hash"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M7.775 3.275a.75.75 0 001.06 1.06l1.25-1.25a2 2 0 112.83 2.83l-2.5 2.5a2 2 0 01-2.83 0 .75.75 0 00-1.06 1.06 3.5 3.5 0 004.95 0l2.5-2.5a3.5 3.5 0 00-4.95-4.95l-1.25 1.25zm-4.69 9.64a2 2 0 010-2.83l2.5-2.5a2 2 0 012.83 0 .75.75 0 001.06-1.06 3.5 3.5 0 00-4.95 0l-2.5 2.5a3.5 3.5 0 004.95 4.95l1.25-1.25a.75.75 0 00-1.06-1.06l-1.25 1.25a2 2 0 01-2.83 0z"></path></svg></a>7. Hash</h3>
<p>Hash is signature rule used either to validate your requests to payment platform or to validate callback from payment platform to your system. It must be md5 encoded string calculated by rules below:</p>
<ul>
<li><code>md5(strtoupper(strrev(email).CLIENT_PASS.strrev(substr(card_number,0,6).substr(card_number,-4))))</code></li>
<li><code>md5(strtoupper(strrev(email).CLIENT_PASS.trans_id.strrev(substr(card_number,0,6).substr(card_number,-4))))</code></li>
</ul>
<h4><a id="user-content-go-to-errors" class="anchor" aria-hidden="true" href="#go-to-errors"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M7.775 3.275a.75.75 0 001.06 1.06l1.25-1.25a2 2 0 112.83 2.83l-2.5 2.5a2 2 0 01-2.83 0 .75.75 0 00-1.06 1.06 3.5 3.5 0 004.95 0l2.5-2.5a3.5 3.5 0 00-4.95-4.95l-1.25 1.25zm-4.69 9.64a2 2 0 010-2.83l2.5-2.5a2 2 0 012.83 0 .75.75 0 001.06-1.06 3.5 3.5 0 00-4.95 0l-2.5 2.5a3.5 3.5 0 004.95 4.95l1.25-1.25a.75.75 0 00-1.06-1.06l-1.25 1.25a2 2 0 01-2.83 0z"></path></svg></a><a href="https://github.com/TESSPayments/tesspayments-ios-sdk/wiki/Errors">Go to Errors</a></h4>