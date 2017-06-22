Almost any useful API will need to use external components to do its job, for example a data store or a message publisher. The obvious place to put these components so they are available to the handlers might seem to be the `ApiDefinition`. However, there is a reason that this would not work.

An `ApiDefinition` is created in two different places. Obviously an `ApiDefinition` instance must be created to provide the `Api` used when the application is running. But an API definition must also be created when deploying to API Gateway.

If the components were properties of the API definition then you would be creating database connections and message publishers when running a Maven deployment from your development machine.

# Providing Components Using `ApiComponents`

The solution to this problem is provided by the `ApiComponents` interface. When defining an API using the `api` function, the caller must provide a `KClass` object representing a subtype of `ApiComponents`. At runtime an instance of this class is created and its properties are available in the handlers. But at deployment time no instance is required as the handlers are not executed.

This is best demonstrated with an example:

```kotlin
class MyComponents(val dataStore: DataStore, val messagePublisher: MessagePublisher) : ApiComponents

class MyApiDefinition : ApiDefinition<MyComponents> {

    override val api = api(TestComponents::class) {

        get("/orders/{orderId}") { req ->
            val orderId = req.pathParams["orderId"]
            dataStore.loadOrderDetails(orderId)
        }

        post("/orders") { req ->
            val order = createOrder(req.body)
            dataStore.saveOrderDetails(order)
            messagePublisher.publish(order)
        }
    }
}
```