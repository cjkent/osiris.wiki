Almost any useful API will need to use external components to do its job, for example a data store or a message publisher. The obvious place to put these components so they are available to the handlers might seem to be the `ApiDefinition`. However, there is a reason that this will not work.

An `ApiDefinition` is created in two different places. An `ApiDefinition` instance is needed to provide the `Api` used when the application is running. But an API definition must also be created when deploying to API Gateway, as the `Api` instance describes the API that is being deployed.

If the components were properties of the API definition then database connections and message publishers would be created when running a Maven deployment from your development machine.

# Using a `ComponentsProvider`

The solution to this problem is provided by the `ComponentsProvider` interface. When defining an API using the `api` function, the caller must provide a `KClass` object representing a subtype of `ComponentsProvider`. At runtime an instance of this class is created and its properties (the components) are available in the handlers. But at deployment time no instance is required as the handlers are not executed.

This is best demonstrated with an example:

```kotlin
// Class that implements ComponentsProvider and 
// exposes the components used by the handlers
class MyComponents(
    val dataStore: DataStore, 
    val messagePublisher: MessagePublisher
) : ComponentsProvider

class MyApiDefinition : ApiDefinition<MyComponents> {

    // Create an API whose handlers can access the 
    // properties of the MyComponents class
    override val api = api(MyComponents::class) {

        get("/orders/{orderId}") { req ->
            val orderId = req.pathParams["orderId"]
            // Use the property MyComponents.dataStore without qualifying it
            dataStore.loadOrderDetails(orderId)
        }

        post("/orders") { req ->
            val order = createOrder(req.body)
            // Use the properties MyComponents.dataStore and
            // MyComponents.messagePublisher without qualification
            dataStore.saveOrderDetails(order)
            messagePublisher.publish(order)
        }
    }
}
```
In technical terms, the components provider is the implicit receiver of the lambda expression that defines a handler.

# Creating Components

When an application is started, the components provider must be created by the library. There are two ways to do this.

## No-args Constructor

This simplest way is for the components provider class to provide a constructor with no parameters. This allows Osiris to create an instance of the provider and pass it to the handlers when handling requests.
 
The components provider must be able to read any configuration it requires when it is created. In AWS the configuration is normally provided using environment variables.

## Components Factory

A more flexible way to build the components provider is to define a `ComponentsFactory`. The factory must have a no-args constructor and is used to build the provider. This approach works better if you want to use a dependency injection library to build the components.

The factory must be able to read any configuration it requires when it is created. This is normally done using environment variables in AWS.
