Creating a Project
==================
Osiris includes a Maven archetype - a template used to generate projects. The generated project includes an example application and the Maven configuration needed to build and deploy it.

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
The `core` module contains the code that is deployed to AWS. It contains a file `ApiDefinition.kt` that defines an example REST API. This demonstrates many of the features of Osiris and is a useful place to start when learning how to use it.

All dependencies of the `core` module are included in the jar that is uploaded to AWS.

The `local-server` Module
-------------------------
The `local-server` module contains the code and dependencies needed to run the application on a local machine. In contains a file `Main.kt` with a `main` function that starts a local [[Jetty|https://www.eclipse.org/jetty/]] server that serves the application.

The local server code is in a separate module to avoid uploading Jetty and all its dependencies to AWS.

Building and Deploying the Project
==================================
Before deploying the project, ensure your AWS credentials are configured and the necessary environment variables are set. See [[here|Getting-Started#requirements]] for details.

Change into the project directory (which has the same name as the `artifactId` you entered above) and execute:

```
mvn deploy
```

This builds the project and deploys the application to AWS. You should see output ending with something like this:

```
[INFO] my-app ........................................ SUCCESS [  1.042 s]
[INFO] my-app-core ................................... SUCCESS [01:03 min]
[INFO] my-app-local-server ........................... SUCCESS [  1.860 s]
[INFO] ------------------------------------------------------------------------
[INFO] BUILD SUCCESS
[INFO] ------------------------------------------------------------------------
[INFO] Total time: 01:06 min
[INFO] Finished at: 2018-03-24T11:22:49Z
[INFO] Final Memory: 46M/439M
[INFO] ------------------------------------------------------------------------
```

Scroll the terminal up and you should see some lines similar to this:

```
[INFO] Deployed to stage 'dev' at https://iogf3pnsmb.execute-api.eu-west-1.amazonaws.com/dev/
[INFO] Deployed to stage 'prod' at https://iogf3pnsmb.execute-api.eu-west-1.amazonaws.com/prod/
```

The REST API is now live at the URL shown in the output, `https://iogf3pnsmb.execute-api.eu-west-1.amazonaws.com/dev/` in the example above. 

Paste this into a browser, replacing `iogf3pnsmb` with the value from your terminal, and press enter. 

```
https://iogf3pnsmb§.execute-api.eu-west-1.amazonaws.com/dev/helloworld
```

You should see some JSON containing "hello, world!" in the browser.

The deployment process uses AWS CloudFormation to define the resources needed by the API as a single, atomic unit (known as a CloudFormation "stack"). The resources should not be edited or deleted individually using the AWS consoles for the resources (for example the API Gateway console or the Lambda console). This will confuse CloudFormation and cause subsequent updates to fail.

Updating the Application
------------------------
When any of the code has changed, run `mvn deploy` again and the changes will be deployed.

Deleting the Application
------------------------
The whole application can be deleted in a single operation via the CloudFormation console. Delete the stack whose name is the same as the `artifactId` of the project.

Running a Local Server
======================
The application can also be run in a local server using Maven or in an IDE for debugging. The local server is only intended for development and testing as it has no support for authentication and authorisation.

Run a Local Server in an IDE
----------------------------
Run the `main` function in `Main.kt` in the `local-server` module.

Run a Local Server with Maven
-----------------------------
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
22:13:07.338 INFO  [main] ws.osiris.localserver - Server started at http://localhost:8080/
```

Navigate to `http://localhost:8080/helloworld` in a browser and should should see a JSON message containing "hello, world!".
