MediatR is a popular library in the .Net ecosystem that allows a clean approach in the send commands e events between components. He is responsible to make calls between classes, a component sends one message for a mediator, that so is responsible to forward that message to the correct receiver.

## Why to use?
* Decoupling: Components does not need to know about each other. Offers independence.
* Legibility: Centralize the communication logic.
* Scalability: Allow create new features without modifying many classes.
* Maintenance: Facilitate future changes