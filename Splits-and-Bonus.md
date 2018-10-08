It is assumed that the ordersize being received by instrat is adjusted for historical splits/bonus.
However, positions within instrat need to be manually adjusted for splits/bonus. Similarly, for options, the strike of the contract needs to be adjusted.

To achieve this, _Trade_ object incorporates two fields: _entrysplitadjust _and _exitsplitadjust_. If these fields do not  exist/ are not populated/have a zero value, then instrat defaults the value to 1.

When you ask inStrat for _Trade.getEntrySize()_, inStrat multiples original _Trade.entrysize_ on account of trade with _Trade.entrysplitadjust_ and rounds to nearest integer. Similar behavior occurs for _Trade.getExitSize()_. Impact of a split or bonus is as on the tradedate.

When you ask inStrat for _Trade.getEntryPrice()_, inStrat divides original _Trade.entryprice_ on account of trade with _Trade.entrysplitadjust_. Similar behavior occurs for _Trade.getExitPrice()_. Impact of a split or bonus is as on the tradedate.

When you ask inStrat for Trade.getEntrySymbol(), AND the  symbol is an option, inStrat divides the original strike price by splitadjust, and rounds to tickSize specified for the strategy.

**CAUTION**: inStrat only stores the last exit date. So, in case there were multiple exit dates for a single internal order id, it is possible that a single value of Trade.exitsplitadjust will not correctly capture the net position. Users should manually track and split such trades to correctly reflect net position.

Users are expected to run scripts to manually update _Trade.entrysplitadjust_ and _Trade.exitsplitadjust_