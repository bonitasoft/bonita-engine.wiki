# Call activity execution


## Completion

* Target process instance completes:
    * The target process instance completed
    * It register a work to execute the call activity
    * The target process stays in Completed
* Call activity execution:
    * Data are mapped from the target process
    * Target process is archived and deleted
    * Call activity completes

## Abortion (~ same as Cancellation)

* Call activity is interrupted
    * State catergory is put as `ABORTING`
    * A work is registered to execute the call activity

If a work was already in queue to execute complete the call activity, This work should fail because the call activity changed (statecategory `NORMAL`->`ABORTING`)

* Call activity abortion:
    * The method `should execute state is called`
    * If there is still the target process present, it interrupt the target process put the call activity in state `Aborting[...]State`
    * If there is no target process, the activity is put in `AbortedState[...]State` and a work is register to finish it.
* Call activity waits for its target process to completes
    * Same as [Completion](#completion) without the data mapping

