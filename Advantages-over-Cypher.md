The combination of Pixy and Gremlin offers the following advantages over Cypher:

- **Avoids vendor lock-in:** Pixy works on over a dozen graph databases that are compatible with Blueprints, including Neo4j. An application developed with Gremlin and Pixy can be easily ported to other graph databases such as Titan, OrientDB, DEX, InfiniteGraph and (of course) Bitsy. The same isn't possible with applications built with Cypher. 

- **Supports domain models:** The domain model in Pixy is similar to views in SQL. Cypher which is modeled after SQL doesn't currently support the "view" concept. The [Pixy Tutorial](https://github.com/lambdazen/pixy/wiki/Pixy-Tutorial) shows how a domain model can be developed for a graph. 

- **Simpler scripts:** Since the domain model can have rules that depend on other rules, a complex query will be much simpler with Pixy+Gremlin than with Cypher. 

- **Well-understood execution plan:** The output of Pixy is a Gremlin pipeline. If the performance is poor for some reason, you can change the order of expressions in the Horn clause to fine-tune the output pipeline. If that doesn't work, you can write the pipeline from scratch in Gremlin. Cypher doesn't have the same level of transparency in its execution plans. 

- **Well-understood syntax and semantics:** Horn clauses in Pixy follow the same syntax and semantics as Horn clauses in PROLOG. The parser used by Pixy is the same parser used by [PROL](http://www.igormaznitsa.com/projects/prol/index.html). Note that Pixy is a subset of PROLOG, i.e., doesn't support features such as recursion and list comprehension. However, if a Pixy query compiles to a Gremlin pipeline, the output of the query is guaranteed to match the output of the same query with a PROLOG runtime. This means that you can leverage the existing documentation on PROLOG to better understand the syntax and semantics of Pixy. 

- **Expressive power:** Since the rules in Pixy are defined using Horn clauses, you can use any combination of AND, OR and NOT conditions. This is currently not possible with Cypher. 
