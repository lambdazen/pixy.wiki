This page takes you through a series of example queries with a graph representing a portion of the Kennedy family tree. Every vertex in the graph is a person with properties 'name', 'sex', 'nickname' (optional), 'born' and 'died' (optional). The edges of the graph are labeled 'father', 'mother' or 'wife' representing the corresponding relationship. 

For example, the vertex with the name "John Fitzgerald Kennedy, Sr." will have 
- an outgoing 'father' edge to the vertex with the name "Joseph Patrick Kennedy, Sr.",
- an outgoing 'mother' edge to the vertex with the name "Rose Elizabeth Fitzgerald", and
- an outgoing 'wife' edge from the vertex with the name "Jacqueline Lee Bouvier". 

## Getting started with the Gremlin shell

- Install gremlin-groovy-2.4.0 from the [Gremlin downloads page](https://github.com/tinkerpop/gremlin/wiki/Downloads)
- Explode the contents of [this zip file] to the lib/ folder in your Gremlin installation. 
- Move/rename/remove the JARs with SLF4J bindings, viz. slf4j-log4j12-1.7.2.jar, logback-classic-0.9.30.jar.bak, logback-core-0.9.30.jar.bak. This step is to prevent DEBUG messages from being printed on the Gremlin shell.
- Explode the contents of [this zip file] to a folder such as C:/temp.

Now you should be able to start gremlin.bat or gremlin.sh from gremlin-groovy-2.4.0/bin. 

## Setting up the environment

Once you start the Gremlin shell, you should see something like this:

```
C:\gremlin-groovy-2.4.0\bin>gremlin.bat

         \,,,/
         (o o)
-----oOOo-(_)-oOOo-----
gremlin>
```

The first couple of commands will import classes from Pixy and Bitsy. 

```
gremlin> import com.lambdazen.bitsy.BitsyGraph;
...
gremlin> import com.lambdazen.pixy.*;
...
```

Now, you can load the Bitsy database with the Kennedy family tree. 

```
gremlin> g = new BitsyGraph(java.nio.file.Paths.get('C:/temp/kennedy'))
==>bitsygraph[C:\temp\kennedy]
```

That's it for the database. To set up Pixy, you run the following command:

```
gremlin> GremlinGroovyPipeline.class.metaClass.pixy { PixyTheory pt, String query, String... args -> pt.makePipe(query, args).pixyStep(delegate) }
==>null
```

The above code adds a new step called 'pixy' to the standard Gremlin pipeline. This is the only point of integration between Pixy and Gremlin. In the future, this will be made simpler using the new Gremlin.use() feature. 

At this point, we can start writing rules and queries. 


