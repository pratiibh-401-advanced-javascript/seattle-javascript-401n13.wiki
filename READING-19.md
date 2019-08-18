- Socket.IO allows you to “namespace” your sockets, which essentially means assigning different endpoints or paths.
- This is a useful feature to minimize the number of resources
- We call the default namespace / and it’s the one Socket.IO clients connect to by default, and the one the server listens to by default
- This namespace is identified by io.sockets or simply io:

 // the following two will emit to all the sockets connected to `/`

 io.sockets.emit('hi', 'everyone');

 io.emit('hi', 'everyone'); // short form


- Each namespace emits a connection event that receives each Socket instance as a parameter

 io.on('connection', function(socket){

   socket.on('disconnect', function(){ });

 });


- future reference: https://socket.io/docs/rooms-and-namespaces/


