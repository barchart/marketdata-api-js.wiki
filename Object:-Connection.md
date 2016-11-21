The Connection object contains the following publicly accessible fields and methods:

##connect(server, username, password)
Connects to the given server with username and password.

##disconnect()
Forces a disconnect from the server

##getMarketState()
returns the [MarketState](Object%3A-MarketState) object.

##getPassword()
returns the password

##getUsername()
returns the username

##off(event, handler)
Unregisters an event handler for a given event (see [Connection.on](Object%3A-Connection#onevent-handler-options) function).

##on(event, handler [,options])
Registers an event handler for a given event.  Events that are supported:
  event, marketDepth, marketUpdate, cumulativeVolume, timestamp
```js
on('timestamp', function(timestamp) {
	// timestamp is a Date object
	console.log('Timestamp: ' + timestamp);
});

on(
	'marketUpdate',
	function(message) {
		console.log(message);
	},
	'AAPL'
)
```

##requestSymbols(symbols)
```js
	client.requestSymbols(['AAPL', 'GOOG', 'TSLA']);
```
