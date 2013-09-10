The combination of Pixy and Gremlin offers the following advantages over "pure" Gremlin:

- Pattern matching: While Gremlin has [some pattern matching capabilities](http://markorodriguez.com/2011/06/15/graph-pattern-matching-with-gremlin-1-1/), Pixy takes this to a whole new level with its PROLOG interface. PROLOG was originally developed in the 70s based on Horn clauses, a form of expression discovered by Alfred Horn in the 50s. The expressive power and well-understood semantics of PROLOG lets the programmer focus on defining the various relationships between nodes and edges in the graph database, rather than bother with the sequence of operations. 

- Simpler scripts: Since the domain model can have rules that depend on other rules, a complex query will be much simpler with Pixy+Gremlin than with just Gremlin. The domain model is also reusable, which simplifies testing and reduces copy-paste between different Gremlin queries.
