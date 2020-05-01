The entire point of a REST API is to return data to the caller. This section shows how the values returned from handlers are used to build a response.

Returning Content
=================
The return value of the handler is used to build the response returned to the caller. In the simple case, the value is used to populate the body of the response.

Returning a String
------------------
The simplest way to return content in a response is to return a string from the handler:

```kotlin
get("/foo") { req ->
    "hello, world!"
}
```

The body of a response to a GET request to the `/foo` endpoint contains "hello, world!".

Note: The block defining the handler is a lambda. In Kotlin, lambdas do not require the `return` keyword to return a value. The return value of the block is the last value in the block.

Returning an Object
===================
In many APIs the response body contains structured data representing a domain object, for example a person or an order. This must be converted to a string before it can be returned in the response, but doing the same conversion in every handler would be tedious. 

Therefore a handler can return a value of any type and it will be automatically serialised to a string before being returned in the response. The method of serialisation depends on the type of the return value and the content type of the response.

Note: the default serialisation behaviour can be changed or removed. See the documentation on [[filters|Filters]] for details.

### JSON
The default content type of APIs defined with API Gateway is JSON, and Osiris follows this convention. Therefore if a handler returns an object other than a string or a byte array it is converted to JSON. This works for standard data structures such as maps and lists:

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
class Order(val id: Long, val customerName: String, val productId: Long)
```
and the following handler
```kotlin
get("/foo") { req ->
    Order(123, "Alice", 234)
}
```
The response body would contain
```json
{
  "id": 123,
  "customerName": "Alice",
  "productId": 234
}
```
Note: If the content type is changed from the default (`application/json`) then values are not automatically converted to JSON. See [Controlling-Response-Headers] for details of controlling the response headers including the content type.

### Binary Data

If a handler returns a `ByteArray` it is returned as binary data in the response body. Behind the scenes it is serialised to a Base64 string and returned to API Gateway. API Gateway converts it back to binary before returning it to the caller.

If you want to return binary data from your endpoints then API Gateway must know which MIME types should be treated as binary. Most of the common binary MIME types are automatically treated as binary. 

If you need to return binary data that is not one of these types then you must add your type to the list of MIME types that are treated as binary. This is done using the `binaryMimeTypes` property of the `ApplicationConfig`. See [here](Deploying-an-API#Application-Configuration) for details.

Controlling Response Headers
============================
In the preceding examples the handler returned an object that is used to populate the response body. But there has been no mention of the response status or response headers. 

In fact, if the handler returns an object the status is 200 (OK) and the `Content-Type` header is `application/json`. No other headers are populated.

The `Response` Class
--------------------
If the handler needs to use a non-default value for the status or populate the response headers it can return a `Response`. A response contains the status code, a map of headers and the body. The body can be an object of any type, and it is automatically converted in the same way as an object returned directly from a handler.

Building a Response
-------------------
A response is built using a `ResponseBuilder`. A builder can be obtained from the `responseBuilder` function on the request passed to a handler:

```kotlin
post("/orders") { req ->
    // Create a new order from the data in the request
    val orderId = createOrder(...)
    val body = ...
    // Return a response with the location
    req.responseBuilder()
        .status(201)
        .header("Location", "https://example.com/orders/$orderId")
        .build(body)
}
```
The response builder returned by `responseBuilder` is already populated with the default response headers so the caller only needs to specify the headers that are not included by default or where the default value needs to be overwritten.

Note: The default set of response headers only includes `Content-Type` = `application/json`. The defaults can be changed using [[filters|Filters]].
