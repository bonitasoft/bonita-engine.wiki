# Events execution
In the engine, an event is a **flow node**. All are stored in the database in the **flownode_instance** table. Each event is associated with a trigger. A trigger is defined with a type.
Two events category:
* Catch events
* Throw events 

## General execution mechanism 
When an event is executed, we call the **EventHandlerStrategy** associated with the trigger. 

### Event subprocess
Can be started only with a **start event** having a trigger. We handle the trigger event associated with the **event subprocess** when the parent process is started.

## Error Trigger 
### Catch events
There are two cases where we have catch error: 
* boundary event
* event subprocess ( having start error event) 
We handle these cases by creating a **SWaitingErrorEvent**  in the database. 
### Throw events
## Message Trigger
### Catch events
### Throw events
## Signal Trigger
### Catch events
### Throw events
## Timer Trigger
### Catch events
### Throw events




## Events Type
###