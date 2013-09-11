### For Java users

The key classes in Pixy are PixyTheory and PixyPipe in the com.lambdazen.pixy package. 

- PixyTheory holds the domain model which is a set of PROLOG-style rules expressing relationship across vertices, edges, properties and labels. The key methods include:
  - Constructor: new PixyTheory(String rules) creates a new PixyTheory object.
  - extend(String additionalRules): Returns a PixyTheory object with the existing rules and the additional rules. 
  - makePipe(String query, Object... params): Returns a PixyPipe object given a query. The params are replacements for '?'s in the query. You can look at the [Pixy Tutorial](https://github.com/lambdazen/pixy/wiki/Pixy-Tutorial) for examples of queries. 
- PixyPipe represents an execution plan that can be added to a GremlinPipeline. 
  - pixyStep(GremlinPipeline pipeline): Adds the steps corresponding to the execution plan to the pipeline. You can execute the pipeline the way you would normally do with just Gremlin.  
  - toString(): Prints the execution plan. The format is more readable than GremlinPipeline. 
 
### For Groovy users

Add a step called 'pixy' to the GremlinGroovyPipeline while loading your application, or in the Gremlin REPL environment. 

```groovy
GremlinGroovyPipeline.class.metaClass.pixy { PixyTheory pt, String query, Object... args -> pt.makePipe(query, args).pixyStep(delegate) }
```

This could me moved to a Gremlin.use(...) or Pixy.load() method in the future. 

You can create a PixyTheory object using the String constructor or extend method. You can add Pixy-generated steps using the new pixy method. Here is some sample code:

```groovy
pt = new PixyTheory([some rules]) // or use pt.extend([additional rules])

g.V(...).[some gremlin steps].pixy([query], [params]).[more gremlin steps].pixy([another query]).[more gremlin steps]...
```

### For Scala users and others

Not sure... let me know at pixy (at) lambdazen.com. 
