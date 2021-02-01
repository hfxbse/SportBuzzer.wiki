# `GUIInput`

## Tasks
* Abstracting hardware implementations of input actions.

* Saving previous polled input states.

## Members
* Related to the input action previous.
  * `previousButton`\
    Hardware interface for button representing the previous input.

  * `previousState`\
    Last polled interface state.

* Related to the input action next.
  * `nextButton`\
    Hardware interface for button representing the next input.

  * `nextState`\
    Last polled interface state.

* Related to the input action confirm.
  * `confirmButton`\
    Hardware interface for button representing the confirm input.

  * `confirmState`\
    Last polled interface state.