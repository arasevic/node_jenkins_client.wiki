# Design Ideas

These are things that need to be hashed out, but do not yet reach the level of actionable issues. The goal is for ideas to coalesce here, then migrate to issues (here or on [Trello](https://trello.com/b/DsIZvO6k/jenkins-rmq-client)) and eventually the [[Documentation]] pages. Discussion of these ideas can take place on the `umdcs-submitserver-v2` Slack, in the `#node_jenkins_client` channel.

## Logic Flow

 1. Listen on a RabbitMQ queue for "job finished" messages from Jenkins.
 1. Parse those messages.
 1. Pull any more data/metadata we need from Jenkins.
 1. Store what we need to in PostgreSQL.

## Questions

### What do we store in PostgreSQL?

Are we going to leave Jenkins artifacts on disk and store paths in the DB?

Are we going to store the artifacts themselves in the DB?

For Jenkins artifacts, are we going to provide raw output from public tests? If we're serving artifacts from disk, will private test results potentially be exposed through manually composed test result queries? Will students be able to see other students' results?

### How do we store artifacts in PostgreSQL?

If artifacts are less than 1GB, we can put them in a table in a `BYTEA` column.

If artifacts are larger than that, but less than 4TB, we can store them as `BLOB`s, and stash the `OID` in a table.

### How are we representing test results?

We presumably need public and private tests. What about release tests?

We need some kind of standardized test output format from jobs running on Jenkins. How does this need to be configured? Are we going to process existing submit server configurations and create a compliance shim?

If we have, say, a single test script that outputs a CSV line, is there a good way to separate out which tests are public, private, or whatever? Will these need to be split up instead, so that we can easily differentiate? How will our frontend know what to display (eg, we see "10" for a test -- is that 10/10, 10/100, 10/50?)

### What visibility does the Jenkins backend have to students?

Will Jenkins be visible externally, or will it be co-hosted with our submit server, listening only on loopback?

