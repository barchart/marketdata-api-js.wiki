The Connection object contains the following publicly accessible fields and methods:

connect(server, username, password)
-
Connects to the given server with username and password.

disconnect()
-
Forces a disconnect from the server

getMarketState()
-
returns the MarketState object.

getPassword()
-
returns the password

getUsername()
-
returns the username

off(event, handler)
-
Unregisters an event handler for a given event. (see on)

on(event, handler [,options])
-
Registers an event handler for a given event.  Events that are supported:
  event, marketDepth, marketUpdate, timestamp
```js
on('timestamp', function(timestamp) {
}




connect : connect,
        disconnect : disconnect,
        getMarketState : getMarketState,
        getPassword : getPassword,
        getUsername : getUsername,
        off: off,
        on : on,
        requestSymbols : requestSymbols    