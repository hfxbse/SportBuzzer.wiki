# Stopwatch
Used to measure how long it took before the buzzer was pressed again.

## Actions
* **Start the stopwatch:** 
  Press the buzzer while the stopwatch is not running. Either buzzer will start
  the stopwatch, as long both buzzers are in the same wireless channel, both are 
  within the stopwatch mode, and no stopwatch is running already.

* **Stop the stopwatch:** 
  Press the buzzer while the stopwatch is running. Either buzzer will stop the stopwatch,
  as long both buzzers are in the same wireless channel, and both are within the stopwatch mode.

* **Cancel the stopwatch:** 
  Press the confirm button while the stopwatch is running. Either buzzer will cancel the
  stopwatch, as long both buzzers are in the same wireless channel, and the cancel option is shown. 

  For the cancel option to show up, the buzzer needs to know that the stopwatch is running, which is not the
  case when the other buzzer started the stopwatch, but either no wireless connection was established, or the
  other buzzer was not within the stopwatch mode.

  The cancel option will replace the exit option as long as the stopwatch is running.

* **Exit the mode:**
  Press the confirm button while the stopwatch is not running, and the buzzer does not know if a stopwatch
  is running on the other buzzer within the same wireless channel. An option to exit should be shown. If 
  there is only a cancel option, a timer is still running and needs to be stopped before exiting.