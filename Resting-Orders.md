Resting orders don't exist in the Broker. They "rest" with inStrat and are sent to Broker after the system time exceeds _EffectiveFrom_ of the orderbean.

Resting orders are visible on inStrat in the Resting Orders view. 

Resting orders are created on the following events
Byproduct of _linked orders_: When ordersize is larger than displaysize of algorithm, the original order is sliced into two parts. The first part contains the  permissible displaysize. The second part is linked to the first, BUT is sent to broker only when the first order is completely filled. Once the second part of the order is triggered, it is is stored as a _resting order_.



