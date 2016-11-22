##Barchart.RealtimeData.Connection

The Connection function can be accessed via the global variable:

```js
var Connection = Barchart.RealtimeData.Connection;
```

The Connection function should be invoked as a constructor:

```js
var connection = new Barchart.RealtimeData.Connection();
```

An instance of the Connection function has the following publicly accessible fields and methods:

##connect(server, username, password)
Connects to the given server with username and password.

```js
var client = new Barchart.RealtimeData.Connection();
client.connect('qsws-us-e-01.aws.barchart.com', 'yourUsername', 'yourPassword');
```

##disconnect()
Forces a disconnect from the server.

##getMarketState()
Returns the [MarketState](Barchart.RealtimeData.MarketState) object.

##getPassword()
Returns the password.

##getUsername()
Returns the username.

##off(event, handler)
Unregisters an event handler for a given event (see [Connection.on](Barchart.RealtimeData.Connection#onevent-handler-options) function).

##on(event, handler [,options])
Registers an event handler for a given event. The following events are supported:

* marketDepth -- notification for changes to the order book
* marketUpdate -- notification for changes to the quote object
* cumulativeVolume -- notification for changes to volume totals (grouped by price level)
* timestamp -- notification of server time updates (once per second)
* events -- network events pertaining to the state of the Connection instance

```js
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

##requestSymbols(symbols)
```js
	client.requestSymbols(['AAPL', 'GOOG', 'TSLA']);
```
