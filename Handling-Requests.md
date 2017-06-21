There are two distinct parts to the definition of an endpoint. 

The first part is the function call that defines the route, for example `get("/foo")`. This defines an endpoint at the path `/foo` that responds to GET requests. 

The second part is the code that gets executed when a request is received. This is the block passed to the `get` method:

```kotlin
get("/foo") { req ->
    // Code in here is executed when a request is received for the endpoint
}
```
This code block is referred to as the "handler". A handler block has a single parameter, normally called `req`. This is a `Request` object and it contains the data provided by the called that made the HTTP request. It contains:

* Request Headers
* Path parameters
* Query string parameters
* The request body (for POST and PUT requests)

# Request Parameters

# Request Body
