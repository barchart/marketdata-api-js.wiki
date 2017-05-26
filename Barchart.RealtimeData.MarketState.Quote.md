# Barchart.RealtimeData.MarketState.Quote

The [MarketState](Barchart.RealtimeData.MarketState) singleton maintains one Quote instance per symbol. You can observe changes to a quote instance by using the [Connection.on](Barchart.RealtimeData.Connection#onevent-handler-options) function.

## Instance Properties

### askPrice
The best ask (offer) price. (Top of book)

### askSize
The best ask (offer) size (Top of book)

### bidPrice
The best bid price (Top of book)

### bidSize
The best bid size (Top of book)

### day
The day of the month, represented as a single character ('1'=1st, '2'=2nd, '0'=10th, 'A='11th)

### dayNum
The day of the month.

### highPrice
The highest price of the day. (Usually the _highest trade_ of the day.)

### flag
Any flags associated with the quote, such as 's' for settled

### lastPrice
The last price of the quote

### lastUpdate
The time the quote was last updated

### lowPrice
The lowest price of the day. (Usually the _lowest trade_ of the day.)

### message
The last feed message that updated this object

### mode
* R if realtime
* S if realtime snapshot
* I if delayedAs the quote object changes (e.g. the bidPrice increases),  
* D if end of day

### numberOfTrades
The number of trades that have occured today

### openInterest
Applies to futures, this is the number of contracts that exist, also known as the open interest.

### openPrice
The price of the open for the day. (Usually the _first trade_ of the day.)

### previousPrice
Yesterday's closing/settlement price.

### session
The session on which the last trade happened. This is very exchange specific.

### settlementPrice
The settlement price.

### symbol
The symbol

### ticks
an array of the last few trades

### time
The time the last trade happened

### tradePrice
The price of the last trade

### tradeSize
The size of the last trade

### volume
The volume for the day. (Total number of shares or contracts traded.)

### vwap1
Volume weighted average price, which the exchange provides, if available

### vwap2
Volume weighted average price, which Barchart provides, if available
