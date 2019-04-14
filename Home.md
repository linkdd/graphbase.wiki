# Introduction

Graphbase is a distributed graph oriented database built on top of a the [Riak](https://docs.riak.com/riak/kv/latest/index.html) distributed Key-Value store.

Each node of the cluster expose an HTTP API providing the following features:

 - external authentication through the ``REMOTE_USER`` HTTP header whose value maps to a Graphbase user name
 - [Prometheus](https://prometheus.io/) metrics exporter, exposing metrics from the whole cluster
 - POST endpoint allowing to send requests using the Graphbase DSL

# Index

 - [[HTTP API Reference]]
 - [[How To: DSL]]
 - [[Data Model]]
 - [[Metadata and ACLs]]