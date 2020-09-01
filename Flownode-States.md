# Flownode States

Each flownode has a Type. The flownode type determines what States the flownode can be in, and the sequence of the States it will follow during its lifecycle.
Each flownode object has a State (_FlowNodeState_) at a given time. The State of the Flownode determines how it will be handled by the Bonita Engine.
"Executing" a flownode is a misnomer. A flownode cannot be executed, a flownode _state_ is executed. 

## Flownode Types

Flownode types are different objects in a inheritance hierarchy. Examples:
UserTask, AutomaticTask, Gateway, EndEvent....

## Flownode States
### Stable
A stable State is waiting for either:
* a Human interaction to change (Ready/Failed).
* A BPMN event (Waiting).
   * intermediateCatch
   * receive
   * boundary
* Children to finish (Execution/Cancelling/Aborting/CompletingSubTaskOfManualTask....).
   * Loop
   * MultiInstance
   * CallActivity...
A flownode will stay in a stable state until the event it is waiting for occurs. No work is generated in the meantime.

### Terminal
A terminal state is a stable state. It is the last state reached by a flownode. Executing the flownode in terminal state will archive the flownode, delete it and trigger the next process step.
You can not "come back" from a terminal step. The one exception is the transition Completed -> Failed.

### Unstable
All other states are unstable.
When a flownode reaches an unstable state, a work will be generated to change to another state.
Examples: ExecutingAutomaticActivity, InitializingAndExecutingFlownode, EndingIntermediateCatchEvent...

## Transitioning from State to State



## Example
A UserTask is...

## Abort/Cancel procedure
## Special States
### Non executing states
### States that are waiting for children


## Remarks
* FailedState should not be a state?
* Stable is badly defined/used. It looks as it should be 3 different characteristics...
* State executing boolean is badly defined, should be different states.
* Unstable/stable states is a problematic definition as the decision to transition from state to state should not come from a flag on the state.