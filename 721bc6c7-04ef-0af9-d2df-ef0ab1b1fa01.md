# PaddleCheckout Events
 

The <a href="466bd04b-073b-e4d7-0027-debc42e330b9">PaddleCheckout</a> type exposes the following members.


## Events
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="415a72c9-0170-9624-dbf3-08ce6106af4c">CheckoutClosed</a></td><td>
Fires if the small X icon on checkout web pages is pressed. Implement handler to close user interface.</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="49f4cbe4-61ea-2deb-7f65-1e0117d4e450">TransactionBeginEvent</a></td><td>
TransactionBeginEvent is fired after the checkout process has started and opening web page has loaded. Control users can optimally provide a handler.</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="81b3385b-988a-d960-7059-644c9b47288e">TransactionCompleteEvent</a></td><td>
TransactionCompletedEvent is fired when payment accepted and processing is finished. Control users must provide a handler implementation for this event. EventArgs includes a block of text containing information about the transaction to be used by vendor</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="63c429d6-c7f4-7390-7011-33d8d1b52cb3">TransactionErrorEvent</a></td><td>
Fires if an error is thrown during checkout processing</td></tr></table>&nbsp;
<a href="#paddlecheckout-events">Back to Top</a>

## See Also


#### Reference
<a href="466bd04b-073b-e4d7-0027-debc42e330b9">PaddleCheckout Class</a><br /><a href="b4859ff3-52cf-ce7f-1d1f-0b600b9bb9c0">PaddleCheckoutSDK Namespace</a><br />