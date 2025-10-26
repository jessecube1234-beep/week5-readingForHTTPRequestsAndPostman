# week5-readingForHTTPRequestsAndPostman

## Questions and Answers
  1. What are the 4 most common METHODs or TYPEs of HTTP Requests?
  A: .get, .post, .put, and .delete
  2. Which type of requests usually DOES NOT modify data?
  A: .get requests
  3. Which type of request usually changes or updates data on the server?
  A: .post for new resources on a server and .put for existing resources
  4. What are Collections used for in Postman?
  A: Managing sets of similar API requests
  5. Name three kinds of objects you can GET from PokeApi. For example "abilities"
  A: abilities, pokemon species, and types
  6. What METHOD did they use for the yoda translator API?
  A: .post
  7. What data needs to be sent to the yoda translator in the BODY of the request?
  A:
  ```json
  {
  "text": "Your sentence here"
  }
  ```
  9. How is TCP used in HTTP requests?
  A: TCP helps make sure the request to the server and the server’s response get delivered and in the right order.
  10. What is the purpose of the DNS server?
  A: The DNS server helps my browser find websites by turning urls like google.com into the actual IP addresses.
  11. What do the status codes 200, 404 signify?
  A: 200: request was received and the data was sent back. 404: server couldnt find what was requested.
