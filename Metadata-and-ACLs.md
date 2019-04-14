# Introduction

To every database system, there is some metadata to store. In Graphbase, they are stored in a graph with the id ``system`` called the **metagraph**.

At this point of the development, here is a list of its content:

## User Nodes

 - ID: ``user_<UserName>``
 - Properties:
    - ``{kind, register}`` : ``user``
    - ``{name, register}`` : ``<UserName>``

## Graph Nodes

 - ID: ``graph_<GraphId>``
 - Properties:
    - ``{kind, register}`` : ``graph``
    - ``{graph_id, register}`` : ``<GraphId>``

## ACL Edges

 - ID: ``acl_<Access>_<UserName>``
 - Source node: ``<User>``
 - Properties:
    - ``{kind, register}`` : ``acl``
    - ``{access, register}`` : ``<Access>``
