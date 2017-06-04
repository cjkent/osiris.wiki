In order to create an API, the minimum you must do is create in implementation of the interface `ApiDefinition`. It is a very simple interface with a single property containing the API

```kotlin
interface ApiDefinition<in T : ApiComponents> {
    val api: Api<T>
}
```

The type parameter and the `ApiComponents` interface can be safely ignored for now. The important thing is the `api` property. This contains our API - the paths, the HTTP methods, the authorisation required to invoke them and the code that runs to handle each request.

A `Api` is created by the `api` function in the package `io.github.cjkent.osiris.api`. This provides a DSL for defining the endpoints and the code that runs when they are invoked. The DSL is inspired by Sinatra and the many frameworks made in its image, such as Spark Java and Scalatra.

The simplest possible API definition looks something like this:

```kotlin
class MyApiDefinition : ApiDefinition<ApiComponents> {

    override val api = api(ApiComponents::class) {
        get("/helloworld") { req ->
            "hello, world!"
        }
    }
}
```

This defines a single endpoint at `/helloworld` that reponds to a GET request with the text "hello, world!".

TODO other methods, path params, request object, custom (non-200) responses, exception mapping, ApiComponents, automatic serialisation to JSON