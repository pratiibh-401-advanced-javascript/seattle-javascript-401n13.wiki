- Basic access authentication is a way for HTTP user agents to provide a username and password when making a request
- No confidentiality protection is provided for the transmitted credentials
Protocol for server side:
- Server must respond appropriately to unauthenticated requests
- Server should return a response with header that contains a HTTP 401 Unauthorized status and a WWW-Authenticate field
- WWW-Authenticate Field constructed like:
WWW-Authenticate: Basic realm="User Visible Realm"
- Server can choose to include the charset parameter:
WWW-Authenticate: Basic realm="User Visible Realm", charset="UTF-8"
Protocol for client side:
- User wants to send authentication credentials to the server, then use the Authorization field (constructed as follows):
1. The username and password are combined with a single colon (:). This means that the username itself cannot contain a colon.
2. The resulting string is encoded into an octet sequence. The character set to use for this encoding is by default unspecified, as long as it is compatible with US-ASCII, but the server may suggest use of UTF-8 by sending the charset parameter.
3. The resulting string is encoded using a variant of Base64.
4. The authorization method and a space (e.g. "Basic ") is then prepended to the encoded string.
