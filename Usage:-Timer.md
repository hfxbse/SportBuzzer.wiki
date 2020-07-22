# Timer
Used to measure how long it took before buzzer button was pressed again. Then this result gets
subtracted from the limit. If the limit was not exceeded, the time will be positive, else
negative.

## Actions
* **Start the timer:**
  Press the buzzer button while the timer is not running. Either buzzer button will start the timer, as 
  long both SportBuzzers are in the same wireless channel, both are within the timer mode, and 
  no timer is running already.

* **Stop the timer:**
  Press the buzzer button while the timer is running. Either buzzer button will stop the timer, 
  as long both SportBuzzers are in the same wireless channel, and both are within the timer mode.

* **Cancel the timer:** Press the confirm button while the timer is running. Pressing the confirm 
  button on either SportBuzzer will cancel the timer, as long both SportBuzzers are in the same wireless 
  channel, and the cancel option is shown.

  For the cancel option to show up, the SportBuzzer needs to know that the timer is running, 
  which is not the case when the other SportBuzzer started the timer, but either no wireless 
  connection was established, or the other SportBuzzer was not within the timer mode.

  The cancel option will replace the exit option as long as the timer is running.

* **Switching selection between options:** Pressing either the previous button or the next button
  will switch the selected option, as long as no timer is running, and the SportBuzzer does not
  know if a timer is running on the other SportBuzzer within the same wireless channel.

* **Change the time limit:** Press the confirm button while the time limit option is selected
  to start editing the first digit of the time limit. To lower the digit press the previous button, 
  to increase the digit press the next button. Press the confirm button to confirm the digit 
  and move to the next one. The limit will get applied after you confirmed the last digit, or 
  when the buzzer button gets hit.

  The limit will get synchronized with the other SportBuzzer within the same wireless channel when the 
  timer is started or stopped, and after you confirmed the last digit and no timer is running on
  the other SportBuzzer.

* **Exit the mode:** Press the confirm button while the exit option is selected. The exit option will
  only be visibly if there is no timer running, or the SportBuzzer does not know if a timer is running on the
  other SportBuzzer within the same wireless channel. If there is only a cancel option, a timer is still 
  running and needs to be stopped before exiting.

## Limits
The maximal time limit you can set is 9 hours, 59 minutes, and 59 seconds due to the input. A time limit less
than 1 second will automatically set to 1 second. 

The duration between start and stop of the timer only can exceed the time limit by less than 24 days. 

To make sure everything works as expected **the SportBuzzer should be turned 
on no more than the maximal expected duration subtracted from 49 days**. A restarted after 48 days should 
be sufficient for the most cases.