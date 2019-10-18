## Type of Signal / Trade

## Price Type

What price use for the indicator calculations: bid or ask.

## Entry Time frame/Exit Time frame

Timeframes used for the calculation of entry/exit indicators.

## Entry Execution Type/Exit Execution Type

Whether to check entry/exit conditions when the bar closes or at every tick.

## Allow strategy to trade

## Account to trade on

## Allow side

## Close on Opposite

## Position Cap

## Max # of open positions

## Max # of buy positions

## Max # of sell positions

## Amount type

There are three types:

* Lots
* Risk % of equity
* % of equity

### Lots

Simplest version. Opens specified number of lots

### Risk % of equity

The number of lots will be calculated to loss % of equity in case the stop will be triggered. The stop need to be specified.

### % of equity

The number of lots will be calculated to use % of equity (usable margin).

## Stop Order

## Stop Value

## ATR Stop Multiplicator

## Trailing stop order

## Trailing in pips

## Limit Order

## Limit Value

## ATR Limit Multiplicator

## Trailing Limit

### Off

Trailing limit disabled

### Favorable

Moves limit up for long/buy positions, vice versa for short/sell.

### Unfavorable

Moves limit down for long/buy positions, vice versa for short/sell

## Trailing Limit Trigger in Pips

The trailing will start after specified amount of profit will be reached.

## Trailing Limit Step in Pips

Step of the trailing limit movement.

## Use Breakeven

## Breakeven Activation Value, in pips

## Breakeven To, in pips

## Trailing after breakeven

## Partial close on breakeven

## Partial close amount, %

## Close positions on daily profit

## Day profit limit, $

## Convert the date to

## Start Time for Trading/Stop Time for Trading

Parameters for limiting trading activity during the day. No actions will be performed outside of this time range. You can use the same time value or 00:00:00 and 24:00:00 to disabled it.

## Use Mandatory Closing

## Mandatory Closing Time

## Valid Interval for Operation, in second

signaler:Init(strategy.parameters);

## Add log info to signals
