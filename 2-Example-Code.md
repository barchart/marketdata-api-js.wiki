To create a client, simply do:
```js
var client = new Barchart.RealtimeData.Connection();
```

You next need to tell it to connect to a server with a username and a password:
```js
client.connect('qsws-us-e-01.aws.barchart.com', username, password);
```

Then, you tell it what symbols you are interested in:
```js
client.requestSymbols(['AAPL', 'ESM5']);
```

Now, register a listener for AAPL updates and ESM5 updates and market depth:
```js
client.on('marketUpdate', onMarketUpdate, 'AAPL');
client.on('marketUpdate', onMarketUpdate, 'ESM5');
client.on('marketDepth', onMarketDepth, 'ESM5');
```

Your onMarketUpdate could look something like this:
```js
function onMarketUpdate(message) {
	var quote = client.getMarketState().getQuute(message.symbol);
	console.log(quote);
}
```
See more about the [message](Object%3A-Message) object. But the _real_ information you
want is located in the [MarketState](Object%3A-MarketState) and [MarketState.Quote](Object%3A-MarketState.Quote) objects.