APIs defined with Osiris are deployed to AWS using a Maven plugin. The plugin is named `osiris-maven-plugin`. The easiest way to set up Maven is to use the Osiris archetype when creating the project. 

The project created by the archetype contains a `pom.xml` file with configuration for the Osiris plugin, as well as en example API definition that can be immediately deployed to AWS and demonstrates a lot of the features of Osiris. See [[getting started|Getting Started]] for more details.

# Requirements for Deployment

In order to deploy an API to AWS, the minimum requirement is an AWS account with the credentials set up so they can be read by Maven.

1) An AWS account. See [here](https://aws.amazon.com/account/)
1) An AWS user with administrator permissions. See [here](http://docs.aws.amazon.com/IAM/latest/UserGuide/getting-started_create-admin-group.html)
1) AWS user credentials. See [here](http://docs.aws.amazon.com/sdk-for-java/v1/developer-guide/credentials.html#credentials-default)
 
# Deploying an API

An API is deployed to AWS using the `deploy` goal in Maven. The example API in the project created by the Osiris Maven archetype can be immediately deployed to AWS with the following command:

```
mvn deploy
```
This builds the project, creates the artifacts needed for deployment and deploys the API to AWS.

Note: If you have multiple AWS profiles in your credentials file you can deploy using a non-default profile if you specify the profile name as a property:

```
mvn deploy -DawsProfile=myProfileName
``` 

# Plugin Parameters

The plugin configuration contains a number of parameters used when deploying the API to AWS Lambda and API Gateway.

```xml
<plugin>
    <groupId>io.github.cjkent.osiris</groupId>
    <artifactId>osiris-maven-plugin</artifactId>
    <version>0.1</version>
    <configuration>
        <apiName>example-api</apiName>
        <region>eu-west-1</region>
        <apiDefinitionClass>com.example.ExampleApiDefinition</apiDefinitionClass>
        <componentsProviderClass>com.example.ExampleComponentsImpl</componentsProviderClass>
        <deploymentStage>dev</deploymentStage>
        <environmentVariables>
            <EXAMPLE_ENVIRONMENT_VARIABLE>Bob</EXAMPLE_ENVIRONMENT_VARIABLE>
        </environmentVariables>
    </configuration>
    ...
</plugin>
```
