# High level explanation
## What are blue/green deployments?
Blue/green deployment is a technique for releasing applications by shifting traffic between two identical environments running different versions of the application. This type of deployments are used to deploy software updates with less risk by creating two separate environments, blue and green. Where “Blue” is the current running version of your application and “Green” is the new version of your application which you will deploy. 

The par excellence way to reduce the downtime of the services in a deployment, is that at the time of deployment, another different service/environment (Green) is created, keeping the previous environment/service (Blue) for the real users and this new environment/service (Green) is used to test its correct operation. Once it has been validated, you can gradually reroute the traffic, so the traffic of real users could be redirected to this new environment/service, becoming the valid one (Blue) with near zero downtime, removing the old one and leaving the environment/service (Green) empty while waiting for a new deployment. 

![](https://d2908q01vomqb2.cloudfront.net/1b6453892473a467d07372d45eb05abc2031647a/2017/06/30/0617_bluegreenecs_1-245x300.png)

## Why do we need a blue/green deployment?
Our objective is to achieve a zero downtime every time our application is updated, this means that when changing from one version of our app into another version we do not lose any request. This is possible with a blue/green deployment as we can have an environment where our application is currently running and another environment where the testing of the new version is done, and whenever this new version is ready just reroute the traffic from one environment to the other. 

For example, imagine that we are using images inside a container which represent different version of our application (appA, appB), we would have our appA running (Blue) and appB in testing (Green), and whenever our appB is ready for launching we should be able to change our load balancer to point at appB and start running this new version (Blue) with a nearly zero downtime so nobody notices that the application has been down.  

# The solution
In this section we will take a look at the tools that AWS provides us in order to create our blue/green deployment. With AWS we can operationalize our blue/green deployments by using an Amazon ECS, an Application Load Balancer and target groups. 

Amazon ECS has integrated blue/green deployments into the Amazon ECS Console Service Creation Wizard. We will be creating services with blue/green deployment types, and use CodeDeploy to route and deploy traffic in the Amazon ECS cluster when an update in the service is done. 

## Prerequisites
* Docker installed
* Docker images which we will be using as different versions
* An Amazon ECR repository with at least two images
* An ECS cluster
* The image repository and the cluster must have been created in the same region

## Step 1: Creating the necessary roles
In order to be able to create our blue/green deployment we will need to create two new roles.

### ecsCodeDeployRole
We will be using this role when creating the `Code Deploy Application` and the `Target Groups`.

Head into the IAM service and into the Roles section, here click on the `Create role` button.

Click on the `CodeDeploy` service and in the `CodeDeploy - ECS` use case:

![](https://user-images.githubusercontent.com/83341103/121161993-cbabc100-c84d-11eb-8250-65adf8981b64.PNG)

Now head over to the next section where it should find the policy for us, so lets continue to the next section.

> ℹ️ There is no need to add anything on the `Tags` section, but we will be adding the following tags to everything we do in order to have all our work together:

![](https://user-images.githubusercontent.com/83341103/121162898-a10e3800-c84e-11eb-8965-662ba9aa8876.PNG)

In the last section we will set the name `ecsCodeDeployRole` and click on `Create role`.

### ecsTaskExecutionRole
This role will be used when defining the `Task Definition`.

Head into IAM service and into Roles section, here click on the `Create role`button.

Here click on the `Elastic Container Service` service and the `Elastic Container Service Task` use case:

![](https://user-images.githubusercontent.com/83341103/121165418-8b017700-c850-11eb-977b-7d5faf44c0ae.PNG)

Now just as we did before add the tag if you feel it is necessary and add the role name `ecsTaskExecutionRole`.

## Step 2: Creating the Application Load Balancer
In the AWS management console navigate into the `EC2` service and into `Load Balancer` under the `Load Balancing` section.

1. Click on the `Create load Balancer` button.
2. Chose `Application Load Balancer`.
3. Fill in the following data:
   * In **Name** under **Basic Configuration** specify the name of your load balancer and leave the other options as 
     default.
   * In the **Listener** section add a new listener and choose `HTTP` as the protocol and `8080` as the load balancer port.
   * Under **Availability Zones** choose your VPC and two public subnets.
   * Under the **Tags** section add the same tag as before when creating the roles.

You should end up with something similar to this:

![](https://user-images.githubusercontent.com/83341103/121168301-1419ad80-c853-11eb-9a8d-e6f9559c2518.PNG)

4. Head into the `Configure Security Groups` and create a new security group:
   * Assign the **Security group name** that you desire.
   * Add a new rule and set the Port range `8080` and the source to `Anywhere`.
5. Under `Configure Routing` section enter the name of the new target group, and change the **Target type** to `IP`:

![](https://user-images.githubusercontent.com/83341103/121169890-c8680380-c854-11eb-93ca-49e29d1c4928.PNG)

6. Skip the `Register Targets` section.

7. In the `Review` section click on the `Create` button.

## Step 3: Creating the ECS task definition
Navigate into the `ECS` service and click on the `Task Definitions` section.

1. Click on the `Create new Task Definition` button.

2. Choose `FARGATE` and click on the `next step` button.

3. 

## Step 4: Creating the ECS service

## Step 5: Updating the ECS service to the new version