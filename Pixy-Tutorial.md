This page takes you through a series of example queries with a graph representing a portion of the Kennedy family tree. Every vertex in the graph is a person with properties 'name', 'sex', 'nickname' (optional), 'born' and 'died' (optional). The edges of the graph are labeled 'father', 'mother' or 'wife' representing the corresponding relationship. 

For example, the vertex with the name "John Fitzgerald Kennedy, Sr." will have 
- an outgoing 'father' edge to the vertex with the name "Joseph Patrick Kennedy, Sr.",
- an outgoing 'mother' edge to the vertex with the name "Rose Elizabeth Fitzgerald", and
- an outgoing 'wife' edge from the vertex with the name "Jacqueline Lee Bouvier". 

## Getting started with the Gremlin shell

- Install gremlin-groovy-2.4.0 from the [Gremlin downloads page](https://github.com/tinkerpop/gremlin/wiki/Downloads)
- Explode the contents of [this zip file] to the lib/ folder in your Gremlin installation. 
- (Optional) Move/rename/remove the JARs with SLF4J bindings, viz. slf4j-log4j12-1.7.2.jar, logback-classic-0.9.30.jar, logback-core-0.9.30.jar. This step is to prevent DEBUG messages from being printed on the Gremlin shell.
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

## Hello father, hello son

You can start with the first PROLOG rule in Pixy which represents the father relationship. 

```
gremlin> pt = new PixyTheory('''father(Child, Father) :- out(Child, 'father', Father).''');
```

The above rule means that father(Child, Father) will be true if out(Child, 'father', Father) is true. We refer to this as out/3 to capture the arity of the relationship, i.e., the number of parameters, which is 3. out/3 is a predefined rule that corresponds to the Gremlin step 'out' and looks for a link with the label 'father' from the Child to the Father. 

A PixyTheory can contain any number of rules. These rules form the *domain model* for the graph database. In this case, we are defining a simple domain model with the rule 'father'. As we go down the section, we will layer on more and more rules to define complex relationships. 

Now, we can run our first query to find out "Who is the father of JFK Sr?".

```
gremlin> g.V('name', 'John Fitzgerald Kennedy, Sr.').pixy(pt, 'father($, &)').name
==>Joseph Patrick Kennedy, Sr.
```

The first part of the gremlin expression g.V('name', '...') creates a pipe that outputs the vertex for JFK Sr. The Pixy query is the second step named 'pixy' that takes two parameters, viz. the PixyTheory that we defined above, and a query 'father($, &)'. The term '$' refers to the input of the pipe and the term '&' refers to the output of the pipe. The query 'father($, &)' means "match the first parameter of the father relationship to the input and send the second parameter as the output". In other words, "find out who is the father". The last part of the query gets the name of the father, which is Joseph Patrick Kennedy, Sr. 

The queries in Pixy can work in reverse as well. To find out the children of JFK Sr, you can run the following query:

```
gremlin> g.V('name', 'John Fitzgerald Kennedy, Sr.').pixy(pt, 'father(&, $)').name
==>John Fitzgerald Kennedy, Jr.
==>Caroline Bouvier Kennedy
```

The only thing that changed is the input and the output. In this query we are saying match the input to the second parameter, which is the father, and send the second parameter as the output. This returns JFK Sr.'s children defined in the database as JFK Jr. and Caroline. 

## The execution plan

You can look at the execution plan for each query using the toString() method on the pipe. Here's the execution plan for the first 'Hello father' query. 

```
g.V('name', 'John Fitzgerald Kennedy, Sr.').pixy(pt, 'father($, &)').name.toString()
==>[GremlinStartPipe, GraphQueryPipe(has,vertex), IdentityPipe, 
    VertexQueryPipe(out,[father],vertex), PropertyPipe(name)]
```

As you can see the final pipeline is made up of the Gremlin and Pixy portions. The Pixy portion includes the "VertexQueryPipe(out,[father],vertex)" which looks for the out edge named 'father' from the vertex representing JFK Sr. 

What about the 'Hello son' query? Its execution plan looks like this:

```
g.V('name', 'John Fitzgerald Kennedy, Sr.').pixy(pt, 'father(&, $)').name.toString()
==>[GremlinStartPipe, GraphQueryPipe(has,vertex), IdentityPipe, 
    VertexQueryPipe(in,[father],vertex), PropertyPipe(name)]
```

As you can see, Pixy automatically converted the query to an 'in' step in Gremlin because the Father is 'bound' but Child is not bound in father(Child, Father). Throughout the tutorial, we will keep peeking into the execution plans. 

