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
gremlin> pt = new PixyTheory('''father(Child, Father) :- out(Child, 'father', Father).''')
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
gremlin> g.V('name', 'John Fitzgerald Kennedy, Sr.').pixy(pt, 'father($, &)').name.toString()
==>[GremlinStartPipe, GraphQueryPipe(has,vertex), IdentityPipe, 
    VertexQueryPipe(out,[father],vertex), PropertyPipe(name)]
```

As you can see the final pipeline is made up of the Gremlin and Pixy portions. The Pixy portion includes the "VertexQueryPipe(out,[father],vertex)" which looks for the out edge named 'father' from the vertex representing JFK Sr. 

What about the 'Hello son' query? Its execution plan looks like this:

```
gremlin> g.V('name', 'John Fitzgerald Kennedy, Sr.').pixy(pt, 'father(&, $)').name.toString()
==>[GremlinStartPipe, GraphQueryPipe(has,vertex), IdentityPipe, 
    VertexQueryPipe(in,[father],vertex), PropertyPipe(name)]
```

As you can see, Pixy automatically converted the query to an 'in' step in Gremlin because the Father is 'bound' but Child is not bound in father(Child, Father). Throughout the tutorial, we will keep peeking into the execution plans. 

## Extending the domain model

The rules in the Pixy Theory, aka domain model, define the general relationships between various entities (vertices, edges, properties, labels, etc). A rich domain model makes it easy to write queries. In that spirit, we are going to extend the domain model with a few more simple one-step rules:

```
gremlin> pt = pt.extend(''' \
      mother(Child, Mother) :- out(Child, 'mother', Mother). \
      wife(Husband, Wife) :- out(Husband, 'wife', Wife). \
      husband(Wife, Husband) :- wife(Husband, Wife). \
     ''');
```

The method PixyTheory.extend creates another theory with an additional set of rules. You can use this to extend your main domain model, or create domain models with rules that are specific to a particular query. 

In the above case, we are adding 3 rules to the domain model 'pt' for mother, wife and husband. As you can see, the rule for husband *depends* on the rule for wife.

Now, we can ask "Who is Jacqueline Lee Bouvier's husband"

```
gremlin> g.V('name', 'Jacqueline Lee Bouvier').pixy(pt, 'husband($, &)').name
==>John Fitzgerald Kennedy, Sr.
```

Now, you can check the execution plan for the above query. 

```
gremlin> g.V('name', 'Jacqueline Lee Bouvier').pixy(pt, 'husband($, &)').name.toString()
==>[GremlinStartPipe, GraphQueryPipe(has,vertex), IdentityPipe, 
   VertexQueryPipe(in,[wife],vertex), PropertyPipe(name)]

```

As you can see, the indirect definition of husband/2 based on wife/2 has not affected the complexity of the pipe. The Pixy portion of the pipe is just 'VertexQueryPipe(in,[wife],vertex)'. 

## Modeling OR conditions for spouse and parent

We can now define spouse/2 and parent/2 as follows:

```
gremlin> pt = pt.extend(''' \
      spouse(Spouse1, Spouse2) :- wife(Spouse1, Spouse2). \
      spouse(Spouse1, Spouse2) :- husband(Spouse1, Spouse2). \
      parent(Child, Parent) :- father(Child, Parent). \
      parent(Child, Parent) :- mother(Child, Parent). \
    ''');
```

Horn clauses model OR conditions using separate rules for each OR clause. This means that spouse(X, Y) is true if wife(X, Y) is true, or husband(X, Y) is true. This style followed by PROLOG is more natural than SQL-like languages that rely on UNIONs and OUTER JOINs. 

Let's take this for a run: Who are JFK's parents?

```
gremlin> g.V('name', 'John Fitzgerald Kennedy, Sr.').pixy(pt, 'parent($, &)').name()
==>Joseph Patrick Kennedy, Sr.
==>Rose Elizabeth Fitzgerald
```

How does that query look?

```
gremlin> g.V('name', 'John Fitzgerald Kennedy, Sr.').pixy(pt, 'parent($, &)').name()
==>[GremlinStartPipe, GraphQueryPipe(has,vertex), IdentityPipe, 
    PixySplitMergePipe([[IdentityPipe, AsPipe(__pixy_output_1,VertexQueryPipe(out,[father],vertex))],
      [IdentityPipe, AsPipe(__pixy_output_7,VertexQueryPipe(out,[mother],vertex))]]),
    CoalescePipe(__pixy_output_7,__pixy_output_1), PropertyPipe(name)]
```

Not so easy. This is the first query involving custom pipes in Pixy. The PixySplitMergePipe is responsible for evaluating the pipes representing each Horn clauses with the same input. The CoalescePipe is responsible for extracting and emitting the outputs of each pipe to the output of the main pipe. In the above plan, the vertices matching JFK are fed into the two pipes corresponding to the lookup of the father and the mother. The output of these pipes are extracted and emitted by the CoalescePipe. 

