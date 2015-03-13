##Barchart.RealtimeData.MarketState

The MarketState object is, in effect, the in-memory database for all of the market data that is streaming into the app. All messages are parsed and processed, and the MarketState object stores the current state of the market. This includes trade data such as last price, open, high, low, volume, etc., level 1 data (top of book), as well as market depth data.

The MarketState object contains the following publicly accessible fields and methods:

###getBook(symbol)
returns the Book / Market Depth object for a given symbol

###getProfile(symbol, callback)
Calls the callback(profile) with the [MarketState.Profile](Object%3A-MarketState.Profile) for a given symbol. This is asychronous because this
call will try to load the Profile from a json service if the data doesn't exist in memory.

###getQuote(symbol)
returns the [MarketState.Quote](Object%3A-MarketState.Quote) object for the given symbol

###getTimestamp()
returns the latest server timestamp beacon received
