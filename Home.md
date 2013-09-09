Pixy is a declarative graph query language that works on any [Blueprints-compatible graph database](https://github.com/tinkerpop/blueprints/wiki). The Blueprints API provides a common interface to over a dozen graph databases, including Neo4J, Titan, Infinite Graph, OrientDB, DEX and Bitsy. By leveraging the Tinkerpop software stack (Blueprints, Gremlin, Pipes), Pixy offers a portable, high-performance alternative to proprietary query languages like Cypher (Neo4J). 

Pixy enables complex pattern matching and logic programming on graph databases by translating PROLOG-style rules and goals to [Gremlin pipelines](https://github.com/tinkerpop/gremlin/wiki) that represent graph traversal operations. Queries in Pixy can also be seemlessly integrated into Gremlin expressions. The combination of Pixy and Gremlin gives the programmer the full power of two graph querying paradigms, viz. graph pattern matching and graph traversal. 

Pixy is an open-source contribution from [LambdaZen](http://lambdazen.com), the maker of the [Bitsy Graph Database](https://bitbucket.org/lambdazen/bitsy/wiki/Home), and is available under the Apache 2.0 license. The project was motivated from the need for a portable graph query language based on pattern matching (rather than graph traversal) that could attract a wider audience to the Tinkerpop software stack. Although all testing is done with Bitsy, the goal of this project is to be portable and vendor-neutral. You can report bugs using Pixy on any Blueprints-compatible graph database. Contributions (pull requests) from vendors and enthusiasts are welcome. 

## Table of contents

- [Features](https://github.com/lambdazen/pixy/wiki#features)
- [Getting Pixy](https://github.com/lambdazen/pixy/wiki#getting-pixy)
- [Pixy Tutorial](https://github.com/lambdazen/pixy/wiki/Pixy-Tutorial)

## Features

- Support for domain models: You can create a "domain model" for your graph database consisting of PROLOG rules. Pixy provides a basic set of rules corresponding to Gremlin steps such as in, out, both, property, label and so on. The domain model can capture higher-level relationships specific to your database. The best way to understand the idea of a domain model is to go through the [Pixy Tutorial]. 

- Translation to Pipes: Pipes is the data flow framework/engine behind Gremlin, the graph traversal language from Tinkerpop. Both Pixy and Gremlin are similar in that they compile queries to "pipelines" that act as execution plans for the query. 

- Integration with Gremlin: Pixy queries can be invoked from Gremlin expressions allowing the programmer to go back-and-forth between the graph pattern matching paradigm (Pixy) and the graph traversal paradigm (Gremlin). Because of this tight integration, Pixy doesn't offer features such as grouping, sorting and graph updates which are available in Gremlin. 

## Advantages over pure Gremlin

The combination of Pixy and Gremlin offers the following advantages over "pure" Gremlin:

- Pattern matching: While Gremlin has [some pattern matching capabilities](http://markorodriguez.com/2011/06/15/graph-pattern-matching-with-gremlin-1-1/), Pixy takes this to a whole new level with its PROLOG interface. PROLOG was originally developed in the 70s based on Horn clauses, a form of expression discovered by Alfred Horn in the 50s. The expressive power and well-understood semantics of PROLOG lets the programmer focus on defining the various relationships between nodes and edges in the graph database, rather than bother with the sequence of operations. 

- Simpler scripts: Since the domain model can have rules that depend on other rules, a complex query will be much simpler with Pixy+Gremlin than with just Gremlin. The domain model is also reusable, which simplifies testing and reduces copy-paste between different Gremlin queries.

## Advantages over Cypher (the Neo4J query language)

The combination of Pixy and Gremlin offers the following advantages over Cypher:

- Avoids vendor lock-in: Pixy works on over a dozen graph databases that are compatible with Blueprints, including Neo4j. An application developed with Gremlin and Pixy can be easily ported to other graph databases such as Titan, OrientDB, DEX, InfiniteGraph and Bitsy. The same isn't possible with applications built with Cypher. 

- Supports domain models: The domain model in Pixy is akin to views in SQL. Cypher which is modeled after SQL doesn't currently support the "view" concept. 

- Simpler scripts: Since the domain model can have rules that depend on other rules, a complex query will be much simpler with Pixy+Gremlin than with Cypher. 

- Well-understood execution plan: The output of Pixy is a Gremlin pipeline. If the performance is poor for some reason, you can change the order of expressions in the Horn clause to fine-tune the output pipeline. If that doesn't work, you can write the pipeline from scratch in Gremlin. Cypher doesn't have the same level of transparency in its execution plans. 

- Expressive power: Since the rules in Pixy are defined using Horn clauses, you can use any combination of AND, OR and NOT conditions. This is not currently possible with Cypher. 

# Getting Pixy

## Embedding into a Maven project

If you are using Maven, you can add the following dependency to your project:

```
<dependency>
  <groupId>com.lambdazen.bitsy</groupId>
  <artifactId>pixy</artifactId>
  <version>1.0-SNAPSHOT</version>
</dependency>
```

The project artifacts are hosted in the Sonatype OSS Maven Repository at https://oss.sonatype.org/content/groups/public/. You can configure this repository by following [these instructions](http://maven.apache.org/guides/mini/guide-multiple-repositories.html).

## Downloads

Coming soon...
