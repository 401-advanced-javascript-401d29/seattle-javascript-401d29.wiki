# Event Driven Applications

Resource - [Node.js Event Emitter Explained](https://medium.com/technoetics/node-js-event-emitter-explained-d4f7fd141a1a)

Node.js core API is based on asynchronous event-driven architecture in which certain kind of objects called emitters periodically emit events that cause listener objects to be called.

All objects that emit events are members of EventEmitter class. These objects expose an eventEmitter.on() function that allows one or more functions to be attached to named events emitted by the object.

When the EventEmitter object emits an event, all of the functions attached to that specific event are called synchronously. All values returned by the called listeners are ignored and will be discarded.

The listener can be invoked only once using eventEmitter.once() method while every time the event is emitted using eventEmitter.on() method:

Resource - [Event Driven Programming in Node.js](https://alligator.io/nodejs/event-driven-programming/)