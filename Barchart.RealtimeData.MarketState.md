##Barchart.RealtimeData.MarketState

The MarketState object is, in effect, the in-memory database for all of the market data that is streaming into the app. All messages are parsed and processed, and the MarketState object stores the current state of the market. This includes trade data such as last price, open, high, low, volume, etc., level 1 data (top of book), as well as market depth data.

Access the MarketState singleton, from the Connection instance, as follows:

```js
var client = new Barchart.RealtimeData.Connection();
client.connect('qsws-us-e-01.aws.barchart.com', 'yourUsername', 'yourPassword');

var marketState = client.getMarketState();
```

The MarketState object contains the following publicly accessible fields and methods:

###getBook(symbol)
Returns the Book (i.e. Market Depth) object for a given symbol.

###getCumulativeVolume(symbol, callback)
Invokes the callback with the [MarketState.CumulativeVolume](Barchart.RealtimeData.MarketState.CumulativeVolume) for a given symbol. If the object exists in the cache, the operation is synchronous. If the object does not exist in the cache, the operation is asynchronous. That said, the asynchronous operation will not complete until a subscription to the "cumulativeVolume" event has been established via the [Connection.on](Barchart.RealtimeData.Connection#onevent-handler-options) function.

###getProfile(symbol, callback)
Invokes the callback with the [MarketState.Profile](Barchart.RealtimeData.MarketState.Profile) for a given symbol. The invocation could be synchronous or asynchronous.

###getQuote(symbol)
Returns the [MarketState.Quote](Barchart.RealtimeData.MarketState.Quote) object for the given symbol.

###getTimestamp()
Returns the latest server timestamp beacon received.
