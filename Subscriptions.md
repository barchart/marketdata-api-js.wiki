##Subscriptions

Subscriptions to data feeds can be established with the [Connection.on](Barchart.RealtimeData.Connection#onevent-handler-options) function and dropped using the [Connection.off](Barchart.RealtimeData.Connection#offevent-handler-options) function.

##Quotes

This is the most common subscription. Your callback will be invoked each time a the Quote instance mutates. For example, if a trade occurs, you'll receive a notification; or, if the top of book changes, you'll receive a notification.

// Subscribe to quote changes for TSLA