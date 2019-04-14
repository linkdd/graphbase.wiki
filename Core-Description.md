# Introduction

Graphbase is a distributed graph oriented database built on top of a the [Riak](https://docs.riak.com/riak/kv/latest/index.html) distributed Key-Value store.

Each node of the cluster expose an HTTP API providing the following features:

 - external authentication through the ``REMOTE_USER`` HTTP header whose value maps to a Graphbase user name
 - [Prometheus](https://prometheus.io/) metrics exporter, exposing metrics from the whole cluster
 - POST endpoint allowing to send requests using the Graphbase DSL

# Data Model

## About Riak

With Riak, **keys** are grouped into **[buckets](https://docs.riak.com/riak/kv/2.2.3/learn/concepts/buckets/index.html)** and a bucket can have a [data type]().

Riak also provides [Conflict-Free Replicated Data Types](https://en.wikipedia.org/wiki/Conflict-free_replicated_data_type) ([for more informations](https://docs.riak.com/riak/kv/2.2.3/learn/concepts/crdts.1.html)), which Graphbase uses.

## Low-Level Entity

An entity has the following attributes:

 - a type, that will be the bucket name
 - a unique id, that will be the key inside that bucket
 - a value, that contains the [Riak map](https://docs.riak.com/riak/kv/2.2.3/learn/concepts/crdts.1.html#maps)

A reference to an entity is the binary form of the Erlang term ``{<entity id>, <entity type>}``.

The value of an entity is the last map value known by Riak, which means that every concurrent operation on a single entity converges to the same state.

**NB: Transactions involving multiple entities are not yet supported !**

A property of an entity is a typed key (``{Key, Type}``) in the entity value. The available types are:

 - map : Dict-like property value
 - set : Set-like property value
 - counter : Counter-like property value
 - flag : Boolean flag property value
 - register : Generic flag property value

## High-Level Entities

Built on top of the entity object, the *Graph*, *Node*, and *Edge* entities are the core framework of Graphbase.

### Graph Entity

The Graph entity has the following properties:

 - ``{nodes, set}`` : Set of node references
 - ``{edges, set}`` : Set of edge references

Its type is: ``graphs``.

### Node Entity

The Node entity is built from a Graph entity, and has the following properties:

 - ``{kind, register}`` : Node type

Its type is: ``<GraphId>_nodes``

### Edge Entity

The Edge entity is built from a Graph and a source Node, and has the following properties:

 - ``{node, register}`` : Reference to the source node
 - ``{relationship, register}`` : Edge type
 - ``{neighbors, set}`` : Set of node references that this edge is connected to

Its type is: ``<GraphId>_edges``.
