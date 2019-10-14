# base_strategy Template parameters

## Account type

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

## Start/Stop Time for Trading

Parameters for limiting trading activity during the day. No actions will be performed outside of this time range. You can use the same time value or 00:00:00 and 24:00:00 to disabled it.

## Price Type

What price use for the indicator calculations: bid or ask.

## Entry Time frame/Exit Time frame

Timeframes used for the calculation of entry/exit indicators.

## Entry Execution Type/Exit Execution Type

Whether to check entry/exit conditions when the bar closes or at every tick.