Most real-world applications must be deployed to multiple environments. For example development, test and production. There are three different ways to do this with Osiris:

  * Using API Gateway [stages](https://docs.aws.amazon.com/apigateway/latest/developerguide/how-to-deploy-api.html)
  * Deploying multiple separate copies of the application in the same AWS account
  * Deploying a separate copy of the application for each environment across multiple AWS accounts

API Gateway Stages
==================
A "stage" in API Gateway is a deployed snapshot of an API. It is common practice to have a stage for each environment. 

Each stage can define can define its own set of environment variables, known as stage variables. The stage name and stage variables are passed to the lambda in the request. This allows the same lambda code to use different resources in each stage. For example, the name of the database tables or messaging topics could be provided using stage variables.

The stage name and variables are in the `Request` passed to the handler. They can be accessed using the extension properties `stageName` and `stageVariables` defined in the AWS module.

In Osiris, stages are defined in the `ApplicationConfig`. There must be a property called `config` in the `core` module that defines the configuration. `ApplicationConfig` has a property called `stages` containing a list of `Stage` instances. There must be at least one stage. The configuration generated when an empty project is created contains two stages, "dev" and "prod".

```kotlin
val config = ApplicationConfig(
    applicationName = "my-app",
    lambdaMemorySizeMb = 512,
    lambdaTimeout = Duration.ofSeconds(10),
    stages = listOf(
        Stage(
            name = "dev",
            description = "Development stage",
            deployOnUpdate = true,
            variables = mapOf(
                "VAR1" to "devValue1",
                "VAR2" to "devValue2"
            )
        ),
        Stage(
            name = "prod",
            description = "Production stage",
            deployOnUpdate = false,
            variables = mapOf(
                "VAR1" to "prodValue1",
                "VAR2" to "prodValue2"
            )
        )
    )
)
```

Each stage contains a stage name, description, a map of stage variables (possibly empty) and a flag called `deployOnUpdate`. See below for details of `deployOnUpdate`.

A disadvantage of this approach is that the same lambda function potentially runs in every stage at some point in its lifetime. This means it must have sufficient permissions to access the resources belonging to each environment, for example database tables. This means that a coding error in the development environment has the potential to affect production resources.

Deploying Stages
----------------
When an Osiris application is deployed to AWS for the first time, all stages are deployed. This is required by API Gateway; it is not possible to have a stage that doesn't point to a working API.

The `deployOnUpdate` flag controls whether a stage is deployed when the application is deployed again. For development stages this is probably what you want. Whenever you run `mvn deploy` the changes will immediately be available in the development API. For production stages it is likely that `deployOnUpdate` should be `false`. Normally the changes would be tested in the other environments before being manually deployed to production.

Multiple Applications
=====================
The Osiris Maven and Gradle plugins have a parameter `environmentName`. If this is set then the environment name is used to generate the name of the CloudFormation stack and the S3 buckets. For example, for an application named `my-app` with an environment name of `dev`, the CloudFormation stack would be named `my-app-dev` and the S3 buckets would be named `my-app.static-files.dev` and `my-app.code.dev`. This means that there will be a different, independent set of resources for each environment.

The name of the CloudFormation stack can be controlled if the generated name is not suitable. It is specified in the Maven or Gradle plugin configuration with a property called `stackName`.

The environment name is available in the CloudFormation templates as `${environmentName}`. This allows you to include the environment name in database tables, messaging topics, security policies and anything else defined in the CloudFormation template.

The environment name is also available to the code in an environment variable called `ENVIRONMENT_NAME`.

Multiple Applications, One Account
----------------------------------
Deploying a copy of the application for each environment has the advantage of keeping each environment completely separate. The development code can be granted permission to access the development resources and nothing else, reducing the chances of a coding or configuration error affecting the production environment.

### Maven
The environment name can be set in the pom file using Maven profiles or it can be specified on the command line when deploying.

#### Using a Property
The environment name can be specified on the command line using the property `osiris.environmentName`. For example:

```
mvn deploy -Dosiris.environmentName=dev
```

This would deploy the application to the "dev" environment.

#### Using Profiles
Maven profiles can be defined that set the property with the name of the environment:

```xml
<profiles>
    <profile>
        <id>development</id>
        <activation>
            <activeByDefault>true</activeByDefault>
        </activation>
        <properties>
            <osiris.environmentName>dev</osiris.environmentName>
        </properties>
    </profile>
    <profile>
        <id>production</id>
        <properties>
            <osiris.environmentName>prod</osiris.environmentName>
        </properties>
    </profile>
</profiles>
```

This command will use the Maven profile named "development" and deploy to an environment named "dev"

```
mvn deploy -P development
```

The "development" profile is active by default, so this will also deploy to "dev":

```
mvn deploy
```

This will use the Maven profile named "production" and deploy to an environment named "prod"

```
mvn deploy -P production
```

### Gradle
The environment name can be set using a project property. The property can be set when running the build and used in the build script to set `environmentName` in the Osiris plugin configuration. In this example a property named `env` is used to set the environment name. If `env` is not specified the environment name defaults to `dev`.

```groovy
osiris {
    rootPackage = 'com.example.app'

    if (project.hasProperty('env')) {
        environmentName = project.env
    } else {
        environmentName = 'dev'
    }
}
```

The property is specified on the command line when running the build:

```
gradle deploy -Penv=prod
```

Multiple Applications, Multiple Accounts
========================================
Deploying separate copies of the application to different accounts is the safest way to manage multiple environments. With this setup it is very unlikely that an error in code, configuration or in the AWS console in one environment would affect another environment.

When deploying to an environment with this setup it is necessary to set both the environment name and the matching AWS account. It is possible to do this using a property for the environment and system properties for the AWS account (using `AWS_PROFILE`). However this is potentially error-prone and it would be easy to accidentally deploy the development resources to the production account or vice versa.

Maven
-----
When using Maven, a better way to manage the environment and AWS profile together is using Maven profiles. Osiris provides properties for both of them:

  * `osiris.environmentName`
  * `osiris.awsProfile`

Maven profiles can be defined that set properties for each environment. This example assumes profiles in `~/.aws/credentials` named `dev-account` and `prod-account`:

```xml
<profiles>
    <profile>
        <id>development</id>
        <activation>
            <activeByDefault>true</activeByDefault>
        </activation>
        <properties>
            <osiris.environmentName>dev</osiris.environmentName>
            <osiris.awsProfile>dev-account</osiris.awsProfile>
        </properties>
    </profile>
    <profile>
        <id>production</id>
        <properties>
            <osiris.environmentName>prod</osiris.environmentName>
            <osiris.awsProfile>prod-account</osiris.awsProfile>
        </properties>
    </profile>
</profiles>
```

This command will use the Maven profile named "development" and deploy to an environment named "dev"

```
mvn deploy -P development
```

The "development" profile is active by default, so this will also deploy to "dev":

```
mvn deploy
```

This will use the Maven profile named "production" and deploy to an environment named "prod"

```
mvn deploy -P production
```

Gradle
------

The environment and profile names can be set using a project property. The property can be set when running the build and used in the build script to set `environmentName` and `awsProfile` in the Osiris plugin configuration. 

In this example a property named `env` is used to choose the environment and profile names. If `env` is not specified the environment name defaults to `dev`. This example assumes profiles in `~/.aws/credentials` named `dev-account` and `prod-account`:

```groovy
osiris {
    rootPackage = 'com.example.app'

    if (!project.hasProperty('env') || project.env == 'dev') {
        environmentName = 'dev'
        awsProfile = 'dev-account'
    } else if (project.env == 'prod') {
        environmentName = 'prod'
        awsProfile = 'prod-account'
    } else {
        throw new InvalidUserDataException("Unknown environment ${project.env}")
    }
}
```

The property is specified on the command line when running the build:

```
gradle deploy -Penv=prod
```
