Almost any useful API will need to use external components to do its job, for example a data store or a message publisher. The obvious place to put these components so they are available to the handlers might seem to be the `ApiDefinition`. However, there is a reason that this would not work.

An `ApiDefinition` is created in two different places. Obviously an `ApiDefinition` instance must be created to provide the `Api` used when the application is running. But an API definition must also be created when deploying to API Gateway.

If the components were properties of the API definition then you would be creating database connections and message publishers when running a Maven deployment from your development machine.