# How a flownode is executed

A flownode execution can come:
* from an API call
* from a specific work triggered by the Engine internally
Most of the execution flow is identical in both cases.

## API call

When the call comes from the API (generally a human task executed from the Bonita Portal), some verifications are done, contract data are checked and stored in database, then a work is triggered to execute the flownode. See the [[work page|Work-execution]] for details.

## Internal engine trigger
#TODO

## FlowNode execution 
Flownode execution happens in a work. The page [[Work execution|Work-execution]] explains the operations done by the wrapped works. After they are done, the parent work, ExecuteFlowNodeWork, executes its own logic:

* It verifies the flownode is in the required state and has not changed since the start of the execution. If it has, a SWorkPreconditionException is thrown. 
* Otherwise, it calls _execute()_ which itself calls _stepForward()_.
* The thread classloader is set to be the process classloader.
* It executes the current state, and returns the next state
* If the execution of the state is finished (unlike when executing connectors, where the state remains the same), the state of the flownode is updated with the next state that should be executed (some states should not be executed. ❓  Why?). (*)
* Then, if the next state requires to be executed as well, we register a work to go on (execute next flownode state if state is not stable, or notify child finished if state is terminal).

(*) to determine the next state, we execute the `shouldBeExecuted()` code of each state (defined by the state transitions) until one returns true. This code may executed things, not only return a boolean. If it returns true, we stop and update the state of the flownode with that one.

⚠️ InterruptedFlowNodeState could be removed, as it seems not used
