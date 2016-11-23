#Barchart.RealtimeData.MarketState.CumulativeVolume

Holds the volume traded at each price level, for a single instrument, during the current session. 

Assuming the instrument ticks in $0.25 increments, you can visualize a CumulativeVolume instance where 123 units have been traded at $2,172.50 and 16 units have been traded at $2173.00, as follows:

|   price | volume |
|--------:|-------:|
|  2172.5 |    123 | 
| 2172.75 |      0 | 
|    2173 |     16 | 