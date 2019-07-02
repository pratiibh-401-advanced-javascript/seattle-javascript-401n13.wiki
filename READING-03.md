Synchronous programming model is one where things happen one at a time.
Functions performing long-running actions will cause any other function after to be delayed until it has finished.

Asynchronous programming model is one where multiple things are allowed to happen at the same time.
After an action is started, program will continue to run.
An approach to this style of programming is to let slow-action functions have an extra argument which is called a callback function.

fs.WriteFile(file,data,[options], callback)
will write data to file asynchronously, and will replace the file if it already exists.

future values, promise values