### Create a Study Alert using Conditional Wizard

* Click Market Watch
* Type in some symbol ex: /GC
* Click on Study Alert
* Click on Conditional Setup
* click on Conditional Wizard
* Click Add Condition 
```
Choose a Study/Price (choose condition cross above|below) choose another point.

ex: RSI crosses above 34
```

* You can choose multiple condition and if they all should be valid or they are optional.
* Click on thinkScriptEditor to get the code
```
RSI()."RSI" crosses above 34
```

* Now copy the code to below strategy template

```
input tradeSize = 2;
def signal = RSI()."RSI" crosses above 34;
addOrder(OrderType.BUY_TO_OPEN, signal, open[-1], tradeSize, Color.CYAN, Color.CYAN, "BUY");

def exit = RSI()."RSI" crosses below 70;
addOrder(OrderType.SELL_TO_CLOSE, exit, open[-1], tradeSize, Color.RED, Color.RED,"SELL");

```

* Now copy the code to below lower study template

```
declare lower;
plot signal= RSI()."RSI" crosses above 34;
plot exit = <>;
```

* Once you back test the strategy you can use this to put on automated orders

* Make sure to offset all Study based by 1.

* Also use last 5 within 5 etc 
ex: If last 5 bars contains a doji or not.
```
IsDoji() from 1 bars ago is true within 5 bars and RSI()."RSI" crosses above 29 within 5 bars
```

Notes: 
https://www.youtube.com/watch?v=YW8ruMckbEw

https://www.hahn-tech.com/thinkorswim-autotrade-almost/