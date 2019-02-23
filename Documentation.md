# Configuration of Services

## Jenkins

Install [RabbitMQ Build Trigger Plugin](https://wiki.jenkins.io/display/JENKINS/RabbitMQ+Build+Trigger+Plugin). This will also install [RabbitMQ Consumer Plugin](https://wiki.jenkins.io/display/JENKINS/RabbitMQ+Consumer+Plugin) as a dependency.

In each job, the post-build actions should be:
 1. Archive any artifacts we want to keep (logs, scores, anything else we built and need after the job finishes).
 2. Publish the build results to RabbitMQ. The exchange name should be `amq.topic`, the routing key should be whatever you configured in the RabbitMQ section below.

I *think* these are run in order, so the order is important, since the RabbitMQ message needs to include the artifact information.

## RabbitMQ

**TBD**

