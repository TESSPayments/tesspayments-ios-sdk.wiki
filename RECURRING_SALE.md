<p>This page describes the TESS Payments iOS SDK RECURRING_SALE Adapter.</p>
<h2><a id="user-content-overview" class="anchor" aria-hidden="true" href="#overview"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M7.775 3.275a.75.75 0 001.06 1.06l1.25-1.25a2 2 0 112.83 2.83l-2.5 2.5a2 2 0 01-2.83 0 .75.75 0 00-1.06 1.06 3.5 3.5 0 004.95 0l2.5-2.5a3.5 3.5 0 00-4.95-4.95l-1.25 1.25zm-4.69 9.64a2 2 0 010-2.83l2.5-2.5a2 2 0 012.83 0 .75.75 0 001.06-1.06 3.5 3.5 0 00-4.95 0l-2.5 2.5a3.5 3.5 0 004.95 4.95l1.25-1.25a.75.75 0 00-1.06-1.06l-1.25 1.25a2 2 0 01-2.83 0z"></path></svg></a>Overview</h2>
<p>Recurring payments are commonly used to create new transactions based on already stored cardholder information from previous operations.</p>
<p>RECURRING_SALE request has same logic as SALE request, the only difference is that you need to provide primary transaction id, and this request will create a secondary transaction with previously used cardholder data from primary transaction.</p>
<p><animated-image data-catalyst=""><img src="https://github.com/TESSPayments/tesspayments-ios-sdk/raw/main/media/recurring-sale.gif" alt="" data-target="animated-image.originalImage" style="display: inline-block;">
      <span class="AnimatedImagePlayer" data-target="animated-image.player" hidden="">
        <a data-target="animated-image.replacedLink" class="AnimatedImagePlayer-images" href="https://github.com/TESSPayments/tesspayments-ios-sdk/raw/main/media/recurring-sale.gif" target="_blank">
          <span data-target="animated-image.imageContainer">
            <img data-target="animated-image.replacedImage" alt="recurring-sale.gif" class="AnimatedImagePlayer-animatedImage" src="https://github.com/TESSPayments/tesspayments-ios-sdk/raw/main/media/recurring-sale.gif" style="display: block; opacity: 1;">
          <canvas class="AnimatedImagePlayer-stillImage" aria-hidden="true" width="354" height="764"></canvas></span>
        </a>
        <button data-target="animated-image.imageButton" class="AnimatedImagePlayer-images" tabindex="-1" aria-label="Play recurring-sale.gif"></button>
        <span class="AnimatedImagePlayer-controls" data-target="animated-image.controls">
          <button data-target="animated-image.playButton" class="AnimatedImagePlayer-button" aria-label="Play recurring-sale.gif">
            <svg aria-hidden="true" focusable="false" class="octicon icon-play" width="16" height="16" viewBox="0 0 16 16" fill="none" xmlns="http://www.w3.org/2000/svg">
              <path d="M4 13.5427V2.45734C4 1.82607 4.69692 1.4435 5.2295 1.78241L13.9394 7.32507C14.4334 7.63943 14.4334 8.36057 13.9394 8.67493L5.2295 14.2176C4.69692 14.5565 4 14.1739 4 13.5427Z">
            </path></svg>
            <svg aria-hidden="true" focusable="false" class="octicon icon-pause" width="16" height="16" viewBox="0 0 16 16" xmlns="http://www.w3.org/2000/svg">
              <rect x="4" y="2" width="3" height="12" rx="1"></rect>
              <rect x="9" y="2" width="3" height="12" rx="1"></rect>
            </svg>
          </button>
          <a data-target="animated-image.openButton" aria-label="Open recurring-sale.gif in new window" class="AnimatedImagePlayer-button" href="https://github.com/TESSPayments/tesspayments-ios-sdk/raw/main/media/recurring-sale.gif" target="_blank">
            <svg aria-hidden="true" class="octicon" xmlns="http://www.w3.org/2000/svg" viewBox="0 0 16 16" width="16" height="16">
              <path fill-rule="evenodd" d="M10.604 1h4.146a.25.25 0 01.25.25v4.146a.25.25 0 01-.427.177L13.03 4.03 9.28 7.78a.75.75 0 01-1.06-1.06l3.75-3.75-1.543-1.543A.25.25 0 0110.604 1zM3.75 2A1.75 1.75 0 002 3.75v8.5c0 .966.784 1.75 1.75 1.75h8.5A1.75 1.75 0 0014 12.25v-3.5a.75.75 0 00-1.5 0v3.5a.25.25 0 01-.25.25h-8.5a.25.25 0 01-.25-.25v-8.5a.25.25 0 01.25-.25h3.5a.75.75 0 000-1.5h-3.5z"></path>
            </svg>
          </a>
        </span>
      </span></animated-image></p>
<h2><a id="user-content-recurring_sale" class="anchor" aria-hidden="true" href="#recurring_sale"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M7.775 3.275a.75.75 0 001.06 1.06l1.25-1.25a2 2 0 112.83 2.83l-2.5 2.5a2 2 0 01-2.83 0 .75.75 0 00-1.06 1.06 3.5 3.5 0 004.95 0l2.5-2.5a3.5 3.5 0 00-4.95-4.95l-1.25 1.25zm-4.69 9.64a2 2 0 010-2.83l2.5-2.5a2 2 0 012.83 0 .75.75 0 001.06-1.06 3.5 3.5 0 00-4.95 0l-2.5 2.5a3.5 3.5 0 004.95 4.95l1.25-1.25a.75.75 0 00-1.06-1.06l-1.25 1.25a2 2 0 01-2.83 0z"></path></svg></a>RECURRING_SALE</h2>
<ol>
<li>The RECURRING_SALE Adapter operation method based on the cardholder data:</li>
</ol>
<div class="highlight highlight-source-swift notranslate position-relative overflow-auto"><pre><span class="pl-c"><span class="pl-c">/**</span></span>
<span class="pl-c"> * @param payerEmail customer’s email. String up to 256 characters.</span>
<span class="pl-c"> * @param cardNumber the credit card number.</span>
<span class="pl-c"> * @param auth indicates that transaction must be only authenticated, but not captured.</span>
<span class="pl-c"> * @param callback the [AkuratecoSaleCallback].</span>
<span class="pl-c"> <span class="pl-c">*/</span></span>
<span class="pl-k">func</span> <span class="pl-en">execute</span>(<span class="pl-smi"><span class="pl-en">order</span></span>: AkuratecoOrderProtocol,
             <span class="pl-smi"><span class="pl-en">options</span></span>: AkuratecoRecurringOptions,
             <span class="pl-smi"><span class="pl-en">payerEmail</span></span>: <span class="pl-c1">String</span>,
             <span class="pl-smi"><span class="pl-en">cardNumber</span></span>: <span class="pl-c1">String</span>,
             <span class="pl-smi"><span class="pl-en">auth</span></span>: <span class="pl-c1">Bool</span>,
             <span class="pl-smi"><span class="pl-en">callback</span></span>: <span class="pl-k">@escaping</span> AkuratecoSaleCallback) <span class="pl-k">-&gt;</span> URLSessionDataTask</pre><div class="zeroclipboard-container position-absolute right-0 top-0">
    <clipboard-copy aria-label="Copy" class="ClipboardButton btn js-clipboard-copy m-2 p-0 tooltipped-no-delay" data-copy-feedback="Copied!" data-tooltip-direction="w" value="/**
 * @param payerEmail customer’s email. String up to 256 characters.
 * @param cardNumber the credit card number.
 * @param auth indicates that transaction must be only authenticated, but not captured.
 * @param callback the [AkuratecoSaleCallback].
 */
func execute(order: AkuratecoOrderProtocol,
             options: AkuratecoRecurringOptions,
             payerEmail: String,
             cardNumber: String,
             auth: Bool,
             callback: @escaping AkuratecoSaleCallback) -> URLSessionDataTask" tabindex="0" role="button">
      <svg aria-hidden="true" height="16" viewBox="0 0 16 16" version="1.1" width="16" data-view-component="true" class="octicon octicon-copy js-clipboard-copy-icon m-2">
    <path fill-rule="evenodd" d="M0 6.75C0 5.784.784 5 1.75 5h1.5a.75.75 0 010 1.5h-1.5a.25.25 0 00-.25.25v7.5c0 .138.112.25.25.25h7.5a.25.25 0 00.25-.25v-1.5a.75.75 0 011.5 0v1.5A1.75 1.75 0 019.25 16h-7.5A1.75 1.75 0 010 14.25v-7.5z"></path><path fill-rule="evenodd" d="M5 1.75C5 .784 5.784 0 6.75 0h7.5C15.216 0 16 .784 16 1.75v7.5A1.75 1.75 0 0114.25 11h-7.5A1.75 1.75 0 015 9.25v-7.5zm1.75-.25a.25.25 0 00-.25.25v7.5c0 .138.112.25.25.25h7.5a.25.25 0 00.25-.25v-7.5a.25.25 0 00-.25-.25h-7.5z"></path>
</svg>
      <svg aria-hidden="true" height="16" viewBox="0 0 16 16" version="1.1" width="16" data-view-component="true" class="octicon octicon-check js-clipboard-check-icon color-fg-success d-none m-2">
    <path fill-rule="evenodd" d="M13.78 4.22a.75.75 0 010 1.06l-7.25 7.25a.75.75 0 01-1.06 0L2.22 9.28a.75.75 0 011.06-1.06L6 10.94l6.72-6.72a.75.75 0 011.06 0z"></path>
</svg>
    </clipboard-copy>
  </div></div>
<ol start="2">
<li>The RECURRING_SALE Adapter operation method based on the hash data:</li>
</ol>
<div class="highlight highlight-source-swift notranslate position-relative overflow-auto"><pre><span class="pl-c"><span class="pl-c">/**</span></span>
<span class="pl-c"> * @param hash special signature to validate your request to payment platform.</span>
<span class="pl-c"> * @param auth indicates that transaction must be only authenticated, but not captured.</span>
<span class="pl-c"> * @param callback the [AkuratecoSaleCallback].</span>
<span class="pl-c"> <span class="pl-c">*/</span></span>
<span class="pl-k">func</span> <span class="pl-en">execute</span>(<span class="pl-smi"><span class="pl-en">order</span></span>: AkuratecoOrderProtocol,
             <span class="pl-smi"><span class="pl-en">options</span></span>: AkuratecoRecurringOptions,
             <span class="pl-smi"><span class="pl-en">hash</span></span>: <span class="pl-c1">String</span>,
             <span class="pl-smi"><span class="pl-en">auth</span></span>: <span class="pl-c1">Bool</span>,
             <span class="pl-smi"><span class="pl-en">callback</span></span>: <span class="pl-k">@escaping</span> AkuratecoSaleCallback) <span class="pl-k">-&gt;</span> URLSessionDataTask</pre><div class="zeroclipboard-container position-absolute right-0 top-0">
    <clipboard-copy aria-label="Copy" class="ClipboardButton btn js-clipboard-copy m-2 p-0 tooltipped-no-delay" data-copy-feedback="Copied!" data-tooltip-direction="w" value="/**
 * @param hash special signature to validate your request to payment platform.
 * @param auth indicates that transaction must be only authenticated, but not captured.
 * @param callback the [AkuratecoSaleCallback].
 */
func execute(order: AkuratecoOrderProtocol,
             options: AkuratecoRecurringOptions,
             hash: String,
             auth: Bool,
             callback: @escaping AkuratecoSaleCallback) -> URLSessionDataTask" tabindex="0" role="button">
      <svg aria-hidden="true" height="16" viewBox="0 0 16 16" version="1.1" width="16" data-view-component="true" class="octicon octicon-copy js-clipboard-copy-icon m-2">
    <path fill-rule="evenodd" d="M0 6.75C0 5.784.784 5 1.75 5h1.5a.75.75 0 010 1.5h-1.5a.25.25 0 00-.25.25v7.5c0 .138.112.25.25.25h7.5a.25.25 0 00.25-.25v-1.5a.75.75 0 011.5 0v1.5A1.75 1.75 0 019.25 16h-7.5A1.75 1.75 0 010 14.25v-7.5z"></path><path fill-rule="evenodd" d="M5 1.75C5 .784 5.784 0 6.75 0h7.5C15.216 0 16 .784 16 1.75v7.5A1.75 1.75 0 0114.25 11h-7.5A1.75 1.75 0 015 9.25v-7.5zm1.75-.25a.25.25 0 00-.25.25v7.5c0 .138.112.25.25.25h7.5a.25.25 0 00.25-.25v-7.5a.25.25 0 00-.25-.25h-7.5z"></path>
</svg>
      <svg aria-hidden="true" height="16" viewBox="0 0 16 16" version="1.1" width="16" data-view-component="true" class="octicon octicon-check js-clipboard-check-icon color-fg-success d-none m-2">
    <path fill-rule="evenodd" d="M13.78 4.22a.75.75 0 010 1.06l-7.25 7.25a.75.75 0 01-1.06 0L2.22 9.28a.75.75 0 011.06-1.06L6 10.94l6.72-6.72a.75.75 0 011.06 0z"></path>
</svg>
    </clipboard-copy>
  </div></div>
<p>Response from Payment Platform is the same as by SALE command, except for the value of the difference parameter "action=RECURRING_SALE".</p>
<ol start="3">
<li>The <code>AkuratecoSaleCallback</code> results:</li>
</ol>
<table role="table">
<thead>
<tr>
<th>Result</th>
<th>Description</th>
</tr>
</thead>
<tbody>
<tr>
<td><code>AkuratecoSaleResult.success</code></td>
<td>success result.</td>
</tr>
<tr>
<td><code>AkuratecoSaleResult.decline</code></td>
<td>result with the decline reason.</td>
</tr>
<tr>
<td><code>AkuratecoSaleResult.recurring</code></td>
<td>result with the recurring parameters.</td>
</tr>
<tr>
<td><code>AkuratecoSaleResult.secure3D</code></td>
<td>result with the redirect parameters.</td>
</tr>
</tbody>
</table>
<h4><a id="user-content-go-to-sale" class="anchor" aria-hidden="true" href="#go-to-sale"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M7.775 3.275a.75.75 0 001.06 1.06l1.25-1.25a2 2 0 112.83 2.83l-2.5 2.5a2 2 0 01-2.83 0 .75.75 0 00-1.06 1.06 3.5 3.5 0 004.95 0l2.5-2.5a3.5 3.5 0 00-4.95-4.95l-1.25 1.25zm-4.69 9.64a2 2 0 010-2.83l2.5-2.5a2 2 0 012.83 0 .75.75 0 001.06-1.06 3.5 3.5 0 00-4.95 0l-2.5 2.5a3.5 3.5 0 004.95 4.95l1.25-1.25a.75.75 0 00-1.06-1.06l-1.25 1.25a2 2 0 01-2.83 0z"></path></svg></a><a href="https://github.com/TESSPayments/tesspayments-ios-sdk/wiki/SALE">Go to SALE</a></h4>