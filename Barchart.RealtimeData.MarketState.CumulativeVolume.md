#Barchart.RealtimeData.MarketState.CumulativeVolume

Holds the volume traded at each price level, for a single instrument, during the current session. 

Assuming the instrument ticks in $0.25 increments, you can visualize a CumulativeVolume instance -- where 123 units have been traded at $2,172.50 and 16 units have been traded at $2173.00 -- as follows:

|   price | volume |
|--------:|-------:|
|  2172.5 |    123 | 
| 2172.75 |      0 | 
|    2173 |     16 | 

Then, if another 100 units are traded at $2,173.00, the instance will contain the following data:

|   price | volume |
|--------:|-------:|
|  2172.5 |    123 | 
| 2172.75 |      0 | 
|    2173 |    116 | 

Finally, if 50 units are traded at $2,172.00, the cumulative volume instance will contain the following data:

|   price | volume |
|--------:|-------:|
|    2172 |     50 | 
| 2172.25 |      0 | 
|  2172.5 |    123 | 
| 2172.75 |      0 | 
|    2173 |    116 | 