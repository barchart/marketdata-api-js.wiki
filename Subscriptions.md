#Subscriptions

Subscriptions to data feeds can be established with the [Connection.on](Barchart.RealtimeData.Connection#onevent-handler-options) function and dropped using the [Connection.off](Barchart.RealtimeData.Connection#offevent-handler) function.

##Quotes

This is the most common subscription. Your callback will be invoked each time a the [Quote](Barchart.RealtimeData.MarketData.Quote) instance mutates. 

For example, if a trade occurs, you'll receive a notification. Or, if the top of the order book changes, you'll receive a notification.

```js
// Declare a function to handle quote changes.
var handleQuoteChange = function(data) {
	var symbol = data.symbol; // always present.
	var message = data.message; // raw data that triggered the update.

	var quote = client.getMarketState().getQuote(symbol);

	doSomethingUseful(quote);
};

// Begin observing quote changes for TSLA.
client.on('marketUpdate', handleQuoteChange, 'TSLA');
 
// Stop observing quote changes for TSLA.
client.off('marketUpdate', handleQuoteChange, 'TSLA');
```