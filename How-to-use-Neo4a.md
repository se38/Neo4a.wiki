Work in process!


## Usage (as of version 1.0)

The following excamples are taken from the Neo4j tutorial and are "translated" into ABAP

# Create nodes

``` 
    "*--- points to the Neo4j DB host ---*
    DATA(neo4a) = NEW zcl_neo4a( '192.168.38.52' ).

    TYPES: BEGIN OF ty_actor,
             name TYPE string,
           END OF ty_actor,
           BEGIN OF ty_movie,
             title TYPE string,
           END OF ty_movie.

    DATA(actor) = VALUE ty_actor( name = 'Tom Hanks' ).
    DATA(movie) = VALUE ty_movie( title = 'Sleepless IN Seattle' ).

    TRY.

        DATA(node_actor) = neo4a->create_node(
                       i_properties = actor
                       i_label      = 'Actor'
                   ).

        DATA(node_movie) = neo4a->create_node(
                       i_properties = movie
                       i_label      = 'Movie'
                   ).

      CATCH zcx_neo4a INTO DATA(n4a_ex).
        WRITE:/ n4a_ex->get_text( ).
        RETURN.
    ENDTRY.
```

Result: two nodes
![](http://se38.info/neo4a_wiki/neo4a-1.PNG)

# Create a relationship between the two nodes

```
    DATA(neo4a) = NEW zcl_neo4a( '192.168.38.52' ).

    TRY.

        DATA(node_actor) = neo4a->get_node( 1 ).
        DATA(node_movie) = neo4a->get_node( 2 ).

        DATA(relationship) = node_actor->create_relationship(
                         i_type         = 'acted_in'
                         i_to_node      = node_movie
                     ).

      CATCH zcx_neo4a INTO DATA(n4a_ex).
        WRITE:/ n4a_ex->get_text( ).
        RETURN.
    ENDTRY.
```

Result: the two nodes are connected
![](http://se38.info/neo4a_wiki/neo4a-2.PNG)
