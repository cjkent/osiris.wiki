There are two distinct parts to the definition of an endpoint. 

The first part is the function call that defines the route, for example `get("/foo")`, defining an endpoint at the path `/foo` that responds to HTTP GET requests. 

The seconds part is the code that gets executed when a request is received. This is the block passed to the `get` method:

```kotlin
get("/foo") { req ->
    // Code in here is executed when a request is received for the endpoint
}
```
This code block is referred to as the "handler".

# Returning Content

The return value of the handler is used to build the response returned to the caller.