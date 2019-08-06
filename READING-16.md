- Node.js core API is based on asynchronous event-driven architecture
- All objects that emit events are members of EventEmitter class. These objects expose an eventEmitter.on() function that allows one or more functions to be attached to named events emitted by the object.
- When the EventEmitter object emits an event, all of the functions attached to that specific event are called synchronously. All values returned by the called listeners are ignored and will be discarded.

Future reference: https://medium.com/technoetics/node-js-event-emitter-explained-d4f7fd141a1a
https://alligator.io/nodejs/event-driven-programming/