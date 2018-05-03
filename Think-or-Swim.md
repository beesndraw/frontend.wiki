### Think or Swim 

Helpful links

* https://github.com/jshingler/TOS-and-Thinkscript-Snippet-Collection/blob/master/TOS%20%26%20ThinkScript%20Snippet%20Collection.md

* https://www.hahn-tech.com/thinkorswim-scan-to-strategy/

* https://tickertape.tdameritrade.com/thinkmoney/2014/01/easy-coding-traders-build-your-own-indicator-102456

### Strategy to Study

* MovAvgStrat
```

input price = close;
input length = 15;
input averageType = AverageType.SIMPLE;
input mode = {default "Trend Following", "Reversal"};

plot Avg = MovingAverage(averageType, price, length);
Avg.SetDefaultColor(GetColor(0));

def crossAbove = price crosses above Avg;
def crossBelow = price crosses below Avg;
def buy;
def sell;
switch (mode) {
case  "Trend Following":
    buy = crossAbove;
    sell = crossBelow;
case  "Reversal":
    buy = crossBelow;
    sell = crossAbove;
}
# To convert to study replace the addOrder with plot.
#AddOrder(OrderType.BUY_AUTO, buy, tickcolor = GetColor(2), arrowcolor = GetColor(2), name = "MovAvgStratLE");
#AddOrder(OrderType.SELL_AUTO, sell, tickcolor = GetColor(1), arrowcolor = GetColor(1), name = "MovAvgStratSE");

#Instead of addOrder to plots
plot signalBuy=buy;
plot signalSell=sell;
signalBuy.DefineColor("Above", GetColor(6));
signalSell.DefineColor("Below", GetColor(7));
signalBuy.SetPaintingStrategy(PaintingStrategy.BOOLEAN_ARROW_UP);
signalSell.SetPaintingStrategy(PaintingStrategy.BOOLEAN_ARROW_DOWN);

```



* ADX Trend

```
input length = 14;
input lag = 12;
input averageLength = 50;
input trendLevel = 30.0;
input maxLevel = 42.0;
input critLevel = 22.0;
input mult = 1.8;
input averageType = AverageType.SIMPLE;

def ma = MovingAverage(averageType, close, averageLength);
def adx = reference ADX(length = length);

# Instead of addOrder use plots

AddOrder(OrderType.BUY_TO_OPEN, adx crosses above trendLevel and
    adx < maxLevel and
    close > ma, tickcolor = GetColor(0), arrowcolor = GetColor(0), name = "ADX_StrongUptrendLE");
AddOrder(OrderType.BUY_TO_OPEN, adx > mult * Lowest(adx, lag) and
    adx crosses above critLevel and
    close > ma, tickcolor = GetColor(1), arrowcolor = GetColor(1), name = "ADX_UptrendLE");
AddOrder(OrderType.SELL_TO_OPEN, adx crosses above trendLevel and
    adx < maxLevel and
    close < ma, tickcolor = GetColor(2), arrowcolor = GetColor(2), name = "ADX_StrongDowntrendSE");
AddOrder(OrderType.SELL_TO_OPEN, adx > mult * Lowest(adx, lag) and
    adx crosses above critLevel and
    close < ma, tickcolor = GetColor(3), arrowcolor = GetColor(3), name = "ADX_DowntrendSE");

AddOrder(OrderType.SELL_TO_CLOSE, close crosses below ma, tickcolor = GetColor(4), arrowcolor = GetColor(4), name = "MovAvgLX");
AddOrder(OrderType.BUY_TO_CLOSE, close crosses above ma, tickcolor = GetColor(5), arrowcolor = GetColor(5), name = "MovAvgSX");

# All above AddOrder you need to create a variable then plot them 

def buy1 = adx crosses above trendLevel and
    adx < maxLevel and
    close > ma;

def buy2 = adx > mult * Lowest(adx, lag) and
    adx crosses above critLevel and
    close > ma;

def sell1 = adx crosses above trendLevel and
    adx < maxLevel and
    close < ma;

def sell2 =  adx > mult * Lowest(adx, lag) and
    adx crosses above critLevel and
    close < ma;

def sell2close = close crosses below ma;

def buy2close = close crosses above ma;

AddLabel(yes, "Convert adx crosses to plot symbols",color.cyan);
plot signalBuy = if buy1 > 0 then buy1 else if buy2 > 0 then buy2
        else if buy2close > 0 then buy2close else Double.NAN;
plot signalSell = if sell1 > 0 then sell1 else if sell2 > 0 then sell2
        else if sell2close > 0 then sell2close else Double.NAN;

signalBuy.DefineColor("Above", GetColor(6));
signalSell.DefineColor("Below", GetColor(7));
signalBuy.SetPaintingStrategy(PaintingStrategy.BOOLEAN_ARROW_UP);
signalSell.SetPaintingStrategy(PaintingStrategy.BOOLEAN_ARROW_DOWN);

```

* RSI Strat

```
input price = close;
input length = 14;
input over_bought = 70;
input over_sold = 30;
input rsiAverageType = AverageType.WILDERS;

def rsi = reference RSI(price = price, length = length, averageType = rsiAverageType);

#AddOrder(OrderType.BUY_AUTO, rsi crosses above over_sold, tickColor = GetColor(0), arrowColor = GetColor(0), name = "RSI_LE");
#AddOrder(OrderType.SELL_AUTO, rsi crosses below over_bought, tickColor = GetColor(1), arrowColor = GetColor(1), name = "RSI_SE");

```
This one is little tricky as you can see RSI is not plotted with price. So to get the plot to happen we need to first convert the rsi condition to boolean using crosses 


```

# If non price action, we need to use crosses indicators
input crossingType = {default above, below};

#Instead of using rsi as above we will use crosses functionality here.
# If rsi crosses above over_sold
plot signalBuy = Crosses(RSI(length = length, averageType = rsiAverageType).RSI, over_sold, crossingType == crossingType.above);

# IF rsi crosses below over_bought
plot signalSell = Crosses(RSI(length = length, averageType = rsiAverageType).RSI, over_bought, crossingType == crossingType.below);


signalBuy.DefineColor("Above", GetColor(6));
signalSell.DefineColor("Below", GetColor(7));
signalBuy.SetPaintingStrategy(PaintingStrategy.BOOLEAN_ARROW_UP);
signalSell.SetPaintingStrategy(PaintingStrategy.BOOLEAN_ARROW_DOWN);
```
### Study to Strategy


### Using Auto Orders

* http://tlc.thinkorswim.com/center/howToTos/thinkManual/Trade/Active-Trader/AT-Entering-Orders.html

* http://tlc.thinkorswim.com/center/howToTos/thinkManual/Trade/Order-Entry-Tools/conditionalorders.html

We should be able to convert the strategy to 2 studies then create custom conditional orders based on those study.
