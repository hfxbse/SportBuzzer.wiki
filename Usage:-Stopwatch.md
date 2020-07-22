# Stopwatch
Used to measure how long it took before the buzzer button was pressed again. 

## Actions
* **Start the stopwatch:** 
  Press the buzzer button while the stopwatch is not running. Either buzzer button will start
  the stopwatch, as long both SportBuzzers are in the same wireless channel, both are 
  within the stopwatch mode, and no stopwatch is running already.

* **Stop the stopwatch:** 
  Press the buzzer button while the stopwatch is running. Either buzzer button will stop the stopwatch,
  as long both SportBuzzer are in the same wireless channel, and both are within the stopwatch mode.

* **Cancel the stopwatch:** 
  Press the confirm button while the stopwatch is running. Pressing the confirm button on either SportBuzzer
  will cancel the stopwatch, as long both SportBuzzers are in the same wireless channel, and the cancel 
  option is shown. 

  For the cancel option to show up, the SportBuzzer needs to know that the stopwatch is running, which is not the
  case when the other SportBuzzer started the stopwatch, but either no wireless connection was established, or the
  other SportBuzzer was not within the stopwatch mode.

  The cancel option will replace the exit option as long as the stopwatch is running.

* **Exit the mode:**
  Press the confirm button while the stopwatch is not running, and the SportBuzzer does not know if a stopwatch
  is running on the other SportBuzzer within the same wireless channel. An option to exit should be shown. If 
  there is only a cancel option, a stopwatch is still running and needs to be stopped before exiting.

## Limits
The maximal duration between start and stop of the stopwatch needs to be less than 49 days. 

To make sure everything works as expected **the SportBuzzer should be turned on no more than the 
maximal expected duration subtracted from 49 days**. A restarted after 48 days should be sufficient 
for the most cases.