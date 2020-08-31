# How a flownode is executed

A flownode execution can come:
* from an API call
* from a specific work triggered by the Engine internally
When the call comes from the API (generally a human task executed from the Bonita Portal), some verifications are done, contract data are checked and stored in database, then a work is triggered to execute the flownode. See the [[work page|Work-execution]] for details.

## FlowNode execution

* We position the thread classloader in the process classloader.
* We execute the current state, and return the next state
* If the execution of the state is finished (unlike when executing connectors, where the state remains the same), we update the state of the flownode with the next state that should be executed (some states should not be executed. ❓  Why?). (*)
* Then, if the next state requires to be executed as well, we register a work to go on (execute next flownode state if state is not stable, or notify child finished if state is terminal).

(*) to determine the next state, we execute the `shouldBeExecuted()` code of each state (defined by the state transitions) until one returns true. This code may executed things, not only return a boolean. If it returns true, we stop and update the state of the flownode with that one.



⚠️ InterruptedFlowNodeState could be removed, as it seems not used


