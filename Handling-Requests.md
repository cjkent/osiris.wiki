There are two distinct parts to the definition of an endpoint. 

The first part is the function call that defines the route, for example `get("/foo")`, defining an endpoint at the path `/foo` that responds to HTTP GET requests. 

The second part is the code that gets executed when a request is received. This is the block passed to the `get` method:

```kotlin
get("/foo") { req ->
    // Code in here is executed when a request is received for the endpoint
}
```
This code block is referred to as the "handler".

# Returning Content

The return value of the handler is used to build the response returned to the caller. In the simple case, the value is used to populate the body of the response.

## Returning a String

The simplest way to return content in a response is to return a string from the handler:

```kotlin
get("/foo") { req ->
    "hello, world!"
}
```

The response body from the `/foo` endpoint contains "hello, world!".

Note: The block defining the handler is a lambda. In Kotlin, lambdas do not require the `return` keyword to return a value. The return value of the block is the last value in the block.

## Returning an Object

## Returning Binary Data

## Returning a `Response`

# Request Parameters

# The Request Body
