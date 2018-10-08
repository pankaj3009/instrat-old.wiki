It is assumed that the ordersize being received by instrat is adjusted for historical splits/bonus.
However, positions within instrat need to be manually adjusted for splits/bonus.

To achieve this, _Trade_ object incorporates a field called splitadjust. If this field does not  exist/ is not populated/has a zero value, then instrat defaults the value to 1.

When you ask inStrat for _Trade.getEntrySize()_, inStrat multiples original _Trade.entrysize_ on account of trade with _Trade.splitadjust_.

Users are expected to run scripts to manually update Trade.splitadjust