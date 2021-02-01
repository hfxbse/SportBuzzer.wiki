# `GUITask::update`

## Tasks
* Interface to update GUI Task with the current state.

## Parameters

#### `transmissions`
Previously polled transmissions states.

#### `buzzerTime`
Uptime of the SportBuzzer when the buzzer was last pressed.

#### `redraw`
Indicates if the GUI needs to be redrawn.

## Return value
Pointer to a dynamic allocated GUITask which should run on the next cycle.