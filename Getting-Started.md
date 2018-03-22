Requirements
============
1) An AWS account
1) An AWS user with administrator permissions. See [here](http://docs.aws.amazon.com/IAM/latest/UserGuide/getting-started_create-admin-group.html)
1) AWS user credentials. See [here](http://docs.aws.amazon.com/sdk-for-java/v1/developer-guide/credentials.html#credentials-default)
1) AWS configuration file specifying the region. See [here](https://docs.aws.amazon.com/sdk-for-java/v1/developer-guide/setup-credentials.html)
1) Software
    1) JDK8
    1) Maven

Maven is required because Osiris provides a Maven archetype (project template) to create new projects and a Maven plugin to deploy to AWS.

It should be fairly straightforward to integrate the deployment with other build systems and this may be implemented in a future release.

Creating a Project
==================
Osiris includes a Maven archetype - a template used to build projects including an example API definition and the Maven configuration needed to build and deploy the API.

Execute the following command in a terminal:

```
mvn archetype:generate -DarchetypeGroupId=ws.osiris -DarchetypeArtifactId=osiris-archetype -DarchetypeVersion=0.9.0
```

You will be prompted four times:

1) Enter the `groupId` for the project, for example `com.example.app`
2) Enter the `artifactId` for the project, for example `example-api`
3) Press enter to accept the default suggestion for the package name
4) Type "y" and press enter to generate the project

The generated project contains two modules: `core` and `local-server`.

The `core` Module
-----------------
The `core` module contains the code that is deployed to AWS. It contains a file `ApiDefinition.kt` that defines an example API. This API demonstrates many of the features of Osiris and is a useful place to start when learning how to use it.

All dependencies of the `core` module are included in the jar that is uploaded to AWS.

The `local-server` Module
-------------------------
The `local-server` module contains the code and dependencies needed to run the application on a local machine. In contains a file `Main.kt` with a `main` function that starts a local [[Jetty|https://www.eclipse.org/jetty/]] server that serves the application.

The local server code is in a separate module to avoid uploading Jetty and all its dependencies to AWS.

Building and Deploying the Example API
======================================
Change into the project directory (which has the same name as the `artifactId` you entered above) and execute:

```
mvn deploy
```

This builds the project and deploys the API to AWS. You should see output ending with something like this:

```
[INFO] Creating Lambda function 'example-api'
[INFO] Creating REST API 'example-api'
[INFO] Deploying REST API 'example-api' to stage 'dev'
[INFO] API 'example-api' deployed to https://sqonja0nh2.execute-api.eu-west-1.amazonaws.com/dev/
[INFO] ------------------------------------------------------------------------
[INFO] BUILD SUCCESS
[INFO] ------------------------------------------------------------------------
[INFO] Total time: 43.445 s
[INFO] Finished at: 2017-06-04T19:53:18+01:00
[INFO] Final Memory: 95M/743M
[INFO] ------------------------------------------------------------------------
```

The API is now live at the URL shown in the output, `https://sqonja0nh2.execute-api.eu-west-1.amazonaws.com/dev/` in the example above. Paste this into a browser, append `helloworld` to the URL and press enter. You should see some JSON containing "hello, world!" in the browser.

The deployment process uses AWS CloudFormation to define the resources needed by the API as a single, atomic unit (known as a CloudFormation "stack"). The resources should not be edited or deleted individually using the AWS consoles for the resources (for example the API Gateway console or the Lambda console). This will confuse CloudFormation and cause subsequent updates to fail.

Updating the Application
------------------------
When any of the code has changed, run `mvn deploy` again and the changes will be deployed.

Deleting the Application
------------------------
The whole application can be deleted in a single operation via the CloudFormation console. Delete the stack whose name is the same as the `artifactId` of the project.

Running a Local Server
======================
The API can also be run in a local server using Maven or in an IDE for debugging. The local server is only intended for development and testing as it has no support for authentication and authorisation.

Run a Local Server in an IDE
============================
Run the `main` function in `Main.kt` in the `local-server` module.

Run a Local Server with Maven
=============================
Build and install the project:

```
mvn install
```

Change into the `local-server` directory and run the local server:

```
mvn exec:exec
```

You should see a message similar to:

```
22:13:07.338 INFO  [main] i.g.cjkent.osiris.localserver - Server started at http://localhost:8080/
```

Navigate to `http://localhost:8080/helloworld` in a browser and should should see a JSON message containing "hello, world!".

Example Projects
================
There is a GitHub repository named [osiris-examples](https://github.com/cjkent/osiris-examples) containing multiple projects built with Osiris. Each project shows how to do a commoon task with Osiris. The examples include:

  * Creating and using a DynamoDB database
  * Authorisation
  * Using Java for the application logic
  * Creating and using other AWS resources
  * Accepting and returning binary data
