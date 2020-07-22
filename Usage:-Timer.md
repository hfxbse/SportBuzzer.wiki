# Timer
Used to measure how long it took before buzzer was pressed again. Then this result gets
subtracted from the limit. If the limit was not exceeded, the time will be positive, else
negative.

## Actions
* **Start the timer:**
  Press the buzzer while the timer is not running. Either buzzer will start the timer, as 
  long both buzzers are in the same wireless channel, both are within the timer mode, and 
  no timer is running already.

* **Stop the timer:**
  Press the buzzer while the timer is running. Either buzzer will stop the timer, 
  as long both buzzers are in the same wireless channel, and both are within the timer mode.

* **Cancel the timer:** Press the confirm button while the timer is running. Either 
  buzzer will cancel the timer, as long both buzzers are in the same wireless channel, 
  and the cancel option is shown.

  For the cancel option to show up, the buzzer needs to know that the timer is running, 
  which is not the case when the other buzzer started the timer, but either no wireless 
  connection was established, or the other buzzer was not within the timer mode.

  The cancel option will replace the exit option as long as the timer is running.

* **Switching selection between options:** Pressing either the previous button or the next button
  will switch the selected option, as long as no timer is running, and the buzzer does not
  know if a timer is running on the other buzzer within the same wireless channel.

* **Change the time limit:** Press the confirm button while the time limit option is selected
  to start editing the first digit of the time limit. To lower the digit press the previous button, 
  to increase the digit press the next button. Press the confirm button to confirm the digit 
  and move to the next one. The limit will get applied after you confirmed the last digit, or 
  when the buzzer gets hit.

  The limit will get synchronized with the other buzzer within the same wireless channel when the 
  timer is started or stopped, and after you confirmed the last digit and no timer is running on
  the other buzzer.

* **Exit the mode:** Press the confirm button while the exit option is selected. The exit option will
  only be visibly if there is no timer running, or the buzzer does not know if a timer is running on the
  other buzzer within the same wireless channel. If there is only a cancel option, a timer is still 
  running and needs to be stopped before exiting.

## Limits
The maximal time limit you can set is 9 hours, 59 minutes, and 59 seconds due to the input. A time limit less
than 1 second will automatically set to 1 second. 

The duration between start and stop of the timer only can exceed the time limit by less than 24 days. 

To make sure everything works as expected **the buzzers should be turned 
on no more than the maximal expected duration subtracted from 49 days**. A restarted after 48 days should 
be sufficient for the most cases.