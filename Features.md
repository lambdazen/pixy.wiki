- Support for domain models: You can create a "domain model" for your graph database consisting of PROLOG rules. Pixy provides a basic set of rules corresponding to Gremlin steps such as in, out, both, property, label and so on. The domain model can capture higher-level relationships specific to your database. The best way to understand the idea of a domain model is to go through the [Pixy Tutorial](https://github.com/lambdazen/pixy/wiki/Pixy-Tutorial). 

- Translation to Pipes: Pipes is the data flow framework/engine behind Gremlin, the graph traversal language from Tinkerpop. Both Pixy and Gremlin are similar in that they compile queries to "pipelines" that act as execution plans for the query. 

- Integration with Gremlin: Pixy queries can be invoked from Gremlin expressions allowing the programmer to go back-and-forth between the graph pattern matching paradigm (Pixy) and the graph traversal paradigm (Gremlin). Because of this tight integration, Pixy doesn't offer procedural features such as grouping, sorting and graph updates which are available in Gremlin. 

### What's with the name

> Pixy. A fairylike or elfin creature, especially one that is mischievous; a playful sprite.  
>   
> Synonym for Gremlin
>
> Acronym for "Patterns in X Y"