- Router object is an isolated instance of middleware and routes
- Router behaves like middleware, can be used as an argument in app.use()
- Once there is a router object, middleware and HTTP methods can be used
Example code:
// invoked for any requests passed to this router
router.use(function (req, res, next) {
  // .. some logic here .. like any other middleware
  next()
})

// will handle any request that ends in /events
// depends on where the router is "use()'d"
router.get('/events', function (req, res, next) {
  // ..
})