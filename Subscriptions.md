# Subscriptions

Subscriptions to data feeds can be established with the [Connection.on](Barchart.RealtimeData.Connection#onevent-handler-options) function and dropped using the [Connection.off](Barchart.RealtimeData.Connection#offevent-handler) function.

## CumulativeVolume

Your callback will be invoked each time a the [CumulativeVolume](Barchart.RealtimeData.MarketState.CumulativeVolume) instance mutates. That is, when:

* A trade occurs (increasing the volume at a price level).
* When a new price level is added (occurs when a trade skips over a tick increment).

In both of these cases, when a new price level is added, it will always be one tick increment above previous  highest level, or one tick increment below previous lowest value.

You callback will also be invoked when:

* All price levels are reset. This happens when the market opens.

**Example code:**

```js
// Declare a function to handle volume changes
var handleCumulativeVolumeChange = function(data) {
	var container = data.container; // The CumulativeVolume instance.
	var event = data.event; // Either "update" or "reset"

	if (event === "update") { // Volume increased at given price level
		var price = data.price // the price level that changed.
		var volume = data.volume // the cumulative volume traded at data.price level.

		doSomethingUseful(container.symbol, price, volume);
	} else if (event === "reset") { // State is cleared
		var priceLevels = data.toArray(); // will be empty array, zero items.
	}
};

// Begin observing quote changes for TSLA.
client.on('cumulativeVolume', handleCumulativeVolumeChange, 'TSLA');
 
// Stop observing quote changes for TSLA.
client.off('cumulativeVolume', handleCumulativeVolumeChange, 'TSLA');
```

## Timestamp

Your callback will be invoked each time the server's time is updated. This occurs once per second.

**Example code:**

```js
// Declare a function to handle volume changes
var handleTimestamp = function(date) {
	doSomethingUseful(date);
};

// Begin observing quote changes for TSLA.
client.on('timestamp', handleTimestamp);
 
// Stop observing quote changes for TSLA.
client.off('timestamp', handleTimestamp);
```

## Quotes

This is the most common subscription. Your callback will be invoked each time a the [Quote](Barchart.RealtimeData.MarketData.Quote) instance mutates. 

For example, if a trade occurs, you'll receive a notification. Or, if the top of the order book changes, you'll receive a notification.

**Example code:**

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

## Trades

To filter for `Trade` only messages you would subscribe to the same `marketUpdate` event as `Quotes` but also switch on the message type.

This is useful for plotting charts, keeping time-and-sales, etc.

**Example code:**

```js
const handleTrades = (data) => {
    if (data.type === 'TRADE'){
        const symbol = data.symbol;
        const price = data.tradePrice;
        const size = data.tradeSize;

        updateTimeseries(...);
    }
}

// Begin observing trades for EXC.
client.on('marketUpdate', handleTrades, 'EXC');
```