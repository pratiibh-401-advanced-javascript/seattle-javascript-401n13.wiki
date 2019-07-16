- Routing refers to how the endpoints of an application will respond to client requests
- Routing will be defined using Express methods that correspond to HTTP methods
- Examples of route methods: 
// GET method route
app.get('/', function (req, res) {
  res.send('GET request to the homepage')
})

// POST method route
app.post('/', function (req, res) {
  res.send('POST request to the homepage')
})

- Route path will define endpoints at which requests can be made
- Handy sidenotes: 
* The characters ?, +, *, and () are subsets of their regular expression counterparts. The hyphen (-) and the dot (.) are interpreted literally by string-based paths.

* If you need to use the dollar character ($) in a path string, enclose it escaped within ([ and ]). For example, the path string for requests at “/data/$book”, would be “/data/([\$])book”.

- Route parameters are URL segments used to catch values at position specified in URL.  For example:
* Route path: /users/:userId/books/:bookId
Request URL: http://localhost:3000/users/34/books/8989
req.params: { "userId": "34", "bookId": "8989" }

- To define routes, specify the parameters in the path of the route



