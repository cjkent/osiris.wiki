If the code in a handler or a filter throws an exception it is caught and a response is returned with an HTTP status describing the error. The following exception types and statuses are supported by the default error handling:

Exception Type | HTTP Status | HTTP Status Name
---|---|---
`IllegalArgumentException` | 400 | Bad Request
`DataNotFoundException` | 404 | Not Found
`ForbiddenException` | 403 | Forbidden
`HttpException` | Taken from exception | Taken from exception
All other exceptions | 500 | Server Error

# `HttpException`

The class `HttpException` is an abstract exception type that includes an HTTP status. All subtypes of `HttpException` are caught and converted by Osiris. If you need to define an exception that maps to an HTTP status that is not in the table above then the easiest approach is to subclass `HttpException`.

# Arbitrary Exception Types

The mapping of arbitrary exception types to HTTP statuses can be done using [[filters|Filters]]. A higher-level way do do it might be provided in future.

# Logging Exceptions

If an exception is handled by Osiris and mapped to a response status then it is not logged. If you wish to log these exceptions then this can be done using a filter:

```kotlin
filter { req, handler ->
    try {
        handler(req)
    } catch(e: Exception) {
        log.info("Exception handled", e)
        // This will be handled by the default Osiris error handler
        throw e
    }
}
```