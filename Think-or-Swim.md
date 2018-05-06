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


```
#PriceSwing strategy
input swingType = {default "Pivot High-Low", "Bollinger Bands Crossover", "RSI Crossover", "RSI + Higher Low / Lower High"};
input length = 12;
input exitLength = 20;
input deviations = 2.0;
input overbought = 60;
input oversold = 40;
input averageType = AverageType.SIMPLE;

def rsi = reference RSI(length = length, "average type" = averageType);
def bbUpperBand = MovingAverage(averageType, close, length) + deviations * StDev(close, length);
def bbLowerBand = MovingAverage(averageType, close, length) - deviations * StDev(close, length);

def upSwing;
def downSwing;
switch (swingType) {
case "Pivot High-Low":
    upSwing = low[1] < low[2] and low[1] < low;
    downSwing = high[1] > high[2] and high[1] > high;
case "Bollinger Bands Crossover":
    upSwing = close crosses above bbLowerBand;
    downSwing = close crosses below bbUpperBand;
case "RSI Crossover":
    upSwing = rsi crosses above oversold;
    downSwing = rsi crosses below overbought;
case "RSI + Higher Low / Lower High":
    upSwing = rsi < oversold and low > low[1];
    downSwing = rsi > overbought and high < high[1];
}

def entryPrice = EntryPrice();
def afterEntryCount = if IsNaN(entryPrice[1]) and !IsNaN(entryPrice) then 1 else if !IsNaN(entryPrice) then afterEntryCount[1] + 1 else Double.NaN;

AddOrder(OrderType.BUY_TO_OPEN, upSwing, tickcolor = GetColor(0), arrowcolor = GetColor(0), name = "PriceSwingLE");
AddOrder(OrderType.SELL_TO_OPEN, downSwing, tickcolor = GetColor(1), arrowcolor = GetColor(1), name = "PriceSwingSE");
AddOrder(OrderType.BUY_TO_CLOSE, afterEntryCount > exitLength, tickcolor = GetColor(2), arrowcolor = GetColor(2), name = "PriceSwingLX");
AddOrder(OrderType.SELL_TO_CLOSE, afterEntryCount > exitLength, tickcolor = GetColor(3), arrowcolor = GetColor(3), name = "PriceSwingSX");
```


Getting Alerts or placing order via strategy you will need to convert the study to two plot one for buy and one for sell.

```
input length = 12;
input deviations = 2.0;
input averageType = AverageType.SIMPLE;

def rsi = reference RSI(length = length, "average type" = averageType);


#Buy signals 
AddLabel(yes, "RSI swing",color.cyan);
def upSwing = rsi < 30 and low > low[1];
plot signalBuy = upSwing;
signalBuy.DefineColor("Above", GetColor(6));
signalBuy.SetPaintingStrategy(PaintingStrategy.BOOLEAN_ARROW_UP);


# Sell Signals, use this as second.
def downSwing = rsi > 60 and high < high[1];
plot signalSell = downSwing;
signalSell.DefineColor("Below", GetColor(7));
signalSell.SetPaintingStrategy(PaintingStrategy.BOOLEAN_ARROW_DOWN);
```


### Study to Strategy


### Using Auto Orders

* http://tlc.thinkorswim.com/center/howToTos/thinkManual/Trade/Active-Trader/AT-Entering-Orders.html

* http://tlc.thinkorswim.com/center/howToTos/thinkManual/Trade/Order-Entry-Tools/conditionalorders.html

We should be able to convert the strategy to 2 studies then create custom conditional orders based on those study.


