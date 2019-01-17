A VPC is a private network inside the AWS network containing only resources owned by your AWS account. See [here](https://aws.amazon.com/vpc/) for more details.

Some AWS resources can only be deployed inside a VPC, for example RDS database clusters. If you need to access a resource in a VPC from your Osiris application code then the Osiris lambda function must be deployed in the same VPC. 

There are two approaches when using Osiris with a VPC - deploying to an existing VPC or creating a VPC as part of the Osiris application.

Deploying Osiris to an Existing VPC
===================================
If you need to deploy an Osiris application in an existing VPC (for example your account's default VPC) then the VPC details must be configured in your [application configuration](Deploying-an-API.md#Application-Configuration).

The `ApplicationConfig` class has a property `vpcConfig` of type `VpcConfig`. The `VpcConfig` class contains a list of IDs of the VPC subnets in which the lambda should be deployed and the security groups to which it requires access. There must be at least one subnet and one security group.

For example:

```kotlin
val config = ApplicationConfig(
    ...
    vpcConfig = VpcConfig(
        subnetIds = listOf(
            "subnet123",
            "subnet245"
        ),
        securityGroupIds = listOf(
            "securityGroupABC",
            "securityGroupCDE"
        )
    )
)
```

Creating a VPC in an Osiris Application
=======================================
TODO

Cold Starts in a VPC
====================
The so-called "cold start problem" is the delay that occurs when a new instance of the lambda function must be created to handle a request. It is described in more detail [here](Keep-Alive.md).

When the lambda is deployed inside a VPC this problem is much worse. This can randomly add a delay of several seconds to the time it takes to handle a request. For this reason it isn't recommended to use lambdas in a VPC for interactive web apps that need to be responsive. This is likely to be less of a problem for REST APIs that are invoked programmatically.

AWS have stated that they're planning to fix this issue in Q1 2019 after which lambdas in a VPC should start as quickly as any other lambda.
