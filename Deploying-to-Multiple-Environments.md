Most real-world applications must be deployed to multiple environments. For example development, test and production. There are three different ways to do this with Osiris:

  * Using API Gateway [stages](https://docs.aws.amazon.com/apigateway/latest/developerguide/how-to-deploy-api.html)
  * Deploying multiple separate copies of the application in the same AWS account
  * Deploying a separate copy of the application for each environment across multiple AWS accounts

API Gateway Stages
==================
A "stage" in API Gateway is a deployed snapshot of an API. It is common practice to have a stage for each environment. 

Each stage can define can define its own set of environment variables, known as stage variables. The stage name and stage variables are passed to the lambda in the request. This allows the same lambda code to use different resources in each stage. For example, the name of the database tables or messaging topics could be provided using stage variables.

In Osiris, stages are defined in the `ApplicationConfig`. There must be a property called `config` in the `core` module that defines the configuration. `ApplicationConfig` has a property called `stages` containing a list of `Stage` instances. There must be at least one stage. The configuration generated when an empty project is created contains two stages, "dev" and "prod".

Each stage contains a stage name, description, a map of stage variables (possibly empty) and a flag called `deployOnUpdate`. See below for details of `deployOnUpdate`.

Deploying Stages
----------------
When an Osiris application is deployed to AWS for the first time, all stages are deployed. This is required by API Gateway; it is not possible to have a stage that doesn't point to a working API.

The `deployOnUpdate` flag controls whether a stage is deployed when the application is deployed again. For development stages this is probably what you want. Whenever you run `mvn deploy` the changes will immediately be available in the development API. For production stages it is likely that `deployOnUpdate` should be `false`. Normally the changes would be tested in the other environments before being manually deployed to production.

TODO permissions - same lambda accessing resources in multiple stages so not terribly safe

Multiple Applications, One Account
==================================


Multiple Applications, Multiple Accounts
========================================
