##Barchart.RealtimeData.MarketState.Profile

A profile represents instrument definition (e.g. name, listing exchange, etc) for a symbol. This information is typically static from one day to the next.

The Profile object can be used to format prices for display (see [below](Barchart.RealtimeData.MarketState.Profile#profileprototypepriceformatterfractionseparator-specialfractions)).

Each Profile instance has the following properties:

###symbol
The symbol for the instrument

###name
The description of the instrument

###exchange
The exchange the instrument is traded on

###month
If the instrument is a futures contract, this will contain the month. Otherwise, undefined.

###pointValue
The dollar value of 1 point for the object. Useful in portfolio calculations

##root
If the instrument is a future, this will contain the root code. Otherwise, undefined.

###tickIncrement
How many ticks, based on the unitCode, per valid tradable prices. For example, S&P 500 e-Mini futures are displayed in decimals, but they are only tradeable
in 25 cent increments. Corn is quotes in 1/8s of a dollar per bushel, but you can't trade corn at $3 and 1/8. You can only trade $3.00, $3.25, $3.50, $3.75.

###unitCode
Used to format the display of the instrument's prices

###year
If the instrument is a future, this will contain the year. Otherwise, undefined.

---

The following functions are available each Profile instance:

##formatPrice(value)
returns a formatted string for the given value, based on the properties set by the PriceFormatter call

---

The following functions are available on the Profile prototype:

###Profile.prototype.PriceFormatter(fractionSeparator, specialFractions)

Configures the formatter strategy. By default, formatter is initialized with ('-', true). This means:

* Decimal prices will be formatted as xxx.yy
* Fractions will be fomatted as xxx-y

If fractionSeparator is '.', then all prices are returned as decimals. Any other character will be used _as_ the fraction separator.

specialFractions, if true, will return halves and quarters of 32nds (when applicable). Generally, this applies to interest rates. In some cases, users
want to see prices formatted as 32nds and 1/2s instead of 64ths, even though these are mathematically equivalent.
