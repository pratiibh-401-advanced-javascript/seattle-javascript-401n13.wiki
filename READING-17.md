- Node.js core API is based on asynchronous event-driven architecture in which certain kind of objects called emitters periodically emit events that cause listener objects to be called.
- By default, all listeners attached to a particular event object are called by the EventListener object synchronously in the order in which they are registered or attached to the event object.

- Event-Driven Programming is a logical pattern that we can choose to confine our programming within to avoid issues of complexity and collision.
- Example of Event-Driven Programming: 
Every time you interact with a webpage through it’s user interface, an event is happening. When you click a button a click event is triggered. When you press a key a keydown event is triggered. These events have associated functions that, when triggered, are executed to make a change to the user interface in some way.

reference: https://medium.com/technoetics/node-js-event-emitter-explained-d4f7fd141a1a
https://alligator.io/nodejs/event-driven-programming/