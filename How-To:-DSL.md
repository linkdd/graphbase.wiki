# Introduction

A Graphbase request is a pipeline where each statement acts on two scopes:

 - the local scope
 - the response scope, that will be returned to the client

See [example](#example).

# Statements

| Statement | Description |
| --------- | ----------- |
| Assignment | Add a new entry in the local scope |
| Yield | Copy an entry from the local scope to the response scope |
| Function call | Call a function without modifying any scope |

Each statement is terminated by ``;``.

See: [assignment](#assignment), [yield](#yield), [function call](#function-call)

## Assignment

Syntax: ``<variable name> = <expression>``

See: [variable name](#variable-name), [expression](#expression)

## Yield

Syntax: ``yield(<variable name>)``

See: [variable name](#variable-name)

## Function call

Syntax: ``<identifier>( [ <param list> ] )``

Where ``param list`` is a comma (``,``) separated list of this syntax: ``<identifier> = <expression>``.

See: [identifier](#identifier), [expression](#expression)

*NB: The identifier must be a valid function name, see [this list](#function-list).*

## Identifier

Syntax: ``/^[a-z][a-ZA-Z0-9_]$/``

## Expression

Either:
 - [variable name](#variable-name)
 - [constant](#constant)
 - [list](#list)
 - [tuple](#tuple)
 - [function call](#function-call)

## Variable Name

Syntax: ``/^[A-Z][a-ZA-Z0-9_]$/``

## Constant

| Type | Syntax |
| ---- | ------ |
| boolean | ``true`` or ``false`` |
| decimal | ``2.3`` |
| integer | ``42`` |
| string | ``"hello world"`` |

## List

Syntax: ``[ <elements> ]``

Where ``elements`` is a comma (``,``) separated list of either:

 - an [expression](#expression)
 - an [identifier](#identifier)

## Tuple

Syntax: ``{ <elements> }``

Where ``elements`` is a comma (``,``) separated list of either:

 - an [expression](#expression)
 - an [identifier](#identifier)

# Function List

| Function name | Arguments | Description |
| ------------- | --------- | ----------- |
| value | ``entities -> entity_list OR entity `` | Return the value of the entity/entities |
| graph | ``id -> string`` (optional) | Return a reference to a specific graph or a new one |
| node | ``graph -> entity``, ``id -> string`` (optional), ``kind -> string`` (optional) | Create a new node |
| nodes | ``graph -> entity``, ``rules -> filter_list`` (optional) | Filter graph nodes |
| edge | ``graph -> entity``, ``node -> entity``, ``id -> string`` (optional), ``relationship -> string`` | Create a new edge |
| edges | ``graph -> entity``, ``rules -> filter_list`` (optional) | Filter graph edges |
| walk | ``graph -> entity``, ``from -> filter_list`` (optional), ``via -> filter_list`` (optional), ``to -> filter_list`` (optional) | Walk from nodes (``from``), via edges (``via``), to nodes (``to``) |
| match | ``entity -> entity``, ``rules -> filter_list`` (optional) | Return ``true`` if entity matched filter |
| filter | ``entities -> entity_list`` (optional), ``rules -> filter_list`` (optional) | Return filtered set of entities |

# Example

```
Graph = graph(id="system");

Users = value(entities=nodes(
    graph=Graph,
    rules=[
        {property, {"kind", register}, {eq, "user"}}
    ]
));

ACLs = value(entities=filter(
    entities=edges(
        graph=Graph,
        rules=[
            {property, {"relationship", register}, {eq, "acl"}}
        ]
    ),
    rules=[
        {property, {"access", register}, {eq, "write"}}
    ]
));

Graph = value(entities=[Graph]);

yield(Users);
yield(ACLs);
yield(Graph);
```