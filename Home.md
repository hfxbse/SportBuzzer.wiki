# SportBuzzer

Wireless time measurement with two buzzer buttons, which also work as a standalone.

## Table of contents

[Brief overview and schematics](https://github.com/StuBITtv/SportBuzzer/tree/master#sportbuzzer)

### Usage
* [Menu](https://github.com/StuBITtv/SportBuzzer/wiki/Usage:-Menu)
* [Stopwatch](https://github.com/StuBITtv/SportBuzzer/wiki/Usage:-Stopwatch)
* [Timer](https://github.com/StuBITtv/SportBuzzer/wiki/Usage:-Timer)
* [Channel selector](https://github.com/StuBITtv/SportBuzzer/wiki/Usage:-Channel-selector)

### Code *(WORK IN PROGRESS)*
* [`setup`](https://github.com/StuBITtv/SportBuzzer/wiki/Code:-setup)
* [`loop`](https://github.com/StuBITtv/SportBuzzer/wiki/Code:-loop)
* `Connection`
  * [`checkModuleResult`](https://github.com/StuBITtv/SportBuzzer/wiki/Code:-Connection::checkModuleResult)
  * [`testModule`](https://github.com/StuBITtv/SportBuzzer/wiki/Code:-Connection::testModule)
  * [`setup`](https://github.com/StuBITtv/SportBuzzer/wiki/Code:-Connection::setup)
  * [`handlePingSignals`](https://github.com/StuBITtv/SportBuzzer/wiki/Code:-Connection::handlePingSignals)
  * [`drawConnectionStatus`](https://github.com/StuBITtv/SportBuzzer/wiki/Code:-Connection::drawConnectionStatus)
* [`Signal`](https://github.com/StuBITtv/SportBuzzer/wiki/Code:-Signal)
* [`TransmissionStatus`](https://github.com/StuBITtv/SportBuzzer/wiki/Code:-TransmissionStatus)
* [`Transmissions`](https://github.com/StuBITtv/SportBuzzer/wiki/Code:-Transmissions)
  * [`poll`](https://github.com/StuBITtv/SportBuzzer/wiki/Code:-Transmissions::poll)
  * [`sendPing`](https://github.com/StuBITtv/SportBuzzer/wiki/Code:-Transmissions::sendPing)
  * [`getPingStatus`](https://github.com/StuBITtv/SportBuzzer/wiki/Code:-Transmissions::getPingStatus)
  * [`getPingResponseTime`](https://github.com/StuBITtv/SportBuzzer/wiki/Code:-Transmissions::getPingResponseTime)
  * [`getPingTime`](https://github.com/StuBITtv/SportBuzzer/wiki/Code:-Transmissions::getPingTime)
  * [`popReceivedPing`](https://github.com/StuBITtv/SportBuzzer/wiki/Code:-Transmissions::popReceivedPing)
  * [`sendPingResponse`](https://github.com/StuBITtv/SportBuzzer/wiki/Code:-Transmissions::sendPingResponse)
  * [`waitOnPing`](https://github.com/StuBITtv/SportBuzzer/wiki/Code:-Transmissions::waitOnPing)
  * [`sendStopwatchSignal`](https://github.com/StuBITtv/SportBuzzer/wiki/Code:-Transmissions::sendStopwatchSignal)
  * [`getStopwatchSignalTime`](https://github.com/StuBITtv/SportBuzzer/wiki/Code:-Transmissions::getStopwatchSignalTime)
  * [`sendTimerSignal`](https://github.com/StuBITtv/SportBuzzer/wiki/Code:-Transmissions::sendTimerSignal)
  * [`getTimerSignalTime`](https://github.com/StuBITtv/SportBuzzer/wiki/Code:-Transmissions::getTimerSignalTime)
  * [`getDurationTransmissionStatus`](https://github.com/StuBITtv/SportBuzzer/wiki/Code:-Transmissions::getDurationTransmissionStatus)
  * [`getTransmittedDuration`](https://github.com/StuBITtv/SportBuzzer/wiki/Code:-Transmissions::getTransmittedDuration)
  * [`sendDuration`](https://github.com/StuBITtv/SportBuzzer/wiki/Code:-Transmissions::sendDuration)
  * [`getDurationNumber`](https://github.com/StuBITtv/SportBuzzer/wiki/Code:-Transmissions::getDurationNumber)
  * [`getDurationSignal`](https://github.com/StuBITtv/SportBuzzer/wiki/Code:-Transmissions::getDurationSignal)
  * [`getLimitTransmissionStatus`](https://github.com/StuBITtv/SportBuzzer/wiki/Code:-Transmissions::getLimitTransmissionStatus)
  * [`getTransmittedLimit`](https://github.com/StuBITtv/SportBuzzer/wiki/Code:-Transmissions::getTransmittedLimit)
  * [`sendLimit`](https://github.com/StuBITtv/SportBuzzer/wiki/Code:-Transmissions::sendLimit)
  * [`getLimitNumber`](https://github.com/StuBITtv/SportBuzzer/wiki/Code:-Transmissions::getLimitNumber)
  * [`sendCancelSignal`](https://github.com/StuBITtv/SportBuzzer/wiki/Code:-Transmissions::sendCancelSignal)
  * [`getCancelNumber`](https://github.com/StuBITtv/SportBuzzer/wiki/Code:-Transmissions::getCancelNumber)
  * [`getCancelSignal`](https://github.com/StuBITtv/SportBuzzer/wiki/Code:-Transmissions::getCancelSignal)
* [`GUIInput`](https://github.com/StuBITtv/SportBuzzer/wiki/Code:-GUIInput)
  * [`poll`](https://github.com/StuBITtv/SportBuzzer/wiki/Code:-GUIInput::poll)
  * [`previous`](https://github.com/StuBITtv/SportBuzzer/wiki/GUIInput::previous)
  * [`next`](https://github.com/StuBITtv/SportBuzzer/wiki/GUIInput::next)
  * [`confirm`](https://github.com/StuBITtv/SportBuzzer/wiki/GUIInput::confirm)
* `GUITask`
  * [`update`](https://github.com/StuBITtv/SportBuzzer/wiki/Code:-GUITask::update)
* [`Button`](https://github.com/StuBITtv/SportBuzzer/wiki/Code:-Button)
  * [`Button` _(Constructor)_](https://github.com/StuBITtv/SportBuzzer/wiki/Code:-Button::Button)
  * [`released`](https://github.com/StuBITtv/SportBuzzer/wiki/Code:-Button::released)