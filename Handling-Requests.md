There are two distinct parts to the definition of an endpoint. 

The first part is the function call that defines the route, for example `get("/foo")`. This defines an endpoint at the path `/foo` that responds to HTTP GET requests. 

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

The body of a response to a GET request to the `/foo` endpoint contains "hello, world!".

Note: The block defining the handler is a lambda. In Kotlin, lambdas do not require the `return` keyword to return a value. The return value of the block is the last value in the block.

## Returning an Object

The default content type of APIs defined with API Gateway is JSON, and Osiris follows this convention. Therefore if a handler returns an object other than a string it is converted to JSON. This works for standard data structures such as maps and lists:

```kotlin
get("/foo") { req ->
    listOf(
        mapOf("name" to "Bob", "age" to 54),
        mapOf("name" to "Trevor", "age" to 27))
}
```

Returns the JSON

````json
[
  {
    "name": "Bob",
    "age": 54
  },
  {
    "name": "Trevor",
    "age": 27
  }
]
````
This also works for classes. Given the following class:

```kotlin
class Order(val id: Long, val customerName: String, val productId: Long, val quantity: Int)
```
and the following handler
```kotlin
get("/foo") { req ->
    Order(123, "Alice", 234, 9)
}
```
The response body would contain
```json
{
  "id": 123,
  "customerName": "Alice",
  "productId": 234,
  "quantity": 9
}
```

## Returning Binary Data

If a handler returns a `ByteArray` it is serialised to a Base64 string. API Gateway converts it back to binary before returning it to the caller.

# Controlling Response Headers

# Request Parameters

# The Request Body
