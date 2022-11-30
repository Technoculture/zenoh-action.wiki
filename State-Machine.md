A statemachine can be a hierarchical machine or AsyncMachine. How to accomplish both at the same time? As we needed the features of hierarchical machine to add transition from healthy machine to unhealthy Machine. The feature of transition from one machine to another machine is not available in AsyncMachine. Asyncmachine can transit from one state to another only when the transitions and states are defined within the single machine.   
>🤔 **If their is any way by which we can achieve concurrency between queryables by making them asynchronous and not statemachine.**

### Functions to be asynchronous
1. statechart - It returns the complete state machine in a serialized json format and wait for the event in a forever loop. But that can be achieved by making only queryable asynchronous.
2. trigger - It triggers the event and returns whether the state is accepted or rejected, wait for the event in a forever loop. But it also can be done by making the queryable asynchronous.