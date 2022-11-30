<p>This page describes the TESS Payments iOS SDK Error Models.</p>
<h3><a id="user-content-1-akuratecoerror" class="anchor" aria-hidden="true" href="#1-akuratecoerror"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M7.775 3.275a.75.75 0 001.06 1.06l1.25-1.25a2 2 0 112.83 2.83l-2.5 2.5a2 2 0 01-2.83 0 .75.75 0 00-1.06 1.06 3.5 3.5 0 004.95 0l2.5-2.5a3.5 3.5 0 00-4.95-4.95l-1.25 1.25zm-4.69 9.64a2 2 0 010-2.83l2.5-2.5a2 2 0 012.83 0 .75.75 0 001.06-1.06 3.5 3.5 0 00-4.95 0l-2.5 2.5a3.5 3.5 0 004.95 4.95l1.25-1.25a.75.75 0 00-1.06-1.06l-1.25 1.25a2 2 0 01-2.83 0z"></path></svg></a>1. <code>AkuratecoError</code>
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
<td>result</td>
<td>Always <code>AkuratecoResult.error</code>
</td>
</tr>
<tr>
<td>code</td>
<td>Error code</td>
</tr>
<tr>
<td>message</td>
<td>Error message</td>
</tr>
<tr>
<td>exactErrors</td>
<td>List of the <code>AkuratecoExactError</code>
</td>
</tr>
</tbody>
</table>
<h3><a id="user-content-2-error-codes" class="anchor" aria-hidden="true" href="#2-error-codes"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M7.775 3.275a.75.75 0 001.06 1.06l1.25-1.25a2 2 0 112.83 2.83l-2.5 2.5a2 2 0 01-2.83 0 .75.75 0 00-1.06 1.06 3.5 3.5 0 004.95 0l2.5-2.5a3.5 3.5 0 00-4.95-4.95l-1.25 1.25zm-4.69 9.64a2 2 0 010-2.83l2.5-2.5a2 2 0 012.83 0 .75.75 0 001.06-1.06 3.5 3.5 0 00-4.95 0l-2.5 2.5a3.5 3.5 0 004.95 4.95l1.25-1.25a.75.75 0 00-1.06-1.06l-1.25 1.25a2 2 0 01-2.83 0z"></path></svg></a>2. Error Codes</h3>
<table role="table">
<thead>
<tr>
<th>Code</th>
<th>Description</th>
</tr>
</thead>
<tbody>
<tr>
<td>204002</td>
<td>Enabled merchant mappings or MIDs not found.</td>
</tr>
<tr>
<td>204003</td>
<td>Payment type not supported.</td>
</tr>
<tr>
<td>204004</td>
<td>Payment method not supported.</td>
</tr>
<tr>
<td>204005</td>
<td>Payment action not supported.</td>
</tr>
<tr>
<td>204006</td>
<td>Payment system/brand not supported.</td>
</tr>
<tr>
<td>204007</td>
<td>Day MID limit is not set or exceeded.</td>
</tr>
<tr>
<td>204008</td>
<td>Day Merchant mapping limit is not set or exceeded.</td>
</tr>
<tr>
<td>204009</td>
<td>Payment type not found.</td>
</tr>
<tr>
<td>204010</td>
<td>Payment method not found.</td>
</tr>
<tr>
<td>204011</td>
<td>Payment system/brand not found.</td>
</tr>
<tr>
<td>204012</td>
<td>Payment currency not found.</td>
</tr>
<tr>
<td>204013</td>
<td>Payment action not found.</td>
</tr>
<tr>
<td>204014</td>
<td>Month MID limit is exceeded.</td>
</tr>
<tr>
<td>204015</td>
<td>Week Merchant mapping limit is exceeded.</td>
</tr>
<tr>
<td>208001</td>
<td>Payment not found.</td>
</tr>
<tr>
<td>208002</td>
<td>Not acceptable to request the 3ds for payment not in 3ds status.</td>
</tr>
<tr>
<td>208003</td>
<td>Not acceptable to request the capture for payment not in pending status.</td>
</tr>
<tr>
<td>208004</td>
<td>Not acceptable to request the capture for amount bigger than auth amount.</td>
</tr>
<tr>
<td>208005</td>
<td>Not acceptable to request the refund for payment not in settled or pending status.</td>
</tr>
<tr>
<td>208006</td>
<td>Not acceptable to request the refund for amount bigger than payment amount.</td>
</tr>
<tr>
<td>208008</td>
<td>Not acceptable to request the reversal for amount bigger than payment amount.</td>
</tr>
<tr>
<td>208009</td>
<td>Not acceptable to request the reversal for partial amount.</td>
</tr>
<tr>
<td>208010</td>
<td>Not acceptable to request the chargeback for amount bigger than payments amount.</td>
</tr>
<tr>
<td>400</td>
<td>Duplicate request.</td>
</tr>
<tr>
<td>400</td>
<td>Previous payment not completed.</td>
</tr>
</tbody>
</table>
<h3><a id="user-content-3-sample-response" class="anchor" aria-hidden="true" href="#3-sample-response"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M7.775 3.275a.75.75 0 001.06 1.06l1.25-1.25a2 2 0 112.83 2.83l-2.5 2.5a2 2 0 01-2.83 0 .75.75 0 00-1.06 1.06 3.5 3.5 0 004.95 0l2.5-2.5a3.5 3.5 0 00-4.95-4.95l-1.25 1.25zm-4.69 9.64a2 2 0 010-2.83l2.5-2.5a2 2 0 012.83 0 .75.75 0 001.06-1.06 3.5 3.5 0 00-4.95 0l-2.5 2.5a3.5 3.5 0 004.95 4.95l1.25-1.25a.75.75 0 00-1.06-1.06l-1.25 1.25a2 2 0 01-2.83 0z"></path></svg></a>3. Sample response</h3>
<div class="highlight highlight-source-json notranslate position-relative overflow-auto"><pre>{
    <span class="pl-ent">"result"</span>: <span class="pl-s"><span class="pl-pds">"</span>ERROR<span class="pl-pds">"</span></span>,
    <span class="pl-ent">"error_code"</span>: <span class="pl-c1">100000</span>,
    <span class="pl-ent">"error_message"</span>: <span class="pl-s"><span class="pl-pds">"</span>Request data is invalid.<span class="pl-pds">"</span></span>,
    <span class="pl-ent">"errors"</span>: [
    {
        <span class="pl-ent">"error_code"</span>: <span class="pl-c1">100000</span>,
        <span class="pl-ent">"error_message"</span>: <span class="pl-s"><span class="pl-pds">"</span>card_number: This value should not be blank.<span class="pl-pds">"</span></span>
    },
    {
        <span class="pl-ent">"error_code"</span>: <span class="pl-c1">100000</span>,
        <span class="pl-ent">"error_message"</span>: <span class="pl-s"><span class="pl-pds">"</span>card_exp_month: This value should not be blank.<span class="pl-pds">"</span></span>
    },
    {
        <span class="pl-ent">"error_code"</span>: <span class="pl-c1">100000</span>,
        <span class="pl-ent">"error_message"</span>: <span class="pl-s"><span class="pl-pds">"</span>card_exp_year: This value should not be blank.<span class="pl-pds">"</span></span>
    },
    {
        <span class="pl-ent">"error_code"</span>: <span class="pl-c1">100000</span>,
        <span class="pl-ent">"error_message"</span>: <span class="pl-s"><span class="pl-pds">"</span>card_cvv2: This value should not be blank.<span class="pl-pds">"</span></span>
    },
    {
        <span class="pl-ent">"error_code"</span>: <span class="pl-c1">100000</span>,
        <span class="pl-ent">"error_message"</span>: <span class="pl-s"><span class="pl-pds">"</span>order_id: This value should not be blank.<span class="pl-pds">"</span></span>
    },
    {
        <span class="pl-ent">"error_code"</span>: <span class="pl-c1">100000</span>,
        <span class="pl-ent">"error_message"</span>: <span class="pl-s"><span class="pl-pds">"</span>order_amount: This value should not be blank.<span class="pl-pds">"</span></span>
    },
    {
        <span class="pl-ent">"error_code"</span>: <span class="pl-c1">100000</span>,
        <span class="pl-ent">"error_message"</span>: <span class="pl-s"><span class="pl-pds">"</span>order_amount: This value should be greater than 0.<span class="pl-pds">"</span></span>
    },
    {
        <span class="pl-ent">"error_code"</span>: <span class="pl-c1">100000</span>,
        <span class="pl-ent">"error_message"</span>: <span class="pl-s"><span class="pl-pds">"</span>order_currency: This value should not be blank.<span class="pl-pds">"</span></span>
    },
    {
        <span class="pl-ent">"error_code"</span>: <span class="pl-c1">100000</span>,
        <span class="pl-ent">"error_message"</span>: <span class="pl-s"><span class="pl-pds">"</span>order_description: This value should not be blank.<span class="pl-pds">"</span></span>
    },
    {
        <span class="pl-ent">"error_code"</span>: <span class="pl-c1">100000</span>,
        <span class="pl-ent">"error_message"</span>: <span class="pl-s"><span class="pl-pds">"</span>payer_first_name: This value should not be blank.<span class="pl-pds">"</span></span>
    },
    {
        <span class="pl-ent">"error_code"</span>: <span class="pl-c1">100000</span>,
        <span class="pl-ent">"error_message"</span>: <span class="pl-s"><span class="pl-pds">"</span>payer_last_name: This value should not be blank.<span class="pl-pds">"</span></span>
    },
    {
        <span class="pl-ent">"error_code"</span>: <span class="pl-c1">100000</span>,
        <span class="pl-ent">"error_message"</span>: <span class="pl-s"><span class="pl-pds">"</span>payer_address: This value should not be blank.<span class="pl-pds">"</span></span>
    },
    {
        <span class="pl-ent">"error_code"</span>: <span class="pl-c1">100000</span>,
        <span class="pl-ent">"error_message"</span>: <span class="pl-s"><span class="pl-pds">"</span>payer_country: This value should not be blank.<span class="pl-pds">"</span></span>
    },
    {
        <span class="pl-ent">"error_code"</span>: <span class="pl-c1">100000</span>,
        <span class="pl-ent">"error_message"</span>: <span class="pl-s"><span class="pl-pds">"</span>payer_city: This value should not be blank.<span class="pl-pds">"</span></span>
    },
    {
        <span class="pl-ent">"error_code"</span>: <span class="pl-c1">100000</span>,
        <span class="pl-ent">"error_message"</span>: <span class="pl-s"><span class="pl-pds">"</span>payer_zip: This value should not be blank.<span class="pl-pds">"</span></span>
    },
    {
        <span class="pl-ent">"error_code"</span>: <span class="pl-c1">100000</span>,
        <span class="pl-ent">"error_message"</span>: <span class="pl-s"><span class="pl-pds">"</span>payer_email: This value should not be blank.<span class="pl-pds">"</span></span>
    },
    {
        <span class="pl-ent">"error_code"</span>: <span class="pl-c1">100000</span>,
        <span class="pl-ent">"error_message"</span>: <span class="pl-s"><span class="pl-pds">"</span>payer_phone: This value should not be blank.<span class="pl-pds">"</span></span>
    },
    {
        <span class="pl-ent">"error_code"</span>: <span class="pl-c1">100000</span>,
        <span class="pl-ent">"error_message"</span>: <span class="pl-s"><span class="pl-pds">"</span>payer_ip: This value should not be blank.<span class="pl-pds">"</span></span>
    },
    {
        <span class="pl-ent">"error_code"</span>: <span class="pl-c1">100000</span>,
        <span class="pl-ent">"error_message"</span>: <span class="pl-s"><span class="pl-pds">"</span>term_url3ds: This value should not be blank.<span class="pl-pds">"</span></span>
    }
    ]
}</pre><div class="zeroclipboard-container position-absolute right-0 top-0">
    <clipboard-copy aria-label="Copy" class="ClipboardButton btn js-clipboard-copy m-2 p-0 tooltipped-no-delay" data-copy-feedback="Copied!" data-tooltip-direction="w" value="{
    &quot;result&quot;: &quot;ERROR&quot;,
    &quot;error_code&quot;: 100000,
    &quot;error_message&quot;: &quot;Request data is invalid.&quot;,
    &quot;errors&quot;: [
    {
        &quot;error_code&quot;: 100000,
        &quot;error_message&quot;: &quot;card_number: This value should not be blank.&quot;
    },
    {
        &quot;error_code&quot;: 100000,
        &quot;error_message&quot;: &quot;card_exp_month: This value should not be blank.&quot;
    },
    {
        &quot;error_code&quot;: 100000,
        &quot;error_message&quot;: &quot;card_exp_year: This value should not be blank.&quot;
    },
    {
        &quot;error_code&quot;: 100000,
        &quot;error_message&quot;: &quot;card_cvv2: This value should not be blank.&quot;
    },
    {
        &quot;error_code&quot;: 100000,
        &quot;error_message&quot;: &quot;order_id: This value should not be blank.&quot;
    },
    {
        &quot;error_code&quot;: 100000,
        &quot;error_message&quot;: &quot;order_amount: This value should not be blank.&quot;
    },
    {
        &quot;error_code&quot;: 100000,
        &quot;error_message&quot;: &quot;order_amount: This value should be greater than 0.&quot;
    },
    {
        &quot;error_code&quot;: 100000,
        &quot;error_message&quot;: &quot;order_currency: This value should not be blank.&quot;
    },
    {
        &quot;error_code&quot;: 100000,
        &quot;error_message&quot;: &quot;order_description: This value should not be blank.&quot;
    },
    {
        &quot;error_code&quot;: 100000,
        &quot;error_message&quot;: &quot;payer_first_name: This value should not be blank.&quot;
    },
    {
        &quot;error_code&quot;: 100000,
        &quot;error_message&quot;: &quot;payer_last_name: This value should not be blank.&quot;
    },
    {
        &quot;error_code&quot;: 100000,
        &quot;error_message&quot;: &quot;payer_address: This value should not be blank.&quot;
    },
    {
        &quot;error_code&quot;: 100000,
        &quot;error_message&quot;: &quot;payer_country: This value should not be blank.&quot;
    },
    {
        &quot;error_code&quot;: 100000,
        &quot;error_message&quot;: &quot;payer_city: This value should not be blank.&quot;
    },
    {
        &quot;error_code&quot;: 100000,
        &quot;error_message&quot;: &quot;payer_zip: This value should not be blank.&quot;
    },
    {
        &quot;error_code&quot;: 100000,
        &quot;error_message&quot;: &quot;payer_email: This value should not be blank.&quot;
    },
    {
        &quot;error_code&quot;: 100000,
        &quot;error_message&quot;: &quot;payer_phone: This value should not be blank.&quot;
    },
    {
        &quot;error_code&quot;: 100000,
        &quot;error_message&quot;: &quot;payer_ip: This value should not be blank.&quot;
    },
    {
        &quot;error_code&quot;: 100000,
        &quot;error_message&quot;: &quot;term_url3ds: This value should not be blank.&quot;
    }
    ]
}" tabindex="0" role="button">
      <svg aria-hidden="true" height="16" viewBox="0 0 16 16" version="1.1" width="16" data-view-component="true" class="octicon octicon-copy js-clipboard-copy-icon m-2">
    <path fill-rule="evenodd" d="M0 6.75C0 5.784.784 5 1.75 5h1.5a.75.75 0 010 1.5h-1.5a.25.25 0 00-.25.25v7.5c0 .138.112.25.25.25h7.5a.25.25 0 00.25-.25v-1.5a.75.75 0 011.5 0v1.5A1.75 1.75 0 019.25 16h-7.5A1.75 1.75 0 010 14.25v-7.5z"></path><path fill-rule="evenodd" d="M5 1.75C5 .784 5.784 0 6.75 0h7.5C15.216 0 16 .784 16 1.75v7.5A1.75 1.75 0 0114.25 11h-7.5A1.75 1.75 0 015 9.25v-7.5zm1.75-.25a.25.25 0 00-.25.25v7.5c0 .138.112.25.25.25h7.5a.25.25 0 00.25-.25v-7.5a.25.25 0 00-.25-.25h-7.5z"></path>
</svg>
      <svg aria-hidden="true" height="16" viewBox="0 0 16 16" version="1.1" width="16" data-view-component="true" class="octicon octicon-check js-clipboard-check-icon color-fg-success d-none m-2">
    <path fill-rule="evenodd" d="M13.78 4.22a.75.75 0 010 1.06l-7.25 7.25a.75.75 0 01-1.06 0L2.22 9.28a.75.75 0 011.06-1.06L6 10.94l6.72-6.72a.75.75 0 011.06 0z"></path>
</svg>
    </clipboard-copy>
  </div></div>
<h4><a id="user-content-go-to-testing" class="anchor" aria-hidden="true" href="#go-to-testing"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M7.775 3.275a.75.75 0 001.06 1.06l1.25-1.25a2 2 0 112.83 2.83l-2.5 2.5a2 2 0 01-2.83 0 .75.75 0 00-1.06 1.06 3.5 3.5 0 004.95 0l2.5-2.5a3.5 3.5 0 00-4.95-4.95l-1.25 1.25zm-4.69 9.64a2 2 0 010-2.83l2.5-2.5a2 2 0 012.83 0 .75.75 0 001.06-1.06 3.5 3.5 0 00-4.95 0l-2.5 2.5a3.5 3.5 0 004.95 4.95l1.25-1.25a.75.75 0 00-1.06-1.06l-1.25 1.25a2 2 0 01-2.83 0z"></path></svg></a><a href="https://github.com/TESSPayments/tesspayments-ios-sdk/wiki/Testing">Go to Testing</a></h4>