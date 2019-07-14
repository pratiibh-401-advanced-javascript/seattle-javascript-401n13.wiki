Middleware functions modify request and response objects and pass them down the chain of middleware functions.

They are able to perform these tasks:

- execute code

- modify request + responses

- end request/response cycle

- trigger the next middleware function in queue.

The following types of middleware can be handled by Express:

- application-level middleware

- router-level middleware

- error handling middleware

- built-in middleware

- third-party middleware