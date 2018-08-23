When an HTTP request is received the AWS infrastructure must provide an instance of the Osiris lambda function to handle it. It is worth understanding a little about how this happens.

Lambda Lifecycle
================
When an application receives its first HTTP request there will be no lambda function instances available to handle it. When this happens the AWS infrastructure creates a new instance of the lambda function. Behind the scenes this starts a container, starts a Java VM and loads and instantiates the lambda code.

A lambda is not immediately destroyed when it finishes handling an HTTP request. The function instance is typically kept alive for at least a few minutes after it handles a request in case another request arrives and it can be reused.

Each instance of the lambda function can only handle one request at a time. If multiple HTTP requests are received at the same time then multiple lambda instances are created.

The Cold Start Problem
======================
Creating a new lambda instance can take some time. It can be as long as a second even for a very simple lambda function that uses the Java runtime. This delay can be noticeable to the user if the API is part of a web app. This is often referred to as the "cold start problem".

This problem can occur when an API is first deployed or when it has been idle for some time and all the lambdas have been destroyed. It can also happen when there is a surge in traffic to the API as there must be one lambda instance for each concurrent request.

If a request arrives and a lambda is available then a new instance doesn't need to be created. Requests handled by these "warm" lambda instances will be handled without any delay.

Keep-Alive
==========
A common solution to the cold start problem is to keep a pool of lambda instances available at all time. This ensures there is always a lambda available to handle each request as soon as it arrives.

This is done by periodically sending messages to each lambda that don't perform any action but prevent the lambda from getting cleaned up.

Osiris Keep-Alive Support
-------------------------
Osiris has built-in support for keep-alive. It is disabled by default. To enable it set the value of `keepAliveCount` in the `ApplicationConfig` to a value greater than zero.

`keepAliveCount` specifies the number of lambda functions that Osiris will keep alive at any time. This should be set to a value higher than the maximum number of concurrent HTTP requests in order to eliminate cold starts.

The `ApplicationConfig` includes two other fields related to keep-alive, `keepAliveInterval` and `keepAliveSleep`. These can be used to tune the keep-alive mechanism but the default values normally work nicely.
