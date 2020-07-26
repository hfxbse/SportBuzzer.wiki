# `Transmissions`

## Tasks
* Sending signals between SportBuzzers.

* Parsing received signals from the other SportBuzzer.

## Members
* `transmissionTimeout`\
  Time limit before a transmission times out.

* `module`\
  Wireless transceiver used to communicate between SportBuzzers.

* Related to ping signals
  * `pingStart`\
  Uptime of the SportBuzzer when the last ping request was send.

  * `pingResponseTime`\
  Duration before the last ping request finished.

  * `receivedPingCount`\
  Count of received ping requests.

  * `pingTimeout`\
  Transmission timeout limit at the time as the last ping request was send.

  * `pingStatus`\
  Status of the last ping request.

* `stopwatchTime`\
  Uptime when the last stopwatch signal was received.

* `timerTime`\
  Uptime of the SportBuzzer when the last timer signal was received.

* Related to received cancel signals
  * `receivedCancelCount`\
    Count of received cancel signals. Used to differentiated between cancel signals.

  * `cancelSignal`\
    Last received cancel signal.

* Related to duration transmission
  * `durationTransmissionStatus`\
    Status of the last received duration.

  * `transmittedDurationBytes`\
    Currently amount of received bytes from the duration.

  * `receivedDurationCount`\
    Count of received durations. Used to differentiated between durations.

  * `transmittedDuration`\
    Received duration from the transmission.
    
  * `durationTransmissionStart`\
    Uptime of the SportBuzzer when the duration transmission started.

  * `timeSignal`\
    Last signal that indicated the start of the duration transmission.

* Related to time limit transmission
   * `limitTransmissionStatus`\
    Status of the last received time limit.

  * `transmittedLimitBytes`\
    Currently amount of received bytes from the time limit.

  * `receivedLimitCount`\
    Count of received time limits. Used to differentiated between time limits.

  * `transmittedLimit`\
    Received time limit from the transmission. Is negative when the limit edited manual.
    
  * `limitTransmissionStart`\
    Uptime of the SportBuzzer when the time limit transmission started.
