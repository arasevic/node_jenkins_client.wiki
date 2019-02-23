# Configuration of Services

## Jenkins

Install [RabbitMQ Build Trigger Plugin](https://wiki.jenkins.io/display/JENKINS/RabbitMQ+Build+Trigger+Plugin). This will also install [RabbitMQ Consumer Plugin](https://wiki.jenkins.io/display/JENKINS/RabbitMQ+Consumer+Plugin) as a dependency.

In each job, the post-build actions should be:
 1. Archive any artifacts we want to keep (logs, scores, anything else we built and need after the job finishes).
 2. Publish the build results to RabbitMQ. The exchange name should be `amq.topic`, the routing key should be whatever you configured in the RabbitMQ section below.

I *think* these are run in order, so the order is important, since the RabbitMQ message needs to include the artifact information.

## RabbitMQ

The default administrator username and password are both `guest`.

In RabbitMQ, you will need to create a queue and a routing key. The queue is created under the "Queues" tab. Under "Exchanges", select the `amq.topic` exchange and configure a new binding. The target should be the queue you created, and the routing key can be whatever you like. Using the same name as the queue is a reasonable idea. No arguments need to be provided, as far as I can tell (things seem to work fine without arguments).

## node_jenkins_client

See [default.yml](../../blob/devel/default.yml) for an example of configuration. A configuration file is passed to the node app as the optional command line argument to [bin/node_jenkins_client](../../blob/devel/bin/node_jenkins_client).

