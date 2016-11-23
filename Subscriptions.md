#Subscriptions

Subscriptions to data feeds can be established with the [Connection.on](Barchart.RealtimeData.Connection#onevent-handler-options) function and dropped using the [Connection.off](Barchart.RealtimeData.Connection#offevent-handler) function.

##Quotes

This is the most common subscription. Your callback will be invoked each time a the [Quote](Barchart.RealtimeData.MarketData.Quote) instance mutates. 

For example, if a trade occurs, you'll receive a notification (the volume property will increase and the lastPrice property may change). Or, if the top of the order book changes, you'll receive a notification (the bid/ask, price/size properties will change).

```js
// Subscribe to quote changes for TSLA

var handleTimestamp = function(timestamp) {
	console.log('Timestamp: ' + timestamp); // timestamp is a Date object
};

// Begin observing the "timestamp" event.
client.on('timestamp', handleTimestamp);
 
// Stop observing the "timestamp" event.
client.off('timestamp', handleTimestamp);

client.on('marketUpdate', function(message) {
	console.log(message);
}, 'AAPL'));
```